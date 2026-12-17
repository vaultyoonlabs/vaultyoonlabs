# VAULTYOON

**Post-quantum dual-lock custody for the agent era.**

Six isolated keys. Two unrelated signature families. One sentinel
standing in the rain.

A vault designed to stay sealed even when a single key falls into the
wrong hands: the human holds the post-quantum keys, an AI agent holds
only a pocket key with hard on-chain bounds, and a sentinel key can
freeze everything while being able to move nothing.

- **LIVE TESTNET:** The six-key ETH vault is deployed and proven on
  Robinhood Chain testnet (`46630`): deposit, sealed receipts, bounded
  agent and daily keys, sentinel freeze, 2-of-3 guardian recovery.
  Internal audit fixes (`16/16` Hardhat tests) and real FIPS 204
  ML-DSA-65 off-chain receipt verification (`10/10` tests, anchored
  on-chain) live in `vaultyoon-core`.
- **PLANNED MAINNET:** Capped mainnet rollout, ERC-20 caps, and on-chain
  Solidity ML-DSA/SLH-DSA verification remain planned pending
  independent external audit.
- **No token yet.** No mainnet contract address, nothing to buy. Any
  address claiming otherwise is not VAULTYOON.

Code, internal audit, ML-DSA-65 verifier, testnet proof, and honest
limits live in
**[vaultyoon-core](https://github.com/vaultyoonlabs/vaultyoon-core)**.

Live and planned, never blurred.
