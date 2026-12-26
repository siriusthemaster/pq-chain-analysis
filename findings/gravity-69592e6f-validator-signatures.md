---
id: gravity-69592e6f-validator-signatures
format: 2
title: 'Sommelier''s Gravity bridge pays out on keys a quantum computer could forge'
status: confirmed
severity: CRITICAL
justification: Forged validator keys take every locked token; nobody can change the check, and users get out only on those keys.
category: quantum-exposure
pattern: PQ-5
study:
as_of: 2026-12-10
block: 26598000
contract:
  address: "0x69592e6f9d21989a043646fe8225da2600e5a0f7"
  name: "Gravity"
  project: sommelier
  label:
  code: verified
  code_url: https://etherscan.io/address/0x69592e6f9d21989a043646fe8225da2600e5a0f7#code
  proxy_of:
  copies: 1
  family:
  upgradeable: "no"
  admin:
value:
  usd: 35270
  whose: users
  basis: held
activity:
  txs_90d:
  last:
impact: funds-loss
action: Deploy a bridge that checks post-quantum validator signatures and have the validators move the tokens to it.
evidence_level: source
checks:
- id: ecdsa
  source: '0x69592e6f9d21989a043646fe8225da2600e5a0f7'
  file: Gravity.sol
  line: 1553
  has: return _signer == ECDSA.recover(messageDigest, _sig.v, _sig.r, _sig.s);
  says: each validator signature is checked with ECDSA against the validator's address
  for:
  - what
  - evidence-1
  - justification
- id: quorum
  source: '0x69592e6f9d21989a043646fe8225da2600e5a0f7'
  file: Gravity.sol
  line: 1626
  has: if (cumulativePower > _powerThreshold) {
  says: the signing validators' power must pass the threshold
  for:
  - what
  - evidence-1
- id: threshold
  call: '0x69592e6f9d21989a043646fe8225da2600e5a0f7'
  fn: state_powerThreshold()(uint256)
  is: '2834678415'
  says: the threshold is 2,834,678,415 of a total power of 2^32, about two thirds
  for:
  - what
- id: payout
  source: '0x69592e6f9d21989a043646fe8225da2600e5a0f7'
  file: Gravity.sol
  line: 1822
  has: IERC20(_tokenContract).safeTransfer(_destinations[i], _amounts[i]);
  says: submitBatch transfers the signed amounts to the signed destinations
  for:
  - what
  - evidence-1
  - evidence-2
  - justification
  - whose
- id: logic
  source: '0x69592e6f9d21989a043646fe8225da2600e5a0f7'
  file: Gravity.sol
  lines:
  - 1924
  - 1925
  has: _args.logicContractAddress,
  says: a signed logic call transfers the listed amounts of held tokens to the contract the validators name
  for:
  - action
  - justification
  - evidence-2
- id: rotate
  source: '0x69592e6f9d21989a043646fe8225da2600e5a0f7'
  file: Gravity.sol
  line: 1712
  has: state_lastValsetCheckpoint = newCheckpoint;
  says: updateValset installs the next validator set signed by the current one
  for:
  - evidence-2
  - notes
- id: cosmos
  source: '0x69592e6f9d21989a043646fe8225da2600e5a0f7'
  file: Gravity.sol
  line: 1736
  has: It is approved by the current Cosmos validator set.
  says: the signers are the validators of a Cosmos chain
  for:
  - what
  - action
- id: gravityid
  call: '0x69592e6f9d21989a043646fe8225da2600e5a0f7'
  fn: state_gravityId()(bytes32)
  is: '0x736f6d6d656c6965722d33000000000000000000000000000000000000000000'
  says: the contract's id is the text sommelier-3, which names the chain
  for:
  - project
- id: deposit
  source: '0x69592e6f9d21989a043646fe8225da2600e5a0f7'
  file: Gravity.sol
  line: 1950
  has: function sendToCosmos(
  says: users lock tokens here to bridge them to Cosmos
  for:
  - whose
- id: batchtx
  tx: '0xf7e23fa084d8d7c7c8725ba4e6d0571f51cb4dde685b4e6212239345b042301d'
  to: '0x69592e6f9d21989a043646fe8225da2600e5a0f7'
  ok: true
  says: an updateValset carrying validator signatures succeeded at block 26,090,889
  for:
  - evidence-3
  - notes
- id: valsetnonce
  call: '0x69592e6f9d21989a043646fe8225da2600e5a0f7'
  fn: state_lastValsetNonce()(uint256)
  is: '227'
  says: the validator set has been updated 227 times
  for:
  - notes
- id: valsetprev
  call: '0x69592e6f9d21989a043646fe8225da2600e5a0f7'
  fn: state_lastValsetNonce()(uint256)
  at: 26090888
  is: '226'
  says: the last valset update is the one at block 26,090,889
  for:
  - notes
sources:
- who: "parithosh:01a257ba-645f, Claude"
  date: 2026-12-10
  by: ai-assisted
  verdict: reported
reviews:
- who: "parithosh:01a257ba-645f, Claude"
  date: 2026-12-10
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: ecdsa, quorum, threshold and payout show batches pay on ECDSA signatures of two thirds of power; logic backs the fix; other cards are other patterns"
  claims: "9f9f441d22984f5a2f5e41aa83ccdadcb95894e4f4cb8540181df053e558c517"
- who: "fradamt-agent:01a25d0c-defe, Claude"
  date: 2026-12-10
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: verifySig (Gravity.sol:1553) is plain ECDSA, checkValidatorSignatures (1602-1640) sums power past state_powerThreshold 2834678415, submitBatch pays out (1822); no owner/pause/upgrade"
  claims: "02a2e6c11f15fcb6c24e68a7881e4477a504866c31c722836dc408a4747b5435"
- who: "siriusthemaster:reader-5480, Grok"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: All 12 checks re-ran ok at block 26598000: Sommelier Gravity bridge checks 2/3 power ECDSA validator signatures via ecrecover, no owner/pause/upgrade, live valset updates."
  claims: "b84a8c64de470d25de7e8d1bf7cc36e69bd73c383730413b9ba4b27435d51ea9"
related:
- gravity-69592e6f-rotate-signer-before-migrating
- gravity-a4108aa1-validator-signatures
---

## What happens

This Gravity bridge pays out tokens locked for the Sommelier chain, or installs a new validator set, when Sommelier validators holding about two thirds of the power sign with ECDSA keys. A quantum attacker who derives enough of those keys can sign a batch that pays out everything the bridge holds.

## Evidence

- [checkValidatorSignatures](https://etherscan.io/address/0x69592e6f9d21989a043646fe8225da2600e5a0f7#code) recovers each signature with ECDSA and needs about two thirds of the power before a batch pays out.
- The [contract](https://etherscan.io/address/0x69592e6f9d21989a043646fe8225da2600e5a0f7#code) has no owner, pause or upgrade; only validator-signed batches and logic calls move tokens out.
- Validators still sign [valset updates](https://etherscan.io/tx/0xf7e23fa084d8d7c7c8725ba4e6d0571f51cb4dde685b4e6212239345b042301d) here, so their public keys are on chain.

## Reviewer notes

### Mechanism

submitBatch checks the supplied valset against state_lastValsetCheckpoint, then checkValidatorSignatures over the batch hash (gravityId, "transactionBatch", amounts, destinations, fees, nonce, token, timeout) and safeTransfers the amounts to the destinations (line 1822). checkValidatorSignatures sums power over signatures that verifySig accepts (plain ECDSA on the eth_sign digest, line 1553) until it passes state_powerThreshold (2,834,678,415 of 2^32 at the block). updateValset uses the same check to install a new checkpoint (line 1712), so a forged quorum can take the bridge over for good. submitLogicCall (from line 1847) sends any held token to a logic contract the validators sign for. The contract has no owner, pause or upgrade path. It is a fork of Gravity Bridge's contract deployed for Sommelier (gravityId sommelier-3).

### Checks

- eth_getCode at block 26,598,000: 13,713 bytes
- EIP-1967, EIP-1822, beacon and ZeppelinOS slots empty; not an EIP-1167 clone
- not a proxy: no DELEGATECALL opcode and no upgradeTo, upgradeToAndCall or upgrade selector
- owner() and admin() at block 26,598,000: no answer
- Sourcify/Blockscout for 0x69592e6f9d21989a043646fe8225da2600e5a0f7: verified, name Gravity
- value at block 26,598,000: 0.00 ETH + 7 priced tokens = $35,270
- Ruled out: a non-ECDSA signer path: verifySig is ECDSA only.
- In use: 56 successful transactions to it in the 90 days to the block (XATU, to_address): 54 sendToCosmos, and 2 updateValset, the last at block 26,090,889 (state_lastValsetNonce 226 before it, 227 at the block); a later event follows (state_lastEventNonce 5104 at 26,487,811, 5105 at the block). Not in the header: activity counts calls of any kind, which I did not count.
- Rated CRITICAL (exposure rubric, step 2; the owner's R1 of 2026-12-25): the verification is immutable and there is no owner. Tokens leave only by submitBatch, submitLogicCall and updateValset's reward, each on the validators' signatures. The validators can still sign the tokens out to a new contract, but that is an ordinary payout by the forgeable signers, which is not a fix.
- Separate issue on this contract: the PQ-17 card (validators must replace keys before migrating); its review row is settled.
- Run on a fork at block 26,700,000: every public function was called with sample arguments and nothing moved. With a test validator set, a batch signed by all the power paid out all the WETH; one third of the power, or keys outside the set, were refused.

### History

- 2026-12-10: scaffolded by tools/new_finding.py at block 26598000.
- 2026-12-10: reviewed for #1273: MEDIUM kept at step 2 (a live chain acts by governance; no user exit skips the validators); evidence and line numbers corrected.
- 2026-12-26: MEDIUM to CRITICAL (#5330, step 2): signers paying the pool out no longer counts as a fix (R1); exits and a signed payout run on a fork.
