---
title: "RFC: GAP-03--cic-kb - **CIC-KB (follow-up - Cognitive Query Expansion & Graft AST Grounding)**"
category: "research"
topic: "rfc-gap-03-cic-kb--cic-kb-follow-up-cognitive-qu"
gap_id: "GAP-03--cic-kb"
status: "draft"
created_at: "2026-10-03T10:07:44.668Z"
expansion_method: "heuristic"
retrieval_mode: "hybrid-rrf"
ast_grounded_symbols: []
citations: ["wiki/concepts/local-context-cache.md","wiki/research/rfc-gap-10-willow-run-videos--willow-run-videos-follow-up-o.md","wiki/research/rfc-gap-12-cic-reddit--cic-reddit-follow-up-examine.md"]
---

# RFC: GAP-03--cic-kb - **CIC-KB (follow-up - Cognitive Query Expansion & Graft AST Grounding)**

## 1. Problem Statement & Context
**Cognitive Query Expansion & Graft AST Grounding**: Refine the hybrid Reciprocal Rank Fusion (RRF) retrieval pipeline (`query-expander.mjs`) by pairing FTS5 lexical matching and d

## 2. Evidence Grounding & Cache Findings
The following related context nodes were retrieved from the local knowledge base via hybrid-rrf search:

- **local-context-cache** (`wiki/concepts/local-context-cache.md`) [lexical_only]:
  > 
- **rfc-gap-10-willow-run-videos--willow-run-videos-follow-up-o** (`wiki/research/rfc-gap-10-willow-run-videos--willow-run-videos-follow-up-o.md`) [vector_only]:
  > --- title: RFC: GAP-10--willow-run-videos - **Willow Run Videos follow-up - Objective category: research topic: rfc-gap-10-willow-run-videos--willow-run-videos-follow-up-o gap_id: GAP-10--willow-run-videos status: draft created_at: 2026-09-19T20:38:2
- **rfc-gap-12-cic-reddit--cic-reddit-follow-up-examine** (`wiki/research/rfc-gap-12-cic-reddit--cic-reddit-follow-up-examine.md`) [lexical_only]:
  > 

### 3. AST Call-Graph & Blast Radius Analysis
*No static call-graph symbols detected in target codebase for this item.*

## 4. Proposed Resolution & Protocol Decision
- Specify clear interface contracts and execution requirements addressing this gap.
- Maintain deterministic state across pipeline boundaries and fail-soft fallbacks.

## 5. Open Questions & Residual Risk
- [ ] Are additional integration tests required to verify protocol compliance?
- [ ] Does this resolution introduce cross-platform drift across runtime targets?
