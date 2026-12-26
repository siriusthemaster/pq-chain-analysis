---
id: contract-0d6942cf-rotate-signer-before-migrating
format: 2
title: Fixed-owner multisig stops counting owners whose accounts take real code
status: candidate
severity: INFORMATIONAL
justification: Nothing is relied on before it runs; owners whose accounts take real code stop counting, and no function replaces them.
category: migration-notice
pattern: PQ-17
study: null
as_of: 2026-12-18
block: 26660000
contract:
  address: '0x0d6942cf33c95074fdd4cfed84b7fd75e8d1ad90'
  name: null
  project: null
  label: null
  code: decompiled
  code_url: code/0x5dab4eb234e137922ea91556c6e516af57d38a74a81135987b762a60ea4dfbc2.sol
  proxy_of: null
  copies: 1
  family: '0x5dab4eb234e137922ea91556c6e516af57d38a74a81135987b762a60ea4dfbc2'
  upgradeable: 'no'
  admin: null
value:
  usd: 67
  whose: null
  basis: held
activity:
  txs_90d: 0
  last: 2023-01-07
impact: funds-locked
action: Before an owner moves its account to real code, give it wallet code that vouches, or move the funds to a wallet with
  replaceable owners.
evidence_level: bytecode
sources:
- who: skylenet:T-01a28df1-c13b-70e9-b7a9-54bd3e59753f, DeepSeek
  date: 2026-12-20
  by: ai-assisted
  verdict: reported
reviews:
- who: "siriusthemaster:reader-4589, Grok"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: Verified on-chain at block 26660000: unverified 3-of-5 fixed-owner multisig using ecrecover with no ERC-1271 or owner rotation; no verified source on Sourcify/Etherscan/Routescan; kept candidate on whose funds it holds."
  claims: "7c6f9169c9ec1d3cf9c3ba3005b5e94f2f74d4b4f0f8f3b48a363af6f8ee52a0"
related: []
primitive: ecrecover
checks:
- id: code
  says: the address runs 3,668 bytes of contract code
  for:
  - what
  - notes
  code: '0x0d6942cf33c95074fdd4cfed84b7fd75e8d1ad90'
  bytes: 3668
  is: contract
- id: ecrecover
  says: the code contains the built-in ecrecover helper sequence
  for:
  - what
  - evidence-1
  - justification
  - notes
  bytecode: '0x0d6942cf33c95074fdd4cfed84b7fd75e8d1ad90'
  has: 6020604051602081039080840390855afa
- id: selector-1
  says: the dispatcher carries a signed transfer selector
  for:
  - what
  - evidence-1
  - notes
  bytecode: '0x0d6942cf33c95074fdd4cfed84b7fd75e8d1ad90'
  has: 630ae4a584
- id: state-42cde4e8
  says: the multisig requires three owner signatures
  for:
  - what
  - justification
  - notes
  call: '0x0d6942cf33c95074fdd4cfed84b7fd75e8d1ad90'
  data: '0x42cde4e8'
  is: '0x0000000000000000000000000000000000000000000000000000000000000003'
- id: state-affed0e0
  says: the multisig's nonce is 13
  for:
  - notes
  call: '0x0d6942cf33c95074fdd4cfed84b7fd75e8d1ad90'
  data: '0xaffed0e0'
  is: '0x000000000000000000000000000000000000000000000000000000000000000d'
- id: owner-count
  says: the multisig stores five owners
  for:
  - what
  - notes
  storage: '0x0d6942cf33c95074fdd4cfed84b7fd75e8d1ad90'
  slot: '3'
  is: '5'
- id: owner-1
  says: owner 0x147d30836007a47db0bb7cd3464c70d4c5568f5d is recorded in the owner list
  for:
  - what
  - notes
  call: '0x0d6942cf33c95074fdd4cfed84b7fd75e8d1ad90'
  data: '0xaa5df9e20000000000000000000000000000000000000000000000000000000000000000'
  is: '0x000000000000000000000000147d30836007a47db0bb7cd3464c70d4c5568f5d'
- id: owner-2
  says: owner 0x64cdd088bf7d69a791f19d2cf4981811feb702bc is recorded in the owner list
  for:
  - what
  - notes
  call: '0x0d6942cf33c95074fdd4cfed84b7fd75e8d1ad90'
  data: '0xaa5df9e20000000000000000000000000000000000000000000000000000000000000001'
  is: '0x00000000000000000000000064cdd088bf7d69a791f19d2cf4981811feb702bc'
- id: owner-3
  says: owner 0xe7ee7d27f5ddcadba1efb28533be2e094b5b5329 is recorded in the owner list
  for:
  - what
  - notes
  call: '0x0d6942cf33c95074fdd4cfed84b7fd75e8d1ad90'
  data: '0xaa5df9e20000000000000000000000000000000000000000000000000000000000000002'
  is: '0x000000000000000000000000e7ee7d27f5ddcadba1efb28533be2e094b5b5329'
- id: owner-4
  says: owner 0xf7df69cf7db1bd45412ccf2a4fce73f709695a7c is recorded in the owner list
  for:
  - what
  - notes
  call: '0x0d6942cf33c95074fdd4cfed84b7fd75e8d1ad90'
  data: '0xaa5df9e20000000000000000000000000000000000000000000000000000000000000003'
  is: '0x000000000000000000000000f7df69cf7db1bd45412ccf2a4fce73f709695a7c'
- id: owner-5
  says: owner 0xf386ad22ddf197087cbf3bf32a987f0dec4f463b is recorded in the owner list
  for:
  - what
  - notes
  call: '0x0d6942cf33c95074fdd4cfed84b7fd75e8d1ad90'
  data: '0xaa5df9e20000000000000000000000000000000000000000000000000000000000000004'
  is: '0x000000000000000000000000f386ad22ddf197087cbf3bf32a987f0dec4f463b'
- id: eth-balance
  says: the address holds 0.045 ETH at the block
  for:
  - evidence-3
  - notes
  call: '0xca11bde05977b3631167028862be2a173976ca11'
  fn: getEthBalance(address)(uint256)
  args:
  - '0x0d6942cf33c95074fdd4cfed84b7fd75e8d1ad90'
  is: '45000000000000000'
- id: no-upgrade
  says: the code has no upgradeTo function
  for:
  - justification
  - action
  - notes
  selector: '0x0d6942cf33c95074fdd4cfed84b7fd75e8d1ad90'
  fn: upgradeTo(address)
  absent: true
- id: no-upgrade2
  says: the code has no upgradeToAndCall function
  for:
  - justification
  - action
  - notes
  selector: '0x0d6942cf33c95074fdd4cfed84b7fd75e8d1ad90'
  fn: upgradeToAndCall(address,bytes)
  absent: true
- id: no-transfer-owner
  says: the code has no transferOwnership function
  for:
  - notes
  selector: '0x0d6942cf33c95074fdd4cfed84b7fd75e8d1ad90'
  fn: transferOwnership(address)
  absent: true
- id: no-add-owner
  says: the code has no addOwner function
  for:
  - notes
  selector: '0x0d6942cf33c95074fdd4cfed84b7fd75e8d1ad90'
  fn: addOwner(address)
  absent: true
- id: no-remove-owner
  says: the code has no removeOwner function
  for:
  - notes
  selector: '0x0d6942cf33c95074fdd4cfed84b7fd75e8d1ad90'
  fn: removeOwner(address)
  absent: true
- id: no-change-threshold
  says: the code has no changeThreshold function
  for:
  - notes
  selector: '0x0d6942cf33c95074fdd4cfed84b7fd75e8d1ad90'
  fn: changeThreshold(uint256)
  absent: true
- id: no-1271
  says: the code has no ERC-1271 signature check
  for:
  - justification
  - notes
  selector: '0x0d6942cf33c95074fdd4cfed84b7fd75e8d1ad90'
  fn: isValidSignature(bytes32,bytes)
  absent: true
---

## What happens

This unverified multisig sends ETH when three of its five fixed owners sign with ECDSA; anyone may submit. An owner whose account takes real code stops counting, and no function replaces owners. A signed request is the owners' own until it runs: they can void it by using its nonce for another.

## Evidence

- The [decompiled code](code/0x5dab4eb234e137922ea91556c6e516af57d38a74a81135987b762a60ea4dfbc2.sol) recovers owner signatures with ecrecover and sends ETH to the recipient named in the call.
- The [multisig](https://etherscan.io/address/0x0d6942cf33c95074fdd4cfed84b7fd75e8d1ad90#code) requires three of five owner signatures and records nonce 13 at the block.
- The [multisig](https://etherscan.io/address/0x0d6942cf33c95074fdd4cfed84b7fd75e8d1ad90#code) holds 0.045 ETH at block 26,660,000.

## Reviewer notes

### Mechanism

The runtime code is 3,668 bytes and not a proxy. Function 0x0ae4a584 takes signature arrays, a recipient, an amount and a nonce; it checks the signature arrays against the threshold (getter 0x42cde4e8, 3), recovers three signers with ecrecover, requires each recovered address to be an owner in mapping slot 2 (owner count slot 3 is 5), advances the nonce (getter 0xaffed0e0, 13), then sends ETH to the recipient. No function adds or removes an owner, changes the threshold, or upgrades the code. No counterparty acts on a signed request before it runs: it is the owners' own spend, which they can replace or leave unsubmitted, so this is a wallet's owner set (PQ-17), not a signature others relied on (PQ-15). An owner whose account takes real code recovers to nothing and stops counting; under the amended EIP-8151 its wallet vouches when the sender calls it first.

### Checks

- Header facts at block 26,660,000: 3,668 bytes, not a proxy, upgradeable no; Sourcify and Routescan report no verified source; Blockscout returned HTTP 500 during verification. Value $67 (0.045 ETH).
- State at block: threshold 3, nonce 13, five owners; the dispatcher has the signed payout function and no upgrade or owner setter; no ERC-1271 selector.
- Ruled out: an upgrade, owner setter or ERC-1271 path; the code family has 1 address running this runtime code at the block.
- Blockscout gap: during verification the explorer returned HTTP 500; Sourcify and Routescan returned no source. This card rests on bytecode.

- Verified source checked on Sourcify, Etherscan and Routescan (2026-12-25 and 2026-12-26): none found, so contract.code stays decompiled. On-chain transfers: 9 in from 5 senders (249.05 ETH), 13 out to 7 recipients (249.005 ETH).

### History

- 2026-12-20: scaffolded by tools/new_finding.py at block 26660000.
- 2026-12-20: read the decompiled code and filed as candidate from task #3905.
- 2026-12-20: #3946: re-read decompiled paths; a wallet's own owner set, re-patterned from PQ-15 to PQ-17.
- 2026-12-26: #4589: no verified source on Sourcify, Etherscan or Routescan (stays decompiled); kept candidate in findings/ on whose funds it holds.

### Questions

- Whose funds does the multisig hold? On-chain transfer history shows 9 incoming transfers from 5 senders (249.05 ETH) and 13 outgoing transfers to 7 recipients (249.005 ETH) submitted by deployer 0xfe30f159...; without verified source or labels, this does not prove whether the remaining 0.045 ETH belongs to the signers or third parties.
