---
title: "RFC: GAP-49--cic-kb - **CIC-KB (open-contradictions - Willys-Overland Boardroom Ouster (GAP-38 / GAP-39 / GAP-61 / GAP-62))**"
category: "research"
topic: "rfc-gap-49-cic-kb--cic-kb-open-contradictions-wi"
gap_id: "GAP-49--cic-kb"
status: "draft"
created_at: "2026-09-30T10:08:51.919Z"
expansion_method: "heuristic"
retrieval_mode: "hybrid-rrf"
ast_grounded_symbols: ["scripts/notebooklm/ingest-notebooklm.sh"]
citations: ["wiki/research/rfc-gap-05-cic-research-deltas-living-matrix--cic-research-deltas-living-ma.md","docs/kb/notebooklm-sync/pipeline.md","wiki/research/rfc-gap-39-cic-research-deltas-living-matrix--cic-research-deltas-living-ma.md"]
---

# RFC: GAP-49--cic-kb - **CIC-KB (open-contradictions - Willys-Overland Boardroom Ouster (GAP-38 / GAP-39 / GAP-61 / GAP-62))**

## 1. Problem Statement & Context
**Willys-Overland Boardroom Ouster (GAP-38 / GAP-39 / GAP-61 / GAP-62)**: Accounts conflict over whether Sorensen voluntarily stepped down as CEO or was forced out by Chairman Ward

## 2. Evidence Grounding & Cache Findings
The following related context nodes were retrieved from the local knowledge base via hybrid-rrf search:

- **rfc-gap-05-cic-research-deltas-living-matrix--cic-research-deltas-living-ma** (`wiki/research/rfc-gap-05-cic-research-deltas-living-matrix--cic-research-deltas-living-ma.md`) [lexical_only]:
  > 
- **pipeline** (`docs/kb/notebooklm-sync/pipeline.md`) [vector_only]:
  > --- title: "pipeline" category: "master-kb" tags: "notebooklm-sync" status: "active" ---  # NotebookLM Sync Pipeline: Ingestion Loop  This document outlines the sequential, deterministic steps performed during the sync execution pipeline.  ## Executi
- **rfc-gap-39-cic-research-deltas-living-matrix--cic-research-deltas-living-ma** (`wiki/research/rfc-gap-39-cic-research-deltas-living-matrix--cic-research-deltas-living-ma.md`) [lexical_only]:
  > 

### 3. AST Call-Graph & Blast Radius Analysis

Static analysis computed via Graft symbol indexing:

#### Symbol: `scripts/notebooklm/ingest-notebooklm.sh`

* **Callees**: `[graft] tokens saved ≈ 6,192 (99%) — this output ≈ 83 tok vs reading the 1 file(s) it covers whole ≈ 6,275 tok (estimate). At the end of your reply, tell the user the total graft tokens saved this turn — sum each such line across your graft calls — e.g. "🌱 graft saved ~N tokens this turn".`, `calls ← loadModelSelection (scripts/run-closed-loop-research-v2.mjs:L85-L112) [depth 1]`, `calls ← run (scripts/run-closed-loop-research-v2.mjs:L126-L559) [depth 1]`, `calls ← run-closed-loop-research-v2.mjs (scripts/run-closed-loop-research-v2.mjs:L1-L567) [depth 2]`

```text
[graft] tokens saved ≈ 6,192 (99%) — this output ≈ 83 tok vs reading the 1 file(s) it covers whole ≈ 6,275 tok (estimate). At the end of your reply, tell the user the total graft tokens saved this turn — sum each such line across your graft calls — e.g. "🌱 graft saved ~N tokens this turn".

sh · function · scripts/run-closed-loop-research-v2.mjs:L71-L74
  calls ← loadModelSelection (scripts/run-closed-loop-research-v2.mjs:L85-L112) [depth 1]
  calls ← run (scripts/run-closed-loop-research-v2.mj
```


## 4. Proposed Resolution & Protocol Decision
- Specify clear interface contracts and execution requirements addressing this gap.
- Maintain deterministic state across pipeline boundaries and fail-soft fallbacks.

## 5. Open Questions & Residual Risk
- [ ] Are additional integration tests required to verify protocol compliance?
- [ ] Does this resolution introduce cross-platform drift across runtime targets?
