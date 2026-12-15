---
id: eip-8151-devnet-lockout
title: "Does a real client apply EIP-8151's code check to a signer migrated with EIP-7851, and what does that do to a permit and an EIP-3009 authorization?"
authors: [siriusthemaster]
status: published
started: 2026-12-15
published: 2026-12-15
topic: eip-8151
code:
  - https://github.com/siriusthemaster/ecrecover-lockout-harness/tree/2adeca392a4ec3fce7e0ce2bb29ffacf5441c601
spec:
  repo: ethereum/EIPs
  path: EIPS/eip-8151.md
  commit: 8194528a2ee9a4893a398a5871c470ab0ac3b09a
---

## Goal

The cards of `eip-8151-impact` say that a signer whose account takes real code loses the `ecrecover` path while an EIP-7702 delegation keeps it. That study measured it with the fork's reference engine. This study repeats the central case on a real client of a public devnet, with two token paths that recover the signer with `ecrecover` and never try ERC-1271: a legacy key signs an EIP-2612 permit and an EIP-3009 authorization while its account is a plain EOA, and the same signatures are submitted after the account holds migrated code. It gives a second, independent observation of the rule that PQ-1 and PQ-19 cards rely on.

## Setup

- **The change.** As in `eip-8151-impact`: `ecrecover` reads the raw code of the recovered address and returns it only when the code is empty or exactly `0xef0100` plus a 20 byte delegate; otherwise it returns empty output. EIP-7851 (code `0xef0101` plus a delegate) is not one of the permitted codes.
- **Pinned spec.** EIPs commit `8194528a2ee9a4893a398a5871c470ab0ac3b09a`, the commit `eip-8151-impact` uses. The account code check (step 5 reads the raw code, step 6 returns the address for empty code or a delegation indicator) and the "Account Code Check" section read the same at `aa898f9d7fb96663cb153d90f97319749a0bffa0`, the latest commit of that file seen on 2026-12-15, which differs from the pinned text elsewhere (see Limits). A commit between them is `78597b809ff30dec636687e60885710b3d227972`.
- **Real client.** hegota-devnet-0, RPC `https://rpc.hegota-devnet-0.ethpandaops.io`, chain id 705632405, state pinned at block 7698 (hash `0x5491824c2f1662d331f9824f45bbe7a1df44684a048f62b81dffc165a8eb213e`). Twelve `web3_clientVersion` samples all answered `reth/v2.12.1-0799c5a/x86_64-unknown-linux-gnu`. Which EIP-8151 revision that build implements was not checked.
- **Tokens.** `PermitToken` is OpenZeppelin 5.4 `ERC20Permit`, unchanged; `Auth3009Token` implements `transferWithAuthorization` with the EIP-3009 typehash. Both recover the signer with `ECDSA.recover`. They are test contracts, not mainnet tokens.
- **Simulated mode.** Foundry `forge test`; revm has no EIP-8151, so the migrated case is a `vm.mockCall` on the precompile.

## Procedure

1. A throwaway key signs one EIP-2612 permit and one EIP-3009 authorization while its account has no code. The EIP-712 digests are built by hand in the test, not by the tokens.
2. Off chain, viem recovers the signer of both signatures (no EVM, no state).
3. On chain, the same two signatures are submitted by a driver contract with the owner account in three states: plain EOA, EIP-7702 delegation (`0xef0100` plus delegate), and EIP-7851 migrated (`0xef0101` plus delegate).
4. On the devnet every case is one `eth_call` with state overrides: the token and driver runtime code, the owner's balance, and the owner's account code. No transaction is sent and no migration transaction is made.
5. In simulated mode the same cases run in `forge test`: 13 tests of fork semantics for one-time stealth accounts and a code-hash pinned EIP-7851 delegate check, plus 7 lockout tests.

## Reproduce

```
git clone --recurse-submodules https://github.com/siriusthemaster/ecrecover-lockout-harness && cd ecrecover-lockout-harness
git checkout 2adeca392a4ec3fce7e0ce2bb29ffacf5441c601
./run.sh              # simulated mode, needs Foundry, Node 20 or newer and git
./run.sh --devnet     # adds the devnet mode; needs the public devnet RPC, or set DEVNET_RPC
```

No archive node is needed. The devnet may be reset, in which case `results/` is the record.

## Results

On the devnet at block 7698 (`results/devnet-0-block-7698.md`, raw data in `results/devnet-0-block-7698.json`):

| Owner account code | EIP-2612 permit, then transferFrom | EIP-3009 transferWithAuthorization |
|---|---|---|
| plain EOA (control) | settles, destination balance 100 tokens | settles, destination balance 100 tokens |
| EIP-7702 delegation, `0xef0100` plus delegate | settles, destination balance 100 tokens | settles, destination balance 100 tokens |
| EIP-7851 migrated, `0xef0101` plus delegate | reverts: `ECDSAInvalidSignature()` | reverts: `ECDSAInvalidSignature()` |

- Off chain, both signatures still recover to the owner, so the migration changes only what the chain accepts.
- Simulated mode: 20 of 20 tests pass.
- This agrees with the rule the cards state: a signer migrated to real code loses a signed path that only uses `ecrecover`, and an EIP-7702 delegation keeps it. It adds no new finding.

## Limits

- The account code is injected by a state override. It is not a migration transaction. A real EIP-7851 migration on the same devnet is a different repository, `siriusthemaster/erc8441-hegota-lifecycle`, and is not part of this study.
- One client build (reth), one block, one devnet. The devnet's rules for EIP-7851 and EIP-8151 may still change.
- Simulated mode shows the effect on the two tokens, not the client rule: the precompile is mocked for the exact signatures the test submits.
- Both tokens never ask ERC-1271. A token that falls back to ERC-1271 for accounts with code behaves differently, which is why USDC and Permit2 are not tested here.
- EIP-8151 changed after the pinned commit. `78597b8` ("let a rejected account vouch for single signatures") lets an account whose code fails the check make `ecrecover` return its address for one signature, by holding a non-zero transient storage value at a slot derived from the call's input, written by the account's own code and lasting to the end of the transaction (or frame). `aa898f9` ("lower gas to fix possible hardcoded gas") sets the base cost to 2800. This study did not run a vouching account, so it says nothing about how a vouch interacts with a relayed permit; cards that say a migrated signer "loses the signed path" may need that qualification against the current text.
