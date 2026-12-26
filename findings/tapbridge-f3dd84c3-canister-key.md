---
id: tapbridge-f3dd84c3-canister-key
format: 2
title: TapBridge mints bridged tokens on one ECDSA key fixed at deployment
status: confirmed
severity: MEDIUM
justification: One forged key mints unbacked tokens; the key is fixed, but the admin can make every mint pass a second contract first.
category: quantum-exposure
pattern: PQ-4
study:
as_of: 2026-12-10
block: 26600000
contract:
  address: "0xf3dd84c3b47c16d2258e9fec6296885974f1a448"
  name: "TapBridge"
  project:
  label:
  code: verified
  code_url: https://etherscan.io/address/0xf3dd84c3b47c16d2258e9fec6296885974f1a448#code
  proxy_of:
  copies: 1
  family:
  upgradeable: "no"
  admin:
value:
  usd: 130
  whose: users
  basis: held
activity:
  txs_90d:
  last:
impact: funds-loss
action: Name a discount token that passes only callers with a post-quantum approval, then move holders to a new bridge.
evidence_level: source
checks:
- id: recover
  source: '0xf3dd84c3b47c16d2258e9fec6296885974f1a448'
  file: bridge-final/TapBridge.sol
  line: 55
  has: address signer = ECDSA.recover(messageHash, signature);
  says: bridgeIn recovers a signer with ECDSA
  for:
  - what
  - evidence-1
  - justification
- id: match
  source: '0xf3dd84c3b47c16d2258e9fec6296885974f1a448'
  file: bridge-final/TapBridge.sol
  line: 56
  has: if (signer != canister) revert Errors.AddressMismatch(canister, signer);
  says: the recovered address must be a signer fixed at deployment
  for:
  - what
  - evidence-1
- id: written
  source: '0xf3dd84c3b47c16d2258e9fec6296885974f1a448'
  file: bridge-final/TapBridge.sol
  line: 28
  has: canister = canister_;
  says: the signer is written here, at deployment
  for:
  - what
  - evidence-3
  - justification
- id: signer
  call: '0xf3dd84c3b47c16d2258e9fec6296885974f1a448'
  fn: canister()(address)
  is: '0xe815aa9f156ca4b03aa0bcaeae0332b92aa1ae7d'
  says: A signer fixed at deployment is 0xe815aa9f156ca4b03aa0bcaeae0332b92aa1ae7d at the block
  for:
  - notes
- id: signed-tx
  tx: '0x21e3d411c46332bb33fd4afde67f05e8703882a7a7f4c1a1fbbd12c0b8bb9a46'
  ok: true
  says: a transaction in which this contract recovered a signature
  for:
  - notes
- id: mint
  source: '0xf3dd84c3b47c16d2258e9fec6296885974f1a448'
  file: bridge-final/TapBridge.sol
  line: 66
  has: TapToken(erc20Contract).mint(account, value);
  says: a signed voucher mints the token named in it to the account named in it
  for:
  - what
  - evidence-2
  - justification
- id: burnout
  source: '0xf3dd84c3b47c16d2258e9fec6296885974f1a448'
  file: bridge-final/TapBridge.sol
  line: 86
  has: TapToken(erc20Contract).burnFrom(_msgSender(), value);
  says: holders burn the tokens to bridge back out
  for:
  - evidence-2
  - whose
  - action
- id: noupgrade
  source: '0xf3dd84c3b47c16d2258e9fec6296885974f1a448'
  file: bridge-final/TapBridge.sol
  line: 13
  has: contract TapBridge is AccessControl {
  says: the bridge inherits no upgrade mechanism
  for:
  - evidence-3
  - justification
  - action
- id: gate
  source: '0xf3dd84c3b47c16d2258e9fec6296885974f1a448'
  file: bridge-final/TapBridge.sol
  line: 39
  has: uint256 discountBalance = TapToken(discountToken).balanceOf(_msgSender());
  says: every mint first calls the discount token, so a revert there stops it
  for:
  - what
  - justification
  - action
  - notes
- id: gate-setter
  source: '0xf3dd84c3b47c16d2258e9fec6296885974f1a448'
  file: bridge-final/TapBridge.sol
  lines:
  - 109
  - 111
  has: discountToken = _discountToken;
  says: the admin names any contract as the discount token
  for:
  - what
  - justification
  - action
  - notes
- id: admin
  storage: '0xf3dd84c3b47c16d2258e9fec6296885974f1a448'
  slot: '0x3'
  is: '0x000000000000000000000000bfebdc2d2d963550498214b6e513456ae0ac6c7e'
  says: the admin is a plain account
  for:
  - notes
- id: admin-live
  nonce: '0xbfebdc2d2d963550498214b6e513456ae0ac6c7e'
  min: 1
  says: the admin has sent transactions
  for:
  - action
  - notes
- id: gate-admin-can
  call: '0xf3dd84c3b47c16d2258e9fec6296885974f1a448'
  fn: setDiscount(address,uint256)()
  args:
  - '0x000000000000000000000000000000000000dEaD'
  - 1
  from: '0xbfebdc2d2d963550498214b6e513456ae0ac6c7e'
  is: ''
  says: the admin can name another contract as the discount token at the block
  for:
  - justification
  - action
  - notes
- id: gate-others-cannot
  call: '0xf3dd84c3b47c16d2258e9fec6296885974f1a448'
  fn: setDiscount(address,uint256)()
  args:
  - '0x000000000000000000000000000000000000dEaD'
  - 1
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
- who: "skylenet:T-01a262dd-6be5-718f-954d-1f3f26e6c7e8, Z.ai GLM"
  date: 2026-12-11
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: bridgeIn recovers ECDSA and requires the stored canister (TapBridge.sol:55-56); canister written only in the constructor (28), no setter or upgrade; tx 0x21e3d411 minted via the path"
  claims: "872a4c28eec3e17471d414b8ef6023ce808efa607c836bbc3a48a4590183fdb0"
- who: "CPerezz:census-01a28342-StampF, Claude"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: bridgeIn (55-66) mints on the one constructor-fixed canister key; no upgrade; admin names any discountToken (109-111), whose balanceOf call gates every mint; stranger refused; no $ in claims"
  claims: "fe5e5c6f5f69ddc715d6fd560806219853d204810ace0c75cc128ae3ba68584b"
related: []
---

## What happens

This bridge mints its bridged tokens to an account when a voucher is signed with ECDSA by one key written at deployment; holders burn them to bridge back out. It holds no pool. A quantum attacker with that key can mint without limit, diluting every holder. The admin can add a check in front.

## Evidence

- [bridgeIn](https://etherscan.io/address/0xf3dd84c3b47c16d2258e9fec6296885974f1a448#code) recovers the voucher signature with ECDSA and requires the stored canister key.
- It then [mints the token](https://etherscan.io/address/0xf3dd84c3b47c16d2258e9fec6296885974f1a448#code) named in the voucher; bridgeOut burns holders' tokens to bridge them back.
- The [canister key](https://etherscan.io/address/0xf3dd84c3b47c16d2258e9fec6296885974f1a448#readContract) is set in the constructor; no function replaces it and there is no upgrade.

## Reviewer notes

### Mechanism

bridgeIn (TapBridge.sol 37-75, any caller, with a fee unless the caller holds the discount token) hashes account, value, token, decimals, nonce and chain id, refuses a hash used before, recovers the signature with OpenZeppelin ECDSA (55) and requires canister (56); it then mints value of the token named (deploying its clone on first use) to account (66). bridgeOut (77-94) burns a holder's tokens and emits the Bitcoin address. canister is written only in the constructor (28), and the contract inherits only AccessControl, with no upgrade. A forged voucher mints tokens nobody locked, which dilutes every holder and can be burned out against the other side. Both functions first call balanceOf(caller) on discountToken (39, 80), and the admin can name any contract there (setDiscount, 109-114). One that reverts for callers without a post-quantum approval ends the forgery, and approved callers still mint and burn. Rated MEDIUM (exposure rubric, step 3; read again for the owner's R1 of 2026-12-25): the admin, a live key, has a fix, but it needs a new contract. The $130 is ETH left in the contract; no function pays it out.

### Checks

- eth_getCode at block 26,600,000: 5,224 bytes
- EIP-1967, EIP-1822, beacon and ZeppelinOS slots empty; not an EIP-1167 clone
- not a proxy: no DELEGATECALL opcode and no upgradeTo, upgradeToAndCall or upgrade selector
- owner() and admin() at block 26,600,000: no answer
- Sourcify/Blockscout for 0xf3dd84c3b47c16d2258e9fec6296885974f1a448: verified, name TapBridge
- value at block 26,600,000: 0.09 ETH + 0 priced tokens = $130
- Checks taken over from the migration notice on the same address, re-read at block 26,600,000.
- Project left empty: no check names the team.
- Run on a fork at block 26,700,000: with a test key as canister, one signature minted any amount and a holder bridged out. After the admin named a gate contract, a valid voucher from an unapproved caller was refused, and an approved caller could mint and bridge out. A stranger could not name the gate.

### History

- 2026-12-11: scaffolded by tools/new_finding.py at block 26600000.
- 2026-12-11: checked at block 26,600,000 and moved to findings.
- 2026-12-26: read again for #5330 (R1): MEDIUM kept, because the admin can put its own check in front of every mint; reason, action and card say so.
