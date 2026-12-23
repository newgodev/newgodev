<p align="center">
  <img src="./assets/banner.svg" alt="NEWGOD" width="100%">
</p>

<p align="center">
  <strong>Security Researcher &amp; Systems Engineer</strong><br>
  Deterministic Verification · Open-Source Core Hardening · EVM / Solana / TypeScript / Python / .NET
</p>

<p align="center">
  <a href="https://newgod.vip">newgod.vip</a> ·
  <a href="https://x.com/newgodev">X (@newgodev)</a> ·
  Immunefi Studio / Cantina / Superteam Earn (<code>@newgodev</code>)
</p>

---

### Focus Areas

- **Runtime &amp; Parser Hardening**: Fail-closed input validation, exotic built-in &amp; revoked `Proxy` boundary checks, single-read TOCTOU snapshotting, canonical CBOR / binary container verification, and cross-platform file-descriptor / path guards.
- **DeFi &amp; Protocol Invariants**: Accounting math, access-control boundaries, cross-chain state transitions, Solana SPL / Token-2022 TLV inspection, and Foundry fuzzing.
- **Deterministic Agent Tooling**: Offline-verifiable knowledge packs, receipt replay hosts, and local CLI / MCP developer utilities.

---

### External Open-Source Contributions

| Project | Role &amp; Verified Work |
| --- | --- |
| [**HiveForensics-AI/knolo-core**](https://github.com/HiveForensics-AI/knolo-core) (`Apache-2.0`) | **122 merged PRs** (`111 main` + `11 staging`) across `@knolo/core`, `@knolo/cli`, `@knolo/box`, `@knolo/mcp`, `@knolo/tools`, `@knolo/exchange`, `@knolo/reflex`, and host adapters: V5 binary/CBOR/VQF1/KITE/Cortex/KAR validation, browser-runtime purity, and regression suites. |
| [**isaacs/node-lru-cache**](https://github.com/isaacs/node-lru-cache/pull/447) (`BlueOak-1.0.0`) | Open PR `#447`: honor `getOptions.allowStale` overrides in `LRUCache#find()` with unit regression coverage (`543/543` passing). |
| [**isaacs/minimatch**](https://github.com/isaacs/minimatch/pull/359) (`BlueOak-1.0.0`) | Open PR `#359`: anchor Windows drive check in `windowsNoMagicRoot` so drive-relative globs retain wildcards and `nocase` matching (`472/472` passing). |
| [**BYTEX-TRADE/bytex**](https://github.com/BYTEX-TRADE/bytex) (`C# / .NET`) | Open PRs &amp; v1.0.1 engineering contributions across `Bytex.Indicators` (`TEMA` + catalog &amp; contract tests), live Kraken sandbox execution, and core bug reports. |
| **Immunefi (`Intmax V3` Audit Competition)** | Confirmed **Critical** (`#105161`) in inter-channel ERC-20 claim materialization. |

---

### Selected Repositories

#### Deterministic Verification &amp; Forensic Replay (`Apache-2.0`, CI Green)
| Repository | Description |
| --- | --- |
| [**knolo-auth-invariant-pack**](https://github.com/newgodev/knolo-auth-invariant-pack) | 12 deterministic Web &amp; API auth, session revocation, RBAC, and CSRF invariants with verified Knolo V5 receipts (`526/526` tests). |
| [**knolo-clearing-netting-replay**](https://github.com/newgodev/knolo-clearing-netting-replay) | Zero-dependency offline `.v5` canonical CBOR forensic verifier &amp; dual-edition clearinghouse oracle (`113,492` states / `226,984` checks). |
| [**knolo-acl-shadow-replay**](https://github.com/newgodev/knolo-acl-shadow-replay) | Dual-edition firewall ACL rule-order shadowing replay pack with exact 32-bit IPv4 CIDR/port solver and valid-receipt abstention host. |

#### Web3 Security, Solana &amp; Privacy Systems
| Repository | Stack | Description |
| --- | --- | --- |
| [**solscope**](https://github.com/newgodev/solscope) | `JavaScript` · `MCP` | Zero-API-key Solana pre-execution firewall: Token-2022 TLV decoder, tx sandbox, cabal cluster graph, and 8-tool MCP server ([Live](https://newgodev.github.io/solscope/)). |
| [**hopdesk-multihopper**](https://github.com/newgodev/hopdesk-multihopper) | `TypeScript` · `Solana` | Non-custodial Solana multi-hop treasury, private payroll, and custom route console on MultiHopper v1 &amp; v2 APIs. |
| [**veilagent**](https://github.com/newgodev/veilagent) | `TypeScript` · `TEE` | TEE-verified confidential autonomous BNB treasury agent on NEAR Confidential Intents with Intel TDX attestation ([Live](https://newgodev.github.io/veilagent/)). |
| [**veilclear**](https://github.com/newgodev/veilclear) | `Solidity` · `FHEVM` | Confidential sealed-bid Vickrey &amp; OTC settlement engine on BNB Chain using Zama FHEVM v0.14 + ERC-7984 ([Live](https://newgodev.github.io/veilclear/)). |
| [**veilpool**](https://github.com/newgodev/veilpool) · [**veilpay**](https://github.com/newgodev/veilpay) · [**veilroute**](https://github.com/newgodev/veilroute) · [**veilzec**](https://github.com/newgodev/veilzec) | `TypeScript` · `Privacy` | BNB Chain privacy tooling suite: Privacy Pools v2 / ERC-5564 stealth payroll, Anoma multi-receiver payouts, Nym mixnet router, and shielded ZEC funding. |
| [**staking-vault-demo**](https://github.com/newgodev/staking-vault-demo) · [**token-vesting-vault-demo**](https://github.com/newgodev/token-vesting-vault-demo) | `Solidity` · `Foundry` | Audit-grade ERC-20 staking and token vesting/escrow vaults with 256-run Foundry fuzz suites. |

#### Developer &amp; Local Utilities
| Repository | Stack | Description |
| --- | --- | --- |
| [**show-claude-code-usage**](https://github.com/newgodev/show-claude-code-usage) | `Python` | Prices Claude Code sessions from local transcripts, broken down by subagent workflow and token type. |
| [**stushower**](https://github.com/newgodev/stushower) | `HTML` · `Rust` · `Python` | Local usage telemetry board for Claude Code and Antigravity ([Live](https://newgodev.github.io/stushower/)). |
| [**discord-rich-presence**](https://github.com/newgodev/discord-rich-presence) | `Python` · `MIT` | Persistent local-IPC Discord Rich Presence card for Windows (no bot, no token). |
| [**spotify-listen-tracker**](https://github.com/newgodev/spotify-listen-tracker) | `Python` · `MIT` | Local per-day Spotify listening history logger with compact Windows panel. |

---

### Core Stack

`TypeScript` · `Node.js` · `Solidity` · `Foundry` · `Python` · `C# / .NET` · `Solana / Token-2022` · `Canonical CBOR` · `MCP`
