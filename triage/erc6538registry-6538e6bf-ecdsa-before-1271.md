---
id: erc6538registry-6538e6bf-ecdsa-before-1271
format: 2
title: ERC-6538 registry accepts a forged ECDSA signature for a user's keys
status: candidate
severity: MEDIUM
justification: The signed path tries ECDSA before ERC-1271 and the registry cannot change; users must re-register in a new one.
category: quantum-exposure
pattern: PQ-2
study:
as_of: 2026-12-15
block: 26636405
contract:
  address: "0x6538e6bf4b0ebd30a8ea093027ac2422ce5d6538"
  name: "ERC6538Registry"
  project:
  label:
  code: verified
  code_url: https://etherscan.io/address/0x6538e6bf4b0ebd30a8ea093027ac2422ce5d6538#code
  proxy_of:
  copies: 1
  family:
  upgradeable: "no"
  admin:
value:
  usd: 0
  whose:
  basis: held
activity:
  txs_90d:
  last:
impact:
action: Deploy a registry that skips ecrecover for signers with code; tell users to re-register keys there.
evidence_level: source
checks:
- id: ecrecover-call
  source: "0x6538e6bf4b0ebd30a8ea093027ac2422ce5d6538"
  file: src/ERC6538Registry.sol
  line: 107
  has: "recoveredAddress = ecrecover(dataHash, v, r, s);"
  says: registerKeysOnBehalf recovers the signer with ecrecover when the signature is 65 bytes
  for: [what, evidence-1, justification]
- id: accept-ecdsa
  source: "0x6538e6bf4b0ebd30a8ea093027ac2422ce5d6538"
  file: src/ERC6538Registry.sol
  line: 112
  has: "(recoveredAddress == address(0) || recoveredAddress != registrant)"
  says: a recovered address equal to the registrant is accepted, and ERC-1271 is asked only when it is not
  for: [what, evidence-1, justification]
- id: erc1271-fallback
  source: "0x6538e6bf4b0ebd30a8ea093027ac2422ce5d6538"
  file: src/ERC6538Registry.sol
  line: 114
  has: "IERC1271(registrant).isValidSignature(dataHash, signature)"
  says: the ERC-1271 call is the fallback after the ecrecover test
  for: [what, evidence-1]
- id: write
  source: "0x6538e6bf4b0ebd30a8ea093027ac2422ce5d6538"
  file: src/ERC6538Registry.sol
  line: 120
  has: "stealthMetaAddressOf[registrant][schemeId] = stealthMetaAddress;"
  says: after the signature test the registrant's stored stealth meta-address is replaced
  for: [what, evidence-2]
- id: direct
  selector: "0x6538e6bf4b0ebd30a8ea093027ac2422ce5d6538"
  fn: registerKeys(uint256,bytes)
  says: the deployed code has the direct registerKeys function
  for: [action, evidence-3, justification]
- id: direct-body
  source: "0x6538e6bf4b0ebd30a8ea093027ac2422ce5d6538"
  file: src/ERC6538Registry.sol
  line: 60
  has: "stealthMetaAddressOf[msg.sender][schemeId] = stealthMetaAddress;"
  says: the direct function sets the caller's own entry with no signature
  for: [action, evidence-3]
- id: no-proxy
  storage: "0x6538e6bf4b0ebd30a8ea093027ac2422ce5d6538"
  slot: "0x360894a13ba1a3210667c828492db98dca3e2076cc3735a920a3ca505d382bbc"
  is: 0
  says: the EIP-1967 implementation slot is empty, so the address is not a proxy
  for: [justification, action]
- id: no-upgrade
  selector: "0x6538e6bf4b0ebd30a8ea093027ac2422ce5d6538"
  fn: upgradeTo(address)
  absent: true
  says: the code has no upgrade function
  for: [justification, action]
- id: no-owner
  selector: "0x6538e6bf4b0ebd30a8ea093027ac2422ce5d6538"
  fn: owner()
  absent: true
  says: the code has no owner function, so nobody holds an admin role
  for: [justification, action]
sources:
- who: "siriusthemaster"
  date: 2026-12-15
  by: ai-assisted
  verdict: reported
reviews: []
related: []
---

## What happens

The ERC-6538 registry maps each address to its stealth meta-address. A signed update for someone else tries ecrecover and asks the registrant's ERC-1271 code only if that fails. A forged ECDSA signature replaces the entry, and the contract cannot be changed.

## Evidence

- [registerKeysOnBehalf](https://etherscan.io/address/0x6538e6bf4b0ebd30a8ea093027ac2422ce5d6538#code) recovers the signer with ecrecover when the signature is 65 bytes.
- [The same function](https://etherscan.io/address/0x6538e6bf4b0ebd30a8ea093027ac2422ce5d6538#code) accepts a recovered address equal to the registrant and writes the new meta-address, asking ERC-1271 only otherwise.
- [registerKeys](https://etherscan.io/address/0x6538e6bf4b0ebd30a8ea093027ac2422ce5d6538#code) lets a user set the entry directly, so a user can always re-register by their own call.

## Reviewer notes

### Mechanism

registerKeysOnBehalf (l.72-122) builds an EIP-712 digest over the scheme id, the meta-address and the registrant's nonce (l.82-95). For a 65-byte signature it recovers with ecrecover (l.98-107). It reverts only if the recovered address is zero or not the registrant and the registrant's isValidSignature does not return the ERC-1271 magic value (l.110-118); otherwise it writes stealthMetaAddressOf[registrant][schemeId] (l.120) and emits the event. The nonce is read at l.91, so a signer of the old key reads it from the public nonceOf mapping. There is no code-length test on the registrant before ecrecover, so an address that moved to a smart account with a post-quantum signer still has a valid old ECDSA key here. The direct registerKeys (l.59-62) needs no signature, so a user can re-register by a call from the account.

### Checks

- Header facts from the scaffold: this address alone, at block 26,636,405; it holds nothing; not a proxy; no admin function.
- Pattern: ECDSA tried before ERC-1271 (the signer code is never read beforehand).
- Not claimed: that any sender relies on the entry for a payment. ERC-6538 describes the registry as the place a sender looks up a recipient's meta-address, but no check here shows a sender doing so.
- Scope note: the discover result on issue 270 of this repository listed ERC-6538 as verifying nothing on a value path. The source above does verify a signature in registerKeysOnBehalf, so this entry asks whether that ruling should stand for this function.
- The ERC-5564 announcer (0x55649E01B5Df198D18D95b5cc5051630cfD45564) is not filed: it only emits events and verifies no signature.

### Questions

- Impact: does a replaced entry redirect real payments (do wallets and senders read stealthMetaAddressOf at send time)? Until that is shown the impact stays empty and the card a candidate.
- Rating: MEDIUM is proposed because the fix is a new registry users move to and a user can re-register with registerKeys; an owner may rule it LOW because the registry holds nothing.

### History

- 2026-12-15: scaffolded by tools/new_finding.py at block 26636405.
- 2026-12-15: judgment and checks written by siriusthemaster.
