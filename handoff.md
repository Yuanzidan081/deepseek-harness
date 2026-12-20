# Handoff

Record of the current task only. Each task replaces this file; do not append.

Read this file before starting a task, then replace it with a record of what you just did.

## Current task — 远程操控插件（remote-control）功能

当前工作面：为 DSH 添加远程操控插件功能。相关设计与阶段文档在 `docs/mydoc/remote-control/plan/`。

### 本轮已完成

- 依据 `docs/mydoc/remote-control/plan/stage-0-findings.md` 的探针结论，新写 `docs/mydoc/remote-control/plan/plan-minimal-2.md`，写作时参考了第一版 `docs/mydoc/remote-control/plan/plan-minimal.md` 的结构与措辞。
- 第二版把路线从「从零复刻 `liguobao/ds-harness-remote`」改为「在 `@deepseek-ai/dsh-experimental-liveshare` 之上做增量」：
  - 列出被阶段 0 改写的三条前提（远程调用原生 API 已成立、carrier 已现成、插件契约是 `package.json` 的 `dsh` 字段而非 `dsh-plugin.json`）。
  - 收敛出三项真实增量：端到端加密（Noise）、P2P/TURN 回退（`ShareConnection.direct` 占位）、自建 Relay Server。
  - 重排为阶段 1 跑通 LiveShare 最小配置 → 阶段 2 自建最小 Relay → 阶段 3 端到端加密 → 阶段 4 P2P 与 TURN 回退 → 阶段 5 客户端投影与 ACP。
  - 沿用第一版的待定事项（目标形态、自托管边界、是否复用代码）并按阶段 0 事实更新措辞。

### 待确认 / 后续

- 阶段 1 无需新代码，先本地跑通 LiveShare 并读懂 `src/owner-gateway/worker.ts`、`liveshare-protocol/src/viewer-carrier.ts`、`share-access-state` 与重连退避契约。
- 阶段 3 是唯一可能要求改 DSH 本体的一步，届时需评估加密层落点并同步 `docs/architecture.md`。
- 这批 `docs/mydoc/` 文档未纳入仓库的 bilingual 与 doc-budget 流程，后续是否正式化未定。