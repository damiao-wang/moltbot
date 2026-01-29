# Gateway 网关系统设计

本文档详细介绍 Moltbot Gateway 的架构设计、协议规范和实现细节。

## 系统架构

Gateway 是 Moltbot 的控制平面，提供 WebSocket RPC 服务，负责协调所有组件的通信。

```
┌─────────────────────────────────────────────────────────────────┐
│                      Gateway 系统架构                            │
├─────────────────────────────────────────────────────────────────┤
│  Server Layer (server.impl.ts)                                   │
│    ├─ 启动配置                                                   │
│    ├─ HTTP/WebSocket 服务器                                      │
│    └─ 运行时状态管理                                             │
├─────────────────────────────────────────────────────────────────┤
│  Protocol Layer (protocol/)                                      │
│    ├─ 帧定义 (frames.ts)                                        │
│    ├─ 类型系统 (types.ts, primitives.ts)                        │
│    └─ 验证与序列化                                               │
├─────────────────────────────────────────────────────────────────┤
│  RPC Method Layer (server-methods/)                              │
│    ├─ agent.ts - 智能体命令                                      │
│    ├─ chat.ts - 聊天处理                                        │
│    ├─ nodes.ts - 节点管理                                        │
│    ├─ channels.ts - 通道管理                                     │
│    └─ sessions.ts - 会话管理                                     │
├─────────────────────────────────────────────────────────────────┤
│  WebSocket Layer (ws-connection/)                                │
│    ├─ message-handler.ts - 消息处理核心                          │
│    ├─ ws-types.ts - 客户端类型                                   │
│    └─ health-state.ts - 状态管理                                 │
├─────────────────────────────────────────────────────────────────┤
│  Client Layer (client.ts)                                        │
│    └─ GatewayClient 类 - 双向通信                                │
└─────────────────────────────────────────────────────────────────┘
```

## 协议设计

### 帧类型定义

**文件**: `src/gateway/protocol/schema/frames.ts`

Gateway 定义了 4 种核心帧类型：

#### 1. RequestFrame（请求帧）

```typescript
{
  type: "req",
  id: string,           // UUID
  method: string,       // RPC 方法名
  params: Record<string, unknown>
}
```

#### 2. ResponseFrame（响应帧）

```typescript
{
  type: "res",
  id: string,           // 匹配请求 ID
  ok: boolean,
  payload?: unknown,    // 成功结果
  error?: ErrorShape,   // 失败信息
  meta?: Record<string, unknown>
}
```

#### 3. EventFrame（事件帧）

```typescript
{
  type: "event",
  event: string,        // 事件名
  payload: unknown,
  seq: number,          // 序列号
  stateVersion?: { presence?: number; health?: number }
}
```

#### 4. HelloOk（握手响应）

```typescript
{
  type: "hello-ok",
  protocol: number,
  server: { version, commit, host, connId },
  features: { methods: string[], events: string[] },
  snapshot: Snapshot,
  auth?: { deviceToken, role, scopes, issuedAtMs },
  policy: { maxPayload, maxBufferedBytes, tickIntervalMs }
}
```

### 协议版本控制

- 版本定义在 `src/gateway/protocol/index.ts`
- 客户端支持 `minProtocol` 到 `maxProtocol` 范围协商
- 确保向后兼容性

### 验证机制

使用 AJV（JSON Schema 验证器）：

```typescript
const ajv = new AjvPkg({
  allErrors: true,
  strict: false,
  removeAdditional: false,
});

export const validateConnectParams = ajv.compile<ConnectParams>(ConnectParamsSchema);
export const validateRequestFrame = ajv.compile<RequestFrame>(RequestFrameSchema);
export const validateResponseFrame = ajv.compile<ResponseFrame>(ResponseFrameSchema);
export const validateEventFrame = ajv.compile<EventFrame>(EventFrameSchema);
```

## RPC 机制

### 请求-响应循环

**客户端发送** (`src/gateway/client.ts`):

```typescript
void this.request<HelloOk>("connect", params)
  .then((helloOk) => {
    const authInfo = helloOk?.auth;
    if (authInfo?.deviceToken && this.opts.deviceIdentity) {
      storeDeviceAuthToken({
        deviceId: this.opts.deviceIdentity.deviceId,
        role: authInfo.role ?? role,
        token: authInfo.deviceToken,
      });
    }
  });
```

**关键特性**：
- 每个请求有唯一 UUID
- 使用 Promise 回调机制管理待处理请求
- 支持多段响应（`expectFinal`）

### 服务器处理流程

**文件**: `src/gateway/server/ws-connection/message-handler.ts`

```
步骤 1: 解析与验证
  ↓
步骤 2: 握手认证（首个请求必须是 connect）
  ↓
步骤 3: RPC 分发
  ↓
步骤 4: 授权检查
  ↓
步骤 5: 方法执行
  ↓
步骤 6: 响应返回
```

### 授权层级

```typescript
const ADMIN_SCOPE = "operator.admin";
const READ_SCOPE = "operator.read";
const WRITE_SCOPE = "operator.write";
const APPROVALS_SCOPE = "operator.approvals";
const PAIRING_SCOPE = "operator.pairing";

// 方法分类
const APPROVAL_METHODS = new Set(["exec.approval.request", "exec.approval.resolve"]);
const NODE_ROLE_METHODS = new Set([...]);
const PAIRING_METHODS = new Set([...]);
```

### RPC 方法目录

| 类别 | 方法 | 说明 |
|------|------|------|
| 智能体 | `agent.run`, `agent.wait`, `agents.list` | Agent 执行与管理 |
| 聊天 | `chat.send`, `chat.history`, `chat.abort` | 聊天处理 |
| 节点 | `node.list`, `node.describe`, `node.invoke` | 节点管理 |
| 会话 | `sessions.list`, `sessions.preview`, `sessions.patch` | 会话管理 |
| 通道 | `channels.status`, `channels.logout`, `talk.mode` | 通道管理 |
| 模型 | `models.list` | 模型列表 |
| 技能 | `skills.status`, `skills.install`, `skills.update` | 技能管理 |
| 配置 | `config.get`, `config.set`, `config.patch` | 配置管理 |
| 定时 | `cron.list`, `cron.add`, `cron.run` | 定时任务 |
| 系统 | `health`, `logs.tail`, `status` | 系统状态 |

## 消息序列化与传输

### JSON 序列化

所有消息使用 JSON 格式：

```typescript
// 发送
const send = (obj: unknown) => {
  try {
    socket.send(JSON.stringify(obj));
  } catch {
    /* ignore */
  }
};

// 接收
socket.on("message", async (data) => {
  const text = rawDataToString(data);
  const parsed = JSON.parse(text);
});
```

### 缓冲区管理

```typescript
// src/gateway/server-constants.ts
const MAX_PAYLOAD_BYTES = 25 * 1024 * 1024;  // 25MB
const MAX_BUFFERED_BYTES: number;             // 缓冲区限制
const TICK_INTERVAL_MS = 30_000;              // 心跳间隔

// 防止慢消费者被断开
if (c.socket.bufferedAmount > MAX_BUFFERED_BYTES) {
  if (opts?.dropIfSlow) continue;             // 丢弃高优先级事件
  c.socket.close(1008, "slow consumer");      // 断开连接
}
```

## 状态管理

### 状态版本控制

**文件**: `src/gateway/server/health-state.ts`

```typescript
let presenceVersion = 1;    // 在线状态版本
let healthVersion = 1;      // 系统健康状态版本
let healthCache: HealthSummary | null = null;

export function buildGatewaySnapshot(): Snapshot {
  return {
    presence: listSystemPresence(),
    health: emptyHealth,
    stateVersion: {
      presence: presenceVersion,
      health: healthVersion
    },
    uptimeMs: Math.round(process.uptime() * 1000),
    configPath: CONFIG_PATH,
    stateDir: STATE_DIR,
  };
}

export async function refreshGatewayHealthSnapshot(opts?: { probe?: boolean }) {
  if (!healthRefresh) {
    healthRefresh = (async () => {
      const snap = await getHealthSnapshot({ probe: opts?.probe });
      healthCache = snap;
      healthVersion += 1;  // 递增版本
      if (broadcastHealthUpdate) {
        broadcastHealthUpdate(snap);
      }
      return snap;
    })();
  }
  return healthRefresh;
}
```

**版本号用途**：
- 在事件帧中携带 `stateVersion`
- 客户端跟踪状态变化
- 增量同步优化

### 广播机制

**文件**: `src/gateway/server-broadcast.ts`

```typescript
export function createGatewayBroadcaster(params: { clients: Set<GatewayWsClient> }) {
  let seq = 0;
  const broadcast = (
    event: string,
    payload: unknown,
    opts?: {
      dropIfSlow?: boolean;
      stateVersion?: { presence?: number; health?: number };
    },
  ) => {
    const eventSeq = ++seq;  // 全局序列号
    const frame = JSON.stringify({
      type: "event",
      event,
      payload,
      seq: eventSeq,
      stateVersion: opts?.stateVersion,
    });

    for (const c of params.clients) {
      if (!hasEventScope(c, event)) continue;  // 权限过滤

      const slow = c.socket.bufferedAmount > MAX_BUFFERED_BYTES;
      if (slow && opts?.dropIfSlow) continue;
      if (slow) {
        c.socket.close(1008, "slow consumer");
        continue;
      }

      c.socket.send(frame);
    }
  };
  return { broadcast };
}
```

**事件作用域保护**：
```typescript
const EVENT_SCOPE_GUARDS: Record<string, string[]> = {
  "exec.approval.requested": [APPROVALS_SCOPE],
  "device.pair.requested": [PAIRING_SCOPE],
  "node.pair.requested": [PAIRING_SCOPE],
};
```

## 连接生命周期

### 客户端连接流程

**1. WebSocket 打开**

```typescript
this.ws.on("open", () => {
  if (url.startsWith("wss://")) {
    const tlsError = this.validateTlsFingerprint();
    if (tlsError) {
      this.ws?.close(1008, tlsError.message);
      return;
    }
  }
  this.queueConnect();  // 发送握手
});
```

**2. 握手认证**

```typescript
private sendConnect() {
  const role = this.opts.role ?? "operator";
  const storedToken = loadDeviceAuthToken({...});

  const device = {
    id: this.opts.deviceIdentity.deviceId,
    publicKey: publicKeyRawBase64UrlFromPem(...),
    signature: signDevicePayload(...),
    signedAt: Date.now(),
    nonce: this.connectNonce,
  };

  const params: ConnectParams = {
    minProtocol: PROTOCOL_VERSION,
    maxProtocol: PROTOCOL_VERSION,
    client: {...},
    auth: { token: authToken, password: this.opts.password },
    device,
    role,
    scopes: this.opts.scopes ?? ["operator.admin"],
  };

  void this.request<HelloOk>("connect", params);
}
```

**3. 心跳监控**

```typescript
private lastTick: number | null = null;
private tickIntervalMs = 30_000;
// 每 30 秒发送一次 tick，检测静默断线
```

**4. 自动重连**

```typescript
private backoffMs = 1000;
// 指数退避策略
// 连接超时检测
```

### 服务器连接处理

**握手验证**:

```typescript
if (!client) {
  const isRequestFrame = validateRequestFrame(parsed);
  if (
    !isRequestFrame ||
    (parsed as RequestFrame).method !== "connect" ||
    !validateConnectParams((parsed as RequestFrame).params)
  ) {
    setCloseCause("invalid-handshake", {...});
    close(1008, "invalid handshake");
    return;
  }
}
```

## 错误处理

### 错误代码

**文件**: `src/gateway/protocol/schema/error-codes.ts`

```typescript
export const ErrorCodes = {
  INVALID_REQUEST: "INVALID_REQUEST",
  UNAUTHORIZED: "UNAUTHORIZED",
  INVALID_METHOD: "INVALID_METHOD",
  INTERNAL_ERROR: "INTERNAL_ERROR",
  NOT_FOUND: "NOT_FOUND",
  CONFLICT: "CONFLICT",
};

export type ErrorShape = {
  code: string;
  message: string;
  details?: unknown;
  retryable?: boolean;
};

export const errorShape = (code, message, details?) => ({
  code,
  message,
  details,
  retryable: code === "INTERNAL_ERROR",
});
```

### 关闭原因跟踪

```typescript
let closeCause: string | undefined;
let closeMeta: Record<string, unknown> = {};

const setCloseCause = (cause, meta?) => {
  if (!closeCause) closeCause = cause;  // 仅记录首次原因
  if (meta) closeMeta = { ...closeMeta, ...meta };
};
```

**常见关闭原因**：
- `invalid-handshake` - 握手失败
- `auth-failed` - 认证失败
- `slow consumer` - 缓冲区满
- `policy violation` - 违反协议策略
- `normal closure` - 正常关闭

## 关键文件映射

| 文件 | 行数 | 用途 |
|------|------|------|
| `server.impl.ts` | 585 | 服务器启动、配置、初始化 |
| `ws-connection/message-handler.ts` | 941 | 消息处理、请求分发、握手 |
| `client.ts` | 321 | 客户端 WebSocket 连接、RPC 调用 |
| `call.ts` | 150+ | 同步调用网关的辅助函数 |
| `protocol/index.ts` | 520 | 协议导出、验证器编译 |
| `server-broadcast.ts` | 80 | 事件广播、作用域过滤 |
| `server-methods.ts` | 200+ | 方法路由、授权、分发 |
| `server/health-state.ts` | 80 | 状态版本管理、快照 |

## 性能与可靠性

### 缓冲区管理策略

```typescript
if (c.socket.bufferedAmount > MAX_BUFFERED_BYTES) {
  if (opts?.dropIfSlow) continue;      // 丢弃可选事件
  else c.socket.close(1008, "slow consumer");  // 断开慢客户端
}
```

### 去重机制

```typescript
type DedupeEntry = {
  payload: unknown;
  expireAt: number;
};
dedupe: Map<string, DedupeEntry>;
```

### 连接超时策略

```typescript
// 握手超时
const connectTimer = setTimeout(() => {
  close(1008, "handshake timeout");
}, getHandshakeTimeoutMs());

// 心跳检测
if (Date.now() - this.lastTick > this.tickIntervalMs * 2) {
  this.scheduleReconnect();
}
```

## 核心设计原则

1. **基于 JSON 的 RPC 协议**：使用 UUID 关联请求-响应对
2. **双向通信**：请求-响应 + 事件推送
3. **作用域隔离**：基于角色和权限过滤敏感事件
4. **版本控制**：支持增量同步
5. **缓冲感知**：监控慢消费者，防止内存溢出
6. **认证多层**：令牌 + 密码 + 设备签名
7. **优雅降级**：自动重连、超时恢复

## 状态机流程

```
未连接 → WebSocket开启 → 发送握手 → 验证认证 → 已连接 →
  ├─ 处理RPC请求
  ├─ 接收事件推送
  └─ 心跳检测 ──→ 异常 → 重连
```
