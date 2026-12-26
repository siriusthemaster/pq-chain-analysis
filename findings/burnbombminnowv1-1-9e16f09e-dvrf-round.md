---
id: burnbombminnowv1-1-9e16f09e-dvrf-round
format: 2
title: BurnBomb picks its winning slot from Supra rounds a quantum computer foresees
status: confirmed
severity: MEDIUM
justification: "A recovered Supra key foresees the winning slot; the owner can choose only between Supra and Chainlink, both forgeable."
category: classical-exposure
pattern: PQ-6
study:
as_of: 2026-12-08
block: 26588000
contract:
  address: "0x9e16f09ef9d1b122d90cca704fdb9415207b2f8c"
  name: "BurnBombMinnowV1_1"
  project:
  label:
  code: verified
  code_url: https://etherscan.io/address/0x9e16f09ef9d1b122d90cca704fdb9415207b2f8c#code
  proxy_of:
  copies: 1
  family:
  upgradeable: config-only
  admin: "0x634989990acb7f95d07ac09a6c35491ac8dfa3cf"
value:
  usd: 0
  whose: users
  basis: held
activity:
  txs_90d: 0
  last:
impact: funds-loss
action: "Build a version on a post-quantum source of randomness; the switch here chooses only between Supra and Chainlink."
evidence_level: source
checks:
- id: callback
  source: "0x9e16f09ef9d1b122d90cca704fdb9415207b2f8c"
  file: BurnBombMinnowV1_1.sol
  line: 1076
  has: "if (msg.sender != s_supraRouter) revert OnlySupraRouter();"
  says: supraCallback accepts randomness only from Supra's router
  for: [what, evidence-1]
- id: router
  call: "0x9e16f09ef9d1b122d90cca704fdb9415207b2f8c"
  fn: s_supraRouter()(address)
  is: "0x23726e27ec79d421cf58c815d37748afcafec9e4"
  says: the router it trusts
  for: [what, evidence-1]
- id: word
  source: "0x9e16f09ef9d1b122d90cca704fdb9415207b2f8c"
  file: BurnBombMinnowV1_1.sol
  line: 1105
  has: "r.randomWord = randomWord;"
  says: the first oracle to answer sets the round's random word
  for: [what, evidence-1]
- id: slot
  source: "0x9e16f09ef9d1b122d90cca704fdb9415207b2f8c"
  file: BurnBombMinnowV1_1.sol
  line: 1160
  has: "uint16 target = uint16(r.randomWord % NUM_SLOTS);"
  says: the word picks the target slot
  for: [what, evidence-1]
- id: chainlink-off
  call: "0x9e16f09ef9d1b122d90cca704fdb9415207b2f8c"
  fn: chainlinkDisabled()(bool)
  is: true
  says: Chainlink is disabled, so Supra alone answers
  for: [what, notes]
- id: disable
  source: "0x9e16f09ef9d1b122d90cca704fdb9415207b2f8c"
  file: BurnBombMinnowV1_1.sol
  line: 1357
  has: "function disableOracle(uint8 oracle) external onlyOwner adminNotFrozen {"
  says: the owner can disable an oracle (after enabling the other)
  for: [action, justification, upgradeable]
- id: owner
  call: "0x9e16f09ef9d1b122d90cca704fdb9415207b2f8c"
  fn: owner()(address)
  is: "0x634989990acb7f95d07ac09a6c35491ac8dfa3cf"
  says: the game's owner, one account
  for: [notes]
- id: router-generator
  storage: "0x23726e27ec79d421cf58c815d37748afcafec9e4"
  slot: 4
  is: "0x000000000000000000000001b24efe202dfcd2c0aed293d0078863fbcb84f9eb"
  says: Supra's router forwards rounds only from the generator 0xb24efe20, which checks them with one BN254 BLS key
  for: [what, evidence-2]
- id: gen-pairing
  source: "0x343027e1b7fa744679cd2596b2f7b4c823d939b1"
  file: BLS.sol
  line: 44
  has: "callSuccess := staticcall(precompileGasCost, 8, input, 384, out, 0x20)"
  says: the generator's check is a BN254 pairing
  for: [what, evidence-2]
- id: no-proxy
  storage: "0x9e16f09ef9d1b122d90cca704fdb9415207b2f8c"
  slot: "0x360894a13ba1a3210667c828492db98dca3e2076cc3735a920a3ca505d382bbc"
  is: 0
  says: not an EIP-1967 proxy
  for: [notes, upgradeable]
- id: entry-closed
  source: "0x9e16f09ef9d1b122d90cca704fdb9415207b2f8c"
  file: LifecycleLib.sol
  line: 95
  has: "if (p != P_SEEDING && p != P_ACTIVE && p != P_FINAL_COUNTDOWN) revert WrongPhase();"
  says: no one can take a slot once the round leaves its entry phases
  for: [what, notes]
- id: closes-to-request
  source: "0x9e16f09ef9d1b122d90cca704fdb9415207b2f8c"
  file: LifecycleLib.sol
  line: 178
  has: "r.phase = P_READY_TO_REQUEST_RANDOMNESS;"
  says: the round closes for entry just before settle() requests the word
  for: [what, notes]
- id: retry-needs-timeout
  source: "0x9e16f09ef9d1b122d90cca704fdb9415207b2f8c"
  file: AdminLib.sol
  line: 118
  has: "if (block.timestamp < r.vrfRequestedAt + vrfRetryTimeout) revert VrfTooEarly();"
  says: a stuck round can be re-requested only after the 30-minute timeout, and a retry asks for a new word
  for: [justification, notes]
- id: stuck-refundable
  source: "0x9e16f09ef9d1b122d90cca704fdb9415207b2f8c"
  file: AdminLib.sol
  line: 140
  has: "if (block.timestamp < r.firstVrfRequestedAt + emergencyRefundDelay) revert EmergencyTooEarly();"
  says: after the emergency delay anyone can move a stuck round to a refund instead of a payout
  for: [justification, notes]
- id: chainlink-fixed
  source: "0x9e16f09ef9d1b122d90cca704fdb9415207b2f8c"
  file: "project/src/BurnBombMinnowV1_1.sol"
  line: 362
  has: "IVRFCoordinatorV2Plus public immutable s_vrfCoordinator;"
  says: "the Chainlink coordinator it could switch to is fixed"
  for: [justification, action, notes]
sources:
- who: "parithosh:01a257ba-645f"
  date: 2026-12-09
  by: ai-assisted
  verdict: reported
reviews:
- who: "qu0b:coord-20261209, DeepSeek"
  date: 2026-12-09
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: The phase gate (LifecycleLib 95) and the request that follows it (178) close entry before the word exists; the retry needs 30 minutes and a new word (AdminLib 118), and the owner can switch oracles. LOW holds."
  claims: "fbb10ba8294de5d19c80356f80d0ef5680df8a9c71b85622c3b0faa3882d0f9a"
- who: "CPerezz:census-01a28342-StampE, Claude"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: Checks show supraCallback takes words only from Supra's router (line 1076), a BN254 pairing generator, chainlinkDisabled true, entry closed before the request; no other card covers it."
  claims: "1257676bf69e8a4c22e163cfd90efc1d558a69596b5dc832b507738de59acdfb"
related: []
---

## What happens

BurnBomb settles each round by picking a target slot from a random word. Chainlink is disabled, so the word comes
from Supra's dVRF, which one BN254 BLS key signs. A quantum computer that recovers that key knows the slot once the
round's randomness is requested.

## Evidence

- In the [verified source](https://etherscan.io/address/0x9e16f09ef9d1b122d90cca704fdb9415207b2f8c#code), supraCallback takes words only from Supra's router, and the first word picks the target slot.
- The router forwards rounds only from [Supra's generator](https://etherscan.io/address/0x343027e1b7fa744679cd2596b2f7b4c823d939b1#code), which checks them with a BN254 pairing against one key.

## Reviewer notes

### Mechanism

settle (996-1016) requests randomness once entries close; supraCallback (1075-1093) and Chainlink's callback route
to _processFulfillment (1095), first answer wins, and the word picks the target slot (1160). Supra's round hashes the
request block, so it is known only once requested. The owner 0x6349...a3cf can enableOracle and disableOracle (1357,
1377), which choose between Supra and Chainlink. Chainlink's VRF is itself ECVRF on secp256k1, and its
coordinator is immutable (line 362), so the fix is a new contract: MEDIUM (step 3)
(the owner's census session, 2026-12-26). 26 calls from block 25,188,420 to
25,215,724; none in the 90 days to the block.

### Checks

- Block 26,588,000: the bytecode markers and calls above; the heimdall 0.9.2 decompile under code/.
- Activity from XATU traces of the 90 days to the block.

### History

- 2026-12-09: filed from issue #383 (beacon contracts #365 left out) by parithosh:01a257ba-645f.
- 2026-12-09: question settled at block 26,588,000: a slot can be taken only while the round is in SEEDING, ACTIVE or FINAL_COUNTDOWN (LifecycleLib.sol 95) and the word is requested after that; a stuck round's retry needs 30 minutes and asks for a new word (AdminLib.sol 118), and past the emergency delay anyone may refund it instead (AdminLib.sol 140).
- 2026-12-09: confirmed LOW; upgradeable set to config-only (owner-only oracle switches, no proxy).
- 2026-12-26: LOW to MEDIUM (#5330): a setting that can only name something with no post-quantum version yet is not a fix (the owner's census session, 2026-12-26).
