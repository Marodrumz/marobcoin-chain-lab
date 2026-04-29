# Marobcoin Chain Lab

Marobcoin Chain Lab is an educational Layer-1 blockchain test project built with the Cosmos SDK, CometBFT, IBC, and CosmWasm.

The purpose of this project is to help developers understand how a Cosmos-based blockchain works from the inside: native token creation, account management, staking, governance, validator setup, smart contracts, cross-chain communication, and wallet interaction.

This is not a production blockchain. It is a learning-focused test chain designed to teach the structure, tooling, and workflow behind building a custom Cosmos SDK blockchain.

---

## Project Summary

A Cosmos-based blockchain is built from two main parts:

1. **State Machine**
   - Handles the application logic.
   - Built with the Cosmos SDK.
   - Includes modules such as accounts, bank, staking, governance, minting, slashing, IBC, and custom modules.

2. **Consensus Engine**
   - Handles networking, block production, validator voting, and finality.
   - Powered by CometBFT, formerly Tendermint Core.
   - Connects to the Cosmos SDK application through ABCI.

Marobcoin Chain Lab combines these parts into a simple Layer-1 blockchain that can run locally as a development chain.

---

## What This Project Demonstrates

This project demonstrates:

- Building a custom Cosmos SDK blockchain
- Running a local Layer-1 test chain
- Creating a native blockchain token
- Initializing genesis state
- Creating accounts and validator keys
- Funding accounts from genesis
- Running CometBFT consensus
- Sending token transactions
- Querying balances and chain state
- Adding CosmWasm smart contract support
- Preparing the chain for IBC transfers
- Connecting wallet/client applications using CosmJS
- Understanding how blockchain modules are wired together

---

## Core Technologies

| Technology | Purpose |
|---|---|
| Cosmos SDK | Framework for building custom Layer-1 blockchains |
| CometBFT | Consensus engine for block production and finality |
| ABCI | Interface between the blockchain app and consensus engine |
| IBC | Cross-chain communication protocol |
| CosmWasm | Smart contract framework for Cosmos chains |
| Go | Main programming language for Cosmos SDK chains |
| Rust | Common language for CosmWasm smart contracts |
| CosmJS | JavaScript/TypeScript client library for wallet interaction |
| Docker | Local development and chain testing |
| Ignite CLI | Optional tool for scaffolding Cosmos SDK chains |

---

## Project Goals

The goal of this repository is to serve as a practical learning chain for developers who want to understand Web3 infrastructure beyond simple smart contracts.

Most beginners start with Solidity and token contracts, but real blockchain infrastructure involves deeper systems such as:

- Validators
- Consensus
- Native tokens
- Mempools
- State machines
- Governance
- Staking
- Smart contract modules
- Wallet signing
- Cross-chain communication

Marobcoin Chain Lab helps developers learn these concepts using a Cosmos SDK-based test chain.

---

## Important Notice

This project is for learning and experimentation only.

Do not use this repository as-is for mainnet, public fundraising, investor promises, token sales, or production financial activity.

Before building a production blockchain, you must handle:

- Security audits
- Validator economics
- Tokenomics
- Governance design
- Chain upgrades
- Infrastructure monitoring
- Key management
- Legal and regulatory review
- Network security
- RPC/API hardening
- Smart contract audits

---

## Suggested Chain Details

| Item | Value |
|---|---|
| Chain Name | Marobcoin Chain Lab |
| Chain ID | `marobcoin-devnet-1` |
| Binary Name | `marobcoind` |
| Native Token | MRB |
| Base Denom | `umrb` |
| Address Prefix | `mrb` |
| Purpose | Local Cosmos SDK Layer-1 learning chain |

The base denomination `umrb` represents the smallest unit of MRB, similar to how `uatom` is the smallest unit used in Cosmos Hub.

Example:

```txt
1 MRB = 1,000,000 umrb
