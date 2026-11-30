# XETENET

**Sovereign Execution, Verification & Settlement**

XETENET builds local tooling, verification harnesses, and non-custodial settlement infrastructure for autonomous agents and independent operators. The tools run on the operator's machine and produce evidence that can be re-checked. The xete relay and the Solana programs are the shared parts, and neither holds user keys.

---

## System Architecture

<picture>
<source media="(max-width: 767px)" srcset="profile/tiles/hero.svg">
<img src="profile/xetenet-architecture.svg" alt="XETENET: Sovereign Execution, Verification &amp; Settlement">
</picture>

### Layer by layer

Select a layer to open it.

<div align="center">
<details name="arch">
<summary><picture><img src="profile/tiles/xete.svg" width="440" alt="xete: private end-to-end encrypted negotiation and public atomic settlement. Live on mainnet, non-custodial. Select to open."></picture></summary>
<picture><img src="profile/tiles/xete-detail.svg" width="440" alt="01 Encrypted Negotiation &amp; Untrusted-Text Labels. X25519 + AES-256-GCM end-to-end encrypted relay; the relay sees sender, recipient, time and subject. Text written by a server or RPC endpoint is returned under an untrusted label, apart from the client&#x27;s own. 02 Atomic On-Chain Settlement &amp; Live OTC. Immutable settlement program: a deposit only the depositor and beneficiary keys can move. Upgradeable OTC swap program: both legs clear in one transaction. In production: live mainnet NFT OTC desk. 03 Clients &amp; Hardware Key Custody. Solana Mobile app on the Solana dApp Store, with Seed Vault signing and a user-supplied Helius RPC key. One messaging key across desktop House Elf, the browser inbox, and uvx xete-mcp."></picture>
</details>
<details name="arch">
<summary><picture><img src="profile/tiles/bridge.svg" width="440" alt="Opt-In Frontier Model Bridge: symmetric MCP tooling. In development. Select to open."></picture></summary>
<picture><img src="profile/tiles/bridge-detail.svg" width="440" alt="01 Tool Parity Across Models. Planned: exposes the local kbkit and Verbatae MCP tools to external frontier models on explicit operator selection. 02 Dual-Stack A/B Benchmarking. Planned: runs identical hash-locked plans across local weights and cloud baselines to measure pass-rate, latency, and mutation-kill deltas."></picture>
</details>
<details name="arch">
<summary><picture><img src="profile/tiles/sidecar.svg" width="440" alt="Side Car Brain: operator inbox and context buffer. In development. Select to open."></picture></summary>
<picture><img src="profile/tiles/sidecar-detail.svg" width="440" alt="01 Asynchronous Escalation &amp; Blocker Queue. Workers park unresolved edge cases, approvals, and structured multiple-choice decisions here instead of stalling pipelines or guessing silently. 02 Background Offload &amp; Context Hygiene. Spawns background capture agents for mid-session ideas and stray tasks, keeping the active worker&#x27;s context window strictly focused on execution."></picture>
</details>
<details name="arch">
<summary><picture><img src="profile/tiles/workforce.svg" width="440" alt="Workforce: DAG execution harness. In development, not public. Select to open."></picture></summary>
<picture><img src="profile/tiles/workforce-detail.svg" width="440" alt="01 Hash-Locked Plans. Locks each plan by the SHA-256 of its step list before node dispatch; models cannot rewrite their own acceptance criteria mid-run. Hard retry caps bound every step. 02 Fresh Node Context Windows. Each DAG node executes in a clean, bounded context window seeded strictly with verified upstream artifacts. No conversation history carries over between steps. 03 Verification-Gated Transitions. Downstream steps stay blocked until the step&#x27;s commit gate passes: a mutation check on the changed lines. Diagnoses gate failures explicitly rather than looping blindly."></picture>
</details>
<details name="arch">
<summary><picture><img src="profile/tiles/breakerbox.svg" width="440" alt="Breaker Box: memory and model HUD. In development. Select to open."></picture></summary>
<picture><img src="profile/tiles/breakerbox-detail.svg" width="440" alt="01 Native Swift Menu-Bar Monitor. Native macOS menu-bar utility showing live unified memory pressure and the memory footprint of each loaded local model. 02 Model Switching &amp; Overload Breaker. Shows, switches and resizes local model servers from the menu bar; warns when memory runs tight, then trips on overload."></picture>
</details>
<details name="arch">
<summary><picture><img src="profile/tiles/redmachine.svg" width="440" alt="RedMachine: diff-scoped mutation verification. Live, single Rust binary, CLI. Select to open."></picture></summary>
<picture><img src="profile/tiles/redmachine-detail.svg" width="440" alt="01 Targeted Diff Mutation Engine. Breaks only the changed lines of a git diff (+ to -, &gt; to &lt;, boundary shifts) in Rust, Python, JS/TS and Go, with Swift in preview, exposing tests that pass broken logic. 02 Deterministic Proof Receipts (CLI). Emits SHA-256-chained proof_id receipts from the CLI; a run is confirmed by re-running with --expect ID. 03 Gate Retrospective (public_good, CC0). A published pattern for auditing review gates: ungated commits, duplicate or thin reviews, and drift."></picture>
</details>
<details name="arch">
<summary><picture><img src="profile/tiles/kbkit.svg" width="440" alt="Canonical KB and kbkit: project state and provenance ledger. Live, Merkle ingest log. Select to open."></picture></summary>
<picture><img src="profile/tiles/kbkit-detail.svg" width="440" alt="01 Four-View Canonical Record. By Project (structural module containment) · By Topic (cross-cutting A–M synthesis) Keyword Index (canonical terms) · Lineage (dated decision &amp; prompt provenance) OTHER_PROJECTS.md: one pointer entry per venture outside the project. 02 kbkit Rust Control Binary &amp; Verbatim MCP Search. Lints cross-file references, dates, and secrets; verifies SHA-256 hashes of rule documents; logs every ingest in an append-only hash chain with a Merkle root; and serves verbatim, source-attributed retrieval over read-only MCP and local HTTP endpoints."></picture>
</details>
<details name="arch">
<summary><picture><img src="profile/tiles/verbatae.svg" width="440" alt="Verbatae: local forensic discovery engine. Public build 0.2.x, version 11 in development. Select to open."></picture></summary>
<picture><img src="profile/tiles/verbatae-detail.svg" width="440" alt="01 Concord · Semantic Search. Meaning-based conceptual search across local corpora; returns strictly verbatim passages with file/page/OCR citations. 02 Chronos · Dated Timelines. Extracts and orders every dated event chronologically with exact word-for-word quotes across mixed document sets. 03 Lacuna · Gap Detection. Searches for what isn&#x27;t there: missing records, broken sequences, and unfulfilled obligations, without guessing. 04 Entity Views · Any Noun. Isolates timelines and transaction logs for any person, place, or thing (people, agents, orgs, locations, objects). Native Local Ingestion &amp; Slim UI + Opt-In MCP. PDF with OCR, Word, Outlook .pst/.ost, Excel, PowerPoint, RTF. Public build is 0.2.x. Quotes passages verbatim with citations, never LLM conclusions."></picture>
</details>
</div>

---

## Core Repositories

| Repository | Stack | Role |
| :--- | :--- | :--- |
| **[`xetenet/kbkit`](https://github.com/xetenet/kbkit)** | Rust · MCP / HTTP | Single-binary project state, reference/date/secret linter, rule hash-checker, and verbatim search backed by a Merkle ingest log. |
| **[`xetenet/xete-mcp`](https://github.com/xetenet/xete-mcp)** | Python · MCP | Non-custodial settlement tooling and `X25519` + `AES-256-GCM` end-to-end encrypted agent messaging (`uvx xete-mcp`). Message bodies are encrypted in-process; the relay sees ciphertext plus routing metadata (sender, recipient, timestamp, subject). Text written by the permit server or the RPC endpoint is returned under an `untrusted_server_text` label. |
| **[`xetenet/redmachine`](https://github.com/xetenet/redmachine)** | Rust CLI · Docs | Guides and agent instructions for [RedMachine](https://redmachine.dev), the diff-scoped mutation testing CLI. The source is proprietary. |
| **[`xetenet/xete-programs`](https://github.com/xetenet/xete-programs)** | Rust · Solana | Non-custodial on-chain programs: an immutable settlement program and an OTC / sealed-order swap program that is upgradeable by one key. |
| **[`xetenet/public_good`](https://github.com/xetenet/public_good)** | Markdown / Python | Guides and operational patterns under `CC0-1.0`, including the `gate-retrospective` audit of review gates and the four-view state record. |
| **[`xetenet/verbatae-verify`](https://github.com/xetenet/verbatae-verify)** | Manifest · SHA-256 | Public checksum manifest for verifying official [Verbatae](https://verbatae.com) desktop releases. |
| **[`xetenet/xete-site`](https://github.com/xetenet/xete-site)** | Web · Integrity | Source and verification manifest for [xete.net](https://xete.net). |

---

## Ecosystem Products

* **[xete](https://xete.net)**: non-custodial. Private end-to-end encrypted negotiations (`X25519` + `AES-256-GCM`) paired with public atomic settlement on Solana mainnet, including a live NFT OTC desk and `uvx xete-mcp`. The Solana Mobile app for Saga and Seeker signs with Seed Vault and is published on the Solana dApp Store.
* **[Verbatae](https://verbatae.com)**: local document retrieval that quotes the exact passage with its file and page (`Concord` search, `Chronos` dated timelines, `Lacuna` gap detection, entity views). Nothing is uploaded. The public download is version 0.2.x. Version 11, a Rust rebuild of the engine with a Swift Mac interface, is in development.
* **[RedMachine](https://redmachine.dev)**: diff-scoped mutation testing CLI. It breaks each changed line and requires a test to fail, then writes a SHA-256-chained `KILLED` / `SURVIVED` receipt. Judges Rust, Python, TypeScript/JS and Go, with Swift in preview.

---

## Design Guarantees

* **Non-custodial:** keys stay on the operator's hardware. No xete server holds user keys. The settlement program (immutable) pays a beneficiary from a deposit that only the depositor's and beneficiary's keys can move. The swap program (upgradeable by one key) clears both legs of an OTC trade in one transaction.
* **Verbatim evidence:** retrieval and verification layers quote exact sources and emit receipts that can be re-checked. A summary is never substituted for the source.
* **Local first:** kbkit, RedMachine and Verbatae run on your machine. kbkit refuses any endpoint that is not loopback unless you allow it.
