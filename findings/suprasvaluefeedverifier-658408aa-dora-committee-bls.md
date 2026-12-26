---
id: suprasvaluefeedverifier-658408aa-dora-committee-bls
format: 2
title: Supra price reports pass on a BLS committee key a quantum computer can recover
status: confirmed
severity: MEDIUM
justification: "False reports can pass; the owner can upgrade or replace this verifier, but a post-quantum one has to be built first."
category: classical-exposure
pattern: PQ-6
study:
as_of: 2026-12-08
block: 26588000
contract:
  address: "0x658408aa8ad72c4b553eba82ea74d99c651ea16b"
  name: "SupraSValueFeedVerifier"
  project:
  label:
  code: verified
  code_url: https://etherscan.io/address/0x658408aa8ad72c4b553eba82ea74d99c651ea16b#code
  proxy_of: "0xb667cb57964ed18a08a301ca4acbdc517e0f76b9"
  copies: 1
  family:
  upgradeable: "yes"
  admin: "0xa0c750cfdfd142c50cdacb9e430173f53b4eb3d5"
value:
  usd: 0
  whose: users
  basis: held
activity:
  txs_90d:
  last:
impact: funds-loss
action: "Build a post-quantum verifier, then name it in both the pull and the price store, or upgrade this one."
evidence_level: source
primitive: bn254
checks:
- id: pairing
  source: "0xb667cb57964ed18a08a301ca4acbdc517e0f76b9"
  file: src/SupraSValueFeedVerifier.sol
  lines: [323, 335]
  has: "(checkSuccess, callSuccess) = BLS.verifySingle( _signature, committee_public_key[committee_id],"
  says: requireHashVerified_V2 checks the signature against the committee's stored public key
  for: [what, evidence-1]
- id: reverts
  source: "0xb667cb57964ed18a08a301ca4acbdc517e0f76b9"
  file: src/SupraSValueFeedVerifier.sol
  lines: [336, 341]
  has: "if (!checkSuccess) { revert BLSIncorrectInputMessaage(); }"
  says: a signature that does not verify makes the call revert
  for: [what, evidence-1]
- id: precompile
  source: "0xb667cb57964ed18a08a301ca4acbdc517e0f76b9"
  file: src/BLS.sol
  line: 50
  has: "callSuccess := staticcall(precompileGasCost, 8, input, 384, out, 0x20)"
  says: the check is a BN254 pairing (precompile 0x08)
  for: [what, evidence-1]
- id: key-0
  call: "0x658408aa8ad72c4b553eba82ea74d99c651ea16b"
  fn: checkCommitteePublicKey(uint256)(uint256[4])
  args: [0]
  is: [18769719897073803542160842984821337080876324701345678822667783742350638616842, 2914681278079065415298950283468478778613825955913442854791594235989686659775, 3619030677808288104827759159989597304318736229670246566638318937685307611362, 2370079364425263439609224035426971861812486956576021958110986036707009263320]
  says: committee 0's BN254 public key is stored on chain, so a quantum computer can recover its secret
  for: [what]
- id: key-1
  call: "0x658408aa8ad72c4b553eba82ea74d99c651ea16b"
  fn: checkCommitteePublicKey(uint256)(uint256[4])
  args: [1]
  is: [20982769356847847129139684434320757646117886166367193452903155538836038267627, 16830477036931434499162021652676052489863071368119104499721437960169511441141, 13543011747375249836232887852252672200997705160431796125066041058015442076967, 2152694679106683731847750525899669999211345179676526666276289345699187487202]
  says: committee 1 has a stored BN254 public key too
  for: [notes]
- id: push-path
  source: "0xb667cb57964ed18a08a301ca4acbdc517e0f76b9"
  file: src/SupraSValueFeedVerifier.sol
  lines: [237, 238]
  has: "requireVoteVerified(vote, sig);"
  says: processCluster also writes prices after a BLS check, against the single stored key
  for: [notes]
- id: pull-calls
  source: "0xdee317b28dcce292859bd82f517de2037cc46b98"
  file: src/SupraOraclePull_V2.sol
  lines: [470, 475]
  has: "abi.encodeCall(ISupraSValueFeedVerifier.requireHashVerified_V2, (root, sigs, committee_id))"
  says: Supra's pull contract uses this check to authenticate previously unseen price roots
  for: [what, evidence-2]
- id: pull-points
  call: "0x2fa6dbfe4291136cf272e1a3294362b6651e8517"
  fn: checkSupraSValueVerifier()(address)
  is: "0x658408aa8ad72c4b553eba82ea74d99c651ea16b"
  says: the pull contract uses this verifier
  for: [what, evidence-2]
- id: storage-writer
  call: "0xd02cc7a670047b6b012556a88e275c685d25e0c9"
  fn: supraSValueFeedVerifier()(address)
  is: "0x658408aa8ad72c4b553eba82ea74d99c651ea16b"
  says: Supra's price storage lets this verifier write prices
  for: [notes]
- id: storage-implementation
  storage: "0xd02cc7a670047b6b012556a88e275c685d25e0c9"
  slot: "0x360894a13ba1a3210667c828492db98dca3e2076cc3735a920a3ca505d382bbc"
  is: "0xbb37c65aab92c41ec696c18600cabb4fc6309549"
  says: the price store uses the checked implementation
  for: [notes]
- id: storage-owner
  call: "0xd02cc7a670047b6b012556a88e275c685d25e0c9"
  fn: owner()(address)
  is: "0xa0c750cfdfd142c50cdacb9e430173f53b4eb3d5"
  says: the same account owns the price store
  for: [justification, action]
- id: storage-writer-guard
  source: "0xbb37c65aab92c41ec696c18600cabb4fc6309549"
  file: src/SupraSValueFeedStorage.sol
  lines: [70, 74]
  has: "msg.sender != supraSValueFeedVerifier && msg.sender != supraPull"
  says: only the configured verifier and pull can write through the restricted storage entry point
  for: [notes, justification]
- id: storage-repoint
  source: "0xbb37c65aab92c41ec696c18600cabb4fc6309549"
  file: src/SupraSValueFeedStorage.sol
  lines: [182, 189]
  has: "function updateSupraSValueFeedVerifier(address _supraSValueFeedVerifier) public onlyOwner"
  says: the price store owner can replace the verifier authorized to push updates
  for: [justification, action]
- id: upgrade
  source: "0xb667cb57964ed18a08a301ca4acbdc517e0f76b9"
  file: src/SupraSValueFeedVerifier.sol
  line: 198
  has: "function _authorizeUpgrade(address newImplementation) internal virtual override onlyOwner {}"
  says: the owner can upgrade the verifier
  for: [justification, action, evidence-2]
- id: key-set
  source: "0xb667cb57964ed18a08a301ca4acbdc517e0f76b9"
  file: src/SupraSValueFeedVerifier.sol
  line: 348
  has: "function updatePublicKey(uint256 committee_id, uint256[4] memory _publicKey, bool new_committee) public onlyOwner {"
  says: the owner can replace a committee key, with another BN254 key only
  for: [notes]
- id: repoint
  source: "0xdee317b28dcce292859bd82f517de2037cc46b98"
  file: src/SupraOraclePull_V2.sol
  line: 456
  has: "function updateSupraSValueVerifier(ISupraSValueFeedVerifier supraSvalueVerifier) external onlyOwner {"
  says: the pull's owner can point it at another verifier
  for: [justification, action]
- id: owner
  call: "0x658408aa8ad72c4b553eba82ea74d99c651ea16b"
  fn: owner()(address)
  is: "0xa0c750cfdfd142c50cdacb9e430173f53b4eb3d5"
  says: the verifier's owner
  for: [admin, justification, evidence-2]
- id: pull-owner
  call: "0x2fa6dbfe4291136cf272e1a3294362b6651e8517"
  fn: owner()(address)
  is: "0xa0c750cfdfd142c50cdacb9e430173f53b4eb3d5"
  says: the same account owns the pull contract
  for: [justification, evidence-2]
- id: owner-eoa
  code: "0xa0c750cfdfd142c50cdacb9e430173f53b4eb3d5"
  is: empty
  says: the owner is one account without code
  for: [justification, notes]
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
  note: "tools/verify_card.py, another model, from --prepare: OpenAI (GPT): The pull and push paths use BN254 BLS and one owner can replace the verifier in both the pull and price store settings."
  claims: "9f71c5c9c66863ec28efac5474f7934a1794f33cde0039c47cc6d42f02cbcffe"
- who: "CPerezz:census-01a28342-StampG, Claude"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: requireHashVerified_V2 pairs against the stored committee key (SupraSValueFeedVerifier.sol:323-341, BLS.sol:50, precompile 8); push path processCluster writes the same storage; owner can upgrade or repoint; no dollar figure."
  claims: "e61204dd7bfb0611a0d6b798eef60e2189f0b18e72705bb771dea38ba7828767"
related: [supraoraclepull-2fa6dbfe-dora-price-proof]
---

## What happens

This verifier uses BN254 BLS committee keys to authenticate Supra price reports. A quantum computer could recover
the signing keys and make false reports pass. Both the pull oracle and the verifier's own push path can send prices
to storage, where a consumer that relies on them could lose funds.

## Evidence

- In the [verified source](https://etherscan.io/address/0xb667cb57964ed18a08a301ca4acbdc517e0f76b9#code),
  requireHashVerified_V2 reverts unless a BN254 pairing with the committee's stored public key passes.
- Supra's [pull contract](https://etherscan.io/address/0x2fa6dbfe4291136cf272e1a3294362b6651e8517#code) uses this
  verifier; one [owner account](https://etherscan.io/address/0xa0c750cfdfd142c50cdacb9e430173f53b4eb3d5) can upgrade both.

## Reviewer notes

### Mechanism

requireHashVerified_V2 reads the committee public key and uses the BN254 pairing precompile. The pull calls it for
each new root, checks its leaves and writes qualifying updates. processCluster is a separate push entry point: it
authenticates new votes through requireHashVerified_V1 and can write prices to the same storage. A recovered BLS
secret defeats the corresponding check. The same owner can upgrade the verifier or change the verifier settings in
both the pull and its storage. Repointing just the pull leaves the push path in place. Rated MEDIUM (step 3):
both settings can only name another verifier, and no post-quantum one exists yet
(the owner's census session, 2026-12-26).

### Checks

- Block 26,588,000: implementation, owner, committee keys 0 and 1, the pull's verifier and the storage's writer.
- The downstream consumer inventory is outside this card.

### History

- 2026-12-09: filed by CPerezz:01a257fe from the curve-precompile census (BN254 users).
- 2026-12-26: LOW to MEDIUM (#5330): a setting that can only name something with no post-quantum version yet is not a fix (the owner's census session, 2026-12-26).
