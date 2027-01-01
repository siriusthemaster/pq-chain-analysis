---
id: ethbridge-d40ffe9b-canister-key
format: 2
title: EthBridge pays the token pool out on the fixed canister key's ECDSA signature
status: confirmed
severity: CRITICAL
justification: "Forging the fixed canister key pays out the pool; nothing changes the key, and users can't leave without it."
category: quantum-exposure
pattern: PQ-4
study:
as_of: 2026-12-10
block: 26600000
contract:
  address: "0xd40ffe9bfcc977051029c01f0fd4c93f10ed6413"
  name: "EthBridge"
  project:
  label:
  code: verified
  code_url: https://etherscan.io/address/0xd40ffe9bfcc977051029c01f0fd4c93f10ed6413#code
  proxy_of:
  copies: 1
  family:
  upgradeable: "no"
  admin:
value:
  usd: 6166
  whose: mixed
  basis: held
activity:
  txs_90d:
  last:
impact: funds-loss
action: Point the ICP canister at a new bridge that checks post-quantum signatures and sign the pool over to it.
evidence_level: source
checks:
- id: canister
  source: '0xd40ffe9bfcc977051029c01f0fd4c93f10ed6413'
  file: EthBridge.sol
  line: 1667
  has: address immutable public CANISTER;
  says: CANISTER is immutable
  for:
  - what
- id: rec
  source: '0xd40ffe9bfcc977051029c01f0fd4c93f10ed6413'
  file: EthBridge.sol
  line: 1714
  has: address signer = ECDSA.recover(messageHash, signature);
  says: the voucher signature is recovered with ECDSA
  for:
  - what
  - evidence-1
  - justification
- id: match
  source: '0xd40ffe9bfcc977051029c01f0fd4c93f10ed6413'
  file: EthBridge.sol
  line: 1715
  has: if (signer != CANISTER) revert AddressMismatch(CANISTER, signer);
  says: the recovered address must be CANISTER
  for:
  - what
  - evidence-1
- id: pay
  source: '0xd40ffe9bfcc977051029c01f0fd4c93f10ed6413'
  file: EthBridge.sol
  line: 1723
  has: SafeERC20.safeTransfer(ERC20(token), account, amountToBridge);
  says: bridgeIn pays the account from the pool
  for:
  - what
  - evidence-1
- id: out
  source: '0xd40ffe9bfcc977051029c01f0fd4c93f10ed6413'
  file: EthBridge.sol
  line: 1792
  has: SafeERC20.safeTransferFrom(ERC20(token), _msgSender(), address(this), value);
  says: bridgeOut pulls users' tokens into the pool
  for:
  - whose
  - what
- id: feew
  source: '0xd40ffe9bfcc977051029c01f0fd4c93f10ed6413'
  file: EthBridge.sol
  lines:
  - 1763
  - 1768
  has: SafeERC20.safeTransfer(ERC20(token), feeReceiver, balance);
  says: feeWithdraw moves only the booked fees
  for:
  - evidence-2
  - notes
- id: disc
  source: '0xd40ffe9bfcc977051029c01f0fd4c93f10ed6413'
  file: EthBridge.sol
  line: 1739
  has: SafeERC20.safeTransfer(ERC20(DISCOUNT_TOKEN), _msgSender(), value);
  says: withdrawDiscountToken returns only a caller's own discount-token deposit
  for:
  - notes
- id: cancall
  call: '0xd40ffe9bfcc977051029c01f0fd4c93f10ed6413'
  fn: CANISTER()(address)
  is: '0x0cd939706e49d8efe297cafc365f1d4a6d9622ca'
  says: the canister key at the block
  for:
  - what
  - notes
- id: cannonce
  nonce: '0x0cd939706e49d8efe297cafc365f1d4a6d9622ca'
  is: 0
  says: the canister's address has never sent a transaction
  for:
  - notes
- id: tx1
  tx: '0x16c9a5d30f025f2393d565084d877efe89797ab5ab22a0c7ae8dd690d83fe72c'
  to: '0xd40ffe9bfcc977051029c01f0fd4c93f10ed6413'
  ok: true
  says: a real bridge-in on this address succeeded
  for:
  - notes
- id: bal
  call: '0xdac17f958d2ee523a2206206994597c13d831ec7'
  fn: balanceOf(address)(uint256)
  args:
  - '0xd40ffe9bfcc977051029c01f0fd4c93f10ed6413'
  is: 5842641317
  says: the bridge holds 5,842.64 USDT at the block
  for:
  - what
  - evidence-3
  - justification
  - notes
- id: held-usdc
  call: '0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48'
  fn: balanceOf(address)(uint256)
  args:
  - '0xd40ffe9bfcc977051029c01f0fd4c93f10ed6413'
  is: 326000000
  says: The bridge holds 326 USDC at the block
  for:
  - what
  - notes
- id: held-tap
  call: '0x5e7f6e008c6d9d7ad4c7eb75bd4ce62864cc7454'
  fn: balanceOf(address)(uint256)
  args:
  - '0xd40ffe9bfcc977051029c01f0fd4c93f10ed6413'
  is: 14968000000000000000000
  says: The bridge holds 14,968 TAP at the block
  for:
  - what
  - notes
- id: fees
  call: '0xd40ffe9bfcc977051029c01f0fd4c93f10ed6413'
  fn: bridgeBalance(address)(uint256)
  args:
  - '0xdac17f958d2ee523a2206206994597c13d831ec7'
  is: 2375338357
  says: 2,375.34 of the held USDT are booked fees; the rest is users' bridged tokens
  for:
  - whose
  - notes
- id: no-proxy
  storage: '0xd40ffe9bfcc977051029c01f0fd4c93f10ed6413'
  slot: '0x360894a13ba1a3210667c828492db98dca3e2076cc3735a920a3ca505d382bbc'
  is: 0
  says: the EIP-1967 implementation slot is empty, so the address is not a proxy
  for:
  - justification
  - action
- id: no-upgrade
  selector: '0xd40ffe9bfcc977051029c01f0fd4c93f10ed6413'
  fn: upgradeTo(address)
  absent: true
  says: the code has no upgrade function
  for:
  - justification
  - action
- id: no-upgrade-call
  selector: "0xd40ffe9bfcc977051029c01f0fd4c93f10ed6413"
  fn: "upgradeToAndCall(address,bytes)"
  absent: true
  says: "it has no upgradeToAndCall function"
  for: [justification, notes]
- id: no-owner
  selector: "0xd40ffe9bfcc977051029c01f0fd4c93f10ed6413"
  fn: "owner()"
  absent: true
  says: "it has no owner function"
  for: [justification, notes]
- id: no-delegatecall
  bytecode: "0xd40ffe9bfcc977051029c01f0fd4c93f10ed6413"
  has: "5af4"
  absent: true
  says: "its code never hands a call over to other code (no GAS, DELEGATECALL in it)"
  for: [justification, notes]
sources:
- who: "skylenet:T-01a261e8-8d20-7160-bd8c-beb54c5406ad, Claude"
  date: 2026-12-10
  by: ai-assisted
  verdict: reported
reviews:
- who: "casparschwa:T-01a2617d-053f-7132-a702-957a7ced904a, Claude (Anthropic)"
  date: 2026-12-11
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: bridgeIn pays only when the voucher recovers to the immutable CANISTER; vouchers are single-use; only fees leave otherwise; no proxy or upgrade"
  claims: "c16dc799700dcc1beb5fccba8db222aff8541204c5a571648ca8dae2e6c81baa"
- who: "CPerezz:01a257fe, Claude (Anthropic)"
  date: 2026-12-11
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: bridgeIn (EthBridge.sol:1696-1723) pays from the pool only if ECDSA.recover equals immutable CANISTER (1715); only feeWithdraw (admin, booked fees) and own-deposit withdraw also move funds."
  claims: "66f252564a4b19dc664a80e64f1716cccb78b433122af6171c808b50543f99a4"
- who: "siriusthemaster:reader, Grok"
  date: 2027-01-01
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: Confirmed: every check re-ran ok at block 26,600,000; bridgeIn pays only when the voucher recovers to the immutable CANISTER, only fees leave otherwise, and no proxy, upgrade or owner."
  claims: "decd4a94ba909a5ad05a5bb6f90c47a616d304339a46329fa9e84b1b4ec592ab"
related: []
---

## What happens

bridgeIn pays a voucher only when its ECDSA signature recovers to CANISTER, the key fixed at deployment, so a forged key pays the pool (5,842 USDT, 326 USDC) to any account. It also holds 14,968 TAP of users' discount deposits, which only each depositor can withdraw.

## Evidence

- [bridgeIn](https://etherscan.io/address/0xd40ffe9bfcc977051029c01f0fd4c93f10ed6413#code) recovers the voucher signature with ECDSA and pays only when it recovers to the fixed CANISTER address.
- [feeWithdraw](https://etherscan.io/address/0xd40ffe9bfcc977051029c01f0fd4c93f10ed6413#code) moves only booked fees, so the pool has no other exit than canister-signed vouchers.
- The bridge holds 5,842.64 [USDT](https://etherscan.io/token/0xdac17f958d2ee523a2206206994597c13d831ec7) at the block, of which 2,375.34 are booked fees.

## Reviewer notes

### Mechanism

bridgeIn (EthBridge.sol 1696-1726) hashes (account, value, token, nonce, chainid), refuses a used voucher, recovers the signature with ECDSA.recover (1714) and reverts unless it equals CANISTER (1715), an immutable address set at deployment (1667, 1686), then pays the account from the pool (1723). bridgeOut (1776-1794) pulls users' tokens in. feeWithdraw (1763-1770) moves only bridgeBalance, the booked fees, and withdrawDiscountToken (1730-1741) only a caller's own discount deposit, so no other function sends pooled tokens out. At block 26,600,000 the bridge holds 5,842.64 USDT, of which 2,375.34 are booked fees and the rest users' bridged tokens. The canister key has signed vouchers on chain, so its public key is recoverable from them. The code is immutable: no proxy, no upgrade selector. Every function that sends tokens out: bridgeIn (CANISTER-signed voucher, anyone submits), feeWithdraw (ADMIN_ROLE, only booked fees, to feeReceiver), withdrawDiscountToken (a depositor's own TAP after 180 days); no owner sweep or rescue exists. At the block the bridge also holds 326 USDC and 14,968 TAP (the discount token, users' deposits). Rated CRITICAL (exposure rubric, step 3, under R1, the owner, 2026-12-25): CANISTER is immutable, feeWithdraw pays only booked fees and depositors take back only their discount tokens; the canister signing the pool to a new bridge is an ordinary payout, not a fix.

### Checks

- eth_getCode at block 26,600,000: 15,392 bytes
- EIP-1967, EIP-1822, beacon and ZeppelinOS slots empty; not an EIP-1167 clone
- not a proxy: no DELEGATECALL opcode and no upgradeTo, upgradeToAndCall or upgrade selector
- owner() and admin() at block 26,600,000: no answer
- Sourcify/Blockscout for 0xd40ffe9bfcc977051029c01f0fd4c93f10ed6413: verified, name EthBridge
- value at block 26,600,000: 0.00 ETH + 2 priced tokens = $6,166
- Holds 5,842.64 USDT at block 26,600,000 (2,375.34 booked fees); the value tool prices the holdings at $6,166.
- The canister address has never sent a transaction; its public key is known from its voucher signatures.
- Project left empty: no check names the team.

### History

- 2026-12-10: scaffolded by tools/new_finding.py at block 26600000.
- 2026-12-11: checked for #1638 against verified source; backed immutability with checks and tied the evidence and action to their checks.
- 2026-12-26: #5330: MEDIUM to CRITICAL at step 3 under R1 (the owner, 2026-12-25): the forgeable signers paying the pool out to a new bridge no longer counts as the fix, and nothing else changes the check or moves the pool.
- 2026-12-29: checks added for the ways to change the code and for who can act (#6034).
