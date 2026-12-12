[简体中文](https://github.com/wenhaoyu-bryan/Prompt-to-Ontology/wiki/%E4%BB%8E%E4%B8%80%E7%AC%94%E9%80%80%E8%B4%A7%E5%88%A4%E5%AE%9A%E7%90%86%E8%A7%A3%E6%9C%AC%E4%BD%93%E8%AE%BE%E8%AE%A1)

Two customers bought the same desk lamp. The lamps arrived at the same time, and both customers requested a return at the same time. Why was A still eligible while B's window had already closed?

I used that question to test the design of Prompt-to-Ontology. Could the app explain the difference? Could a reader trace each part of the decision to a source record? Would Codex get the same result? The bundled synthetic returns dataset makes all three questions easy to check.

## Which policy applies, and when does the clock start?

The fictional store shortened its return window from 30 days to 14 days on November 8, 2026. Both lamps arrived on November 16 at 12:00, and both return requests came in on December 6 at 12:00. All times below are UTC.

| Order line | Ordered at | Applicable policy | Deadline | Decision |
| --- | --- | --- | --- | --- |
| `LINE-A` | Nov 1, 09:00 | `RET-01`, 30 days | Dec 16, 12:00 | Eligible |
| `LINE-B` | Nov 11, 09:00 | `RET-02`, 14 days | Nov 30, 12:00 | Outside the return window |

The order time selects the latest policy effective at purchase. The delivery time starts the return window. The request time is compared with the deadline, which is inclusive. Making the request time an explicit input lets the service repeat the calculation with the same facts and rule. Eligibility belongs to an **order line** because a returnable lamp and a final-sale lampshade on the same order can have different outcomes.

A new policy with a future effective date applies to orders placed from that date. Running a proposed policy against past orders is a separate simulation with a different purpose.

[Sample data and policy rules](https://github.com/wenhaoyu-bryan/Prompt-to-Ontology/blob/v0.4.0/sample-data/retail-returns/README.md)

## Follow the decision back to its source records

For B, each reference answers a specific question. A reader can find the exact record by file and ID.

| Source record | What it establishes |
| --- | --- |
| `orders.csv` · `ORD-B` | When the order was placed and why it falls under `RET-02` |
| `order_lines.csv` · `LINE-B` | Which item is being evaluated and whether it was marked final sale at purchase |
| `fulfillment_events.csv` · `EV-B-DEL` | The delivery time that starts the return window |
| `policies.json` · `RET-02` | The applicable 14-day rule |

The evidence panel shows the source facts and the policy alongside the deadline and decision computed from them. `LINE-C` has a shipping record but no delivery record. Under this sample policy, the deadline cannot be calculated, so the service returns `unknown / missing_delivery` and identifies the missing evidence. An unrecognized order-line ID produces a request error. These outcomes tell the caller whether to supply a missing fact or correct the identifier.

[Decision logic and evidence fields](https://github.com/wenhaoyu-bryan/Prompt-to-Ontology/blob/v0.4.0/backend/retail_returns/service.py)

## Give the agent one business operation through MCP

`check_return_eligibility` is a local, read-only tool. The agent supplies an order-line ID and a UTC timestamp. The tool returns the decision, reason, policy version, deadline, source references, any missing evidence, and a link to inspect the decision in the app.

The app's individual checks and the MCP tool use the same eligibility API. The backend calculates eligibility without a model API key. The coding agent can choose the tool, explain its result, and use that result to draft regression tests. To verify the contract, check the decision, policy, and evidence IDs for A, B, and C. The expected answers are kept in the sample verifier.

> At `2026-12-06T12:00:00Z`, use `check_return_eligibility` to compare `LINE-A` and `LINE-B`. Include the policy, deadline, and evidence link for each. Then check which record is missing for `LINE-C`.

[Local MCP setup and verification](https://github.com/wenhaoyu-bryan/Prompt-to-Ontology/blob/v0.4.0/docs/retail-returns-mcp.md)

Codex CLI was verified end to end. Local setup is documented for the Codex desktop app. Claude Code was verified through connection and tool discovery. [Current release](https://github.com/wenhaoyu-bryan/Prompt-to-Ontology/releases/latest)

## Recalculate a decision from its historical inputs

In the [current release series](https://github.com/wenhaoyu-bryan/Prompt-to-Ontology/releases/latest), SQLite stores immutable input snapshots and a pointer to the current snapshot. New evidence links carry the order line, request time, `snapshot_id`, and `evaluation_version`. The web app loads the saved snapshot and reruns the supported evaluator using those inputs. The decision shows the policy ID, source mapping version, and referenced records. MCP can make the same historical lookup by passing both version fields.

Links created before snapshot support query the current data. If a pinned snapshot or evaluator version is unavailable, the app explains why and offers a separate lookup against current data. Recalculation depends on retaining the snapshot and supporting its evaluator version. [Historical queries and MCP setup](https://github.com/wenhaoyu-bryan/Prompt-to-Ontology/blob/v0.4.0/docs/retail-returns-mcp.md#recalculate-from-historical-inputs)

## Preview a draft policy on the same snapshot

The preview runs the linked acceptance cases twice against the selected input snapshot. One pass uses the policy stored in that snapshot. The other uses an in-memory copy with the draft return window. Changing `RET-02` from 14 to 21 days makes `LINE-B` eligible at the same request time. Its deadline moves from November 30 to December 7 at 12:00 UTC. `LINE-C` still returns `unknown` because its delivery record is missing.

The draft exists only for that calculation. The active snapshot pointer changes through the separate dataset import, which creates or activates a stored snapshot. As a result, a preview can show a different outcome while an ordinary lookup still uses the active policy. [Preview implementation](https://github.com/wenhaoyu-bryan/Prompt-to-Ontology/blob/v0.4.0/backend/retail_returns/policy_review.py)

## Start with the decision and work backward

Write down the business question and a counterexample before deciding what to model. A useful test tells you which objects and relationships you need, which facts support the rule, and which missing records should stop the calculation. Before publishing a rule change, preview its impact on the same input facts so each difference has a clear cause.

[Back to Wiki Home](https://github.com/wenhaoyu-bryan/Prompt-to-Ontology/wiki)
