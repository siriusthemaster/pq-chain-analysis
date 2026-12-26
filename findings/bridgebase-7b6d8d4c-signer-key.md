---
id: bridgebase-7b6d8d4c-signer-key
format: 2
title: "CELA bridge pays withdrawals on its admin's fixed ECDSA key"
status: confirmed
severity: CRITICAL
justification: "One forged key takes the CELA held; nothing can replace that key, and users get out only on its signature."
category: quantum-exposure
pattern: PQ-4
study:
as_of: 2026-12-24
block: 26700000
contract:
  address: "0x7b6d8d4c9ccb2417b66184a03239447c80b28871"
  name: "BridgeBase"
  project:
  label:
  code: verified
  code_url: https://etherscan.io/address/0x7b6d8d4c9ccb2417b66184a03239447c80b28871#code
  proxy_of:
  copies: 1
  family:
  upgradeable: "no"
  admin: "0x991ada7a6805ea714fbdac1ef24d4c54e9e2e155"
value:
  usd: 0
  whose: users
  basis: held
activity:
  txs_90d:
  last:
impact: funds-loss
action: "Move to a bridge with a post-quantum check; until then, sign the tokens out to the users they belong to."
evidence_level: source
checks:
- id: "ecdsa"
  source: "0x7b6d8d4c9ccb2417b66184a03239447c80b28871"
  file: "BridgeBase.sol"
  line: 121
  has: "require(admin == ecrecover(keccak256(abi.encodePacked(\"\\x19Ethereum Signed Message:\\n32\", hash)), sign.v, sign.r, sign.s), \"Owner sign verification failed\");"
  says: "withdraw requires the ECDSA-recovered signer to equal the admin"
  for:
  - evidence-1
  - what
- id: "hash"
  source: "0x7b6d8d4c9ccb2417b66184a03239447c80b28871"
  file: "BridgeBase.sol"
  line: 120
  has: "bytes32 hash = keccak256(abi.encodePacked(txId,to,amount));"
  says: "the signed hash binds the transaction id, recipient and amount"
  for:
  - evidence-1
- id: "ctor"
  source: "0x7b6d8d4c9ccb2417b66184a03239447c80b28871"
  file: "BridgeBase.sol"
  lines: [114, 117]
  has: "admin = msg.sender;"
  says: "the constructor sets admin to the deployer"
  for:
  - evidence-1
  - evidence-2
  - what
- id: "payout"
  source: "0x7b6d8d4c9ccb2417b66184a03239447c80b28871"
  file: "BridgeBase.sol"
  lines: [132, 137]
  has: "token.transfer(msg.sender, amount);"
  says: "withdraw pays the caller the amount after the signature check"
  for:
  - evidence-1
  - what
- id: "admin"
  call: "0x7b6d8d4c9ccb2417b66184a03239447c80b28871"
  fn: "admin()(address)"
  is: "0x991ada7a6805ea714fbdac1ef24d4c54e9e2e155"
  says: "admin() returns 0x991ada7a6805ea714fbdac1ef24d4c54e9e2e155 at the block"
  for:
  - evidence-2
  - justification
  - action
- id: "no-setter"
  selector: "0x7b6d8d4c9ccb2417b66184a03239447c80b28871"
  fn: "setAdmin(address)"
  absent: true
  says: "the code has no setAdmin function"
  for:
  - evidence-2
- id: "balance"
  call: "0x502fcb8ea75fcf9aa192b7fa0209e8462f85b04a"
  fn: "balanceOf(address)(uint256)"
  args: ["0x7b6d8d4c9ccb2417b66184a03239447c80b28871"]
  is: "89999998998000000000000"
  says: "it holds 899,999,989.98 CeledonCoin at the block"
  for:
  - what
  - justification
  - action
  - whose
- id: "no-upgrade"
  selector: "0x7b6d8d4c9ccb2417b66184a03239447c80b28871"
  fn: "upgradeTo(address)"
  absent: true
  says: "the code has no upgradeTo function"
  for:
  - justification
  - action
- id: "admin-signed"
  nonce: "0x991ada7a6805ea714fbdac1ef24d4c54e9e2e155"
  min: 17
  says: "the admin account has sent 17 transactions, so its public key is on chain"
  for:
  - notes
- id: "no-own-exit"
  source: "0x7b6d8d4c9ccb2417b66184a03239447c80b28871"
  file: "BridgeBase.sol"
  lines: [132, 136]
  has: "verifySign(txID, msg.sender, amount, sign);"
  says: "every withdrawal, the admin's own included, first needs that signature"
  for: [what, evidence-2, justification, notes]
sources:
- who: "parithosh:01a25a43-beea, Claude"
  date: 2026-12-24
  by: ai-assisted
  verdict: reported
reviews:
- who: "skylenet:T-01a2aa5f-6fa3-74cf-a037-3964981392cc, Anthropic Claude"
  date: 2026-12-25
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: verifySign (line 121) requires ecrecover to equal the admin, set only in the constructor; no setter or upgrade selector; holds 899,999,989.98 CELA (14 decimals)"
  claims: "e2d7d2cfc982b4f34b0006b177383038ef6ab576801ff886ed3960f59672319d"
- who: "skylenet:T-01a2aa5f-6fa3-74cf-a037-3964981392cc, Anthropic Claude"
  date: 2026-12-25
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: verifySign (line 121) requires ecrecover to equal the admin, set only in the constructor; no setter or upgrade selector; holds 899,999,989.98 CELA (14 decimals)"
  claims: "fb96eaceb0a8597a92069e0975e163ac0777b21fe470eaf3d0e55060fd5dbff3"
- who: "siriusthemaster:reader-5474, Grok"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: All 10 checks re-ran ok at block 26700000: immutable constructor admin ECDSA key via ecrecover in withdraw, no setter/pause/upgrade/own-exit, live CELA bridge."
  claims: "b83f25a7758ad128892dce6240c60b2d3ca82f9d6547ae141b1466a02b0a01d1"
related:
- bridgebase-7b6d8d4c-fixed-signer
---

## What happens

This bridge pays CELA to whoever brings the admin's signature, checked with ECDSA. The admin key is set once and nothing can replace it. A quantum attacker who derives it can take all the CELA the contract holds. Users have no other way to get theirs out.

## Evidence

- [The verified source](https://etherscan.io/address/0x7b6d8d4c9ccb2417b66184a03239447c80b28871#code) checks each withdrawal with ecrecover against the admin, set once in the constructor, and pays the caller.
- [The admin account](https://etherscan.io/address/0x991ada7a6805ea714fbdac1ef24d4c54e9e2e155) is one key, set in the constructor, and [nothing replaces it](https://etherscan.io/address/0x7b6d8d4c9ccb2417b66184a03239447c80b28871#code).

## Reviewer notes

### Mechanism

verifySign (lines 119-122) hashes (txId, to, amount), prefixes the EIP-191 personal-sign prefix, recovers the signer with ecrecover and requires it to equal the stored admin. withdraw (lines 132-137) pays the caller after the check and has no pause or other guard, so the path is live. The admin account has sent transactions, so its public key is known. Rated CRITICAL (exposure rubric, R1, the owner, 2026-12-25): the contract has five functions, of which only deposit and withdraw change anything; there is no owner function, setter, pause or upgrade. A withdrawal of everything that the admin signs is an ordinary payout and not a fix.

### Checks

- eth_getCode at block 26,700,000: 1,840 bytes
- EIP-1967, EIP-1822, beacon and ZeppelinOS slots empty; not an EIP-1167 clone
- not a proxy: no DELEGATECALL opcode and no upgradeTo, upgradeToAndCall or upgrade selector
- admin() at block 26,700,000: 0x991ada7a6805ea714fbdac1ef24d4c54e9e2e155
- Sourcify for 0x7b6d8d4c9ccb2417b66184a03239447c80b28871: verified, name BridgeBase
- value at block 26,700,000: 0.00 ETH + 0 priced tokens = $0
- Ruled out: a way to pass the check without the key: each path above compares the recovered address.
- Run on a fork at block 26,700,000: a withdrawal without the admin's signature was refused, also from the admin; with a test key as admin, one signed withdrawal took everything but the last unit, which withdraw always keeps.

### History

- 2026-12-24: scaffolded by tools/new_finding.py at block 26700000.
- 2026-12-24: confirmed by a second reader; the admin's transactions read and the unguarded withdraw noted.
- 2026-12-26: re-rated MEDIUM to CRITICAL for #5330 (R1, the owner, 2026-12-25; step 2: no fix can be counted on, and users can't leave without the forgeable parts).
