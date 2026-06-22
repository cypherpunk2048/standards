# ERC standards — a project-agnostic map (application layer)

A complete, project-agnostic map of **ERC** standards — official title, status, a one-line description, the canonical URL, and a code example where one is canonical. The companion map is the core-protocol EIPs in `eip.md`.

> Canonical registries: [`eips.ethereum.org/erc`](https://eips.ethereum.org/erc) ·
> [`github.com/ethereum/ERCs`](https://github.com/ethereum/ERCs/tree/master/ERCS). Titles/statuses are
> the front-matter of each proposal. This supersedes the scattered notes in
> [`ERC_STANDARDS.md`](ERC_STANDARDS.md) and [`standards/EIP_REFERENCES.md`](standards/EIP_REFERENCES.md).

---

## 1 · Tokens

### [ERC-20](https://eips.ethereum.org/EIPS/eip-20) — Token Standard · *Final*
The fungible-token interface.
```solidity
interface IERC20 {
  function totalSupply() external view returns (uint256);
  function balanceOf(address) external view returns (uint256);
  function transfer(address to, uint256 amount) external returns (bool);
  function approve(address spender, uint256 amount) external returns (bool);
  function transferFrom(address from, address to, uint256 amount) external returns (bool);
  event Transfer(address indexed from, address indexed to, uint256 value);
  event Approval(address indexed owner, address indexed spender, uint256 value);
}
```

### [ERC-721](https://eips.ethereum.org/EIPS/eip-721) — Non-Fungible Token Standard · *Final*
Unique tokens.
```solidity
function ownerOf(uint256 tokenId) external view returns (address);
function safeTransferFrom(address from, address to, uint256 tokenId) external;
function tokenURI(uint256 tokenId) external view returns (string memory);
```

### [ERC-1155](https://eips.ethereum.org/EIPS/eip-1155) — Multi Token Standard · *Final*
Batchable fungible+NFT in one contract.eth`/subnames as ERC-1155.

### [ERC-777](https://eips.ethereum.org/EIPS/eip-777) — Token Standard (hooks) · *Final*
ERC-20 + `tokensReceived`/`tokensToSend` operator hooks (via [ERC-1820](https://eips.ethereum.org/EIPS/eip-1820) registry). Hooks enable reentrancy — used deliberately, guarded.

### [ERC-4626](https://eips.ethereum.org/EIPS/eip-4626) — Tokenized Vault Standard · *Final*
Yield-bearing vault shares over an ERC-20 asset (`deposit`/`mint`/`withdraw`/`redeem` + `convertTo*`).

### [ERC-2612](https://eips.ethereum.org/EIPS/eip-2612) — Permit · *Final*
Gasless approvals via an [EIP-712](https://eips.ethereum.org/EIPS/eip-712) signature: `permit(owner,spender,value,deadline,v,r,s)`.

### [ERC-3009](https://eips.ethereum.org/EIPS/eip-3009) — Transfer With Authorization · *Final*
Signed, relayable transfers (`transferWithAuthorization`) — the x402/USDC settlement pattern.

### [ERC-1363](https://eips.ethereum.org/EIPS/eip-1363) — Payable Token · *Final*
`transferAndCall` / `approveAndCall` — token transfer + callback in one tx (pay-and-act).

### [ERC-6909](https://eips.ethereum.org/EIPS/eip-6909) — Minimal Multi-Token Interface · *Final*
A leaner multi-token than 1155 (no callbacks), for gas-tight multi-asset accounting.

### [ERC-2981](https://eips.ethereum.org/EIPS/eip-2981) — NFT Royalty Standard · *Final*
`royaltyInfo(tokenId, salePrice) → (receiver, amount)`.

### [ERC-4906](https://eips.ethereum.org/EIPS/eip-4906) — Metadata Update Extension · *Final*
`MetadataUpdate(tokenId)` event so marketplaces refresh dynamic `tokenURI` (the changing-story traits).

### [ERC-5192](https://eips.ethereum.org/EIPS/eip-5192) — Minimal Soulbound Tokens · *Final*
`locked(tokenId) → bool` non-transferable NFTs.

### [ERC-2309](https://eips.ethereum.org/EIPS/eip-2309) — Consecutive Transfer Extension · *Final*
Batch-mint event for gas-cheap large drops.

### [ERC-7572](https://eips.ethereum.org/EIPS/eip-7572) — Contract-level metadata (`contractURI()`) · *Draft*
Collection-level metadata.

### [ERC-3156](https://eips.ethereum.org/EIPS/eip-3156) — Flash Loans · *Final*
`flashLoan(receiver, token, amount, data)` + `onFlashLoan` callback.

### [ERC-7540](https://eips.ethereum.org/EIPS/eip-7540) — Asynchronous ERC-4626 Vaults · *Final*
Request/claim async deposit & redeem (RWA/settlement latency).

### [ERC-1820](https://eips.ethereum.org/EIPS/eip-1820) — Pseudo-introspection Registry · *Final*
The singleton interface registry ERC-777 hooks resolve through.

---

## 2 · Accounts & account abstraction (application layer)

> The **protocol-native** account-abstraction upgrade is **EIP-8141 (Frame Transaction)** — see
> [`eip.md` §2](eip.md). The standards below are the
> contract-layer AA that 8141 is designed to succeed.

### [ERC-4337](https://eips.ethereum.org/EIPS/eip-4337) — Account Abstraction Using Alt Mempool · *Final*
Smart-contract wallets without consensus changes: `UserOperation`s in an alt-mempool, **bundlers**, a
singleton **EntryPoint**, and **paymasters** (gas sponsorship).
```solidity
struct PackedUserOperation {
  address sender; uint256 nonce; bytes initCode; bytes callData;
  bytes32 accountGasLimits; uint256 preVerificationGas; bytes32 gasFees;
  bytes paymasterAndData; bytes signature;
}
// the account implements:
function validateUserOp(PackedUserOperation calldata op, bytes32 opHash, uint256 missingFunds)
  external returns (uint256 validationData);
```

### [ERC-1271](https://eips.ethereum.org/EIPS/eip-1271) — Standard Signature Validation for Contracts · *Final*
**A widely-used signature standard** — proves control of a smart-contract wallet (Safe/AA) key.
```solidity
function isValidSignature(bytes32 hash, bytes calldata signature)
  external view returns (bytes4 magic); // 0x1626ba7e on success
```

### [ERC-6492](https://eips.ethereum.org/EIPS/eip-6492) — Signature Validation for Predeploy Contracts · *Final*
Validate signatures from **counterfactual** (not-yet-deployed) smart accounts.

### [ERC-6551](https://eips.ethereum.org/EIPS/eip-6551) — Non-fungible Token Bound Accounts · *Final*
Every ERC-721 gets a smart-contract account (registry + deterministic address).

### [ERC-1167](https://eips.ethereum.org/EIPS/eip-1167) — Minimal Proxy (clones) · *Final*
The cheap `delegatecall` clone bytecode for factory deploys.

### [ERC-1967](https://eips.ethereum.org/EIPS/eip-1967) — Proxy Storage Slots · *Final*
Standard slots for impl/admin so explorers detect proxies. Pairs with [ERC-1822 (UUPS)](https://eips.ethereum.org/EIPS/eip-1822).

### [ERC-2535](https://eips.ethereum.org/EIPS/eip-2535) — Diamonds, Multi-Facet Proxy · *Final*
Modular upgradeable contracts via facets.

### [ERC-7201](https://eips.ethereum.org/EIPS/eip-7201) — Namespaced Storage Layout · *Final*
Collision-safe storage namespaces (`erc7201:.`) for upgradeable/modular contracts.

### [ERC-7579](https://eips.ethereum.org/EIPS/eip-7579) — Minimal Modular Smart Accounts · *Draft* · & [ERC-6900](https://eips.ethereum.org/EIPS/eip-6900) — Modular Account · *Draft*
Pluggable validator/executor/hook modules for AA wallets (the modular-account ecosystem on top of 4337).

---

## 3 · Identity, agents & intelligent NFTs

### [ERC-7857](https://eips.ethereum.org/EIPS/eip-7857) — Intelligent NFTs (iNFT) with private metadata · *Draft*
NFTs whose metadata is **sealed** + verifiably re-encrypted on transfer (oracle / TEE / ZK) — private, evolving on-chain state for agents.

### [ERC-8004](https://eips.ethereum.org/EIPS/eip-8004) — Trustless Agents · *Draft*
On-chain registries (identity / reputation / validation) for autonomous agents — sovereign-agent identity, extends A2A.

### [ERC-7777](https://eips.ethereum.org/EIPS/eip-7777) — Governance for Human-Robot Societies · *Draft* ⟵ *explored*
Two interfaces for mixed human+robot/AI societies: **`IUniversalIdentity`** (on-chain identity for
non-human agents, incl. **hardware-backed** challenge-response proof from a secure element) and
**`IUniversalCharter`** (register/update/leave/terminate self-regulated, rule-bound societies). Each robot
*is* a smart contract bound to a charter's rules. Pairs with ERC-8004 (agent identity) and ERC-7857 (agent memory) for a full human+agent governance stack. Proposed Sept 2024.
[ethereum/ERCs · erc-7777.md](https://github.com/ethereum/ERCs/blob/master/ERCS/erc-7777.md) ·
[Magicians thread](https://ethereum-magicians.org/t/erc-7777-proposal-for-human-robot-societies/21216)
```solidity
interface IUniversalIdentity {
  function addRule(bytes32 ruleHash) external;          // adopt a rule
  function removeRule(bytes32 ruleHash) external;
  function checkRuleCompliance(bytes32 ruleHash) external view returns (bool);
  function verifyIdentity(bytes calldata challenge, bytes calldata signature) external returns (bool); // hardware-backed
}
interface IUniversalCharter {
  function registerUser(bytes32[] calldata rules) external;   // join a society under its rule set
  function updateUser(bytes32[] calldata rules) external;
  function checkUserCompliance(address user, bytes32 ruleHash) external view returns (bool);
  function leaveSociety() external;
  function terminate() external;
}
```

### [ERC-725](https://eips.ethereum.org/EIPS/eip-725) — General key-value store / execute · *Draft* · & [ERC-735] claims
Self-sovereign identity key store (the LSP/identity lineage).

---

## 4 · Governance

### [ERC-5805](https://eips.ethereum.org/EIPS/eip-5805) — Voting with Delegation · *Final*
`getVotes`/`delegate` + checkpoints.

### [ERC-6372](https://eips.ethereum.org/EIPS/eip-6372) — Contract Clock (`clock()`/`CLOCK_MODE`) · *Final*
Lets governance use block-number **or** timestamp consistently.

---

## 5 · Interfaces & introspection

### [ERC-165](https://eips.ethereum.org/EIPS/eip-165) — Standard Interface Detection · *Final*
`supportsInterface(bytes4) → bool` — the root of capability discovery everything above uses.

### [ERC-173](https://eips.ethereum.org/EIPS/eip-173) — Contract Ownership Standard · *Final*
`owner()` / `transferOwnership` — the ownership interface explorers read.

---

## 6 · Naming (ENS)

### [ERC-137](https://eips.ethereum.org/EIPS/eip-137) — Ethereum Domain Name Service · *Final*
namehash + registry + resolver; the canonical web3 naming layer. Multichain address records via [ENSIP-11](https://docs.ens.domains/ensip/11).

---

