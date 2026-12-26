---
id: contract-325394a7-7702-own-key-only
format: 2
title: This account's logic stops working if the account moves to real code
status: confirmed
severity: INFORMATIONAL
justification: Breaks only if this account takes this logic as real code; its holder can keep the EIP-7702 delegation
  instead.
category: migration-notice
pattern: PQ-20
study: eip-8151-impact
as_of: 2026-11-18
block: 26438999
contract:
  address: '0x325394a7c5d8dcd2f3c95f1a4c43588033c67aa5'
  code: bytecode
  code_url: https://etherscan.io/address/0x325394a7c5d8dcd2f3c95f1a4c43588033c67aa5#code
  copies: 1
value:
  usd: 0
  basis: held
activity: {}
impact: liveness
action: Keep the EIP-7702 delegation, or move to account logic with another key, before this account takes real
  code.
evidence_level: executed
checks:
- id: deleg
  code: '0x325394a7c5d8dcd2f3c95f1a4c43588033c67aa5'
  is: delegation
  target: '0xb8a63f07d599f67c41440246f401bc6adbefcad7'
  says: the account's code is an EIP-7702 delegation to the unverified logic at 0xb8a63f07
  for:
  - evidence-2
  - justification
  - what
- id: self-eq
  bytecode: '0xb8a63f07d599f67c41440246f401bc6adbefcad7'
  has: 6001600160a01b038116301461011857604051638baa579f
  says: the logic compares the recovered address with the account's own address and reverts InvalidSignature otherwise
  for:
  - action
  - evidence-1
  - justification
  - what
- id: prefix
  bytecode: '0xb8a63f07d599f67c41440246f401bc6adbefcad7'
  has: 7f19457468657265756d205369676e6564204d6573736167653a0a3332
  says: the logic recovers an Ethereum signed message
  for:
  - notes
- id: one-fn
  bytecode: '0xb8a63f07d599f67c41440246f401bc6adbefcad7'
  has: 5f3560e01c8063da0980c714
  says: the logic's dispatcher matches one selector, 0xda0980c7, the signed call entry
  for:
  - what
- id: no1271
  selector: '0xb8a63f07d599f67c41440246f401bc6adbefcad7'
  fn: isValidSignature(bytes32,bytes)
  absent: true
  says: the logic has no ERC-1271 isValidSignature
  for:
  - what
- id: own-key
  call: '0xee482e959b1d8c33327763cf8bc0f576486b3168'
  data: '0xda0980c7000000000000000000000000000000000000000000000000000000000000dead0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000008000000000000000000000000000000000000000000000000000000000000000a000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000041d089c14eb457a1576aca5fa1f475e32ad862b70da30edc8041a23b2a89f673e47eb13ef9d988e641c55e4751a7a02472e56bee5eee4864243a581e5a27cfb6ae1c00000000000000000000000000000000000000000000000000000000000000'
  override:
    '0xee482e959b1d8c33327763cf8bc0f576486b3168':
      code: '0xef0100b8a63f07d599f67c41440246f401bc6adbefcad7'
  is: 0x
  says: with this logic delegated at a stand-in account, a call signed by that account's own key runs
  for:
  - action
  - evidence-1
  - what
- id: other-key
  call: '0xee482e959b1d8c33327763cf8bc0f576486b3168'
  data: '0xda0980c7000000000000000000000000000000000000000000000000000000000000dead0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000008000000000000000000000000000000000000000000000000000000000000000a0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000417f0054471e7b7974752845658d6ed699bdde308eef2a95628f6693fd44a0e1477b93a4f3f02e198a8b37421db64b0af40f2357e1859ab18619bad9ce58471bfc1c00000000000000000000000000000000000000000000000000000000000000'
  override:
    '0xee482e959b1d8c33327763cf8bc0f576486b3168':
      code: '0xef0100b8a63f07d599f67c41440246f401bc6adbefcad7'
  reverts_with: '0x8baa579f'
  says: the same call signed by another key reverts with InvalidSignature
  for:
  - action
  - evidence-1
  - what
- id: standin
  code: '0xee482e959b1d8c33327763cf8bc0f576486b3168'
  is: empty
  says: the stand-in account of these runs has no code at the block; its key is a throwaway
  for:
  - evidence-1
- id: bal
  call: '0xca11bde05977b3631167028862be2a173976ca11'
  fn: getEthBalance(address)(uint256)
  args:
  - '0x325394a7c5d8dcd2f3c95f1a4c43588033c67aa5'
  is: 0
  says: the account holds no ETH
  for:
  - evidence-2
- id: eip
  ref: https://github.com/ethereum/EIPs/blob/8194528a2ee9a4893a398a5871c470ab0ac3b09a/EIPS/eip-8151.md
  says: ecrecover returns nothing for an account with real code; an EIP-7702 delegation still recovers
  for:
  - action
  - justification
  - what
- id: eip3607
  ref: https://github.com/ethereum/EIPs/blob/3e56771ce1ee7ebfcbe1dac119a6b71da89c46b6/EIPS/eip-3607.md
  says: an account with real code cannot send transactions
  for:
  - what
sources:
- study: eip-8151-impact
  who: Claude (families read, judged from bytecode or placed by measured rules)
  date: 2026-11-19
  by: ai-assisted
  verdict: reported
  rating: LOW
  pattern: PQ-20
reviews:
- who: r-325394a7, the row's refuter
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: agree, no objection
- who: reader-140, the reader who settled the row
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  rating: INFORMATIONAL
  note: 'kept: Kept as PQ-20, INFORMATIONAL, on the one account that delegates to 0xb8a63f07 at the block (XATU''s
    code diffs: no other). The unverified logic has one function, which makes a call only when the signature recovers
    the account itself; run at a stand-in account, its own key passes and another key is refused. No stored key,
    no ERC-1271 path, no transient-storage write, so it can''t vouch. The account holds no ETH and no priced token,
    and the only token it ever received has left: liveness. Refuter agreed; no corrections.'
- who: "reader-140, Claude"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: one selector (0xda0980c7) runs a call only when the recovered signer is ADDRESS; own key runs and another key reverts at a stand-in; no 1271, no stored key; account holds 0 ETH"
  claims: "fc4a80a5d2a8ee8052c8c1b3a4ff648d5e3a1be1ef7fc873a8311cde3a251a1a"
related: []
---

## What happens

This account runs unverified logic through an EIP-7702 delegation, which keeps working. Its one function makes a call only on a signature that recovers the account itself. As real code the account could neither sign for that function nor send transactions.

## Evidence

- [The logic](https://etherscan.io/address/0xb8a63f07d599f67c41440246f401bc6adbefcad7#code) runs a call only when the signature recovers the account; a test with another key is refused.
- [The account](https://etherscan.io/address/0x325394a7c5d8dcd2f3c95f1a4c43588033c67aa5) delegates to this logic and holds no ETH.

## Reviewer notes

### Mechanism

The account's code is the EIP-7702 indicator to 0xb8a63f07 (unverified, 1,283 bytes, read by disassembly). Its only selector, 0xda0980c7, takes (address to, uint256 value, bytes data, bytes signature), hashes to, value, data and the chain id packed, applies the Ethereum signed-message prefix, recovers the signer with the precompile (all gas forwarded), and reverts InvalidSignature (0x8baa579f) unless the signer is address(this); it then calls to with value and data. Empty calldata is accepted (receive). There is no stored key, no ERC-1271 answer and no caller branch. As a delegation EIP-8151 still recovers the account; as real code ecrecover returns nothing for it and EIP-3607 stops it sending, so the logic could no longer act. The amended text's vouch does not help: this logic never writes it.

### Checks

- Header facts: this address alone, at block 26,438,999; one account delegates to this logic.
- Ruled out: an ERC-1271 or caller path beside the signature: the logic has one selector and no isValidSignature.
- Ruled out: a fixed gas amount: the recovery STATICCALL forwards all gas, so nothing breaks with nobody migrating.
- Ruled out: other accounts on this delegate: the reader reports, from code diffs to the block, that this is the only one.
- Ruled out: funds-locked: the account holds no ETH and none of the priced tokens (scaffold read); unpriced tokens were not listed.

### History

- 2026-11-19: reported by study eip-8151-impact.
- 2026-12-26: reviewed again and rewritten from checks that were re-run.
