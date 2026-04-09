# OpenClaw Channel Plugin 消息链路深度解析

这份文档聚焦一条主线：

> 一条消息如何从外部渠道进入 OpenClaw，经由 Channel Plugin、Routing、Agent Runtime 处理后，再从 Reply Dispatcher 回到渠道出站。

这份材料适合做技术分享，也适合作为源码导读稿。

---

## TL;DR

OpenClaw 的消息链路不是“渠道直接调模型”，而是一个分层的时序管道：

1. Channel Plugin 的网关运行逻辑接收外部消息
2. Channel Plugin 将消息标准化并解析出 route/session 语义
3. Routing 计算目标 agent 和 sessionKey
4. 入站消息先落盘进入 session store
5. Reply Dispatcher 驱动 Agent Runtime 生成回复
6. 生成的 ReplyPayload 经过统一分发器串行出站
7. Channel Plugin 最终把回复发送回外部渠道

最关键的设计点是：

- Channel Plugin 负责“边界翻译”
- Routing 负责“会话归属”
- Agent Runtime 负责“推理和工具调用”
- Reply Dispatcher 负责“把回复稳定地发出去”

---

## 1. 为什么要把消息链路拆成这么多层

如果只是做一个简单 bot，常见写法是：

```text
收到 webhook -> 拼 prompt -> 调 LLM -> 回复 webhook
```

但 OpenClaw 不这么做，因为它需要同时处理：

- 多个渠道
- 多会话隔离
- 路由绑定
- Session transcript 持久化
- Agent 工具调用与多轮推理
- typing / block reply / final reply
- 同一个 reply 被不同渠道正确发送

所以它把消息链路拆成了几个稳定阶段，每一层只做一类工作。

---

## 2. 总体链路图

```mermaid
flowchart LR
    A[External Channel Message] --> B[Channel Plugin Gateway Runtime]
    B --> C[Inbound Handler]
    C --> D[resolveAgentRoute]
    D --> E[Session Store]
    E --> F[dispatchInboundReplyWithBase]
    F --> G[Reply Dispatcher]
    G --> H[Agent Runtime]
    H --> I[ReplyPayload]
    I --> J[Outbound Deliverer]
    J --> K[Channel Plugin Outbound]
    K --> L[External Channel Reply]
```

---

## 3. 关键实现路径

## 3.1 入站阶段：Channel Plugin 先接住外部消息

一个轻量且完整的真实例子是 `qa-channel`。

关键文件：

- [extensions/qa-channel/src/gateway.ts](extensions/qa-channel/src/gateway.ts)
- [extensions/qa-channel/src/inbound.ts](extensions/qa-channel/src/inbound.ts)

在 [extensions/qa-channel/src/gateway.ts](extensions/qa-channel/src/gateway.ts) 中，`startQaGatewayAccount(...)` 会在一个循环里不断轮询外部消息源：

- 校验账号是否已配置
- 更新运行状态 `ctx.setStatus(...)`
- `pollQaBus(...)` 拉取消息
- 对每条入站消息调用 `handleQaInbound(...)`

这说明外部消息并不是直接进入 Agent，而是先进入渠道自己的“网关运行逻辑”。

### 这一层的职责

| 职责 | 说明 |
| --- | --- |
| 保持与外部渠道的连接 | 轮询、socket、webhook、SDK 事件均可 |
| 将渠道事件转成内部 inbound 对象 | 渠道特有解析发生在这里 |
| 把消息交给后续统一链路 | 不在这里直接写死 Agent 逻辑 |

---

## 3.2 路由阶段：先决定消息属于哪个 agent / session

在 [extensions/qa-channel/src/inbound.ts](extensions/qa-channel/src/inbound.ts) 中，最关键的一步是：

```ts
const route = runtime.channel.routing.resolveAgentRoute({ ... })
```

真正的路由实现位于 [src/routing/resolve-route.ts](src/routing/resolve-route.ts)。

这个阶段会根据：

- `channel`
- `accountId`
- `peer`
- `parentPeer`
- `dmScope`
- `bindings`
- `guildId / teamId / memberRoleIds`

来确定：

- `agentId`
- `sessionKey`
- `mainSessionKey`
- `matchedBy`

### 为什么 route 这么重要

因为在 OpenClaw 里，消息不是“发给某个 bot”，而是“落入某个 agent 会话”。

这一步解决的是：

> 这条消息应当进入哪个 agent 的哪个 session？

### 这一层产出的核心结果

| 字段 | 作用 |
| --- | --- |
| `agentId` | 选中哪个 agent |
| `sessionKey` | 这条消息归属哪个隔离会话 |
| `matchedBy` | 是通过 peer binding、parent binding 还是 default 命中的 |

---

## 3.3 Session 阶段：先写入入站上下文，再触发回复

在 [extensions/qa-channel/src/inbound.ts](extensions/qa-channel/src/inbound.ts) 中，route 计算完成后，插件会继续做两件事：

1. 组装 `ctxPayload`
2. 调用 `dispatchInboundReplyWithBase(...)`

相关 helper 在 [src/plugin-sdk/inbound-reply-dispatch.ts](src/plugin-sdk/inbound-reply-dispatch.ts)。

这个 helper 做的事情非常重要：

### 第一步：记录 session

它会先调用：

- `recordInboundSession(...)`

把这次入站消息落进 session transcript / store。

### 第二步：再调 reply dispatcher

然后调用：

- `dispatchReplyWithBufferedBlockDispatcher(...)`

这意味着 OpenClaw 的原则是：

> 先让消息进入系统的正式会话历史，再开始生成回复。

这比很多 bot 的“先调模型，再顺手记一下日志”更稳定，也更符合多轮 agent 对 transcript 的依赖。

### 这一层的关键职责

| 职责 | 说明 |
| --- | --- |
| 落 Session 记录 | 让后续 Agent 看见真实上下文 |
| 构造 Reply Pipeline | 组装统一回复分发能力 |
| 把上下文交给 Agent 回复管道 | 进入真正的 AI 处理阶段 |

---

## 3.4 Agent 阶段：真正的推理与工具调用发生在这里

从源码组织上看，Agent 运行时主入口在：

- [src/agents/agent-command.ts](src/agents/agent-command.ts)

而 Agent 完整执行核心在：

- [src/agents/pi-embedded-runner/run.ts](src/agents/pi-embedded-runner/run.ts)
- [src/agents/pi-embedded-runner/run/attempt.ts](src/agents/pi-embedded-runner/run/attempt.ts)

这一层不是普通的单次 LLM 调用，而是一个带恢复与多轮工具调用的 agent runtime。

### 它大致会做什么

1. 读取当前 session transcript
2. 组装系统提示、skills、bootstrap context
3. 解析模型 / provider / auth profile
4. 进入模型推理
5. 如果模型调用工具，则执行工具并继续回环
6. 生成 block replies / final replies / tool results
7. 返回结构化 payloads

你可以把它理解成：

```mermaid
flowchart TD
    A[Session Context] --> B[Build Prompt]
    B --> C[Select Model / Provider]
    C --> D[LLM Turn]
    D -->|tool call| E[Run Tool]
    E --> D
    D -->|final reply| F[ReplyPayloads]
```

这一步解决的是：

> 针对这条入站消息，系统应当回复什么，以及是否需要工具调用。

---

## 3.5 Reply Dispatcher 阶段：把回复变成稳定的出站流水线

相关文件：

- [src/auto-reply/reply/reply-dispatcher.ts](src/auto-reply/reply/reply-dispatcher.ts)

这一层经常被低估，但它是整个出站链路稳定性的关键。

`ReplyDispatcher` 主要负责：

- 接收 `tool / block / final` 三种回复类型
- 对回复做 normalize
- 串行发送，保证顺序
- 统计 queued / failed 状态
- 在全部发送完成后发出 idle / complete 信号

这说明它不是一个简单的 `deliver(payload)` wrapper，而是一个小型发送状态机。

### 三种回复类型

| 类型 | 含义 |
| --- | --- |
| `tool` | 工具结果类输出 |
| `block` | 中间分段回复 |
| `final` | 最终回复 |

### 为什么需要 Reply Dispatcher

因为 agent 运行时可能不是一次吐出完整回复，而是：

- 先来一段 block reply
- 再来几段 block reply
- 最后一个 final reply

如果没有统一 dispatcher，渠道插件自己很容易发乱顺序、重复发送、提前结束 typing 或过早回收状态。

---

## 3.6 出站阶段：最终还是由 Channel Plugin 发回外部渠道

出站链路涉及两个关键层：

- Agent command delivery
- Channel outbound adapter

相关文件：

- [src/agents/command/delivery.ts](src/agents/command/delivery.ts)
- [src/channels/plugins/types.adapters.ts](src/channels/plugins/types.adapters.ts)

在 [src/agents/command/delivery.ts](src/agents/command/delivery.ts) 中，可以看到几个关键动作：

- 根据 session / explicit target 生成 delivery plan
- 找到对应 channel plugin：`getChannelPlugin(...)`
- 规范化 reply payload
- 交给统一 outbound deliverer

而真正如何发文字、媒体、poll，仍然由 Channel Plugin 的 `ChannelOutboundAdapter` 决定。

这一步体现的分层是：

- Core 决定“发到哪里、发什么、按什么会话上下文发”
- Channel Plugin 决定“这个渠道具体怎么发”

---

## 4. 用 qa-channel 串一次完整时序

下面用 `qa-channel` 串一次比较容易讲解的完整链路。

```mermaid
sequenceDiagram
    participant Ext as QA Bus
    participant GW as startQaGatewayAccount
    participant In as handleQaInbound
    participant Rt as resolveAgentRoute
    participant Sess as recordInboundSession
    participant Disp as dispatchReplyWithBufferedBlockDispatcher
    participant Agent as Agent Runtime
    participant Out as deliver()
    participant Ext2 as QA Bus Reply

    Ext->>GW: inbound-message event
    GW->>In: handleQaInbound(message)
    In->>Rt: resolveAgentRoute(...)
    Rt-->>In: agentId + sessionKey
    In->>Sess: recordInboundSession(...)
    In->>Disp: dispatchReplyWithBufferedBlockDispatcher(...)
    Disp->>Agent: generate reply
    Agent-->>Disp: ReplyPayloads
    Disp->>Out: normalized outbound payload
    Out->>Ext2: sendQaBusMessage(...)
```

### 这条链路的关键点

| 节点 | 核心作用 |
| --- | --- |
| `startQaGatewayAccount` | 长期运行的渠道账户循环 |
| `handleQaInbound` | 渠道入站转系统上下文 |
| `resolveAgentRoute` | 计算 agent/session 归属 |
| `recordInboundSession` | 让 session transcript 先更新 |
| `dispatchReplyWithBufferedBlockDispatcher` | 驱动 agent 生成回复 |
| `deliver` | 把 payload 送回渠道 |

---

## 5. 一些容易看错的地方

## 5.1 不是 Channel Plugin 自己在直接调 Agent

从表面看，`handleQaInbound(...)` 最后好像“直接 dispatch 了回复”，容易误以为插件自己就是 agent 调度器。

但更准确地说：

- Channel Plugin 只是在调用系统提供的 reply pipeline
- 真正的 agent 执行、模型选择、工具调用都在 core runtime

也就是说，插件触发了系统，而不是插件自己实现了系统。

## 5.2 Routing 才是 session 正确性的关键

Channel Plugin 的主要责任之一，不只是把消息接进来，更重要的是为 Routing 提供足够正确的：

- channel
- accountId
- peer
- parentPeer
- threadId
- chatType

如果这些语义给错了，后面的 agent 运行虽然还会发生，但会落到错误 session，最终造成串会话或回复位置错误。

## 5.3 Reply Dispatcher 的价值常被低估

很多人容易把它看成“转发器”。

实际上它承担了：

- 发送顺序控制
- normalization
- idle / complete 协调
- 失败统计
- human-delay / typing 协作

如果没有这层，复杂渠道上的回复体验会明显变差。

---

## 6. 分享时可直接使用的总结结论

### 一句话版本

> Channel Plugin 负责把外部渠道消息翻译为 OpenClaw 的内部语义，而 Gateway + Routing + Agent Runtime + Reply Dispatcher 负责把这条消息变成系统级会话处理流程，并最终再交还给 Channel Plugin 发回外部渠道。

### 稍长版本

> OpenClaw 的消息链路采用了边界翻译与核心调度分离的设计。Channel Plugin 不直接承担完整 bot 逻辑，而是负责渠道适配；真正的路由、会话持久化、Agent 推理和统一回复分发由核心系统完成。这种分层让多渠道接入、会话隔离和 Agent 运行时能够长期演进而不互相污染。

---

## 7. 推荐源码阅读顺序

如果你想沿着消息链路读代码，推荐顺序如下：

1. [extensions/qa-channel/src/gateway.ts](extensions/qa-channel/src/gateway.ts)
2. [extensions/qa-channel/src/inbound.ts](extensions/qa-channel/src/inbound.ts)
3. [src/routing/resolve-route.ts](src/routing/resolve-route.ts)
4. [src/plugin-sdk/inbound-reply-dispatch.ts](src/plugin-sdk/inbound-reply-dispatch.ts)
5. [src/agents/agent-command.ts](src/agents/agent-command.ts)
6. [src/agents/pi-embedded-runner/run.ts](src/agents/pi-embedded-runner/run.ts)
7. [src/agents/pi-embedded-runner/run/attempt.ts](src/agents/pi-embedded-runner/run/attempt.ts)
8. [src/auto-reply/reply/reply-dispatcher.ts](src/auto-reply/reply/reply-dispatcher.ts)
9. [src/agents/command/delivery.ts](src/agents/command/delivery.ts)
10. [src/channels/plugins/types.adapters.ts](src/channels/plugins/types.adapters.ts)

---

## 附录：角色分工速查表

| 模块 | 角色 |
| --- | --- |
| Channel Plugin Gateway Runtime | 接住外部消息、维护渠道账户生命周期 |
| Inbound Handler | 组装上下文、构造 route 输入 |
| Routing | 决定 agentId 和 sessionKey |
| Session Store | 记录这次消息属于哪个会话 |
| Agent Runtime | 完成推理、工具调用、生成回复 |
| Reply Dispatcher | 串行组织 tool/block/final 回复 |
| Outbound Adapter | 真正调用渠道 API 发回消息 |
