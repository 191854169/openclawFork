# OpenClaw Channel Plugin 与 Gateway 网关关系深度解析

这份文档面向分享场景，目标是把一个问题讲清楚：

> OpenClaw 为什么既要有 Channel Plugin，又要有 Gateway？二者分别解决什么问题，又是如何协作的？

文档会覆盖以下内容：

- Channel Plugin 与 Gateway 各自解决什么问题
- 两者的实现关系与关键路径
- 一个真实 demo 的拆解
- 一些设计思考、边界判断与总结

---

## TL;DR

在 OpenClaw 里：

- `Gateway` 是系统的中心控制平面，负责承接客户端连接、加载插件、维持全局运行状态、调度消息与会话。
- `Channel Plugin` 是外部消息平台的边界适配层，负责把 Telegram、Discord、WhatsApp、Feishu 这类平台转译为 OpenClaw 内部统一的消息/会话/路由语义。

两者不是替代关系，而是分层关系：

- Gateway 解决“系统如何统一运行”
- Channel Plugin 解决“外部渠道如何统一接入”

如果没有 Gateway，插件会各自为战，系统缺少统一控制面。
如果没有 Channel Plugin，Gateway 会被每个渠道的特殊逻辑拖垮。

---

## 1. Channel Plugin 与 Gateway 是为了解决什么问题

## 1.1 Gateway 要解决的问题

Gateway 的核心问题是：

> 当系统同时连接 Web UI、CLI、移动端、Node、Agent、插件、多个消息渠道时，谁来做统一控制、统一协议、统一状态管理？

在 OpenClaw 中，Gateway 主要负责：

- 提供统一的 WebSocket / HTTP 控制平面
- 加载插件并建立运行时 registry
- 统一维护会话、状态、节点、事件分发
- 统一暴露 methods / events 给 UI、CLI、节点端
- 统一启动 channel account、health monitor、reload 等运行时服务

从实现看，Gateway 的启动入口在 [src/gateway/server.ts](src/gateway/server.ts)，真正的大部分启动逻辑在 [src/gateway/server.impl.ts](src/gateway/server.impl.ts)。

所以 Gateway 更像：

> OpenClaw 的操作系统内核 / 控制平面

## 1.2 Channel Plugin 要解决的问题

Channel Plugin 的核心问题是：

> Telegram、Discord、WhatsApp、Feishu 等外部渠道，身份模型、消息结构、线程模型、权限模型完全不同，如何让 OpenClaw 用一套统一内部模型消费它们？

Channel Plugin 主要负责：

- 渠道账号配置与校验
- 入站消息解析
- 出站消息发送
- target 解析与标准化
- 会话路由构造
- allowlist / pairing / approval 等安全能力
- 渠道特有能力，如 directory、threading、actions、gateway startup

核心契约在 [src/channels/plugins/types.plugin.ts](src/channels/plugins/types.plugin.ts) 和 [src/channels/plugins/types.adapters.ts](src/channels/plugins/types.adapters.ts)。

所以 Channel Plugin 更像：

> OpenClaw 与外部消息世界之间的协议翻译器

## 1.3 为什么二者必须同时存在

可以用一句话总结：

- Gateway 负责“统一运行”
- Channel Plugin 负责“统一接入”

如果没有 Gateway：

- 每个渠道要自己维护生命周期
- UI / CLI / Agent 无法统一协作
- 插件之间没有统一 registry 和状态中心

如果没有 Channel Plugin：

- Gateway 必须知道每个渠道的全部细节
- 核心代码会充满 Telegram/Discord/WhatsApp 特判
- 新渠道接入成本会越来越高

---

## 2. Channel Plugin + Gateway 的实现方案

## 2.1 关系图：控制平面与边界适配层

```mermaid
flowchart TD
    A[External Channels] --> B[Channel Plugin]
    B --> C[Gateway]
    C --> D[Routing]
    C --> E[Agent Runtime]
    C --> F[Web UI / CLI / Mobile Nodes]
    E --> C
    C --> B
    B --> A
```

这个图里最重要的一点是：

- 外部渠道不直接连接 Agent Runtime
- 外部渠道先进入 Channel Plugin
- Gateway 负责把 plugin 注册、运行、调度、路由这些事情统一起来

## 2.2 启动阶段：Gateway 如何加载 Channel Plugin

### 关键路径

| 阶段 | 关键文件 | 作用 |
| --- | --- | --- |
| Gateway 启动 | [src/gateway/server.impl.ts](src/gateway/server.impl.ts) | 构建整个网关运行时 |
| Plugin bootstrap | [src/gateway/server-plugin-bootstrap.ts](src/gateway/server-plugin-bootstrap.ts) | 加载启动时插件 |
| Plugin loader | [src/plugins/loader.ts](src/plugins/loader.ts) | 发现、激活、注册插件 |
| Channel registry | [src/channels/plugins/registry.ts](src/channels/plugins/registry.ts) | 将已注册渠道整理成可查询 registry |

启动流程可以简化为：

```mermaid
sequenceDiagram
    participant G as Gateway
    participant PB as server-plugin-bootstrap
    participant PL as Plugin Loader
    participant API as OpenClawPluginApi
    participant CR as Channel Registry

    G->>PB: loadGatewayStartupPlugins()
    PB->>PL: loadGatewayPlugins(...)
    PL->>API: create plugin api
    API->>PL: plugin register(api)
    PL->>API: api.registerChannel(...)
    API->>CR: record channel plugin
    CR-->>G: listChannelPlugins() / getChannelPlugin()
```

这里要注意一个重要实现点：

- Gateway 启动时并不是手写每个渠道的初始化逻辑
- 它先加载插件，把渠道能力注册进 registry
- 后续 Gateway 和 Routing 都通过 registry 读渠道能力，而不是直接依赖某个渠道文件

这就是解耦的关键。

## 2.3 Channel Plugin 是如何接入 Gateway 的

Channel Plugin 对 Gateway 的接入，最核心的是 `registerChannel(...)` 和 `gateway` adapter。

### 注册入口

统一注册 API 在 [src/plugins/types.ts](src/plugins/types.ts) 的 `OpenClawPluginApi` 中。

Channel 插件一般通过 SDK helper 接入：

- [src/plugin-sdk/core.ts](src/plugin-sdk/core.ts) 的 `defineChannelPluginEntry(...)`
- [src/plugin-sdk/channel-entry-contract.ts](src/plugin-sdk/channel-entry-contract.ts) 的 `defineBundledChannelEntry(...)`

这两层分别解决：

- 如何定义一个标准渠道插件入口
- 如何为仓库内置插件声明 plugin 模块、runtime 模块和可选 secrets 模块

## 2.4 Gateway 与 Channel Plugin 的关键协作接口

在 [src/channels/plugins/types.adapters.ts](src/channels/plugins/types.adapters.ts) 中，有两个特别重要的类型：

- `ChannelGatewayContext`
- `ChannelGatewayAdapter`

`ChannelGatewayContext` 说明了 Gateway 会给 channel plugin 什么上下文：

- `cfg`
- `accountId`
- `account`
- `runtime`
- `abortSignal`
- `getStatus()` / `setStatus()`
- 可选的 `channelRuntime`

这表明 Gateway 和 Channel Plugin 之间不是“函数调用一次就结束”的关系，而是一个长期运行的账户生命周期关系。

### 核心职责分界

| 能力 | Gateway 负责 | Channel Plugin 负责 |
| --- | --- | --- |
| 插件加载 | 是 | 否 |
| 生命周期容器 | 是 | 否 |
| 账号启动调度 | 是 | 部分，提供 startAccount 实现 |
| 外部协议细节 | 否 | 是 |
| 会话路由调用 | 是，统一编排 | 是，提供 target/session 解析 |
| 出站消息分发 | 是，统一调用 | 是，真正发送 |
| 渠道状态维护 | 是，容器与快照 | 是，更新 account status |

所以二者关系最准确的说法是：

> Gateway 提供运行容器，Channel Plugin 提供渠道行为。

## 2.5 消息链路：二者如何协作

### 入站链路

```mermaid
flowchart LR
    A[Telegram / Discord / QA Bus] --> B[Channel Plugin gateway.startAccount]
    B --> C[Channel Plugin inbound handler]
    C --> D[Routing]
    D --> E[Agent Runtime]
    E --> F[Reply Dispatcher]
    F --> G[Channel Plugin outbound]
    G --> H[External Channel]
```

这个链路说明：

1. Gateway 启动后，渠道账号开始运行
2. 外部消息先由 Channel Plugin 的运行逻辑拿到
3. 插件把消息翻译成 OpenClaw 可以理解的内部语义
4. Gateway / Routing 再把它送入 Agent Runtime
5. Agent 产出的回复通过 Gateway 的分发逻辑再次调用 Channel Plugin 出站发送

### 出站链路

出站时，Channel Plugin 重点参与：

- target 标准化
- session route 解析
- 文本 / 媒体 / poll 的实际发送

核心相关类型在 [src/channels/plugins/types.adapters.ts](src/channels/plugins/types.adapters.ts) 的 `ChannelOutboundAdapter`。

某些渠道的出站还会进一步委托给 runtime，例如：

- [src/channels/plugins/runtime-forwarders.ts](src/channels/plugins/runtime-forwarders.ts)

这说明 OpenClaw 允许 Channel Plugin 采用两种模式：

- 直接在插件对象里实现出站逻辑
- 通过 runtime delegate，把出站逻辑转发给更底层的渠道运行时对象

这种模式对复杂渠道很有用，因为它把“插件声明”和“长期运行连接/客户端实例”分开了。

---

## 3. 示例 Demo

## 3.1 最小真实示例：qa-channel

如果要讲清楚 Channel Plugin 与 Gateway 的关系，`qa-channel` 是最好的示例之一。

关键文件：

- 入口：[extensions/qa-channel/index.ts](extensions/qa-channel/index.ts)
- API barrel：[extensions/qa-channel/api.ts](extensions/qa-channel/api.ts)
- 渠道对象：[extensions/qa-channel/src/channel.ts](extensions/qa-channel/src/channel.ts)
- 网关运行逻辑：[extensions/qa-channel/src/gateway.ts](extensions/qa-channel/src/gateway.ts)

### 入口层

[extensions/qa-channel/index.ts](extensions/qa-channel/index.ts) 声明了这个插件的几个关键模块：

- `plugin`
- `runtime`

这说明 Gateway 在加载它时，不只是拿一个静态对象，还会拿到运行时能力。

### 渠道对象层

[extensions/qa-channel/src/channel.ts](extensions/qa-channel/src/channel.ts) 中的 `qaChannelPlugin` 展示了一个典型的渠道插件如何同时声明：

- `config`
- `setup`
- `messaging`
- `status`
- `gateway`
- `outbound`

其中最关键的是：

```ts
gateway: {
  startAccount: async (ctx) => {
    await startQaGatewayAccount(CHANNEL_ID, meta.label, ctx);
  },
}
```

这句话非常能说明二者关系：

- Gateway 负责调度 account 启动
- Channel Plugin 提供 account 启动时实际要执行的逻辑

### 网关运行层

[extensions/qa-channel/src/gateway.ts](extensions/qa-channel/src/gateway.ts) 的 `startQaGatewayAccount(...)` 做了三件事：

1. 校验账号是否已配置
2. 通过 `ctx.setStatus(...)` 回写运行状态
3. 循环 `pollQaBus(...)` 拉取外部消息，并将入站消息送入 `handleQaInbound(...)`

可以简化成：

```mermaid
sequenceDiagram
    participant GW as Gateway
    participant CP as qaChannelPlugin.gateway.startAccount
    participant BUS as QA Bus
    participant IN as handleQaInbound

    GW->>CP: startAccount(ctx)
    CP->>CP: setStatus(running=true)
    loop while not aborted
        CP->>BUS: pollQaBus()
        BUS-->>CP: inbound events
        CP->>IN: handleQaInbound(...)
    end
    CP->>CP: setStatus(running=false)
```

这就是一个非常标准的“Gateway 托管生命周期 + Channel Plugin 实现行为”的模式。

## 3.2 一个分享用简化 demo

下面这段示例代码，专门用于理解二者关系：

```ts
import { defineChannelPluginEntry } from "openclaw/plugin-sdk/core";

const demoPlugin = {
  id: "demo-channel",
  meta: { label: "Demo Channel" },
  capabilities: { chatTypes: ["direct", "group"] },
  config: {
    listAccountIds: (cfg) => ["default"],
    resolveAccount: () => ({ accountId: "default", configured: true, enabled: true }),
    isConfigured: (account) => account.configured,
  },
  setup: {
    applyAccountConfig: ({ cfg }) => cfg,
  },
  gateway: {
    startAccount: async (ctx) => {
      ctx.setStatus({
        accountId: ctx.accountId,
        running: true,
        configured: true,
        enabled: true,
      });

      while (!ctx.abortSignal.aborted) {
        // 这里监听外部渠道消息
        // 收到消息后交给 inbound 处理逻辑
      }

      ctx.setStatus({
        accountId: ctx.accountId,
        running: false,
      });
    },
  },
  messaging: {
    normalizeTarget: (raw) => raw.trim(),
    parseExplicitTarget: ({ raw }) => ({ to: raw.trim(), chatType: "direct" }),
    inferTargetChatType: () => "direct",
    resolveOutboundSessionRoute: ({ cfg, agentId, target }) => ({
      cfg,
      agentId,
      to: target,
    }),
  },
  outbound: {
    deliveryMode: "direct",
    sendText: async ({ to, text }) => {
      console.log("send to channel", to, text);
      return { ok: true };
    },
  },
};

export default defineChannelPluginEntry({
  id: "demo-channel",
  name: "Demo Channel",
  description: "Demo for gateway relationship",
  plugin: demoPlugin,
});
```

### 这个 demo 的核心含义

| 部分 | 说明 |
| --- | --- |
| `defineChannelPluginEntry(...)` | 把插件注册到 Gateway 所在的插件系统 |
| `gateway.startAccount(...)` | Gateway 启动账户时，交给插件执行实际接入逻辑 |
| `ctx.setStatus(...)` | 插件把运行状态回写给 Gateway |
| `abortSignal` | Gateway 可以控制插件生命周期停止 |
| `messaging` | 插件负责把渠道 target 和会话语义翻译给系统 |
| `outbound.sendText(...)` | 插件负责真正向渠道发消息 |

---

## 4. 实现路径建议：怎么阅读最有效

如果你要完整理解 Channel Plugin 和 Gateway 的关系，推荐按下面顺序读源码。

### 第一步：看 Gateway 如何引导插件系统

1. [src/gateway/server.impl.ts](src/gateway/server.impl.ts)
2. [src/gateway/server-plugin-bootstrap.ts](src/gateway/server-plugin-bootstrap.ts)
3. [src/plugins/loader.ts](src/plugins/loader.ts)

目标：理解 Gateway 不是手写接渠道，而是先加载插件、注册能力、建立 registry。

### 第二步：看渠道能力契约

1. [src/channels/plugins/types.plugin.ts](src/channels/plugins/types.plugin.ts)
2. [src/channels/plugins/types.adapters.ts](src/channels/plugins/types.adapters.ts)
3. [src/channels/plugins/registry.ts](src/channels/plugins/registry.ts)

目标：理解 Gateway 最终拿到的到底是怎样的 Channel Plugin 对象。

### 第三步：看一个真实渠道

1. [extensions/qa-channel/index.ts](extensions/qa-channel/index.ts)
2. [extensions/qa-channel/src/channel.ts](extensions/qa-channel/src/channel.ts)
3. [extensions/qa-channel/src/gateway.ts](extensions/qa-channel/src/gateway.ts)

目标：把抽象接口映射到真实运行代码。

### 第四步：再看一个复杂渠道

1. [extensions/telegram/index.ts](extensions/telegram/index.ts)
2. [extensions/telegram/channel-plugin-api.ts](extensions/telegram/channel-plugin-api.ts)
3. [extensions/telegram/src/channel.ts](extensions/telegram/src/channel.ts)
4. [extensions/telegram/src/runtime.ts](extensions/telegram/src/runtime.ts)

目标：理解复杂渠道如何把 runtime、allowlist、bindings、directory 等能力接进 Gateway。

---

## 5. 一些思考与总结

## 5.1 Gateway 与 Channel Plugin 的关系，本质上是“容器 vs 行为”

这是理解整个系统最重要的一个点：

- Gateway 是运行容器
- Channel Plugin 是渠道行为实现

Gateway 不应该知道 Telegram 的 token 怎么轮询、Discord 的 thread 怎么处理、WhatsApp 的 pairing 怎么做。
这些都属于插件自己的行为。

反过来，Channel Plugin 也不应该自己去充当一个独立控制面。它不应该自己决定：

- 整个系统有哪些插件被启用
- UI 与 CLI 怎样访问状态
- 全局会话如何管理
- 哪些方法对外暴露

这些都属于 Gateway。

## 5.2 这个分层的价值

| 价值 | 体现 |
| --- | --- |
| 可扩展 | 新渠道只需实现插件边界，不必大改网关核心 |
| 可维护 | 渠道故障更容易定位在插件层，而不是网关公共层 |
| 可治理 | Gateway 可统一控制插件加载、状态、重载、事件 |
| 可演进 | 渠道可以先做最小能力，再逐步增强 |

## 5.3 这个设计也意味着什么

它意味着 OpenClaw 不是把“渠道”看成一个 SDK wrapper，而是把它看成一个长期运行、可治理、可观测的系统组件。

这也是为什么 `ChannelGatewayContext` 里会有这些字段：

- `abortSignal`
- `getStatus / setStatus`
- `runtime`
- `channelRuntime`

这不是普通 adapter 会有的设计，而是典型“被控制面托管”的组件设计。

## 5.4 一句话结论

如果要用一句话总结这套设计，可以这样说：

> Gateway 负责把 OpenClaw 变成一个统一运行的系统，Channel Plugin 负责把外部消息世界翻译成这个系统可理解的输入输出边界。二者协作的关键，不是简单调用关系，而是“控制平面托管渠道生命周期、插件实现渠道行为”的分层模型。

---

## 6. 一页式总结

| 问题 | 回答 |
| --- | --- |
| Gateway 解决什么 | 系统统一控制、插件加载、状态与协议管理 |
| Channel Plugin 解决什么 | 外部渠道接入、消息/会话/安全语义翻译 |
| 二者关系是什么 | Gateway 托管生命周期，Channel Plugin 提供行为实现 |
| 二者如何连接 | `registerChannel(...)` + `gateway.startAccount(...)` + registry |
| 推荐最小 demo | `qa-channel` |
| 推荐复杂样例 | `telegram` |

## 附录：关键文件索引

- Gateway 启动：[src/gateway/server.impl.ts](src/gateway/server.impl.ts)
- Gateway 插件引导：[src/gateway/server-plugin-bootstrap.ts](src/gateway/server-plugin-bootstrap.ts)
- 插件加载器：[src/plugins/loader.ts](src/plugins/loader.ts)
- Channel Registry：[src/channels/plugins/registry.ts](src/channels/plugins/registry.ts)
- Channel 契约：[src/channels/plugins/types.plugin.ts](src/channels/plugins/types.plugin.ts)
- Channel 适配器：[src/channels/plugins/types.adapters.ts](src/channels/plugins/types.adapters.ts)
- Runtime 转发器：[src/channels/plugins/runtime-forwarders.ts](src/channels/plugins/runtime-forwarders.ts)
- QA 示例入口：[extensions/qa-channel/index.ts](extensions/qa-channel/index.ts)
- QA 示例渠道：[extensions/qa-channel/src/channel.ts](extensions/qa-channel/src/channel.ts)
- QA 示例网关运行时：[extensions/qa-channel/src/gateway.ts](extensions/qa-channel/src/gateway.ts)
- Telegram 示例入口：[extensions/telegram/index.ts](extensions/telegram/index.ts)
- Telegram 示例渠道：[extensions/telegram/src/channel.ts](extensions/telegram/src/channel.ts)
- Telegram 运行时存储：[extensions/telegram/src/runtime.ts](extensions/telegram/src/runtime.ts)