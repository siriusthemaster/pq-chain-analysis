---
id: bridge-9f452b7c-rotate-signer-before-migrating
format: 2
title: Gala bridge users wait on the authority's account vouching
status: candidate
severity: CRITICAL
justification: "If the authority's account takes real code, users' tokens lock for good: a new key needs its own signature."
category: migration-notice
pattern: PQ-17
study: eip-8151-impact
as_of: 2026-12-29
block: 26737400
contract:
  address: '0x9f452b7cc24e6e6fa690fe77cf5dd2ba3dbf1ed9'
  name: Bridge
  project: gala
  code: verified
  code_url: https://etherscan.io/address/0x137d4247fe6dda542ded9e1eb617726a90f2d975#code
  proxy_of: '0x137d4247fe6dda542ded9e1eb617726a90f2d975'
  copies: 1
  upgradeable: "yes"
value:
  usd: 15434
  whose: users
  basis: held
activity: {}
impact: funds-locked
unfixed: third-party
action: Sign a changeAuthorities message installing a new key before the authority's account moves to real code.
evidence_level: source
checks:
- id: c1
  source: '0x137d4247fe6dda542ded9e1eb617726a90f2d975'
  file: contracts/Authority.sol
  line: 35
  has: (address authority, ECDSA.RecoverError error) = ECDSA.tryRecover(digest, signature.v, signature.r, signature.s);
  says: verifyMessage recovers each signer with ECDSA tryRecover.
  for:
  - evidence-1
  - what
- id: c2
  source: '0x137d4247fe6dda542ded9e1eb617726a90f2d975'
  file: contracts/Authority.sol
  line: 36
  has: if (error != ECDSA.RecoverError.NoError || authority != getAuthority(signature.index)) {
  says: The recovered address must equal the indexed authority.
  for:
  - evidence-1
  - what
- id: c3
  source: '0x137d4247fe6dda542ded9e1eb617726a90f2d975'
  file: '@openzeppelin/contracts/utils/cryptography/ECDSA.sol'
  line: 157
  has: address signer = ecrecover(hash, v, r, s);
  says: tryRecover calls ecrecover.
  for:
  - notes
- id: q1
  source: '0x137d4247fe6dda542ded9e1eb617726a90f2d975'
  file: contracts/Authority.sol
  has: return 3 * sigLength >= 2 * allKeys;
  line: 48
  says: Quorum is two thirds of the authority set.
  for:
  - what
- id: chg
  source: '0x137d4247fe6dda542ded9e1eb617726a90f2d975'
  file: contracts/Governance.sol
  has: function changeAuthorities(Structs.VSM calldata message) external {
  says: changeAuthorities replaces the authority set
  line: 23
  for:
  - action
  - evidence-2
  - justification
  - what
- id: chg-ver
  source: '0x137d4247fe6dda542ded9e1eb617726a90f2d975'
  file: contracts/Governance.sol
  has: verifyAndUseGovernanceMessage(message);
  says: it needs a message signed by the current authorities
  line: 24
  for:
  - action
  - evidence-2
  - justification
  - what
- id: paused
  call: '0x9f452b7cc24e6e6fa690fe77cf5dd2ba3dbf1ed9'
  fn: paused()(bool)
  is: 'true'
  says: the bridge is paused at the block, so bridgeIn reverts
  for:
  - what
  - notes
- id: pause-owner
  call: '0x9f452b7cc24e6e6fa690fe77cf5dd2ba3dbf1ed9'
  fn: owner()(address)
  is: '0x1e74a6ef6a1ddba1c20ac865e78460fe305cf2af'
  says: the bridge's owner
  for:
  - what
  - notes
- id: pause-owner-code
  code: '0x1e74a6ef6a1ddba1c20ac865e78460fe305cf2af'
  is: contract
  says: the owner is a contract account
  for:
  - notes
- id: unpause-owner
  call: '0x9f452b7cc24e6e6fa690fe77cf5dd2ba3dbf1ed9'
  data: '0x3f4ba83a'
  from: '0x1e74a6ef6a1ddba1c20ac865e78460fe305cf2af'
  is: '0x'
  says: the owner can lift the pause with unpause()
  for:
  - what
  - notes
- id: unpause-stranger
  call: '0x9f452b7cc24e6e6fa690fe77cf5dd2ba3dbf1ed9'
  data: '0x3f4ba83a'
  from: '0x9999999999999999999999999999999999999999'
  reverts_with: 'Ownable: caller is not the owner'
  says: nobody else can
  for:
  - notes
- id: bridgein
  source: '0x137d4247fe6dda542ded9e1eb617726a90f2d975'
  file: contracts/BridgeIn.sol
  line: 29
  has: function bridgeIn(Structs.VSM calldata message) external whenNotPaused {
  says: any user may submit the authority-signed message that releases tokens
  for:
  - evidence-3
  - what
- id: release
  source: '0x137d4247fe6dda542ded9e1eb617726a90f2d975'
  file: contracts/BridgeIn.sol
  line: 145
  has: IGalaERC20(token).safeTransfer(recipient, amount);
  says: the released tokens go to the recipient named in the signed message
  for:
  - evidence-3
  - what
- id: amended
  ref: https://github.com/ethereum/EIPs/blob/aa898f9d7fb96663cb153d90f97319749a0bffa0/EIPS/eip-8151.md
  says: "ecRecover returns empty for rejected code unless the account's own code vouched in that transaction; 2,800 gas, plus 3,100 cold or 200 warm"
  for:
  - justification
  - what
- id: alen
  call: '0x9f452b7cc24e6e6fa690fe77cf5dd2ba3dbf1ed9'
  fn: authoritiesLength()(uint256)
  is: '1'
  says: the set has one authority
  for:
  - what
- id: au
  call: '0x9f452b7cc24e6e6fa690fe77cf5dd2ba3dbf1ed9'
  fn: getAuthority(uint256)(address)
  is: '0x6a8f7b3db5296b34548bdc6bdc1e1ddb6966acc4'
  says: the one authority
  args:
  - '0'
  for:
  - what
- id: au-eoa
  code: '0x6a8f7b3db5296b34548bdc6bdc1e1ddb6966acc4'
  is: empty
  says: the authority has no code today
  for:
  - justification
- id: whose
  call: '0xc02aaa39b223fe8d0a0e5c4f27ead9083c756cc2'
  fn: balanceOf(address)(uint256)
  args:
  - '0x9f452b7cc24e6e6fa690fe77cf5dd2ba3dbf1ed9'
  is: '4360412448528184119'
  says: the contract holds this WETH at the block, the funds it pays out to its users
  for:
  - whose
- id: upgrade-gov
  source: '0x137d4247fe6dda542ded9e1eb617726a90f2d975'
  file: Governance.sol
  line: 37
  has: function upgrade(Structs.VSM calldata message) external {
  says: a message signed by the current authorities upgrades the code
  for:
  - upgradeable
  - justification
sources:
- study: eip-8151-impact
  who: Claude (families read, judged from bytecode or placed by measured rules)
  date: 2026-11-19
  by: ai-assisted
  verdict: reported
reviews:
- who: r-9f452b7c, the row's refuter
  date: 2026-12-02
  by: ai-assisted
  verdict: confirmed
  note: agree, no objection
- who: reader-1, the reader who settled the row
  date: 2026-12-02
  by: ai-assisted
  verdict: confirmed
  rating: INFORMATIONAL
  note: 're-rated: Gala bridge authority must be replaced before moving to real code. Gala''s bridge releases funds
    and changes its authorities only on ECDSA signatures from two thirds of its authority set, which holds one key.
    If that key''s account moves to real code, releases, authority changes and upgrades all stop for good. An EIP-7702
    delegation keeps working. Sign a changeAuthorities message installing a new key before the authority''s account
    moves to real code. INFORMATIONAL PQ-17 (confirmed), re-rated from the old unrated entry. Refuter agreed.'
- who: "skylenet:T-01a28f1f-5ee4-7631-b36d-88218a0622ec, Amazon Ergo"
  date: 2026-12-19
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: Users submit the authority-signed bridgeIn message and changeAuthorities needs the current authority's signature, so users cannot make the key vouch; all checks re-ran at the block."
  claims: "46d2bfb801cb792256d1216439454a893eb41cf8b75892f56727d242fd92e262"
- who: "skylenet:T-01a28f1f-5ee4-7631-b36d-88218a0622ec, Amazon Ergo"
  date: 2026-12-19
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: Users submit the authority-signed bridgeIn message and changeAuthorities needs the current authority's signature, so users cannot make the key vouch; the WETH is users' and all checks re-ran at the block."
  claims: "68e6504ef53e6fd5c15abebb2d76ccb5c8aeb08d8acb87f89ac0a7e49c79eb9a"
- who: "parithosh:01a257b2-46d3, Claude"
  date: 2026-12-25
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: HIGH under R3/R4: users lose; only the authority, which governs this bridge by signature, can install a new key or upgrade in time. The checks were re-read at the card's block."
  claims: "4f9401550c1380bc514e77b10460d222655d74a29bf9658cb0b87405ba8053de"
- who: "skylenet:T-01a2ace1-0dbb-7185-9723-f2b4acb3c35a, DeepSeek"
  date: 2026-12-25
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: CRITICAL under R3/R4: one authority signs releases, rotations and upgrades; once it migrates nothing replaces it and users' tokens lock."
  claims: "eeea9038407ddeb5bebc858356fab7be383d2932b4699028b3b749ea24368b63"
- who: "siriusthemaster:reader, Grok"
  date: 2027-01-01
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: Accepted as a candidate: every check re-ran ok at block 26,737,400; paused() is true, the owner can unpause and a stranger cannot, and the card says the release path is dormant, not closed."
  claims: "551039edb63d74c1ba8faba390bf233fe464166971fc3783b01ee5b8dedbd8f1"
related: []
---

## What happens

Users release tokens with the authority's signed messages. The release path is paused at the block, and its owner can lift the pause. If the authority's account moves to real code, users cannot make it vouch, and changing the authority needs the same signature.

## Evidence

- [verifyMessage](https://etherscan.io/address/0x137d4247fe6dda542ded9e1eb617726a90f2d975#code) recovers each signature with ECDSA and matches it to the indexed authority.
- [changeAuthorities](https://etherscan.io/address/0x137d4247fe6dda542ded9e1eb617726a90f2d975#code) installs new authorities only on a message the current ones signed.
- [bridgeIn](https://etherscan.io/address/0x137d4247fe6dda542ded9e1eb617726a90f2d975#code) releases the tokens to the recipient named in the signed message; any user may submit it.

## Reviewer notes

### Mechanism

Authority.verifyMessage recovers each signature with ECDSA.tryRecover (line 35) and requires it to equal the indexed authority (line 36); quorum is two thirds of the set (line 48). The set has one authority, 0x6a8f7b3d, an account with no code (au, au-eoa); it replaced 0xf6901089 after the block the card was first written at. Users call bridgeIn (BridgeIn.sol line 29), which releases the tokens to the recipient named in the message (line 145), so the loser is the user, not the authority. changeAuthorities (Governance.sol line 23) and upgrade both call verifyAndUseGovernanceMessage first (line 24), so a rotation needs the same signature that stops working. Under the amended text only the authority account's own code can vouch for its signature, and a user submitting bridgeIn cannot make that code run first. The bridge holds about $15,000 of bridged tokens; most of the rest left through users' releases.

### Checks

- Paused: bridgeIn is whenNotPaused, paused() is true at the block, and the owner 0x1e74a6ef, a contract account, can call unpause() while another sender is refused. So the release path is dormant, not closed, and the rating follows what happens once the owner lifts the pause.
- Header facts: this address alone, at block 26,737,400.
- Ruled out: an ERC-1271 path: verifyMessage uses ECDSA only (line 35).
- Ruled out: a direct setter: setAuthorities is internal (Setters.sol line 13) and changeAuthorities, its only caller, needs a message signed by the current authority (chg, chg-ver).
- Amended EIP-8151: a user submits the release and cannot make the authority's account vouch; the rotation path needs the same signature.

### History

- 2026-11-19: reported by study eip-8151-impact.
- 2026-12-02: reviewed again and rewritten from checks that were re-run.
- 2026-12-19: re-read for the amended EIP-8151; users submit the authority's signed messages and cannot make its account vouch.
- 2026-12-25: #5326: INFORMATIONAL to HIGH under R3/R4 (the owner, 2026-12-25): users lose; only the authority, which governs this bridge by signature, can install a new key or upgrade in time.
- 2026-12-25: #5326: HIGH to CRITICAL by the lead's reading of 12:25 UTC (#5325): changeAuthorities and upgrade need the one authority's own signature, so once it has migrated nothing replaces it.
- 2026-12-29: #6492: the implementation was upgraded at block 26,451,728 to 0x137d4247 and the one authority is now 0x6a8f7b3d, still an account with no code; re-read at block 26,737,400. CRITICAL kept; the claims changed, so it needs a new check.
- 2026-12-31: the pause is stated: bridgeIn is paused at the block and the owner can lift it (siriusthemaster on #6503); rating unchanged.
