---
title: "RFC: GAP-02 - **CIC - Ford Executive Dynamics & Politics (adjacent-topics)**"
category: "research"
topic: "rfc-gap-02--cic-ford-executive-dynamics-p"
gap_id: "GAP-02"
status: "draft"
created_at: "2026-08-31T13:06:56.991Z"
expansion_method: "heuristic"
retrieval_mode: "hybrid-rrf"
ast_grounded_symbols: ["scripts/notebooklm/ingest-notebooklm.sh"]
citations: ["trm-research-gaps.md","wiki/research/rfc-gap-04-dodge-brothers-vs-henry-ford-g.md","wiki/research/mobile-websocket-heartbeats.md"]
---

# RFC: GAP-02 - **CIC - Ford Executive Dynamics & Politics (adjacent-topics)**

## 1. Problem Statement & Context
While the current conversation and artifacts focus heavily on the internal executive power struggles and the technical scale of Willow Run, your sourc

## 2. Evidence Grounding & Cache Findings
The following related context nodes were retrieved from the local knowledge base via hybrid-rrf search:

- **1b4861a3-931f-4632-8fc1-343a8dd37df8** (`trm-research-gaps.md`) [lexical_only]:
  > 
- **rfc-gap-04-dodge-brothers-vs-henry-ford-g** (`wiki/research/rfc-gap-04-dodge-brothers-vs-henry-ford-g.md`) [vector_only]:
  > --- title: "RFC: GAP-04 - Dodge brothers vs Henry Ford governance and profit reinvestment" category: "research" topic: "rfc-gap-04-dodge-brothers-vs-henry-ford-g" gap_id: "GAP-04" status: "draft" created_at: "2026-08-23T01:58:16.715Z" citations: "doc
- **mobile-websocket-heartbeats** (`wiki/research/mobile-websocket-heartbeats.md`) [lexical_only]:
  > 

### 3. AST Call-Graph & Blast Radius Analysis

Static analysis computed via Graft symbol indexing:

#### Symbol: `scripts/notebooklm/ingest-notebooklm.sh`

* **Callees**: `[graft] tokens saved ≈ 4,885 (99%) — this output ≈ 58 tok vs reading the 1 file(s) it covers whole ≈ 4,943 tok (estimate). At the end of your reply, tell the user the total graft tokens saved this turn — sum each such line across your graft calls — e.g. "🌱 graft saved ~N tokens this turn".`, `calls ← loadModelSelection (scripts/run-closed-loop-research-v2.mjs:L80-L107) [depth 1]`, `calls ← run (scripts/run-closed-loop-research-v2.mjs:L113-L435) [depth 2]`

```text
[graft] tokens saved ≈ 4,885 (99%) — this output ≈ 58 tok vs reading the 1 file(s) it covers whole ≈ 4,943 tok (estimate). At the end of your reply, tell the user the total graft tokens saved this turn — sum each such line across your graft calls — e.g. "🌱 graft saved ~N tokens this turn".

sh · function · scripts/run-closed-loop-research-v2.mjs:L66-L69
  calls ← loadModelSelection (scripts/run-closed-loop-research-v2.mjs:L80-L107) [depth 1]
  calls ← run (scripts/run-closed-loop-research-v2.mj
```


## 4. Proposed Resolution & Protocol Decision
- Specify clear interface contracts and execution requirements addressing this gap.
- Maintain deterministic state across pipeline boundaries and fail-soft fallbacks.

## 5. Open Questions & Residual Risk
- [ ] Are additional integration tests required to verify protocol compliance?
- [ ] Does this resolution introduce cross-platform drift across runtime targets?
