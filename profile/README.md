<div align="center">

# SyntoraTech

**Web3 and fintech engineering team from Ukraine. We advise, architect, build and secure smart contracts, backends and dApps – end to end or embedded in your team.**

[Website](https://www.syntora.tech/) · [Clutch](https://clutch.co/profile/syntoratech) · [LinkedIn](https://www.linkedin.com/company/syntora-tech) · [X](https://x.com/Syntora_Tech) · [contact@syntora.tech](mailto:contact@syntora.tech)

</div>

---

### What we do

| Area | What it looks like in practice |
|---|---|
| **Consulting & architecture** | Technical due diligence, system design and ADRs for DeFi, fintech, DAO, NFT and cross-chain products |
| **Security** | Smart contract reviews, threat modeling, secure key and wallet flows, invariant and fuzz testing |
| **Smart contracts** | ERC-20/721/1155, staking, vesting, token sales – Foundry tests, fuzzing, gas reports |
| **DeFi & fintech** | Lending, DEX integrations, tokenized assets, payments, ledgers with double-entry accounting |
| **Wallets & dApps** | Wallet connection, signing flows, account abstraction, React/Next.js frontends |
| **Backend & indexing** | NestJS/TypeScript services, PostgreSQL, The Graph subgraphs, on-chain analytics |
| **Trading & automation** | Strategy and copy-trading bots, keepers, cross-chain flows |
| **AI in products** | LLM agents and MCP tools wired into real business systems |

**Stack:** Solidity · EVM · Solana · TypeScript · NestJS · React / Next.js · PostgreSQL · The Graph

### How we work

- **Consulting** – architecture, audits of existing systems, technical roadmaps.
- **Outsource** – fixed-price or T&M delivery, from architecture to mainnet.
- **Outstaff** – senior engineers embedded in your team and process.
- **For agencies** – white-label delivery capacity for your Web3 and fintech clients.

Security is part of every engagement, not an add-on. Async-friendly, with full overlap with EU working hours.

### Start here

Small, production-grade examples of how we work – tests, CI and a README that explains the problem each one solves:

- **[ledger-reconciliation-reference](https://github.com/syntora-tech/ledger-reconciliation-reference)** – payout backend with a double-entry ledger, idempotent API, provider timeouts handled as `unknown`, statement reconciliation and an audit trail. Invariants enforced in PostgreSQL.
- **[solana-transaction-flow-reference](https://github.com/syntora-tech/solana-transaction-flow-reference)** – full path of a Solana Token-2022 transfer: backend-prepared unsigned transaction, simulation, wallet-side checks and local signing, rebroadcast, blockhash expiry and a retry that never pays twice. Real devnet transactions.
- **[token-sale-sc](https://github.com/syntora-tech/token-sale-sc)** – two-tier token sale contract with Merkle whitelist, coupons, multi-token payments and cross-chain sync.
- **[confidential-payouts-reference](https://github.com/syntora-tech/confidential-payouts-reference)** – confidential contractor payouts on Solana Privacy Rings: amounts encrypted on-chain, one receipt per payment that an accountant can verify against the chain without seeing anything else. Real devnet transactions.
- **[privacy-rings-exposure-check](https://github.com/syntora-tech/privacy-rings-exposure-check)** – shows which "private" Solana Privacy Rings transfer amounts anyone can still infer from public deposits and withdrawals, with a fix for each leak. Public data only, real devnet scenario.
- **[private-payments-mcp](https://github.com/syntora-tech/private-payments-mcp)** – MCP server that lets an AI agent pay invoices privately on Solana Privacy Rings: payee allowlist and spending caps outside the model, human approval above a limit, a verifiable receipt per payment. Real devnet session.
- **[mission-console-case](https://github.com/syntora-tech/mission-console-case)** – case study: an IDE that runs AI coding agents in parallel, with one Inbox for human decisions.
- **[team-assist](https://github.com/syntora-tech/team-assist)** – Telegram assistant for internal team communication: LLM topic routing, commitments turned into reminders, digests. NestJS, Postgres, Claude.


---

<div align="center">

Have a Web3 or fintech product to build, review or scale? → [syntora.tech](https://www.syntora.tech/) · [contact@syntora.tech](mailto:contact@syntora.tech)

</div>
