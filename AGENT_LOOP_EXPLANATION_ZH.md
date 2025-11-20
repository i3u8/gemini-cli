# Gemini CLI Agent Loop 主循环构建机制详解

## 一、核心架构概览

Gemini CLI 的 Agent Loop 采用了**多层嵌套循环**的设计，从外到内分为：

1. **会话层循环** (`GeminiClient`) - 管理整个对话会话
2. **交互层循环** (`Turn`) - 处理单次用户-模型交互
3. **工具执行循环** (`CoreToolScheduler`) - 编排工具调用
4. **子Agent循环** (`AgentExecutor`) - 独立的Agent执行环境

整个系统的精髓在于：**通过精心设计的系统提示词引导模型，在适当的时机注入必要的上下文，然后根据LLM返回的不同类型做出相应决策，形成闭环**。

---

## 二、从系统提示词开始：如何引导Agent行为

### 2.1 提示词的层级结构

系统提示词在 `prompts.ts` 中的 `getCoreSystemPrompt()`
函数构建，包含以下核心部分：

```typescript
// packages/core/src/core/prompts.ts
export function getCoreSystemPrompt(
  config: Config,
  userMemory?: string,
): string {
  const promptConfig = {
    preamble: 'You are an interactive CLI agent...',
    coreMandates: '# Core Mandates\n- **Conventions:** ...',
    primaryWorkflows: '# Primary Workflows\n## Software Engineering Tasks...',
    operationalGuidelines: '# Operational Guidelines...',
  };
}
```

**关键洞察**：提示词不是静态的，而是根据配置动态组装：

1. **前言 (Preamble)**: 定义Agent身份和基本目标
2. **核心规则 (Core Mandates)**:
   - 遵循项目约定
   - 验证库/框架可用性
   - 谨慎添加注释
   - 主动完成任务（包括测试）
3. **工作流 (Primary
   Workflows)**: 这是核心！定义了Agent的**思考-计划-实施-验证循环**

### 2.2 工作流的精妙设计

让我们看看核心的软件工程任务工作流：

```typescript
primaryWorkflows_prefix: `
## Software Engineering Tasks
1. **Understand:** 使用 '${GREP_TOOL_NAME}' 和 '${GLOB_TOOL_NAME}' 大量搜索，
   理解文件结构、代码模式和约定。使用 '${READ_FILE_TOOL_NAME}' 验证假设。
   
2. **Plan:** 基于第1步的理解构建连贯的计划。与用户分享简明的计划。
   包括编写单元测试的迭代开发流程。
   
3. **Implement:** 使用可用工具（EDIT_TOOL_NAME, WRITE_FILE_TOOL_NAME, SHELL_TOOL_NAME）
   严格遵循项目约定执行计划。
   
4. **Verify (Tests)**: 使用项目的测试流程验证更改。
5. **Verify (Standards)**: 执行项目特定的构建、linting和类型检查。
6. **Finalize:** 等待用户的下一条指令。
`;
```

**这段提示词实现了什么？**

- 它在LLM的"脑海"中植入了一个**标准操作流程**
- 明确指示在每个阶段应该调用哪些工具
- 强调**迭代**和**验证**的重要性

### 2.3 动态适应：根据可用工具调整提示词

```typescript
// packages/core/src/core/prompts.ts (第105-113行)
const enableCodebaseInvestigator = config
  .getToolRegistry()
  .getAllToolNames()
  .includes(CodebaseInvestigatorAgent.name);

const enableWriteTodosTool = config
  .getToolRegistry()
  .getAllToolNames()
  .includes(WriteTodosTool.Name);
```

如果启用了 `CodebaseInvestigator` Agent，系统会使用不同的工作流提示：

```typescript
primaryWorkflows_prefix_ci: `
1. **Understand & Strategize:** 
   当任务涉及**复杂重构、代码库探索或系统级分析**时，
   你的**首要工具**必须是 '${CodebaseInvestigatorAgent.name}'。
   对于**简单的定向搜索**，直接使用 GREP_TOOL_NAME 或 GLOB_TOOL_NAME。
`;
```

**核心思想**：系统提示词是**上下文感知**的，会根据可用能力调整Agent行为。

---

## 三、主循环的执行流程

### 3.1 会话层：GeminiClient 的 sendMessageStream

这是最外层的循环入口，位于 `client.ts`:

```typescript
// packages/core/src/core/client.ts (第410-596行)
async *sendMessageStream(
  request: PartListUnion,
  signal: AbortSignal,
  prompt_id: string,
  turns: number = MAX_TURNS,
): AsyncGenerator<ServerGeminiStreamEvent, Turn> {

  // 1️⃣ 循环检测重置
  if (this.lastPromptId !== prompt_id) {
    this.loopDetector.reset(prompt_id);
    this.lastPromptId = prompt_id;
    this.currentSequenceModel = null;
  }

  // 2️⃣ 会话轮次限制检查
  this.sessionTurnCount++;
  if (this.sessionTurnCount > this.config.getMaxSessionTurns()) {
    yield { type: GeminiEventType.MaxSessionTurns };
    return new Turn(this.getChat(), prompt_id);
  }

  // 3️⃣ 上下文窗口溢出检查
  const remainingTokenCount =
    tokenLimit(model) - this.getChat().getLastPromptTokenCount();
  if (estimatedRequestTokenCount > remainingTokenCount * 0.95) {
    yield { type: GeminiEventType.ContextWindowWillOverflow, ... };
    return new Turn(this.getChat(), prompt_id);
  }

  // 4️⃣ 尝试压缩历史（如果接近上下文限制）
  const compressed = await this.tryCompressChat(prompt_id, false);
  if (compressed.compressionStatus === CompressionStatus.COMPRESSED) {
    yield { type: GeminiEventType.ChatCompressed, value: compressed };
  }

  // 5️⃣ 注入IDE上下文（如果不在等待工具响应）
  if (this.config.getIdeMode() && !hasPendingToolCall) {
    const { contextParts } = this.getIdeContextParts(...);
    if (contextParts.length > 0) {
      this.getChat().addHistory({ role: 'user', parts: [{ text: contextParts.join('\n') }] });
    }
  }

  // 6️⃣ 创建Turn对象，开始单次交互
  const turn = new Turn(this.getChat(), prompt_id);

  // 7️⃣ 循环检测
  const loopDetected = await this.loopDetector.turnStarted(signal);
  if (loopDetected) {
    yield { type: GeminiEventType.LoopDetected };
    return turn;
  }

  // 8️⃣ 模型路由：决定使用哪个模型
  if (!this.currentSequenceModel) {
    const decision = await router.route(routingContext);
    this.currentSequenceModel = decision.model;
    yield { type: GeminiEventType.ModelInfo, value: modelToUse };
  }

  // 9️⃣ 执行Turn，流式返回事件
  const resultStream = turn.run(modelToUse, request, linkedSignal);
  for await (const event of resultStream) {
    // 循环检测每个事件
    if (this.loopDetector.addAndCheck(event)) {
      yield { type: GeminiEventType.LoopDetected };
      return turn;
    }
    yield event;

    // 处理无效流重试
    if (event.type === GeminiEventType.InvalidStream) {
      if (this.config.getContinueOnFailedApiCall()) {
        yield* this.sendMessageStream(
          [{ text: 'System: Please continue.' }],
          signal, prompt_id, boundedTurns - 1, true
        );
      }
    }
  }

  // 🔟 Next Speaker 检查：决定是否让模型继续
  if (!turn.pendingToolCalls.length && !signal.aborted) {
    const nextSpeakerCheck = await checkNextSpeaker(...);
    if (nextSpeakerCheck?.next_speaker === 'model') {
      // 递归调用：让模型继续说话
      yield* this.sendMessageStream(
        [{ text: 'Please continue.' }],
        signal, prompt_id, boundedTurns - 1
      );
    }
  }

  return turn;
}
```

**关键决策点解析**：

| 决策点               | 触发条件                  | 行为                                                     |
| -------------------- | ------------------------- | -------------------------------------------------------- |
| **上下文窗口检查**   | 请求token数 > 剩余空间95% | 返回溢出事件，终止循环                                   |
| **历史压缩**         | token使用接近限制         | 调用LLM总结历史，用摘要替换详细历史                      |
| **循环检测**         | 检测到重复的工具调用模式  | 返回循环检测事件，请求用户干预                           |
| **Next Speaker检查** | 模型停止但没有工具调用    | 用小模型判断是否需要继续，如需要则注入"Please continue." |

### 3.2 上下文注入的精妙之处

#### 3.2.1 IDE上下文的增量更新

````typescript
// packages/core/src/core/client.ts (第229-395行)
private getIdeContextParts(forceFullContext: boolean) {
  const currentIdeContext = ideContextStore.get();

  if (forceFullContext || !this.lastSentIdeContext) {
    // 发送完整上下文（JSON格式）
    return {
      contextParts: [
        "Here is the user's editor context as a JSON object.",
        '```json',
        JSON.stringify({
          activeFile: { path, cursor, selectedText },
          otherOpenFiles: [...]
        }, null, 2),
        '```'
      ],
      ...
    };
  } else {
    // 计算并发送增量变化
    const delta = {
      changes: {
        filesOpened: [...],
        filesClosed: [...],
        activeFileChanged: {...},
        cursorMoved: {...},
        selectionChanged: {...}
      }
    };
    return {
      contextParts: [
        "Here is a summary of changes in the user's editor context, in JSON format.",
        '```json',
        JSON.stringify(delta, null, 2),
        '```'
      ],
      ...
    };
  }
}
````

**为什么这样设计？**

- **节省Token**: 只发送变化的部分，而不是每次都发送完整IDE状态
- **时效性**: 让LLM了解用户当前的工作焦点（正在编辑哪个文件、光标位置）
- **语义清晰**: 用JSON结构化数据，LLM易于解析

#### 3.2.2 环境上下文的注入

```typescript
// packages/core/src/core/prompts.ts (第994-996行)
const dirContext = await getDirectoryContextString(this.runtimeContext);
finalPrompt += `\n\n# Environment Context\n${dirContext}`;
```

这会注入类似这样的信息：

```
# Environment Context
Current Working Directory: /home/user/project
Project Structure:
  src/
    components/
    utils/
  tests/
  package.json
```

**目的**: 让Agent知道自己在哪里，可以操作哪些文件。

---

## 四、LLM返回的处理：多类型响应的编排

### 4.1 Turn层的事件解析

`Turn.run()` 方法是处理LLM流式响应的核心：

```typescript
// packages/core/src/core/turn.ts (第236-369行)
async *run(model: string, req: PartListUnion, signal: AbortSignal) {
  const responseStream = await this.chat.sendMessageStream(model, ...);

  for await (const streamEvent of responseStream) {
    if (signal?.aborted) {
      yield { type: GeminiEventType.UserCancelled };
      return;
    }

    // ① 处理重试事件
    if (streamEvent.type === 'retry') {
      yield { type: GeminiEventType.Retry };
      continue;
    }

    const resp = streamEvent.value as GenerateContentResponse;

    // ② 处理 Thought（思考过程）
    const thoughtPart = resp.candidates?.[0]?.content?.parts?.[0];
    if (thoughtPart?.thought) {
      const thought = parseThought(thoughtPart.text ?? '');
      yield { type: GeminiEventType.Thought, value: thought };
      continue;
    }

    // ③ 处理普通文本内容
    const text = getResponseText(resp);
    if (text) {
      yield { type: GeminiEventType.Content, value: text, traceId };
    }

    // ④ 处理函数调用（工具请求）
    const functionCalls = resp.functionCalls ?? [];
    for (const fnCall of functionCalls) {
      const event = this.handlePendingFunctionCall(fnCall);
      if (event) {
        yield event; // ToolCallRequest事件
      }
    }

    // ⑤ 收集引用信息
    for (const citation of getCitations(resp)) {
      this.pendingCitations.add(citation);
    }

    // ⑥ 处理结束原因
    const finishReason = resp.candidates?.[0]?.finishReason;
    if (finishReason) {
      // 输出收集的引用
      if (this.pendingCitations.size > 0) {
        yield {
          type: GeminiEventType.Citation,
          value: `Citations:\n${[...this.pendingCitations].sort().join('\n')}`
        };
      }

      this.finishReason = finishReason;
      yield {
        type: GeminiEventType.Finished,
        value: { reason: finishReason, usageMetadata: resp.usageMetadata }
      };
    }
  }
}
```

### 4.2 不同类型LLM返回的处理策略

| 返回类型         | 处理方式                      | 是否回传LLM                   | 目的                                        |
| ---------------- | ----------------------------- | ----------------------------- | ------------------------------------------- |
| **Thought**      | 解析显示给用户                | ❌ 否                         | 让用户看到模型的思考过程，但不占用历史token |
| **Text**         | 添加到历史，显示给用户        | ✅ 是                         | 模型的正常对话回复                          |
| **FunctionCall** | 转为ToolCallRequest，执行工具 | ✅ 是（作为FunctionResponse） | 触发工具执行循环                            |
| **Citation**     | 收集后在Finished时显示        | ❌ 否                         | 提供信息来源，增强可信度                    |
| **FinishReason** | 检查原因，决定下一步          | -                             | 控制循环继续或终止                          |

#### 4.2.1 Thought的特殊处理

```typescript
// packages/core/src/utils/thoughtUtils.ts
export function parseThought(text: string): ThoughtSummary {
  const subjectMatch = text.match(/<Subject>(.*?)<\/Subject>/s);
  const subject = subjectMatch ? subjectMatch[1].trim() : '';

  const reasoningMatch = text.match(/<Reasoning>(.*?)<\/Reasoning>/s);
  const reasoning = reasoningMatch ? reasoningMatch[1].trim() : '';

  return { subject, reasoning };
}
```

**Thought** 是Gemini 2.0引入的"思考链"机制：

- 模型可以在 `<thinking>` 标签中进行内部推理
- 这部分**不发送回LLM**，避免历史膨胀
- 但会显示给用户，提升透明度

**代码佐证**:

```typescript
// packages/core/src/core/geminiChat.ts (stripThoughtsFromHistory方法)
stripThoughtsFromHistory() {
  this.history = this.history.map((content) => ({
    ...content,
    parts: content.parts?.filter((part) => !('thought' in part)),
  }));
}
```

#### 4.2.2 FunctionCall的处理：进入工具执行循环

```typescript
// packages/core/src/core/turn.ts (第371-392行)
private handlePendingFunctionCall(fnCall: FunctionCall): ServerGeminiStreamEvent | null {
  const callId = fnCall.id ?? `${fnCall.name}-${Date.now()}-${Math.random().toString(16).slice(2)}`;
  const toolCallRequest: ToolCallRequestInfo = {
    callId,
    name: fnCall.name,
    args: fnCall.args as Record<string, unknown>,
    isClientInitiated: false,
    prompt_id: this.prompt_id,
  };

  this.pendingToolCalls.push(toolCallRequest);
  return { type: GeminiEventType.ToolCallRequest, value: toolCallRequest };
}
```

这个 `ToolCallRequest` 事件会被 `CoreToolScheduler` 接收并处理。

---

## 五、工具执行循环：CoreToolScheduler的编排艺术

### 5.1 工具调用的生命周期

```typescript
// packages/core/src/core/coreToolScheduler.ts (第122-129行)
export type ToolCall =
  | ValidatingToolCall // 验证参数
  | ScheduledToolCall // 已调度，等待执行
  | WaitingToolCall // 等待用户确认
  | ExecutingToolCall // 正在执行
  | SuccessfulToolCall // 成功完成
  | CancelledToolCall // 用户取消
  | ErroredToolCall; // 执行出错
```

完整流程：

```
FunctionCall (来自LLM)
    ↓
┌─────────────────────────────────────────┐
│ 1. 创建 ValidatingToolCall              │
│    - 查找工具定义                        │
│    - 解析参数                            │
└─────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────┐
│ 2. 检查是否需要确认                      │
│    tool.shouldConfirmExecute(params)     │
└─────────────────────────────────────────┘
    ↓
    ├─ 需要确认 → WaitingToolCall
    │              ↓
    │         用户批准/拒绝/修改
    │              ↓
    └─ 不需要确认 → ScheduledToolCall
                    ↓
┌─────────────────────────────────────────┐
│ 3. ExecutingToolCall                    │
│    - 调用 tool.execute(params)          │
│    - 流式输出（如Shell命令）             │
└─────────────────────────────────────────┘
    ↓
    ├─ 成功 → SuccessfulToolCall
    │          ↓
    │    转换为 FunctionResponse
    │          ↓
    │    添加到历史，发送回LLM
    │
    └─ 失败 → ErroredToolCall
               ↓
         错误信息作为FunctionResponse
               ↓
         LLM可以看到错误并重试
```

### 5.2 工具确认机制：可修改工具

某些工具支持在执行前让用户修改参数，这是通过 `ModifiableTool` 接口实现的：

```typescript
// packages/core/src/tools/modifiable-tool.ts
export interface ModifiableDeclarativeTool extends DeclarativeTool {
  getModifiableParams(): string[];
  processModification(
    originalParams: Record<string, unknown>,
    modifiedContent: string,
    paramName: string,
  ): Promise<Record<string, unknown>>;
}
```

例如，`EditTool` 允许用户在实际替换代码前修改 `newString` 参数：

```typescript
// 用户看到的确认界面：
┌─────────────────────────────────────────┐
│ Tool: EditFile                          │
│ File: src/utils/helper.ts               │
│                                         │
│ Old Code:                               │
│ function add(a, b) {                    │
│   return a + b;                         │
│ }                                       │
│                                         │
│ New Code:                               │
│ function add(a: number, b: number) {    │
│   return a + b;                         │
│ }                                       │
│                                         │
│ [A]pprove [R]eject [M]odify             │
└─────────────────────────────────────────┘
```

用户选择 [M]odify 后，会打开编辑器修改
`newString`，修改后的参数会被用于实际执行。

### 5.3 工具响应的转换

工具执行完成后，需要将结果转换为LLM可理解的 `FunctionResponse` 格式：

```typescript
// packages/core/src/core/coreToolScheduler.ts (第168-227行)
export function convertToFunctionResponse(
  toolName: string,
  callId: string,
  llmContent: PartListUnion,
): Part[] {
  // 如果是字符串，包装为functionResponse
  if (typeof contentToProcess === 'string') {
    return [
      {
        functionResponse: {
          id: callId,
          name: toolName,
          response: { output: contentToProcess },
        },
      },
    ];
  }

  // 如果是Part数组，提取文本并添加其他Part
  if (Array.isArray(contentToProcess)) {
    const functionResponse = createFunctionResponsePart(
      callId,
      toolName,
      'Tool execution succeeded.',
    );
    return [functionResponse, ...toParts(contentToProcess)];
  }

  // 如果已经是functionResponse，直接返回
  if (contentToProcess.functionResponse) {
    return [contentToProcess];
  }

  // 如果是二进制数据（图片等），添加描述
  if (contentToProcess.inlineData || contentToProcess.fileData) {
    const mimeType = contentToProcess.inlineData?.mimeType || 'unknown';
    return [
      createFunctionResponsePart(
        callId,
        toolName,
        `Binary content of type ${mimeType} was processed.`,
      ),
      contentToProcess,
    ];
  }

  return [
    createFunctionResponsePart(callId, toolName, 'Tool execution succeeded.'),
  ];
}
```

**关键思想**：

- LLM需要看到工具的执行结果，才能根据结果决定下一步
- `FunctionResponse` 必须包含 `callId`，以便LLM关联到对应的 `FunctionCall`
- 支持多种返回类型：文本、结构化数据、二进制内容

---

## 六、子Agent循环：AgentExecutor的独立执行环境

### 6.1 为什么需要子Agent？

主循环是**交互式**的，需要用户确认工具执行。但某些复杂任务需要**自主探索**，不能每一步都打断用户。

例如，`CodebaseInvestigator` Agent 需要：

1. 搜索多个文件
2. 读取相关代码
3. 分析依赖关系
4. 生成总结报告

如果每个工具调用都需要用户确认，体验会很糟糕。

### 6.2 AgentExecutor的主循环

```typescript
// packages/core/src/agents/executor.ts (第366-497行)
async run(inputs: AgentInputs, signal: AbortSignal): Promise<OutputObject> {
  let turnCounter = 0;
  let terminateReason: AgentTerminateMode = AgentTerminateMode.ERROR;
  let finalResult: string | null = null;

  // 设置超时控制器
  const timeoutController = new AbortController();
  const timeoutId = setTimeout(
    () => timeoutController.abort(new Error('Agent timed out.')),
    max_time_minutes * 60 * 1000
  );

  const combinedSignal = AbortSignal.any([signal, timeoutController.signal]);

  const chat = await this.createChatObject(inputs);
  const tools = this.prepareToolsList();
  let currentMessage: Content = { role: 'user', parts: [{ text: query }] };

  while (true) {
    // ① 检查终止条件
    const reason = this.checkTermination(startTime, turnCounter);
    if (reason) {
      terminateReason = reason;
      break;
    }

    // ② 检查超时或外部中止
    if (combinedSignal.aborted) {
      terminateReason = timeoutController.signal.aborted
        ? AgentTerminateMode.TIMEOUT
        : AgentTerminateMode.ABORTED;
      break;
    }

    // ③ 执行单次Turn
    const turnResult = await this.executeTurn(
      chat, currentMessage, tools, turnCounter++, combinedSignal, timeoutController.signal
    );

    // ④ 处理Turn结果
    if (turnResult.status === 'stop') {
      terminateReason = turnResult.terminateReason;
      if (turnResult.finalResult) {
        finalResult = turnResult.finalResult;
      }
      break;
    }

    // ⑤ 继续下一轮
    currentMessage = turnResult.nextMessage;
  }

  // ⑥ 统一的恢复块：如果因为可恢复的原因终止，尝试最后一次机会
  if (
    terminateReason !== AgentTerminateMode.ERROR &&
    terminateReason !== AgentTerminateMode.ABORTED &&
    terminateReason !== AgentTerminateMode.GOAL
  ) {
    const recoveryResult = await this.executeFinalWarningTurn(
      chat, tools, turnCounter, terminateReason, signal
    );

    if (recoveryResult !== null) {
      terminateReason = AgentTerminateMode.GOAL;
      finalResult = recoveryResult;
    } else {
      // 恢复失败，设置最终错误消息
      finalResult = `Agent timed out after ${max_time_minutes} minutes.`;
    }
  }

  return {
    result: finalResult || 'Task completed.',
    terminate_reason: terminateReason,
  };
}
```

### 6.3 子Agent的特殊提示词

子Agent有自己的系统提示词，强调**非交互**模式：

```typescript
// packages/core/src/agents/executor.ts (第984-1011行)
private async buildSystemPrompt(inputs: AgentInputs): Promise<string> {
  let finalPrompt = templateString(this.definition.promptConfig.systemPrompt, inputs);

  // 添加环境上下文
  const dirContext = await getDirectoryContextString(this.runtimeContext);
  finalPrompt += `\n\n# Environment Context\n${dirContext}`;

  // 添加非交互规则
  finalPrompt += `
Important Rules:
* You are running in a non-interactive mode. You CANNOT ask the user for input or clarification.
* Work systematically using available tools to complete your task.
* Always use absolute paths for file operations.
* When you have completed your task, you MUST call the \`${TASK_COMPLETE_TOOL_NAME}\` tool.
* This is the ONLY way to complete your mission. If you stop calling tools without calling this, you have failed.`;

  return finalPrompt;
}
```

**关键约束**：

- **不能请求用户输入**：Agent必须自主决策
- **必须调用 `complete_task` 工具**：明确的结束信号
- **工具白名单**：只允许非破坏性的工具（读取、搜索）

### 6.4 complete_task 工具：Agent的唯一出口

```typescript
// packages/core/src/agents/executor.ts (第954-982行)
private prepareToolsList(): FunctionDeclaration[] {
  const toolsList: FunctionDeclaration[] = [...];

  // 始终注入 complete_task 工具
  const completeTool: FunctionDeclaration = {
    name: TASK_COMPLETE_TOOL_NAME,
    description: outputConfig
      ? 'Call this tool to submit your final answer and complete the task. This is the ONLY way to finish.'
      : 'Call this tool to signal that you have completed your task. This is the ONLY way to finish.',
    parameters: {
      type: Type.OBJECT,
      properties: {},
      required: [],
    },
  };

  // 如果定义了输出schema，添加到parameters
  if (outputConfig) {
    const jsonSchema = zodToJsonSchema(outputConfig.schema);
    completeTool.parameters!.properties![outputConfig.outputName] = schema as Schema;
    completeTool.parameters!.required!.push(outputConfig.outputName);
  }

  toolsList.push(completeTool);
  return toolsList;
}
```

**工作原理**：

1. Agent决定完成任务时，调用 `complete_task({ answer: "..." })`
2. `processFunctionCalls` 检测到这个调用，设置 `taskCompleted = true`
3. 主循环检测到 `taskCompleted`，返回结果并终止

**为什么这样设计？**

- 强制Agent显式表示完成，而不是隐式停止
- 如果Agent忘记调用，会触发恢复流程（`executeFinalWarningTurn`）
- 支持结构化输出验证（通过Zod schema）

---

## 七、高级决策机制

### 7.1 循环检测：防止Agent陷入死循环

```typescript
// packages/core/src/services/loopDetectionService.ts
export class LoopDetectionService {
  private recentEvents: GeminiEvent[] = [];

  addAndCheck(event: GeminiEvent): boolean {
    this.recentEvents.push(event);

    // 保持滑动窗口
    if (this.recentEvents.length > WINDOW_SIZE) {
      this.recentEvents.shift();
    }

    // 检测重复模式
    const toolCallPatterns = this.extractToolCallPatterns();
    if (this.hasRepetitivePattern(toolCallPatterns)) {
      return true; // 检测到循环
    }

    return false;
  }

  private hasRepetitivePattern(patterns: string[]): boolean {
    // 如果相同的工具调用序列连续出现3次以上
    for (let i = 0; i < patterns.length - 2; i++) {
      if (
        patterns[i] === patterns[i + 1] &&
        patterns[i + 1] === patterns[i + 2]
      ) {
        return true;
      }
    }
    return false;
  }
}
```

**检测逻辑**：

- 维护最近N个事件的滑动窗口
- 提取工具调用模式（工具名称序列）
- 如果检测到相同序列连续出现3次，认为进入循环

**触发后的行为**：

```typescript
// packages/core/src/core/client.ts (第492-496行)
const loopDetected = await this.loopDetector.turnStarted(signal);
if (loopDetected) {
  yield { type: GeminiEventType.LoopDetected };
  return turn; // 终止循环，请求用户干预
}
```

### 7.2 Next Speaker检查：智能决定是否继续

有时LLM的响应会因为 `MAX_TOKENS`
限制而截断，但实际上还有话要说。`checkNextSpeaker` 用小模型快速判断：

```typescript
// packages/core/src/utils/nextSpeakerChecker.ts
export async function checkNextSpeaker(
  chat: GeminiChat,
  baseLlmClient: BaseLlmClient,
  signal: AbortSignal,
  prompt_id: string,
): Promise<{ next_speaker: 'user' | 'model' } | null> {
  // 构建判断提示
  const checkPrompt = `
Based on the conversation history, determine who should speak next:
- If the assistant's response seems complete, return {"next_speaker": "user"}
- If the response was cut off or incomplete, return {"next_speaker": "model"}

Return ONLY a JSON object, no explanation.
`;

  const result = await baseLlmClient.generateContent(
    { model: 'gemini-2.0-flash-lite' }, // 使用最快最便宜的模型
    [...chat.getHistory(), { role: 'user', parts: [{ text: checkPrompt }] }],
    signal,
  );

  const parsed = JSON.parse(result.text);
  return parsed;
}
```

**使用场景**：

```typescript
// packages/core/src/core/client.ts (第568-594行)
if (!turn.pendingToolCalls.length && signal && !signal.aborted) {
  const nextSpeakerCheck = await checkNextSpeaker(...);

  if (nextSpeakerCheck?.next_speaker === 'model') {
    // 模型还有话说，递归调用让它继续
    yield* this.sendMessageStream(
      [{ text: 'Please continue.' }],
      signal, prompt_id, boundedTurns - 1
    );
  }
}
```

**优势**：

- 用户体验提升：不需要手动输入"继续"
- Token优化：只在必要时继续
- 成本控制：用廉价模型做判断

### 7.3 上下文压缩：处理长对话

当历史接近上下文窗口限制时，`ChatCompressionService` 会介入：

```typescript
// packages/core/src/services/chatCompressionService.ts
export class ChatCompressionService {
  async compress(
    chat: GeminiChat,
    prompt_id: string,
    force: boolean,
    model: string,
    config: Config,
    hasFailedBefore: boolean,
  ): Promise<{ newHistory: Content[] | null; info: ChatCompressionInfo }> {

    const currentTokenCount = chat.getLastPromptTokenCount();
    const limit = tokenLimit(model);

    // 如果使用率 < 70%，不压缩
    if (!force && currentTokenCount < limit * 0.7) {
      return { newHistory: null, info: { compressionStatus: CompressionStatus.NOOP, ... } };
    }

    // 调用LLM生成摘要
    const summaryPrompt = `
Please provide a concise summary of this conversation, focusing on:
1. The main task or problem being addressed
2. Key decisions and solutions found
3. Important context that should be retained

Keep the summary under 500 words.
`;

    const summary = await config.getGeminiClient().generateContent(
      { model: 'gemini-2.0-flash-lite' },
      [...chat.getHistory(), { role: 'user', parts: [{ text: summaryPrompt }] }],
      signal
    );

    // 用摘要替换旧历史
    const newHistory = [
      { role: 'user', parts: [{ text: `Previous conversation summary:\n${summary.text}` }] },
      ...recentMessages // 保留最近的几条消息
    ];

    return { newHistory, info: { compressionStatus: CompressionStatus.COMPRESSED, ... } };
  }
}
```

**压缩策略**：

- **触发阈值**：70% token使用率
- **保留内容**：最近的几轮对话（保持连贯性）
- **摘要内容**：任务目标、关键决策、重要上下文
- **失败处理**：如果压缩后token反而增加，标记失败并避免再次尝试

---

## 八、完整流程示例

让我们通过一个具体例子串联整个流程：

**用户请求**: "修复 `src/utils/math.ts` 中的类型错误"

### 8.1 系统提示词引导

```
You are an interactive CLI agent...

# Primary Workflows
## Software Engineering Tasks
1. **Understand:** Use 'grep_tool' and 'glob_tool' to search...
```

LLM根据这个指导决定先**理解**问题。

### 8.2 第一轮：理解阶段

**LLM响应**:

```json
{
  "thought": "<Subject>Need to read the file to understand the type error</Subject>",
  "functionCalls": [
    {
      "name": "ReadFile",
      "args": { "filePath": "/home/user/project/src/utils/math.ts" }
    }
  ]
}
```

**处理流程**:

1. `Turn.run()` 解析响应，识别出 `FunctionCall`
2. 生成 `ToolCallRequest` 事件，传递给 `CoreToolScheduler`
3. `CoreToolScheduler` 查找 `ReadFileTool`，检查是否需要确认
4. 由于 `ReadFile` 是只读操作，不需要确认，直接执行
5. 读取文件内容：
   ```typescript
   function add(a, b) {
     return a + b;
   }
   ```
6. 生成 `FunctionResponse`:
   ```json
   {
     "functionResponse": {
       "id": "call-123",
       "name": "ReadFile",
       "response": {
         "output": "function add(a, b) {\n  return a + b;\n}"
       }
     }
   }
   ```
7. 添加到历史，准备下一轮

### 8.3 第二轮：计划并实施

**LLM响应**:

```json
{
  "content": "I found the issue: the function parameters lack type annotations. I'll add TypeScript types.",
  "functionCalls": [
    {
      "name": "EditFile",
      "args": {
        "filePath": "/home/user/project/src/utils/math.ts",
        "oldString": "function add(a, b) {\n  return a + b;\n}",
        "newString": "function add(a: number, b: number): number {\n  return a + b;\n}"
      }
    }
  ]
}
```

**处理流程**:

1. `Content` 部分显示给用户（模型在解释它的计划）
2. `EditFile` 工具调用被调度
3. `EditTool.shouldConfirmExecute()` 返回确认详情（因为是代码修改）
4. 用户看到确认界面：
   ```
   ┌─────────────────────────────────────────┐
   │ Tool: EditFile                          │
   │ File: src/utils/math.ts                 │
   │                                         │
   │ - function add(a, b) {                  │
   │ + function add(a: number, b: number):   │
   │ +   number {                            │
   │     return a + b;                       │
   │   }                                     │
   │                                         │
   │ [A]pprove [R]eject [M]odify             │
   └─────────────────────────────────────────┘
   ```
5. 用户按 `A` 批准
6. 工具执行，文件被修改
7. 生成 `FunctionResponse`:
   ```json
   {
     "functionResponse": {
       "id": "call-124",
       "name": "EditFile",
       "response": {
         "output": "File successfully edited."
       }
     }
   }
   ```

### 8.4 第三轮：验证

**LLM响应**:

```json
{
  "content": "I'll run TypeScript to verify the fix.",
  "functionCalls": [
    {
      "name": "RunShellCommand",
      "args": {
        "command": "npx tsc --noEmit src/utils/math.ts"
      }
    }
  ]
}
```

**处理流程**:

1. Shell命令执行，输出为空（表示无错误）
2. 生成 `FunctionResponse` 传回LLM

### 8.5 第四轮：完成

**LLM响应**:

```json
{
  "content": "The type error has been fixed. TypeScript now correctly recognizes the parameter types.",
  "finishReason": "STOP"
}
```

**处理流程**:

1. 没有更多工具调用
2. `finishReason` 为 `STOP`，生成 `Finished` 事件
3. `checkNextSpeaker` 判断 `next_speaker: "user"`（响应完整）
4. 循环结束，等待用户下一条指令

---

## 九、总结：设计哲学

Gemini CLI 的 Agent Loop 设计体现了以下核心思想：

### 9.1 分层抽象

- **会话层**处理长期上下文（压缩、IDE集成）
- **交互层**处理单次对话轮次
- **工具层**处理工具编排和确认
- **子Agent层**处理自主任务执行

每一层只关注自己的职责，通过事件流通信。

### 9.2 上下文精准注入

- **系统提示词**：定义Agent的"性格"和工作流程
- **环境上下文**：告诉Agent它在哪里
- **IDE上下文**：让Agent了解用户的工作焦点
- **工具结果**：作为反馈，引导下一步决策

关键是**只在需要的时候注入必要的信息**，避免token浪费。

### 9.3 多类型响应的统一处理

通过事件驱动架构，优雅地处理：

- **Thought**: 透明化但不占用历史
- **Text**: 正常对话
- **FunctionCall**: 触发工具循环
- **Citation**: 增强可信度

### 9.4 安全与控制

- **工具确认**: 防止破坏性操作
- **循环检测**: 防止死循环
- **超时控制**: 防止无限执行
- **非交互约束**: 子Agent不能依赖用户输入

### 9.5 智能优化

- **Next Speaker检查**: 减少用户手动干预
- **历史压缩**: 支持长对话
- **增量上下文**: 节省token
- **模型路由**: 根据任务选择合适的模型

---

## 十、关键代码位置速查

| 功能               | 文件路径                                               | 关键函数/类                        |
| ------------------ | ------------------------------------------------------ | ---------------------------------- |
| **系统提示词构建** | `packages/core/src/core/prompts.ts`                    | `getCoreSystemPrompt()`            |
| **会话主循环**     | `packages/core/src/core/client.ts`                     | `GeminiClient.sendMessageStream()` |
| **单轮交互**       | `packages/core/src/core/turn.ts`                       | `Turn.run()`                       |
| **工具编排**       | `packages/core/src/core/coreToolScheduler.ts`          | `CoreToolScheduler`                |
| **子Agent循环**    | `packages/core/src/agents/executor.ts`                 | `AgentExecutor.run()`              |
| **循环检测**       | `packages/core/src/services/loopDetectionService.ts`   | `LoopDetectionService`             |
| **上下文压缩**     | `packages/core/src/services/chatCompressionService.ts` | `ChatCompressionService`           |
| **Next Speaker**   | `packages/core/src/utils/nextSpeakerChecker.ts`        | `checkNextSpeaker()`               |
| **CLI UI层**       | `packages/cli/src/ui/hooks/useGeminiStream.ts`         | `useGeminiStream()`                |

---

## 结语

Gemini CLI 的 Agent Loop 是一个精心设计的**多层反馈控制系统**。它通过：

1. **精确的系统提示词**引导LLM的行为模式
2. **智能的上下文注入**提供必要的信息
3. **统一的事件处理**响应不同类型的LLM输出
4. **多层决策机制**保证安全性和效率

这套架构既保证了Agent的**自主性**（能够独立完成复杂任务），又保证了**可控性**（用户可以在关键点介入），是一个生产级Agent系统的优秀范例。
