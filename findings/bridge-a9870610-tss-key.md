---
id: bridge-a9870610-tss-key
format: 2
title: Bridge pays redeems on its stored TSS key's ECDSA signature
status: confirmed
severity: CRITICAL
justification: "Forging the TSS key drains the pool or mints; the administrator can set only another key or halt, not move the funds."
category: quantum-exposure
pattern: PQ-4
study:
as_of: 2026-12-10
block: 26600000
contract:
  address: "0xa98706106f7710d743186031be2245f33acea106"
  name: "Bridge"
  project:
  label:
  code: verified
  code_url: https://etherscan.io/address/0xa98706106f7710d743186031be2245f33acea106#code
  proxy_of:
  copies: 1
  family:
  upgradeable: "no"
  admin:
value:
  usd: 82
  whose: users
  basis: held
activity:
  txs_90d:
  last:
impact: funds-loss
action: Move users to a new bridge that checks post-quantum signatures.
evidence_level: source
checks:
- id: recover
  source: '0xa98706106f7710d743186031be2245f33acea106'
  file: Bridge.sol
  line: 1356
  has: address signer = messageHash.recover(signature);
  says: redeem recovers a signer with ECDSA
  for:
  - what
  - evidence-1
  - justification
- id: match
  source: '0xa98706106f7710d743186031be2245f33acea106'
  file: Bridge.sol
  line: 1357
  has: 'require(signer == tss, "redeem: Wrong signature");'
  says: the recovered address must be the signer it keeps in storage
  for:
  - what
  - evidence-1
- id: setter
  source: '0xa98706106f7710d743186031be2245f33acea106'
  file: Bridge.sol
  line: 1474
  has: function setTss
  says: setTss changes the signer
  for:
  - justification
  - notes
- id: signer
  call: '0xa98706106f7710d743186031be2245f33acea106'
  fn: tss()(address)
  is: '0x0ab98fa0c13032a5feb1f7291c7a181d65c33e3a'
  says: The signer it keeps in storage is 0x0ab98fa0c13032a5feb1f7291c7a181d65c33e3a at the block
  for:
  - what
  - notes
- id: signer-code
  code: '0x0ab98fa0c13032a5feb1f7291c7a181d65c33e3a'
  is: empty
  says: 'the signer''s account has no code: an ECDSA key controls it'
  for:
  - notes
- id: pay-tr
  source: '0xa98706106f7710d743186031be2245f33acea106'
  file: Bridge.sol
  line: 1374
  has: IERC20(token).safeTransfer(to, amount);
  says: a redeem transfers the pool's tokens to the named recipient
  for:
  - what
  - evidence-2
- id: pay-mint
  source: '0xa98706106f7710d743186031be2245f33acea106'
  file: Bridge.sol
  line: 1371
  has: IToken(token).mint(to, amount);
  says: for wrapped tokens the bridge owns, a redeem mints instead
  for:
  - what
  - evidence-2
- id: dep
  source: '0xa98706106f7710d743186031be2245f33acea106'
  file: Bridge.sol
  line: 1385
  has: IERC20(token).safeTransferFrom(_msgSender(), address(this), amount);
  says: unwrap pulls the user's own tokens into the bridge
  for:
  - evidence-3
  - whose
  - what
- id: no-proxy
  storage: '0xa98706106f7710d743186031be2245f33acea106'
  slot: '0x360894a13ba1a3210667c828492db98dca3e2076cc3735a920a3ca505d382bbc'
  is: 0
  says: the EIP-1967 implementation slot is empty, so the address is not a proxy
  for:
  - justification
  - action
- id: no-upgrade
  selector: '0xa98706106f7710d743186031be2245f33acea106'
  fn: upgradeTo(address)
  absent: true
  says: the code has no upgrade function
  for:
  - justification
  - action
- id: halt-gate
  source: '0xa98706106f7710d743186031be2245f33acea106'
  file: Bridge.sol
  line: 1343
  has: function redeem(address to, address token, uint256 amount, uint256 nonce, bytes memory signature) external isNotHalted {
  says: redeem runs only while the bridge is not halted
  for:
  - what
  - notes
- id: not-halted
  call: '0xa98706106f7710d743186031be2245f33acea106'
  fn: halted()(bool)
  is: false
  says: the bridge is not halted, so redeems run
  for:
  - what
  - notes
- id: emergency
  source: '0xa98706106f7710d743186031be2245f33acea106'
  file: Bridge.sol
  lines: [1506, 1515]
  has: 'halted = true;'
  says: 'emergency clears the administrator and the TSS key and halts; it moves no funds'
  for: [justification, notes]
- id: no-upgrade-call
  selector: "0xa98706106f7710d743186031be2245f33acea106"
  fn: "upgradeToAndCall(address,bytes)"
  absent: true
  says: "it has no upgradeToAndCall function"
  for: [justification, notes]
- id: no-owner
  selector: "0xa98706106f7710d743186031be2245f33acea106"
  fn: "owner()"
  absent: true
  says: "it has no owner function"
  for: [justification, notes]
- id: no-delegatecall
  bytecode: "0xa98706106f7710d743186031be2245f33acea106"
  has: "5af4"
  absent: true
  says: "its code never hands a call over to other code (no GAS, DELEGATECALL in it)"
  for: [justification, notes]
- id: held-wbtc
  call: "0x2260fac5e5542a773aa44fbcfedf7c193bc2c599"
  fn: "balanceOf(address)(uint256)"
  args: ["0xa98706106f7710d743186031be2245f33acea106"]
  is: "170588"
  says: "the bridge holds 0.0017 WBTC at the block"
  for: [what, notes]
sources:
- who: "skylenet:T-01a261e8-8d20-7160-bd8c-beb54c5406ad, Claude"
  date: 2026-12-10
  by: ai-assisted
  verdict: reported
reviews:
- who: "casparschwa:T-01a2617d-053f-7132-a702-957a7ced904a, Claude (Anthropic)"
  date: 2026-12-11
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: redeem requires the stored TSS key's ECDSA signature, then pays or mints after the delay; not halted; no proxy or upgrade"
  claims: "29685b1a08215c6bbfe5a5943b6c45ad8a2f4b357ff68789984924c02b152037"
- who: "siriusthemaster:reader, Grok"
  date: 2027-01-01
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: Confirmed: every check re-ran ok at block 26,600,000; redeem needs the stored TSS key's ECDSA signature and pays or mints, the key is a plain account, the bridge is not halted, and no proxy or upgrade."
  claims: "6d8bdbf8e400dda932c6cf0bda35025957807350ac337acf224a4b302dd47785"
related: []
---

## What happens

The bridge holds users' deposits, $82 at the block. redeem pays any address, or mints the wrapped token, once the stored TSS key signs the redeem voucher with ECDSA. Forging the TSS key drains the pool or mints unbacked tokens.

## Evidence

- [redeem](https://etherscan.io/address/0xa98706106f7710d743186031be2245f33acea106#code) recovers the voucher signature with ECDSA and requires the stored TSS key.
- A redeem [transfers](https://etherscan.io/address/0xa98706106f7710d743186031be2245f33acea106#code) the pool's tokens to the named recipient, or mints the wrapped token the bridge owns.
- [unwrap](https://etherscan.io/address/0xa98706106f7710d743186031be2245f33acea106#code) pulls the user's own tokens in.

## Reviewer notes

### Mechanism

unwrap (Bridge.sol 1380-1395) pulls the user's tokens into the bridge (1385), burning the ones it owns. redeem (1343-1378) needs a redeemable token, an unused nonce and its delay passed; on the first redeem per nonce it recovers the voucher signature with ECDSA (1356) and requires the stored tss key (1357); the second redeem reuses the recorded params. It then transfers the pool's tokens to the named recipient (1374) or mints the wrapped token (1371). setTss (1474-1490) is callable by the administrator or, once allowKeyGen is set, by anyone with the current TSS key's signature over the rotation, so it only installs other ECDSA keys. At block 26,600,000 the bridge holds $82 of priced tokens, users' deposits. The code is immutable: no proxy, no upgrade selector. The pool's only exit is TSS-signed redeems. Rated CRITICAL (exposure rubric, step 3, under R1, the owner, 2026-12-25): the administrator can set another TSS key after a delay or halt, and emergency only clears the keys; nothing moves the pool but a TSS-signed redeem, an ordinary payout, not a fix.

### Checks

- eth_getCode at block 26,600,000: 16,028 bytes
- EIP-1967, EIP-1822, beacon and ZeppelinOS slots empty; not an EIP-1167 clone
- not a proxy: no DELEGATECALL opcode and no upgradeTo, upgradeToAndCall or upgrade selector
- owner() and admin() at block 26,600,000: no answer
- Sourcify/Blockscout for 0xa98706106f7710d743186031be2245f33acea106: verified, name Bridge
- value at block 26,600,000: 0.00 ETH + 1 priced token = $82
- Holds $82 of priced tokens at block 26,600,000; the deposits unwrap pulls in are the exposure.
- setTss installs other ECDSA keys; it does not end the exposure.
- Project left empty: no check names the team.

### History

- 2026-12-10: scaffolded by tools/new_finding.py at block 26600000.
- 2026-12-11: checked for #1638 against verified source; backed immutability with checks and tied the evidence and action to their checks; read the halt flag on redeem; aligned the held value with the header.
- 2026-12-26: #5330: MEDIUM to CRITICAL at step 3 under R1 (the owner, 2026-12-25): the forgeable signers paying the pool out to a new bridge no longer counts as the fix, and nothing else changes the check or moves the pool.
- 2026-12-29: checks added for the ways to change the code and for who can act (#6034).
