---
id: bridge-b323692b-oracle-signatures
format: 2
title: TON bridge unlocks locked tokens on six of nine oracles' ECDSA signatures
status: confirmed
severity: CRITICAL
justification: "Forged oracle keys unlock every held token; no owner or upgrade changes the check, and users can't leave without it."
category: quantum-exposure
pattern: PQ-5
study:
as_of: 2026-12-10
block: 26600000
contract:
  address: "0xb323692b6d4db96af1f52e4499a2bd0ded9af3c5"
  name: "Bridge"
  project:
  label:
  code: verified
  code_url: https://etherscan.io/address/0xb323692b6d4db96af1f52e4499a2bd0ded9af3c5#code
  proxy_of:
  copies: 1
  family:
  upgradeable: "no"
  admin:
value:
  usd: 566291
  whose: users
  basis: held
activity:
  txs_90d:
  last:
impact: funds-loss
action: Deploy a bridge that checks post-quantum oracle signatures and move the locked tokens and users to it.
evidence_level: source
checks:
- id: threshold
  source: '0xb323692b6d4db96af1f52e4499a2bd0ded9af3c5'
  file: contracts/Bridge.sol
  line: 56
  has: signatures.length >= (2 * oracleSet.length + 2) / 3,
  says: 'a vote needs signatures from (2n+2)/3 oracles: six of nine'
  for:
  - what
  - evidence-1
- id: loop
  source: '0xb323692b6d4db96af1f52e4499a2bd0ded9af3c5'
  file: contracts/Bridge.sol
  lines:
  - 62
  - 69
  has: checkSignature(digest, signatures[i]);
  says: every signature in the vote is checked, so each one costs a recovery
  for:
  - what
  - evidence-1
- id: unlock
  source: '0xb323692b6d4db96af1f52e4499a2bd0ded9af3c5'
  file: contracts/Bridge.sol
  lines:
  - 104
  - 107
  has: _generalVote(_id, signatures);
  says: unlock pays tokens out only after the oracle vote passes
  for:
  - what
  - evidence-2
  - justification
- id: recover-line
  source: '0xb323692b6d4db96af1f52e4499a2bd0ded9af3c5'
  file: contracts/SignatureChecker.sol
  line: 36
  has: ecrecover(prefixedHash, v, r, s) == sig.signer,
  says: each signature is recovered with the plain ecrecover
  for:
  - what
  - evidence-1
  - justification
- id: set
  call: '0xb323692b6d4db96af1f52e4499a2bd0ded9af3c5'
  fn: getFullOracleSet()(address[])
  is:
  - '0x350c296d70318b050e1e85c315f411c5c4cb1c7b'
  - '0x11703c63ad0edbd152bc963b1065d25a84915c1c'
  - '0x6d5e361f7e15eba73e41904f4fb2a7d2ca045162'
  - '0x43931b8c29e34a8c16695408cd56327f511cf086'
  - '0x7a0d3c42f795ba2db707d421add31deda9f1fec1'
  - '0x88352632350690ef22f9a580e6b413c747c01fb2'
  - '0xeb8975966daf0c86721c14b8bb7dfb89fcbb99ca'
  - '0x48bf4a783ecfb7f9aacab68d28b06fdaff37ac43'
  - '0x954ae64bb0268b06ffefbb6f454867a5f2cb3177'
  says: the bridge has nine oracles
  for:
  - what
  - evidence-1
- id: rotate
  source: '0xb323692b6d4db96af1f52e4499a2bd0ded9af3c5'
  file: contracts/Bridge.sol
  lines:
  - 112
  - 121
  has: function voteForNewOracleSet(
  says: oracle changes go through the same vote
  for:
  - action
  - evidence-3
  - notes
- id: lock
  source: '0xb323692b6d4db96af1f52e4499a2bd0ded9af3c5'
  file: contracts/Bridge.sol
  line: 83
  has: IERC20(token).safeTransferFrom(msg.sender, address(this), amount);
  says: lock takes the caller's tokens into the bridge, to be credited on TON
  for:
  - what
  - whose
- id: payout
  source: '0xb323692b6d4db96af1f52e4499a2bd0ded9af3c5'
  file: contracts/Bridge.sol
  line: 107
  has: IERC20(data.token).safeTransfer(data.receiver, data.amount);
  says: unlock pays the voted amount of the voted token to the voted receiver
  for:
  - what
  - evidence-2
  - justification
- id: no-proxy
  storage: '0xb323692b6d4db96af1f52e4499a2bd0ded9af3c5'
  slot: '0x360894a13ba1a3210667c828492db98dca3e2076cc3735a920a3ca505d382bbc'
  is: 0
  says: the EIP-1967 implementation slot is empty, so the address is not a proxy
  for:
  - evidence-3
  - justification
- id: no-upgrade
  selector: '0xb323692b6d4db96af1f52e4499a2bd0ded9af3c5'
  fn: upgradeTo(address)
  absent: true
  says: the code has no upgrade function
  for:
  - action
  - evidence-3
  - justification
- id: ton-tx
  source: '0xb323692b6d4db96af1f52e4499a2bd0ded9af3c5'
  file: TonUtils.sol
  line: 5
  has: struct TonTxID {
  says: the signed swap data names the TON transaction an unlock pays for
  for:
  - what
- id: no-upgrade-call
  selector: "0xb323692b6d4db96af1f52e4499a2bd0ded9af3c5"
  fn: "upgradeToAndCall(address,bytes)"
  absent: true
  says: "it has no upgradeToAndCall function"
  for: [justification, notes]
- id: no-owner
  selector: "0xb323692b6d4db96af1f52e4499a2bd0ded9af3c5"
  fn: "owner()"
  absent: true
  says: "it has no owner function"
  for: [justification, notes]
- id: no-delegatecall
  bytecode: "0xb323692b6d4db96af1f52e4499a2bd0ded9af3c5"
  has: "5af4"
  absent: true
  says: "its code never hands a call over to other code (no GAS, DELEGATECALL in it)"
  for: [justification, notes]
- id: held-usdt
  call: "0xdac17f958d2ee523a2206206994597c13d831ec7"
  fn: "balanceOf(address)(uint256)"
  args: ["0xb323692b6d4db96af1f52e4499a2bd0ded9af3c5"]
  is: "465923267915"
  says: "the bridge holds 465,923 USDT at the block"
  for: [what, notes]
- id: held-usdc
  call: "0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48"
  fn: "balanceOf(address)(uint256)"
  args: ["0xb323692b6d4db96af1f52e4499a2bd0ded9af3c5"]
  is: "56562013766"
  says: "the bridge holds 56,562 USDC at the block"
  for: [what, notes]
- id: held-dai
  call: "0x6b175474e89094c44da98b954eedeac495271d0f"
  fn: "balanceOf(address)(uint256)"
  args: ["0xb323692b6d4db96af1f52e4499a2bd0ded9af3c5"]
  is: "18018211896961552412318"
  says: "the bridge holds 18,018 DAI at the block"
  for: [what, notes]
- id: held-wbtc
  call: "0x2260fac5e5542a773aa44fbcfedf7c193bc2c599"
  fn: "balanceOf(address)(uint256)"
  args: ["0xb323692b6d4db96af1f52e4499a2bd0ded9af3c5"]
  is: "53745815"
  says: "the bridge holds 0.537 WBTC at the block"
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
  note: "tools/verify_card.py, another model, from --prepare: unlock pays any held token after (2n+2)/3 oracle ecrecover signatures, six of nine; no other guard; signed data names a TON transaction"
  claims: "110df1c5f751509c67fa42cfbf1dbde7c153fcbd505ba34c7dafec78c6a2f872"
- who: "siriusthemaster:reader, Grok"
  date: 2027-01-01
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: Confirmed: every check re-ran ok at block 26,600,000; unlock pays after six of nine oracle signatures by plain ecrecover, the set has nine oracles, and no owner, proxy or upgrade."
  claims: "0678ab0ac5b703fe6fb9ae3dc6b708c4011a7a46192017f098348b09cd1ff8f8"
related: []
---

## What happens

This bridge holds tokens users lock to receive wrapped tokens on TON. unlock pays out any amount of a held token once at least six of its nine oracles sign, each signature checked with ecrecover. A quantum attacker who derives six oracle keys can unlock everything the bridge holds.

## Evidence

- [unlock](https://etherscan.io/address/0xb323692b6d4db96af1f52e4499a2bd0ded9af3c5#code) needs two thirds of the oracles to sign, each recovered with ecrecover, then pays the receiver.
- unlock has no cap, delay or pause: the [vote](https://etherscan.io/address/0xb323692b6d4db96af1f52e4499a2bd0ded9af3c5#code) is its only guard.
- The [bridge](https://etherscan.io/address/0xb323692b6d4db96af1f52e4499a2bd0ded9af3c5) has no owner and no upgrade; oracles change only by the same signed vote.

## Reviewer notes

### Mechanism

unlock (Bridge.sol 101-110) is open to anyone. _generalVote (51-70) needs (2n+2)/3 signatures, six of the nine oracles at the block, sorted by signer, each an oracle, each checked by checkSignature (SignatureChecker.sol 7-39) with a plain ecrecover; the digest is then marked finished and the voted amount paid. allowLock and disabledTokens gate only lock, not unlock. voteForNewOracleSet (112-121), voteForSwitchLock and voteForDisableToken take the same vote, so the oracles can replace one another but not the signature scheme. Rated CRITICAL (exposure rubric, step 3, under R1, the owner, 2026-12-25): no upgrade and no owner; a new oracle set is again ECDSA, and six oracles signing the tokens to a new bridge is an ordinary payout, not a fix. Users have no withdrawal of their own.

### Checks

- eth_getCode at block 26,600,000: 8,855 bytes
- EIP-1967, EIP-1822, beacon and ZeppelinOS slots empty; not an EIP-1167 clone
- not a proxy: no DELEGATECALL opcode and no upgradeTo, upgradeToAndCall or upgrade selector
- owner() and admin() at block 26,600,000: no answer
- Sourcify/Blockscout for 0xb323692b6d4db96af1f52e4499a2bd0ded9af3c5: verified, name Bridge
- value at block 26,600,000: 0.00 ETH + 11 priced tokens = $566,291
- Ruled out: another guard on unlock. It reads no flag, limit or window; lock alone checks allowLock and disabledTokens.
- Project left empty: no check names the team that runs the oracles.

### History

- 2026-12-10: scaffolded by tools/new_finding.py at block 26600000.
- 2026-12-11: checked for #1543 against verified source; tied the action to its checks and the TON link to the signed swap data.
- 2026-12-26: #5330: MEDIUM to CRITICAL at step 3 under R1 (the owner, 2026-12-25): the forgeable signers paying the pool out to a new bridge no longer counts as the fix, and nothing else changes the check or moves the pool.
- 2026-12-29: checks added for the ways to change the code and for who can act (#6034).
