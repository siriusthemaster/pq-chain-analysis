---
id: fomobridge-ab437d6a-signer-key
format: 2
title: FomoBridge pays any token out on a signer-set ECDSA signature
status: confirmed
severity: CRITICAL
justification: "Forging one signer key drains the deposits; signers add only ECDSA signers, and the owner can sweep only ETH."
category: quantum-exposure
pattern: PQ-4
study:
as_of: 2026-12-10
block: 26600000
contract:
  address: "0xab437d6a7ae088fe256b13539b1c2f5258cf69de"
  name: "FomoBridge"
  project:
  label:
  code: verified
  code_url: https://etherscan.io/address/0xab437d6a7ae088fe256b13539b1c2f5258cf69de#code
  proxy_of:
  copies: 1
  family:
  upgradeable: "no"
  admin: "0x7edcf153429ac4eba16001911e18d5d544ef88b9"
value:
  usd: 0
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
  source: '0xab437d6a7ae088fe256b13539b1c2f5258cf69de'
  file: contracts/FomoBridge.sol
  line: 46
  has: require(isSigner(ecrecover(message, signature.v, signature.r, signature.s)), "sign error");
  says: withdraw recovers a signer with ECDSA
  for:
  - what
  - evidence-1
  - justification
- id: setter
  source: '0xab437d6a7ae088fe256b13539b1c2f5258cf69de'
  file: contracts/SignerRole.sol
  line: 61
  has: function addSigner
  says: addSigner changes who may sign
  for:
  - justification
  - notes
- id: dep
  source: '0xab437d6a7ae088fe256b13539b1c2f5258cf69de'
  file: contracts/FomoBridge.sol
  line: 38
  has: IERC20(token).safeTransferFrom(msg.sender, address(this), amount);
  says: deposit pulls the user's own tokens, of any kind, into the bridge
  for:
  - whose
  - what
  - evidence-3
- id: set-membership
  source: '0xab437d6a7ae088fe256b13539b1c2f5258cf69de'
  file: contracts/FomoBridge.sol
  line: 46
  has: require(isSigner(ecrecover(message, signature.v, signature.r, signature.s)), "sign error");
  says: withdraw recovers the signature with ECDSA and requires an address in the signer set
  for:
  - what
  - evidence-1
- id: pay
  source: '0xab437d6a7ae088fe256b13539b1c2f5258cf69de'
  file: contracts/FomoBridge.sol
  line: 47
  has: IERC20(token).safeTransfer(msg.sender, amount);
  says: a signed withdrawal pays the caller the token the request names
  for:
  - what
  - evidence-2
- id: owner-in-set
  call: '0xab437d6a7ae088fe256b13539b1c2f5258cf69de'
  fn: isSigner(address)(bool)
  args:
  - '0x7edcf153429ac4eba16001911e18d5d544ef88b9'
  is: true
  says: The owner is in the signer set at the block, so withdraw is live
  for:
  - what
  - notes
- id: constructor-add
  source: '0xab437d6a7ae088fe256b13539b1c2f5258cf69de'
  file: contracts/FomoBridge.sol
  lines:
  - 17
  - 19
  has: addSigner(signer);
  says: the constructor added the deployment's signer to the set
  for:
  - notes
- id: no-eth
  call: '0xca11bde05977b3631167028862be2a173976ca11'
  fn: getEthBalance(address)(uint256)
  args:
  - '0xab437d6a7ae088fe256b13539b1c2f5258cf69de'
  is: 0
  says: The bridge holds 0 ETH at the block
  for:
  - notes
- id: holding
  call: '0x2b5d9bc884f3b74b45ed99a6f9866689a3384681'
  fn: balanceOf(address)(uint256)
  args:
  - '0xab437d6a7ae088fe256b13539b1c2f5258cf69de'
  is: 210000000000000000000
  says: 'The bridge holds 210 of the token 0x2b5d9bc8 at the block'
  for:
  - what
  - notes
- id: eth-only
  source: '0xab437d6a7ae088fe256b13539b1c2f5258cf69de'
  file: contracts/FomoBridge.sol
  lines: [56, 58]
  has: 'payable(msg.sender).transfer(address(this).balance);'
  says: 'withdrawETH moves only ETH; no owner function moves tokens'
  for:
  - notes
- id: no-proxy
  storage: '0xab437d6a7ae088fe256b13539b1c2f5258cf69de'
  slot: '0x360894a13ba1a3210667c828492db98dca3e2076cc3735a920a3ca505d382bbc'
  is: 0
  says: 'The EIP-1967 implementation slot is empty, so the address is not a proxy'
  for:
  - action
- id: no-upgrade
  selector: '0xab437d6a7ae088fe256b13539b1c2f5258cf69de'
  fn: upgradeTo(address)
  absent: true
  says: 'The code has no upgrade function, so a fix is a new deployment'
  for:
  - action
sources:
- who: "skylenet:T-01a26228-ff04-7076-97d4-f9ce8db585de, GLM"
  date: 2026-12-11
  by: ai-assisted
  verdict: reported
reviews:
- who: "parithosh:01a257b2-46d3, Claude"
  date: 2026-12-11
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: Card matches source and state at block 26,600,000: operator-key ECDSA path, holdings by balanceOf, exits read in source; MEDIUM by step 3"
  claims: "8a78b9697f489a2dabc7d0ce304d23b91bcbcd19118b1b60182b480c7f21dbfa"
- who: "siriusthemaster:reader-5585, Grok"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: All checks re-ran at block 26,600,000; withdraw requires SignerRole ECDSA signature, SignerRole has addSigner and self-only renounceSigner (no removeSigner), withdrawETH moves only ETH, no upgrade."
  claims: "230d04b406e83c3d102010c39dfd047b5d91bc98da8e454a661a798b436e916d"
related: []
---

## What happens

The bridge pays any token out to a caller on one signature from its signer set; deposits pull any token in. It holds 210 of one token now, which has no on-chain price. Forging one set member's key drains whatever is deposited.

## Evidence

- [withdraw](https://etherscan.io/address/0xab437d6a7ae088fe256b13539b1c2f5258cf69de#code) recovers the signature with ECDSA and requires an address in its signer set.
- A signed withdrawal then [transfers](https://etherscan.io/address/0xab437d6a7ae088fe256b13539b1c2f5258cf69de#code) the named token to the caller.
- [deposit](https://etherscan.io/address/0xab437d6a7ae088fe256b13539b1c2f5258cf69de#code) pulls the user's own tokens in.

## Reviewer notes

### Mechanism

deposit (contracts/FomoBridge.sol 36-41) pulls any token the depositor names (38). withdraw (43-50) is external with no modifier: it refuses a reused message (45), recovers the signature over (this, sender, token, amount, fromChain, chainId, txhash) with ecrecover and requires the recovered address to be in the signer set (46), then pays the caller (47). The constructor added the deployment's signer (18-20); addSigner (contracts/SignerRole.sol 61-63) is onlySigner — signers add further ECDSA keys. The owner (0x7edcf153) is in the set at the block. withdrawETH (56-58) lets the owner sweep the bridge's ETH. At block 26,600,000 the bridge holds no ETH and 210 of the token 0x2b5d9bc8 (unpriced, so value.usd stays 0). The code is immutable: no proxy, no upgrade selector. The pool's only exit is signer-signed withdrawals. Rated CRITICAL (exposure rubric, step 3, under R1, the owner, 2026-12-25): signers add only other ECDSA signers and withdrawETH moves only ETH; a signer signing the tokens to a new bridge is an ordinary payout, not a fix.

### Checks

- eth_getCode at block 26,600,000: 3,654 bytes
- EIP-1967, EIP-1822, beacon and ZeppelinOS slots empty; not an EIP-1167 clone
- not a proxy: no DELEGATECALL opcode and no upgradeTo, upgradeToAndCall or upgrade selector
- owner() at block 26,600,000: 0x7edcf153429ac4eba16001911e18d5d544ef88b9
- Sourcify/Blockscout for 0xab437d6a7ae088fe256b13539b1c2f5258cf69de: verified, name FomoBridge
- value at block 26,600,000: 0.00 ETH + 0 priced tokens = $0
- Holds no ETH and no priced token at block 26,600,000; balanceOf gives 210 of 0x2b5d9bc8, the only token XATU transfer logs show sent to it. withdrawETH moves only ETH, so signed withdrawals are the tokens' only exit.
- addSigner installs further ECDSA keys; it does not end the exposure.
- Project left empty: no check names the team.

### History

- 2026-12-11: scaffolded by tools/new_finding.py at block 26600000.
- 2026-12-11: confirmed by parithosh:01a257b2-46d3; corrected the holdings (210 of an unpriced token, not about $0); the only exit holds.
- 2026-12-26: #5330: MEDIUM to CRITICAL at step 3 under R1 (the owner, 2026-12-25): the forgeable signers paying the pool out to a new bridge no longer counts as the fix, and nothing else changes the check or moves the pool.
