---
id: preimageoracle-5f5f6697-fault-proof-blob-opening
format: 2
title: Chain 1679's permissioned fault proofs can be won on a forged blob opening
status: confirmed
severity: MEDIUM
justification: "Calldata is no fix: a stolen batcher key can still post a blob. Only a new fault-proof program ends the path."
category: classical-exposure
pattern: PQ-8
study:
as_of: 2026-12-08
block: 26588000
contract:
  address: "0x5f5f669747b58b77f7c9536539730f4b7b7708e7"
  name: "PreimageOracle"
  project:
  label:
  code: bytecode
  code_url: https://etherscan.io/address/0x5f5f669747b58b77f7c9536539730f4b7b7708e7#code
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
  txs_90d: 0
  last:
impact: funds-loss
action: "Ship a node and fault-proof program that read no blob, and set the new prestate on the games, before KZG can be broken."
evidence_level: bytecode
checks:
- id: loader
  selector: "0x5f5f669747b58b77f7c9536539730f4b7b7708e7"
  fn: loadBlobPreimagePart(uint256,uint256,bytes,bytes,uint256)
  says: "the contract has the function that loads one value of a blob"
  for: [what, evidence-1]
- id: kzg-call
  source: "0x5b9bef4d8c36fb013c70d0a6f455807c6bd5270b"
  file: src/cannon/PreimageOracle.sol
  lines: [291, 307]
  has: "0x0A, // point evaluation precompile address"
  says: "in the source verified for a contract with the same bytecode, a value is accepted only when the point-evaluation precompile accepts it"
  for: [what, evidence-1]
- id: stores-y
  source: "0x5b9bef4d8c36fb013c70d0a6f455807c6bd5270b"
  file: src/cannon/PreimageOracle.sol
  lines: [319, 338]
  has: "mstore(add(ptr, 0x08), _y)"
  says: "in the source verified for a contract with the same bytecode, the claimed value y is what gets stored as the preimage"
  for: [what, evidence-1]
- id: read
  source: "0x5b9bef4d8c36fb013c70d0a6f455807c6bd5270b"
  file: src/cannon/PreimageOracle.sol
  lines: [111, 124]
  has: "dat_ = preimageParts[_key][_offset];"
  says: "in the source verified for a contract with the same bytecode, readPreimage returns the stored value"
  for: [what]
- id: name
  source: "0x5b9bef4d8c36fb013c70d0a6f455807c6bd5270b"
  file: src/cannon/PreimageOracle.sol
  line: 15
  has: "contract PreimageOracle is IPreimageOracle, ISemver {"
  says: "the source verified for a contract with the same bytecode declares the contract PreimageOracle"
  for: [name]
- id: same-code
  call: "0x000000000000000000000000000000000000c0de"
  data: "0x0000000000000000000000005f5f669747b58b77f7c9536539730f4b7b7708e700000000000000000000000000000000000000000000000000000000000005b0000000000000000000000000000000000000000000000000000000000000002000000000000000000000000000000000000000000000000000000000000006b0000000000000000000000000000000000000000000000000000000000000002000000000000000000000000000000000000000000000000000000000000014f300000000000000000000000000000000000000000000000000000000000000200000000000000000000000000000000000000000000000000000000000001dea0000000000000000000000000000000000000000000000000000000000000020"
  override:
    "0x000000000000000000000000000000000000c0de":
      code: "0x600035803b8060006000843c60205b8036111561002b57806020013563ffffffff82353760400161000e565b5060002060005260206000f3"
  is: "0xf225ea99d95a90d68ed159e33ae520d69da497230f3266e5f5e987581b817d3d"
  says: "this oracle's code, its four immutable words zeroed, hashes to this"
  for: [what, evidence-1, name, notes]
- id: same-code-twin
  call: "0x000000000000000000000000000000000000c0de"
  data: "0x0000000000000000000000005b9bef4d8c36fb013c70d0a6f455807c6bd5270b00000000000000000000000000000000000000000000000000000000000005b0000000000000000000000000000000000000000000000000000000000000002000000000000000000000000000000000000000000000000000000000000006b0000000000000000000000000000000000000000000000000000000000000002000000000000000000000000000000000000000000000000000000000000014f300000000000000000000000000000000000000000000000000000000000000200000000000000000000000000000000000000000000000000000000000001dea0000000000000000000000000000000000000000000000000000000000000020"
  override:
    "0x000000000000000000000000000000000000c0de":
      code: "0x600035803b8060006000843c60205b8036111561002b57806020013563ffffffff82353760400161000e565b5060002060005260206000f3"
  is: "0xf225ea99d95a90d68ed159e33ae520d69da497230f3266e5f5e987581b817d3d"
  says: "the verified twin's code, the same four words zeroed, hashes to the same: the same bytecode but for its immutables"
  for: [what, evidence-1, name, notes]
- id: game-vm-1679
  call: "0x8401216d7f32d20644dbf698e9e77105837c4529"
  fn: vm()(address)
  is: "0x5f162b76593ad225d39b46fda80424b4036111cb"
  says: "Chain 1679's permissioned game type runs this VM"
  for: [what, evidence-2]
- id: vm-oracle-1679
  call: "0x5f162b76593ad225d39b46fda80424b4036111cb"
  fn: oracle()(address)
  is: "0x5f5f669747b58b77f7c9536539730f4b7b7708e7"
  says: "that VM's oracle is this contract"
  for: [what, evidence-2]
- id: permissioned-1679
  call: "0x8401216d7f32d20644dbf698e9e77105837c4529"
  fn: proposer()(address)
  is: "0x9efa9f4de191918e9e24c70c55282afd20da8784"
  says: "Chain 1679's game names a proposer: only permissioned actors play it"
  for: [justification, evidence-2]
- id: respected-1679
  call: "0xb28b8325e5241f608d1f98eb15a4a39029fdc0cc"
  fn: respectedGameType()(uint32)
  is: 1
  says: "Chain 1679's portal trusts game type 1, the permissioned game that uses this oracle"
  for: [justification, notes]
- id: in-use-1679
  logs: "0x6c00fba0d59747d22a9a78ee4eb08dd39390c86c"
  topic: "0x5b565efe82411da98814f356d0e7bcb8f0219b8d970307c5afb4a6903a8b2e35"
  from: 26586001
  to: 26588000
  min: 1
  says: "Chain 1679's factory created dispute games in the days before the block"
  for: [justification, notes]
- id: batcher-1679
  call: "0xd13166f5aef377061cb617690a7f64bfc8f4f49e"
  fn: batcherHash()(bytes32)
  is: "0x0000000000000000000000005df930bfa5daa2919d8f2a954a4f346a3b2cf8c2"
  says: "Chain 1679's SystemConfig names its batcher"
  for: [notes, evidence-3]
- id: batch-1679
  tx: "0x2f722adb2d1c7a459f9ca7c7e65ad1bda7c9954fb55163fdd7ba7a5a924ca510"
  to: "0xff00000000000000000000000000000000042069"
  ok: true
  says: "a batch to Chain 1679's inbox shortly before the block, sent by that batcher as a type-3 transaction (linked page)"
  for: [evidence-3, notes]
- id: blob-path
  ref: "https://github.com/ethereum-optimism/optimism/blob/a0c621361db5b5a6dcb60fd8943d485672a076b0/op-node/rollup/derive/blob_data_source.go#L122-L146"
  says: "the rollup node reads every blob its batcher's account sends to the batch inbox, whatever the chain usually posts"
  for: [what, justification, action, notes]
- id: batcher-gate
  ref: "https://github.com/ethereum-optimism/optimism/blob/a0c621361db5b5a6dcb60fd8943d485672a076b0/op-node/rollup/derive/data_source.go#L93-L119"
  says: "a batch counts when the batcher's account signed it, and transaction types newer than blobs are ignored"
  for: [justification, notes]
- id: ecotone-only
  ref: "https://github.com/ethereum-optimism/optimism/blob/a0c621361db5b5a6dcb60fd8943d485672a076b0/op-node/rollup/derive/data_source.go#L70-L78"
  says: "blobs are read from the Ecotone upgrade on; the node has no option to refuse them"
  for: [justification, action, notes]
- id: switch-test
  ref: "https://github.com/ethereum-optimism/optimism/blob/a0c621361db5b5a6dcb60fd8943d485672a076b0/op-e2e/actions/batcher/eip4844_test.go#L130-L201"
  says: "op-node's own test: one batcher key posts calldata, then a blob, and the node derives the chain from both"
  for: [notes]
sources:
- who: "parithosh:01a257ba-645f"
  date: 2026-12-09
  by: ai-assisted
  verdict: reported
reviews:
- who: "CPerezz:01a25132, Claude"
  date: 2026-12-09
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: KZG-gated y storage (lines 291-338) read by chain 1679's respected permissioned game VM; games before the block; batcher posts type-3 blobs (tx at 26,587,988)"
  claims: "acbdc5954582e02c9bcbf9765a7d08b8f1acec373516e164ee3e8a22c8634bce"
- who: "CPerezz:lead-01a252b1, Claude"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: All 18 checks and the header facts re-ran ok at the card's block (ref checks are written records). Keeping honest batches in calldata is not a fix while a stolen poster key can post a blob (the owner, 2026-12-26): the rollup node reads every blob the batcher's account sends after Ecotone, with no option to refuse them, and setBatcherHash stops every batch, so ending the blob path takes a new fault-proof program and prestate set by the chain's administration. No run shows that withdrawals settle with the poster removed. MEDIUM holds by the blob-path rule, and the batch poster's key is named as a guard."
  claims: "50ae3c7b7763e547fd15f75549ef8e07a115a511b50495f812af56a6b0ac8b3f"
related: [preimageoracle-5f5f6697-fault-proof-precompile]
---

## What happens

The fault proofs of OP Stack chain 1679 read L1 blob data from this contract, which stores a value once the KZG precompile accepts its opening. Whoever holds the setup's secret can store a false value for a posted blob. Calldata doesn't end this: a stolen batcher key can still add a blob.

## Evidence

- Lines 251-339 of the [source verified for a contract with the same bytecode](https://etherscan.io/address/0x5b9bef4d8c36fb013c70d0a6f455807c6bd5270b#code) store the claimed value once precompile 0x0a accepts its KZG opening.
- Chain 1679's permissioned game runs a VM that reads this contract ([game](https://etherscan.io/address/0x8401216d7f32d20644dbf698e9e77105837c4529#readContract)).
- Chain 1679's batcher posts its batches as blobs ([a batch before the block](https://etherscan.io/tx/0x2f722adb2d1c7a459f9ca7c7e65ad1bda7c9954fb55163fdd7ba7a5a924ca510)).

## Reviewer notes

### Mechanism

The fault-proof program rebuilds each blob of a batcher transaction from 4,096 field elements, each asked by a type-5
key (commitment and evaluation point). `loadBlobPreimagePart` stores y for that key once precompile 0x0a accepts the
opening (commitment, z, y, proof); nothing else checks y. The VM's step reads the stored value through `readPreimage`,
and the game's last step settles on it. With the ceremony's secret an opening for any y verifies.

Chain 1679: factory 0x6c00...c86c, permissioned game type 1 (also a type 0 implementation on the same VM), portal
0xb28b...c0cc, SystemConfig 0xd131...f49e, batcher 0x5df9...f8c2 to inbox 0xff00...2069 (13,826 type-3 batches in the 90
days to the block, XATU). The VM 0x5f16...11cb is not verified; its `oracle()` names this contract. Guards: a forger who needs a new blob needs the batcher's key, and only the permissioned proposer and challenger play. No setting refuses only blobs: after Ecotone the node reads every blob the batcher's account sends to the inbox; setBatcherHash stops every batch.

### Checks

- Block 26,588,000: each of the 56 DisputeGameFactories that created games in the 90 days to block 26,438,999 (the
study's consumers list), each `gameImpls(t)`, its `vm()` and the VM's `oracle()`. This oracle serves chain 1679 only.
- Batch transaction types from XATU's transaction table; the linked batch is one of them.
- Code: Etherscan shows this source only as a Similar Match of 0x5b9b...270b. The two run the same code but for immutable words (masked hash), so the source checks read the twin.
- Rating: MEDIUM (the lead's ruling, #5409, 2026-12-25): calldata from the honest batcher doesn't stop a blob from its stolen key, and no setting refuses only blobs, so the fix is a new fault-proof program and prestate, set by the chain's administration.
- The chain's team is not named on chain or in verified source, so `contract.project` stays empty; its portal and
L1StandardBridge hold 0 ETH at the block.
- Tested for #5409 on op-node at commit a0c62136: its test TestEIP4844DataAvailabilitySwitch passes (one batcher key posts calldata, then a blob; the node derives both). No chain's own node was run.

### History

- 2026-12-09: filed from issue #418 (uncarded app users of the curve census) by parithosh:01a257ba-645f, a root issue separate from the PQ-22 card on this contract (lead from #417).
- 2026-12-09: second reading: re-read the mechanism, the game/VM/oracle chain, chain 1679's recent batches (type 3)
and dispute-game activity, and its portal/bridge balance; rated LOW at step 2, matching the BOB and OP Mainnet cards.
- 2026-12-09: added the op-node source check backing the action (`build.py` found none).
- 2026-12-26: LOW to MEDIUM for #5409 (the owner, 2026-12-26): posting calldata is not a fix. The batcher's key is named as a guard; a blob after calldata was tested on op-node.
- 2026-12-26: code set to bytecode: a Similar Match is not verified source.
