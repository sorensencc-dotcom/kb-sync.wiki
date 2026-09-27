---
title: "Competitor Watchlist & Drift Engine"
status: active
owner: chris
last-reviewed: 2026-09-27
brand: internal-obsidian
---

# Competitor Watchlist & Drift Engine

The **Competitor Watchlist & Drift Engine** (`watch-competitors-v2.mjs`) is an automated monitoring daemon that periodically inspects upstream repositories, competitor documentation, and reference specifications against local Layer 2 knowledge baselines.

---

## Provenance & Attribution

> [!NOTE]
> Toolforge integrates the external **Sigil** approval schema (First-Party Native protocol) and utilizes Node.js cryptographic and DNS socket APIs to enforce anti-TOCTOU fetching and SSRF safety boundaries.

---

## 🏛️ Architecture & Pipeline Flow

![Competitor Watchlist & Drift Engine](https://raw.githubusercontent.com/wiki/sorensencc-dotcom/kb-sync/competitor-watchlist-drift-engine.png)

<details>
<summary>Mermaid source (kept for editing — the image above is what renders on the wiki)</summary>

```mermaid
flowchart TD
    classDef watchStyle fill:#1e293b,stroke:#64748b,stroke-width:2px,color:#f8fafc;
    classDef secStyle fill:#0f172a,stroke:#38bdf8,stroke-width:2px,color:#f8fafc;
    classDef gateStyle fill:#064e3b,stroke:#34d399,stroke-width:2px,color:#f8fafc;

    CRON["Scheduled Trigger (npm run trm:watch)"]:::watchStyle
    TARGETS["Target List (targets.json)"]:::watchStyle
    DNS_PIN["DNS Socket Pinning (Anti-SSRF / Anti-TOCTOU)"]:::secStyle
    DIFF["LCS Structured Line Diff vs Layer 2 Baseline"]:::secStyle
    SIGIL["Sigil Envelope Signing (Ed25519 / RFC 8785)"]:::gateStyle
    QUEUE[("Local Approvals Queue (SQLite / JSONL)")]:::gateStyle

    CRON --> TARGETS
    TARGETS --> DNS_PIN
    DNS_PIN --> DIFF
    DIFF -->|Drift Detected| SIGIL
    SIGIL --> QUEUE
```

</details>

---

## 🔑 Key Capabilities

1. **Anti-SSRF & DNS Socket Pinning**: Pins DNS resolution directly to socket connections, blocking private IP ranges, loopback endpoints, cloud metadata APIs, and non-standard schemes.
2. **Deterministic Baseline Diffing**: Uses SHA-256 target hashes to achieve zero LLM spend on cache hits. When drift is detected, executes Longest Common Subsequence (LCS) line diffs.
3. **Sigil Step-Up Governance**: Envelopes changes into canonicalized RFC 8785, Ed25519-signed Sigil v1.0.0 payloads for human-in-the-loop review.

---

## 🛠️ Operating Commands

```bash
# Execute competitor watchlist drift check
npm run trm:watch

# Run integration validation against SQLite approvals queue
npm run test:watchlist

# Run watcher test suite
npm run test:trm:watch
```

---

## 🔗 Related Systems
- [[local-context-cache]] — SQLite context cache and vector substrate
- [[trm-closed-loop-research]] — TRM closed-loop synthesis
- [[fail-soft-orchestration]] — Fail-soft retry and fallback engine
