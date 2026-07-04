# AstroBridge Contracts ⛓️

This repository contains the smart contracts for **AstroBridge**, a non-custodial cross-chain atomic swap platform supporting Ethereum, Stellar, and Solana.

## 📂 Repository Contents
- **contracts/**: Ethereum Solidity contracts (HTLCEscrow + ResolverRegistry) built using Hardhat.
- **soroban/**: Stellar Soroban Rust contracts (HTLCEscrow + ResolverRegistry).

## 🚀 Testing
### EVM Contracts:
```bash
cd contracts
pnpm install
pnpm test
```
### Soroban Contracts:
```bash
cd soroban
cargo test
```
