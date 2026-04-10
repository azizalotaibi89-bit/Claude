---
name: solana-dev
source: https://github.com/solana-foundation/solana-dev-skill
stars: 455
description: Use when user asks to build a Solana dapp, write an Anchor program, create a token, debug Solana errors, set up wallet connection, test a Solana program, deploy to devnet, or explain Solana concepts (rent, accounts, PDAs, CPIs, etc.). End-to-end Solana development playbook.
---

# Solana Development Skill

End-to-end Solana development playbook covering wallet connection, Anchor/Pinocchio programs, Codama client generation, LiteSVM/Mollusk/Surfpool testing, and security checklists.

## What This Skill Covers

- Building Solana dApps from scratch
- Writing Anchor programs
- Creating tokens (SPL, Token-2022)
- Debugging Solana errors
- Setting up wallet connection (React/Next.js)
- Testing programs (LiteSVM, Mollusk, Surfpool)
- Deploying to devnet/mainnet

## Default Stack Decisions

- **Framework**: Anchor (unless user specifies Pinocchio/native)
- **Frontend**: Next.js + React + TypeScript
- **Wallet**: `@solana/wallet-adapter-react`
- **Client Generation**: Codama
- **Testing**: LiteSVM (unit), Surfpool (integration)
- **SDK**: `@solana/kit` (formerly web3.js v2)

## Agent Safety Guardrails

- Never hardcode private keys
- Never use mainnet for testing
- Always validate PDAs with proper seeds
- Always check account ownership
- Never skip rent-exemption checks
- Always use `checked` CPI variants

## Operating Procedure

1. **Understand**: Clarify what the user wants to build
2. **Scaffold**: Set up project structure with Anchor init or template
3. **Program**: Write the on-chain program with proper account validation
4. **Test**: Write and run tests using LiteSVM/Mollusk
5. **Client**: Generate TypeScript client with Codama
6. **Frontend**: Build UI with wallet adapter integration
7. **Deploy**: Deploy to devnet, verify, then mainnet

## Key Solana Concepts

### Accounts
- Everything is an account on Solana
- Programs are stateless — data lives in accounts
- Accounts have owners, lamports, data, and executable flag

### PDAs (Program Derived Addresses)
- Deterministic addresses derived from seeds + program ID
- Used for program-owned accounts
- `findProgramAddress([seeds], programId)`

### CPIs (Cross-Program Invocations)
- Programs calling other programs
- Use `invoke` or `invoke_signed` (for PDA signers)
- Always use checked variants for safety

### Rent
- Accounts must maintain minimum balance (rent-exempt)
- ~0.00089 SOL per KB of data
- Rent-exempt = 2 years of rent prepaid

## Security Checklist

- [ ] All accounts validated with proper constraints
- [ ] Signer checks on authority accounts
- [ ] Owner checks on all accounts
- [ ] PDA seeds include proper discriminators
- [ ] No arithmetic overflow/underflow
- [ ] Proper close account handling
- [ ] Reentrancy protection where needed
