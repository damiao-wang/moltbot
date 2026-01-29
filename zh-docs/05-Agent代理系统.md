# Agent 代理系统设计

本文档详细介绍 Moltbot Agent 系统的架构设计、执行流程和工具系统。

## 系统架构

Agent 系统是 Moltbot 的智能核心，负责 LLM 交互和工具执行。

```
┌─────────────────────────────────────────────────────────────────┐
│                    Agent 执行引擎层                              │
│  (pi-embedded-runner/*.ts - 核心运行器)                         │
├─────────────────────────────────────────────────────────────────┤
│           事件订阅与消息处理层 (pi-embedded-subscribe)           │
│  - 事件处理器 (handlers.*)                                      │
│  - 流式消息累积 (block-chunker)                                 │
│  - 工具结果处理 (tools.ts)                                      │
├─────────────────────────────────────────────────────────────────┤
│              工具系统层 (pi-tools.ts & bash-tools.ts)            │
│  - 工具定义适配器                                               │
│  - 工具策略管理                                                  │
│  - 执行工具 (bash execution)                                    │
├─────────────────────────────────────────────────────────────────┤
│           认证与模型选择层 (Auth & Model Resolution)             │
│  - 认证配置管理 (auth-profiles/)                                │
│  - 模型选择与回退                                               │
├─────────────────────────────────────────────────────────────────┤
│              会话管理与持久化层 (Session Management)              │
│  - 会话缓存管理                                                  │
│  - 会话写入锁机制                                               │
├─────────────────────────────────────────────────────────────────┤
│        系统提示与上下文构建层 (Bootstrap & System Prompt)        │
│  - 引导文件加载                                                  │
│  - 系统提示构建                                                  │
│  - 上下文压缩                                                    │
└─────────────────────────────────────────────────────────────────┘
```

## 核心执行流程

### 执行入口点

**文件**: `src/agents/pi-embedded-runner/run.ts`

```typescript
export async function runEmbeddedPiAgent(
  params: RunEmbeddedPiAgentParams,
): Promise<EmbeddedPiRunResult>
```

### 执行步骤

```
1. 会话隔离
   └─ resolveSessionLane() / resolveGlobalLane()

2. 模型解析
   └─ resolveModel(provider, modelId, agentDir, config)

3. 上下文守卫评估
   ├─ 检查上下文窗口大小
   └─ 验证最小令牌要求

4. 认证配置解析
   ├─ 加载认证配置文件
   └─ 解析认证配置顺序

5. 工具初始化
   └─ createMoltbotCodingTools()

6. 尝试执行循环
   ├─ 处理认证回退
   └─ 思考级别降级

7. 结果收集与返回
```

## 工具系统

### 工具分类

#### 1. 编码工具 (`createMoltbotCodingTools`)

来源: pi-coding-agent 库
- `read` - 读取文件
- `write` - 写入文件
- `edit` - 编辑文件

#### 2. Moltbot 特定工具 (`createMoltbotTools`)

| 工具名称 | 文件位置 | 功能 |
|---------|--------|------|
| `browser` | tools/browser-tool.ts | 浏览器控制 |
| `canvas` | tools/canvas-tool.ts | Canvas 图形操作 |
| `image` | tools/image-tool.ts | 图像生成/处理 |
| `web_search` | tools/web-tools.ts | 网络搜索 |
| `web_fetch` | tools/web-tools.ts | 网页获取 |
| `message` | tools/message-tool.ts | 消息发送（跨渠道）|
| `sessions_send` | tools/sessions-send-tool.ts | 会话间消息 |
| `sessions_spawn` | tools/sessions-spawn-tool.ts | 生成子代理 |
| `gateway` | tools/gateway-tool.ts | 网关操作 |
| `nodes` | tools/nodes-tool.ts | 节点管理 |
| `cron` | tools/cron-tool.ts | 定时任务 |
| `agents_list` | tools/agents-list-tool.ts | 列举代理 |
| `tts` | tools/tts-tool.ts | 文本转语音 |

#### 3. 执行工具 (`createExecTool`)

**文件**: `src/agents/bash-tools.exec.ts`

**功能**: Shell 命令执行

**特性**:
- 审批机制 (`requiresExecApproval()`)
- 沙箱隔离
- 后台运行支持
- 输出限制（默认 200K 字符）
- 超时控制

#### 4. 进程工具 (`createProcessTool`)

**文件**: `src/agents/bash-tools.process.ts`

**功能**: 长期进程管理
- 进程注册表
- 会话 stdin 管理
- PTY 光标位置

### 工具策略系统

**文件**: `src/agents/tool-policy.ts`

```typescript
// 工具允许列表解析
filterToolsByPolicy(tools, policy) -> AnyAgentTool[]

// 策略层级（从高到低）:
1. 会话级别 (session-specific)
2. 子代理级别 (subagent-specific)
3. 渠道级别 (channel-level via group)
4. 全局级别 (global defaults)
```

## 认证配置系统

### 认证配置结构

**目录**: `src/agents/auth-profiles/`

**配置文件存储位置**:
```
~/.clawdbot/agents/<agentId>/auth-store.json
```

**数据结构**:
```typescript
export type AuthProfileStore = {
  version: number;
  profiles: Record<string, AuthProfileCredential>;
  order?: Record<string, string[]>;           // 按代理的配置顺序
  lastGood?: Record<string, string>;          // 最后成功的配置
  usageStats?: Record<string, ProfileUsageStats>;
};

export type AuthProfileCredential =
  | ApiKeyCredential      // 静态 API 密钥
  | TokenCredential       // Bearer 令牌
  | OAuthCredential;      // OAuth 凭证
```

### 认证配置解析流程

**文件**: `src/agents/auth-profiles/order.ts`

**顺序优先级**（按降序）:
1. 用户显式指定的配置
2. 配置文件中的 `auth.order[provider]`
3. 上次成功的配置 (lastGood)
4. 存储中按使用情况排序

### 冷却与错误跟踪

**文件**: `src/agents/auth-profiles/usage.ts`

**失败原因分类**:
```typescript
"auth"       // 认证失败
"format"     // API 格式错误
"rate_limit" // 速率限制
"billing"    // 计费问题
"timeout"    // 超时
"unknown"    // 未知错误
```

**冷却机制**:
- 冷却时间: 5-30 分钟（取决于失败类型）
- `isProfileInCooldown()` 检查冷却状态
- `markAuthProfileFailure()` 标记失败

## 模型选择与回退

### 模型解析

**文件**: `src/agents/model-selection.ts`

```typescript
// 解析模型引用 "provider/model"
parseModelRef(raw, defaultProvider): ModelRef | null

// 示例:
"anthropic/claude-opus-4-5"
  -> { provider: "anthropic", model: "claude-opus-4-5" }

"opus-4.5" (with defaultProvider="anthropic")
  -> { provider: "anthropic", model: "claude-opus-4-5" }
```

### 模型别名系统

```typescript
// 配置示例:
agents.defaults.models:
  "anthropic/claude-opus-4-5":
    alias: "main"
  "openai/gpt-4":
    alias: "fast"

// 使用:
"main" -> { provider: "anthropic", model: "claude-opus-4-5" }
```

### 回退策略

当主模型失败时:
1. 切换认证配置（同一提供商的其他密钥）
2. 降级思考级别 (high -> low -> off)
3. 触发提供商回退

**配置示例**:
```yaml
agents.defaults.model:
  fallbacks:
    - openai/gpt-4
    - google/gemini-2.0-flash
```

## 会话管理

### 会话类型

**文件**: `src/agents/agent-scope.ts`

**会话密钥格式**:
```
<agent-id>:<session-id>
```

**示例**:
```
main:telegram:group:12345:topic:67890
default:discord:guild:channel:id
```

### 会话状态文件

**存储位置**:
```
~/.clawdbot/sessions/
  - <sessionId>.jsonl (新格式 - 行式 JSON)
  - <sessionId>.json  (旧格式 - 单个 JSON)
```

### 会话写入锁

**文件**: `src/agents/session-write-lock.ts`

```typescript
// 防止并发写入冲突
const releaseLock = await acquireSessionWriteLock(sessionId);
try {
  // ... agent execution ...
} finally {
  releaseLock();
}
```

## 事件流与消息处理

### 事件订阅系统

**文件**: `src/agents/pi-embedded-subscribe.ts`

**事件类型**:
```typescript
type EmbeddedPiSubscribeEvent =
  | "message_start"           // 助手开始回复
  | "message_update"          // 流式文本片段
  | "message_end"             // 回复完成
  | "tool_execution_start"    // 工具开始执行
  | "tool_execution_update"   // 工具中间结果
  | "tool_execution_end"      // 工具执行完成
  | "agent_start"             // Agent 运行开始
  | "auto_compaction_start"   // 压缩开始
  | "auto_compaction_end"     // 压缩完成
  | "agent_end";              // Agent 运行结束
```

### 消息流处理

**特性**:
- 增量文本积累 (`deltaBuffer`)
- 代码块检测与保留
- 推理模式处理 (on/off/stream)
- 块级答复处理 (block chunking)

## 系统提示构建

### 系统提示模式

**文件**: `src/agents/system-prompt.ts`

```typescript
export type PromptMode =
  | "full"      // 完整提示（主代理）
  | "minimal"   // 最小提示（子代理）
  | "none";     // 仅身份行（CLI 后端）
```

### 系统提示部分

构建的部分（按顺序）:
1. **身份** - Agent 名称和功能
2. **用户身份** - 所有者信息
3. **日期/时间** - 用户时区
4. **回复标签** - `[[reply_to_current]]` 等
5. **消息传递** - 渠道路由和工具
6. **技能** - 工作区 SKILL.md 文件
7. **内存** - memory_search/memory_get 指导
8. **文件操作** - read/write/edit 工具用法
9. **执行** - bash 工具指导
10. **文档** - Moltbot 文档链接

### 引导上下文文件

**文件**: `src/agents/bootstrap-files.ts`

**支持的文件类型**:
```
BOOTSTRAP.md    (所有会话)
BOOTSTRAP.*.md  (特定会话)
context/*.md    (上下文文件)
```

## 子代理系统

### 子代理生成

**工具**: `sessions_spawn`

```typescript
{
  agentId: "worker",           // 子代理 ID
  model?: "openai/gpt-4",      // 模型覆盖
  context?: "...",             // 初始提示
  sessionKey?: "...",          // 会话标识符
  waitForCompletion?: true,    // 等待完成
}
```

### 子代理工具策略

**特性**:
- 继承父代理的工具策略
- 支持子代理特定的覆盖
- 自动工具限制列表验证

## 性能优化

### 会话压缩

**文件**: `src/agents/compaction.ts`

**压缩触发器**:
- 上下文窗口不足
- 手动触发
- 自动阈值

**压缩策略**:
1. 识别可压缩的消息块
2. 生成摘要
3. 替换为压缩记录
4. 保留上下文

### 上下文窗口守卫

**文件**: `src/agents/context-window-guard.ts`

```typescript
evaluateContextWindowGuard(params: {
  info: ContextWindowInfo;
  warnBelowTokens: number;
  hardMinTokens: number;
}): ContextWindowGuard
```

## 错误处理与回退

### 故障分类

**文件**: `src/agents/failover-error.ts`

**故障原因**:
```typescript
"auth"              // 认证失败
"rate_limit"        // 速率限制
"billing"           // 计费错误
"context_overflow"  // 上下文溢出
"timeout"           // 超时
"unknown"           // 其他
```

### 错误检测函数

```typescript
isAuthErrorMessage(text): boolean
isRateLimitErrorMessage(text): boolean
isBillingErrorMessage(text): boolean
isContextOverflowError(text): boolean
isTimeoutErrorMessage(text): boolean
```

### 回退链

执行顺序:
1. 切换认证配置（同一提供商）
2. 降级思考级别
3. 触发提供商回退

## 返回结果类型

**文件**: `src/agents/pi-embedded-runner/types.ts`

```typescript
export type EmbeddedPiRunResult = {
  payloads?: Array<{
    text?: string;
    mediaUrl?: string;
    mediaUrls?: string[];
    replyToId?: string;
    isError?: boolean;
  }>;
  meta: EmbeddedPiRunMeta;
  didSendViaMessagingTool?: boolean;
  messagingToolSentTexts?: string[];
};

export type EmbeddedPiRunMeta = {
  durationMs: number;
  agentMeta?: EmbeddedPiAgentMeta;
  aborted?: boolean;
  error?: {
    kind: "context_overflow" | "compaction_failure" | "role_ordering" | "image_size";
    message: string;
  };
  stopReason?: string;
};
```

## 配置示例

### 多代理配置

```yaml
agents:
  list:
    - id: "main"
      default: true
      name: "Main Assistant"
      model: "anthropic/claude-opus-4-5"
      workspace: "./projects/main"

    - id: "worker"
      name: "Worker Agent"
      model: "openai/gpt-4"
      workspace: "./projects/worker"

  defaults:
    models:
      "anthropic/claude-opus-4-5":
        alias: "main"
```

### 认证配置

```yaml
models:
  providers:
    anthropic:
      auth: "api-key"
      apiKey: "${ANTHROPIC_API_KEY}"

    openai:
      auth: "api-key"
      apiKey: "${OPENAI_API_KEY}"
```

## 关键文件速查

| 功能 | 文件位置 |
|------|--------|
| Agent 主运行器 | `src/agents/pi-embedded-runner/run.ts` |
| 事件订阅 | `src/agents/pi-embedded-subscribe.ts` |
| 执行工具 | `src/agents/bash-tools.exec.ts` |
| 会话压缩 | `src/agents/compaction.ts` |
| 系统提示 | `src/agents/system-prompt.ts` |
| 认证配置 | `src/agents/auth-profiles/` |
| 工具策略 | `src/agents/tool-policy.ts` |
| 模型选择 | `src/agents/model-selection.ts` |

## 生命周期事件序列

```
1. runEmbeddedPiAgent() 入口
       ↓
2. 模型解析 + 认证设置
       ↓
3. createAgentSession()
       ↓
4. 构建系统提示 + 引导上下文
       ↓
5. createMoltbotCodingTools() 工具初始化
       ↓
6. runEmbeddedAttempt() 执行尝试
   │  ├─ streamSimple() 调用 LLM
   │  └─ 订阅事件流
       ↓
7. subscribeEmbeddedPiSession() 事件处理
   │  ├─ message_start → 流式开始
   │  ├─ message_update → 累积文本
   │  ├─ tool_execution_* → 工具处理
   │  └─ agent_end → 完成
       ↓
8. 收集结果 (EmbeddedPiRunResult)
       ↓
9. 返回调用者
```
