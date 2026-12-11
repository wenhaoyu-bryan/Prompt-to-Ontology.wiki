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
