# CLI 命令系统设计

本文档详细介绍 Moltbot CLI 命令系统的架构设计、执行流程和扩展方式。

## 系统架构

CLI 命令系统采用**分层架构模式**，从入口到命令执行分为多个阶段：

```
runCli()
  ├── 环境初始化 (loadDotEnv, normalizeEnv)
  ├── tryRouteCli() [快速路由层]
  ├── buildProgram() [Commander.js 初始化]
  ├── 懒加载子命令
  ├── 插件 CLI 注册
  └── program.parseAsync()
```

## 核心组件

### 1. 程序构建 (Program Building)

**文件**: `src/cli/program/build-program.ts`

```typescript
export function buildProgram() {
  const program = new Command();
  const ctx = createProgramContext();
  const argv = process.argv;

  configureProgramHelp(program, ctx);
  registerPreActionHooks(program, ctx.programVersion);
  registerProgramCommands(program, ctx, argv);

  return program;
}
```

**设计要点**:
- 使用 Commander.js 作为基础框架
- 通过 `ProgramContext` 注入全局配置
- 三阶段初始化：帮助配置 → 预操作钩子 → 命令注册

### 2. 命令注册机制

**文件**: `src/cli/program/command-registry.ts`

**命令分类**:

| 类别 | 命令 | 说明 |
|------|------|------|
| 初始化 | `setup`, `onboard`, `configure` | 工作区和引导向导 |
| 配置 | `config` | 配置 CLI |
| 维护 | `doctor`, `reset`, `uninstall` | 诊断和清理 |
| 消息 | `message` | 消息发送 |
| Agent | `agent` | Agent 命令 [支持快速路由] |
| 状态 | `status`, `health`, `sessions` | 状态查看 [支持快速路由] |
| 子命令 | 27 个懒加载命令 | 按需加载 |

### 3. 快速路由层

**文件**: `src/cli/route.ts`

某些高频命令绕过完整的 Commander 解析，直接执行：

```typescript
export async function tryRouteCli(argv: string[]): Promise<boolean> {
  if (isTruthyEnvValue(process.env.CLAWDBOT_DISABLE_ROUTE_FIRST)) return false;
  if (hasHelpOrVersion(argv)) return false;

  const path = getCommandPath(argv, 2);
  if (!path[0]) return false;
  const route = findRoutedCommand(path);
  if (!route) return false;

  await prepareRoutedCommand({ argv, commandPath: path, loadPlugins: route.loadPlugins });
  return route.run(argv);
}
```

**支持快速路由的命令**:
- `status`
- `health`
- `sessions`
- `agent`
- `memory status`

**优点**:
- 减少 Commander 解析开销
- 常用命令更快响应
- 可通过环境变量禁用

### 4. 参数解析

**文件**: `src/cli/argv.ts`

关键函数:

```typescript
// 提取命令路径（最多 N 层）
getCommandPath(argv, depth): string[]

// 获取标志值（支持 --flag value 和 --flag=value）
getFlagValue(argv, name): string | undefined

// 检查标志是否存在
hasFlag(argv, name): boolean

// 获取详细标志
getVerboseFlag(argv): boolean

// 解析正整数标志
getPositiveIntFlagValue(argv, name): number | undefined
```

**特点**:
- 停止于 `--` 标志终止符
- 支持负数识别（`-5.5` 被认为是值）
- 自定义解析，不依赖 Commander 的初级解析

## 依赖注入模式

**文件**: `src/cli/deps.ts`

```typescript
export type CliDeps = {
  sendMessageWhatsApp: typeof sendMessageWhatsApp;
  sendMessageTelegram: typeof sendMessageTelegram;
  sendMessageDiscord: typeof sendMessageDiscord;
  sendMessageSlack: typeof sendMessageSlack;
  sendMessageSignal: typeof sendMessageSignal;
  sendMessageIMessage: typeof sendMessageIMessage;
};

export function createDefaultDeps(): CliDeps {
  return {
    sendMessageWhatsApp,
    sendMessageTelegram,
    sendMessageDiscord,
    sendMessageSlack,
    sendMessageSignal,
    sendMessageIMessage,
  };
}
```

**目的**:
- 解耦命令逻辑与消息发送实现
- 支持为不同渠道注入自定义发送函数
- 便于测试时 mock 依赖

## 命令执行流程

### 标准命令执行

```typescript
// 1. CLI 注册层
registerMessageSendCommand(message, helpers) {
  helpers.withMessageBase(
    message.command("send")
      .option("-m, --message <text>", "Message body")
      .option("--media <path-or-url>", "Media attachment")
  )
  .action(async (opts) => {
    await helpers.runMessageAction("send", opts);
  });
}

// 2. 命令助手
const runMessageAction = async (action, opts) => {
  setVerbose(Boolean(opts.verbose));
  ensurePluginRegistryLoaded();
  const deps = createDefaultDeps();
  await runCommandWithRuntime(
    defaultRuntime,
    async () => {
      await messageCommand({ ...opts, action }, deps, defaultRuntime);
    },
    errorHandler
  );
};

// 3. 命令实现
export async function messageCommand(opts, deps, runtime) {
  const cfg = loadConfig();
  const result = await withProgress(
    { label: "Sending...", indeterminate: true },
    async () => await runMessageAction({...})
  );

  if (opts.json) {
    runtime.log(JSON.stringify(result, null, 2));
  } else {
    for (const line of formatMessageCliText(result)) {
      runtime.log(line);
    }
  }
}
```

**关键模式**:
1. **分层注册**: CLI 注册 → 助手 → 命令实现
2. **依赖注入**: 传递 `deps` 参数
3. **插件加载**: 需要渠道的命令加载插件
4. **错误处理**: 统一的 `runCommandWithRuntime()` 包装
5. **进度反馈**: 使用 `withProgress()` 显示操作状态
6. **格式化**: JSON vs 文本输出

### Agent 命令执行

**文件**: `src/commands/agent-via-gateway.ts`

```typescript
export async function agentViaGatewayCommand(opts, runtime) {
  // 1. 参数验证
  const body = (opts.message ?? "").trim();
  if (!body) throw new Error("Message (--message) is required");

  // 2. 配置加载与代理解析
  const cfg = loadConfig();
  const agentId = opts.agent ? normalizeAgentId(opts.agent.trim()) : undefined;

  // 3. Gateway 调用
  const result = await callGateway({
    method: "agent.run",
    params: {
      message: body,
      agent: agentId,
      thinking: opts.thinking,
      timeout: timeoutSeconds * 1000,
    },
    expectFinal: true,
  });

  // 4. 结果格式化与递送
  if (opts.json) {
    runtime.log(JSON.stringify(result, null, 2));
  }
}
```

## 懒加载子命令系统

**文件**: `src/cli/program/register.subclis.ts`

**架构**:
```
SubCliEntry[]
  ├── 27 个懒加载命令
  ├── 每个都有 name + description + async register()
  └── 按需加载在首次使用时
```

**懒加载机制**:
```typescript
function registerLazyCommand(program, entry) {
  const placeholder = program.command(entry.name).description(entry.description);
  placeholder.allowUnknownOption(true);
  placeholder.action(async (...actionArgs) => {
    removeCommand(program, placeholder);       // 移除占位符
    await entry.register(program);              // 加载真实命令
    const parseArgv = buildParseArgv({...});   // 重建参数
    await program.parseAsync(parseArgv);       // 重新解析
  });
}
```

**懒加载命令列表**（27 个）:
- `gateway` - Gateway 控制
- `daemon` - 服务管理
- `logs` - 日志查看
- `models` - 模型配置
- `nodes` - 节点命令
- `agents` - 代理管理
- `channels` - 渠道管理
- `plugins` - 插件管理
- `sandbox` - 沙箱工具
- `tui` - 终端 UI
- ...

## 预操作钩子

**文件**: `src/cli/program/preaction.ts`

```typescript
export function registerPreActionHooks(program, programVersion) {
  program.hook("preAction", async (_thisCommand, actionCommand) => {
    // 1. 设置进程标题
    setProcessTitleForCommand(actionCommand);

    // 2. 发出 CLI 横幅
    if (!hideBanner) emitCliBanner(programVersion);

    // 3. 设置详细标志
    const verbose = getVerboseFlag(argv, { includeDebug: true });
    setVerbose(verbose);

    // 4. 确保配置就绪
    await ensureConfigReady({ runtime: defaultRuntime, commandPath });

    // 5. 为需要渠道的命令加载插件
    if (PLUGIN_REQUIRED_COMMANDS.has(commandPath[0])) {
      ensurePluginRegistryLoaded();
    }
  });
}
```

**关键触发**:
- 命令执行前自动检查配置有效性
- 某些命令允许跳过（`doctor`, `logs`, `health`）
- 自动加载必需的插件

## 错误处理

### 统一错误处理

**文件**: `src/cli/cli-utils.ts`

```typescript
export async function runCommandWithRuntime(
  runtime,
  action,
  onError?,
): Promise<void> {
  try {
    await action();
  } catch (err) {
    if (onError) {
      onError(err);
      return;
    }
    runtime.error(String(err));
    runtime.exit(1);
  }
}
```

### 全局错误处理

**文件**: `src/cli/run-main.ts`

```typescript
// 未处理的拒绝
installUnhandledRejectionHandler();

// 未捕获的异常
process.on("uncaughtException", (error) => {
  console.error("[moltbot] Uncaught exception:", formatUncaughtError(error));
  process.exit(1);
});
```

## 进度反馈系统

**文件**: `src/cli/progress.ts`

```typescript
export async function withProgress<T>(
  options: ProgressOptions,
  fn: () => Promise<T>
): Promise<T> {
  const reporter = createCliProgress(options);
  try {
    reporter.setLabel(options.label);
    return await fn();
  } finally {
    reporter.done();
  }
}
```

**进度渲染方式**:
1. **OSC 进度**: 终端对 OSC 序列的支持
2. **Spinner**: 如果不支持 OSC
3. **行渲染**: 纯文本进度（无 TTY）
4. **Noop**: 禁用时

## 设计模式总结

| 模式 | 描述 | 示例 |
|------|------|------|
| **工厂模式** | `createDefaultDeps()` 创建依赖对象 | 消息发送依赖 |
| **依赖注入** | 通过参数传递依赖 | `messageCommand(opts, deps, runtime)` |
| **懒加载** | 按需加载子命令模块 | 27 个子命令 |
| **快速路由** | 绕过 Commander 直接执行 | `status`, `health`, `agent` |
| **钩子模式** | 使用 Commander 的 `preAction` 钩子 | 配置检查、插件加载 |
| **策略模式** | 不同渠道使用不同发送函数 | WhatsApp/Telegram/Discord 等 |
| **装饰器模式** | 命令助手包装基础命令 | `withMessageBase()` |
| **模板方法** | 标准化命令执行流程 | `runCommandWithRuntime()` |

## 文件组织结构

```
src/cli/
├── program.ts                          # 导出 buildProgram()
├── program/
│   ├── build-program.ts                # 程序构建
│   ├── command-registry.ts             # 命令注册与快速路由
│   ├── context.ts                      # ProgramContext 创建
│   ├── help.ts                         # 帮助配置
│   ├── preaction.ts                    # 预操作钩子
│   ├── config-guard.ts                 # 配置检查
│   ├── message/                        # 消息命令
│   │   ├── helpers.ts                  # 消息命令助手
│   │   └── register.*.ts               # 各消息操作注册
│   ├── register.agent.ts               # 代理命令注册
│   ├── register.configure.ts           # 配置命令注册
│   └── register.subclis.ts             # 懒加载子命令注册
├── argv.ts                             # 参数解析函数
├── deps.ts                             # 依赖注入工厂
├── cli-utils.ts                        # 错误处理工具
├── run-main.ts                         # 主入口
├── progress.ts                         # 进度反馈
├── route.ts                            # 快速路由入口
└── *-cli.ts                            # 各子命令 CLI
```

## 扩展指南

### 添加新命令

1. 在 `src/commands/` 创建命令实现：
```typescript
export async function myCommand(opts, deps, runtime) {
  // 命令逻辑
}
```

2. 在 `src/cli/program/register.subclis.ts` 添加懒加载注册：
```typescript
{
  name: "my-command",
  description: "My command description",
  register: async (program) => {
    const { registerMyCommand } = await import("../my-command-cli.js");
    registerMyCommand(program);
  },
}
```

### 添加命令选项

使用命令助手模式：
```typescript
const withMyOptions = (command) =>
  command
    .option("--flag", "description")
    .option("--value <v>", "value option");
```

### 添加快速路由

在 `command-registry.ts` 的 `routes` 字段添加：
```typescript
routes: [{
  match: (path) => path[0] === "my-command",
  loadPlugins: false,
  run: async (argv) => {
    // 直接执行逻辑
    return true;
  },
}]
```
