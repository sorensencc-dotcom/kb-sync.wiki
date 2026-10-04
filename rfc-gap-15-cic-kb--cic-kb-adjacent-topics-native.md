---
title: "RFC: GAP-15--cic-kb - **CIC-KB (adjacent-topics - Native Chat-Surface Injection)**"
category: "research"
topic: "rfc-gap-15-cic-kb--cic-kb-adjacent-topics-native"
gap_id: "GAP-15--cic-kb"
status: "draft"
created_at: "2026-10-03T10:08:02.246Z"
expansion_method: "heuristic"
retrieval_mode: "hybrid-rrf"
ast_grounded_symbols: []
citations: ["wiki/research/rfc-gap-24-cic-kb--cic-kb-adjacent-topics-push-t.md","wiki/research/rfc-gap-06-cic-kb--cic-kb-adjacent-topics-open-c.md","wiki/research/rfc-gap-22-cic-kb--cic-kb-open-contradictions-ch.md"]
---

# RFC: GAP-15--cic-kb - **CIC-KB (adjacent-topics - Native Chat-Surface Injection)**

## 1. Problem Statement & Context
**Native Chat-Surface Injection**: Developing push-to-session hooks and host bridge extensions for Claude Code and Codex CLI so incoming Sigil envelopes surface directly as active

## 2. Evidence Grounding & Cache Findings
The following related context nodes were retrieved from the local knowledge base via hybrid-rrf search:

- **rfc-gap-24-cic-kb--cic-kb-adjacent-topics-push-t** (`wiki/research/rfc-gap-24-cic-kb--cic-kb-adjacent-topics-push-t.md`) [hybrid]:
  > 
- **rfc-gap-06-cic-kb--cic-kb-adjacent-topics-open-c** (`wiki/research/rfc-gap-06-cic-kb--cic-kb-adjacent-topics-open-c.md`) [hybrid]:
  > 
- **rfc-gap-22-cic-kb--cic-kb-open-contradictions-ch** (`wiki/research/rfc-gap-22-cic-kb--cic-kb-open-contradictions-ch.md`) [lexical_only]:
  > 

### 3. AST Call-Graph & Blast Radius Analysis
*No static call-graph symbols detected in target codebase for this item.*

## 4. Proposed Resolution & Protocol Decision
- Specify clear interface contracts and execution requirements addressing this gap.
- Maintain deterministic state across pipeline boundaries and fail-soft fallbacks.

## 5. Open Questions & Residual Risk
- [ ] Are additional integration tests required to verify protocol compliance?
- [ ] Does this resolution introduce cross-platform drift across runtime targets?
