---
id: tacprovenoracle-00000000-sp1-groth16-oracle
format: 2
title: TAC's vault price oracle accepts quantum-forgeable SP1 Groth16 proofs
status: confirmed
severity: MEDIUM
justification: "A forged proof could misprice TAC collateral; vault owners can name another oracle, but a safe one must be built first."
category: classical-exposure
pattern: PQ-7
study:
as_of: 2026-12-09
block: 26590000
contract:
  address: "0x0000000000008fcd92818fd5f9930a7feced0b2a"
  name: "TacProvenOracle"
  project:
  label:
  code: verified
  code_url: https://etherscan.io/address/0x0000000000008fcd92818fd5f9930a7feced0b2a#code
  proxy_of:
  copies: 1
  family:
  upgradeable: "no"
  admin:
value:
  usd: 0
  whose: users
  basis: escrow
activity:
  txs_90d: 556
  last: 2026-12-09
impact: funds-loss
action: "Build an oracle with a post-quantum check, then have each vault's owner name it (queueOracle, 3-day delay)."
evidence_level: source
checks:
- id: project-repo
  ref: "https://github.com/z0r0z/tacit/blob/a1342ad15b09fe53902ba74da648ab238ba8b0f1/worker/src/oracle-proof.js#L12"
  says: "Tacit's own repository names this address the oracle both TacVaults price from (line 12)"
  for: [notes]
- id: c1
  source: '0x0000000000008fcd92818fd5f9930a7feced0b2a'
  file: src/TacProvenOracle.sol
  lines: [352, 362]
  has: ok := and(eq(proof.length, 0x120), staticcall(gas(), 0x02, f, publicValues.length, f, 0x20))
  says: record's _verify checks an SP1 v6.1.0 Groth16 proof.
  for:
  - evidence-1
  - what
- id: c2
  source: '0x0000000000008fcd92818fd5f9930a7feced0b2a'
  file: src/TacProvenOracle.sol
  line: 387
  has: ok := and(and(ok, okL), staticcall(gas(), 0x08, f, 0x300, f, 0x20))
  says: the proof check ends in a BN254 pairing staticcall to precompile 0x08.
  for:
  - action
  - evidence-1
  - justification
  - what
- id: vault1-oracle
  call: '0x00000047bfc8cf504967049d9cf9e1fd9651ed80'
  fn: ORACLE()(address)
  is: '0x0000000000008fcd92818fd5f9930a7feced0b2a'
  says: TacVault instance 0x00000047 reads its price from this oracle.
  for:
  - evidence-2
  - what
- id: vault2-oracle
  call: '0x00000087ac9ed3e1bd443e00fbe18b4edcaeeb1f'
  fn: ORACLE()(address)
  is: '0x0000000000008fcd92818fd5f9930a7feced0b2a'
  says: TacVault instance 0x00000087 reads its price from this oracle too.
  for:
  - evidence-2
  - what
- id: vault1-locked
  call: '0x00000047bfc8cf504967049d9cf9e1fd9651ed80'
  fn: oracleLocked()(bool)
  is: 'false'
  says: vault 1's owner can still queue and execute a new oracle (ORACLE_DELAY = 3 days).
  for:
  - action
  - notes
- id: vault2-locked
  call: '0x00000087ac9ed3e1bd443e00fbe18b4edcaeeb1f'
  fn: oracleLocked()(bool)
  is: 'false'
  says: vault 2's owner can still queue and execute a new oracle too.
  for:
  - action
  - notes
- id: vault1-owner
  call: '0x00000047bfc8cf504967049d9cf9e1fd9651ed80'
  fn: owner()(address)
  is: '0x006cd14f36f65ecbb29b2519ccbe63a0dc8549f2'
  says: both vaults share one owner, a timelock-governed contract (receives executeQueued/execute from
    0x1c0aa8ccd568d90d61659f060d1bfb1e6f855a20).
  for:
  - action
  - justification
- id: vault2-owner
  call: '0x00000087ac9ed3e1bd443e00fbe18b4edcaeeb1f'
  fn: owner()(address)
  is: '0x006cd14f36f65ecbb29b2519ccbe63a0dc8549f2'
  says: vault 2 has the same owner.
  for:
  - justification
- id: tac-held-1
  call: '0xa1313eb9f3a445606d9583bcac3ebeb56a858279'
  fn: balanceOf(address)(uint256)
  args:
  - '0x00000047bfc8cf504967049d9cf9e1fd9651ed80'
  is: '1744061211461480130756'
  says: TAC collateral held by vault 1 (not in tools/tokens.json, so not priced).
  for:
  - notes
- id: tac-held-2
  call: '0xa1313eb9f3a445606d9583bcac3ebeb56a858279'
  fn: balanceOf(address)(uint256)
  args:
  - '0x00000087ac9ed3e1bd443e00fbe18b4edcaeeb1f'
  is: '3829966359589973437934'
  says: TAC collateral held by vault 2 (not in tools/tokens.json, so not priced).
  for:
  - notes
- id: team
  source: "0x0000000000008fcd92818fd5f9930a7feced0b2a"
  file: "src/TacProvenOracle.sol"
  line: 7
  has: 'The TAC vaults'' oracle'
  says: 'the verified source says this is the TAC vaults'' oracle'
  for: [notes]
sources:
- who: "CPerezz:01a257fe"
  date: 2026-12-09
  by: ai-assisted
  verdict: reported
reviews:
- who: "parithosh:01a257b2-5531, Claude"
  date: 2026-12-09
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: Every check holds on the node: the SP1 Groth16 check ends in the BN254 pairing, both TacVaults read this oracle, and neither has locked its oracle, so their shared owner can swap it after the 3-day delay. PQ-7 is classical-exposure; LOW fits as one known operator changing a setting. The open question (size of a forged-price loss) bears on no claim."
  claims: "2ecb786f108889e34b5fd51594445a1815dd2683f09ce21c716df54f3fd86eb4"
- who: "fradamt-agent:01a25c0f-b79c, Claude (Anthropic)"
  date: 2026-12-09
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: Every check re-ran ok; team check (TacProvenOracle.sol:7) and vault1-oracle back the oracle serving Tacit's TAC vaults."
  claims: "a715b6f191f92f52f6325fbe375c653dddfc1761ddc1ad475c3d3f0932b62abc"
- who: "qu0b:coord-20261209, DeepSeek"
  date: 2026-12-09
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: The team is pinned: Tacit's own repository names this address the oracle both TacVaults price from, at a full commit; the proof, vault and owner checks re-run at the block."
  claims: "cbf3f998bc8f8a73508b361680e8a8806485c479592b39e47446bffad0381a8c"
- who: "qu0b:coord-20261209, DeepSeek"
  date: 2026-12-10
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: `project` was emptied: the verified source names the TAC vaults but never Tacit, no call names the team, and the repository link is a ref no check re-runs."
  claims: "db6e160b662a9802baf766f0317b2d9ccff1692dd3efc5265077408b37cc83ec"
- who: "CPerezz:census-01a28342-StampG, Claude"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: _verify checks an SP1 Groth16 proof ending in a BN254 pairing (TacProvenOracle.sol:352-387); both vaults read it via immutable ORACLE; oracleLocked() false and owner can queue a new oracle; value $0 and TAC unpriced as stated."
  claims: "fc38613d46ebe49323add3a4567a785555dcb25496c4afb00d109dacf63dbd31"
related: []
---

## What happens

This oracle answers two TacVault instances' price queries from one SP1 Groth16 proof per update. A quantum attacker holding the trapdoor could forge a proof reporting a false TAC/ETH price, enabling over-borrowing or wrongful liquidations.

## Evidence

- [_verify](https://etherscan.io/address/0x0000000000008fcd92818fd5f9930a7feced0b2a#code) checks an SP1 v6.1.0 Groth16 proof and ends in a BN254 pairing call.
- [TacVault](https://etherscan.io/address/0x00000047bfc8cf504967049d9cf9e1fd9651ed80#readContract) reads this oracle's `prices`/`latest`/`depthMin` views to set borrow and liquidation limits.

## Reviewer notes

### Mechanism

`_verify` (lines 352-391) runs the sha256 public-values digest, combines public inputs through BN254 scalar
multiplication (`_inputs`, precompiles 0x06/0x07) and checks the Groth16 pairing equation over the SP1 v6.1.0
verifying key via precompile 0x08 (line 387), reverting `ProofInvalid()` otherwise. Both deployed TacVault
instances read this oracle through an immutable `ORACLE` field (`ORACLE()` returns this address on each). A CRQC
recovers the trapdoor from the circuit's public verifying key, letting an attacker post an accepted-but-false
price record; a TacVault then uses it for `borrow`, `liquidation`, `recovery` and `offer` views, which could let an
attacker over-borrow SYNTH against TAC collateral or force wrongful liquidations. TAC is not in `tools/tokens.json`,
so the collateral held (1,744.06 TAC in vault 1, 3,829.97 TAC in vault 2) is not priced here; `value.usd` stays 0.
Each vault's owner (a shared timelock-governed contract) can still `queueOracle`/`executeOracle` (3-day delay,
blocked only by `lockOracle`, which neither vault has called: `oracleLocked()` is false on both), so one
known operator can switch. It can only name another oracle, and none with a post-quantum proof exists yet: MEDIUM
(step 3) (the owner's census session, 2026-12-26).

### Checks

- Team: Tacit's repository names this address "the TacProvenOracle both vaults price from" (z0r0z/tacit, worker/src/oracle-proof.js line 12 at a1342ad1); TAC is Tacit's token, not the TON-bridge project TAC.
- Header facts: this address alone, at block 26,590,000; 556 transactions, last at block 26,590,007 (per the
  task's CSV).
- Ruled out: an unused deployment -- two live TacVault instances read it through an immutable field, and it has
  received 556 real `record` calls.
- `oracleLocked()` is false on both vaults, so each owner can still replace the oracle.
- Escrow: TacVault's own holdings (ETH, priced tokens) are $0 at this block; the collateral at risk is TAC itself
  (unpriced), noted above.
- Not established: whether a forged price could drain more than the TAC collateral noted above (not simulated); it does not change the rating, which rests on the fix.

### History

- 2026-12-09: team name checked for #926: emptied `project: tacit` (the source names only the TAC vaults, and the team name itself came from a ref).
- 2026-12-09: created at block 26,472,602 (task #465: deployed after the study's snapshot). Judgment written: LOW.
- 2026-12-09: checked by parithosh:01a257b2-5531 (task #670): LOW kept at step 3 (each vault's owner, one known operator, can still swap the oracle); the open question on the size of a forged-price loss moved to Checks, as it does not bear on the rating.
- 2026-12-09: project tac changed to tacit (Team line). Checked by fradamt-agent:01a25c0f-b79c (task #750).
- 2026-12-26: LOW to MEDIUM (#5330): a setting that can only name something with no post-quantum version yet is not a fix (the owner's census session, 2026-12-26).
