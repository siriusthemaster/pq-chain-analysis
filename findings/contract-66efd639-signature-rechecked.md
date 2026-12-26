---
id: contract-66efd639-signature-rechecked
format: 2
title: Honest DKG submitters can be slashed if a signer's account takes real code
status: candidate
severity: HIGH
justification: A signer can void a submitted result by taking real code; the submitter loses stake unless the registry
  is upgraded.
category: voided-by-migration
pattern: PQ-15
study: eip-8151-impact
as_of: 2026-11-18
block: 26438999
contract:
  address: '0x66efd63942809d8be972bcfac6bd8c0ed42e13ba'
  code: bytecode
  code_url: https://etherscan.io/address/0x66efd63942809d8be972bcfac6bd8c0ed42e13ba#code
  copies: 3
  family: c7877dc4855722a5f03bf4c0c064af61
  upgradeable: 'no'
value:
  usd: 0
  basis: held
activity: {}
impact: funds-loss
action: Upgrade the registry to check result signatures at submission, or stop treating a signer's real code as
  a malicious result.
evidence_level: bytecode
checks:
- id: here-code
  code: '0x66efd63942809d8be972bcfac6bd8c0ed42e13ba'
  is: contract
  bytes: 6256
  says: the validator has 6,256 bytes of code at the block
  for:
  - notes
- id: meta-here
  bytecode: '0x66efd63942809d8be972bcfac6bd8c0ed42e13ba'
  has: a2646970667358221220dcddaacd5f132ada7a892b606d84e71ca71623f3594507dd456b783b8a6ff8e564736f6c63430008110033
  says: this address carries the same compiler metadata hash as validator 0x97bb9bee
  for:
  - evidence-1
- id: meta-sibling
  bytecode: '0x97bb9beebad6873b70e694c6a97a8a933ba85724'
  has: a2646970667358221220dcddaacd5f132ada7a892b606d84e71ca71623f3594507dd456b783b8a6ff8e564736f6c63430008110033
  says: validator 0x97bb9bee was compiled from the same source and settings
  for:
  - evidence-1
- id: meta-registry
  bytecode: '0x18fa0c0b9fe731fa7f7a82a3a1d5bfcc4a1a2148'
  has: a26469706673582212200eb62e1960b032ef92d1600fa59a0af437d7a205f23b8a7bd4de3ef6aad6860b64736f6c63430008110033
  says: the registry's implementation has the same metadata hash as the verified registry 0xd156db40
  for:
  - notes
- id: meta-registry-src
  bytecode: '0xd156db4063f0d2be4a945fd8cd575ee3d3e1043a'
  has: a26469706673582212200eb62e1960b032ef92d1600fa59a0af437d7a205f23b8a7bd4de3ef6aad6860b64736f6c63430008110033
  says: the verified registry 0xd156db40 carries that metadata hash
  for:
  - notes
- id: recover
  source: '0xd156db4063f0d2be4a945fd8cd575ee3d3e1043a'
  file: contracts/EcdsaDkgValidator.sol
  line: 250
  has: address recoveredAddress = hash.recover(current);
  says: each DKG result signature is recovered with ECDSA
  for:
  - evidence-1
  - what
- id: compare
  source: '0xd156db4063f0d2be4a945fd8cd575ee3d3e1043a'
  file: contracts/EcdsaDkgValidator.sol
  lines:
  - 252
  - 253
  has: if (signingMemberAddresses[i] != recoveredAddress) { return false;
  says: the result is rejected when a recovered address is not the signing operator's address
  for:
  - evidence-1
  - what
- id: oz-revert
  source: '0xd156db4063f0d2be4a945fd8cd575ee3d3e1043a'
  file: '@openzeppelin/contracts/utils/cryptography/ECDSA.sol'
  lines:
  - 157
  - 159
  has: address signer = ecrecover(hash, v, r, s); if (signer == address(0)) { return (address(0), RecoverError.InvalidSignature);
  says: an empty recovery becomes an invalid-signature error, which recover reverts on
  for:
  - what
- id: here-pool
  call: '0x66efd63942809d8be972bcfac6bd8c0ed42e13ba'
  fn: sortitionPool()(address)
  is: '0x5d83c4faa18428f256bcb1bc5341e927fe2355d4'
  says: this validator reads operators from sortition pool 0x5d83c4fa
  for:
  - notes
- id: registry-validator
  storage: '0x307e44e2a4d983f7f6b5d0aa4e7c28bf5480f65a'
  slot: 152
  is: '0x66efd63942809d8be972bcfac6bd8c0ed42e13ba'
  says: wallet registry 0x307e44e2 stores this address as its DKG validator
  for:
  - evidence-2
  - what
- id: registry-pool
  storage: '0x307e44e2a4d983f7f6b5d0aa4e7c28bf5480f65a'
  slot: 151
  is: '0x5d83c4faa18428f256bcb1bc5341e927fe2355d4'
  says: the registry's sortition pool is 0x5d83c4fa
  for:
  - what
- id: pool-owner
  call: '0x5d83c4faa18428f256bcb1bc5341e927fe2355d4'
  fn: owner()(address)
  is: '0x307e44e2a4d983f7f6b5d0aa4e7c28bf5480f65a'
  says: the pool belongs to the registry
  for:
  - notes
- id: pool-operators
  call: '0x5d83c4faa18428f256bcb1bc5341e927fe2355d4'
  fn: operatorsInPool()(uint256)
  is: 0
  says: no operator is in the pool at the block
  for:
  - what
- id: chaosnet
  call: '0x5d83c4faa18428f256bcb1bc5341e927fe2355d4'
  fn: isChaosnetActive()(bool)
  is: true
  says: the pool admits only beta operators
  for:
  - notes
- id: chaosnet-owner
  call: '0x5d83c4faa18428f256bcb1bc5341e927fe2355d4'
  fn: chaosnetOwner()(address)
  is: '0x9f6e831c8f8939dc0c830c6e492e7cef4f9c2f5f'
  says: the 6-of-9 Safe can add beta operators
  for:
  - notes
- id: never-locked
  storage: '0x307e44e2a4d983f7f6b5d0aa4e7c28bf5480f65a'
  slot: 158
  is: 0
  says: 'the registry''s stateLockBlock is zero: its pool was never locked for a DKG'
  for:
  - what
- id: lock-write
  source: '0xd156db4063f0d2be4a945fd8cd575ee3d3e1043a'
  file: contracts/libraries/EcdsaDkg.sol
  line: 224
  has: self.stateLockBlock = block.number;
  says: lockState is where stateLockBlock is written; complete() does not delete it
  for:
  - what
- id: state-idle
  call: '0x307e44e2a4d983f7f6b5d0aa4e7c28bf5480f65a'
  fn: getWalletCreationState()(uint8)
  is: 0
  says: no wallet creation is in progress at the block
  for:
  - notes
- id: registry-impl
  storage: '0x307e44e2a4d983f7f6b5d0aa4e7c28bf5480f65a'
  slot: '0x360894a13ba1a3210667c828492db98dca3e2076cc3735a920a3ca505d382bbc'
  is: '0x18fa0c0b9fe731fa7f7a82a3a1d5bfcc4a1a2148'
  says: the registry is an EIP-1967 proxy of implementation 0x18fa0c0b
  for:
  - notes
- id: challenge
  source: '0xd156db4063f0d2be4a945fd8cd575ee3d3e1043a'
  file: contracts/libraries/EcdsaDkg.sol
  lines:
  - 411
  - 421
  has: self.dkgValidator.validate(result, self.seed, self.startBlock)
  says: a challenge calls the validator and succeeds unless it says the result is valid
  for:
  - evidence-2
  - justification
  - what
- id: catch
  source: '0xd156db4063f0d2be4a945fd8cd575ee3d3e1043a'
  file: contracts/libraries/EcdsaDkg.sol
  lines:
  - 428
  - 439
  has: // if the validation reverted we consider the DKG result as invalid
  says: a reverting validation also counts as an invalid result, and the submitter is marked malicious
  for:
  - evidence-2
  - justification
  - what
- id: slash
  source: '0xd156db4063f0d2be4a945fd8cd575ee3d3e1043a'
  file: contracts/WalletRegistry.sol
  lines:
  - 819
  - 825
  has: staking.seize(
  says: after a successful challenge the registry seizes the submitter's staking provider's stake and rewards the
    challenger
  for:
  - evidence-2
  - justification
  - what
- id: slash-amount
  call: '0x307e44e2a4d983f7f6b5d0aa4e7c28bf5480f65a'
  fn: slashingParameters()(uint96)
  is: '400000000000000000000'
  says: the slashing amount for a malicious DKG result is 400e18 at the block
  for:
  - evidence-2
  - what
- id: staking
  call: '0x307e44e2a4d983f7f6b5d0aa4e7c28bf5480f65a'
  fn: staking()(address)
  is: '0x9abe40c9c1d8d99e42d6b6aa88f7673924deef76'
  says: the registry's staking contract is 0x9abe40c9
  for:
  - what
- id: stake-impl
  storage: '0x9abe40c9c1d8d99e42d6b6aa88f7673924deef76'
  slot: '0x360894a13ba1a3210667c828492db98dca3e2076cc3735a920a3ca505d382bbc'
  is: '0xc98cdb04bd0928512a5141ce20d0819b0a82cb38'
  says: the staking proxy runs implementation 0xc98cdb04
  for:
  - what
- id: stake-token
  bytecode: '0xc98cdb04bd0928512a5141ce20d0819b0a82cb38'
  has: 2ba64efb7a4ec8983e22a49c81fa216ac33f383a
  says: the staking implementation embeds token 0x2ba64efb
  for:
  - what
- id: wbgl-symbol
  call: '0x2ba64efb7a4ec8983e22a49c81fa216ac33f383a'
  fn: symbol()(string)
  is: WBGL
  says: the staked token is WBGL
  for:
  - what
- id: validator-set-once
  source: '0xd156db4063f0d2be4a945fd8cd575ee3d3e1043a'
  file: contracts/libraries/EcdsaDkg.sol
  lines:
  - 183
  - 186
  has: address(self.dkgValidator) == address(0), "DKG Validator address already set"
  says: the registry sets its DKG validator only once, so only an upgrade can replace it
  for:
  - action
- id: proxy-admin
  storage: '0x307e44e2a4d983f7f6b5d0aa4e7c28bf5480f65a'
  slot: '0xb53127684a568b3173ae13b9f8a6016e243e63b6e8ee1178d6a717850b5d6103'
  is: '0x7affa05f726d293eb1193807a91617318292008e'
  says: ProxyAdmin 0x7affa05f administers the registry proxy
  for:
  - action
  - justification
- id: pa-owner
  call: '0x7affa05f726d293eb1193807a91617318292008e'
  fn: owner()(address)
  is: '0x92f2d8b72a7f6a551be60b9aa4194248e9b4913d'
  says: the ProxyAdmin is owned by 0x92f2d8b7
  for:
  - action
  - justification
- id: timelock
  call: '0x92f2d8b72a7f6a551be60b9aa4194248e9b4913d'
  fn: getMinDelay()(uint256)
  is: 86400
  says: the ProxyAdmin's owner is a timelock with a one-day delay
  for:
  - action
- id: proposer
  call: '0x92f2d8b72a7f6a551be60b9aa4194248e9b4913d'
  fn: hasRole(bytes32,address)(bool)
  args:
  - '0xb09aa5aeb3702cfd50b6b62bc4532604938f21248a27a1d5ca736082b6819cc1'
  - '0x9f6e831c8f8939dc0c830c6e492e7cef4f9c2f5f'
  is: true
  says: Safe 0x9f6e831c holds the timelock's proposer role
  for:
  - action
- id: safe-threshold
  call: '0x9f6e831c8f8939dc0c830c6e492e7cef4f9c2f5f'
  fn: getThreshold()(uint256)
  is: 6
  says: the proposer Safe needs 6 signatures
  for:
  - action
- id: bridge-registry
  call: '0x706a32ef44c7660b34cf757bf5f22753472fbe48'
  fn: contractReferences()(address,address,address,address)
  is:
  - '0xffe90e020592ddbc9d7319b9c772ce19e4a5dc2f'
  - '0x575a010efe4234c2a5ccaa34521a38b11a20d46b'
  - '0x307e44e2a4d983f7f6b5d0aa4e7c28bf5480f65a'
  - '0x06267809b782b52de2a76157ad5773f280335f78'
  says: bridge 0x706a32ef uses this registry
  for:
  - notes
- id: bridge-wallets
  call: '0x706a32ef44c7660b34cf757bf5f22753472fbe48'
  fn: liveWalletsCount()(uint32)
  is: 0
  says: the bridge has no live wallets at the block
  for:
  - notes
- id: eip-amended
  ref: https://github.com/ethereum/EIPs/blob/aa898f9d7fb96663cb153d90f97319749a0bffa0/EIPS/eip-8151.md
  says: the amended EIP-8151 lets only the signer's own code vouch, and a warm signer only lowers the price
  for:
  - justification
sources:
- study: eip-8151-impact
  who: Claude (families read, judged from bytecode or placed by measured rules)
  date: 2026-11-19
  by: ai-assisted
  verdict: reported
  rating: LOW
  pattern: PQ-15
reviews:
- who: r-66efd639, the row's refuter
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: agree, no objection
- who: reader-140, the reader who settled the row
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  rating: HIGH
  note: 're-rated: Re-rated LOW to HIGH, PQ-15, a candidate: this unverified tBTC-style validator (its verified
    twin is 0x97bb9bee) re-checks the operators'' ECDSA signatures when a key-generation result is challenged. A
    signer whose account takes real code after submission makes the check fail, and wallet registry 0x307e44e2,
    which stores this validator (slot 152), seizes 400 WBGL from the honest submitter. Neither the submitter nor
    a warm signer can repair that; only an upgrade of the registry does, by a timelock whose proposer is a 6-signature
    Safe: HIGH under the 2026-12-25 rule (the twin''s LOW predates it). Dormant: the pool has no operators and no
    key generation ever ran, and the owners can still admit operators. Refuter agreed; no corrections.'
- who: "reader-140"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: code matches 0x97bb9bee's metadata; registry slot 152 names it; a failed recovery makes the challenge succeed and seizes 400e18 from the submitter; pool empty, never locked; admin timelock live"
  claims: "46e22753c913baadc6fcd1662e87a67222e43a99caaf64909f8e5eb11c5db0df"
related: []
---

## What happens

This validator re-checks operators' signatures on a key-generation result when someone challenges it in its wallet registry. If a signer's account takes real code after submission, the honest submitter is slashed 400 WBGL. Its pool has no operators and no key generation has ever run.

## Evidence

- This [validator](https://etherscan.io/address/0x66efd63942809d8be972bcfac6bd8c0ed42e13ba#code) recovers each signature and rejects the result unless it is the operator's address.
- Its [registry](https://etherscan.io/address/0x307e44e2a4d983f7f6b5d0aa4e7c28bf5480f65a#code) treats a rejected or reverted check as a malicious result and seizes 400e18 units of the submitter's stake.

## Reviewer notes

### Mechanism

Registry 0x307e44e2 (proxy of unverified 0x18fa0c0b, same metadata hash as verified registry 0xd156db40) stores this address as DKG validator (slot 152) and pool 0x5d83c4fa (slot 151). This address is unverified; its runtime equals 0x97bb9bee's apart from the immutable pool, metadata hash included, and 0xd156db40's verified bundle holds the validator source. Operators sign a DKG result off chain; one submits it; during the challenge period any EOA can call challengeDkgResult. challengeResult calls validate() in a try: a valid result reverts the challenge; a false return or a revert marks the result malicious, and the registry seizes the submitter's stake (400e18 WBGL) and rewards the challenger. validateSignatures uses OpenZeppelin ECDSA.recover, which reverts on an empty recovery. Under EIP-8151 a signer whose account has real code recovers nothing, so a signer can void the result by migrating between submission and challenge; an EIP-7702 delegation still recovers. The validator is set once; the fix is an upgrade through ProxyAdmin 0x7affa05f, owned by a one-day timelock whose proposer is a 6-of-9 Safe. At the block the pool is empty and in chaosnet mode, with that Safe as chaosnet owner; stateLockBlock (slot 158), written only by lockState and never deleted, is zero, so no DKG ever ran. Bridge 0x706a32ef, which uses this registry, has no live wallets.

### Checks

- Header facts: this address alone, at block 26,438,999; 3 addresses run this code.
- Ruled out: an ERC-1271 or code-size path for operators with code: validateSignatures has none (lines 245-255 of the validator source).
- Ruled out: the path closed for good: the pool is empty and in chaosnet mode, but its chaosnet owner, a live 6-of-9 Safe, can add beta operators, and the bridge can request a new wallet, so a DKG can run again.
- Ruled out: copies 0x97bb9bee (pool 0xde8f101e, registry 0x82711884) and 0x0125c897 (pool 0xc2731fb2) have their own cards or rows; this card is about 0x66efd639 alone.
- Ruled out: a gas-only failure of the challenge: the registry requires 50,000 gas left after the validator call (slot 155), as on the sibling registry; not judged further here.
- Ruled out: the registry's own signature checks (inactivity claims) belong to the registry's row.

### History

- 2026-11-19: reported by study eip-8151-impact.
- 2026-12-26: reviewed again and rewritten from checks that were re-run.
