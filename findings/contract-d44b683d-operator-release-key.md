---
id: contract-d44b683d-operator-release-key
format: 2
title: One renounced-owner custody contract pays out on a single ECDSA key
status: confirmed
severity: CRITICAL
justification: One key releases custody up to its cap; the owner renounced, so no path ever replaces that key.
category: quantum-exposure
pattern: PQ-4
study:
as_of: 2026-12-09
block: 26590000
contract:
  address: "0xd44b683d391c1141a317886a12043887e9dcadb1"
  name: "CappedFixedPushBridgeVaultKv2"
  project:
  label:
  code: verified
  code_url: https://etherscan.io/address/0xd44b683d391c1141a317886a12043887e9dcadb1#code
  proxy_of:
  copies: 1
  family:
  upgradeable: "no"
  admin:
value:
  usd: 0
  whose: users
  basis: held
activity:
  txs_90d:
  last:
impact: funds-loss
action: No fix is possible without a redeploy; move custody off before funds return and tell users to migrate.
evidence_level: source
checks:
- id: lock-value
  tx: "0x4709688d79f253c22ff40c3c3a8024de995d3c81f40894bb8d7bfc3b9ac1a9d6"
  ok: true
  says: a lock() transaction put 0.0001 WETH into custody
  for:
  - what
- id: release-call
  tx: "0x49184dafae76c1816a4e8c81b853e7ad6fe05fea28a913c2f00dd87430779093"
  ok: true
  says: the releaser address paid out 0.0001 WETH from custody by calling release
  for:
  - what
  - evidence-1
- id: releaser
  call: "0xd44b683d391c1141a317886a12043887e9dcadb1"
  fn: releaser()(address)
  is: "0x4f6cec40967ec4c6549d0430115d66844b9b3073"
  says: only this address can call release
  for:
  - what
  - justification
- id: releaser-eoa
  code: "0x4f6cec40967ec4c6549d0430115d66844b9b3073"
  is: empty
  says: the releaser is a key, not a contract
  for:
  - justification
- id: releaser-nonce
  nonce: "0x4f6cec40967ec4c6549d0430115d66844b9b3073"
  min: 1
  says: the releaser key has sent a transaction (the release call above), so its public key is on chain
  for:
  - justification
  - evidence-2
- id: owner-renounced
  call: "0xd44b683d391c1141a317886a12043887e9dcadb1"
  fn: owner()(address)
  is: "0x0000000000000000000000000000000000000000"
  says: ownership was renounced; nothing can call setReleaser again
  for:
  - justification
  - action
- id: renounce-tx
  tx: "0xc0f45ef1706b515237c7d6b470c0fb2e1b3dfa0fb22eb38d7ae9f769f5c439b8"
  ok: true
  says: the renounceOwnership transaction succeeded
  for:
  - justification
- id: not-proxy
  code: "0xd44b683d391c1141a317886a12043887e9dcadb1"
  is: contract
  bytes: 10525
  says: the address holds its own logic, not a thin proxy
  for:
  - justification
- id: cap
  call: "0xd44b683d391c1141a317886a12043887e9dcadb1"
  fn: cap()(uint256)
  is: 1000000000000000000
  says: custody can hold up to 1 WETH
  for:
  - what
  - action
- id: reserves
  call: "0xd44b683d391c1141a317886a12043887e9dcadb1"
  fn: reserves()(uint256)
  is: 0
  says: custody holds nothing at the block; lock() remains callable and can refill it up to the cap
  for:
  - what
- id: pushbridge
  bytecode: "0xd44b683d391c1141a317886a12043887e9dcadb1"
  has: 507573684272696467653a637573746f64793a7631
  says: the code embeds the string PushBridge:custody:v1, a project marker
  for:
  - notes
- id: release-gate
  source: "0xd44b683d391c1141a317886a12043887e9dcadb1"
  file: src/CappedPushBridgeVault.sol
  line: 492
  has: "if (releaser == address(0) || msg.sender != releaser) revert NotReleaser();"
  says: release takes only the releaser
  for: [what, evidence-1, notes]
- id: relay-gate
  source: "0xd44b683d391c1141a317886a12043887e9dcadb1"
  file: src/CappedPushBridgeVault.sol
  line: 510
  has: "if (SignedRelease.signer(block.chainid, address(this), signed, to, amount, requestId) != authorized) {"
  says: relayRelease takes a release the releaser signed, from any caller
  for: [what, evidence-1, justification, notes]
- id: relay-recover
  source: "0xd44b683d391c1141a317886a12043887e9dcadb1"
  file: src/SignedRelease.sol
  line: 120
  has: "return ecrecover(digest, 27 + signed.yParity, signed.r, signed.s);"
  says: that signature is checked with ecrecover
  for: [what, evidence-1, notes]
- id: pay
  source: "0xd44b683d391c1141a317886a12043887e9dcadb1"
  file: src/CappedPushBridgeVault.sol
  line: 534
  has: "token.safeTransfer(to, amount);"
  says: both ways pay the vault's token to the named account
  for: [what, evidence-1, notes]
- id: set-once
  source: "0xd44b683d391c1141a317886a12043887e9dcadb1"
  file: src/CappedPushBridgeVault.sol
  line: 200
  has: "if (releaser != address(0)) revert ReleaserAlreadySet();"
  says: a releaser can be set only once
  for: [what, evidence-2, justification, action]
- id: raise-only
  source: "0xd44b683d391c1141a317886a12043887e9dcadb1"
  file: src/VaultCap.sol
  line: 62
  has: "if (newCap <= previous) revert CapNotRaised(previous);"
  says: the cap can only be raised
  for: [notes]
- id: token
  call: "0xd44b683d391c1141a317886a12043887e9dcadb1"
  fn: token()(address)
  is: "0xc02aaa39b223fe8d0a0e5c4f27ead9083c756cc2"
  says: the vault holds WETH
  for: [what, evidence-1, notes]
- id: cap-admin
  call: "0xd44b683d391c1141a317886a12043887e9dcadb1"
  fn: capAdmin()(address)
  is: "0x491ae4a7be91bb6b84232bac79a9cd5ab017e715"
  says: one account can raise the cap
  for: [notes]
sources:
- who: "CPerezz:01a257fe, Claude"
  date: 2026-12-09
  by: ai-assisted
  verdict: reported
reviews:
- who: "parithosh:01a25b38-79e8, Zhipu (GLM)"
  date: 2026-12-09
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: releaser, owner-renounced and cap checks show a renounced-owner custody box paying on one already-signed ECDSA key; every claim is check-backed and no other finding covers the address."
  claims: "05f9dee7f0dcff931db0c147ff640e03bcf5daedc1d8e134d93d8ce4a96c0e3f"
- who: "skylenet:T-01a26bac-af94-7449-be75-3f3557f17c7c, Z.ai GLM"
  date: 2026-12-12
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: the fixed releaser's key is on chain (its release transaction), ownership is renounced so nothing replaces it, and lock() stays open to refill custody"
  claims: "54447e1ef0cb705fb926199cfc701014e56e4d9a814a7cfb03a975346d4b3d4b"
- who: "CPerezz:census-01a28342-StampD, Claude"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: release/relayRelease pay only for the EOA releaser (nonce>=1, key exposed); setReleaser once-only, owner renounced; 0.0001 WETH lock and release amounts match the receipts; cap 1 WETH."
  claims: "eee6eaa06064ed5b77ee8391ecfc9c5dc3637d915b421fcffdc4af2ee74da2b8"
related:
- contract-96c9e763-operator-release-key
---

## What happens

This bridge vault holds WETH that users lock and pays it out on one ECDSA key's word, by its call or by a release it signed that anyone submits. Nobody can replace that key, and it has signed a transaction. A quantum attacker can recover it and take whatever is locked, up to the 1 WETH cap.

## Evidence

- [A `lock` call](https://etherscan.io/tx/0x4709688d79f253c22ff40c3c3a8024de995d3c81f40894bb8d7bfc3b9ac1a9d6) locked 0.0001 WETH; [a `release` call](https://etherscan.io/tx/0x49184dafae76c1816a4e8c81b853e7ad6fe05fea28a913c2f00dd87430779093) from the releaser paid it out.
- [The releaser](https://etherscan.io/address/0x4f6cec40967ec4c6549d0430115d66844b9b3073) is a plain key that has signed a transaction; [ownership is renounced](https://etherscan.io/address/0xd44b683d391c1141a317886a12043887e9dcadb1#readContract) so no admin can ever set a different one.

## Reviewer notes

### Mechanism

Read from the verified source. release (CappedPushBridgeVault.sol 491) requires msg.sender to be the releaser. relayRelease (503) takes a signed release from anyone and requires SignedRelease.signer, an ecrecover over a type-2 transaction hash (SignedRelease.sol 120), to give the releaser. Both reach _release (518), which refuses a used request id and an amount above the reserves, then sends WETH. setReleaser (199) reverts once a releaser is set and is onlyOwner; the owner is zero. lock (217) and lockOrder (244) stay open. The only other role, capAdmin 0x491ae4a7, can raise the cap or hand its role on; it cannot lower the cap, move funds or change the releaser. Nothing pauses the vault, and depositors have no exit without the releaser. 0x96c9e763 is a byte-identical second copy.

### Checks

- Header facts at block 26,590,000.
- Ruled out: the contract is not a proxy (EIP-1967 implementation slot is zero) and exposes no `upgradeTo`/`upgradeToAndCall` selector.

### History

- 2026-12-09: reported by CPerezz:01a257fe. Created at block 26,576,885, deployed after the study's snapshot (task #465); scaffolded at block 26,590,000.
- 2026-12-09: added a bytecode check for the `PushBridge:custody:v1` string; who runs the custody and what it is for stay unknown, which does not gate confirmation (lead ruling, task #209).
- 2026-12-09: confirmed for #670 by a reader other than the finder (parithosh:01a25b38-79e8, Zhipu (GLM)).
- 2026-12-26: corrected with its copy 0x96c9e763 (#5441): it holds WETH, not ETH; the lock call moved 0.0001 WETH; and a release the key signed passes from any caller.
