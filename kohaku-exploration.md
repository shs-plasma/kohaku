# Kohaku Repository Exploration

> Privacy-first tooling for the Ethereum ecosystem
> Repository: `ethereum/kohaku` | License: MIT | Node.js 22+

---

## 1. Repository Overview

Kohaku is a monorepo containing privacy-focused Ethereum tooling. It provides abstractions over privacy protocols (Railgun, Privacy Pools) and a provider-agnostic interface for interacting with Ethereum.

**Key stats:**
- 4 main packages + 1 example app + 1 docs site
- Written in TypeScript (strict mode) + Solidity (Foundry)
- Managed with pnpm workspaces + Changesets for versioning
- Current branch: `master`, latest commit: "Update plugin implementation (#65)"

**Maintainers (CODEOWNERS):** @lucemans, @nconsigny, @kassandraoftroy

---

## 2. Monorepo Structure

```
kohaku/
├── package.json           # Root monorepo (pnpm)
├── pnpm-workspace.yaml    # Workspace config
├── tsconfig.base.json     # Shared TS config (ES2022, strict)
├── eslint.config.mjs      # ESLint v9 flat config
├── .changeset/            # Changesets versioning
├── .nvmrc                 # Node 22
├── .github/               # CI/CD workflows
│   ├── workflows/
│   │   ├── ci.yml         # PR verification
│   │   ├── verify.yml     # Reusable: check, build, test
│   │   ├── release.yml    # Master: changesets + NPM publish
│   │   └── docs.yml       # Master: build & deploy docs to GH Pages
│   ├── actions/setup-workspace/  # Composite action (Node 24, pnpm 10, Foundry)
│   └── CODEOWNERS
├── docs/                  # Vocs documentation site
├── examples/
│   └── pq-account/        # Post-quantum account demo (Vite + React)
└── packages/
    ├── railgun/           # Core privacy protocol (~252 TS files)
    ├── provider/          # Multi-provider abstraction (12 TS files)
    ├── privacy-pools/     # WIP privacy pools integration
    ├── plugins/           # Plugin system for protocols
    └── pq-account/        # Foundry contracts (post-quantum signatures)
```

---

## 3. Packages Detail

### 3.1 `@kohaku-eth/railgun` (packages/railgun)

**Version:** 0.0.1-alpha.4 | **Public** | **Build:** tsup | **Test:** vitest

The core package — a TypeScript SDK for Railgun privacy protocol. Provides shielding, unshielding, and private transfers of ERC20 tokens.

**Exports:**
- Main entry: `./dist/index.js` / `./dist/index.cjs`
- Storage layers: `./storage/layers/file`, `./storage/layers/empty`
- Webpack polyfill: `./webpack`

**Source structure:**
- `account/` — Account creation and management
  - `actions/` — address, balance, masterKey, notes, root operations
  - `tx/` — shield, transfer, unshield transaction builders
  - `events/` — shield and transact event listeners
- `config/` — Chain configurations (mainnet, etc.)
- `indexer/` — Event indexing
- `storage/` — Storage abstraction layers
- `circuits/` — Proof circuit handling (ZK proofs)
- `railgun/` — Forked Railgun logic (lib + logic folders)
- `utils/` — Utility functions
- `broadcast/` — Transaction broadcasting

**Key dependencies:**
- Railgun community libs (circomlibjs, curve25519-scalarmult-wasm, poseidon-hash-wasm)
- @noble/ciphers, @noble/ed25519, @noble/hashes
- ethereum-cryptography, snarkjs (optional)
- ts-pattern (pattern matching)

**Optional peer deps:** ethers (^6.13.1), snarkjs (^0.7.5), @corpus-core/colibri-stateless

---

### 3.2 `@kohaku-eth/provider` (packages/provider)

**Version:** 0.0.1-alpha.2 | **Public** | **Build:** tsup

Abstracts over multiple Ethereum provider libraries so the rest of the ecosystem is provider-agnostic.

**Exports (adapters):**
- `./ethers` — Ethers v6 adapter
- `./viem` — Viem v2 adapter
- `./colibri` — Colibri-Stateless adapter (privacy RPC)
- `./helios` — Helios lightclient adapter
- `./raw` — Low-level utilities

**Core dependency:** ox (^0.12.0) for Ethereum utilities

**Optional peer deps:** ethers, viem, @a16z/helios (>=0.11), @corpus-core/colibri-stateless

---

### 3.3 `@kohaku-eth/privacy-pools` (packages/privacy-pools)

**Version:** 0.0.1-alpha.1 | **Private** (not published) | **Status:** WIP

Simplified TypeScript utilities for the Privacy Pools protocol. Currently under development.

**Dependencies:** @kohaku-eth/plugins, @kohaku-eth/provider, ox

---

### 3.4 `@kohaku-eth/plugins` (packages/plugins)

**Version:** 0.0.1-alpha.1 | **Public** | **Build:** tsc

Standard plugin system that privacy transaction protocols implement.

**Plugin interface methods:**
- `instanceId()` — Get plugin identifier
- `balance()` — Fetch balances
- `prepareShield()` / `prepareShieldMulti()` — Shield operations
- `prepareTransfer()` / `prepareTransferMulti()` — Transfer operations
- `prepareUnshield()` / `prepareUnshieldMulti()` — Unshield operations
- `broadcastPrivateOperation()` — Broadcast transactions

**Source structure:**
- `base.ts` — Plugin base interface
- `errors.ts` — Error types
- `broadcaster/` — Broadcasting interface
- `instance/` — Instance interface
- `host/` — Host interface

---

### 3.5 `@kohaku-eth/pq-account` (packages/pq-account)

**Framework:** Foundry (Solidity)

Post-quantum account abstraction contracts implementing ERC4337 with hybrid signatures.

**Contracts:**
- `ZKNOX_ECDSA.sol` — Pre-quantum ECDSA verification
- `ERC7913P256Verifier.sol` — P256 verification
- `ZKNOX_dilithium.sol` — ML-DSA (CRYSTALS-Dilithium) verification
- `ZKNOX_ethdilithium.sol` — MLDSAETH verification
- `ZKNOX_hybrid.sol` — Multi-signature hybrid verification

**Git submodules:** ETHDILITHIUM, ETHFALCON, InterfaceVerifier, account-abstraction, openzeppelin-contracts

**Deployments (Sepolia & Arbitrum Sepolia):**
- Fixed contract addresses for MLDSA, MLDSAETH, Falcon, ETHFALCON, ECDSAK1, ECDSAR1

---

## 4. Example App

### `examples/pq-account` — ZKNOX: Quantum-Resistant ERC4337 Accounts

**Stack:** Vite + React 19 + TypeScript + Tailwind CSS

**Features:**
- Create quantum-resistant smart accounts using hybrid signatures
- ML-DSA-44 (CRYSTALS-Dilithium) + ECDSA secp256k1
- Support for Ethereum, Sepolia, Arbitrum Sepolia
- Modern dark-theme UI

**Key dependencies:**
- React 19.2.4, Viem 2.45.1, Wagmi 3.4.1, Ethers 6.16.0
- @noble/post-quantum, @noble/hashes
- TanStack Router, Query, Form

---

## 5. Documentation Site (docs/)

**Framework:** Vocs (modern documentation framework)
**Theme:** Red accent (#D01C15)
**Deploy:** GitHub Pages at `/kohaku`

**Sidebar navigation:**
1. Getting Started
2. Privacy in Ethereum
3. Best Practices
4. **@kohaku-eth/railgun** — Introduction, Accounts, Shielding/Unshielding, Transacting, Proof of Innocence
5. **@kohaku-eth/privacy-pools** (WIP) — Same structure as railgun docs
6. **@kohaku-eth/tornado** (WIP, disabled) — Introduction, Notes, Transactions
7. External links: @kohaku-eth/extension (wallet), @openlv/connector, @a16z/helios

**Key documentation pages (18 MDX files):**
- Privacy in Ethereum: Discusses single-account visibility, RPC centralization, token discovery privacy
- Best Practices: Multiple accounts, private RPCs (Helios), Tor routing, smart contract privacy
- Railgun docs: Shield/unshield mechanisms, provider-agnostic usage, proof generation

---

## 6. Configuration & Tooling

### TypeScript (`tsconfig.base.json`)
- Target: ES2022
- Module: ESNext, Module Resolution: Bundler
- Strict mode enabled
- Declarations + source maps
- Path alias: `@kohaku-eth/railgun` → `packages/railgun/src/index.ts`

### ESLint (`eslint.config.mjs`)
- ESLint v9 flat config
- No default exports enforced
- Max 200 lines per file (with exceptions)
- Descriptive identifiers required (no bare `id`)
- Padding between statements enforced

### Root Scripts
```
pnpm build          # Build all packages
pnpm lint           # Lint all packages
pnpm lint:fix       # Auto-fix lint issues
pnpm test           # Run tests across all packages
pnpm dev:docs       # Local docs development
pnpm changeset      # Create a changeset for versioning
```

---

## 7. CI/CD Pipeline

### PR Pipeline (`ci.yml` → `verify.yml`)
Three parallel jobs:
1. **Check** — `pnpm audit` (continue-on-error)
2. **Build** — Build all packages
3. **Tests** — Run tests with retry (max 3 attempts), uses `SEPOLIA_RPC_URL` secret

### Release Pipeline (`release.yml`, master branch)
1. Verify (reuses verify.yml)
2. Changesets — Creates version bump PRs
3. Release — Publishes to NPM with provenance, creates GitHub releases

### Docs Pipeline (`docs.yml`, master branch)
- Builds Vocs site and deploys to GitHub Pages

### Setup Action (`.github/actions/setup-workspace`)
- Node 24 + pnpm 10.10.0
- `pnpm install --ignore-scripts`
- Conditional package build
- Foundry stable toolchain installation

---

## 8. Technology Stack Summary

| Category | Technologies |
|---|---|
| Languages | TypeScript (strict), Solidity |
| Package Manager | pnpm v10 (monorepo) |
| Bundlers | tsup, tsc, Vite |
| Testing | Vitest, Mocha, Chai |
| Frameworks | React 19, Vocs (docs) |
| Providers | Ethers v6, Viem v2, Colibri-Stateless, Helios |
| Cryptography | @noble/*, ethereum-cryptography, snarkjs, circomlibjs |
| Post-Quantum | @noble/post-quantum (ML-DSA, Falcon) |
| Smart Contracts | Foundry, OpenZeppelin, ERC4337 |
| CI/CD | GitHub Actions, Changesets |
| Versioning | Changesets → NPM publish |

---

## 9. Privacy Protocols Roadmap

| Protocol | Package | Status |
|---|---|---|
| Railgun | `@kohaku-eth/railgun` | Alpha (v0.0.1-alpha.4) |
| Privacy Pools | `@kohaku-eth/privacy-pools` | WIP (private, not published) |
| Tornado Cash | (planned) | Disabled in docs, no package yet |

---

## 10. Git History Highlights

Recent commits (most recent first):
- Update plugin implementation (#65)
- Introduce plugin framework (#37)
- Introduce pq-account demo with vite + react (#58)
- Upgrade @kohaku-eth/provider
- Introduce changesets & refactor railgun artifacts
- Fix sparse merkle tree handling
- Introduce webpack polyfill
- Multiple refactoring and upgrade commits
