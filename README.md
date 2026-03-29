# ClawCli

ClawCli 是一个面向 OpenClaw Gateway 的独立 CLI/TUI 项目，目标是在终端中提供一个更直接、更精准、更可控的 OpenClaw 工作台。

当前仓库主要用于沉淀该项目的设计方案。第一阶段重点不是复刻 Web 前端，也不是包装 OpenClaw 官方 TUI，而是围绕 Gateway 原生语义建立一条稳定、可扩展的终端交互链路。

## 项目背景

现有面向产品层的聚合接口通常会对底层协议做收敛和裁剪，例如重包装原生标识、规整历史消息、隐藏部分实时事件，或者在传输层之上叠加业务决策。

这类抽象对上层产品是合理的，但会削弱 CLI 对 OpenClaw 原始能力的贴合度。ClawCli 因此选择以 OpenClaw Gateway WebSocket 协议作为主接入层，尽量减少中间语义翻译，直接处理会话、run、流式事件和连接状态。

## 项目目标

ClawCli 第一阶段的目标是构建一个贴近 Gateway 原语、强调键盘效率、兼顾调试能力的终端工作台。

阶段目标包括：

- 直接连接 OpenClaw Gateway
- 读取和切换会话
- 查看会话历史
- 发送消息并接收流式输出
- 停止当前 run
- 展示关键运行状态、错误和诊断信息
- 保持终端中的高效率聊天体验

## 项目定位

ClawCli 的定位是：

- 一个 OpenClaw Gateway 的自定义原生客户端
- 一个为后续产品形态预留的终端实验场
- 一个贴近 OpenClaw 原始语义的交互层

ClawCli 不是：

- 中间聚合 API 的 TUI 封装
- OpenClaw 官方 TUI 的替代品
- 只面向脚本调用的一组一次性命令集合

推荐的基础连接关系为：

```text
ClawCli <-> OpenClaw Gateway WebSocket
```

## 设计原则

- Gateway-first：直接围绕 Gateway 协议建模，优先使用 `sessionKey`、`runId`、连接状态和流式事件等原生概念
- 协议保真：不通过抹平协议语义来换取界面简化，原始 payload 至少应可保留、可诊断、可追踪
- 聊天优先：主界面首先服务聊天与会话切换，诊断信息默认折叠、按需展开
- 键盘优先：连接、重连、切换会话、发送消息、停止 run、打开诊断区等关键操作均应支持纯键盘完成
- 分层解耦：UI 不直接耦合 WebSocket 细节，保留 transport 抽象，便于 mock、协议回放和后续演进

## 第一阶段范围

第一阶段聚焦一个最小但完整的聊天闭环，建议以单进程 TUI 作为主要产品形态，而不是先做大量一次性 CLI 命令。

建议优先实现：

1. Gateway 连接与鉴权
2. 会话列表读取
3. 当前会话历史读取
4. 发送消息
5. 流式展示
6. 停止 run
7. 自动重连
8. Diagnostics

第一阶段暂不覆盖：

- ACP/ACPX 驱动外部 CLI 工具
- 文件树、diff 预览、复杂 tool cards
- 多用户和权限体系
- 面向普通终端用户的大而全命令系统
- 作为 HTTP/SSE 聚合层外壳的终端客户端

## 架构方向

方案建议将系统拆分为四层：

- Transport Layer：负责 Gateway WebSocket 连接、鉴权、请求响应匹配、订阅、心跳、重连和原始错误收集
- Protocol Layer：负责解析 Gateway 消息，维护 session、run、message、activity 等原生语义，并保留原始 payload
- Domain Layer：负责会话列表、当前会话、消息流、live buffer、active run、连接状态和错误恢复
- TUI Layer：负责布局、焦点、快捷键、滚动渲染和 diagnostics 视图

状态模型至少应覆盖：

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

## 当前状态

当前仓库处于设计基线阶段，核心实现尚未开始。现阶段的主要产出是第一版 CLI/TUI 设计方案，用于明确：

- 为什么选择 Gateway 直连
- 第一阶段的产品边界与非目标
- 终端工作台的信息架构
- 关键交互流程与状态模型
- MVP 的完成标准

当项目满足以下条件时，可视为第一版 MVP：

- 能直接连接 OpenClaw Gateway
- 能读取并切换会话
- 能发送消息并看到流式响应
- 能停止 run

## 文档

- [CLI 设计方案](./docs/cli-design-plan.md)

## 后续工作

下一步建议按设计文档中的最小闭环顺序推进实现，先验证三件事：

- Gateway 直连是否稳定
- 事件归并模型是否成立
- TUI 在流式输出场景下是否足够顺滑
