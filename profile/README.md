# XETENET

**Sovereign Execution, Verification & Settlement**

XETENET builds local tooling, verification harnesses, and non-custodial settlement infrastructure for autonomous agents and independent operators. The tools run on the operator's machine and produce evidence that can be re-checked. The xete relay and the Solana programs are the shared parts, and neither holds user keys.

---

## System Architecture

![XETENET: Sovereign Execution, Verification & Settlement](profile/xetenet-architecture.svg)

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
