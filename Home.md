Prompt-to-Ontology is an open-source workbench for turning business data and rules into decisions people and agents can verify.

## Start with Retail Returns

**Same lamp, same delivery date, different return decisions.** Compare two orders, then open **View decision evidence** to see why one is eligible and the other is past its deadline.

- The order date selects the applicable policy version. The delivery date starts the return window.
- A missing delivery event can leave eligibility unknown. The result identifies the missing evidence.
- The web app and the local, read-only MCP tool use the same eligibility API. The result links back to the evidence in the web app.

[Run locally](https://github.com/wenhaoyu-bryan/Prompt-to-Ontology/tree/v0.4.0#quick-start) · [Inspect the sample data](https://github.com/wenhaoyu-bryan/Prompt-to-Ontology/tree/main/sample-data/retail-returns) · [Connect a coding agent](#connect-a-coding-agent)

## Connect a coding agent

Start the local MCP profile with `docker compose --profile mcp up --build -d`, then add the server at `http://127.0.0.1:8767/mcp`.

| Client | Verification in the Retail Returns workflow |
| --- | --- |
| Codex CLI | End-to-end tool calls and regression test drafts verified |
| Codex desktop app | Local Streamable HTTP setup documented |
| Claude Code | Connection and tool discovery verified |

[Client setup and an example prompt](https://github.com/wenhaoyu-bryan/Prompt-to-Ontology/blob/v0.4.0/docs/retail-returns-mcp.md) · [Current release](https://github.com/wenhaoyu-bryan/Prompt-to-Ontology/releases/latest)

## Explore the design

- [Ontology Design through Retail Returns](https://github.com/wenhaoyu-bryan/Prompt-to-Ontology/wiki/Retail-Returns-Ontology-Design) explains policy versions, source evidence, and the MCP tool. [简体中文](https://github.com/wenhaoyu-bryan/Prompt-to-Ontology/wiki/%E4%BB%8E%E4%B8%80%E7%AC%94%E9%80%80%E8%B4%A7%E5%88%A4%E5%AE%9A%E7%90%86%E8%A7%A3%E6%9C%AC%E4%BD%93%E8%AE%BE%E8%AE%A1)
- [Schema design and source mapping](https://github.com/wenhaoyu-bryan/Prompt-to-Ontology/blob/main/docs/assisted-build.md) documents what gets inferred, reviewed, and bound to data. The design catalog and the runtime schema have separate lifecycles.
- [Import review and graph application](https://github.com/wenhaoyu-bryan/Prompt-to-Ontology/blob/main/docs/review-queue-runtime.md) walks through reviewing proposed changes before applying them to the Pet Food graph.
- [Answer evidence and evaluation](https://github.com/wenhaoyu-bryan/Prompt-to-Ontology/blob/main/docs/question-set-evaluation.md) explains what the reference tests and Agent runs measure.
- [Release history](https://github.com/wenhaoyu-bryan/Prompt-to-Ontology/blob/main/docs/release-history.md) traces the early prototypes. The current release series starts at [v0.4.0](https://github.com/wenhaoyu-bryan/Prompt-to-Ontology/releases/tag/v0.4.0). Active releases use `vX.Y.Z`. Archived source snapshots use `archive/vX.Y.Z`. The [original Pet Food v0.4.0](https://github.com/wenhaoyu-bryan/Prompt-to-Ontology/tree/archive/v0.4.0) retains its own source snapshot.

## 中文导览

从退货演示开始。同款台灯同天签收，两笔订单适用的政策版本不同。点开证据可以核对下单时间、签收记录和截止时间。也可以用 Coding Agent 通过本机只读 MCP 查询同一笔订单。Codex CLI 已验证完整调用，Codex 桌面端有本地配置步骤，Claude Code 已验证连接和工具发现。

[中文项目说明](https://github.com/wenhaoyu-bryan/Prompt-to-Ontology/blob/main/README.zh-CN.md) · [退货数据集与复验](https://github.com/wenhaoyu-bryan/Prompt-to-Ontology/blob/main/sample-data/retail-returns/README.zh-CN.md) · [MCP 接入文档](https://github.com/wenhaoyu-bryan/Prompt-to-Ontology/blob/v0.4.0/docs/retail-returns-mcp.md) · [当前发布](https://github.com/wenhaoyu-bryan/Prompt-to-Ontology/releases/latest)

<details>
<summary>Project evolution / 项目演进</summary>

- **Supply-chain prototype · May 2026.** The first Vibe Coding experiment explored how to turn supply-chain tables into objects and relationships. 最早的 Vibe Coding 原型，用供应链表格探索如何把业务数据连成图谱。 [Early demo video / 早期演示视频](https://github.com/wenhaoyu-bryan/Prompt-to-Ontology/blob/49e99f20eb9632e1ac6295d21326033670de1517/demo.mp4) · [Source snapshot / 固定快照](https://github.com/wenhaoyu-bryan/Prompt-to-Ontology/tree/49e99f20eb9632e1ac6295d21326033670de1517)
- **Early Pet Food workbench / 早期 Pet Food 工作台.** Recorded on November 2, 2026 and archived under `archive/v0.6.0`. The walkthrough shows an assisted import into a seeded graph, human review, and a DeepSeek query over the imported data. 这段早期录屏展示已有图谱上的增量导入、人工审核和 DeepSeek 问答，现收录于 `archive/v0.6.0`。 [Watch / 播放](https://github.com/user-attachments/assets/0e0b9ad5-71e1-483a-8989-9ebf2512f713) · [Download MP4 / 下载 MP4](https://github.com/wenhaoyu-bryan/Prompt-to-Ontology/releases/download/archive/v0.6.0/prompt-to-ontology-v0.6.0-demo.mp4) · [Recording notes / 录制说明](https://github.com/wenhaoyu-bryan/Prompt-to-Ontology/blob/main/media/README.md) · [Archived release / 归档发布](https://github.com/wenhaoyu-bryan/Prompt-to-Ontology/releases/tag/archive/v0.6.0)

  An earlier release includes two Pet Food videos and an English subtitle file. 更早的版本收录两段 Pet Food 录像和一份英文字幕。 [Videos and subtitles / 录像与字幕（`archive/v0.3.1`）](https://github.com/wenhaoyu-bryan/Prompt-to-Ontology/releases/tag/archive/v0.3.1)

- **Retail Returns and MCP.** Two orders for the same lamp can have different results under different policy versions. The web app and coding agents use the same read-only eligibility service and can trace the decision to the same source records. 退货案例把重点放到一项具体判定上：用适用的政策版本解释两单的差异，再让网页和 Coding Agent 核对同一组证据。 [Design notes / 设计笔记](https://github.com/wenhaoyu-bryan/Prompt-to-Ontology/wiki/Retail-Returns-Ontology-Design)

当前发布系列从 `v0.4.0` 开始，使用 `vX.Y.Z` 格式。原 Pet Food 同名版本可从 `archive/v0.4.0` 归档标签查阅。 [Full release history / 完整发布历史](https://github.com/wenhaoyu-bryan/Prompt-to-Ontology/blob/main/docs/release-history.md)

</details>
