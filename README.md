# cypherpunk2048 · standards

A **complete, project-agnostic reference** to the Ethereum standards — **EIP** (core protocol) and
**ERC** (application/contract) — for global public use. Every standard carries its official title,
status, a one-line description, the canonical `eips.ethereum.org` URL, and a code example where one is
canonical.

**License:** CC0 / public domain — reference freely.
**Canonical registries:** [`eips.ethereum.org`](https://eips.ethereum.org) ·
[`ethereum/EIPs`](https://github.com/ethereum/EIPs) · [`ethereum/ERCs`](https://github.com/ethereum/ERCs).

## The two maps

- **[`erc.md`](erc.md)** — application / contract standards: tokens (20 · 721 · 1155 · 777 · 4626 · …),
  account abstraction (4337 · 6551 · 1271 · 6492 · 2535 · 7579), identity & agents
  (**7857** intelligent NFTs · **8004** trustless agents · **7777** human-robot societies),
  governance, interfaces, naming.
- **[`eip.md`](eip.md)** — core protocol & wallet interface: CREATE2 · 1559 · 4844 · **7212** (P-256) ·
  **7702** (set-code EOA) · and **EIP-8141** (Frame Transaction) — **protocol-native account
  abstraction**, the successor to ERC-4337 (no off-chain bundler/EntryPoint; native key rotation +
  post-quantum path; `APPROVE` paymaster; atomic frame batches). **EIP-8141 is documented as
  quantum-*ready* and mapped to [CP2048-QR](https://github.com/cypherpunk2048/quantum-standard) tiers**
  — it moves the EVM signature layer **Tier-C → Tier-A** (crypto-agile, PQ-ready) but ships
  Shor-breakable curves, so it is *not* quantum-native (Tier-Q). See [`eip.md`](eip.md#eip-8141-is-quantum-ready-not-quantum-resistant--and-how-it-maps-to-cp2048-qr).

## Why

cypherpunk2048 anchors its primitives on the EIP/ERC standards, not a vendor SDK. This repo keeps a
single, hyperlinked, code-exampled map of those standards — useful to anyone, framework-agnostic.

Companion: the [CP2048-QR quantum-resistance standard](https://github.com/cypherpunk2048/quantum-standard).
