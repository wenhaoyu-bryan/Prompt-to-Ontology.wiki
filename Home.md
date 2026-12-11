Prompt-to-Ontology is an open-source workbench for turning business data and rules into decisions people and agents can verify.

## Start with the retail returns demo

**Same lamp, same delivery date, different return decisions.** Compare two orders, then open **View decision evidence** to see why one is eligible and the other is past its deadline.

- The order date selects the applicable policy version. The delivery date starts the return window.
- A missing delivery event can leave eligibility unknown. The result identifies the missing evidence.
- The web app and the local, read-only MCP tool use the same eligibility API. The result links back to the evidence in the web app.

[Run the demo](https://github.com/wenhaoyu-bryan/Prompt-to-Ontology#quick-start) · [Inspect the sample data](https://github.com/wenhaoyu-bryan/Prompt-to-Ontology/tree/main/sample-data/retail-returns) · [Connect a coding agent](https://github.com/wenhaoyu-bryan/Prompt-to-Ontology/blob/main/docs/retail-returns-mcp.md)

## Explore the design

- [Ontology Design through Retail Returns](https://github.com/wenhaoyu-bryan/Prompt-to-Ontology/wiki/Retail-Returns-Ontology-Design) explains policy versions, source evidence, and the MCP tool. [简体中文](https://github.com/wenhaoyu-bryan/Prompt-to-Ontology/wiki/%E4%BB%8E%E4%B8%80%E7%AC%94%E9%80%80%E8%B4%A7%E5%88%A4%E5%AE%9A%E7%90%86%E8%A7%A3%E6%9C%AC%E4%BD%93%E8%AE%BE%E8%AE%A1)
- [Schema design and source mapping](https://github.com/wenhaoyu-bryan/Prompt-to-Ontology/blob/main/docs/assisted-build.md) documents what gets inferred, reviewed, and bound to data. The design catalog and the runtime schema have separate lifecycles.
- [Import review and graph application](https://github.com/wenhaoyu-bryan/Prompt-to-Ontology/blob/main/docs/review-queue-runtime.md) walks through reviewing proposed changes before applying them to the Pet Food graph.
- [Answer evidence and evaluation](https://github.com/wenhaoyu-bryan/Prompt-to-Ontology/blob/main/docs/question-set-evaluation.md) explains what the reference tests and Agent runs measure.
- [Releases](https://github.com/wenhaoyu-bryan/Prompt-to-Ontology/releases) lists tagged versions. The guides above follow the main branch.

## 中文导览

从退货演示开始。同款台灯同天签收，两笔订单适用的政策版本不同。点开证据可以核对下单时间、签收记录和截止时间。也可以用 Coding Agent 查询同一笔订单。

[中文项目说明](https://github.com/wenhaoyu-bryan/Prompt-to-Ontology/blob/main/README.zh-CN.md) · [退货数据集与复验](https://github.com/wenhaoyu-bryan/Prompt-to-Ontology/blob/main/sample-data/retail-returns/README.zh-CN.md) · [MCP 接入文档](https://github.com/wenhaoyu-bryan/Prompt-to-Ontology/blob/main/docs/retail-returns-mcp.md)

<details>
<summary>Project evolution / 项目演进</summary>

- **Supply-chain prototype · May 2026.** The first Vibe Coding experiment explored how to turn supply-chain tables into objects and relationships. 最早的 Vibe Coding 原型，用供应链表格探索如何把业务数据连成图谱。 [Early demo video / 早期演示视频](https://github.com/wenhaoyu-bryan/Prompt-to-Ontology/blob/49e99f20eb9632e1ac6295d21326033670de1517/demo.mp4) · [Source snapshot / 固定快照](https://github.com/wenhaoyu-bryan/Prompt-to-Ontology/tree/49e99f20eb9632e1ac6295d21326033670de1517)
- **Pet Food.** The focus shifted to checking source mappings and reviewing proposed changes before applying them to the graph. Pet Food 阶段开始关注来源映射和人工审核，让构建过程有据可查。 [Pet Food walkthrough / 流程演示](https://github.com/wenhaoyu-bryan/Prompt-to-Ontology/releases/tag/v0.6.0)
- **Retail Returns and MCP.** Two orders for the same lamp can have different results under different policy versions. The web app and coding agents use the same read-only eligibility service and can trace the decision to the same source records. 退货案例把重点放到一项具体判定上：用适用的政策版本解释两单的差异，再让网页和 Coding Agent 核对同一组证据。 [Design notes / 设计笔记](https://github.com/wenhaoyu-bryan/Prompt-to-Ontology/wiki/Retail-Returns-Ontology-Design)

</details>
