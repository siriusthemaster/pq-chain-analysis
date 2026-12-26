---
id: bridge-5427fefa-signer-quorum
format: 2
title: Celer cBridge pays out liquidity on signer keys a quantum computer could forge
status: confirmed
severity: MEDIUM
justification: "Forged signer keys empty the bridge; Celer's governance can hand signer control to a contract with another check."
category: quantum-exposure
pattern: PQ-5
study:
as_of: 2026-12-10
block: 26598000
contract:
  address: "0x5427fefa711eff984124bfbb1ab6fbf5e3da1820"
  name: "Bridge"
  project: celer
  label:
  code: verified
  code_url: https://etherscan.io/address/0x5427fefa711eff984124bfbb1ab6fbf5e3da1820#code
  proxy_of:
  copies: 1
  family:
  upgradeable: "no"
  admin: "0xf380166f8490f24af32bf47d1aa217fba62b6575"
value:
  usd: 1504792
  whose: users
  basis: held
activity:
  txs_90d:
  last:
impact: funds-loss
action: "Hand the cBridge's ownership to a contract that checks a post-quantum signature and installs a signer for one payout batch."
evidence_level: source
checks:
- id: recover
  source: '0x5427fefa711eff984124bfbb1ab6fbf5e3da1820'
  file: Signers.sol
  line: 106
  has: address signer = _hash.recover(_sigs[i]);
  says: each signer's signature is recovered with ECDSA
  for:
  - what
  - evidence-1
  - justification
- id: quorum
  source: '0x5427fefa711eff984124bfbb1ab6fbf5e3da1820'
  file: Signers.sol
  line: 100
  has: uint256 quorum = (totalPower * 2) / 3 + 1;
  says: the signers must hold over two thirds of the signing power
  for:
  - what
  - evidence-1
- id: reset
  source: '0x5427fefa711eff984124bfbb1ab6fbf5e3da1820'
  file: Signers.sol
  line: 72
  has: function resetSigners(address[] calldata _signers, uint256[] calldata _powers) external onlyOwner {
  says: the owner can only install another set of ECDSA signer addresses, after a notice period
  for:
  - action
  - justification
  - evidence-3
- id: owner
  call: '0x5427fefa711eff984124bfbb1ab6fbf5e3da1820'
  fn: owner()(address)
  is: '0xf380166f8490f24af32bf47d1aa217fba62b6575'
  says: the cBridge's owner is 0xf380166f
  for:
  - evidence-3
  - notes
- id: docs
  ref: https://github.com/celer-network/cBridge-docs-gh/blob/0afcbb2f94b66b53312fe8cecc390fd415dd2d55/reference/contract-addresses.md
  says: Celer's own docs list this address on Ethereum mainnet
  for:
  - project

- id: relay
  source: '0x5427fefa711eff984124bfbb1ab6fbf5e3da1820'
  file: Bridge.sol
  line: 98
  has: verifySigs(abi.encodePacked(domain, _relayRequest), _sigs, _signers, _powers);
  says: relay checks the signers' signatures over the transfer before paying
  for:
  - what
  - evidence-2
- id: pay
  source: '0x5427fefa711eff984124bfbb1ab6fbf5e3da1820'
  file: Bridge.sol
  line: 118
  has: _sendToken(request.receiver, request.token, request.amount);
  says: relay sends the signed amount of the signed token to the signed receiver
  for:
  - what
  - evidence-2
  - justification
  - whose
- id: lp
  source: '0x5427fefa711eff984124bfbb1ab6fbf5e3da1820'
  file: Pool.sol
  line: 73
  has: verifySigs(abi.encodePacked(domain, _wdmsg), _sigs, _signers, _powers);
  says: liquidity withdrawals are approved by the same signatures
  for:
  - what
- id: no-proxy
  storage: '0x5427fefa711eff984124bfbb1ab6fbf5e3da1820'
  slot: '0x360894a13ba1a3210667c828492db98dca3e2076cc3735a920a3ca505d382bbc'
  is: 0
  says: the EIP-1967 implementation slot is empty, so the address is not a proxy
  for:
  - evidence-3
  - justification
- id: no-upgrade
  selector: '0x5427fefa711eff984124bfbb1ab6fbf5e3da1820'
  fn: upgradeTo(address)
  absent: true
  says: the code has no upgrade function
  for:
  - evidence-3
  - justification
  - what
- id: no-exit
  source: '0x5427fefa711eff984124bfbb1ab6fbf5e3da1820'
  file: Signers.sol
  line: 122
  has: 'revert("quorum not reached");'
  says: without two thirds of the signing power a payout request reverts
  for:
  - what
  - evidence-3
  - justification
  - notes
- id: cap
  call: '0x5427fefa711eff984124bfbb1ab6fbf5e3da1820'
  fn: epochVolumeCaps(address)(uint256)
  args:
  - '0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48'
  is: '500000000000'
  says: the bridge pays out at most 500,000 USDC per epoch
  for:
  - notes
- id: epoch
  call: '0x5427fefa711eff984124bfbb1ab6fbf5e3da1820'
  fn: epochLength()(uint256)
  is: 21600
  says: the volume cap starts afresh every 21,600 seconds, six hours
  for:
  - notes
- id: notice
  call: '0x5427fefa711eff984124bfbb1ab6fbf5e3da1820'
  fn: noticePeriod()(uint256)
  is: 604800
  says: the owner must announce a new signer set 604,800 seconds, seven days, ahead
  for:
  - notes
- id: route-run
  ref: 'https://github.com/ethereum/pq-chain-analysis/blob/8ae11e676f178e34766380c8be089b355617ace6/README.md'
  says: the record of the fork run, with the contract that takes over, its script and its output
  for:
  - justification
  - action
  - evidence-3
  - notes
sources:
- who: "parithosh:01a257ba-645f, Claude"
  date: 2026-12-10
  by: ai-assisted
  verdict: reported
reviews:
- who: "parithosh:01a257ba-645f, Claude"
  date: 2026-12-10
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: recover, quorum, relay, pay and lp show payouts on ECDSA signatures of two thirds of signer power; reset shows the owner can only install other ECDSA signers"
  claims: "565e0047d9134f2b43f0875559ef4ce35be07ee886f14180466c8799c62c9c61"
- who: "skylenet:T-01a260d3-894a-76fa-a9ed-77ecb5df83c6, DeepSeek"
  date: 2026-12-10
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: Every claim holds: relay and liquidity withdrawals verify ECDSA signatures over two thirds of signer power, the owner can only reset ECDSA signers, and the contract has no upgrade path; no other card covers this issue."
  claims: "df0734423190586f2db88fbce9a8d01f5644de2f1bd15adc473fbf9f956939b0"
- who: "CPerezz:census-01a28342-StampF, Claude"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: verifySigs recovers ECDSA over >2/3 power (Signers.sol 100-122), relay pays (Bridge.sol 118); no upgrade; owner-governance handover is the one-time-signer fix per 2026-12-26; no $ in claims"
  claims: "b4b4cf3f63f0d304ab8da1fcfd257df6ea9a3f4e5919116817f14fd0ca140105"
related:
- bridge-5427fefa-rotate-signer-before-migrating
- originaltokenvaultv2-7510792a-signer-quorum
- originaltokenvault-b37d31b2-signer-quorum
---

## What happens

Celer's cBridge holds liquidity providers' tokens and pays out only when signers with over two thirds of the signing power sign with ECDSA. A quantum attacker who derives those keys can drain it. Celer's governance can put another check in control of the signers.

## Evidence

- [verifySigs](https://etherscan.io/address/0x5427fefa711eff984124bfbb1ab6fbf5e3da1820#code) recovers each signer's signature with ECDSA and needs over two thirds of the signing power.
- [relay](https://etherscan.io/address/0x5427fefa711eff984124bfbb1ab6fbf5e3da1820#code) then sends the signed amount to the signed receiver.
- The bridge has no upgrade. In a [fork run](https://github.com/ethereum/pq-chain-analysis/blob/8ae11e676f178e34766380c8be089b355617ace6/README.md) Celer's [governance](https://etherscan.io/address/0xf380166f8490f24af32bf47d1aa217fba62b6575) handed the cBridge to a contract that needs a hash-based signature for each batch, and it paid out the USDC.

## Reviewer notes

### Mechanism

relay(_relayRequest, sigs, signers, powers) checks keccak256(signers, powers) against the stored ssHash, recovers each signature with ECDSA over the eth_sign hash of (domain, request) and sums powers until over two thirds (Signers.sol 88-123), records the transfer id, applies volume caps and delays above a threshold, and sends the token (Pool._sendToken). Pool.withdraw (liquidity removal and refunds) uses the same check. The signer set changes by updateSigners signed by the current set, or by resetSigners from the owner after a notice period; both take addresses, so the check stays ECDSA. Governors can pause and set caps and delays, which bound but do not stop forged payouts.

### Checks

- eth_getCode at block 26,598,000: 20,574 bytes
- EIP-1967, EIP-1822, beacon and ZeppelinOS slots empty; not an EIP-1167 clone
- not a proxy: no DELEGATECALL opcode and no upgradeTo, upgradeToAndCall or upgrade selector
- owner() at block 26,598,000: 0xf380166f8490f24af32bf47d1aa217fba62b6575
- Sourcify/Blockscout for 0x5427fefa711eff984124bfbb1ab6fbf5e3da1820: verified, name Bridge
- value at block 26,598,000: 10.53 ETH + 8 priced tokens = $1,504,792
- Not upgradeable (header); the owner is 0xf380166f. Volume caps and delay thresholds per token were not read; they slow, not stop, a forged quorum.
- Value: the header's $1,504,792 counts ETH and priced tokens; unpriced tokens are not counted.
- Separate issues on this contract: the PQ-17 and PQ-18 cards.
- Rated MEDIUM (exposure rubric, R1; the one-time-signer route, the owner, 2026-12-26). The code can't change and a payout the signers sign is not a fix, but Celer's governance, four of its six voters, can hand the cBridge to a new contract that installs a throwaway signer, pays and removes it in one transaction. The voters' own keys are ECDSA, so they have to act before those can be derived; afterwards they have no power.
- Run at block 26,700,000: one batch every seven days, for all three Celer pools together; after six days it was refused. Two batches paid out the pools' USDC, the only token run, with the volume caps lifted by the same contract. A changed receiver was refused, and so was the throwaway signer's signature sent straight to a vault. The ownership transfer was sent as the governance contract; its vote was not run. The contract's owner, governor and pauser functions were called by their roles and moved no token; a payout with no signature or one short of the quorum was refused.
- At block 26,700,000 the set is 12 key accounts, and the five strongest are enough. Caps slow a forger: 500,000 USDC and 500,000 USDT per six hours, with payouts above 450,000 held six hours.

### History

- 2026-12-10: scaffolded by tools/new_finding.py at block 26598000.
- 2026-12-10: checked at block 26,598,000 and moved to findings.
- 2026-12-26: read for #5330: nobody can move the pool or change the scheme, but its administration can take the one-time-signer route (the owner, 2026-12-26). MEDIUM kept.
