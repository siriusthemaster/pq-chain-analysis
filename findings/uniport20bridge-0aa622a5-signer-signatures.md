---
id: uniport20bridge-0aa622a5-signer-signatures
format: 2
title: UNIPORT20 bridge mints its tokens on two signers' ECDSA signatures
status: confirmed
severity: MEDIUM
justification: Two forged signer keys mint unbacked tokens; the owner can stop minting while holders leave to a new bridge.
category: quantum-exposure
pattern: PQ-5
study:
as_of: 2026-12-10
block: 26600000
contract:
  address: "0x0aa622a534fe7ea17b59193777c16fe219853aa0"
  name: "UNIPORT20Bridge"
  project:
  label:
  code: verified
  code_url: https://etherscan.io/address/0x0aa622a534fe7ea17b59193777c16fe219853aa0#code
  proxy_of:
  copies: 1
  family:
  upgradeable: "no"
  admin: "0x5495dfc1ac430c296471bb3ec080d13d97abda52"
value:
  usd: 16
  whose: users
  basis: held
activity:
  txs_90d:
  last:
impact: funds-loss
action: Stop minting with setThreshold(0) while holders burn out, and deploy a bridge that checks post-quantum signatures.
evidence_level: source
checks:
- id: recover
  source: '0x0aa622a534fe7ea17b59193777c16fe219853aa0'
  file: UNIPORT20Bridge.sol
  line: 869
  has: address signer = ecrecover(digest, v, r, s);
  says: each mint signature is recovered with ecrecover
  for:
  - what
  - evidence-1
  - justification
- id: member
  source: '0x0aa622a534fe7ea17b59193777c16fe219853aa0'
  file: UNIPORT20Bridge.sol
  line: 870
  has: require(isSigner(signer), "invalid signer");
  says: the recovered address must be a stored signer
  for:
  - what
  - evidence-1
- id: threshold
  call: '0x0aa622a534fe7ea17b59193777c16fe219853aa0'
  fn: threshold()(uint256)
  is: 2
  says: two signer signatures are required
  for:
  - what
  - evidence-1
- id: mint
  source: '0x0aa622a534fe7ea17b59193777c16fe219853aa0'
  file: UNIPORT20Bridge.sol
  line: 881
  has: UNIPORT20(token).mint(to, amount);
  says: a signed mint mints the token to the recipient
  for:
  - what
  - evidence-2
  - justification
- id: burn
  source: '0x0aa622a534fe7ea17b59193777c16fe219853aa0'
  file: UNIPORT20Bridge.sol
  line: 910
  has: UNIPORT20(token).burn(amount);
  says: holders burn the tokens here to bridge them back
  for:
  - whose
  - evidence-2
- id: setter
  source: '0x0aa622a534fe7ea17b59193777c16fe219853aa0'
  file: UNIPORT20Bridge.sol
  line: 957
  has: function addSigner(address account) external onlyOwner {
  says: the owner adds signers, which are ECDSA keys
  for:
  - evidence-3
  - notes
- id: noupgrade
  source: '0x0aa622a534fe7ea17b59193777c16fe219853aa0'
  file: UNIPORT20Bridge.sol
  line: 718
  has: contract UNIPORT20Bridge is Ownable, ReentrancyGuard {
  says: the bridge inherits no upgrade mechanism
  for:
  - action
  - evidence-3
  - justification
- id: signers
  call: '0x0aa622a534fe7ea17b59193777c16fe219853aa0'
  fn: signers()(address[])
  is:
  - '0x26b88977be3f5bbe1471522b2d8d24eb988541e5'
  - '0x6cec7333029e1c2c23dccbc4322c703d4aaed591'
  says: two signers are stored at the block
  for:
  - what
  - notes
- id: setthreshold
  source: '0x0aa622a534fe7ea17b59193777c16fe219853aa0'
  file: UNIPORT20Bridge.sol
  line: 931
  has: function setThreshold(uint256 _threshold) external onlyOwner {
  says: the owner sets the signature threshold
  for:
  - evidence-3
- id: off-switch
  source: '0x0aa622a534fe7ea17b59193777c16fe219853aa0'
  file: UNIPORT20Bridge.sol
  line: 848
  has: require(_threshold > 0, "invalid threshold");
  says: with the threshold at 0 no mint passes
  for:
  - what
  - justification
  - action
  - notes
- id: burn-open
  source: '0x0aa622a534fe7ea17b59193777c16fe219853aa0'
  file: UNIPORT20Bridge.sol
  lines:
  - 899
  - 910
  has: 'require(msg.value >= chainFees[dstChainId], "invalid fee");'
  says: any holder burns for a fee; no signature and no threshold is read
  for:
  - what
  - justification
  - action
  - notes
- id: owner-live
  nonce: '0x5495dfc1ac430c296471bb3ec080d13d97abda52'
  min: 1
  says: the owner has sent transactions
  for:
  - action
  - notes
- id: owner-can-stop
  call: '0x0aa622a534fe7ea17b59193777c16fe219853aa0'
  fn: setThreshold(uint256)()
  args:
  - 0
  from: '0x5495dfc1ac430c296471bb3ec080d13d97abda52'
  is: ''
  says: the owner can set the threshold to 0 at the block
  for:
  - justification
  - action
  - notes
- id: others-cannot-stop
  call: '0x0aa622a534fe7ea17b59193777c16fe219853aa0'
  fn: setThreshold(uint256)()
  args:
  - 0
  from: '0x000000000000000000000000000000000000bEEF'
  reverts: true
  says: another account can't
  for:
  - notes
sources:
- who: "parithosh:01a257ba-645f, Claude"
  date: 2026-12-11
  by: ai-assisted
  verdict: reported
reviews:
- who: "skylenet:T-01a262dd-75f5-7758-8658-351f94a2aa31, Z.ai GLM"
  date: 2026-12-11
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: mint recovers each signature with ecrecover (869), requires stored signers (870), threshold 2 with two signers read at the block, and the contract is Ownable/ReentrancyGuard with no upgrade"
  claims: "55e806bf7864815e25264e69d528e012fd0dcb6bd4d088febb981f2f8c1ff085"
- who: "CPerezz:census-01a28342-StampF, Claude"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: mint (869-881) needs 2 stored signers' ecrecover; owner setThreshold(0) makes mint revert (848) while burn stays open and no pool is held, so forgery ends; no $ in claims"
  claims: "176615cb715ac3873062f60935e440376bc7a5f5be9d7900d318963153c00d6b"
related: []
---

## What happens

This bridge mints its UNIPORT20 tokens to a recipient when two stored signers sign the mint with ECDSA; anyone may submit it, and holders burn the tokens here to bridge back. It holds no pool. A quantum attacker with two keys can mint without limit, diluting every holder. The owner can stop minting.

## Evidence

- [mint](https://etherscan.io/address/0x0aa622a534fe7ea17b59193777c16fe219853aa0#code) recovers each signature with ecrecover and requires two distinct stored signers.
- It then [mints the token](https://etherscan.io/address/0x0aa622a534fe7ea17b59193777c16fe219853aa0#code) to the signed recipient; burn takes holders' tokens back out.
- The [bridge](https://etherscan.io/address/0x0aa622a534fe7ea17b59193777c16fe219853aa0#code) has no upgrade; the owner can only change the ECDSA signers and their threshold.

## Reviewer notes

### Mechanism

mint (UNIPORT20Bridge.sol 839-884, any caller) builds the digest of token, recipient, amount, source chain and txid, refuses a used digest, then for threshold (2) signatures recovers each with ecrecover (869), requires isSigner (870) and no duplicate, and mints the token to the recipient (881). burn (899-) burns holders' tokens. addSigner (957), removeSigner (962), setThreshold (931) and createUNIPORT20 (821) are onlyOwner; two signers are stored, so both must sign; the contract inherits Ownable and ReentrancyGuard, with no upgrade. Rated MEDIUM (exposure rubric, step 3; read again for the owner's R1 of 2026-12-25): with the threshold at 0, mint always reverts (848), which ends the forgery, and burn needs no signature, so holders still leave as they do today, paid on the other chain. Bridging in then needs a new bridge. The $16 is ETH from burn fees, which the owner withdraws (921).

### Checks

- eth_getCode at block 26,600,000: 15,658 bytes
- EIP-1967, EIP-1822, beacon and ZeppelinOS slots empty; not an EIP-1167 clone
- not a proxy: no DELEGATECALL opcode and no upgradeTo, upgradeToAndCall or upgrade selector
- owner() at block 26,600,000: 0x5495dfc1ac430c296471bb3ec080d13d97abda52
- Sourcify/Blockscout for 0x0aa622a534fe7ea17b59193777c16fe219853aa0: verified, name UNIPORT20Bridge
- value at block 26,600,000: 0.01 ETH + 0 priced tokens = $16
- Project left empty: no check names the team.
- Run on a fork at block 26,700,000: with test keys as signers, two signatures minted any amount; one key twice, or keys that are not signers, were refused. After the owner set the threshold to 0, two valid signatures were refused and a holder could still burn.

### History

- 2026-12-11: scaffolded by tools/new_finding.py at block 26600000.
- 2026-12-11: checked by a second reader (task #1578): signer set read, owner powers corrected (threshold too); MEDIUM kept, confirmed.
- 2026-12-26: read again for #5330 (R1): MEDIUM kept, because the owner can stop the forged mints while holders still leave; reason, action and card say so.
