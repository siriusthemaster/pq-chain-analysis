---
id: contract-6f8eac7f-rotate-signer-before-migrating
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
  address: '0x6f8eac7fd5d4c647f94be10fc7c973986f38e4c1'
  name: null
  project: null
  label: null
  code: decompiled
  code_url: code/0x629916a6f1f28b558312eaf049ccc2f975f2817b3d9a3690c75d214208703670.sol
  proxy_of: null
  copies: 5
  family: '0x629916a6f1f28b558312eaf049ccc2f975f2817b3d9a3690c75d214208703670'
  upgradeable: 'no'
  admin: null
value:
  usd: 95
  whose: null
  basis: held
activity:
  txs_90d: 0
  last: 2021-02-24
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
  note: "tools/verify_card.py, another model, from --prepare: Verified on-chain at block 26660000: unverified 2-of-3 fixed-owner vault using ecrecover with no ERC-1271 or owner rotation; no verified source on Sourcify/Etherscan/Routescan; kept candidate on whose funds it holds."
  claims: "80bb47cf1a19ccb4fcfaae7d0ad2dac2a30985537fc79589065e6920104052d7"
related: []
primitive: ecrecover
checks:
- id: code
  says: the address runs 2,418 bytes of contract code
  for:
  - what
  - notes
  code: '0x6f8eac7fd5d4c647f94be10fc7c973986f38e4c1'
  bytes: 2418
  is: contract
- id: ecrecover
  says: the code contains the built-in ecrecover helper sequence
  for:
  - what
  - evidence-1
  - justification
  - notes
  bytecode: '0x6f8eac7fd5d4c647f94be10fc7c973986f38e4c1'
  has: 6020604051602081039080840390855afa
- id: selector-1
  says: the dispatcher carries a signed transfer selector
  for:
  - what
  - evidence-1
  - notes
  bytecode: '0x6f8eac7fd5d4c647f94be10fc7c973986f38e4c1'
  has: 6398ad68a7
- id: state-dc8452cd
  says: the vault requires two owner signatures
  for:
  - what
  - justification
  - notes
  call: '0x6f8eac7fd5d4c647f94be10fc7c973986f38e4c1'
  data: '0xdc8452cd'
  is: '0x0000000000000000000000000000000000000000000000000000000000000002'
- id: state-843b1a09
  says: the vault's spend nonce is 1992
  for:
  - notes
  call: '0x6f8eac7fd5d4c647f94be10fc7c973986f38e4c1'
  data: '0x843b1a09'
  is: '0x00000000000000000000000000000000000000000000000000000000000007c8'
- id: owner-count
  says: the vault stores three owners
  for:
  - what
  - notes
  storage: '0x6f8eac7fd5d4c647f94be10fc7c973986f38e4c1'
  slot: '1'
  is: '3'
- id: owner-1
  says: owner 0x967abc491830b7f0fbcc7f3c6afb8891f6c4d6be is recorded in the owner list
  for:
  - what
  - notes
  call: '0x6f8eac7fd5d4c647f94be10fc7c973986f38e4c1'
  data: '0x025e7c270000000000000000000000000000000000000000000000000000000000000000'
  is: '0x000000000000000000000000967abc491830b7f0fbcc7f3c6afb8891f6c4d6be'
- id: owner-2
  says: owner 0x58808cf638b0330585d10e0193a075ef0b5e2cdb is recorded in the owner list
  for:
  - what
  - notes
  call: '0x6f8eac7fd5d4c647f94be10fc7c973986f38e4c1'
  data: '0x025e7c270000000000000000000000000000000000000000000000000000000000000001'
  is: '0x00000000000000000000000058808cf638b0330585d10e0193a075ef0b5e2cdb'
- id: owner-3
  says: owner 0xacf168e3ac6af093010bd103b7e54b03e4da511c is recorded in the owner list
  for:
  - what
  - notes
  call: '0x6f8eac7fd5d4c647f94be10fc7c973986f38e4c1'
  data: '0x025e7c270000000000000000000000000000000000000000000000000000000000000002'
  is: '0x000000000000000000000000acf168e3ac6af093010bd103b7e54b03e4da511c'
- id: slot-3
  says: the vault names a fixed executor
  for:
  - what
  - notes
  storage: '0x6f8eac7fd5d4c647f94be10fc7c973986f38e4c1'
  slot: '3'
  is: '0x000000000000000000000000022622af4b3f9530324379e71dbed56fe6420624'
- id: eth-balance
  says: the address holds 0.063268 ETH at the block
  for:
  - evidence-3
  - notes
  call: '0xca11bde05977b3631167028862be2a173976ca11'
  fn: getEthBalance(address)(uint256)
  args:
  - '0x6f8eac7fd5d4c647f94be10fc7c973986f38e4c1'
  is: '63268000000000000'
- id: no-upgrade
  says: the code has no upgradeTo function
  for:
  - justification
  - action
  - notes
  selector: '0x6f8eac7fd5d4c647f94be10fc7c973986f38e4c1'
  fn: upgradeTo(address)
  absent: true
- id: no-upgrade2
  says: the code has no upgradeToAndCall function
  for:
  - justification
  - action
  - notes
  selector: '0x6f8eac7fd5d4c647f94be10fc7c973986f38e4c1'
  fn: upgradeToAndCall(address,bytes)
  absent: true
- id: no-transfer-owner
  says: the code has no transferOwnership function
  for:
  - notes
  selector: '0x6f8eac7fd5d4c647f94be10fc7c973986f38e4c1'
  fn: transferOwnership(address)
  absent: true
- id: no-add-owner
  says: the code has no addOwner function
  for:
  - notes
  selector: '0x6f8eac7fd5d4c647f94be10fc7c973986f38e4c1'
  fn: addOwner(address)
  absent: true
- id: no-remove-owner
  says: the code has no removeOwner function
  for:
  - notes
  selector: '0x6f8eac7fd5d4c647f94be10fc7c973986f38e4c1'
  fn: removeOwner(address)
  absent: true
- id: no-change-threshold
  says: the code has no changeThreshold function
  for:
  - notes
  selector: '0x6f8eac7fd5d4c647f94be10fc7c973986f38e4c1'
  fn: changeThreshold(uint256)
  absent: true
- id: no-1271
  says: the code has no ERC-1271 signature check
  for:
  - justification
  - notes
  selector: '0x6f8eac7fd5d4c647f94be10fc7c973986f38e4c1'
  fn: isValidSignature(bytes32,bytes)
  absent: true
---

## What happens

This unverified vault sends ETH or a token when two of its three fixed owners sign with ECDSA and its fixed executor submits. An owner whose account takes real code stops counting, and no function replaces owners. A signed spend is the owners' own until it runs: they can void it with another.

## Evidence

- The [decompiled code](code/0x629916a6f1f28b558312eaf049ccc2f975f2817b3d9a3690c75d214208703670.sol) recovers owner signatures with ecrecover and sends ETH or a token to the recipient.
- The [vault](https://etherscan.io/address/0x6f8eac7fd5d4c647f94be10fc7c973986f38e4c1#code) requires two of three owner signatures, names a fixed executor and records spend nonce 1992 at the block.
- The [vault](https://etherscan.io/address/0x6f8eac7fd5d4c647f94be10fc7c973986f38e4c1#code) holds 0.063268 ETH at block 26,660,000.

## Reviewer notes

### Mechanism

The runtime code is 2,418 bytes and not a proxy. Function 0x98ad68a7 requires msg.sender to equal the executor stored in slot 3, hashes the vault, token, recipient, amount and spendNonce (getter 0x843b1a09, 1992), recovers signers with ecrecover, requires each recovered address to be an owner in mapping slot 4 (threshold getter 0xdc8452cd is 2; owner count slot 1 is 3), advances the nonce, then calls token.transfer(recipient, amount) when the token address has code or sends ETH to the recipient otherwise. No function adds or removes an owner, changes the threshold, or upgrades the code. No counterparty acts on a signed request before it runs: it is the owners' own spend, which they can replace or leave unsubmitted, so this is a wallet's owner set (PQ-17), not a signature others relied on (PQ-15). An owner whose account takes real code recovers to nothing and stops counting; under the amended EIP-8151 its wallet vouches when the sender calls it first.

### Checks

- Header facts at block 26,660,000: 2,418 bytes, not a proxy, upgradeable no; Sourcify and Routescan report no verified source; Blockscout returned HTTP 500 during verification. Value $95 (0.063268 ETH).
- State at block: threshold 2, spend nonce 1992, three owners, fixed executor 0x022622af4b3f9530324379e71dbed56fe6420624; the dispatcher has the signed transfer and no upgrade or owner setter; no ERC-1271 selector.
- Ruled out: an upgrade, owner setter or ERC-1271 path; the code family has 5 addresses running this runtime code at the block.
- Blockscout gap: during verification the explorer returned HTTP 500; Sourcify and Routescan returned no source. This card rests on bytecode.

- Verified source checked on Sourcify, Etherscan and Routescan (2026-12-25 and 2026-12-26): none found, so contract.code stays decompiled. On-chain transfers: 3,512 in from 3,070 senders (5,220.13 ETH), 1,992 out to 1,419 recipients (5,220.07 ETH).

### History

- 2026-12-20: scaffolded by tools/new_finding.py at block 26660000.
- 2026-12-20: read the decompiled code and filed as candidate from task #3905.
- 2026-12-20: #3946: re-read decompiled paths; a wallet's own owner set, re-patterned from PQ-15 to PQ-17.
- 2026-12-26: #4589: no verified source on Sourcify, Etherscan or Routescan (stays decompiled); kept candidate in findings/ on whose funds it holds.

### Questions

- Whose funds does the vault hold? On-chain transfer history shows 3,512 incoming transfers from 3,070 senders (5,220.13 ETH) and 1,992 outgoing transfers to 1,419 recipients (5,220.07 ETH) submitted by executor 0x022622af..., typical of a service hot wallet, but without verified source or labels it does not prove whether the remaining 0.063 ETH belongs to users or the operator.
