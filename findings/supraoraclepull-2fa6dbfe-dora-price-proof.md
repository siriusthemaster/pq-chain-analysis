---
id: supraoraclepull-2fa6dbfe-dora-price-proof
format: 2
title: Supra's pull oracle trusts a BN254 BLS committee for fresh prices
status: confirmed
severity: MEDIUM
justification: "A recovered committee key can pass false prices; the owner can name another verifier, but no safe one exists yet."
category: classical-exposure
pattern: PQ-6
study:
as_of: 2026-12-08
block: 26588000
contract:
  address: "0x2fa6dbfe4291136cf272e1a3294362b6651e8517"
  name: "SupraOraclePull"
  project:
  label:
  code: verified
  code_url: https://etherscan.io/address/0x2fa6dbfe4291136cf272e1a3294362b6651e8517#code
  proxy_of: "0xdee317b28dcce292859bd82f517de2037cc46b98"
  copies: 1
  family:
  upgradeable: "yes"
  admin: "0xa0c750cfdfd142c50cdacb9e430173f53b4eb3d5"
value:
  usd: 0
  whose: users
  basis: held
activity:
  txs_90d: 0
  last: 2025-12-04
impact: funds-loss
action: "Build a post-quantum verifier, then name it with updateSupraSValueVerifier, before a contract relies on these prices."
evidence_level: source
primitive: bn254
checks:
- id: root-check
  source: "0xdee317b28dcce292859bd82f517de2037cc46b98"
  file: src/SupraOraclePull_V2.sol
  lines: [126, 126]
  has: "requireRootVerified(oracle.data[i].root, oracle.data[i].sigs, oracle.data[i].committee_id);"
  says: verifyOracleProof checks each previously unseen batch root before trusting prices in it
  for: [what, evidence-1]
- id: require-root
  source: "0xdee317b28dcce292859bd82f517de2037cc46b98"
  file: src/SupraOraclePull_V2.sol
  lines: [469, 476]
  has: "abi.encodeCall(ISupraSValueFeedVerifier.requireHashVerified_V2, (root, sigs, committee_id))"
  says: the root check is a staticcall into the verifier, reverting the whole call if it fails
  for: [what, evidence-1]
- id: write
  source: "0xdee317b28dcce292859bd82f517de2037cc46b98"
  file: src/SupraOraclePull_V2.sol
  lines: [381, 386]
  has: "supraSValueFeedStorage.restrictedSetSupraStorage(_pair, bytes32(r));"
  says: packData writes qualifying price updates to Supra's storage
  for: [what, evidence-1]
- id: freshness
  source: "0xdee317b28dcce292859bd82f517de2037cc46b98"
  file: src/SupraOraclePull_V2.sol
  lines: [145, 159]
  has: "round > lastRound"
  says: a leaf updates storage and supplies the returned price only when its round is newer and within the allowlisted time window
  for: [what, notes]
- id: verifier
  call: "0x2fa6dbfe4291136cf272e1a3294362b6651e8517"
  fn: checkSupraSValueVerifier()(address)
  is: "0x658408aa8ad72c4b553eba82ea74d99c651ea16b"
  says: the pull's verifier, a BN254 BLS check (see the verifier's own finding)
  for: [what, evidence-1]
- id: upgrade
  source: "0xdee317b28dcce292859bd82f517de2037cc46b98"
  file: src/SupraOraclePull_V2.sol
  line: 106
  has: "function _authorizeUpgrade(address newImplementation) internal virtual override onlyOwner {}"
  says: the owner can upgrade the pull
  for: [justification, action]
- id: repoint
  source: "0xdee317b28dcce292859bd82f517de2037cc46b98"
  file: src/SupraOraclePull_V2.sol
  line: 456
  has: "function updateSupraSValueVerifier(ISupraSValueFeedVerifier supraSvalueVerifier) external onlyOwner {"
  says: the owner can point the pull at a new verifier without an upgrade
  for: [justification, action, evidence-2]
- id: owner
  call: "0x2fa6dbfe4291136cf272e1a3294362b6651e8517"
  fn: owner()(address)
  is: "0xa0c750cfdfd142c50cdacb9e430173f53b4eb3d5"
  says: the pull's owner
  for: [admin, justification, evidence-2]
- id: owner-eoa
  code: "0xa0c750cfdfd142c50cdacb9e430173f53b4eb3d5"
  is: empty
  says: the owner is one account without code
  for: [justification, notes]
- id: last-call
  tx: "0xa34a967afed8a6a3f7801ebbf515a79f6abd8f2024b27109e83d6b538231f6dd"
  to: "0x2fa6dbfe4291136cf272e1a3294362b6651e8517"
  ok: true
  says: the pull's most recent call, verifyOracleProof, succeeded
  for: [notes]
sources:
- who: "CPerezz:01a257fe"
  date: 2026-12-09
  by: ai-assisted
  verdict: reported
reviews:
- who: "parithosh:01a25a85-8c20, OpenAI (GPT)"
  date: 2026-12-09
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: OpenAI (GPT): The active pull checks fresh roots through the configured BLS verifier; its owner can replace the verifier by changing one setting."
  claims: "6261531642fdaef28528a6edc37672bda6366b02facc7a0af765ecc0dba512f8"
- who: "CPerezz:census-01a28342-StampG, Claude"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: Pull's requireRootVerified staticcalls the BN254 BLS verifier (SupraOraclePull_V2.sol:126,469-476); owner (EOA) repoints it via updateSupraSValueVerifier (456); packData stores fresh prices; no dollar figure."
  claims: "de9f06e3c7e52904f66d525b9ae869c5b9f07f6841c15865cf927d91ec42889e"
related: [suprasvaluefeedverifier-658408aa-dora-committee-bls]
---

## What happens

Supra's pull oracle checks new price batches against a BN254 BLS committee key. A quantum computer could recover that
key and authenticate false prices. The pull can store and return them if they pass its freshness checks. A consumer
that relies on those prices could lose funds.

## Evidence

- In the [verified source](https://etherscan.io/address/0xdee317b28dcce292859bd82f517de2037cc46b98#code),
  verifyOracleProof calls requireRootVerified, which reverts the whole call if the
  [verifier](https://etherscan.io/address/0x658408aa8ad72c4b553eba82ea74d99c651ea16b#code)'s BN254 check fails.
- The [owner](https://etherscan.io/address/0xa0c750cfdfd142c50cdacb9e430173f53b4eb3d5) can point this contract at a
  new verifier (updateSupraSValueVerifier) without an upgrade.

## Reviewer notes

### Mechanism

verifyOracleProof checks previously unseen roots through requireRootVerified, a staticcall to the configured verifier
that reverts on failure. The pull checks each cluster's leaves against the root. It stores and returns fresh prices;
old rounds can return a stored price instead, and too-far-future rounds revert. The related verifier finding covers
the BLS check itself. At this address the fix is a setting: the owner can repoint the pull to a replacement verifier
through updateSupraSValueVerifier. It can only name another
verifier, and no post-quantum one exists yet: MEDIUM at step 3 (the owner's census session, 2026-12-26). No downstream loss is asserted as an observed fact.

### Checks

- Block 26,588,000: implementation, owner, the verifier it uses.
- Supra's docs list this address as Ethereum mainnet's pull contract
  (docs.supra.com/oracles/data-feeds/pull-oracle/networks).
- The December 2025 transaction succeeded at this address. An inventory of downstream users is outside this card.

### History

- 2026-12-09: filed by CPerezz:01a257fe from the curve-precompile census (BN254 users).
- 2026-12-26: LOW to MEDIUM (#5330): a setting that can only name something with no post-quantum version yet is not a fix (the owner's census session, 2026-12-26).
