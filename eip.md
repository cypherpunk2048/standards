# EIP standards — a project-agnostic map (core protocol)

A complete, project-agnostic map of **EIP** standards — official title, status, a one-line description, the canonical URL, and a code example where one is canonical. The companion map is the application-layer ERCs in `erc.md`.

> Canonical registry: [`eips.ethereum.org`](https://eips.ethereum.org/EIPS) ·
> [`github.com/ethereum/EIPs`](https://github.com/ethereum/EIPs). Supersedes the table in
> [`standards/EIP_REFERENCES.md`](standards/EIP_REFERENCES.md).

---

## 1 · Core / execution

### [EIP-155](https://eips.ethereum.org/EIPS/eip-155) — Simple replay attack protection · *Final*
Chain-id in the signature.

### [EIP-1559](https://eips.ethereum.org/EIPS/eip-1559) — Fee market change (base fee + tip) · *Final*
`maxFeePerGas` / `maxPriorityFeePerGas`; base fee burned.

### [EIP-2718](https://eips.ethereum.org/EIPS/eip-2718) — Typed Transaction Envelope · *Final*
The `0x.` type prefix that lets new tx kinds (2930, 1559, 4844, **7702**, **8141**) coexist.

### [EIP-2930](https://eips.ethereum.org/EIPS/eip-2930) — Optional access lists · *Final* · [EIP-4844](https://eips.ethereum.org/EIPS/eip-4844) — Shard Blob Transactions (`0x03`, blob gas) · *Final*
Access lists (warm slots) and **blobs** (L2 data availability).

### [EIP-1014](https://eips.ethereum.org/EIPS/eip-1014) — Skinny CREATE2 · *Final*
**The deterministic multichain primitive** — `address = keccak256(0xff ++ factory ++ salt ++ keccak256(initcode))[12:]`.
Same salt + same initcode ⇒ **same address on every EVM chain** — deployed via a keyless CREATE2 factory (e.g. Nick's factory `0x4e59…956C`).

### [EIP-1153](https://eips.ethereum.org/EIPS/eip-1153) — Transient storage (`TSTORE`/`TLOAD`) · *Final* · [EIP-5656](https://eips.ethereum.org/EIPS/eip-5656) — `MCOPY` · *Final* · [EIP-6780](https://eips.ethereum.org/EIPS/eip-6780) — `SELFDESTRUCT` only same-tx · *Final*
Cancun execution primitives (cheap reentrancy guards, memory copy, neutered selfdestruct).

### [EIP-170](https://eips.ethereum.org/EIPS/eip-170) — Max code size (24 KB) · *Final* · [EIP-3860](https://eips.ethereum.org/EIPS/eip-3860) — initcode metering · *Final*
The size bounds a deploy must fit (why large suites use Diamonds / clones).

### [EIP-7212](https://eips.ethereum.org/EIPS/eip-7212) — Precompile for secp256r1 (P-256) · *Final*
On-chain **passkey / secure-enclave** signature verification — passkey AA wallets, and the hardware-backed
identity path ERC-7777 robots use.

---

## 2 · Account abstraction (protocol-native)

> The contract-layer AA standard is **ERC-4337** ([`erc.md`](erc.md)); EIP-8141 is its protocol-native successor.

### [EIP-7702](https://eips.ethereum.org/EIPS/eip-7702) — Set Code for EOAs (`0x04`) · *Final (Pectra)*
An EOA can **delegate its code** to a smart-account implementation via a signed authorization — EOAs gain
batching, sponsorship, and session keys without migrating. Orthogonal to 8141 (which can *use* 7702 code).
```
authorization = [chain_id, address, nonce, y_parity, r, s]   // signed; sets the EOA's delegate code
```

### [EIP-8141](https://eips.ethereum.org/EIPS/eip-8141) — Frame Transaction · *Draft (CFI, Hegotá ~late 2026)* ⟵ *explored: the upgrade to ERC-4337*
**Native, protocol-level account abstraction** — moves validation + gas-payment off the ERC-4337 app layer
(alt-mempool, off-chain bundlers, the singleton EntryPoint) **into the execution layer itself**. Authored
by Vitalik et al., Feb 2026.

- **Type `0x06`** envelope: `[chain_id, nonce, sender, frames, signatures, max_priority_fee_per_gas, max_fee_per_gas, max_fee_per_blob_gas, blob_versioned_hashes]`.
- A tx is split into **frames** — sequential calls in three modes: **DEFAULT** (`ENTRY_POINT 0xaa`),
  **VERIFY** (validation, static context), **SENDER** (user op, value transfer). `MAX_FRAMES = 64`.
- **Signatures verified before any frame executes** — SECP256K1 (2800 gas) or **P256 (6700 gas)**;
  **accounts are unlinked from their ECDSA key → native key rotation + a post-quantum path**.
- **Gas abstraction:** the `APPROVE` instruction sets a transaction-scoped `payer` (`0x1` pay / `0x2` exec
  / `0x3` both); canonical paymasters get balance reservation in the mempool.
- **Atomic batching** (flag bit 2): any frame reverts → batch rolls back, remaining frames skipped/refunded.
- **New opcodes:** `TXPARAM 0xb0`, `FRAMEDATALOAD/COPY 0xb1-2`, `FRAMEPARAM 0xb3`, `SIGPARAM 0xb4`;
  `ORIGIN` returns the frame caller (mirrors 7702). **Validators/nodes** must simulate the validation
  prefix (banned `TIMESTAMP`/`GASPRICE`, storage isolation) before mempool admission.

**vs ERC-4337:** no off-chain EntryPoint/bundler; validation is consensus-enforced; key rotation + PQ
crypto are native. **No drop-in migration** — it is a new tx type, not an EntryPoint upgrade; 7702
delegations are honored.
[ethereum/EIPs · eip-8141.md](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-8141.md)

#### EIP-8141 is quantum-**ready** (not quantum-resistant) — and how it maps to CP2048-QR

Read against the honest tiering of [CP2048-QR](https://github.com/cypherpunk2048/quantum-standard) (the
cypherpunk2048 Quantum-Resistance Standard), EIP-8141 is the EVM's **protocol substrate for the quantum
transition** — it removes the architectural blocker, but ships Shor-breakable curves. The distinction
CP2048-QR insists on — *label a system by what it actually runs, never by what it aspires to* — applies
exactly here.

What 8141 actually does for the quantum question:

- **Crypto-agility at the protocol layer.** The signature is **abstracted** (`SIGPARAM`, multiple
  schemes; raw signature bytes are hidden from the EVM, *preserving future aggregation/externalisation*).
  Adding a NIST PQC scheme (ML-DSA / Falcon / SLH-DSA) becomes a **scheme addition, not a tx-type
  redesign**. This is precisely CP2048-QR's first **MUST** — *the signature scheme is swappable, not
  hard-wired*.
- **Accounts unlinked from their ECDSA key → native key rotation.** A key suspected compromised (or
  rendered Shor-breakable) can be rotated **without changing the account address**. This bounds exposure
  and is the migration primitive a 300-year identity layer needs.
- **But the shipped schemes are classical.** SECP256K1 and **P-256** are *both* elliptic-curve and
  *both* fall to Shor — P-256 (the secure-enclave/passkey path) is **not** post-quantum. So 8141 is
  **quantum-ready, not quantum-resistant**: the door is built, the PQC scheme is not yet through it.

**Mapping to CP2048-QR conformance tiers:**

| | classical EVM today (secp256k1 EOAs) | **EIP-8141 (EVM)** | CP2048-QR Tier-Q flagship (Algorand / PARSEC) |
|---|---|---|---|
| signature scheme | hard-wired secp256k1 | **crypto-agile** (swappable, abstracted) | crypto-agile + **PQC path live** |
| key ↔ account | bound (rotation = new address) | **unlinked** (native rotation) | unlinked, client-held |
| PQC signature path | none | **enabled, not yet shipped** | ML-DSA / Falcon available |
| Shor-breakable as shipped | yes | **yes (secp256k1 + P-256)** | no (PQC option) |
| CP2048-QR tier | **Tier-C** (classical-legacy) | **→ Tier-A** (crypto-agile, PQ-ready) | **Tier-Q** (quantum-native) |

**Conclusion.** EIP-8141 moves the EVM signature layer from **Tier-C → Tier-A** in CP2048-QR terms: it
makes the EVM *crypto-agile and PQ-ready* at the protocol level — the prerequisite CP2048-QR demands —
and adds native key rotation. It does **not** reach **Tier-Q** on its own (no PQC scheme is in the
spec); CP2048-QR's flagship quantum-native path remains Algorand/PARSEC (ML-DSA/Falcon, client-held
keys). The honest one-liner: **8141 is the EVM's on-ramp to post-quantum signatures — the agility CP2048-QR
mandates, shipped at L1 — but the post-quantum scheme still has to be driven onto it.** See
[`erc.md` ERC-7777](erc.md) (hardware-backed agent identity) and [EIP-7212](https://eips.ethereum.org/EIPS/eip-7212)
(the P-256 precompile 8141 reuses) for the adjacent pieces.

### [EIP-3074](https://eips.ethereum.org/EIPS/eip-3074) — `AUTH`/`AUTHCALL` · *Withdrawn (→ 7702)*
The earlier EOA-sponsorship attempt; superseded by 7702. Listed for lineage.

---

## 3 · Signatures & the wallet interface

### [EIP-191](https://eips.ethereum.org/EIPS/eip-191) — Signed Data Standard · *Final*
`personal_sign` (`\x19Ethereum Signed Message:\n`).

### [EIP-712](https://eips.ethereum.org/EIPS/eip-712) — Typed structured data hashing & signing · *Final*
Human-readable, domain-separated signatures (vouchers, permits, mint authorization).
```solidity
bytes32 DOMAIN = keccak256(abi.encode(
  keccak256("EIP712Domain(string name,string version,uint256 chainId,address verifyingContract)"),
  keccak256(bytes(name)), keccak256(bytes(version)), block.chainid, address(this)));
bytes32 digest = keccak256(abi.encodePacked("\x19\x01", DOMAIN, structHash));
address signer = ecrecover(digest, v, r, s);
```

### [EIP-1193](https://eips.ethereum.org/EIPS/eip-1193) — Ethereum Provider JavaScript API · *Final*
`provider.request({ method, params })` + events.

### [EIP-6963](https://eips.ethereum.org/EIPS/eip-6963) — Multi Injected Provider Discovery · *Final*
Fixes "last wallet wins" — wallets announce via `eip6963:announceProvider`.js` provider discovery.
```js
window.addEventListener('eip6963:announceProvider', e => providers.push(e.detail));
window.dispatchEvent(new Event('eip6963:requestProvider'));
```

### [EIP-4361](https://eips.ethereum.org/EIPS/eip-4361) — Sign-In with Ethereum (SIWE) · *Final*
A standard sign-in message (domain, address, nonce, issued-at) → off-chain auth.signIn`
off-chain auth. Extended chain-agnostically by **CAIP-122** (multi-chain sign-in across EVM/Algorand/etc.).
```
{domain} wants you to sign in with your account:
{address}

URI: {uri}
Version: 1
Chain ID: {chainId}
Nonce: {nonce}
Issued At: {issued-at}
```

---

