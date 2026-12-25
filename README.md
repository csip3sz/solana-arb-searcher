arby

Solo-built atomic arbitrage searcher for Solana, written in Rust.

Strategy: atomic arbitrage between DEX pools, in a single transaction. No sandwiching, no front-running.
Venues: Raydium (AMM v4, CPMM, CLMM), Orca Whirlpools, Meteora (DLMM, DAMM v2), PumpSwap.
Execution: own on-chain router program, which reverts any trade that doesn't meet its minimum profit.
Infrastructure: dedicated bare-metal server in Frankfurt, with shred and Geyser feeds.
Pricing: each venue's swap maths reimplemented and checked against real on-chain trades.
Status: live on mainnet with small capital, in active development.

The source is private. Contact: Telegram: @Cs3ra
