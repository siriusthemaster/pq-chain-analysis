---
id: preimageoracle-086028bf-fault-proof-blob-opening
format: 2
title: Chain 2436000's fault proofs accept KZG-checked blob values if blobs are used
status: confirmed
severity: MEDIUM
justification: "The batcher posts no blob, but its stolen key can, and the chain reads it; only a new fault-proof program ends that."
category: classical-exposure
pattern: PQ-8
study:
as_of: 2026-12-08
block: 26588000
contract:
  address: "0x086028bfcd378019b2c23dd37678dafa5bc7b476"
  name: "PreimageOracle"
  project:
  label:
  code: bytecode
  code_url: https://etherscan.io/address/0x086028bfcd378019b2c23dd37678dafa5bc7b476#code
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
action: "Ship a node and fault-proof program that read no blob, and set the new prestate on the games, before KZG can be broken."
evidence_level: bytecode
checks:
- id: loader
  selector: "0x086028bfcd378019b2c23dd37678dafa5bc7b476"
  fn: loadBlobPreimagePart(uint256,uint256,bytes,bytes,uint256)
  says: "the contract has the function that loads one value of a blob"
  for: [what, evidence-1]
- id: kzg-call
  source: "0x1e1d73536a081ef2f355d29794547a9770aeb1e0"
  file: src/cannon/PreimageOracle.sol
  lines: [346, 362]
  has: "0x0A, // point evaluation precompile address"
  says: "in the source verified for a contract with the same bytecode, a value is accepted only when the point-evaluation precompile accepts it"
  for: [what, evidence-1]
- id: stores-y
  source: "0x1e1d73536a081ef2f355d29794547a9770aeb1e0"
  file: src/cannon/PreimageOracle.sol
  lines: [374, 393]
  has: "mstore(add(ptr, 0x08), _y)"
  says: "in the source verified for a contract with the same bytecode, the claimed value y is what gets stored as the preimage"
  for: [what, evidence-1]
- id: read
  source: "0x1e1d73536a081ef2f355d29794547a9770aeb1e0"
  file: src/cannon/PreimageOracle.sol
  lines: [134, 147]
  has: "dat_ = preimageParts[_key][_offset];"
  says: "in the source verified for a contract with the same bytecode, readPreimage returns the stored value"
  for: [what]
- id: name
  source: "0x1e1d73536a081ef2f355d29794547a9770aeb1e0"
  file: src/cannon/PreimageOracle.sol
  line: 34
  has: "contract PreimageOracle is ISemver {"
  says: "the source verified for a contract with the same bytecode declares the contract PreimageOracle"
  for: [name]
- id: same-code
  call: "0x000000000000000000000000000000000000c0de"
  data: "0x000000000000000000000000086028bfcd378019b2c23dd37678dafa5bc7b47600000000000000000000000000000000000000000000000000000000000006b0000000000000000000000000000000000000000000000000000000000000002000000000000000000000000000000000000000000000000000000000000014f30000000000000000000000000000000000000000000000000000000000000020"
  override:
    "0x000000000000000000000000000000000000c0de":
      code: "0x600035803b8060006000843c60205b8036111561002b57806020013563ffffffff82353760400161000e565b5060002060005260206000f3"
  is: "0x9d7ee62939d67db8c053aa1359978fe2a53ecf6c4d5aa7bd49999e39af50133c"
  says: "this oracle's code, its two immutable words (bytes 1712 and 5363) zeroed, hashes to this"
  for: [what, evidence-1, name, notes]
- id: same-code-twin
  call: "0x000000000000000000000000000000000000c0de"
  data: "0x0000000000000000000000001e1d73536a081ef2f355d29794547a9770aeb1e000000000000000000000000000000000000000000000000000000000000006b0000000000000000000000000000000000000000000000000000000000000002000000000000000000000000000000000000000000000000000000000000014f30000000000000000000000000000000000000000000000000000000000000020"
  override:
    "0x000000000000000000000000000000000000c0de":
      code: "0x600035803b8060006000843c60205b8036111561002b57806020013563ffffffff82353760400161000e565b5060002060005260206000f3"
  is: "0x9d7ee62939d67db8c053aa1359978fe2a53ecf6c4d5aa7bd49999e39af50133c"
  says: "the verified twin's code, the same two words zeroed, hashes to the same: the same bytecode but for its immutables"
  for: [what, evidence-1, name, notes]
- id: game-vm
  call: "0x91fa607ed7aa03e8ca8d5784230fa1776c4b57af"
  fn: vm()(address)
  is: "0xc493a5895f1b62c341993f7370febc390035e69f"
  says: "Chain 2436000's permissioned game runs this VM"
  for: [what, evidence-2]
- id: vm-oracle
  call: "0xc493a5895f1b62c341993f7370febc390035e69f"
  fn: oracle()(address)
  is: "0x086028bfcd378019b2c23dd37678dafa5bc7b476"
  says: "that VM's oracle is this contract"
  for: [what, evidence-2]
- id: permissioned
  call: "0x91fa607ed7aa03e8ca8d5784230fa1776c4b57af"
  fn: proposer()(address)
  is: "0x9e67a447a1f8836112a4d13b1e1231858d3fee74"
  says: "Chain 2436000's game names a proposer: only permissioned actors play it"
  for: [justification, evidence-2]
- id: respected
  call: "0x953e23de90b2b6bfb585d2d73bae5aac42da942c"
  fn: respectedGameType()(uint32)
  is: 1
  says: "Chain 2436000's AnchorStateRegistry trusts game type 1, the permissioned game that uses this oracle"
  for: [justification, notes]
- id: in-use
  logs: "0xee36de948d4bdd8085424ccb5be071d87b133caa"
  topic: "0x5b565efe82411da98814f356d0e7bcb8f0219b8d970307c5afb4a6903a8b2e35"
  from: 26358000
  to: 26359999
  min: 1
  says: "the factory created its newest game at block 26,359,598, inside this window"
  for: [justification, notes]
- id: batcher
  call: "0x01f58d674d93e44c12ff2d6edfe1ab499b428501"
  fn: batcherHash()(bytes32)
  is: "0x0000000000000000000000005386892751d427165803b7276ca91dfad472a2d0"
  says: "Chain 2436000's SystemConfig names its batcher"
  for: [evidence-3, notes]
- id: batch
  tx: "0x9c2ef6ddfe374fd502ba79e7a2232f4e10993845ba6e8002aa40b556410cd6b0"
  to: "0x00c390e988067c9ed8eeb4fcf00be7cc448b3a54"
  ok: true
  says: "a batch to Chain 2436000's inbox, sent by that batcher as a type-2 transaction (linked page)"
  for: [evidence-3, justification, action]
- id: no-blob-90d
  call: "0x01f58d674d93e44c12ff2d6edfe1ab499b428501"
  fn: batcherHash()(bytes32)
  is: "0x0000000000000000000000005386892751d427165803b7276ca91dfad472a2d0"
  says: "the same batcher is still the one named at the block, with no batch sent since block 26,358,046"
  for: [notes]
- id: game-unresolved
  call: "0x91fa607ed7aa03e8ca8d5784230fa1776c4b57af"
  fn: status()(uint8)
  is: 0
  says: "the chain's newest game, created block 26,359,598, is still unresolved at the block (30-minute clocks, over a month later)"
  for: [notes]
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
- id: ecotone
  call: "0x01f58d674d93e44c12ff2d6edfe1ab499b428501"
  fn: "scalar()(uint256)"
  is: 452312848583266388373324160190187140051835877600158453279134631875638723928
  says: "the chain's fee settings use the Ecotone format (first byte 1)"
  for: [notes]
- id: owner
  call: "0x01f58d674d93e44c12ff2d6edfe1ab499b428501"
  fn: owner()(address)
  is: "0x37e0881822cb9e448524b6eb269d910126873432"
  says: "one account owns the SystemConfig"
  for: [notes]
- id: owner-key
  code: "0x37e0881822cb9e448524b6eb269d910126873432"
  is: empty
  says: "that owner is an account key"
  for: [notes]
- id: remove-batcher
  call: "0x01f58d674d93e44c12ff2d6edfe1ab499b428501"
  data: "0xc9b26f610000000000000000000000000000000000000000000000000000000000000000"
  from: "0x37e0881822cb9e448524b6eb269d910126873432"
  is: "0x"
  says: "the owner can set the batcher to zero, which stops every batch"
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
  note: "tools/verify_card.py, another model, from --prepare: loadBlobPreimagePart stores y after precompile 0x0a (lines 346-393); respected permissioned game's VM names this oracle; batcher posted calldata"
  claims: "85a20a4b999e129765fbd9ef06f99c1d4470d3c7e61d75ba2fda3a29610efd27"
- who: "CPerezz:lead-01a252b1, Claude"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: All 24 checks and the header facts re-ran ok at the card's block, contract.code included: Etherscan shows only a Similar Match of 0x1e1d7353, so bytecode is right, and the same-code checks show the twin runs the same code but for two immutable words. Keeping honest batches in calldata is not a fix while the batcher's stolen key can post a blob (the owner, 2026-12-26): the node reads every blob the batcher's account sends after Ecotone, setBatcherHash stops every batch, and none of the chain's games is resolved, so no run shows withdrawals settle with the batcher removed. MEDIUM holds by the blob-path rule."
  claims: "f38dc31a07170df9e7675499df4c5572aafa4dc5eb7f647770048714b6a38b46"
related: [preimageoracle-086028bf-fault-proof-precompile]
---

## What happens

The fault proofs of OP Stack chain 2436000 read L1 blob data from this contract, which stores a value once the KZG precompile accepts its opening. Its idle batcher posted only calldata, but its stolen key can add a blob, and the setup's secret can then store a false value for it.

## Evidence

- Lines 306-393 of the [source verified for a contract with the same bytecode](https://etherscan.io/address/0x1e1d73536a081ef2f355d29794547a9770aeb1e0#code) store the claimed value once precompile 0x0a accepts its KZG opening.
- The chain's newest game runs a VM that reads this contract and names a permissioned proposer ([game](https://etherscan.io/address/0x91fa607ed7aa03e8ca8d5784230fa1776c4b57af#readContract)).
- Its batcher posted its batches as calldata ([a batch](https://etherscan.io/tx/0x9c2ef6ddfe374fd502ba79e7a2232f4e10993845ba6e8002aa40b556410cd6b0)).

## Reviewer notes

### Mechanism

The fault-proof program rebuilds each blob of a batcher transaction from 4,096 field elements, each asked by a type-5
key (commitment and evaluation point). `loadBlobPreimagePart` stores y for that key once precompile 0x0a accepts the
opening (commitment, z, y, proof). The VM's step reads the stored value through `readPreimage`, and the game's last
step settles on it. With the ceremony's secret an opening for any y verifies.

Chain 2436000: factory 0xee36...3caa (3 games, all at blocks 26,355,993 to 26,359,598), AnchorStateRegistry
0x953e...942c, portal 0xe397...bb9c, SystemConfig 0x01f5...8501, batcher 0x5386...a2d0: 29 batches, all type 2, at blocks
26,356,012 to 26,358,046, and none after (XATU). The VM is not verified; its `oracle()` names this contract. The owner could remove the idle batcher, but none of the chain's 3 games is resolved, so it is not shown that withdrawals would still settle (the lead's test, #209, 21:04). Guards: a forger who needs a new blob needs the batcher's key, and only the permissioned proposer and challenger play. No setting refuses only blobs: after Ecotone the node reads every blob the batcher's account sends to the inbox; setBatcherHash stops every batch.

### Checks

- Block 26,588,000: the factory's newest game (`gameAtIndex(gameCount()-1)`), its `vm()` and the VM's `oracle()`, as
in #417's walk; this oracle serves one chain.
- Batch transactions from XATU's transaction table, 90 days to the block.
- The chain is idle rather than retired: the SystemConfig still names the same batcher, which has sent nothing since
block 26,358,046 (about a month before the block), and all 3 of its games (including the newest) sit unresolved
despite a 30-minute per-side clock; no blob was ever posted in the activity the card found.
- Code: Etherscan shows this source only as a Similar Match of 0x1e1d...b1e0. The two run the same code but for two immutable words (masked hash), so the source checks read the twin.
- Rating: MEDIUM (the lead's ruling, #5409, 2026-12-25): calldata from the honest batcher doesn't stop a blob from its stolen key, and no setting refuses only blobs, so the fix is a new fault-proof program and prestate, set by the chain's administration.
- Tested for #5409 on op-node at commit a0c62136: its test TestEIP4844DataAvailabilitySwitch passes (one batcher key posts calldata, then a blob; the node derives both). No chain's own node was run.

### History

- 2026-12-09: filed from issue #630 (PQ-8 on the live OP-stack PreimageOracles) by parithosh:01a257ba-645f, a root issue separate from the PQ-22 card on this contract.
- 2026-12-09: second reading: the chain is idle, not retired, and never posted a blob; rated LOW.
- 2026-12-26: LOW to MEDIUM for #5409 (the owner, 2026-12-26): posting calldata is not a fix. The batcher's key is named as a guard; a blob after calldata was tested on op-node.
- 2026-12-26: code set to bytecode: a Similar Match is not verified source.
