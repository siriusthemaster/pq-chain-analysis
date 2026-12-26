---
id: bridge-cbb53f02-signer-key
format: 2
title: Bridge pays token deposits on its verify key's ECDSA signature
status: confirmed
severity: CRITICAL
justification: "Forging one key empties the pool; the owner can only name another such key, and users have no other way out."
category: quantum-exposure
pattern: PQ-4
study:
as_of: 2026-12-10
block: 26600000
contract:
  address: "0xcbb53f02d29ec2ae25e378a94dc701442b1f2aa4"
  name: "Bridge"
  project:
  label:
  code: verified
  code_url: https://etherscan.io/address/0xcbb53f02d29ec2ae25e378a94dc701442b1f2aa4#code
  proxy_of:
  copies: 1
  family:
  upgradeable: "no"
  admin: "0x32d021f3cb2b86df799f462eec15147774e31d48"
value:
  usd: 0
  whose: users
  basis: held
activity:
  txs_90d:
  last:
impact: funds-loss
action: Tell users to bridge their DYP out now, and move deposits to a new bridge that checks post-quantum signatures.
evidence_level: executed
checks:
- id: recover
  source: '0xcbb53f02d29ec2ae25e378a94dc701442b1f2aa4'
  file: Bridge.sol
  line: 652
  has: return (recoverSigner(message, signature) == verifyAddress);
  says: verify (called by withdraw) recovers a signer with ECDSA
  for:
  - what
  - evidence-1
  - justification
- id: setter
  source: '0xcbb53f02d29ec2ae25e378a94dc701442b1f2aa4'
  file: Bridge.sol
  line: 600
  has: function setVerifyAddress
  says: setVerifyAddress changes the signer
  for:
  - justification
  - notes
  - action
- id: signer
  call: '0xcbb53f02d29ec2ae25e378a94dc701442b1f2aa4'
  fn: verifyAddress()(address)
  is: '0x072bc8750a0852c0eac038be3e7f2e7c7dab1e94'
  says: The signer it keeps in storage is 0x072bc8750a0852c0eac038be3e7f2e7c7dab1e94 at the block
  for:
  - what
  - notes
- id: signer-code
  code: '0x072bc8750a0852c0eac038be3e7f2e7c7dab1e94'
  is: empty
  says: 'the signer''s account has no code: an ECDSA key controls it'
  for:
  - notes
- id: dep
  source: '0xcbb53f02d29ec2ae25e378a94dc701442b1f2aa4'
  file: Bridge.sol
  line: 611
  has: IERC20(TRUSTED_TOKEN_ADDRESS).safeTransferFrom(msg.sender, address(this), amount);
  says: deposit pulls the user's own tokens into the bridge
  for:
  - whose
  - what
  - evidence-3
- id: pay
  source: '0xcbb53f02d29ec2ae25e378a94dc701442b1f2aa4'
  file: Bridge.sol
  line: 622
  has: IERC20(TRUSTED_TOKEN_ADDRESS).safeTransfer(msg.sender, amount);
  says: a signed withdrawal pays the caller from the pool
  for:
  - what
  - evidence-2
- id: cap
  source: '0xcbb53f02d29ec2ae25e378a94dc701442b1f2aa4'
  file: Bridge.sol
  line: 578
  has: uint public dailyTokenWithdrawLimitPerAccount = 600_000e18;
  says: the code starts with a daily cap for each account, which the owner can change
  for:
  - notes
- id: no-upgrade
  selector: '0xcbb53f02d29ec2ae25e378a94dc701442b1f2aa4'
  fn: upgradeTo(address)
  absent: true
  says: the code has no upgradeTo function, so it cannot be swapped for a post-quantum verifier
  for:
  - action
  - justification
- id: held
  call: '0x39b46b212bdf15b42b166779b9d1787a68b9d0c3'
  fn: balanceOf(address)(uint256)
  args:
  - '0xcbb53f02d29ec2ae25e378a94dc701442b1f2aa4'
  is: 185022152835942487845104
  says: The bridge holds 185,022 DYP at the block
  for:
  - what
  - notes
- id: no-contracts
  source: '0xcbb53f02d29ec2ae25e378a94dc701442b1f2aa4'
  file: Bridge.sol
  line: 571
  has: require(!(address(msg.sender).isContract()) && tx.origin == msg.sender
  says: withdraw refuses a contract caller, so signed withdrawals go to plain accounts
  for:
  - justification
  - notes
- id: cap-now
  call: "0xcbb53f02d29ec2ae25e378a94dc701442b1f2aa4"
  fn: "dailyTokenWithdrawLimitPerAccount()(uint256)"
  is: 600000000000000000000000
  says: "the owner's current cap is 600,000 tokens a day for each account, more than the bridge holds"
  for: [what, evidence-2, notes]
- id: forged
  call: "0xcbb53f02d29ec2ae25e378a94dc701442b1f2aa4"
  data: "0xfe55892d00000000000000000000000000000000000000000000272e122d42e9211e68f00000000000000000000000000000000000000000000000000000000000000001000000000000000000000000000000000000000000000000000000003ade68b100000000000000000000000000000000000000000000000000000000000000800000000000000000000000000000000000000000000000000000000000000060000000000000000000000000000000000000000000000000000000000000001b4962d73871949231b15279216fea41c84e78d941576fffed2d6f1af5ca20c1b47cc3c1e7d213cc45a9ca6de3fa696508f7bd543747c6b77c717ec330412f679a"
  from: "0x00000000000000000000000000000000c0ffee01"
  is: "0x"
  override: {"0xcbb53f02d29ec2ae25e378a94dc701442b1f2aa4": {"stateDiff": {"0x0000000000000000000000000000000000000000000000000000000000000003": "0x0000000000000000000000007e5f4552091a69125d5dfcb7b8c2659029395bdf"}}}
  says: "with a test key as the verify key, one signed withdrawal pays any account all 185,022 DYP"
  for: [what, evidence-2, justification, notes]
- id: forged-refused
  call: "0xcbb53f02d29ec2ae25e378a94dc701442b1f2aa4"
  data: "0xfe55892d00000000000000000000000000000000000000000000272e122d42e9211e68f00000000000000000000000000000000000000000000000000000000000000001000000000000000000000000000000000000000000000000000000003ade68b100000000000000000000000000000000000000000000000000000000000000800000000000000000000000000000000000000000000000000000000000000060000000000000000000000000000000000000000000000000000000000000001b4962d73871949231b15279216fea41c84e78d941576fffed2d6f1af5ca20c1b47cc3c1e7d213cc45a9ca6de3fa696508f7bd543747c6b77c717ec330412f679a"
  from: "0x00000000000000000000000000000000c0ffee01"
  reverts_with: "invalid signature!"
  says: "the same call is refused while the real verify key is stored"
  for: [notes]
- id: no-sweep
  source: "0xcbb53f02d29ec2ae25e378a94dc701442b1f2aa4"
  file: Bridge.sol
  lines: [637, 639]
  has: "// function transferAnyERC20Token(address tokenAddress, address recipient, uint amount) external noContractsAllowed onlyOwner {"
  says: "the owner's function to take tokens out is commented out"
  for: [evidence-3, justification, notes]
- id: owner-sets-key
  call: "0xcbb53f02d29ec2ae25e378a94dc701442b1f2aa4"
  data: "0xb6e66b16000000000000000000000000000000000000000000000000000000000000dead"
  from: "0x32d021f3cb2b86df799f462eec15147774e31d48"
  is: "0x"
  says: "the owner, a plain account, can name another key"
  for: [evidence-3, notes]
- id: contract-owner-refused
  call: "0xcbb53f02d29ec2ae25e378a94dc701442b1f2aa4"
  data: "0xb6e66b16000000000000000000000000000000000000000000000000000000000000dead"
  from: "0xca11bde05977b3631167028862be2a173976ca11"
  reverts_with: "No Contracts Allowed!"
  override: {"0xcbb53f02d29ec2ae25e378a94dc701442b1f2aa4": {"stateDiff": {"0x0000000000000000000000000000000000000000000000000000000000000000": "0x000000000000000000000000ca11bde05977b3631167028862be2a173976ca11"}}}
  says: "a contract made the owner cannot: the bridge refuses any caller with code"
  for: [evidence-3, justification, action, notes]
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
  note: "tools/verify_card.py, another model, from --prepare: withdraw (Bridge.sol 615-625) pays DYP only on a signature recovered (652) against stored verifyAddress; transferAnyERC20Token is commented out, so no owner exit; no upgrade; 185,022 DYP matches held."
  claims: "14516e7b7831a0acd0807d27bb1a8d0a269eede601d2e9c2ccd79409839d6caf"
- who: "siriusthemaster:reader-5569, Grok"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: All checks re-ran at block 26,600,000; full Bridge.sol audit confirms transferAnyERC20Token is commented out, setDailyLimit(0) only freezes, and noContractsAllowed blocks contract/7702 owners."
  claims: "3b58e19135873609b5de7f8d8bf888bd38b042efe11d0e0ec767b1538b40e1ba"
related: []
---

## What happens

The bridge holds 185,022 DYP that users deposited and pays them out on its verify key's ECDSA signature. A quantum attacker who recovers that key takes all of it in one withdrawal. The owner can't take the tokens out, only name another such key.

## Evidence

- [withdraw](https://etherscan.io/address/0xcbb53f02d29ec2ae25e378a94dc701442b1f2aa4#code) recovers the signature with ECDSA, requires the stored verify key and pays the caller. No other function pays out.
- The daily cap for one account is 600,000 DYP and the [bridge](https://etherscan.io/address/0xcbb53f02d29ec2ae25e378a94dc701442b1f2aa4) holds 185,022. One forged withdrawal took all of it in a simulation.
- The [owner](https://etherscan.io/address/0x32d021f3cb2b86df799f462eec15147774e31d48) can only name another key: the function to take tokens out is commented out, and a contract as owner is refused.

## Reviewer notes

### Mechanism

deposit (Bridge.sol 607-614) pulls the trusted token 0x39b46b21 from the user (611). withdraw (615-625) refuses a replayed deposit id, recovers the signature with ECDSA (652), requires the stored verifyAddress (0x072bc875, a plain account), and pays the caller (622) within the daily cap for one account. The source starts that cap at a lower or equal figure (578); the owner has it at 600,000 at the block. A deposit is paid back only on the other chain, or here on that signature.

Rated CRITICAL (exposure rubric, step 2; the owner's R1 of 2026-12-25). There is no proxy, upgrade or sweep. The owner's only functions set the verify key (600) and the cap (603) or hand over ownership. Another key is as forgeable, and signing the pool out with it is no fix. The one-time-signer route needs a contract as owner that installs a signer, pays and removes it in one transaction; noContractsAllowed (571) refuses it. The owner's plain account could name a throwaway key and have a user withdraw in a later transaction, but its own key is as forgeable, and the throwaway signature is public before the key is removed.

### Checks

- eth_getCode at block 26,600,000: 7,780 bytes
- EIP-1967, EIP-1822, beacon and ZeppelinOS slots empty; not an EIP-1167 clone
- not a proxy: no DELEGATECALL opcode and no upgradeTo, upgradeToAndCall or upgrade selector
- owner() at block 26,600,000: 0x32d021f3cb2b86df799f462eec15147774e31d48
- Sourcify/Blockscout for 0xcbb53f02d29ec2ae25e378a94dc701442b1f2aa4: verified, name Bridge
- value at block 26,600,000: 0.00 ETH + 0 priced tokens = $0
- The bridge holds 185,022 DYP at block 26,600,000 (not a priced token, so the header value reads $0); tokens deposited later are exposed the same way.
- The forged withdrawal and the refused contract owner are simulated calls with a planted key and a planted owner.
- Project left empty: no check names the team.

### History

- 2026-12-10: scaffolded by tools/new_finding.py at block 26600000.
- 2026-12-26: MEDIUM to CRITICAL (#5330, step 2): a new bridge that users move to is not a fix when only the forgeable key pays them out (R1). The cap is corrected to the one on chain.
