# ZUSDD TON Jetton — Testnet Project

**Status: project scaffold only. Not compiled, audited, or deployed.**

## Locked requirements
- Name: ZUSDD
- Symbol: ZUSDD
- Network target: TON Testnet first
- Standard: TON Jetton (TEP-74), metadata TEP-64
- Supply: 1,000,000,000 ZUSDD
- Decimals: 9
- Mint policy: one-time initial mint; no public minting; no post-deployment mint function or authority.
- Initial recipient: the deployer-selected treasury wallet, to be confirmed before deployment.

## Supply units
With 9 decimals, the on-chain integer amount is 1,000,000,000,000,000,000 nano-ZUSDD. Human-readable supply remains 1,000,000,000 ZUSDD.

## Implementation
Use the current official TON Acton Jetton template (Tolk): https://docs.ton.org/contracts/standard/tokens/jettons/create
Reference: https://github.com/ton-blockchain/acton-contracts/tree/main/jetton-v2.1
The TON Jetton architecture uses a master contract and per-holder wallet contracts. The master must report mintable=false after initial mint. Remove or permanently disable all post-deployment mint and upgrade routes that could restore minting.

## Required validation before testnet deployment
1. Generate the project from the current official Acton Jetton template.
2. Implement one-time initial mint of exactly 1,000,000,000 ZUSDD and no later mint path.
3. Build and run upstream Jetton tests plus project-specific tests.
4. Test exact supply, rejection of second mint, transfers, wallet discovery, burn behavior, and metadata.
5. Independently review contract code and deployment parameters.
6. Deploy to TON Testnet only after a human reviews and approves the exact source and recipient wallet.
7. Verify minter address, total_supply, mintable=false, metadata and recipient wallet balance in a TON testnet explorer.

## Secrets
Never commit seed phrases, private keys, wallet files, API keys, or real .env files. Use a separate test wallet with testnet funds.

## Stablecoin warning
A fixed supply does not make ZUSDD a USD stablecoin. A $1 peg requires a legally compliant reserve, custody, redemption, accounting, and independent assurance framework. Do not market testnet tokens as dollars or redeemable assets.

## Commands after installing Acton
acton new
Select the official Jetton template when prompted, then run acton build, acton test, and acton check.
Keep deployment explicitly on testnet. Do not switch to mainnet until code review and audit are complete.