# AIClawChannels CLI 设计方案

本文档用于定义 AIClawChannels 自定义 CLI/TUI 的第一版设计基线。

这次方案的前提已经调整为：

- CLI 的目标是更直接、更精准地连接 OpenClaw
- CLI 以 OpenClaw Gateway WebSocket 协议为主接入层
- CLI 视为独立项目，不依赖当前仓库里的 backend

## 1. 设计目标

CLI 第一阶段的目标不是复刻 Web 前端，也不是包装 OpenClaw 官方 TUI，而是提供一个贴近 Gateway 原语、可控、可扩展的终端工作台。

第一阶段希望实现：

- 直接连接 OpenClaw Gateway
- 读取和切换会话
- 查看会话历史
- 发送消息并接收流式输出
- 停止 run
- 展示关键运行状态、错误和诊断信息
- 保持终端中的高效率聊天体验

第一阶段暂不覆盖：

- ACP/ACPX 驱动外部 CLI 工具
- 文件树、diff 预览、复杂 tool cards
- 多用户和权限体系
- 面向普通终端用户的大而全命令系统
- 作为任何 HTTP/SSE 聚合层的终端壳

## 2. 定位

该 CLI 的定位是：

- 一个 OpenClaw Gateway 的自定义原生客户端
- 一个为 AIClawChannels 后续产品形态预留的终端实验场
- 一个贴近 OpenClaw 原始语义的交互层

它不是：

- 任何中间聚合 API 的 TUI 封装
- OpenClaw 官方 TUI 的替代品
- 只适合脚本调用的命令行工具集

推荐架构：

```text
AIClawChannels CLI/TUI <-> OpenClaw Gateway WebSocket
```

## 3. 为什么采用纯 Gateway 直连
如果目标是“更直接、更精准地跟 OpenClaw 联接”，CLI 就不应该建立在中间聚合层之上。

原因在于聚合层通常会做收敛和裁剪：

- 对外暴露自定义 contract，而不是 Gateway 原始协议
- 会把 `sessionKey` 等原生标识再包装成业务 ID
- 会对历史消息和实时事件做规整或裁剪
- 会在 transport 之外叠加业务化决策

这些收敛对上层产品客户端可能合理，但会降低 CLI 对 OpenClaw 原始能力的贴合度。

所以该 CLI 的主原则是：

- 优先保持协议保真
- 尽量少做中间语义翻译
- 在 CLI 内直接处理 Gateway 会话、run、事件和连接状态

## 4. 核心设计原则

### 4.1 Gateway-first

CLI 直接面向 Gateway 协议建模，而不是先以 backend DTO 建模再回推。

主状态、主标识和主流程都优先使用 Gateway 原生概念，例如：

- `sessionKey`
- `runId`
- 连接状态
- 流式事件
- 原始消息结构

### 4.2 协议保真优先于界面简化

界面可以简洁，但不能靠丢弃协议语义换简洁。

如果某类事件、字段或状态对 OpenClaw 是一等概念，CLI 至少要：

- 能保留它
- 能诊断它
- 能在调试视图中看到它

即使主聊天区不直接展示，也不能在架构上先抹掉。

### 4.3 聊天优先

虽然要保真，主体验仍然必须是聊天工作台，而不是协议抓包器。

用户进入 CLI 后，应优先看到：

- 当前连接状态
- 当前会话
- 消息流
- 输入区
- 当前 run 状态

调试和诊断信息默认折叠，按需展开。

### 4.4 键盘优先

所有关键操作都必须支持纯键盘完成：

- 连接和重连
- 切换会话
- 新建或定位会话
- 发送消息
- 停止 run
- 打开诊断区

### 4.5 适配层分离

CLI 的 UI 层不应直接耦合到底层 WebSocket 细节。

即使第一版只做 Gateway 直连，也应抽象出 transport interface，避免以后：

- 无法做 mock
- 无法做协议回放测试
- 无法做协议层演进

## 5. 总体架构

建议分为四层：

### 5.1 Transport Layer

负责：

- Gateway WebSocket 建连
- 握手和鉴权
- 请求响应匹配
- 订阅与事件分发
- 心跳和自动重连
- 原始错误收集

### 5.2 Protocol Layer

负责：

- 将 Gateway 原始消息解析成内部事件
- 维护 session、run、message、activity 的原生语义
- 尽量保留原始 payload，供诊断视图使用

### 5.3 Domain Layer

负责：

- 当前选中会话
- 聊天消息流
- live response buffer
- active run
- 会话列表
- 连接状态
- 错误恢复

### 5.4 TUI Layer

负责：

- 面板布局
- 输入焦点
- 快捷键
- 滚动和渲染策略
- 诊断视图

## 6. 形态选择

建议做单进程 TUI，而不是纯命令式 CLI。

推荐形态：

- `aiclaw-cli` 启动后进入持续运行的终端工作台
- 在一个界面里完成连接、会话切换、聊天和诊断

不推荐把第一版做成大量一次性命令：

- `aiclaw sessions list`
- `aiclaw chat send`
- `aiclaw run abort`

这些命令可作为后续补充，但不适合作为主产品形态。

可选技术方向：

- `Ink + React + TypeScript`
- `blessed` / `neo-blessed`

建议优先 `Ink + TypeScript`，原因是：

- 组件边界清晰
- 异步状态和终端事件更易组织
- 未来如果要把一部分状态模型复用到别的客户端，迁移成本更低

## 7. 信息架构

建议采用单工作台布局。

### 7.1 主界面结构

```text
┌──────────────────────────────────────────────────────────────┐
│ Top Bar                                                      │
│ Gateway状态 | 当前会话 | 当前run | 模式 | 快捷键提示        │
├────────────────┬─────────────────────────────────────────────┤
│ Sessions Panel │ Chat Canvas                                 │
│ - 会话列表      │ - 历史消息                                   │
│ - 当前高亮      │ - live response                              │
│ - 新建入口      │ - activity strip                             │
├────────────────┴─────────────────────────────────────────────┤
│ Composer: > 输入消息...                             [Stop]   │
├──────────────────────────────────────────────────────────────┤
│ Diagnostics / Raw Events / Errors                            │
└──────────────────────────────────────────────────────────────┘
```

默认主界面包含：

- 顶部状态条
- 左侧会话区
- 中央聊天区
- 底部输入区

诊断区默认折叠。

### 7.2 会话区

会话区用于：

- 展示 Gateway 返回的会话列表
- 高亮当前会话
- 提供快速选择
- 展示必要的标题、更新时间、预览摘要

注意：

- 第一版内部应以 `sessionKey` 为真实标识
- 是否同时展示更友好的标题，可由 UI 再派生
- 不应依赖 backend 那种额外封装出的业务 `sessionId`

### 7.3 聊天区

聊天区用于：

- 展示历史消息
- 展示用户输入后的即时回显
- 展示流式输出
- 展示轻量 activity
- 展示中断、失败等 notice

设计要求：

- 主视图优先渲染用户真正关心的文本内容
- 原始事件细节不塞进主聊天区
- 流式期间减少全量重绘

### 7.4 输入区

输入区用于：

- 输入消息
- 发送消息
- 停止 run

设计要求：

- 默认保持低高度
- `activeRun` 存在时可将输入设为只读
- `Stop` 只在当前存在可中止 run 时可用

### 7.5 诊断区

诊断区用于：

- 展示连接状态
- 展示最近一次错误
- 展示当前 `sessionKey`
- 展示当前 `runId`
- 展示最近若干条原始 Gateway 事件

这是保留协议保真的关键区域。

## 8. 状态模型

CLI 至少应统一维护以下状态：

- `connectionState`
- `authState`
- `sessions`
- `selectedSessionKey`
- `messagesBySessionKey`
- `liveBufferBySessionKey`
- `activeRunBySessionKey`
- `recentRawEvents`
- `lastError`
- `composerDraft`
- `diagnosticsOpen`

### 8.1 连接状态

建议定义：

- `idle`
- `connecting`
- `open`
- `reconnecting`
- `closed`
- `error`

### 8.2 Run 状态

建议定义：

- `idle`
- `sending`
- `streaming`
- `aborting`
- `completed`
- `failed`

### 8.3 消息状态

建议分为两层：

- `normalized messages`
- `raw event trail`

说明：

- `normalized messages` 服务主聊天区渲染
- `raw event trail` 服务诊断与协议排错

不要只保留一种，否则要么主界面太脏，要么失去协议可见性。

## 9. 与 Gateway 的交互模型

第一版 CLI 应尽量基于 Gateway 原生方法与事件实现。

已从当前仓库可确认的相关方法包括：

- `sessions.list`
- `sessions.patch`
- `chat.history`
- `chat.send`
- `chat.abort`

这些方法可以作为 CLI 的初步实现基线。

需要注意：

- CLI 是否支持额外 Gateway 原生能力，应在实现前再按 Gateway 文档和实际返回值补齐

## 10. 关键交互流程

### 10.1 启动与连接

1. CLI 启动
2. 建立 Gateway WebSocket 连接
3. 完成鉴权和初始化
4. 拉取会话列表
5. 默认选中最近活跃会话
6. 拉取该会话历史
7. 准备接收该会话的实时事件

如果连接失败：

- 顶部状态条明确显示失败
- 保留错误详情到 diagnostics
- 允许用户手动重连

### 10.2 切换会话

1. 用户在会话区移动选中项
2. 确认切换
3. 清理旧会话的 live 状态
4. 拉取目标会话历史
5. 将实时事件焦点切到目标会话

如果 Gateway 协议支持多会话并行订阅，UI 仍建议默认只聚焦一个当前会话。

### 10.3 发送消息

1. 用户输入消息
2. CLI 生成本地请求标识
3. 调用 Gateway `chat.send`
4. 立即把用户消息写入本地视图
5. 记录返回的 `runId`
6. 进入 `sending` 或 `streaming` 状态
7. 持续接收流式事件并更新 live buffer
8. run 完成后将结果落地

### 10.4 停止 run

1. 用户触发 `Stop`
2. 调用 Gateway `chat.abort`
3. 状态切为 `aborting`
4. 收到对应结束事件后清理 active run

### 10.5 重连

1. 连接断开
2. 状态切为 `reconnecting`
3. 按退避策略重连
4. 重连成功后重新同步当前会话和必要状态
5. 必要时补拉当前会话历史，收敛 live 状态

## 11. 快捷键建议

建议第一版只保留少量高频快捷键：

- `Ctrl+J` / `Ctrl+K`: 在会话列表中上下移动
- `Enter`: 发送当前输入
- `Ctrl+S`: 停止当前 run
- `Ctrl+R`: 手动重连 Gateway
- `Ctrl+D`: 打开或关闭 diagnostics
- `Ctrl+L`: 重载当前会话历史
- `Ctrl+C`: 退出

如果后续确实需要命令模式，再补最小集合，不要一开始堆太多 slash commands。

## 12. 实现建议

### 12.1 Transport 抽象

建议定义统一接口，例如：

- `connect()`
- `disconnect()`
- `listSessions()`
- `getHistory(sessionKey)`
- `sendMessage(sessionKey, input)`
- `abortRun(sessionKey, runId)`
- `subscribe(listener)`

然后实现一个明确的 `gateway-transport`。

如未来确实需要 mock 或协议回放，可在此接口下增加测试用 transport，但不把任何 HTTP/SSE 兼容层纳入第一版设计。

### 12.2 先做最小闭环

实现顺序建议：

1. Gateway 连接与鉴权
2. 会话列表读取
3. 当前会话历史读取
4. 发送消息
5. 流式展示
6. 停止 run
7. 自动重连
8. diagnostics

### 12.3 不要过早产品化

第一版先验证三件事：

- Gateway 直连是否稳定
- 事件归并模型是否成立
- TUI 渲染在流式场景下是否足够顺滑

不要一开始就投入大量时间做视觉修饰或复杂命令体系。

## 13. 项目边界

该 CLI 按独立项目思路设计：

- 主链路只连接 OpenClaw Gateway
- 不依赖当前仓库中的 backend 才能工作
- 不以共享现有 HTTP/SSE contract 为目标

当前仓库中的 backend 最多只作为参考实现，用于帮助理解 Gateway 调用方式，不属于 CLI 架构的一部分。

## 14. 风险与约束

### 14.1 协议变动风险

由于 CLI 更贴近 Gateway，Gateway 协议变化会更直接地影响 CLI。

这不是坏事，但要求：

- transport 和 protocol 层要分离
- diagnostics 要足够好用
- 必要时保留协议版本适配能力

### 14.2 终端渲染压力

流式输出时若每个 token 都触发大面积重绘，终端体验会明显变差。

需要：

- 限制重绘频率
- 只刷新必要区域
- 对长消息采用增量渲染

### 14.3 语义选择压力

Gateway 的原生事件和消息结构可能比面向产品层的 DTO 更复杂。

这意味着 CLI 必须明确区分：

- 主聊天视图中的“用户可读摘要”
- diagnostics 中的“原始协议事实”

## 15. 完成标准

当 CLI 满足以下条件时，可视为第一版 MVP：

- 能直接连接 OpenClaw Gateway
- 能读取并切换会话
- 能发送消息并看到流式响应
- 能停止 run
- 能在断线后自动重连
- 能在 diagnostics 中看到关键原始事件和错误
- 主体验完全建立在 Gateway 直连之上
