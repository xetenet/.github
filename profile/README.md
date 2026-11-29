# XETENET

**Sovereign Execution, Verification & Settlement**

XETENET builds local tooling, verification harnesses, and non-custodial settlement infrastructure for autonomous agents and independent operators. Each component runs on the operator's machine, produces evidence that can be re-checked, and leaves keys with the operator.

---

## System Architecture

![XETENET: Sovereign Execution, Verification & Settlement](profile/xetenet-architecture.svg)

---

## Core Repositories

| Repository | Stack | Role |
| :--- | :--- | :--- |
| **[`xetenet/kbkit`](https://github.com/xetenet/kbkit)** | Rust · MCP / HTTP | Single-binary project state, reference/date/secret linter, rule hash-checker, and verbatim search backed by a Merkle ingest log. |
| **[`xetenet/xete-mcp`](https://github.com/xetenet/xete-mcp)** | Python · MCP | Non-custodial settlement tooling and `X25519` + `AES-256-GCM` end-to-end encrypted agent messaging (`uvx xete-mcp`), with the `Agent Guard` prompt-injection quarantine. The relay sees ciphertext plus routing metadata. |
| **[`xetenet/xete-programs`](https://github.com/xetenet/xete-programs)** | Rust · Solana | Non-custodial on-chain programs: an immutable atomic settlement program and an OTC / sealed-order swap program that is upgradeable by one key. |
| **[`xetenet/public_good`](https://github.com/xetenet/public_good)** | Markdown / Python | Open operational patterns, harness retrospectives (`gate-retrospective`), and reusable verification tooling (`CC0-1.0`). |
| **[`xetenet/verbatae-verify`](https://github.com/xetenet/verbatae-verify)** | Manifest · SHA-256 | Public checksum manifest for verifying official [Verbatae](https://verbatae.com) desktop releases. |
| **[`xetenet/xete-site`](https://github.com/xetenet/xete-site)** | Web · Integrity | Source and verification manifest for [xete.net](https://xete.net). |

---

## Ecosystem Products

* **[xete](https://xete.net)**: non-custodial. Private end-to-end encrypted negotiations (`X25519` + `AES-256-GCM`) paired with public atomic settlement on Solana mainnet, including a live NFT OTC desk and `uvx xete-mcp`. A Solana Mobile wallet with Seed Vault key custody is in hardening ahead of dApp Store submission.
* **[Verbatae](https://verbatae.com)**: local document retrieval that quotes the exact passage with its file and page (`Concord` search, `Chronos` dated timelines, `Lacuna` gap detection, entity views). Nothing is uploaded. Version 11 moves the engine to Rust.
* **[RedMachine](https://redmachine.dev)**: diff-scoped mutation testing CLI and MCP server. It breaks each changed line and requires a test to fail, then writes a SHA-256-chained `KILLED` / `SURVIVED` receipt. Judges Rust, Python, TypeScript/JS and Go, with Swift in preview.

---

## Design Guarantees

* **Non-custodial:** keys stay on the operator's hardware. No xete server holds user keys. Settlement clears atomically between counterparties in one transaction; the settlement program is immutable and the swap program is upgradeable by one key.
* **Verbatim evidence:** retrieval and verification layers quote exact sources and emit receipts that can be re-checked. A summary is never substituted for the source.
* **Local first:** kbkit, RedMachine and Verbatae run on your machine. kbkit refuses any endpoint that is not loopback unless you allow it.
