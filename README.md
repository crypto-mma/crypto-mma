### crypto-mma

Independent crypto systems engineer working on DeFi risk modeling, smart contract invariant testing, and protocol SDK tooling across EVM, Solana, Gno.land, Stacks, and Stellar.

#### Selected work

| Project | Domain | Stack | What it does |
|---|---|---|---|
| [filecoin-pay-invariants](https://github.com/crypto-mma/filecoin-pay-invariants) | Protocol security | Solidity, Foundry | Stateful fuzz, invariant, and mutation test suite for `FilOzone/filecoin-pay`. |
| [superguard](https://github.com/crypto-mma/superguard) | DeFi risk | Rust | No-wallet lending liquidation risk and defense comparator for Ink Tydro and Base Morpho Blue. ([demo](https://crypto-mma.github.io/superguard/)) |
| [fable-desk](https://github.com/crypto-mma/fable-desk) | Perps risk | TypeScript | Leveraged perpetual liquidation probability estimator with published backtest outputs. ([demo](https://crypto-mma.github.io/fable-desk/)) |
| [localrail](https://github.com/crypto-mma/localrail) | Payments | Solidity, TypeScript | Request-bound x402 payments and on-chain receipts across 15 Mento stablecoins on Celo. ([demo](https://crypto-mma.github.io/localrail/)) |
| [mintmark](https://github.com/crypto-mma/mintmark) | Smart contracts | Gno | GNOT-backed prepaid community vouchers on Gno.land with single-transaction redemption. |
| [glassvault-bnb](https://github.com/crypto-mma/glassvault-bnb) | Privacy | TypeScript, Zama FHEVM | Encrypted ERC-7984 payroll proofs on BNB Smart Chain. |
| [sbtc-position-guard](https://github.com/crypto-mma/sbtc-position-guard) | Bitcoin L2 risk | TypeScript | Read-only liquidation monitor for Zest V2 and Granite USDCx on Stacks. ([demo](https://crypto-mma.github.io/sbtc-position-guard/)) |
| [pool-citation-desk](https://github.com/crypto-mma/pool-citation-desk) | Solana data | Python | Verifies Solana DEX pool prices and volumes against timestamped API and mainnet receipts. ([demo](https://crypto-mma.github.io/pool-citation-desk/)) |
| [orbittoll](https://github.com/crypto-mma/orbittoll) | Payments | Python, Soroban | Refundable x402 receipt escrow for agents on Stellar Soroban. ([demo](https://crypto-mma.github.io/orbittoll/)) |
| [firstcall-sponsor](https://github.com/crypto-mma/firstcall-sponsor) | Fee sponsorship | JavaScript, Tari | Zero-balance first-call fee sponsorship vault on Tari Ootle. ([demo](https://crypto-mma.github.io/firstcall-sponsor/)) |

#### Languages and focus

- Languages: Rust, Solidity, TypeScript, Go / Gno, Python, C++.
- Focus: Foundry fuzz and invariant suites, liquidation and market microstructure risk models, x402 payment rails, zero-secret read-only monitors, and upstream SDK fixes.
- Engineering habits: reproduce before patching, keep diffs small and single-purpose, and back quantitative claims with deterministic test logs.
