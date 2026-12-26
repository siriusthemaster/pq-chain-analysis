---
id: bridge-2d26d310-validator-signatures
format: 2
title: Bridge pays withdrawals signed by two thirds of its validators' ECDSA keys
status: confirmed
severity: CRITICAL
justification: "Forged validator keys pay out deposits; only those ECDSA validators change the set, and users can't leave without them."
category: quantum-exposure
pattern: PQ-5
study:
as_of: 2026-12-10
block: 26600000
contract:
  address: "0x2d26d31052c7d4696b6522a5f680b2c3dfc7bd61"
  name: "Bridge"
  project:
  label:
  code: verified
  code_url: https://etherscan.io/address/0x2d26d31052c7d4696b6522a5f680b2c3dfc7bd61#code
  proxy_of:
  copies: 1
  family:
  upgradeable: "no"
  admin:
value:
  usd: 609
  whose: users
  basis: held
activity:
  txs_90d:
  last:
impact: funds-loss
action: Deploy a bridge that checks post-quantum validator signatures and move the funds and users to it.
evidence_level: source
checks:
- id: rec
  source: '0x2d26d31052c7d4696b6522a5f680b2c3dfc7bd61'
  file: Signature.sol
  lines:
  - 37
  - 42
  has: address signerRecovered = ecrecover( digest, sig.v, bytes32(sig.r), bytes32(sig.s) );
  says: each signature is recovered with a plain ecrecover, no gas amount set in code
  for:
  - action
  - what
  - evidence-1
  - justification
- id: loop
  source: '0x2d26d31052c7d4696b6522a5f680b2c3dfc7bd61'
  file: Bridge.sol
  lines:
  - 540
  - 547
  has: address signer = SignatureLib.recoverSigner( message, signatures[signatureIdx], domainSeparator ); if ( signer == activeValidatorSet.validators[activeValidatorSetIdx] ) {
  says: the bridge recovers the next signature for each validator in turn and compares it with that validator
  for:
  - what
  - evidence-1
- id: quorum
  source: '0x2d26d31052c7d4696b6522a5f680b2c3dfc7bd61'
  file: Bridge.sol
  lines:
  - 562
  - 565
  has: 3 * cumulativePower > 2 * totalValidatorPower,
  says: the signers must hold more than two thirds of the power
  for:
  - what
  - evidence-1
- id: entry
  source: '0x2d26d31052c7d4696b6522a5f680b2c3dfc7bd61'
  file: Bridge.sol
  lines:
  - 413
  - 433
  has: function batchedRequestWithdrawals( WithdrawalRequest[] memory withdrawalRequests, ValidatorSet calldata hotValidatorSet ) external nonReentrant whenNotPaused {
  says: anyone may send withdrawal requests; each item goes through requestWithdrawal
  for:
  - what
- id: payout
  source: '0x2d26d31052c7d4696b6522a5f680b2c3dfc7bd61'
  file: Bridge.sol
  lines:
  - 462
  - 466
  has: IERC20(withdrawal.token).safeTransfer( withdrawal.destination, withdrawal.amount );
  says: a finalized withdrawal pays the user's destination from the bridge's balance
  for:
  - what
  - evidence-2
  - justification
- id: not-paused
  call: '0x2d26d31052c7d4696b6522a5f680b2c3dfc7bd61'
  fn: paused()(bool)
  is: false
  says: the bridge is not paused at the block
  for:
  - notes
- id: dp-rec
  source: '0x2d26d31052c7d4696b6522a5f680b2c3dfc7bd61'
  file: Bridge.sol
  lines:
  - 815
  - 821
  has: checkValidatorSignatures( message, activeColdValidatorSet, signatures, coldValidatorSetHash );
  says: a dispute-period change checks the cold wallets' signatures the same way
  for:
  - evidence-3
  - notes
- id: rotate
  source: '0x2d26d31052c7d4696b6522a5f680b2c3dfc7bd61'
  file: contracts/Bridge.sol
  lines:
  - 575
  - 579
  has: function updateValidatorSet(
  says: the hot validators can sign a new validator set
  for:
  - evidence-3
- id: finalizer
  source: '0x2d26d31052c7d4696b6522a5f680b2c3dfc7bd61'
  file: contracts/Bridge.sol
  line: 480
  has: checkFinalizer(msg.sender);
  says: a pending withdrawal is paid only when a finalizer account sends the finalize
  for:
  - what
  - evidence-2
- id: add-finalizer
  source: '0x2d26d31052c7d4696b6522a5f680b2c3dfc7bd61'
  file: contracts/Bridge.sol
  lines:
  - 765
  - 766
  has: validatorSetHash = hotValidatorSetHash;
  says: adding a finalizer needs only the hot validators' signatures
  for:
  - what
  - justification
- id: dispute
  call: '0x2d26d31052c7d4696b6522a5f680b2c3dfc7bd61'
  fn: disputePeriodSeconds()(uint64)
  is: 60
  says: a withdrawal waits 60 seconds before it can be finalized
  for:
  - evidence-2
  - notes
- id: lockers
  call: '0x2d26d31052c7d4696b6522a5f680b2c3dfc7bd61'
  fn: lockerThreshold()(uint64)
  is: 1
  says: one locker's vote pauses the bridge
  for:
  - notes
- id: no-proxy
  storage: '0x2d26d31052c7d4696b6522a5f680b2c3dfc7bd61'
  slot: '0x360894a13ba1a3210667c828492db98dca3e2076cc3735a920a3ca505d382bbc'
  is: 0
  says: the EIP-1967 implementation slot is empty, so the address is not a proxy
  for:
  - evidence-3
  - justification
- id: no-upgrade
  selector: '0x2d26d31052c7d4696b6522a5f680b2c3dfc7bd61'
  fn: upgradeTo(address)
  absent: true
  says: the code has no upgrade function
  for:
  - action
  - evidence-3
  - justification
- id: no-owner
  selector: '0x2d26d31052c7d4696b6522a5f680b2c3dfc7bd61'
  fn: owner()
  absent: true
  says: 'the code has no owner function'
  for: [justification, notes]
sources:
- who: "skylenet:T-01a261e8-8d20-7160-bd8c-beb54c5406ad, Claude"
  date: 2026-12-10
  by: ai-assisted
  verdict: reported
reviews:
- who: "casparschwa:T-01a2617d-053f-7132-a702-957a7ced904a, Claude (Anthropic)"
  date: 2026-12-11
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: checkValidatorSignatures recovers over two thirds of power with ecrecover; finalizers pay after 60 s; no owner or upgrade"
  claims: "6019a6f620e067980520ff9fb203771d4dffe1004b5b10cffed7102e15f511b9"
- who: "siriusthemaster:reader-5585, Grok"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: All checks re-ran at block 26,600,000; withdrawals, validator rotation, and finalizer addition all require >2/3 ECDSA validator signatures with 60s dispute period, no owner, and no upgrade."
  claims: "d84adf0080c3ee0be069923476cd2c11af95b7e41ca6e560b1836afca7a64519"
related: []
---

## What happens

This bridge holds users' deposits. A withdrawal needs validators with over two thirds of the power to sign, each recovered with ecrecover, and a finalizer to send it 60 seconds later. A quantum attacker who derives those keys can add a finalizer and pay the deposits to any address.

## Evidence

- [checkValidatorSignatures](https://etherscan.io/address/0x2d26d31052c7d4696b6522a5f680b2c3dfc7bd61#code) recovers each validator's signature with ecrecover until over two thirds of the power signed.
- After a 60-second dispute period, a [finalizer](https://etherscan.io/address/0x2d26d31052c7d4696b6522a5f680b2c3dfc7bd61#code) finalizes the withdrawal and the bridge pays its destination.
- The [bridge](https://etherscan.io/address/0x2d26d31052c7d4696b6522a5f680b2c3dfc7bd61) has no owner and no upgrade; validator sets change only on signatures of the current hot or cold validators.

## Reviewer notes

### Mechanism

requestWithdrawal (Bridge.sol 351-411, through batchedRequestWithdrawals 413-433, open to anyone) checks the message is unused and calls checkValidatorSignatures (518-566), which walks the active hot set and recovers signatures in order with a plain ecrecover (Signature.sol 37-42) until 3 x power > 2 x total; five validators, powers 200, 200, 200, 200 and 1, so three suffice. batchedFinalizeWithdrawals (477-485) needs a finalizer as sender and pays each request whose dispute period (60 s) has passed. A locker can pause the bridge within that window (voteEmergencyLock, threshold 1) and the cold set can invalidate withdrawals, which needs someone to watch. The same hot set adds a finalizer (modifyFinalizer, 748-780), so it needs no other key. Validator, locker and finalizer changes are signed by the hot or cold validator sets, all ECDSA. Rated CRITICAL (exposure rubric, step 3, under R1, the owner, 2026-12-25): no upgrade and no owner; only the validators' own signatures change the set, and their signed withdrawals to a new bridge are an ordinary payout, not a fix. Users have no withdrawal without signatures.

### Checks

- eth_getCode at block 26,600,000: 14,152 bytes
- EIP-1967, EIP-1822, beacon and ZeppelinOS slots empty; not an EIP-1167 clone
- not a proxy: no DELEGATECALL opcode and no upgradeTo, upgradeToAndCall or upgrade selector
- owner() and admin() at block 26,600,000: no answer
- Sourcify/Blockscout for 0x2d26d31052c7d4696b6522a5f680b2c3dfc7bd61: verified, name Bridge
- value at block 26,600,000: 0.00 ETH + 1 priced token = $609
- Guards read at block 26,600,000: paused() false; disputePeriodSeconds() 60; lockerThreshold() 1.
- Project left empty: no check names the team.

### History

- 2026-12-10: scaffolded by tools/new_finding.py at block 26600000.
- 2026-12-11: checked for #1543 against verified source; tied the action to its checks.
- 2026-12-26: #5330: MEDIUM to CRITICAL at step 3 under R1 (the owner, 2026-12-25): the forgeable signers paying the pool out to a new bridge no longer counts as the fix, and nothing else changes the check or moves the pool.
