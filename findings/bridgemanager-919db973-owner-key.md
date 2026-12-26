---
id: bridgemanager-919db973-owner-key
format: 2
title: NFT bridge manager releases bridged NFTs on its owner's ECDSA signature
status: confirmed
severity: CRITICAL
justification: "Forging the owner key releases or mints the bridged NFTs; nothing moves them without the owner's ECDSA signature."
category: quantum-exposure
pattern: PQ-4
study:
as_of: 2026-12-10
block: 26600000
contract:
  address: "0x919db973426c200b07ad9f5bef27b97eb00ca35c"
  name: "BridgeManager"
  project:
  label:
  code: verified
  code_url: https://etherscan.io/address/0x919db973426c200b07ad9f5bef27b97eb00ca35c#code
  proxy_of:
  copies: 1
  family:
  upgradeable: "no"
  admin: "0x098112ba806d1f6f0e013d46084d567f32df0d50"
value:
  usd: 0
  whose: users
  basis: held
activity:
  txs_90d:
  last:
impact: funds-loss
action: Move users to a new manager that checks post-quantum signatures.
evidence_level: source
checks:
- id: recover
  source: '0x919db973426c200b07ad9f5bef27b97eb00ca35c'
  file: contracts/BridgeManager.sol
  line: 194
  has: (address signer, ) = ECDSA.tryRecover(msgHash, signature);
  says: checkSignature recovers a signer with ECDSA
  for:
  - what
  - evidence-1
  - justification
  - evidence-3
- id: setter
  selector: '0x919db973426c200b07ad9f5bef27b97eb00ca35c'
  fn: transferOwnership(address)
  says: the code has transferOwnership
  for:
  - justification
  - notes
- id: dep
  source: '0x919db973426c200b07ad9f5bef27b97eb00ca35c'
  file: contracts/BridgeManager.sol
  line: 131
  has: ethContract.transferFrom(msg.sender, address(this), tokenId);
  says: sendToBridge holds the bridged NFT with the manager
  for:
  - whose
- id: pay
  source: '0x919db973426c200b07ad9f5bef27b97eb00ca35c'
  file: contracts/BridgeManager.sol
  line: 165
  has: else ethContract.transferFrom(address(this), msg.sender, tokenId);
  says: a signed pull pays the bridged NFT out to the caller, or mints it
  for:
  - what
  - evidence-2
- id: eth-1
  call: '0xdefc242c3502cb0061f927f11ef28325542249e3'
  fn: eth_chain_address()(address)
  is: '0x5e8d34aafafe1f3c9aa1d5a9c6ea223d3edf7c04'
  says: 'The first collections Ethereum NFT contract is 0x5e8d34aa'
  for:
  - notes
- id: eth-2
  call: '0xfe2c31386a2fa91bc3fed2da260f09b829aeaf5e'
  fn: eth_chain_address()(address)
  is: '0xe1985f6f3f56f1389d76ebe8d27ed1d66612e50e'
  says: 'The second collections Ethereum NFT contract is 0xe1985f6f'
  for:
  - notes
- id: held-1
  call: '0x5e8d34aafafe1f3c9aa1d5a9c6ea223d3edf7c04'
  fn: balanceOf(address)(uint256)
  args:
  - '0x919db973426c200b07ad9f5bef27b97eb00ca35c'
  is: 2
  says: 'The manager holds 2 NFTs of the first collection at the block'
  for:
  - what
  - notes
- id: held-2
  call: '0xe1985f6f3f56f1389d76ebe8d27ed1d66612e50e'
  fn: balanceOf(address)(uint256)
  args:
  - '0x919db973426c200b07ad9f5bef27b97eb00ca35c'
  is: 1
  says: 'The manager holds 1 NFT of the second collection at the block'
  for:
  - what
  - notes
- id: not-paused
  call: '0x919db973426c200b07ad9f5bef27b97eb00ca35c'
  fn: paused()(bool)
  is: 'false'
  says: 'The manager is not paused at the block'
  for:
  - notes
- id: fallback
  source: '0x919db973426c200b07ad9f5bef27b97eb00ca35c'
  file: contracts/BridgeManager.sol
  lines: [260, 265]
  has: 'Ownable(collectionAddress).transferOwnership(newOwner);'
  says: 'The owners fallback hands over a collection contract, it does not move the held NFTs'
  for:
  - notes
- id: no-proxy
  storage: '0x919db973426c200b07ad9f5bef27b97eb00ca35c'
  slot: '0x360894a13ba1a3210667c828492db98dca3e2076cc3735a920a3ca505d382bbc'
  is: 0
  says: 'The EIP-1967 implementation slot is empty, so the address is not a proxy'
  for:
  - action
- id: no-upgrade
  selector: '0x919db973426c200b07ad9f5bef27b97eb00ca35c'
  fn: upgradeTo(address)
  absent: true
  says: 'The code has no upgrade function, so a fix is a new deployment'
  for:
  - action
sources:
- who: "skylenet:T-01a26228-ff04-7076-97d4-f9ce8db585de, GLM"
  date: 2026-12-10
  by: ai-assisted
  verdict: reported
reviews:
- who: "parithosh:01a257b2-46d3, Claude"
  date: 2026-12-11
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: Card matches source and state at block 26,600,000: operator-key ECDSA path, holdings by balanceOf, exits read in source; MEDIUM by step 3"
  claims: "01a7dcd6666b3b1bdadd642c25b5662f9454eb444948de78526eee93a5242f44"
- who: "siriusthemaster:reader-5585, Grok"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: All checks re-ran at block 26,600,000; pullFromBridge requires ECDSA signature from owner() itself (3 NFTs held), transferCollectionOwnership does not move held NFTs, and no upgrade exists."
  claims: "99dce9081d8f15249b96c677903c4a35f53c65f6a943b8e446542dea70479efd"
related: []
---

## What happens

The manager holds the NFTs users sent to the bridge and releases one, or mints it, on the owner key's ECDSA signature. It holds three now. Forging the owner key releases or mints whatever the bridge owes.

## Evidence

- [pullFromBridge](https://etherscan.io/address/0x919db973426c200b07ad9f5bef27b97eb00ca35c#code) requires checkSignature against the owner, then pays the NFT out or mints it.
- [sendToBridge](https://etherscan.io/address/0x919db973426c200b07ad9f5bef27b97eb00ca35c#code) holds the bridged NFT with the manager.
- [checkSignature](https://etherscan.io/address/0x919db973426c200b07ad9f5bef27b97eb00ca35c#code) recovers the signature with ECDSA and requires owner().

## Reviewer notes

### Mechanism

sendToBridge (contracts/BridgeManager.sol 119-139) pulls the user's NFT into the manager (131). pullFromBridge (144-174) requires checkSignature (154) — the signature recovered with ECDSA (194) must equal owner() (195) — then either mints the token (163) or transfers it out of the manager to the caller (165). transferOwnership installs another ECDSA key. At block 26,600,000 the manager is not paused, holds no priced value, and holds three bridged NFTs: two of 0x5e8d34aa and one of 0xe1985f6f, the Ethereum contracts of its two collections. The code is immutable: no proxy, no upgrade selector. The owner's fallback transferCollectionOwnership (260-265) hands over a collection contract and does not move the held NFTs, so their only exit is owner-signed pulls. Rated CRITICAL (exposure rubric, step 3, under R1, the owner, 2026-12-25): the owner can only hand over ownership or a collection contract; held NFTs leave only on the owner's signature, an ordinary payout, not a fix.

### Checks

- eth_getCode at block 26,600,000: 19,925 bytes
- EIP-1967, EIP-1822, beacon and ZeppelinOS slots empty; not an EIP-1167 clone
- not a proxy: no DELEGATECALL opcode and no upgradeTo, upgradeToAndCall or upgrade selector
- owner() at block 26,600,000: 0x098112ba806d1f6f0e013d46084d567f32df0d50
- Sourcify/Blockscout for 0x919db973426c200b07ad9f5bef27b97eb00ca35c: verified, name BridgeManager
- value at block 26,600,000: 0.00 ETH + 0 priced tokens = $0
- The manager holds no priced value at block 26,600,000; balanceOf on its collections' Ethereum contracts gives 2 and 1 NFTs. XATU transfer logs show no ERC-20 sent to it.
- transferOwnership installs another ECDSA key; it does not end the exposure.
- Project left empty: no check names the team.

### History

- 2026-12-10: scaffolded by tools/new_finding.py at block 26600000.
- 2026-12-11: confirmed by parithosh:01a257b2-46d3; named the three NFTs it holds; the only exit holds.
- 2026-12-26: #5330: MEDIUM to CRITICAL at step 3 under R1 (the owner, 2026-12-25): the forgeable signers paying the pool out to a new bridge no longer counts as the fix, and nothing else changes the check or moves the pool.
