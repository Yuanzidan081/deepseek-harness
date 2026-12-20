# 远程遥控 DSH 最小可行复刻计划

本文档记录复刻 `liguobao/ds-harness-remote` 的分阶段计划。目标不是一次追平它的全部客户端矩阵，而是先用最小闭环验证最不确定的部分，再逐层加固。

## 一、参考项目剖析

参考项目 `liguobao/ds-harness-remote` 是一个基于 DeepSeek Harness 插件机制构建的远程访问方案，不是传统意义上的「服务端 + 客户端 App」。

| 层 | 做法 |
| --- | --- |
| 载体 | 装进 DSH 的插件机制，作为 sidebar 的一个 Remote 入口 |
| 网络 | Host 主动出站连接协调服务器，无公网端口、无端口转发 |
| 传输 | 按 `LAN → P2P(WebRTC) → TURN(coturn) → Relay(WebSocket)` 顺序协商回退 |
| 加密 | `Noise_IK_25519_ChaChaPoly_SHA256`，端到端，服务端只见密文 |
| 业务面 | 不传屏幕，只转发原生 Harness API 的 RPC 与流，权限与审批仍在 Host |
| 多后端 | ACP（Codex、Cursor、Claude、OpenCode 等）作为可插拔 adapter |

## 二、工作量分布

参考项目的复杂度按模块排序如下：

1. 协议与加密层：Noise 握手、设备身份密钥固定、重放保护、双端身份校验。决定安全性，必须自己做对。
2. 传输协商与回退：WebRTC 信令、ICE/TURN、断线重连语义、多路 RPC 与流隔离。
3. Host 插件：把 DSH 的 service 暴露成可远程调用的 RPC，并收窄权限边界（只读文件预览、目录列举、终端开关）。
4. 客户端投影：Web、Android、iOS 复用原生 Harness UI。这是它宣称「复用原生界面」的关键，也是最省事的做法。

## 三、分阶段计划

总体原则：先用最小闭环跑通最不确定的部分，不追求一次追平参考项目的全部客户端。

### 阶段 0：可行性探针

目的：确认 DSH 的扩展点能否撑住「远程暴露原生 API」这件事。

- 阅读 `docs/cookbook/extension-cookbook.md`、`docs/api-gateway.md`、`docs/cookbook/adding-a-remote-api.md`、`packages/extensions/README.md`。
- 搞清楚第三方插件的 `dsh-plugin.json` 约定、sidebar 贡献点、service 暴露方式。
- 确认 DSH 是否已有现成的 remote carrier（参考项目 README 提到官方 Typert Remote carrier 与 ApiProxy，这是关键前提）。

产出：一份「可行 / 不可行 / 需要改 DSH 本体」的结论。

### 阶段 1：单机直连原型

- Host 插件起一个本地 WebSocket（不出网），客户端连上，转发一个 session 的 RPC。
- 先不做加密，只证明「远程调用原生 Harness API」这件事成立。

### 阶段 2：出站与中继

- 加一个极简 Server：账号、设备注册、双向转发。
- Host 主动出站、鉴权、连接编排。
- 此时仍是明文，但拓扑已经对了。

### 阶段 3：端到端加密

- 引入 Noise 握手、设备身份密钥对、服务端只转发密文。
- 这是安全命门，做完再谈 P2P。

### 阶段 4：P2P 与 TURN 回退

- WebRTC 信令、ICE、coturn，实现 `LAN → P2P → TURN → Relay` 的降级链。

### 阶段 5：客户端投影与 ACP

- Web 端复用原生 UI；ACP adapter 化。
- 这一步才需要手上有 Codex、Cursor、Claude 的可执行文件。

## 四、待定事项

以下三项直接决定后续实现强度，动手前需要确认：

1. 目标形态：只要 Web 客户端，还是也要 Android 与 iOS。建议先只做 Web。
2. 自托管边界：只给自己用（单一账号、可信网络），还是准备公开给别人用。这决定加密与鉴权要做到什么强度。
3. 是否复用代码：参考项目为 MIT 协议，可以直接看它的 `packages/` 实现（尤其协议层）再自己重写，也可以完全从零。前者快很多，但需要保持 MIT 署名。

## 五、下一步

先完成阶段 0：花一点时间把本仓库的插件机制摸清楚。整个方案成立与否取决于 DSH 的扩展点能不能撑住「远程暴露原生 API」。阶段 0 之后再进入阶段 1 的代码实现。