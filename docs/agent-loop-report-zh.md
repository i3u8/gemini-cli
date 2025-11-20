# Gemini CLI Agent Loop 架构完整报告

## 概述

Gemini CLI 是一个基于 Google Gemini API 的智能命令行工具，其核心采用了精心设计的 Agent Loop（代理循环）架构。本报告详细阐述了该系统如何构建和管理 Agent Loop，包括主循环机制、工具调用调度、循环检测、状态管理等关键组件。

## 1. 架构总览

### 1.1 系统分层

Gemini CLI 采用清晰的三层架构：

```
┌─────────────────────────────────────┐
│   CLI 层 (packages/cli)              │
│   - 用户交互界面                     │
│   - 命令处理                         │
│   - 显示渲染                         │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│   核心层 (packages/core)             │
│   - Agent Loop 主循环                │
│   - API 客户端                       │
│   - 工具注册和执行                   │
│   - 状态管理                         │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│   工具层 (packages/core/src/tools)  │
│   - 文件系统操作                     │
│   - Shell 命令执行                   │
│   - Web 搜索和抓取                   │
│   - MCP 服务器集成                   │
└─────────────────────────────────────┘
```

### 1.2 核心组件

Agent Loop 的实现涉及以下核心组件：

1. **GeminiClient** - 主会话管理器
2. **GeminiChat** - API 通信层
3. **Turn** - 单轮对话管理
4. **CoreToolScheduler** - 工具调度器
5. **AgentExecutor** - 子代理执行器
6. **LoopDetectionService** - 循环检测服务

## 2. 主 Agent Loop 机制

### 2.1 对话主循环

主 Agent Loop 位于 `GeminiClient` 类中，通过 `sendMessageStream()` 方法实现：

```typescript
async *sendMessageStream(
  request: PartListUnion,
  signal: AbortSignal,
  prompt_id: string,
  turns: number = MAX_TURNS,
  isInvalidStreamRetry: boolean = false,
): AsyncGenerator<ServerGeminiStreamEvent, Turn>
```

**循环流程：**

1. **会话限制检查**
   - 检查是否超过最大会话轮数 (`MAX_SESSION_TURNS`)
   - 限制单次请求的最大轮数 (`MAX_TURNS = 100`)

2. **上下文窗口管理**
   - 估算请求令牌数
   - 检查是否会超出上下文窗口
   - 必要时触发历史压缩

3. **IDE 上下文注入**
   - 检测 IDE 模式是否启用
   - 注入编辑器上下文（活动文件、光标位置、选中文本等）
   - 支持增量更新以减少令牌消耗

4. **循环检测**
   - 在每轮开始前调用 `loopDetector.turnStarted()`
   - 检测是否陷入无效循环

5. **模型路由**
   - 根据路由策略选择合适的模型
   - 实现模型粘性（sequence stickiness）
   - 支持模型间切换

6. **流式处理**
   - 通过 AsyncGenerator 逐事件处理响应
   - 实时更新循环检测状态
   - 处理各类事件（内容、工具调用、错误等）

7. **递归续写机制**
   - 当模型未完成输出时，自动发送 "Please continue" 请求
   - Next Speaker Check：通过辅助模型判断对话是否应继续
   - 递归调用自身处理后续轮次

### 2.2 递归调用示例

```typescript
// 在需要时递归调用自身继续对话
if (nextSpeakerCheck?.next_speaker === 'model') {
  const nextRequest = [{ text: 'Please continue.' }];
  yield* this.sendMessageStream(
    nextRequest,
    signal,
    prompt_id,
    boundedTurns - 1,  // 递减剩余轮数
  );
}
```

这种递归设计确保了：
- **自动续写**：模型可以继续未完成的长响应
- **多轮推理**：支持复杂任务的多步骤执行
- **安全终止**：通过 `boundedTurns` 防止无限递归

## 3. 单轮对话处理（Turn）

`Turn` 类负责管理单个对话轮次的完整生命周期：

### 3.1 Turn 的执行流程

```typescript
async *run(
  model: string,
  req: PartListUnion,
  signal: AbortSignal,
): AsyncGenerator<ServerGeminiStreamEvent>
```

**处理步骤：**

1. **发送请求到 Gemini API**
   ```typescript
   const responseStream = await this.chat.sendMessageStream(
     model,
     { message: req, config: { abortSignal: signal } },
     this.prompt_id,
   );
   ```

2. **流式事件处理**
   - `RETRY` 事件：API 重试通知
   - `Thought` 事件：模型的思考过程
   - `Content` 事件：生成的文本内容
   - `FunctionCall` 事件：工具调用请求
   - `Citation` 事件：引用信息
   - `Finished` 事件：响应完成

3. **工具调用管理**
   ```typescript
   const functionCalls = resp.functionCalls ?? [];
   for (const fnCall of functionCalls) {
     const event = this.handlePendingFunctionCall(fnCall);
     if (event) {
       yield event;
     }
   }
   ```

4. **错误处理**
   - 捕获 API 错误并友好化
   - 处理取消信号
   - 上报错误用于监控

### 3.2 事件类型系统

系统定义了完整的事件类型枚举：

```typescript
export enum GeminiEventType {
  Content = 'content',                    // 内容块
  ToolCallRequest = 'tool_call_request',  // 工具调用请求
  ToolCallResponse = 'tool_call_response',// 工具执行响应
  ToolCallConfirmation = 'tool_call_confirmation', // 工具确认
  UserCancelled = 'user_cancelled',       // 用户取消
  Error = 'error',                        // 错误
  ChatCompressed = 'chat_compressed',     // 历史压缩
  Thought = 'thought',                    // 思考过程
  MaxSessionTurns = 'max_session_turns',  // 达到最大轮数
  Finished = 'finished',                  // 完成
  LoopDetected = 'loop_detected',         // 检测到循环
  Citation = 'citation',                  // 引用
  Retry = 'retry',                        // 重试
  ContextWindowWillOverflow = 'context_window_will_overflow', // 上下文溢出
  InvalidStream = 'invalid_stream',       // 无效流
  ModelInfo = 'model_info',               // 模型信息
}
```

## 4. 工具调用调度系统

### 4.1 CoreToolScheduler 架构

`CoreToolScheduler` 是工具调用的核心调度器，采用状态机模式管理工具的生命周期：

**工具调用状态转换图：**

```
             ┌──────────────┐
             │   Validating │ ◄─── 初始状态
             └──────┬───────┘
                    │
                    ▼
        ┌───────────────────┐
        │ Awaiting Approval │ ◄─── 需要用户确认
        └─────┬─────────────┘
              │ approved/rejected
              ▼
         ┌──────────┐
         │ Scheduled│
         └────┬─────┘
              │
              ▼
         ┌──────────┐
         │ Executing│
         └────┬─────┘
              │
       ┌──────┴──────┐
       │             │
       ▼             ▼
  ┌─────────┐   ┌────────┐
  │ Success │   │  Error │
  └─────────┘   └────────┘
```

### 4.2 工具调用流程

1. **工具调用验证**
   ```typescript
   async validateToolCall(
     request: ToolCallRequestInfo,
     signal: AbortSignal
   ): Promise<void>
   ```
   - 检查工具是否存在
   - 验证参数格式
   - 创建工具调用实例

2. **确认机制**
   - 根据 Approval Mode 决定是否需要确认
   - **YOLO 模式**：自动批准所有工具
   - **DEFAULT 模式**：写操作需要确认
   - **PARANOID 模式**：所有操作都需要确认

3. **工具执行**
   ```typescript
   async executeToolCall(
     toolCall: ScheduledToolCall,
     signal: AbortSignal
   ): Promise<void>
   ```
   - 在沙箱环境中执行（如果启用）
   - 捕获实时输出
   - 处理长时间运行的命令
   - 支持取消操作

4. **输出处理**
   - 截断过长的输出
   - 保存完整输出到文件
   - 提供分页读取指导

### 4.3 批量工具调度

支持并行执行多个工具调用：

```typescript
async scheduleAndExecuteAllTools(
  requests: ToolCallRequestInfo[],
  signal: AbortSignal
): Promise<void>
```

**特性：**
- **并发执行**：独立工具可并行运行
- **依赖管理**：自动处理工具间依赖
- **批量确认**：一次性展示所有待确认工具
- **原子性**：整批失败或成功

## 5. 循环检测机制

循环检测是防止 Agent 陷入无效循环的关键机制。

### 5.1 LoopDetectionService 架构

该服务实现了三层检测机制：

#### 层次 1：工具调用循环检测

**检测算法：**
```typescript
private checkToolCallLoop(toolCall: { name: string; args: object }): boolean {
  const key = this.getToolCallKey(toolCall);  // SHA256 哈希
  if (this.lastToolCallKey === key) {
    this.toolCallRepetitionCount++;
  } else {
    this.lastToolCallKey = key;
    this.toolCallRepetitionCount = 1;
  }
  return this.toolCallRepetitionCount >= TOOL_CALL_LOOP_THRESHOLD; // 5次
}
```

**特点：**
- 使用内容哈希比较工具调用
- 检测连续重复的完全相同的工具调用
- 阈值：5次连续重复触发

#### 层次 2：内容循环检测

**检测算法：**
```typescript
private checkContentLoop(content: string): boolean {
  // 1. 排除代码块、表格等结构化内容
  // 2. 使用滑动窗口分析内容块
  // 3. 通过哈希检测重复模式
  // 4. 计算重复密度
}
```

**智能过滤：**
- 跳过代码块内容（避免误报）
- 排除 Markdown 表格、列表、标题
- 识别分隔线等格式元素

**检测逻辑：**
1. 将内容分成固定大小的块（50字符）
2. 对每个块计算 SHA256 哈希
3. 记录每个哈希出现的位置
4. 当同一块出现 10 次且平均距离小于 250 字符时触发

#### 层次 3：基于 LLM 的高级检测

这是最智能的检测层，使用另一个 LLM 模型来判断对话是否陷入循环：

**触发条件：**
- 对话轮数超过 30 轮
- 按动态间隔检查（默认每 3 轮）

**检测 Prompt：**
```
你是一个专门识别对话式 AI 何时陷入非生产状态的诊断代理。
分析提供的对话历史，判断助手是否停止了有意义的进展。

非生产状态的特征：
1. 重复动作：重复相同的工具调用或对话响应
2. 认知循环：无法确定下一步，反复询问相同问题
3. 区分增量进展和真正的循环
```

**置信度调节：**
- 置信度 > 0.9：可能是循环，进行二次确认
- 使用主模型进行 Double Check
- 两个模型都确认才判定为循环

**动态检查间隔：**
```typescript
private updateCheckInterval(confidence: number): void {
  if (confidence > 0.7) {
    this.llmCheckInterval = MAX_LLM_CHECK_INTERVAL; // 15轮
  } else if (confidence > 0.5) {
    this.llmCheckInterval = DEFAULT_LLM_CHECK_INTERVAL; // 3轮
  } else {
    this.llmCheckInterval = MIN_LLM_CHECK_INTERVAL; // 5轮
  }
}
```

### 5.2 循环处理策略

当检测到循环时：

1. **立即中止当前操作**
   ```typescript
   if (this.loopDetector.addAndCheck(event)) {
     yield { type: GeminiEventType.LoopDetected };
     controller.abort();
     return turn;
   }
   ```

2. **通知用户**
   - 显示循环检测提示
   - 提供禁用选项（用于误报场景）

3. **记录遥测**
   - 记录循环类型
   - 记录触发时机和上下文

4. **清理状态**
   - 重置循环检测器
   - 清理挂起的工具调用

## 6. 子代理系统（AgentExecutor）

Gemini CLI 支持嵌套的子代理执行，用于处理复杂的自主任务。

### 6.1 AgentExecutor 架构

`AgentExecutor` 实现了独立的 Agent Loop：

```typescript
async run(inputs: AgentInputs, signal: AbortSignal): Promise<OutputObject> {
  while (true) {
    // 检查终止条件
    const reason = this.checkTermination(startTime, turnCounter);
    if (reason) break;
    
    // 执行一轮
    const turnResult = await this.executeTurn(
      chat, currentMessage, tools, turnCounter++,
      combinedSignal, timeoutController.signal
    );
    
    // 处理结果
    if (turnResult.status === 'stop') {
      terminateReason = turnResult.terminateReason;
      finalResult = turnResult.finalResult;
      break;
    }
    
    currentMessage = turnResult.nextMessage;
  }
  
  // 尝试恢复（如果超时或达到限制）
  if (terminateReason !== AgentTerminateMode.GOAL) {
    const recoveryResult = await this.executeFinalWarningTurn(...);
    if (recoveryResult !== null) {
      terminateReason = AgentTerminateMode.GOAL;
      finalResult = recoveryResult;
    }
  }
  
  return { result: finalResult, terminate_reason: terminateReason };
}
```

### 6.2 子代理特性

1. **独立工具注册表**
   - 每个子代理有独立的工具集
   - 工具隔离，防止权限泄露

2. **自动完成机制**
   - 必须调用 `complete_task` 工具标记完成
   - 协议违规检测

3. **超时和限制**
   - 最大运行时间（默认可配置）
   - 最大轮数限制
   - 超时后的恢复尝试（Grace Period）

4. **恢复机制**
   ```typescript
   private async executeFinalWarningTurn(
     chat: GeminiChat,
     tools: FunctionDeclaration[],
     turnCounter: number,
     reason: AgentTerminateMode,
     externalSignal: AbortSignal,
   ): Promise<string | null> {
     // 给子代理最后一次机会完成任务
     const recoveryMessage = {
       role: 'user',
       parts: [{ text: this.getFinalWarningMessage(reason) }]
     };
     
     // 有限时间的宽限期（1分钟）
     const graceTimeoutController = new AbortController();
     setTimeout(() => graceTimeoutController.abort(), GRACE_PERIOD_MS);
     
     const turnResult = await this.executeTurn(...);
     
     return turnResult.status === 'stop' && 
            turnResult.terminateReason === AgentTerminateMode.GOAL
       ? turnResult.finalResult
       : null;
   }
   ```

5. **嵌套支持**
   - 子代理可以调用更深层的子代理
   - Prompt ID 层次结构：`parent-agent-abc123`

## 7. 历史压缩机制

随着对话进行，上下文窗口会逐渐填满，需要压缩历史以继续对话。

### 7.1 ChatCompressionService

**压缩策略：**

1. **触发条件检查**
   ```typescript
   const estimatedRequestTokenCount = Math.floor(
     JSON.stringify(request).length / 4
   );
   const remainingTokenCount = 
     tokenLimit(model) - this.getChat().getLastPromptTokenCount();
   
   if (estimatedRequestTokenCount > remainingTokenCount * 0.95) {
     // 触发压缩或警告
   }
   ```

2. **智能压缩算法**
   - 保留最近的重要对话
   - 使用 LLM 生成对话摘要
   - 压缩早期历史但保留关键信息

3. **压缩状态**
   ```typescript
   enum CompressionStatus {
     COMPRESSED = 1,                              // 成功
     COMPRESSION_FAILED_INFLATED_TOKEN_COUNT,     // 失败：反而增加
     COMPRESSION_FAILED_TOKEN_COUNT_ERROR,        // 失败：计数错误
     NOOP,                                        // 无需压缩
   }
   ```

4. **压缩后处理**
   ```typescript
   if (info.compressionStatus === CompressionStatus.COMPRESSED) {
     if (newHistory) {
       this.chat = await this.startChat(newHistory);
       this.updateTelemetryTokenCount();
       this.forceFullIdeContext = true;  // 重新发送完整 IDE 上下文
     }
   }
   ```

## 8. 状态管理和取消机制

### 8.1 AbortController 架构

系统使用 `AbortController` 实现细粒度的取消控制：

```typescript
// 外部取消信号
const externalSignal = abortControllerRef.current.signal;

// 超时控制器
const timeoutController = new AbortController();
setTimeout(() => timeoutController.abort(), timeout);

// 组合信号
const combinedSignal = AbortSignal.any([
  externalSignal,
  timeoutController.signal
]);
```

**取消传播：**
- 用户取消 → 中止所有工具调用 → 中止 API 请求
- 超时 → 触发恢复机制 → 最终中止
- 取消时清理所有挂起状态

### 8.2 状态同步

使用 React Hooks（CLI 层）管理 UI 状态：

```typescript
const [isResponding, setIsResponding] = useState<boolean>(false);
const [thought, setThought] = useState<ThoughtSummary | null>(null);
const [toolCalls, ...] = useReactToolScheduler(...);

enum StreamingState {
  Idle,                      // 空闲
  Responding,                // 正在响应
  WaitingForConfirmation,    // 等待用户确认
}
```

## 9. 错误处理和恢复

### 9.1 错误分类

系统定义了详细的错误类型：

```typescript
enum ToolErrorType {
  VALIDATION_ERROR,          // 参数验证错误
  EXECUTION_ERROR,           // 执行错误
  TIMEOUT_ERROR,             // 超时
  PERMISSION_DENIED,         // 权限拒绝
  CANCELLED_BY_USER,         // 用户取消
}
```

### 9.2 重试机制

**API 级别重试：**
```typescript
const result = await retryWithBackoff(apiCall, {
  onPersistent429: async (authType, error) => {
    await handleFallback(config, model, authType, error);
  },
  authType: config.getContentGeneratorConfig()?.authType,
});
```

**流级别重试：**
- 检测到无效流 → 自动注入 "Please continue"
- 最多重试 2 次
- 记录重试遥测

**Fallback 机制：**
- Preview Model 失败 → 回退到稳定模型
- API 配额错误 → 自动切换认证方式或模型

### 9.3 错误报告

```typescript
await reportError(
  error,
  'Error when talking to Gemini API',
  contextForReport,
  'Turn.run-sendMessageStream'
);
```

收集信息：
- 错误堆栈
- 对话上下文
- 模型和配置信息
- 用于调试和监控

## 10. 遥测和可观测性

### 10.1 遥测事件

系统记录全面的遥测数据：

```typescript
// 用户 Prompt
logUserPrompt(config, new UserPromptEvent(
  promptId,
  messageSenderType,
  userInput,
  tokensUsed
));

// 工具调用
logToolCall(config, new ToolCallEvent(
  toolName,
  promptId,
  durationMs,
  outcome,
  errorType
));

// 循环检测
logLoopDetected(config, new LoopDetectedEvent(
  loopType,
  promptId
));

// Agent 执行
logAgentStart(config, new AgentStartEvent(agentId, agentName));
logAgentFinish(config, new AgentFinishEvent(
  agentId,
  agentName,
  durationMs,
  terminateReason,
  turnCount
));
```

### 10.2 OpenTelemetry 集成

支持 OpenTelemetry 追踪：

```typescript
await runInDevTraceSpan('tool-execution', async () => {
  return await tool.execute(invocation, signal);
});
```

**追踪信息：**
- Span ID 和 Trace ID
- 工具调用链
- 性能指标
- 错误追踪

## 11. CLI 层集成

### 11.1 useGeminiStream Hook

CLI 层通过 React Hook 与核心层交互：

```typescript
const [isResponding, setIsResponding] = useState<boolean>(false);

// 提交查询
const handleSubmit = async (query: PartListUnion) => {
  const promptId = generatePromptId();
  const abortController = new AbortController();
  
  // 记录用户输入
  logUserPrompt(config, new UserPromptEvent(...));
  
  // 调用核心层流式 API
  const streamGenerator = geminiClient.sendMessageStream(
    query,
    abortController.signal,
    promptId
  );
  
  // 处理流式事件
  for await (const event of streamGenerator) {
    switch (event.type) {
      case GeminiEventType.Content:
        // 更新 UI 显示内容
        break;
      case GeminiEventType.ToolCallRequest:
        // 调度工具调用
        await scheduleToolCalls([event.value], signal);
        break;
      case GeminiEventType.LoopDetected:
        // 显示循环检测 UI
        break;
      // ... 处理其他事件
    }
  }
};
```

### 11.2 工具调用 UI 流程

```
用户提交查询
    ↓
收到 ToolCallRequest 事件
    ↓
CoreToolScheduler 验证工具
    ↓
需要确认？
    ├─ Yes → 显示确认 UI → 等待用户响应
    └─ No  → 直接执行
         ↓
    显示执行状态（进度、输出）
         ↓
    收到 ToolCallResponse 事件
         ↓
    提交响应回 API
         ↓
    继续下一轮对话
```

## 12. 性能优化

### 12.1 增量上下文更新

**IDE 上下文增量更新：**
```typescript
private getIdeContextParts(forceFullContext: boolean): {
  contextParts: string[];
  newIdeContext: IdeContext | undefined;
} {
  if (forceFullContext || !this.lastSentIdeContext) {
    // 发送完整上下文
    return { contextParts: fullContext, newIdeContext };
  } else {
    // 计算增量
    const delta = {
      changes: {
        filesOpened: [...],
        filesClosed: [...],
        activeFileChanged: {...},
        cursorMoved: {...}
      }
    };
    return { contextParts: deltaContext, newIdeContext };
  }
}
```

**优势：**
- 减少令牌消耗
- 加快请求速度
- 保持上下文同步

### 12.2 输出截断和分页

对于长输出自动截断并保存到文件：

```typescript
async function truncateAndSaveToFile(
  content: string,
  callId: string,
  projectTempDir: string,
  threshold: number,
  truncateLines: number
): Promise<{ content: string; outputFile?: string }>
```

**策略：**
- 超过阈值的输出保存到文件
- 返回截断版本（头部 + 尾部）
- 提供 `ReadFile` 工具读取完整内容的指导

### 12.3 模型路由优化

**粘性路由（Sticky Routing）：**
```typescript
if (this.currentSequenceModel) {
  modelToUse = this.currentSequenceModel;
} else {
  const router = await this.config.getModelRouterService();
  const decision = await router.route(routingContext);
  modelToUse = decision.model;
  this.currentSequenceModel = modelToUse; // 锁定模型
}
```

**好处：**
- 保持对话连贯性
- 避免模型切换开销
- 更好的成本控制

## 13. 安全和沙箱

### 13.1 工具执行沙箱

系统支持多种沙箱机制：

1. **macOS Seatbelt**
   - 系统级沙箱
   - 限制文件系统访问
   - 限制网络连接

2. **Docker/Podman 容器**
   - 完全隔离的执行环境
   - 资源限制
   - 网络隔离

3. **受信任文件夹**
   - 配置允许的文件夹
   - 路径遍历防护
   - 细粒度权限控制

### 13.2 工具安全验证

```typescript
static async validateTools(
  toolRegistry: ToolRegistry,
  agentName: string
): Promise<void> {
  for (const tool of toolRegistry.getTools()) {
    if (!tool.safeForNonInteractiveUse) {
      throw new Error(
        `Tool '${tool.name}' is not safe for non-interactive use ` +
        `in agent '${agentName}'`
      );
    }
  }
}
```

## 14. 配置和扩展性

### 14.1 配置系统

通过 `settings.json` 和 `GEMINI.md` 配置：

```json
{
  "model": "gemini-2.0-flash-exp",
  "approvalMode": "default",
  "tools": {
    "enabled": ["ReadFile", "WriteFile", "Shell", "WebSearch"]
  },
  "agent": {
    "maxTurns": 100,
    "maxTimeMinutes": 30
  },
  "loopDetection": {
    "enabled": true,
    "toolCallThreshold": 5,
    "contentChunkSize": 50
  }
}
```

### 14.2 自定义工具

系统支持注册自定义工具：

```typescript
interface DeclarativeTool {
  name: string;
  description: string;
  inputSchema: Schema;
  safeForNonInteractiveUse: boolean;
  
  build(config: Config): AnyDeclarativeTool;
  
  execute(
    invocation: AnyToolInvocation,
    signal: AbortSignal
  ): Promise<ToolResult>;
  
  shouldConfirmExecute(
    params: Record<string, unknown>,
    signal: AbortSignal
  ): Promise<ToolCallConfirmationDetails | false>;
}
```

### 14.3 MCP 协议支持

支持 Model Context Protocol (MCP) 服务器：

```typescript
// 注册 MCP 服务器
await config.registerMcpServer({
  name: 'filesystem',
  command: 'mcp-server-filesystem',
  args: ['--root', '/workspace']
});
```

## 15. 最佳实践和设计原则

### 15.1 设计原则

1. **关注点分离**
   - CLI 层负责 UI
   - Core 层负责业务逻辑
   - Tools 层负责具体执行

2. **异步优先**
   - 所有 I/O 操作异步化
   - 使用 AsyncGenerator 实现流式处理
   - 避免阻塞主线程

3. **错误即数据**
   - 错误作为正常流程的一部分
   - 详细的错误类型和上下文
   - 友好的错误消息

4. **可测试性**
   - 依赖注入
   - Mock 友好的接口
   - 集成测试覆盖关键路径

### 15.2 Agent Loop 最佳实践

1. **设置合理的限制**
   - 最大轮数防止无限循环
   - 超时机制保证响应性
   - 上下文窗口管理

2. **启用循环检测**
   - 三层检测机制
   - 允许用户禁用（处理误报）
   - 记录遥测用于改进

3. **优雅降级**
   - Fallback 到稳定模型
   - 恢复机制给予最后机会
   - 清晰的错误提示

4. **用户控制**
   - 随时可取消
   - 透明的状态展示
   - 灵活的确认模式

## 16. 总结

Gemini CLI 的 Agent Loop 架构是一个高度工程化的系统，具有以下特点：

### 核心优势

1. **健壮性**
   - 多层错误处理
   - 循环检测和防护
   - 自动恢复机制

2. **灵活性**
   - 支持多种模型
   - 可扩展的工具系统
   - 灵活的确认策略

3. **性能**
   - 流式响应
   - 增量上下文更新
   - 智能历史压缩

4. **可观测性**
   - 全面的遥测
   - OpenTelemetry 集成
   - 详细的调试日志

### 技术亮点

1. **递归式多轮对话**
   - 自动续写机制
   - Next Speaker Check
   - 轮数限制保护

2. **智能循环检测**
   - 三层检测机制
   - 基于 LLM 的高级检测
   - 动态调节检查频率

3. **嵌套子代理**
   - 独立的执行环境
   - 恢复和容错
   - 层次化的 Prompt ID

4. **工具调用调度**
   - 状态机管理
   - 批量并发执行
   - 细粒度的取消控制

### 未来展望

该架构为未来扩展提供了坚实的基础：

- 更多的工具和集成
- 增强的 Agent 自主性
- 多 Agent 协作
- 更智能的资源管理
- 跨会话的学习和记忆

---

**文档版本：** 1.0  
**生成日期：** 2025年  
**仓库：** google/gemini-cli
