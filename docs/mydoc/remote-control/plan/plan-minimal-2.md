# 远程遥控 DSH 最小可行计划 · 第二版（LiveShare 增量路线）

本文档是 [`plan-minimal.md`](./plan-minimal.md) 的修订版，依据 [`stage-0-findings.md`](./stage-0-findings.md) 的探针结论重写。第一版假设要「从零复刻 `liguobao/ds-harness-remote`」；阶段 0 证明这个前提过时了——DSH 已自带 `@deepseek-ai/dsh-experimental-liveshare`，远程暴露原生 API 的全链路已经跑通。因此本版把目标从「复刻」改为「在 LiveShare 之上做增量」。

## 一、被阶段 0 改写的三条前提

| 第一版的假设 | 阶段 0 的事实 | 对本计划的影响 |
| --- | --- | --- |
| 需要先验证「远程调用原生 Harness API」是否成立 | 已成立，LiveShare 用 Typert Remote Gateway + Connection 完整复用原生 RPC 与流 | 阶段 1 从「证明成立」降级为「跑通并读懂」 |
| 需要自建 carrier / ApiProxy | 现成：`ctx.typertGateway`、`ctx.remote`、`/api` + `remote.mux`；旧称 ApiProxy 已演进为 Connection + Gateway | 不再造轮子 |
| 插件用 `dsh-plugin.json` 描述、从 sidebar 挂入口 | DSH 无此文件；契约是 `package.json` 的 `dsh` 字段（`dsh.bundle` + `dsh.client`）；入口用 slot 注册 | 阶段 1 的实现细节全部改写 |

## 二、真实增量只有三项

阶段 0 逐项比对后，本方案相对 LiveShare 的差异收敛为三处，且都不是「改核心」：

1. **端到端加密（Noise）**：LiveShare 明文经 Relay，靠 TLS + `gatewayToken` + owner credential 鉴权。若要求「服务端只见密文」，需在 transport 层插入 Noise，不动 Typert Remote 契约。这是安全命门，也是第一版就判定「必须自己做对」的部分。
2. **P2P / TURN 回退**：LiveShare 只实现 `relay`；`ShareConnection.direct` 已在协议里占位并注明「该路径实现时再加 transport 参数」。这是明确的扩展点。
3. **自建 Relay Server**：LiveShare 的 Relay 实现（OAuth、DB、路由）不在本包内，需要自己写。

其余部分——载体、编解码、多路流、权限边界、客户端投影、Host 主动出站、重连退避——直接沿用 LiveShare。

## 三、分阶段计划

总体原则：先用最小成本把 LiveShare 跑起来建立直观认识，再逐个攻三项真实增量。每一项都做成 LiveShare 与 DSH 核心之外的外挂。

### 阶段 1：跑通 LiveShare 最小配置

目的：不写新代码，先让现有实现跑起来，建立对 wire 帧与 carrier 的直观认识。

- 在 profile 里启用 `liveshare` bundle（`dsh.bundle.listedByDefault` 为 `false`，需显式选中）。
- 连一个 loopback / 本地 Relay，用 `src/identity/mock.ts` 的 loopback 身份 provider 做本地验证。
- 走一遍 owner 分享 → viewer 接收 → 原生 Web shell 渲染的完整路径。
- 读懂这三段代码：`src/owner-gateway/worker.ts`（Host 主动出站）、`liveshare-protocol/src/viewer-carrier.ts`（客户端投影）、`share-access-state` 与重连退避的既有契约。

产出：一份「最小配置跑通记录」——哪些参数是必需的、哪些 slot 与 principal 参与了链路、Relay 侧最小依赖是什么。

### 阶段 2：自建最小 Relay

目的：把 LiveShare 依赖的外部基础设施变成自己可控的一层，此时仍是明文。

- 实现最小 Relay Server：账号、设备注册、双向转发，复用 `liveshare-protocol` 的帧格式。
- 验证 `gatewayToken` 鉴权、`share-access-state` 状态机、Host 出站重连退避在自建 Relay 上的行为一致。
- 拓扑此时已经对了：Host 主动出站、无公网端口、无端口转发。

产出：可部署的最小 Relay，以及一份与 LiveShare 既有 Relay 的行为对照。

### 阶段 3：端到端加密

目的：达到「服务端只见密文」。这是唯一可能触及 DSH 本体的阶段，也是必须先评估落点的一步。

- 引入 Noise 握手（`Noise_IK_25519_ChaChaPoly_SHA256`）、设备身份密钥对固定、重放保护、双端身份校验。
- 落在 transport / carrier 层，位于 Relay 转发路径之下，不改 Typert Remote 契约：Gateway 仍在 Host，密文在 transport。
- 确认权限与审批仍留在 Host：`dsh-api-remote-access` 的 `share-viewer` principal 与 role/condition 策略不因加密而放宽。
- 验证方式：在 Relay 侧截获流量，确认只见密文。

产出：加密层外挂实现 + 「Relay 无法读取业务面」的可验证证据。若评估结论是必须改 DSH 本体，在此阶段出结论并同步 `docs/architecture.md`。

### 阶段 4：P2P 与 TURN 回退

目的：实现 `LAN → P2P → TURN → Relay` 的降级链。

- 落实 `ShareConnection.direct` 占位：补上该路径的 transport 参数与信令。
- 接入 WebRTC 信令、ICE、coturn。
- 保持阶段 3 的加密层在每条路径上同语义生效。

### 阶段 5：客户端投影与 ACP

- Web 端继续复用原生 UI（`installViewerCarrier` 已做这件事），确认加密与回退不破坏投影。
- ACP adapter 化走 DSH 既有的 subagent / adapter 机制，与本远程层正交；这一步才需要手上有 Codex、Cursor、Claude 的可执行文件。
- Android / iOS 需另做客户端（LiveShare 的 `dsh.client.platform` 只声明 `web`）；建议仍按第一版结论先只做 Web。

## 四、待定事项（沿用第一版，措辞按阶段 0 更新）

1. **目标形态**：LiveShare 只投影 Web。只要 Web，还是也要 Android 与 iOS。建议先只做 Web。
2. **自托管边界**：只给自己用（单一账号、可信网络），还是准备公开给别人用。若公开，阶段 3 的加密与 `remote-access` 策略要一起做严；若只自用，可先接受明文 Relay。
3. **是否复用代码**：复用本仓库的 `packages/experimental/liveshare` 与 `liveshare-protocol`（MIT，且与仓库同源）比参考外部项目更快、更契合。若确实要参考 `liguobao/ds-harness-remote` 的协议层，需保留 MIT 署名。

## 五、下一步

阶段 1 无需新代码：先把 LiveShare 在本地跑通并读懂上面点名的三段代码。阶段 1 的记录将决定阶段 2 自建 Relay 的最小依赖面，也决定阶段 3 加密层的实际落点。真正需要立项评估的是阶段 3——它是整个方案里唯一可能要求改 DSH 本体的地方。