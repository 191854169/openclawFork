# OpenClaw Channel Plugin 深度解析

这份文档面向两类读者：

- 想快速理解 OpenClaw 渠道接入架构的人
- 想自己实现一个 Channel Plugin 的开发者

## TL;DR

Channel Plugin 的核心目标，是把 Telegram、Discord、WhatsApp、Feishu 这类差异极大的外部消息渠道，统一映射到 OpenClaw 的内部消息模型、会话模型、路由模型和安全模型中。

它不是一个简单的发送/接收适配器，而是一个完整的渠道能力模块，通常同时负责：

- 账号配置与校验
- 入站消息解析
- 出站消息发送
- 会话路由与目标解析
- DM / 群组 / 线程差异适配
- allowlist / pairing / approval 等安全策略
- 渠道特有能力，如目录、操作按钮、消息动作、线程绑定等

如果把 OpenClaw 看成一个“中心化 AI 网关 + Agent 运行时”，那么 Channel Plugin 就是它连接外部通信世界的边界层。

---

## 1. Channel Plugin 是为了解决什么问题

### 1.1 外部渠道的结构并不统一

不同渠道在以下方面差异非常大：

| 维度 | Telegram | Discord | WhatsApp | Feishu | 对系统的影响 |
| --- | --- | --- | --- | --- | --- |
| 身份模型 | chat id / user id | guild / channel / thread / user | phone / chat | app / chat / user | 无法直接复用同一套 target 逻辑 |
| 会话结构 | 私聊、群组、topic | DM、guild、thread | 私聊、群聊 | 私聊、群组、话题 | Session key 构造规则不同 |
| 线程能力 | topic / reply | thread | 较弱 | 会话/消息上下文 | Threading 模型不能硬编码 |
| 安全策略 | allowFrom、bot token | mention、guild policy | pairing、allowFrom | tenant / app policy | 访问控制需要渠道感知 |
| 出站格式 | text / media / buttons | embeds / attachments | media / document | card / rich message | Reply dispatcher 不能只发纯文本 |

如果没有 Channel Plugin，核心系统就会被迫硬编码每个渠道的特殊规则，最终导致：

- 路由层越来越臃肿
- 安全逻辑散落在核心代码
- 新增渠道需要改很多核心模块
- Agent 回复链路被渠道细节污染

### 1.2 OpenClaw 需要一个统一的“渠道边界”

OpenClaw 的解法不是在核心里为每个渠道写分支，而是把“渠道特有逻辑”下沉到插件层。

Channel Plugin 的职责可以概括为一句话：

> 把某个外部消息平台，转译成 OpenClaw 可以消费和回写的标准能力集合。

这让核心只需要处理统一抽象，例如：

- 谁发来的
- 发到哪里去
- 属于哪个会话
- 是否允许触发 agent
- 如何把回复再送回这个渠道

---

## 2. Channel Plugin 怎么实现的解决方案

## 2.1 架构分层

从源码上看，Channel Plugin 主要由四层构成：

| 层 | 作用 | 关键文件 |
| --- | --- | --- |
| 契约层 | 定义一个渠道插件可以声明哪些能力 | [src/channels/plugins/types.plugin.ts](src/channels/plugins/types.plugin.ts) |
| SDK 入口层 | 给插件作者提供统一入口 helper | [src/plugin-sdk/core.ts](src/plugin-sdk/core.ts), [src/plugin-sdk/channel-entry-contract.ts](src/plugin-sdk/channel-entry-contract.ts) |
| 注册层 | 把插件能力注册进系统 registry | [src/plugins/types.ts](src/plugins/types.ts), [src/plugins/registry.ts](src/plugins/registry.ts) |
| 加载层 | 发现插件、激活插件、调用 register | [src/plugins/loader.ts](src/plugins/loader.ts) |

可以把它理解为：

```mermaid
flowchart TD
    A[Bundled / Workspace Plugin] --> B[Channel Entry]
    B --> C[defineChannelPluginEntry / defineBundledChannelEntry]
    C --> D[api.registerChannel]
    D --> E[Plugin Registry]
    E --> F[Routing]
    E --> G[Gateway]
    E --> H[Reply Dispatcher]
    E --> I[Agent Runtime]
```

## 2.2 核心契约：ChannelPlugin

Channel Plugin 的核心类型定义在 [src/channels/plugins/types.plugin.ts](src/channels/plugins/types.plugin.ts)。

一个完整的 `ChannelPlugin` 通常包含这些字段：

| 字段 | 作用 |
| --- | --- |
| `id` | 渠道 ID |
| `meta` | 名称、展示信息、能力描述 |
| `capabilities` | 渠道支持的 chat type / 线程 / mentions 等 |
| `config` | 账号配置、账号枚举、配置是否合法 |
| `configSchema` | 渠道配置对应的 schema 和 UI hints |
| `setup` | 渠道安装/配置流程 |
| `messaging` | 入站、目标解析、会话路由、target 格式化 |
| `outbound` | 出站消息发送 |
| `pairing` | 设备或用户配对逻辑 |
| `security` | 渠道安全策略 |
| `allowlist` | 白名单逻辑 |
| `approvals` | 审批流程 |
| `threading` | 线程与会话映射 |
| `directory` | 联系人/群组目录 |
| `actions` | 消息动作，如 pin、reaction、buttons |
| `gateway` | 网关启动期的账号运行逻辑 |
| `status` | 健康检查和状态输出 |

这意味着 Channel Plugin 不是只有一个 `send()` 和一个 `onMessage()`，而是一组围绕“渠道接入生命周期”的适配器集合。

## 2.3 插件如何被注册

注册的统一入口在 [src/plugins/types.ts](src/plugins/types.ts) 的 `OpenClawPluginApi`，关键方法是 `registerChannel(...)`。

对渠道插件作者来说，更常见的写法不是直接拼一个插件对象，而是走 SDK helper：

- `defineChannelPluginEntry(...)`：定义标准渠道入口
- `defineBundledChannelEntry(...)`：为仓库内置渠道声明入口模块、运行时模块、可选 secrets 模块

`defineChannelPluginEntry(...)` 的实现位于 [src/plugin-sdk/core.ts](src/plugin-sdk/core.ts)。它做了三件事：

1. 整理 `id / name / description / configSchema`
2. 在 `register(api)` 中调用 `api.registerChannel(...)`
3. 根据 `registrationMode` 决定是否额外注册 CLI metadata 或 full runtime 扩展能力

这点很重要，因为 OpenClaw 的插件加载不是单一模式，而是分阶段的：

- `cli-metadata`：只为 CLI/发现阶段暴露轻量信息
- 非 `full` 模式：只注册最基本的 channel capability
- `full`：注册完整运行时能力

## 2.4 一个真实 Channel Plugin 的入口路径

以 Telegram 为例，真实加载路径如下：

```mermaid
flowchart LR
    A[extensions/telegram/index.ts] --> B[channel-plugin-api.ts]
    B --> C[src/channel.ts]
    A --> D[runtime-api.ts]
    C --> E[telegramPlugin]
    E --> F[api.registerChannel]
```

对应文件：

- 入口声明：[extensions/telegram/index.ts](extensions/telegram/index.ts)
- 插件导出：[extensions/telegram/channel-plugin-api.ts](extensions/telegram/channel-plugin-api.ts)
- 真实渠道对象：[extensions/telegram/src/channel.ts](extensions/telegram/src/channel.ts)
- 运行时存储：[extensions/telegram/src/runtime.ts](extensions/telegram/src/runtime.ts)

同样，`qa-channel` 也遵循这一模式：

- [extensions/qa-channel/index.ts](extensions/qa-channel/index.ts)
- [extensions/qa-channel/api.ts](extensions/qa-channel/api.ts)
- [extensions/qa-channel/src/channel.ts](extensions/qa-channel/src/channel.ts)

## 2.5 一个 Channel Plugin 在系统中的工作流

从运行链路看，Channel Plugin 会参与以下过程：

```mermaid
sequenceDiagram
    participant Ext as External Channel
    participant CP as Channel Plugin
    participant RT as Routing
    participant AG as Agent Runtime
    participant RD as Reply Dispatcher

    Ext->>CP: inbound event / webhook / socket message
    CP->>CP: parse target / user / thread / chat type
    CP->>RT: resolve outbound or inbound session route
    RT->>AG: choose agent + sessionKey
    AG-->>RD: reply payload
    RD->>CP: outbound delivery request
    CP->>Ext: send text / media / action
```

这里最关键的不是“收”和“发”，而是中间的两次翻译：

- 外部事件翻译为 OpenClaw 内部会话语义
- OpenClaw 的回复语义翻译回外部平台语义

## 2.6 轻量与复杂实现的对比

`qa-channel` 是一个很适合阅读的轻量实现，核心对象在 [extensions/qa-channel/src/channel.ts](extensions/qa-channel/src/channel.ts)。

它展示了一个渠道插件的最小闭环：

- `config`：如何列账号、如何判断已配置
- `messaging`：如何解析 target，如何构造 outbound session route
- `gateway`：如何启动账号运行时
- `outbound`：如何真正发送消息
- `status` / `actions`：如何补充状态和消息动作

而 Telegram 的实现更像一个生产级复杂版本，见 [extensions/telegram/src/channel.ts](extensions/telegram/src/channel.ts)。它在轻量闭环之外又加入了：

- `allowlist`
- `bindings` / `conversationBindings`
- `groups`
- `agentPrompt`
- `resolver`
- `lifecycle`
- `approvalCapability`
- `directory`

这说明 OpenClaw 的 Channel Plugin 设计不是“一个模板固定到底”，而是“先有最小通道适配，再按渠道复杂度渐进扩展”。

---

## 3. Channel Plugin 的示例 Demo

下面给出一个简化版 demo。它不是仓库里的原样复制，但结构直接对应真实实现，尤其接近 [extensions/qa-channel/src/channel.ts](extensions/qa-channel/src/channel.ts) 的组织方式。

```ts
import {
  buildChannelOutboundSessionRoute,
  createChatChannelPlugin,
  defineChannelPluginEntry,
  getChatChannelMeta,
} from "openclaw/plugin-sdk/core";

const CHANNEL_ID = "demo-channel" as const;

export const demoChannelPlugin = createChatChannelPlugin({
  base: {
    id: CHANNEL_ID,
    meta: { ...getChatChannelMeta(CHANNEL_ID) },
    capabilities: {
      chatTypes: ["direct", "group"],
    },
    config: {
      listAccountIds: (cfg) => Object.keys(cfg.channels?.[CHANNEL_ID]?.accounts ?? {}),
      resolveAccount: (cfg, accountId) => cfg.channels?.[CHANNEL_ID]?.accounts?.[accountId],
      defaultAccountId: () => "default",
      isConfigured: (account) => Boolean(account?.token),
    },
    setup: {
      applyAccountConfig: ({ cfg, accountId, input }) => {
        cfg.channels ??= {};
        cfg.channels[CHANNEL_ID] ??= { accounts: {} };
        cfg.channels[CHANNEL_ID].accounts[accountId] = {
          token: String(input.token ?? ""),
        };
        return cfg;
      },
    },
    messaging: {
      normalizeTarget: (raw) => raw.trim(),
      parseExplicitTarget: ({ raw }) => ({
        to: raw.trim(),
        chatType: raw.startsWith("group:") ? "group" : "direct",
      }),
      inferTargetChatType: ({ to }) => (to.startsWith("group:") ? "group" : "direct"),
      resolveOutboundSessionRoute: ({ cfg, agentId, accountId, target }) =>
        buildChannelOutboundSessionRoute({
          cfg,
          agentId,
          channel: CHANNEL_ID,
          accountId,
          peer: {
            kind: target.startsWith("group:") ? "channel" : "direct",
            id: target,
          },
          chatType: target.startsWith("group:") ? "group" : "direct",
          from: `demo:${accountId ?? "default"}`,
          to: target,
        }),
    },
    gateway: {
      startAccount: async ({ account }) => {
        console.log("start channel runtime for", account.accountId);
      },
    },
  },
  outbound: {
    base: {
      deliveryMode: "direct",
    },
    attachedResults: {
      channel: CHANNEL_ID,
      sendText: async ({ to, text }) => {
        console.log("send to external channel", { to, text });
        return { ok: true };
      },
    },
  },
});

export default defineChannelPluginEntry({
  id: CHANNEL_ID,
  name: "Demo Channel",
  description: "Minimal demo channel plugin",
  plugin: demoChannelPlugin,
});
```

### 3.1 这个 demo 对应了哪些真实设计点

| Demo 片段 | 对应真实设计 |
| --- | --- |
| `createChatChannelPlugin(...)` | 构造一个标准聊天渠道插件对象 |
| `config` | 渠道账号如何被核心读取和验证 |
| `setup.applyAccountConfig(...)` | 渠道如何把输入写回配置 |
| `messaging.parseExplicitTarget(...)` | 把外部 target 解析成内部语义 |
| `resolveOutboundSessionRoute(...)` | 把 target 映射到 OpenClaw 的 session route |
| `gateway.startAccount(...)` | 网关启动时如何启动该渠道账号 |
| `outbound.sendText(...)` | 最终如何向外部渠道发消息 |
| `defineChannelPluginEntry(...)` | 把插件注册进 OpenClaw 的统一插件系统 |

### 3.2 建议的最小实现路径

如果你要自己实现一个新渠道，建议先只做这 5 个能力：

1. `config`
2. `setup`
3. `messaging`
4. `gateway`
5. `outbound`

先完成最小闭环，再视渠道复杂度补：

- `allowlist`
- `pairing`
- `directory`
- `actions`
- `threading`
- `approvals`

---

## 4. 真实实现的阅读路径

如果你要真正看懂 Channel Plugin，建议按下面顺序读：

### 4.1 先看契约

1. [src/channels/plugins/types.plugin.ts](src/channels/plugins/types.plugin.ts)
2. [src/plugin-sdk/core.ts](src/plugin-sdk/core.ts)
3. [src/plugin-sdk/channel-entry-contract.ts](src/plugin-sdk/channel-entry-contract.ts)
4. [src/plugins/types.ts](src/plugins/types.ts)

目标：先理解“一个渠道插件能声明什么”和“它如何被注册进系统”。

### 4.2 再看轻量实现

1. [extensions/qa-channel/index.ts](extensions/qa-channel/index.ts)
2. [extensions/qa-channel/api.ts](extensions/qa-channel/api.ts)
3. [extensions/qa-channel/src/channel.ts](extensions/qa-channel/src/channel.ts)

目标：先理解最小闭环，不要一上来就看 Telegram。

### 4.3 最后看复杂实现

1. [extensions/telegram/index.ts](extensions/telegram/index.ts)
2. [extensions/telegram/channel-plugin-api.ts](extensions/telegram/channel-plugin-api.ts)
3. [extensions/telegram/src/channel.ts](extensions/telegram/src/channel.ts)
4. [extensions/telegram/src/runtime.ts](extensions/telegram/src/runtime.ts)

目标：理解一个生产级渠道在最小闭环之上如何不断叠加复杂能力。

---

## 5. 一些思考与总结

## 5.1 Channel Plugin 的本质不是“消息收发器”

如果只把它理解成 webhook handler 或 SDK wrapper，会低估它的价值。

在 OpenClaw 里，Channel Plugin 真正承担的是“渠道边界建模”工作。它负责把外部渠道的身份、线程、会话、访问控制、回复方式，翻译成核心可以稳定消费的抽象。

也正因为如此，Channel Plugin 的复杂度并不来自“代码行数”，而来自“边界是否切得清楚”。

## 5.2 这个设计的优点

| 优点 | 说明 |
| --- | --- |
| 核心解耦 | 新渠道不必大改 core routing / agent runtime |
| 渠道自治 | 渠道特有逻辑留在插件内部，不污染公共层 |
| 演进自然 | 简单渠道先做最小闭环，复杂渠道逐步加能力 |
| 易于维护 | channel-specific bug 更容易定位到插件边界 |
| 更安全 | allowlist / pairing / approval 等策略可渠道定制 |

## 5.3 这个设计的代价

| 代价 | 说明 |
| --- | --- |
| 契约面较大 | `ChannelPlugin` 字段很多，初学者上手成本高 |
| 需要边界自律 | 如果插件越界导入 core 内部实现，架构会被破坏 |
| 简单需求也显得重 | 只接一个很简单的渠道时，会觉得抽象偏厚 |

## 5.4 一个比较重要的判断

OpenClaw 的 Channel Plugin 设计，不是为了“快速接一两个 IM”，而是为了在长期演进下，仍然能让：

- 路由层保持统一
- Agent 运行时保持渠道无关
- 新渠道以插件方式增量接入

因此它更接近“稳定扩展边界”，而不是“轻量脚手架”。

## 5.5 可以带走的结论

如果你要总结 Channel Plugin，可以直接用下面这段话：

> Channel Plugin 是 OpenClaw 的渠道边界层。它把 Telegram、Discord、WhatsApp 等外部消息平台的差异，统一映射为 OpenClaw 的消息、会话、路由和安全抽象，从而让核心 Agent 和 Gateway 不需要理解具体渠道细节。

---

## 6. 一页式总结

| 问题 | OpenClaw 的回答 |
| --- | --- |
| 外部渠道差异太大怎么办 | 用 Channel Plugin 封装渠道边界 |
| 插件怎么接入系统 | 通过 `defineChannelPluginEntry(...)` 和 `api.registerChannel(...)` |
| 插件主要实现什么 | `config`、`setup`、`messaging`、`gateway`、`outbound` 为核心 |
| 复杂能力放哪里 | `allowlist`、`pairing`、`threading`、`directory`、`approvals` 等按需补充 |
| 推荐 demo 看哪个 | `qa-channel` |
| 推荐复杂样例看哪个 | `telegram` |

## 附录：关键文件清单

- 契约：[src/channels/plugins/types.plugin.ts](src/channels/plugins/types.plugin.ts)
- SDK helper：[src/plugin-sdk/core.ts](src/plugin-sdk/core.ts)
- Bundled entry contract：[src/plugin-sdk/channel-entry-contract.ts](src/plugin-sdk/channel-entry-contract.ts)
- 注册 API：[src/plugins/types.ts](src/plugins/types.ts)
- 插件加载器：[src/plugins/loader.ts](src/plugins/loader.ts)
- 轻量示例：[extensions/qa-channel/src/channel.ts](extensions/qa-channel/src/channel.ts)
- 复杂示例：[extensions/telegram/src/channel.ts](extensions/telegram/src/channel.ts)