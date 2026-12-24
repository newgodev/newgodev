<p align="center">
  <img src="./assets/banner.svg" alt="NEWGOD" width="100%">
</p>

<p align="center">
  <strong>Security Researcher &amp; Systems Engineer</strong><br>
  EVM / Solana / TypeScript / Python / Rust
</p>

<p align="center">
  <a href="https://newgod.vip">newgod.vip</a> ·
  <a href="https://x.com/newgodev">X (@newgodev)</a>
</p>

---

### What I Work On

- **Runtime &amp; parser hardening**: input boundary checks, binary/CBOR container validation, and filesystem/path isolation in JS/TS and CLI tools.
- **Smart contract &amp; DeFi security**: accounting invariants, access-control boundaries, Solana Token-2022 inspection, and Foundry property tests.
- **Offline verification tooling**: standalone replay packs and local developer utilities.

---

### Open-Source &amp; Security Work

- [**HiveForensics-AI/knolo-core**](https://github.com/HiveForensics-AI/knolo-core) (`Apache-2.0`): [merged PRs](https://github.com/HiveForensics-AI/knolo-core/pulls?q=is%3Apr+is%3Amerged+author%3Anewgodev) across core validation, binary/CBOR parsing, CLI/MCP path guards, and regression tests.
- [**isaacs/minimatch**](https://github.com/isaacs/minimatch/commit/74ddc8b85b2754942374991b98eb680bd1ba66cd) (`BlueOak-1.0.0`): landed Windows drive-relative glob fix ([`74ddc8b`](https://github.com/isaacs/minimatch/commit/74ddc8b85b2754942374991b98eb680bd1ba66cd), `#359`).
- **Immunefi (`Intmax V3`)**: reported Critical (`#105161`) in inter-channel ERC-20 claim materialization.

---

### Selected Repositories

#### Verification &amp; Replay Packs (`Apache-2.0`)
| Repository | Description |
| --- | --- |
| [**knolo-auth-invariant-pack**](https://github.com/newgodev/knolo-auth-invariant-pack) | 12 deterministic auth, session revocation, RBAC, and CSRF invariants with Knolo V5 receipts. |
| [**knolo-clearing-netting-replay**](https://github.com/newgodev/knolo-clearing-netting-replay) | Offline `.v5` canonical CBOR verifier and 113,492-state clearinghouse netting oracle. |
| [**knolo-acl-shadow-replay**](https://github.com/newgodev/knolo-acl-shadow-replay) | Firewall ACL rule-order shadowing replay pack with a 32-bit IPv4 CIDR/port solver. |

#### Web3 &amp; Privacy Tooling
| Repository | Stack | Description |
| --- | --- | --- |
| [**solscope**](https://github.com/newgodev/solscope) | `JavaScript` · `MCP` | Local Solana tx inspector, Token-2022 TLV decoder, cluster graph, and MCP server ([Live](https://newgodev.github.io/solscope/)). |
| [**hopdesk-multihopper**](https://github.com/newgodev/hopdesk-multihopper) | `TypeScript` · `Solana` | Non-custodial Solana multi-hop transfer and route console. |
| [**veilagent**](https://github.com/newgodev/veilagent) | `TypeScript` · `TEE` | Confidential BNB treasury agent using NEAR Confidential Intents ([Live](https://newgodev.github.io/veilagent/)). |
| [**veilclear**](https://github.com/newgodev/veilclear) | `Solidity` · `FHEVM` | Sealed-bid Vickrey and OTC settlement prototype on BNB Chain using Zama FHEVM ([Live](https://newgodev.github.io/veilclear/)). |
| [**staking-vault-demo**](https://github.com/newgodev/staking-vault-demo) · [**token-vesting-vault-demo**](https://github.com/newgodev/token-vesting-vault-demo) | `Solidity` · `Foundry` | ERC-20 staking and token vesting/escrow reference contracts with Foundry unit and fuzz tests. |

#### Local Developer Utilities
| Repository | Stack | Description |
| --- | --- | --- |
| [**show-claude-code-usage**](https://github.com/newgodev/show-claude-code-usage) | `Python` | Estimates Claude Code session cost from local transcripts by subagent and token type. |
| [**stushower**](https://github.com/newgodev/stushower) | `HTML` · `Rust` · `Python` | Local usage dashboard for Claude Code and Antigravity ([Live](https://newgodev.github.io/stushower/)). |
| [**discord-rich-presence**](https://github.com/newgodev/discord-rich-presence) | `Python` | Local-IPC Discord Rich Presence utility for Windows. |
| [**spotify-listen-tracker**](https://github.com/newgodev/spotify-listen-tracker) | `Python` | Per-day Spotify listening logger with a compact Windows panel. |
