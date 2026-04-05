# TxScope

**Pre-signing threat scanner for Solana multisigs.**

TxScope monitors [Squads Protocol](https://squads.so) vaults, simulates pending proposals against Solana mainnet, and generates plain-language threat reports before any signer approves.

Built for protocol security councils, DAO treasuries, and anyone signing Squads multisig transactions.

**[txscope.com](https://txscope.com)**

---

## What it detects

- **Durable nonces** -- transactions that never expire, allowing delayed execution
- **Authority & admin transfers** -- admin, upgrade, mint, or freeze authority changing hands
- **Known attack pattern matching** -- documented exploit patterns matched across detection modules
- **Instruction-level trace & decode** -- every program called, every instruction decoded
- **Proposer history & anomaly detection** -- first-time proposers, low balance alerts, unusual timing
- **Withdrawal guard manipulation** -- safety threshold changes detected from on-chain logs
- **Risk scoring (0-100)** -- numeric severity for automated alerting thresholds

## Case study: Drift Protocol $285M exploit

We scanned both exploit transactions from the April 1, 2026 Drift Protocol attack using real on-chain data. Every red flag was detectable before any signer approved.

- [TX1: Admin Transfer (CRITICAL)](https://txscope.com/report/61753c07-719d-4e50-8254-da0eb4caea00)
- [TX2: Withdrawal Guard Manipulation (CRITICAL)](https://txscope.com/report/7f945eb6-ddd4-4d7a-b2a1-ae2a68da0326)
- [Full forensic investigation](https://txscope.com/blog/drift-exploit)

## How it works

1. **Paste** a Squads URL, vault address, or raw transaction
2. **Simulate** -- transaction executed against mainnet state via Helius RPC
3. **Report** -- threat level, plain-language summary, and detailed findings

Free for on-demand scans. Continuous monitoring with Telegram and Slack alerts for teams.

## Standards alignment

TxScope aligns with [Security Alliance (SEAL)](https://securityalliance.org) framework standards for external transaction monitoring (SFC-MS-6.1.3, SFC-TRO-6.1.1).

## Links

- **Website:** [txscope.com](https://txscope.com)
- **Pricing:** [txscope.com/pricing](https://txscope.com/pricing)
- **X:** [@txscope_](https://x.com/txscope_)
- **Contact:** hello@txscope.com
