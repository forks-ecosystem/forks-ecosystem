# Manifesto

## Core Principle
Architecture is discovered through practice, not invented in advance.

## Motivation
Traditional approaches to information systems are reliable but insufficient for growing complexity. 
We need systems where knowledge, behavior, and evolution are explicit architectural concepts.

## Method
Stable principles emerge through repeated validation across independent domains.

## Goal
Enable reproducible approaches to building systems where knowledge, behavior, and evolution 
are first-class architectural objects.

# LegacyCoin Suite
LegacyCoin Suite is the entry point and management console for the LBTC / ForkEX ecosystem. Suite does not store secrets.

# Legacy Coin (LBTC) — Coin Specs

Short technical specification for pools, aggregators and miners.

## Coin

| Field | Value |
|------|--------|
| Name | Legacy Coin |
| Ticker | LBTC |
| Type | UTXO PoW |
| Algorithm | Yespower (`LegacyCoinPoW`) |
| Mining | CPU-focused |
| Premine | None |
| Dev tax | None |
| Fair launch | Yes |

## Consensus

| Field | Value |
|------|--------|
| Block time | 10 minutes |
| Block reward | 50 LBTC |
| Halving interval | 210,000 blocks |
| Coinbase maturity | 100 blocks |

## Network

| Field | Value |
|------|--------|
| P2P port | 19555 |
| RPC port | 19556 |
| DNS seeds | legacycoinseed.space, legacycoinseed2.space |
| Genesis | `5b4c78e4556afcd51acf7b9eb2e387fbea2d1414e6042d80d38e6256987154f5` |

## Links

- Source / node / wallet: https://github.com/forks-ecosystem/legacycore.git
- Explorer: https://explorer.lbtc.forkex.life
- Pool: https://pool.lbtc.forkex.life
- Stratum: `stratum+tcp://forkex.life:3333`

## Build miner / node (from source)

> Moderators: code is intended to build from a clean machine.

### Option A — official Core (node + CLI miner)

```bash
git clone https://github.com/forks-ecosystem/legacycore.git
cd LegacyCore
# follow README build steps for your OS (Go toolchain required)
