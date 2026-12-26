---
id: bridge-b66bbf23-mpc-key
format: 2
title: zkFair bridge executes transfers on its fixed MPC key's ECDSA signature
status: confirmed
severity: MEDIUM
justification: "Forging the fixed MPC key takes what the handler holds; the bridge's Safe can move it to a new bridge."
category: quantum-exposure
pattern: PQ-4
study:
as_of: 2026-12-10
block: 26600000
contract:
  address: "0xb66bbf236ce102a1de692f2a034b9db245986671"
  name: "Bridge"
  project:
  label:
  code: verified
  code_url: https://etherscan.io/address/0xb66bbf236ce102a1de692f2a034b9db245986671#code
  proxy_of:
  copies: 1
  family:
  upgradeable: "no"
  admin:
value:
  usd: 11442
  whose: users
  basis: escrow
activity:
  txs_90d:
  last:
impact: funds-loss
action: "Have the Safe 0xcd14be19 move the deposits to a new bridge that checks post-quantum signatures, and send users there."
evidence_level: source
checks:
- id: rec
  source: '0xb66bbf236ce102a1de692f2a034b9db245986671'
  file: project:/contracts/Bridge.sol
  has: return signer == _MPCAddress;
  says: the recovered signer must equal the MPC address
  lines:
  - 424
  - 428
  for:
  - what
  - evidence-1
  - justification
- id: fixed
  source: '0xb66bbf236ce102a1de692f2a034b9db245986671'
  file: project:/contracts/Bridge.sol
  has: if (_MPCAddress != address(0)) revert MPCAddressIsNotUpdatable();
  says: a set MPC key cannot be replaced
  lines:
  - 364
  - 367
  for:
  - justification
  - notes
  - evidence-3
  - action
- id: mpc
  call: '0xb66bbf236ce102a1de692f2a034b9db245986671'
  fn: _MPCAddress()(address)
  is: '0xb2a240c6ceac75176d99287961f05ccb8db39a0e'
  says: the MPC key's address
  for:
  - what
  - notes
- id: mpccode
  code: '0xb2a240c6ceac75176d99287961f05ccb8db39a0e'
  is: empty
  says: the MPC address has no code
  for:
  - notes
- id: exec
  source: '0xb66bbf236ce102a1de692f2a034b9db245986671'
  file: Bridge.sol
  line: 336
  has: try depositHandler.executeProposal(proposals[i].resourceID, proposals[i].data) returns (bytes memory handlerResponse) {
  says: a signed batch executes each proposal on its handler, which holds the deposits
  for:
  - what
  - evidence-2
- id: no-upgrade
  selector: '0xb66bbf236ce102a1de692f2a034b9db245986671'
  fn: upgradeTo(address)
  absent: true
  says: the code has no upgradeTo function, so it cannot be swapped for a post-quantum verifier
  for:
  - action
  - justification
- id: unpaused
  call: '0xb66bbf236ce102a1de692f2a034b9db245986671'
  fn: paused()(bool)
  is: false
  says: The bridge is not paused at the block
  for:
  - what
  - notes
- id: admin-exit
  source: '0xb66bbf236ce102a1de692f2a034b9db245986671'
  file: project:/contracts/Bridge.sol
  line: 235
  has: function adminWithdraw(
  says: an address the access-control contract allows can pull the handlers' funds
  for:
  - justification
  - notes
- id: handler-bridge
  call: "0xb10f60b4ea978ca02afbac57fa84907e8439766e"
  fn: "_bridgeAddress()(address)"
  is: "0xb66bbf236ce102a1de692f2a034b9db245986671"
  says: "the handler acts for this bridge only"
  for: [what, evidence-2, notes]
- id: held-usdt
  call: "0xdac17f958d2ee523a2206206994597c13d831ec7"
  fn: "balanceOf(address)(uint256)"
  args: ["0xb10f60b4ea978ca02afbac57fa84907e8439766e"]
  is: 6528343705
  says: "the handler holds 6,528.34 USDT"
  for: [what, evidence-2, notes]
- id: held-usdc
  call: "0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48"
  fn: "balanceOf(address)(uint256)"
  args: ["0xb10f60b4ea978ca02afbac57fa84907e8439766e"]
  is: 201503479
  says: "the handler holds 201.50 USDC"
  for: [what, evidence-2, notes]
- id: held-dai
  call: "0x6b175474e89094c44da98b954eedeac495271d0f"
  fn: "balanceOf(address)(uint256)"
  args: ["0xb10f60b4ea978ca02afbac57fa84907e8439766e"]
  is: 256697700000000000000
  says: "the handler holds 256.70 DAI"
  for: [what, evidence-2, notes]
- id: held-wbtc
  call: "0x2260fac5e5542a773aa44fbcfedf7c193bc2c599"
  fn: "balanceOf(address)(uint256)"
  args: ["0xb10f60b4ea978ca02afbac57fa84907e8439766e"]
  is: 2119337
  says: "the handler holds 0.02119337 WBTC"
  for: [what, evidence-2, notes]
- id: held-zkf
  call: "0xa1a52e35bf516edbd166d9a1b0097cbf11483a5d"
  fn: "balanceOf(address)(uint256)"
  args: ["0xb10f60b4ea978ca02afbac57fa84907e8439766e"]
  is: 6886442073938515999999999988
  says: "the handler holds 6,886,442,073.94 ZKF, which has no approved price"
  for: [what, evidence-2, notes]
- id: held-eth
  call: "0xca11bde05977b3631167028862be2a173976ca11"
  fn: "getEthBalance(address)(uint256)"
  args: ["0xb10f60b4ea978ca02afbac57fa84907e8439766e"]
  is: 2313390620000000000
  says: "and 2.3134 ETH"
  for: [what, evidence-2, notes]
- id: eth-price
  call: "0x5f4ec3df9cbd43714fe2740f5e3616155c5b8419"
  fn: "latestAnswer()(int256)"
  is: 148328000000
  says: "one ETH was $1,483.28 at the block"
  for: [notes]
- id: btc-price
  call: "0xf4030086522a5beea4988f8ca5b36dbc97bee88c"
  fn: "latestAnswer()(int256)"
  is: 4833247056015
  says: "one BTC was $48,332.47 at the block"
  for: [notes]
- id: who-withdraws
  call: "0x8e1b1b3be901ef8eface4767097a75976ce7d512"
  fn: "functionAccess(bytes4)(address)"
  args: ["0xbd2a1820"]
  is: "0xcd14be1959928bb8c160d11817e2be2129e2f25f"
  says: "one account may call adminWithdraw"
  for: [evidence-3, justification, action, notes]
- id: safe
  call: "0xcd14be1959928bb8c160d11817e2be2129e2f25f"
  fn: "getThreshold()(uint256)"
  is: 3
  says: "that account is a Safe that acts on 3 signatures"
  for: [evidence-3, notes]
- id: safe-withdraws
  call: "0xb66bbf236ce102a1de692f2a034b9db245986671"
  data: "0xbd2a1820000000000000000000000000b10f60b4ea978ca02afbac57fa84907e8439766e00000000000000000000000000000000000000000000000000000000000000400000000000000000000000000000000000000000000000000000000000000060000000000000000000000000dac17f958d2ee523a2206206994597c13d831ec7000000000000000000000000000000000000000000000000000000000000dead00000000000000000000000000000000000000000000000000000001851e9e99"
  from: "0xcd14be1959928bb8c160d11817e2be2129e2f25f"
  is: "0x"
  says: "the Safe can send all of the handler's USDT to any account"
  for: [evidence-3, justification, action, notes]
- id: stranger-refused
  call: "0xb66bbf236ce102a1de692f2a034b9db245986671"
  data: "0xbd2a1820000000000000000000000000b10f60b4ea978ca02afbac57fa84907e8439766e00000000000000000000000000000000000000000000000000000000000000400000000000000000000000000000000000000000000000000000000000000060000000000000000000000000dac17f958d2ee523a2206206994597c13d831ec7000000000000000000000000000000000000000000000000000000000000dead00000000000000000000000000000000000000000000000000000001851e9e99"
  from: "0x000000000000000000000000000000000000dead"
  reverts: true
  says: "another account cannot"
  for: [notes]
sources:
- who: "skylenet:T-01a26228-ff04-7076-97d4-f9ce8db585de"
  date: 2026-12-10
  by: ai-assisted
  verdict: reported
reviews:
- who: "CPerezz:01a257fe, Claude (Anthropic)"
  date: 2026-12-11
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: executeProposals (Bridge.sol:320) needs verify (410-429) = ECDSA recover == _MPCAddress; endKeygen (364-370) reverts once set; paused() false; no isValidSignature or timed exit."
  claims: "744388b613a543a91c04c50e7fb3523ff380dab38c760a47dc2f2ee7bd1682f2"
- who: "CPerezz:census-01a28342-StampD, Claude"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: verify (Bridge.sol 424-428) needs the once-set MPC EOA key; handler holds 6,528 USDT+201.5 USDC+256.7 DAI+0.0212 WBTC+2.3134 ETH = about $11,440 at the card's feeds, matching 'about $11,400'."
  claims: "45fecb3ff70382cc5e8b7349e85cf4994e2870dd115205ef92648f75ebfdc798"
related: []
---

## What happens

The bridge pays incoming transfers from its handler once its MPC key signs the batch with ECDSA. The handler holds about $11,400 of deposits and 6.9 billion ZKF. A quantum attacker who recovers that key can take it all. The key is set once and cannot be replaced.

## Evidence

- [verify](https://etherscan.io/address/0xb66bbf236ce102a1de692f2a034b9db245986671#code) recovers the EIP-712 batch signature with ECDSA and requires the fixed MPC address.
- [executeProposals](https://etherscan.io/address/0xb66bbf236ce102a1de692f2a034b9db245986671#code) runs each proposal on its [handler](https://etherscan.io/address/0xb10f60b4ea978ca02afbac57fa84907e8439766e), which holds USDT, USDC, DAI, WBTC, ETH and ZKF.
- The key [cannot be replaced](https://etherscan.io/address/0xb66bbf236ce102a1de692f2a034b9db245986671#code). The bridge's [Safe](https://etherscan.io/address/0xcd14be1959928bb8c160d11817e2be2129e2f25f), 3 signatures, can send the handler's tokens to any account.

## Reviewer notes

### Mechanism

executeProposals (Bridge.sol 320-344) requires verify (410-429), which recovers the EIP-712 signature over the batch with ECDSA and requires _MPCAddress, then runs each proposal on its handler (336), which releases the deposited tokens. endKeygen (364-370) sets _MPCAddress only while it is zero and reverts once set; refreshKey only emits an event, so the key cannot rotate. The code is immutable: no proxy, no upgrade selector, and no way to replace the key. Access contract 0x8e1b1b3b lets one account, Safe 0xcd14be19, pull the handler's funds (adminWithdraw, 235-241), pause the bridge and change the access control (212). Rated MEDIUM (exposure rubric, R1): the bridge's own Safe can move the whole pool to a new bridge. A batch the MPC key signs is not counted as a fix.

### Checks

- eth_getCode at block 26,600,000: 10,370 bytes
- EIP-1967, EIP-1822, beacon and ZeppelinOS slots empty; not an EIP-1167 clone
- not a proxy: no DELEGATECALL opcode and no upgradeTo, upgradeToAndCall or upgrade selector
- owner() and admin() at block 26,600,000: no answer
- Sourcify/Blockscout for 0xb66bbf236ce102a1de692f2a034b9db245986671: verified, name Bridge
- value at block 26,600,000: 0.00 ETH + 0 priced tokens = $0
- Value, as escrow in handler 0xb10f60b4: $11,442, with the stablecoins at one dollar and ETH and WBTC at Chainlink's prices at the block. ZKF is left out. Other handlers were not looked for.
- The same withdrawal from the Safe was run for all six assets at block 26,700,000, and refused to a stranger.
- The MPC key cannot rotate; refreshKey only emits an event.
- Project left empty: no check names the team.

### History

- 2026-12-10: scaffolded by tools/new_finding.py at block 26600000.
- 2026-12-26: value set to what the handler holds, and the Safe's way out named (#5330). MEDIUM kept.
