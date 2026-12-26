---
id: snpbridgereleasevault-02e60f97-validator-seals
format: 2
title: SNP release vault pays deposits on headers sealed by 3 of 4 fixed ECDSA keys
status: confirmed
severity: CRITICAL
justification: Three forged validator keys claim all its SNPAD; nobody can change them, and later payouts need their seals.
category: quantum-exposure
pattern: PQ-5
study:
as_of: 2026-12-10
block: 26600000
contract:
  address: "0x02e60f97feb25f9141e4e0a574b5b60d94b5eb27"
  name: "SNPBridgeReleaseVault"
  project:
  label:
  code: verified
  code_url: https://etherscan.io/address/0x02e60f97feb25f9141e4e0a574b5b60d94b5eb27#code
  proxy_of:
  copies: 1
  family:
  upgradeable: "no"
  admin:
value:
  usd: 0
  whose: mixed
  basis: held
activity:
  txs_90d:
  last:
impact: funds-loss
action: Deploy a vault pair that checks post-quantum seals; close this one, pay its deposits and take out the surplus before a forgery.
evidence_level: source
checks:
- id: seal
  source: '0x02e60f97feb25f9141e4e0a574b5b60d94b5eb27'
  file: contracts/eth/BridgeProofVerifier.sol
  line: 221
  has: address signer = ecrecover(digest, v, r, s);
  says: each header seal is recovered with ECDSA
  for:
  - what
  - evidence-1
  - justification
- id: bit
  source: '0x02e60f97feb25f9141e4e0a574b5b60d94b5eb27'
  file: contracts/eth/BridgeProofVerifier.sol
  lines:
  - 231
  - 236
  has: if (signer == V0) return 1;
  says: a recovered signer must be one of V0 to V3, else the call reverts
  for:
  - what
  - evidence-1
- id: imm
  source: '0x02e60f97feb25f9141e4e0a574b5b60d94b5eb27'
  file: contracts/eth/BridgeProofVerifier.sol
  lines:
  - 56
  - 59
  has: address public immutable V0;
  says: the four validators are immutables fixed at deployment
  for:
  - what
  - evidence-1
  - justification
- id: quorumsrc
  source: '0x02e60f97feb25f9141e4e0a574b5b60d94b5eb27'
  file: contracts/eth/BridgeProofVerifier.sol
  line: 210
  has: if (seals.length < QUORUM) revert InsufficientSeals(seals.length);
  says: a header needs at least QUORUM distinct validator seals
  for:
  - what
  - evidence-1
- id: quorum
  call: '0x02e60f97feb25f9141e4e0a574b5b60d94b5eb27'
  fn: QUORUM()(uint256)
  is: '3'
  says: three of the four validators must seal
  for:
  - what
  - evidence-1
- id: verify
  source: '0x02e60f97feb25f9141e4e0a574b5b60d94b5eb27'
  file: contracts/eth/BridgeProofVerifier.sol
  line: 136
  has: _checkSeals(keccak256(signingHeader), seals);
  says: every header proof goes through the seal check
  for:
  - what
  - evidence-2
- id: noupgrade
  source: '0x02e60f97feb25f9141e4e0a574b5b60d94b5eb27'
  file: contracts/eth/SNPBridgeReleaseVault.sol
  line: 27
  has: no upgrade
  says: the vault has no pause, no drain and no upgrade
  for:
  - evidence-3
  - justification
- id: fresh
  source: '0x02e60f97feb25f9141e4e0a574b5b60d94b5eb27'
  file: contracts/eth/SNPBridgeReleaseVault.sol
  line: 449
  has: _provenRoot(p);
  says: claim needs a sealed header
  for:
  - what
  - evidence-2
- id: cached
  source: '0x02e60f97feb25f9141e4e0a574b5b60d94b5eb27'
  file: contracts/eth/SNPBridgeReleaseVault.sol
  line: 458
  has: _requireValidRoot(root);
  says: claimCached needs a root cached earlier from a sealed header
  for:
  - notes
- id: classic
  source: '0x02e60f97feb25f9141e4e0a574b5b60d94b5eb27'
  file: contracts/eth/SNPBridgeReleaseVault.sol
  line: 467
  has: _verifyHeader(p.signingHeader, p.seals);
  says: claimClassic needs a sealed header
  for:
  - what
  - evidence-2
- id: reserve
  source: '0x02e60f97feb25f9141e4e0a574b5b60d94b5eb27'
  file: contracts/eth/SNPBridgeReleaseVault.sol
  line: 555
  has: _provenTotalDeposited(p);
  says: withdrawReserve needs a sealed header too
  for:
  - notes
- id: surplus
  source: '0x02e60f97feb25f9141e4e0a574b5b60d94b5eb27'
  file: contracts/eth/SNPBridgeReleaseVault.sol
  line: 559
  has: 'uint256 reserve = balance > owed ? balance - owed : 0;'
  says: the company may only take SNPAD above what is owed to depositors
  for:
  - whose
  - action
  - notes
- id: rescue
  source: '0x02e60f97feb25f9141e4e0a574b5b60d94b5eb27'
  file: contracts/eth/SNPBridgeReleaseVault.sol
  line: 626
  has: if (token == address(SNPAD)) revert CannotRescueSnpad();
  says: rescue cannot move SNPAD
  for:
  - evidence-3
  - notes
- id: todep
  source: '0x02e60f97feb25f9141e4e0a574b5b60d94b5eb27'
  file: contracts/eth/SNPBridgeReleaseVault.sol
  line: 445
  has: 100% to `d.depositor`
  says: claims pay the depositor
  for:
  - what
  - evidence-2
  - justification
- id: prefund
  source: '0x02e60f97feb25f9141e4e0a574b5b60d94b5eb27'
  file: contracts/eth/SNPBridgeReleaseVault.sol
  lines:
  - 13
  - 14
  has: from a reserve the company
  says: the vault pays deposits from a reserve the company prefunds
  for:
  - what
  - whose
- id: anycaller
  source: '0x02e60f97feb25f9141e4e0a574b5b60d94b5eb27'
  file: contracts/eth/SNPBridgeReleaseVault.sol
  lines:
  - 445
  - 446
  has: Any caller.
  says: anyone may send a depositor's claim, which pays the depositor in full
  for:
  - justification
  - action
  - notes
- id: anycaller3
  source: '0x02e60f97feb25f9141e4e0a574b5b60d94b5eb27'
  file: contracts/eth/SNPBridgeReleaseVault.sol
  lines:
  - 463
  - 464
  has: Any caller.
  says: claimClassic too is open to any caller and pays the depositor
  for:
  - notes
- id: companyonly
  source: '0x02e60f97feb25f9141e4e0a574b5b60d94b5eb27'
  file: contracts/eth/SNPBridgeReleaseVault.sol
  lines:
  - 551
  - 553
  has: if (msg.sender != company && (msg.sender != operator || operator == address(0))) {
  says: only the company or its operator withdraws the reserve, and it goes to the company
  for:
  - justification
  - action
  - notes
- id: redeploy
  source: '0x02e60f97feb25f9141e4e0a574b5b60d94b5eb27'
  file: contracts/eth/BridgeProofVerifier.sol
  line: 15
  has: The validator set is fixed at deploy time; a validator change means a redeploy.
  says: the code itself says a validator change means a new deployment
  for:
  - justification
  - action
  - notes
- id: stop
  source: '0x02e60f97feb25f9141e4e0a574b5b60d94b5eb27'
  file: contracts/eth/SNPBridgeReleaseVault.sol
  lines:
  - 1061
  - 1063
  has: if (block.timestamp < conflictUntil) revert ConflictStop(conflictUntil);
  says: claims stop only while a conflict stop runs
  for:
  - notes
- id: company
  call: '0x02e60f97feb25f9141e4e0a574b5b60d94b5eb27'
  fn: company()(address)
  is: '0x47c07b022033d7b76c33757c4bbdb55e4c96b33c'
  says: the company is 0x47c07b022033d7b76c33757c4bbdb55e4c96b33c
  for:
  - justification
  - action
  - notes
- id: companykey
  code: '0x47c07b022033d7b76c33757c4bbdb55e4c96b33c'
  is: delegation
  target: '0x63c0c19a282a1b52b07dd5a65b58948a07dae32b'
  says: the company is a key-held account with an EIP-7702 delegation, not a contract that cannot call
  for:
  - justification
  - notes
- id: companynonce
  nonce: '0x47c07b022033d7b76c33757c4bbdb55e4c96b33c'
  is: 13
  says: the company's account has sent 13 transactions
  for:
  - notes
- id: nostop
  call: '0x02e60f97feb25f9141e4e0a574b5b60d94b5eb27'
  fn: conflictUntil()(uint64)
  is: '0'
  says: no conflict stop has ever been set, so claims are open
  for:
  - what
  - notes
- id: bal
  call: '0x772358ef6ed3e18bde1263f7d229601c5fa81875'
  fn: balanceOf(address)(uint256)
  args:
  - '0x02e60f97feb25f9141e4e0a574b5b60d94b5eb27'
  is: '35650350914038840156242'
  says: the vault holds about 35,650 SNPAD (18 decimals)
  for:
  - what
  - evidence-2
  - whose
- id: v0
  call: '0x02e60f97feb25f9141e4e0a574b5b60d94b5eb27'
  fn: V0()(address)
  is: '0xae50f12be86692743c6bcca33dc9805e9d50d452'
  says: validator V0
  for:
  - notes
- id: v1
  call: '0x02e60f97feb25f9141e4e0a574b5b60d94b5eb27'
  fn: V1()(address)
  is: '0xd36be45f9b8dad634e5c665539e492e4339c8788'
  says: validator V1
  for:
  - notes
- id: v2
  call: '0x02e60f97feb25f9141e4e0a574b5b60d94b5eb27'
  fn: V2()(address)
  is: '0xe9029b670601435ea0d35367f800aadc8623c800'
  says: validator V2
  for:
  - notes
- id: v3
  call: '0x02e60f97feb25f9141e4e0a574b5b60d94b5eb27'
  fn: V3()(address)
  is: '0xef3a7614f2a57aed7ab71148e53022bd64f96bff'
  says: validator V3
  for:
  - notes
- id: surplus-age
  source: '0x02e60f97feb25f9141e4e0a574b5b60d94b5eb27'
  file: contracts/eth/SNPBridgeReleaseVault.sol
  line: 992
  has: 'if (h.timestamp + RESERVE_PROOF_MAX_AGE < block.timestamp) revert ProofTooOld(h.timestamp);'
  says: while the SNP vault is open the company needs a header sealed at most five minutes earlier
  for:
  - evidence-3
  - justification
  - notes
- id: cache-needs-seal
  source: '0x02e60f97feb25f9141e4e0a574b5b60d94b5eb27'
  file: contracts/eth/SNPBridgeReleaseVault.sol
  line: 439
  has: '(root, snpBlock) = _provenRoot(p);'
  says: a root is cached only from a sealed header
  for:
  - evidence-3
  - justification
  - notes
sources:
- who: "parithosh:01a257ba-645f, Claude"
  date: 2026-12-11
  by: ai-assisted
  verdict: reported
reviews:
- who: "casparschwa:T-01a2639a-307f-7309-abd8-a6f530e1b1f2, Claude (Anthropic)"
  date: 2026-12-11
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: 3 of 4 immutable validators seal headers by ecrecover (BridgeProofVerifier.sol 210-236); claims pay any proven deposit; conflictUntil 0 and SNPAD held: live"
  claims: "2c7f2db2d50ab6dd99c975892d511f07b13bbcbac6239ba34c9afc6acd638188"
- who: "siriusthemaster:reader-5478, Grok"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: All 30 checks re-ran ok at block 26600000: 3-of-4 immutable ECDSA validators (V0-V3) via ecrecover, no upgrade/rotation/SNPAD rescue, 35,650 SNPAD live vault."
  claims: "7e3c61376ac96f3395dad3a7266cebfab4fedd283486951db5390a6d564d0f78"
related: []
---

## What happens

A company prefunds this vault with SNPAD, and it pays each deposit made on the SNP chain once a block header sealed by 3 of its 4 fixed validators with ECDSA proves it. A quantum attacker with three validator keys can seal a false header and claim all it holds. Nobody can change the validators.

## Evidence

- [_checkSeals](https://etherscan.io/address/0x02e60f97feb25f9141e4e0a574b5b60d94b5eb27#code) recovers each seal with ecrecover and accepts only the four validators fixed in the code; three must seal.
- [claim and claimClassic](https://etherscan.io/address/0x02e60f97feb25f9141e4e0a574b5b60d94b5eb27#code) prove a deposit under a sealed header and pay its depositor; the vault holds about 35,650 SNPAD.
- The company takes out only the [surplus](https://etherscan.io/address/0x02e60f97feb25f9141e4e0a574b5b60d94b5eb27#code), on a header sealed in the last five minutes. A deposit newer than the last cached root also waits for new seals. There is no upgrade.

## Reviewer notes

### Mechanism

_verifyHeader (BridgeProofVerifier.sol 130-136) calls _checkSeals: at least QUORUM (3) seals, each recovered with ecrecover (221) and mapped by _validatorBit to one of the immutables V0-V3, else revert. claim (SNPBridgeReleaseVault.sol 447-453) proves the SNP vault's depositRoot from the sealed header's state root (_provenRoot, 969-975), checks the deposit leaf and pays d.depositor; claimClassic proves the status slot instead. A forged header carries any state root, so it proves deposits that never happened. The validators' public keys are recoverable from seals published in claims.

withdrawReserve (550-563), for the company or its operator, also needs a sealed header and pays only what exceeds the amount owed to depositors, which only the SNP chain records.

The path is live: no conflict stop runs (conflictUntil 0).

Rated CRITICAL (exposure rubric, R1, the owner, 2026-12-25). The validators are immutables and there is no upgrade. Without seals the company can set only its operator, its own address and the fees. What leaves without new seals is only a deposit under a root cached earlier (claimCached). Newer deposits and the company's surplus wait for the validators, whose seals on an ordinary payout are not a fix.

One orderly way out exists while the seals are honest: once the SNP vault is closed, one sealed header showing it serves for good (989-995), so the company can pay the last deposits and take the surplus. That still starts from the forgeable seals, before any forgery.

### Checks

- Not a proxy: the proxy slots are empty and the code has no DELEGATECALL; owner() and admin() give no answer.
- Run on a fork at block 26,700,000 with test keys in place of three validators: one false header claimed all 35,650 SNPAD; two seals were refused, and so were the real set's unknown keys. With no new seals, a deposit under a cached root was paid; a later one was refused, and so was the surplus, also on a header 5.5 minutes old. 41 other calls each as company, operator and stranger moved nothing.
- Events up to block 26,700,000: deposits 0 to 113 are all paid; the last of six roots was cached at block 26,442,378, so no newer deposit can be paid without new seals.
- Project left empty: no check names the team.

### History

- 2026-12-11: scaffolded by tools/new_finding.py at block 26600000.
- 2026-12-11: checked for task #1700 by a reader of another model family, from the verified source, at block 26,600,000. Re-rated HIGH to MEDIUM by step 2 of the exposure rubric (the first reader, on task #1577, had accepted HIGH): any caller can pay a deposit to its depositor and the company can withdraw the surplus, so the company alone can empty the vault and deploy a new one. `whose` set to mixed (a company-funded reserve that pays depositors); action rewritten for the company.
- 2026-12-26: re-rated MEDIUM to CRITICAL for #5330 (R1, the owner, 2026-12-25; step 2: no fix can be counted on, and users can't leave without the forgeable parts).
