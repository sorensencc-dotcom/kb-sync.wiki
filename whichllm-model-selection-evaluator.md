---
title: "WhichLLM Model Selection Evaluator"
status: active
owner: chris
last-reviewed: 2026-09-27
brand: internal-obsidian
---

# WhichLLM Model Selection Evaluator

The **WhichLLM Model Selection Evaluator** provides deterministic LLM evaluation, Berkeley Function Calling Leaderboard (BFCL) benchmark scoring, and automated model upgrade proposals for CIC and Toolforge pipelines.

---

## Provenance & Attribution

> [!NOTE]
> Toolforge integrates the external **WhichLLM** routing and evaluation system.
> Source: [https://github.com/whichllm/whichllm](https://github.com/whichllm/whichllm)
>
> Toolforge wraps WhichLLM within `CIC-GOVERNANCE/packages/cic-whichllm-integration-pack` and evaluation suites (`whichllm-bfcl-evaluator.py`), adding lineage tracking, weekly sweep planners, and automated rate-card verification.

---

## 🏛️ Architecture & Governance Gate

![WhichLLM Model Selection Evaluator](https://raw.githubusercontent.com/wiki/sorensencc-dotcom/kb-sync/whichllm-model-selection-evaluator.png)

<details>
<summary>Mermaid source (kept for editing — the image above is what renders on the wiki)</summary>

```mermaid
flowchart TD
    classDef whichStyle fill:#1e293b,stroke:#64748b,stroke-width:2px,color:#f8fafc;
    classDef evalStyle fill:#0f172a,stroke:#38bdf8,stroke-width:2px,color:#f8fafc;
    classDef govStyle fill:#064e3b,stroke:#34d399,stroke-width:2px,color:#f8fafc;

    SWEEP["Weekly Sweep Runner (Run-WhichLLM-WeeklySweep.ps1)"]:::whichStyle
    BFCL["BFCL Evaluation Suite (whichllm-bfcl-evaluator.py)"]:::evalStyle
    PROPOSAL["Upgrade Proposal Generator (proposal-manager.js)"]:::evalStyle
    GATE["Governance Wrapper Gate (GC-01..GC-05)"]:::govStyle
    LINEAGE["SHA-256 Lineage Hash Chain (LineageContract)"]:::govStyle

    SWEEP --> BFCL
    BFCL --> PROPOSAL
    PROPOSAL --> GATE
    GATE --> LINEAGE
```

</details>

---

## 🔑 Key Features

1. **BFCL Benchmark Suite**: Deterministically tests function calling accuracy, schema adherence, and token efficiency against curated tool invocation datasets.
2. **Deterministic Lineage Stamping**: Produces cryptographic SHA-256 hash chains (`LineageContract`) for every model evaluation run to guarantee immutable audit trails.
3. **Automated Upgrade Planning**: Computes performance-to-cost ratios against provider rate cards and proposes automated model migrations when a candidate clears all governance gates.

---

## 🛠️ Operating Commands

```bash
# Run BFCL evaluation harness
python scripts/whichllm-bfcl-evaluator.py

# Run simulation test runner
npm run test:simulation

# Run unit and integration tests
npm test
```

---

## 🔗 Related Systems
- [[karpathy-llm-wiki-pattern]] — LLM compilation model and wiki patterns
- [[local-context-cache]] — SQLite embedding and context cache
- [[deterministic-sync-pipeline]] — Deterministic sync pipeline
