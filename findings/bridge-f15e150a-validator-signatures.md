---
id: bridge-f15e150a-validator-signatures
format: 2
title: Bridge pays withdrawals on two of three validators' ECDSA hot-key signatures
status: confirmed
severity: MEDIUM
justification: "Forged hot and relayer keys pay deposits out; the owner can leave a contract with another check as the only relayer."
category: quantum-exposure
pattern: PQ-5
study:
as_of: 2026-12-10
block: 26600000
contract:
  address: "0xf15e150a8d4685b6466b2d07b644635ccfca8b11"
  name: "Bridge"
  project:
  label:
  code: verified
  code_url: https://etherscan.io/address/0xf15e150a8d4685b6466b2d07b644635ccfca8b11#code
  proxy_of:
  copies: 1
  family:
  upgradeable: "no"
  admin: "0x4809463301dea62bebf2afa086227eb95e386f22"
value:
  usd: 6
  whose: users
  basis: held
activity:
  txs_90d:
  last:
impact: funds-loss
action: "Make a contract that checks a post-quantum signature the only relayer, then move users to a bridge that checks one itself."
evidence_level: source
checks:
- id: ecdsa
  source: '0xf15e150a8d4685b6466b2d07b644635ccfca8b11'
  file: Bridge.sol
  line: 890
  has: address signer = ECDSA.recover(digest, signatures[i]);
  says: each signature is recovered with ECDSA, then looked up in the validator index
  for:
  - action
  - what
  - evidence-1
  - justification
- id: hotcold
  source: '0xf15e150a8d4685b6466b2d07b644635ccfca8b11'
  file: Bridge.sol
  lines:
  - 908
  - 910
  has: '? (signer == validator.hAddress) : (signer == validator.cAddress);'
  says: the recovered address must be the validator's hot key or its cold key, as the caller asks
  for:
  - what
  - evidence-1
- id: quorum
  source: '0xf15e150a8d4685b6466b2d07b644635ccfca8b11'
  file: Bridge.sol
  line: 917
  has: if (3 * cw >= 2 * tw) {
  says: the signers' weight must reach two thirds of the total weight
  for:
  - what
  - evidence-1
- id: req-hot
  source: '0xf15e150a8d4685b6466b2d07b644635ccfca8b11'
  file: Bridge.sol
  line: 727
  has: _checkForQuorum(digest, request.signatures, true);
  says: a withdrawal request needs a quorum of hot-key signatures
  for:
  - what
  - evidence-1
- id: len
  call: '0xf15e150a8d4685b6466b2d07b644635ccfca8b11'
  fn: validatorLength()(uint256)
  is: '3'
  says: the set has three validators
  for:
  - what
  - evidence-1
- id: tw
  call: '0xf15e150a8d4685b6466b2d07b644635ccfca8b11'
  fn: totalValidatorWeight()(uint256)
  is: '3000000'
  says: the total weight is 3,000,000, so two validators make a quorum
  for:
  - what
  - evidence-1
- id: paused
  call: '0xf15e150a8d4685b6466b2d07b644635ccfca8b11'
  fn: paused()(bool)
  is: 'false'
  says: the bridge is not paused
  for:
  - notes
- id: deposit
  source: '0xf15e150a8d4685b6466b2d07b644635ccfca8b11'
  file: Bridge.sol
  line: 807
  has: IERC20(token).safeTransferFrom(owner_, address(this), amount);
  says: deposits move the user's tokens into the bridge
  for:
  - what
  - whose
- id: finalize
  source: '0xf15e150a8d4685b6466b2d07b644635ccfca8b11'
  file: Bridge.sol
  lines:
  - 781
  - 784
  has: IERC20(pWithdrawal.token).safeTransfer( pWithdrawal.receiver, pWithdrawal.amount );
  says: a finalized withdrawal pays the receiver from the bridge's tokens
  for:
  - what
  - evidence-2
  - justification
- id: uvs-cold
  source: '0xf15e150a8d4685b6466b2d07b644635ccfca8b11'
  file: Bridge.sol
  line: 255
  has: _checkForQuorum(digest, signatures, false);
  says: a new validator set needs a quorum of cold-key signatures
  for:
  - evidence-3
  - notes
- id: owner
  call: '0xf15e150a8d4685b6466b2d07b644635ccfca8b11'
  fn: owner()(address)
  is: '0x4809463301dea62bebf2afa086227eb95e386f22'
  says: the owner is the admin contract 0x48094633...6f22
  for:
  - evidence-3
  - notes
- id: relayer-only
  source: '0xf15e150a8d4685b6466b2d07b644635ccfca8b11'
  file: Bridge.sol
  line: 757
  has: ) public whenNotPaused onlyRelayer nonReentrant {
  says: only a relayer finalizes a withdrawal
  for:
  - what
  - evidence-2
  - justification
- id: dispute-period
  source: '0xf15e150a8d4685b6466b2d07b644635ccfca8b11'
  file: Bridge.sol
  line: 36
  has: uint256 public constant DISPUTE_PERIOD = 15 minutes;
  says: a withdrawal waits 15 minutes, during which a disputer can stop it
  for:
  - evidence-2
  - notes
- id: no-proxy
  storage: '0xf15e150a8d4685b6466b2d07b644635ccfca8b11'
  slot: '0x360894a13ba1a3210667c828492db98dca3e2076cc3735a920a3ca505d382bbc'
  is: 0
  says: the EIP-1967 implementation slot is empty, so the address is not a proxy
  for:
  - evidence-3
  - justification
- id: no-upgrade
  selector: '0xf15e150a8d4685b6466b2d07b644635ccfca8b11'
  fn: upgradeTo(address)
  absent: true
  says: the code has no upgrade function
  for:
  - action
  - evidence-3
  - justification
- id: relayer-setter
  source: "0xf15e150a8d4685b6466b2d07b644635ccfca8b11"
  file: Bridge.sol
  lines: [194, 195]
  has: "function updateRelayer(address _relayer, bool update) external onlyOwner {"
  says: "the owner adds and removes relayers"
  for: [evidence-3, justification, action, notes]
- id: owner-admin
  call: "0x4809463301dea62bebf2afa086227eb95e386f22"
  fn: "owner()(address)"
  is: "0xaca6280bb93f4e80176895be425e7e832fa687d8"
  says: "one account runs the owner contract"
  for: [evidence-3, notes]
- id: admin-code
  code: "0xaca6280bb93f4e80176895be425e7e832fa687d8"
  is: empty
  says: "that account is a plain account"
  for: [evidence-3, notes]
- id: admin-role
  call: "0x4809463301dea62bebf2afa086227eb95e386f22"
  data: "0x2f2ff15d1e06e528b0582db0c7c1cf1ab972ed41480bb43843a17348b6095ca0fcef25d8000000000000000000000000aca6280bb93f4e80176895be425e7e832fa687d8"
  from: "0xaca6280bb93f4e80176895be425e7e832fa687d8"
  is: "0x"
  says: "it can give itself the role that sets relayers"
  for: [evidence-3, justification, notes]
- id: owner-sets-relayer
  call: "0xf15e150a8d4685b6466b2d07b644635ccfca8b11"
  data: "0x9dbf5eca000000000000000000000000ca11bde05977b3631167028862be2a173976ca110000000000000000000000000000000000000000000000000000000000000001"
  from: "0x4809463301dea62bebf2afa086227eb95e386f22"
  is: "0x"
  says: "the owner contract can make any address a relayer, a contract included"
  for: [evidence-3, justification, action, notes]
- id: relayer-refused
  call: "0xf15e150a8d4685b6466b2d07b644635ccfca8b11"
  data: "0x9dbf5eca000000000000000000000000000000000000000000000000000000000000dead0000000000000000000000000000000000000000000000000000000000000001"
  from: "0x000000000000000000000000000000000000dead"
  reverts: true
  says: "another account cannot"
  for: [notes]
sources:
- who: "skylenet:T-01a261e8-8d20-7160-bd8c-beb54c5406ad"
  date: 2026-12-10
  by: ai-assisted
  verdict: reported
reviews:
- who: "casparschwa:T-01a2617d-053f-7132-a702-957a7ced904a, Claude (Anthropic)"
  date: 2026-12-11
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: requestWithdraw recovers two of three hot-key ECDSA signatures; a relayer finalizes after 15 minutes; no upgrade"
  claims: "97ec9581bc001bc558f840c4258eebc0efe5e213c4acb77a6306220853d290b5"
- who: "parithosh:01a25a43-beea, Claude"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: finalizeWithdraw and swap, the two functions that pay out, take only relayers; the owner contract behind an admin role can change relayers; every check holds at the block"
  claims: "c99626221aace788ea23a327e179240f4f04a08318d51dac10e7fb44387303fa"
related: []
---

## What happens

This bridge holds users' deposits. A withdrawal is requested with ECDSA signatures of two of its three validators' hot keys and paid 15 minutes later when a relayer finalizes it. A quantum attacker who derives two hot keys and a relayer key can pay the deposits to any address.

## Evidence

- [requestWithdraw](https://etherscan.io/address/0xf15e150a8d4685b6466b2d07b644635ccfca8b11#code) recovers each signature with ECDSA and needs two thirds of the validators' weight, two of three.
- [finalizeWithdraw](https://etherscan.io/address/0xf15e150a8d4685b6466b2d07b644635ccfca8b11#code), relayer only, pays the receiver after a 15-minute dispute period.
- The bridge has no upgrade, but its [owner contract](https://etherscan.io/address/0x4809463301dea62bebf2afa086227eb95e386f22), run by one [account](https://etherscan.io/address/0xaca6280bb93f4e80176895be425e7e832fa687d8), adds and removes relayers. A contract can be the only one.

## Reviewer notes

### Mechanism

requestWithdraw (Bridge.sol 694-748) builds an EIP-712 digest and calls _checkForQuorum (864-930) with hot keys: each signature recovered with ECDSA.recover (890), matched to a validator's hot key, until 3 x weight >= 2 x total (three validators of weight 1,000,000). finalizeWithdraw (755-787) is whenNotPaused and onlyRelayer and pays after DISPUTE_PERIOD; disputeWithdrawal (513-) lets a disputer stop a pending one, and emergencyPause stops the bridge, which needs someone watching. The owner contract sets the relayers (updateRelayer, 194); a new validator set also needs cold-key signatures. swap (563) needs a relayer too. Rated MEDIUM (exposure rubric, R1): no upgrade, and a new validator set is again ECDSA, but the bridge's own administration can end the forgery. With a contract as the only relayer, a forged request is never paid unless that contract's own check passes. Withdrawals the validators sign to a new bridge are not counted as a fix. Users have no withdrawal without signatures.

### Checks

- eth_getCode at block 26,600,000: 17,872 bytes
- EIP-1967, EIP-1822, beacon and ZeppelinOS slots empty; not an EIP-1167 clone
- not a proxy: no DELEGATECALL opcode and no upgradeTo, upgradeToAndCall or upgrade selector
- owner() at block 26,600,000: 0x4809463301dea62bebf2afa086227eb95e386f22
- Sourcify/Blockscout for 0xf15e150a8d4685b6466b2d07b644635ccfca8b11: verified, name Bridge
- value at block 26,600,000: 0.00 ETH + 14 priced tokens = $6
- The bridge holds about $6 at block 26,600,000; deposits that arrive later are exposed the same way.
- Run on a fork at block 26,700,000: the admin account gave itself the role and added a relayer through the owner contract, whose source is not verified. The new relayer passed the relayer check and a stranger did not. The post-quantum contract itself was not built.
- Project left empty: no check names the team.

### History

- 2026-12-10: scaffolded by tools/new_finding.py at block 26600000.
- 2026-12-11: checked for #1543 against verified source; tied the action to its checks.
- 2026-12-26: the owner's control of the relayers named as the fix (#5330); the validators' own payout doesn't count (R1). MEDIUM kept.
