# 阶段 0 可行性探针结论

本文档是 [`plan-minimal.md`](./plan-minimal.md) 阶段 0 的产出：确认 DSH 的扩展点能否撑住「远程暴露原生 API」这件事。

**结论先行：可行，且几乎不需要改 DSH 本体；更准确地说，DSH 已经带着一套完整的官方实现 —— `@deepseek-ai/dsh-experimental-liveshare`。阶段 1-5 的绝大部分工作已经存在。**

下面按探针问题逐条给出证据。

## 一、关键发现：DSH 已有远程访问的完整实现

参考项目 `liguobao/ds-harness-remote` 试图「复刻」的那套东西，在 DSH 里的对应物是 **LiveShare**（opt-in 实验性 bundle）。它覆盖了计划里列出的几乎每一个技术点：

| 计划中的技术点 | DSH 现状 | 证据 |
|---|---|---|
| 载体：装进插件机制，sidebar / UI 入口 | `dsh.bundle` + `dsh.client` 双 face，客户端用 slot 注册入口 | `packages/experimental/liveshare/package.json`、`src/client/index.ts` |
| 网络：Host 主动出站，无公网端口 | `ws` 客户端从 Host 主动连接 Relay，`veteran` 管理重连退避 | `src/owner-gateway/worker.ts`（`new WebSocket(url, { headers: { authorization: Bearer gatewayToken } })`） |
| 传输回退（LAN→P2P→TURN→Relay） | 只实现了 `relay` 一种；`direct` 已在协议里占位但未实现 | `TunnelShareSpec.connection`，`ShareConnection`: `direct` 已 reserved、transport 参数“added when that path is implemented” |
| 端到端加密（Noise_IK） | **没有**。Relay 看到明文，靠 TLS + gatewayToken + owner credential 鉴权 | 无 Noise 相关代码；`gatewayToken`、`x-liveshare-owner-credential` |
| 业务面：转发原生 Harness API RPC 与流 | 完整复用 Typert Remote Gateway + Connection | `ctx.typertGateway`、`/api`、`remote.mux` |
| 多后端 ACP adapter | DSH 已有 `dsh-subagent-acp` / `dsh-subagent-codex` 等（与本方案正交） | `docs/cookbook/extension-cookbook.md` |
| 权限与审批仍在 Host | `dsh-api-remote-access` 的 `share-viewer` principal + role/condition 策略 | `docs/subsystems/liveshare.md` |
| 客户端投影：复用原生 UI | viewer 页面直接由 owner 的 Web shell 渲染，注入 `viewer-carrier.ts` 把 fetch/stream 转成 Relay 调用 | `packages/experimental/liveshare-protocol/src/viewer-carrier.ts` |

## 二、逐条回答阶段 0 的三个探针问题

### 1. 第三方插件的 `dsh-plugin.json` 约定、sidebar 贡献点、service 暴露方式

**`dsh-plugin.json` 不是 DSH 的约定。** DSH 没有这个文件；`.claude-plugin/plugin.json` 属于 Claude Code，只被 `dsh-experimental-claude-code-mods` 桥接读取且明确“不读取 manifest”（见 `docs/subsystems/claude-code-mods.md`）。

DSH 自己的插件契约是 `package.json` 里的 `dsh` 字段：

```json
"dsh": {
  "bundle": { "patch": "./cordis.patch.yml", "listedByDefault": false },
  "client": { "inject": [...], "platform": "web" }
}
```
- **Host 半身**：包入口导出 Cordis 插件（`name`、`inject`、`apply`），通过 `cordis.patch.yml` 的 `insert:` 行挂载（或 profile 在 `dsh.profile.bundles` 里选中）。
- **Client 半身**：`./client` 子路径，导出浏览器侧 Cordis 插件的 `apply(ctx: ClientContext)`。
- **service 暴露方式**：Host 侧注册 Cordis Service（`ctx.<key>`）；要暴露给 Client，就继承 `TypertRemoteService` 并给方法打 `@Remote('name')`（或 `@RemoteScope`），构建期由 `scripts/generate-typert.ts` 生成 `typert.host.*` / `typert.remote-client.*`。`docs/api-gateway.md` 和 `docs/cookbook/adding-a-remote-api.md` 是权威文档。改签名后必须 `pnpm run build:lib`。
- **sidebar 贡献点**：不是 LiveShare 用的入口，但确实存在。`packages/client/ui-sidebar` 提供 `sidebar.panellist`（图标+label 的全局面板行）、`sidebar.panellist.trailing`、`sidebar.panellist.actions`（More 菜单）、`sidebar.session.action`、`sidebar.settings` 等 slot。LiveShare 客户端选择的是更贴合的 `conversation.session.header.utilities`（会话头部的 Share 按钮），而不是 sidebar 面板。若本方案需要「Remote」面板行，用 `sidebar.panellist` 注册即可，这正是参考项目「sidebar 的一个 Remote 入口」在 DSH 里的落点。

### 2. 是否已有现成的 remote carrier（Typert Remote carrier 与 ApiProxy）

**有，而且是官方一等公民，分两层：**

- **Typert Remote carrier**：`docs/api-gateway.md` 描述的 `ctx.remote` / `ctx.typertGateway` / Connection `/api` + `remote.mux` 多路复用。Client 侧 `ctx.remote.<namespace>.<method>()`，返回 `RemoteResult<T>`。这就是“API 契约 + 编解码 + 分发”的 carrier。
- **ApiProxy**：仓库里 `dsh-host-apiproxy` 是旧架构名（`.agents/notes/archived/` 里的历史笔记），当前仓库的现行实现是 **Connection**（`packages/client/connection`：RPC 载体、`/api` trust fence、response envelope）+ **API Gateway**（`packages/api/gateway`）。**这条在阶段 0 需要澄清**：参考项目 README 提到的 “ApiProxy” 在本仓库已演进为 Connection + Gateway 两层；它们提供的能力是同一回事（可信边界的 RPC 载体），只是命名与分层不同。
- **跨对端的可信边界**：`packages/api/remote-access` 提供了 `PeerScope` / `principal` 模型 —— 每个 Peer 声明自己的 principal，Gateway 对非 owner principal 逐个方法、逐个 resource 做 `decide()`。LiveShare 的 `share-viewer` 就是这样一个 principal 种类。这正是参考项目「服务端只转发密文、权限留在 Host」诉求在 DSH 里的对应实现（除了没有 E2E 加密）。

**结论**：现成 carrier 存在，且已经支撑了 LiveShare 的远程暴露。不需要为“能否远程暴露原生 API”这个命题另造轮子。

### 3. 可行性判断

按计划要求给出三选一结论：

> **可行（Feasible），不需要改 DSH 本体。**

理由：
- 远程暴露原生 API 的**全链路**（载体、编解码、多路流、权限边界、客户端投影、Host 主动出站、中继 Server 的协议帧与鉴权）在 LiveShare 里都已跑通并带有子系统文档与测试。
- 本方案与 LiveShare 的**差异点**只有三处，且都不阻塞、都是「在现成基础上加一层」而非「改核心」：
  1. **端到端加密 / Noise**：LiveShare 没有（明文经 Relay）。若阶段 3 要做，需新增，属于 LiveShare 基础之上的增量，不动 DSH 核心。这部分对应计划里“最难、必须自己做对”的协议层。
  2. **P2P / TURN 回退**：LiveShare 只做了 `relay`，`direct` 在协议里已有占位（`ShareConnection`），是明确的扩展点，不必改核心。
  3. **多后端 ACP adapter**：与远程层正交，DSH 已有 subagent/adapter 机制。

## 三、对计划后续阶段的修订建议

基于探针结果，建议把“从零复刻”改为“在 LiveShare 之上做增量”：

- **阶段 1（单机直连原型）**：不再是“先证明远程调用成立”。它已被证明。可改为：跑通 LiveShare 的最小配置（profile 启用 bundle、连一个本地/loopback Relay），建立对 wire 帧与 carrier 的直观认识。loopback 身份 provider `src/identity/mock.ts` 可直接用于本地验证。
- **阶段 2（出站与中继）**：LiveShare 已有出站 + 中继（`tunnel-worker` / `owner-gateway/worker.ts` 主动连 Relay）。可改为：实现/部署一个最小 Relay，验证 `share-access-state`、重连退避、`gatewayToken` 鉴权等既有契约。Relay 的 OAuth/DB/路由不在此包内，是本方案要自己写的部分。
- **阶段 3（端到端加密）**：**保留为真正的重点**。LiveShare 无 E2E；若目标包含“服务端只见密文”，需在 Relay 转发路径上插入 Noise，且不改变 Typert Remote 契约（Gateway 在 Host，密文在 transport 层）。这是需要评估是否改 DSH 本体的关键点 —— 目前看可做成 connection/carrier 层的外挂。
- **阶段 4（P2P/TURN）**：LiveShare 的 `direct` 占位是天然落点。
- **阶段 5（客户端投影与 ACP）**：viewer 投影已复用原生 Web shell（`installViewerCarrier`）；ACP 走 DSH 既有 adapter 机制。

## 四、待定事项的推进建议（沿用计划第四节）

1. **目标形态**：LiveShare 只投影 Web（`platform: "web"`）。Android/iOS 需另做客户端。建议先只做 Web，与参考项目一致。
2. **自托管边界**：LiveShare 已是“可信网络 + 单 owner + 有鉴权的 Relay”形态，但没有 E2E。若只给自己用，可接受；若要公开给别人用，则阶段 3 的加密与 `remote-access` 策略要一起做严。
3. **是否复用代码**：LiveShare 是 DSH 官方包（本仓库内，MIT）。**直接复用/参考它的协议包 `liveshare-protocol` 比参考 `liguobao/ds-harness-remote` 更快、更契合本仓库。** 若复用外部参考项目则需 MIT 署名。

## 五、直接证据清单（便于复核）

- `docs/cookbook/extension-cookbook.md` —— 扩展点总览（tool / hook / UI / protocol driver / forge）。
- `docs/api-gateway.md`、`docs/cookbook/adding-a-remote-api.md` —— `@Remote`、`ctx.remote`、Connection `/api`、生成管线。
- `docs/subsystems/typert.md` —— `TypertGateway`、`PeerScope`、`RemoteAccessResource`、`ctx.remote` 契约。
- `docs/subsystems/liveshare.md` —— 安全模型、share 模式、fork 上限、viewer 状态。
- `packages/experimental/liveshare/README.md` —— 完整实现细节与限制。
- `packages/experimental/liveshare/src/owner-gateway/worker.ts` —— Host 主动出站（`new WebSocket`）。
- `packages/experimental/liveshare-protocol/src/viewer-carrier.ts` —— 客户端投影（复用原生 Web shell）。
- `packages/api/remote-access/README.md` —— 非 owner Peer 的权限模型与快照。
- `packages/client/ui-sidebar/README.md` —— sidebar 贡献点（`sidebar.panellist` 等）。
- `packages/experimental/liveshare/package.json` —— `dsh.bundle` / `dsh.client` 插件契约（**无 `dsh-plugin.json`**）。

## 六、结论一句话

DSH 的扩展点不仅能撑住「远程暴露原生 API」，而且已经自带了一个做到“Relay 转发 + 权限边界 + 原生 UI 投影 + Host 主动出站”的 LiveShare 实现；本方案相对它的真实增量是**端到端加密（Noise）**、**P2P/TURN 回退**，以及**自建的 Relay Server**。这三项都可以做成 LiveShare 与 DSH 核心之外的外挂，无需修改 DSH 本体。