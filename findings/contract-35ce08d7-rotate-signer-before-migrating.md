---
id: contract-35ce08d7-rotate-signer-before-migrating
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
  address: '0x35ce08d7d82250dcec7a0a388efeb155ef5b31d4'
  name: null
  project: null
  label: null
  code: decompiled
  code_url: code/0x10c8ad8a6cfa5b3a4315336a43abda1584e4021c41df767baa36848d3aec970c.sol
  proxy_of: null
  copies: 6
  family: '0x10c8ad8a6cfa5b3a4315336a43abda1584e4021c41df767baa36848d3aec970c'
  upgradeable: 'no'
  admin: null
value:
  usd: 54
  whose: null
  basis: held
activity:
  txs_90d: 0
  last: 2020-12-16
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
  note: "tools/verify_card.py, another model, from --prepare: Verified on-chain at block 26660000: unverified 3-of-7 fixed-owner multisig using ecrecover with no ERC-1271 or owner rotation; no verified source on Sourcify/Etherscan/Routescan; kept candidate on whose funds it holds."
  claims: "a45859cca2e2ff836a8c28d15152b724e3b6450c6f18a590bb5158c52bef1785"
related: []
primitive: ecrecover
checks:
- id: code
  says: the address runs 6,180 bytes of contract code
  for:
  - what
  - notes
  code: '0x35ce08d7d82250dcec7a0a388efeb155ef5b31d4'
  bytes: 6180
  is: contract
- id: ecrecover
  says: the code contains the built-in ecrecover helper sequence
  for:
  - what
  - evidence-1
  - justification
  - notes
  bytecode: '0x35ce08d7d82250dcec7a0a388efeb155ef5b31d4'
  has: 6020604051602081039080840390855afa
- id: execute
  says: the dispatcher carries the signed transfer selector
  for:
  - what
  - evidence-1
  - notes
  selector: '0x35ce08d7d82250dcec7a0a388efeb155ef5b31d4'
  fn: execute(uint8[],bytes32[],bytes32[],address,uint256,bytes,address,uint256)
- id: get-owners
  says: the code exposes the owner list
  for:
  - what
  - evidence-2
  - notes
  selector: '0x35ce08d7d82250dcec7a0a388efeb155ef5b31d4'
  fn: getOwners()(address[])
- id: state-42cde4e8
  says: the multisig requires three owner signatures
  for:
  - what
  - justification
  - notes
  call: '0x35ce08d7d82250dcec7a0a388efeb155ef5b31d4'
  data: '0x42cde4e8'
  is: '0x0000000000000000000000000000000000000000000000000000000000000003'
- id: state-affed0e0
  says: the multisig's nonce is 0
  for:
  - notes
  call: '0x35ce08d7d82250dcec7a0a388efeb155ef5b31d4'
  data: '0xaffed0e0'
  is: '0x0000000000000000000000000000000000000000000000000000000000000000'
- id: owner-count
  says: the multisig stores seven owners
  for:
  - what
  - notes
  storage: '0x35ce08d7d82250dcec7a0a388efeb155ef5b31d4'
  slot: '3'
  is: '7'
- id: eth-balance
  says: the address holds 0.03588780496934 ETH at the block
  for:
  - evidence-3
  - notes
  call: '0xca11bde05977b3631167028862be2a173976ca11'
  fn: getEthBalance(address)(uint256)
  args:
  - '0x35ce08d7d82250dcec7a0a388efeb155ef5b31d4'
  is: '35887804969340000'
- id: no-upgrade
  says: the code has no upgradeTo function
  for:
  - justification
  - action
  - notes
  selector: '0x35ce08d7d82250dcec7a0a388efeb155ef5b31d4'
  fn: upgradeTo(address)
  absent: true
- id: no-upgrade2
  says: the code has no upgradeToAndCall function
  for:
  - justification
  - action
  - notes
  selector: '0x35ce08d7d82250dcec7a0a388efeb155ef5b31d4'
  fn: upgradeToAndCall(address,bytes)
  absent: true
- id: no-transfer-owner
  says: the code has no transferOwnership function
  for:
  - notes
  selector: '0x35ce08d7d82250dcec7a0a388efeb155ef5b31d4'
  fn: transferOwnership(address)
  absent: true
- id: no-add-owner
  says: the code has no addOwner function
  for:
  - notes
  selector: '0x35ce08d7d82250dcec7a0a388efeb155ef5b31d4'
  fn: addOwner(address)
  absent: true
- id: no-remove-owner
  says: the code has no removeOwner function
  for:
  - notes
  selector: '0x35ce08d7d82250dcec7a0a388efeb155ef5b31d4'
  fn: removeOwner(address)
  absent: true
- id: no-change-threshold
  says: the code has no changeThreshold function
  for:
  - notes
  selector: '0x35ce08d7d82250dcec7a0a388efeb155ef5b31d4'
  fn: changeThreshold(uint256)
  absent: true
- id: no-1271
  says: the code has no ERC-1271 signature check
  for:
  - justification
  - notes
  selector: '0x35ce08d7d82250dcec7a0a388efeb155ef5b31d4'
  fn: isValidSignature(bytes32,bytes)
  absent: true
---

## What happens

This unverified multisig runs a call when three of its seven fixed owners sign with ECDSA. An owner whose account takes real code stops counting, and no function replaces owners. A signed request is the owners' own until it runs: they can void it by using its nonce for another.

## Evidence

- The [decompiled code](code/0x10c8ad8a6cfa5b3a4315336a43abda1584e4021c41df767baa36848d3aec970c.sol) recovers owner signatures with ecrecover and sends ETH to the recipient named in the call.
- The [multisig](https://etherscan.io/address/0x35ce08d7d82250dcec7a0a388efeb155ef5b31d4#code) requires three of seven owner signatures and records nonce 0 at the block.
- The [multisig](https://etherscan.io/address/0x35ce08d7d82250dcec7a0a388efeb155ef5b31d4#code) holds 0.03588780496934 ETH at block 26,660,000.

## Reviewer notes

### Mechanism

The runtime code is 6,180 bytes and not a proxy. Function execute(uint8[],bytes32[],bytes32[],address,uint256,bytes,address,uint256) (0xa0ab9653) requires the caller to equal the executor argument, checks the signature arrays against the threshold (getter 0x42cde4e8, 3), recovers three signers with ecrecover over a domain-separated digest of the request, requires each recovered address to be an owner (owner count slot 3 is 7), advances the nonce (getter 0xaffed0e0, 0), then sends ETH to the recipient. No function adds or removes an owner, changes the threshold, or upgrades the code. No counterparty acts on a signed request before it runs: it is the owners' own spend, which they can replace or leave unsubmitted, so this is a wallet's owner set (PQ-17), not a signature others relied on (PQ-15). An owner whose account takes real code recovers to nothing and stops counting; under the amended EIP-8151 its wallet vouches when the sender calls it first.

### Checks

- Header facts at block 26,660,000: 6,180 bytes, not a proxy, upgradeable no; Sourcify and Routescan report no verified source; Blockscout returned HTTP 500 during verification. Value $54 (0.03588780496934 ETH).
- State at block: threshold 3, nonce 0, seven owners; getOwners is present; the dispatcher has execute and no upgrade or owner setter; no ERC-1271 selector.
- Ruled out: an upgrade, owner setter or ERC-1271 path; the code family has 6 addresses running this runtime code at the block.
- Blockscout gap: during verification the explorer returned HTTP 500; Sourcify and Routescan returned no source. This card rests on bytecode.

- Verified source checked on Sourcify, Etherscan and Routescan (2026-12-25 and 2026-12-26): none found, so contract.code stays decompiled. On-chain transfers: 1 in of 0.0359 ETH from 0x2f0c48fe..., 0 outgoing.

### History

- 2026-12-20: scaffolded by tools/new_finding.py at block 26660000.
- 2026-12-20: read the decompiled code and filed as candidate from task #3905.
- 2026-12-20: #3946: re-read decompiled paths; a wallet's own owner set, re-patterned from PQ-15 to PQ-17.
- 2026-12-26: #4589: no verified source on Sourcify, Etherscan or Routescan (stays decompiled); kept candidate in findings/ on whose funds it holds.

### Questions

- Whose funds does the multisig hold? On-chain transfer history shows 1 incoming transfer of 0.0359 ETH from 0x2f0c48fe... (different from deployer 0x028ce979...) and 0 outgoing transfers; without verified source or labels, this does not prove whether the balance is the signers' own or third-party funds.
