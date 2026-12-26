---
id: forcebridge-63a99350-validator-signatures
format: 2
title: Force Bridge unlocks locked tokens on three of four validators' ECDSA keys
status: confirmed
severity: CRITICAL
justification: Three forged validator keys take the pool; nobody can change the check, and users get out only on those signatures.
category: quantum-exposure
pattern: PQ-5
study:
as_of: 2026-12-10
block: 26600000
contract:
  address: "0x63a993502e74828ddba5710327afc6dc78d661b2"
  name: "ForceBridge"
  project:
  label:
  code: verified
  code_url: https://etherscan.io/address/0x63a993502e74828ddba5710327afc6dc78d661b2#code
  proxy_of:
  copies: 1
  family:
  upgradeable: "no"
  admin:
value:
  usd: 187
  whose: users
  basis: held
activity:
  txs_90d:
  last:
impact: funds-loss
action: Unlock the remaining tokens to their owners or a bridge that checks post-quantum signatures, then stop using this one.
evidence_level: source
checks:
- id: ecdsa
  source: '0x63a993502e74828ddba5710327afc6dc78d661b2'
  file: contracts/ForceBridge.sol
  line: 237
  has: recoveredAddress = ecrecover(msgHash, v, r, s);
  says: each signature is recovered with ecrecover
  for:
  - what
  - evidence-1
  - justification
- id: member
  source: '0x63a993502e74828ddba5710327afc6dc78d661b2'
  file: contracts/ForceBridge.sol
  lines:
  - 241
  - 253
  has: validatorIndex = _getIndexOfValidators(recoveredAddress);
  says: a recovered address counts only if it is in the stored validator list, once
  for:
  - what
  - evidence-1
- id: approve
  source: '0x63a993502e74828ddba5710327afc6dc78d661b2'
  file: contracts/ForceBridge.sol
  line: 278
  has: validatorsApprove(msgHash, signatures, multisigThreshold_);
  says: unlock requires the stored threshold of validator signatures
  for:
  - what
  - evidence-1
- id: release
  source: '0x63a993502e74828ddba5710327afc6dc78d661b2'
  file: contracts/ForceBridge.sol
  lines:
  - 280
  - 286
  has: IERC20(r.token).safeTransfer(r.recipient, r.amount);
  says: after approval, unlock sends each record's tokens to its recipient
  for:
  - what
  - evidence-2
  - justification
  - action
- id: rotate
  source: '0x63a993502e74828ddba5710327afc6dc78d661b2'
  file: contracts/ForceBridge.sol
  lines:
  - 181
  - 184
  has: validators_ = validators;
  says: changeValidators installs a new validator list after the current threshold of validators signs it
  for:
  - evidence-3
  - notes
- id: only-exits
  source: '0x63a993502e74828ddba5710327afc6dc78d661b2'
  file: contracts/ForceBridge.sol
  line: 130
  has: function changeValidators(
  says: the validator list changes only here, on the current validators' signatures; there is no owner function
  for:
  - justification
  - evidence-3
  - notes
- id: threshold
  call: '0x63a993502e74828ddba5710327afc6dc78d661b2'
  fn: multisigThreshold_()(uint256)
  is: '3'
  says: 3 validator signatures are needed at the block
  for:
  - what
  - evidence-1
- id: count
  storage: '0x63a993502e74828ddba5710327afc6dc78d661b2'
  slot: '0x1'
  is: '0x0000000000000000000000000000000000000000000000000000000000000004'
  says: the validator list holds 4 addresses at the block
  for:
  - what
  - evidence-1
- id: lock
  source: '0x63a993502e74828ddba5710327afc6dc78d661b2'
  file: contracts/ForceBridge.sol
  line: 320
  has: IERC20(token).safeTransferFrom(msg.sender, address(this), amount);
  says: the tokens it holds are deposits that users lock to bridge
  for:
  - whose
  - evidence-2
- id: slot0
  storage: '0x63a993502e74828ddba5710327afc6dc78d661b2'
  slot: '0xb10e2d527612073b26eecdfd717e6a320cf44b4afac2b0732d9fcbe2b7fa0cf6'
  is: '0x000000000000000000000000982dd6fd877198663a9ebb2bd30c20fc9e63e4d8'
  says: validators_[0]
  for:
  - notes
- id: slot1
  storage: '0x63a993502e74828ddba5710327afc6dc78d661b2'
  slot: '0xb10e2d527612073b26eecdfd717e6a320cf44b4afac2b0732d9fcbe2b7fa0cf7'
  is: '0x000000000000000000000000054cf0c7208569b0798498ecf611d657da07ca3b'
  says: validators_[1]
  for:
  - notes
- id: slot2
  storage: '0x63a993502e74828ddba5710327afc6dc78d661b2'
  slot: '0xb10e2d527612073b26eecdfd717e6a320cf44b4afac2b0732d9fcbe2b7fa0cf8'
  is: '0x0000000000000000000000008615a48150d8dbaaa35968cdb1274d07636e71c8'
  says: validators_[2]
  for:
  - notes
- id: slot3
  storage: '0x63a993502e74828ddba5710327afc6dc78d661b2'
  slot: '0xb10e2d527612073b26eecdfd717e6a320cf44b4afac2b0732d9fcbe2b7fa0cf9'
  is: '0x0000000000000000000000007dc39cd7b4d4975f4c5c1c19a28315d38a53dc74'
  says: validators_[3]
  for:
  - notes
- id: nonces
  call: '0x63a993502e74828ddba5710327afc6dc78d661b2'
  fn: latestUnlockNonce_()(uint256)
  is: '1898'
  says: 1,898 unlocks have passed
  for:
  - notes
- id: cvnonce
  call: '0x63a993502e74828ddba5710327afc6dc78d661b2'
  fn: latestChangeValidatorsNonce_()(uint256)
  is: '5'
  says: 5 validator changes have passed
  for:
  - notes
sources:
- who: "parithosh:01a257ba-645f, Claude"
  date: 2026-12-10
  by: ai-assisted
  verdict: reported
reviews:
- who: "skylenet:T-01a262dd-6be5-718f-954d-1f3f26e6c7e8, Z.ai GLM"
  date: 2026-12-11
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: validatorsApprove recovers 3-of-4 stored validators with ecrecover (ForceBridge.sol:237) and unlock pays records' recipients; threshold 3 and 4 validators read at block; no owner or upgrade."
  claims: "337abcf14d66dc83341897da506af7ad4ba7ba6e692a9b014bf4b517979766d1"
- who: "siriusthemaster:reader-5480, Grok"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: All 15 checks re-ran ok at block 26600000: ForceBridge unlocks on 3-of-4 ECDSA validators via ecrecover, no owner/upgrade, changeValidators only rotates ECDSA keys."
  claims: "8bcc860d670226735c3b1406437524889463c2cf1d2452f1cd31042f04b55461"
related: []
---

## What happens

This bridge holds tokens users lock and unlocks them when 3 of its 4 validators sign with ECDSA. A quantum attacker who derives three validator keys can sign unlock records that send everything it holds to any address.

## Evidence

- [validatorsApprove](https://etherscan.io/address/0x63a993502e74828ddba5710327afc6dc78d661b2#code) recovers each signature with ecrecover and needs 3 of the 4 stored validators.
- [unlock](https://etherscan.io/address/0x63a993502e74828ddba5710327afc6dc78d661b2#code) then sends each record's tokens to its recipient; locked tokens are users' deposits.
- The bridge has no owner and no upgrade; [changeValidators](https://etherscan.io/address/0x63a993502e74828ddba5710327afc6dc78d661b2#code) installs only new ECDSA validators.

## Reviewer notes

### Mechanism

unlock (lines 261-296) checks the unlock nonce, builds an EIP-712 hash of the records and calls validatorsApprove (208-259) with multisigThreshold_ (3): every 65-byte signature is recovered with ecrecover and counted once if it is in validators_ (4 addresses); then each record's token or ETH goes to its recipient. changeValidators (130-185) installs a new list when the current threshold signs it. There is no owner, admin or upgrade; unlock is the only function that moves tokens out, so nobody can change the scheme or move the pool, and users can't leave, without the forgeable keys. 1,898 unlocks have passed. Rated CRITICAL (exposure rubric, step 3; the owner's R1 of 2026-12-25): the validators can still sign the tokens out, but that is an ordinary payout by the forgeable signers, which is not a fix.

### Checks

- eth_getCode at block 26,600,000: 6,837 bytes
- EIP-1967, EIP-1822, beacon and ZeppelinOS slots empty; not an EIP-1167 clone
- not a proxy: no DELEGATECALL opcode and no upgradeTo, upgradeToAndCall or upgrade selector
- owner() and admin() at block 26,600,000: no answer
- Sourcify/Blockscout for 0x63a993502e74828ddba5710327afc6dc78d661b2: verified, name ForceBridge
- value at block 26,600,000: 0.00 ETH + 9 priced tokens = $187
- Checks taken over from the migration notice on the same address, re-read at block 26,600,000.
- Project left empty: no check names the team.
- Run on a fork at block 26,700,000: every public function was called with sample arguments and nothing moved. With test keys as validators, three signatures paid out all of four held tokens; none, two keys, or keys that are not validators were refused.

### History

- 2026-12-10: scaffolded by tools/new_finding.py at block 26600000.
- 2026-12-11: checked at block 26,600,000 and moved to findings.
- 2026-12-26: MEDIUM to CRITICAL (#5330, step 2): the validators signing the tokens out no longer counts as a fix (R1); every function of the source re-read.
