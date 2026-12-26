---
id: contract-bffd7974-signer-quorum
format: 2
title: "Deposit contract pays out on two of three validators' forgeable ECDSA keys"
status: confirmed
severity: CRITICAL
justification: "Two forged keys take the deposits; no role can move them or change the check, and users get out only on those keys."
category: quantum-exposure
pattern: PQ-5
study:
as_of: 2026-12-24
block: 26700000
contract:
  address: "0xbffd79740f9dbb1db94f53bc4c7f8e6ae67b2678"
  name:
  project:
  label:
  code: bytecode
  code_url: https://etherscan.io/address/0xbffd79740f9dbb1db94f53bc4c7f8e6ae67b2678#code
  proxy_of:
  copies: 1
  family:
  upgradeable: "no"
  admin:
value:
  usd: 11769
  whose: users
  basis: held
activity:
  txs_90d:
  last:
impact: funds-loss
action: "Deploy a contract that checks post-quantum validator signatures and release the deposits to it."
evidence_level: bytecode
checks:
- id: "relay"
  tx: "0x374657063c59bd4906ab6a24fe2ac5cd0d862cfe6a359f174913eeccd3e6782f"
  to: "0xbffd79740f9dbb1db94f53bc4c7f8e6ae67b2678"
  ok: true
  says: "a release call to this contract succeeded"
  for:
  - what
  - evidence-2
- id: "ecr"
  bytecode: "0xbffd79740f9dbb1db94f53bc4c7f8e6ae67b2678"
  has: "604080515f808252602082018084528a905260ff891692820192909252606081018790526080810186905260019060a0016020604051602081039080840390855afa158015612423573d5f803e3d5ffd5b"
  says: "each signature is recovered by calling precompile 0x01 with all the remaining gas, and a failed call reverts"
  for:
  - action
  - what
  - evidence-1
  - justification
- id: "val"
  bytecode: "0xbffd79740f9dbb1db94f53bc4c7f8e6ae67b2678"
  has: "6001600160a01b0381165f9081526008602052604090205490915060ff16611be25760405163de8e9f3b60e01b81526001600160a01b038216600482015260240161096c565b826001600160a01b0316816001600160a01b031611611c1457604051632c27d7a360e01b815260040160405180910390fd"
  says: "each recovered address must be flagged in the validator mapping (slot 8) or the call reverts, and addresses must ascend"
  for:
  - what
  - evidence-1
- id: "quo"
  bytecode: "0xbffd79740f9dbb1db94f53bc4c7f8e6ae67b2678"
  has: "6002811015611b22576040516378f4355360e11b8152600481018290526002602482015260440161096c56"
  says: "fewer than 2 signatures revert with the quorum error (minimum 2)"
  for:
  - what
  - evidence-1
  - justification
- id: "no1271"
  bytecode: "0xbffd79740f9dbb1db94f53bc4c7f8e6ae67b2678"
  has: "1626ba7e"
  absent: true
  says: "the final ERC-1271 selector appears nowhere in the code, so a validator with real code is never asked"
  for:
  - notes
- id: "v0"
  storage: "0xbffd79740f9dbb1db94f53bc4c7f8e6ae67b2678"
  slot: 5
  is: "0x389c95530a6a663c12e221298e35deee1cf1731b"
  says: "validator key 1 in slot 5"
  for:
  - what
- id: "v1"
  storage: "0xbffd79740f9dbb1db94f53bc4c7f8e6ae67b2678"
  slot: 6
  is: "0x541417de330b4fc54b7fa6076b13bbe9f324fed7"
  says: "validator key 2 in slot 6"
  for:
  - what
- id: "v2"
  storage: "0xbffd79740f9dbb1db94f53bc4c7f8e6ae67b2678"
  slot: 7
  is: "0x384b26a5415750ef2940cafa5577efb6430f0141"
  says: "validator key 3 in slot 7"
  for:
  - what
- id: "flag0"
  call: "0xbffd79740f9dbb1db94f53bc4c7f8e6ae67b2678"
  fn: "isValidator(address)(bool)"
  args: ["0x389c95530a6a663c12e221298e35deee1cf1731b"]
  is: true
  says: "validator 1 is flagged in the mapping the release path reads"
  for:
  - what
  - evidence-1
- id: "flag1"
  call: "0xbffd79740f9dbb1db94f53bc4c7f8e6ae67b2678"
  fn: "isValidator(address)(bool)"
  args: ["0x541417de330b4fc54b7fa6076b13bbe9f324fed7"]
  is: true
  says: "validator 2 is flagged in the mapping the release path reads"
  for:
  - what
  - evidence-1
- id: "flag2"
  call: "0xbffd79740f9dbb1db94f53bc4c7f8e6ae67b2678"
  fn: "isValidator(address)(bool)"
  args: ["0x384b26a5415750ef2940cafa5577efb6430f0141"]
  is: true
  says: "validator 3 is flagged in the mapping the release path reads"
  for:
  - what
  - evidence-1
- id: "clear"
  bytecode: "0xbffd79740f9dbb1db94f53bc4c7f8e6ae67b2678"
  has: "60085f600583600381106118de576118de61290e565b01546001600160a01b0316815260208101919091526040015f20805460ff1916905561190981612853565b90506118bf56"
  says: "the validator-replacement function clears the flag of each of the three stored keys"
  for:
  - notes
- id: "write"
  bytecode: "0xbffd79740f9dbb1db94f53bc4c7f8e6ae67b2678"
  has: "5b60038110156119bb5781816003811061192e5761192e61290e565b6020020151600582600381106119465761194661290e565b0180546001600160a01b0319166001600160a01b0392909216919091179055600160085f84846003811061197c5761197c61290e565b602090810291909101516001600160a01b031682528101919091526040015f20805460ff19169115159190911790556119b481612853565b9050611913565b"
  says: "it then writes three new keys to slots 5 to 7 and flags each in the mapping"
  for:
  - notes
- id: "gate"
  call: "0xbffd79740f9dbb1db94f53bc4c7f8e6ae67b2678"
  data: "0x2f29d581000000000000000000000000000000000000000000000000000000000000111100000000000000000000000000000000000000000000000000000000000022220000000000000000000000000000000000000000000000000000000000003333"
  from: "0x000000000000000000000000000000000000dead"
  reverts_with: "0xe2517d3f"
  says: "the replacement function (selector 0x2f29d581) refuses a caller without the admin role (access-control error)"
  for:
  - notes
- id: "needspause"
  call: "0xbffd79740f9dbb1db94f53bc4c7f8e6ae67b2678"
  data: "0x2f29d581000000000000000000000000000000000000000000000000000000000000111100000000000000000000000000000000000000000000000000000000000022220000000000000000000000000000000000000000000000000000000000003333"
  from: "0xfde0790a0e0ebcc816657746d4220fabdbe92cb9"
  reverts_with: "0x8dfc202b"
  says: "even the admin role holder is refused while the contract is not paused (expected-pause error)"
  for:
  - notes
- id: "paused"
  call: "0xbffd79740f9dbb1db94f53bc4c7f8e6ae67b2678"
  fn: "paused()(bool)"
  is: false
  says: "the contract is not paused at the block"
  for:
  - notes
- id: "admin"
  call: "0xbffd79740f9dbb1db94f53bc4c7f8e6ae67b2678"
  fn: "hasRole(bytes32,address)(bool)"
  args: ["0x0000000000000000000000000000000000000000000000000000000000000000", "0xfde0790a0e0ebcc816657746d4220fabdbe92cb9"]
  is: true
  says: "the contract at 0xfde0…2cb9 holds the admin role"
  for:
  - notes
  - admin
  - justification
- id: "dep"
  selector: "0xbffd79740f9dbb1db94f53bc4c7f8e6ae67b2678"
  fn: "depositNative(address)"
  says: "users send ETH in through depositNative(address)"
  for:
  - what
  - whose
- id: "usdt"
  call: "0xdac17f958d2ee523a2206206994597c13d831ec7"
  fn: "balanceOf(address)(uint256)"
  args: ["0xbffd79740f9dbb1db94f53bc4c7f8e6ae67b2678"]
  is: 11569485106
  says: "the contract holds 11,569.49 USDT"
  for:
  - what
  - evidence-3
  - whose
- id: "eth"
  call: "0xca11bde05977b3631167028862be2a173976ca11"
  fn: "getEthBalance(address)(uint256)"
  args: ["0xbffd79740f9dbb1db94f53bc4c7f8e6ae67b2678"]
  is: 137143349278305795
  says: "the contract holds about 0.137 ETH"
  for:
  - what
- id: "signs-now"
  tx: "0xe3765279ef7b64c4cd3b092cd24281cbe78f244149f59a56c5fb752668795dcc"
  to: "0xbffd79740f9dbb1db94f53bc4c7f8e6ae67b2678"
  ok: true
  says: "the validators signed a release days before the block"
  for:
  - justification
  - notes
- id: "admin-needs-signatures"
  call: "0xbffd79740f9dbb1db94f53bc4c7f8e6ae67b2678"
  data: "0x7570bbc6000000000000000000000000000000000000000000000000000000003b9aca00000000000000000000000000dac17f958d2ee523a2206206994597c13d831ec7000000000000000000000000fde0790a0e0ebcc816657746d4220fabdbe92cb900000000000000000000000000000000000000000000000000000000000f4240000000000000000000000000000000000000000000000000000001000000000000000000000000000000000000000000000000000000000000000000000000c00000000000000000000000000000000000000000000000000000000000000000"
  from: "0xfde0790a0e0ebcc816657746d4220fabdbe92cb9"
  reverts_with: "0xf1e86aa6"
  says: "even the admin is refused a release that no validator signed (quorum error)"
  for: [what, evidence-3, justification, notes]
- id: "no-upgrade-fn"
  selector: "0xbffd79740f9dbb1db94f53bc4c7f8e6ae67b2678"
  fn: "upgradeToAndCall(address,bytes)"
  absent: true
  says: "the code has no upgrade function"
  for: [justification, notes]
- id: roles-fixed
  call: '0xbffd79740f9dbb1db94f53bc4c7f8e6ae67b2678'
  fn: grantRole(bytes32,address)
  args:
  - '0x0000000000000000000000000000000000000000000000000000000000000000'
  - '0x000000000000000000000000000000000000dEaD'
  from: '0xfde0790a0e0ebcc816657746d4220fabdbe92cb9'
  reverts_with: '0x2e6b8d0b'
  says: the admin can't give its role to another account or contract
  for:
  - evidence-3
  - justification
  - notes
- id: admin-keys
  call: '0xfde0790a0e0ebcc816657746d4220fabdbe92cb9'
  fn: SIGNATURE_THRESHOLD()(uint256)
  is: '2'
  says: the admin contract acts on two signatures
  for:
  - evidence-3
  - notes
- id: admin-no-1271
  bytecode: '0xfde0790a0e0ebcc816657746d4220fabdbe92cb9'
  has: 1626ba7e
  absent: true
  says: the admin contract has no call that asks a contract to approve
  for:
  - notes
sources:
- who: "parithosh:01a25a43-beea, Claude"
  date: 2026-12-24
  by: ai-assisted
  verdict: reported
reviews:
- who: "skylenet:T-01a2a9d6-d585-73dd-b8ea-0941e25e8cda, Anthropic Claude"
  date: 2026-12-24
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: every claim holds: the release recovers at address 1, needs two ascending signers flagged in slot 8 of three keys, the contract is not paused, and the validators signed a release days before the block"
  claims: "91c80358217c26918d3209e399e1c60a044df0c6c10754840b3fa7f0c03c1e63"
- who: "skylenet:T-01a2a9d6-d585-73dd-b8ea-0941e25e8cda, Anthropic Claude"
  date: 2026-12-24
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: every claim holds: the release recovers at address 1, needs two ascending signers flagged in slot 8 of three keys, the contract is not paused, and the validators signed a release days before the block"
  claims: "824331772e56990d06f96a6a6d3cebf4a6b48a197f6b3b0a5827477f5ab0adec"
- who: "siriusthemaster:reader-5474, Grok"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: All 26 checks re-ran ok at block 26700000: 2-of-3 ECDSA validator quorum via ecrecover, non-upgradeable, admin can only pause or swap ECDSA keys, holds USDT/ETH."
  claims: "da8bdfe70f2c3499975ff977d9a7aee5f6b534009ffa5a60be0c49bdb2112e1f"
related:
- contract-bffd7974-rotate-signer-before-migrating
---

## What happens

This contract holds USDT and ETH users deposited. It releases them on ECDSA signatures from two of its three stored validators. A quantum attacker who derives two of those keys can take everything. No role can move the money or change that check, and users have no other way out.

## Evidence

- [The code](https://etherscan.io/address/0xbffd79740f9dbb1db94f53bc4c7f8e6ae67b2678#code) recovers each signature with ecrecover, needs two, and requires each signer to be a stored validator.
- [A release](https://etherscan.io/tx/0x374657063c59bd4906ab6a24fe2ac5cd0d862cfe6a359f174913eeccd3e6782f) succeeded on validator signatures.
- It holds [11,569 USDT](https://etherscan.io/address/0xbffd79740f9dbb1db94f53bc4c7f8e6ae67b2678). Its fixed [admin](https://etherscan.io/address/0xfde0790a0e0ebcc816657746d4220fabdbe92cb9), itself run by ECDSA keys, can only pause it and swap the validators.

## Reviewer notes

### Mechanism

Unverified. The release function (0x7570bbc6) checks a deadline, needs at least two signatures, recovers each by a STATICCALL to address 1 and requires flagged, ascending signers. 0x2f29d581 replaces the three keys, from the admin role and only while paused. The contract isn't a proxy. Rated CRITICAL (exposure rubric, R1, the owner, 2026-12-25): the code has no upgrade, the admin (0xfde0790a, which also holds the pauser, token and fee roles) can only install other ECDSA keys, and users get out only on a signed release. The admin can't hand its roles to a contract with another check: grantRole, revokeRole and renounceRole refuse it (RoleChangesDisabled). It is itself a contract that acts only on two of three ECDSA signatures and can't ask a contract signer. A release of the whole pool that validators sign, the old ones or new ones, is an ordinary payout and not a fix. The validators last signed in December 2026.

### Checks

- eth_getCode at block 26,700,000: 10,760 bytes
- EIP-1967, EIP-1822, beacon and ZeppelinOS slots empty; not an EIP-1167 clone
- not a proxy: no DELEGATECALL opcode and no upgradeTo, upgradeToAndCall or upgrade selector
- owner() and admin() at block 26,700,000: no answer
- Sourcify and Etherscan for 0xbffd79740f9dbb1db94f53bc4c7f8e6ae67b2678: not verified
- value at block 26,700,000: 0.14 ETH + 1 priced token = $11,769
- The bytecode has 43 functions and two calls that can send money out. An abstract run of the code from each function reached them only from the release (0x7570bbc6) and from lock, which pulls a deposit in.
- Run on a fork at block 26,700,000: 301 calls over all 43 functions, as the admin and as a stranger, paused and not, moved nothing. With two test keys as validators, one release took all USDT and another all ETH; none, one, or unlisted signatures were refused. The admin could pause, install its own validators and have them sign the USDT out.
- Ruled out: a pause in force: paused() is false.
- Ruled out: a contract signer: no isValidSignature selector.
- Checks taken over from the PQ-17 card on the same address, re-read at block 26,700,000.

### History

- 2026-12-24: scaffolded by tools/new_finding.py at block 26700000.
- 2026-12-24: confirmed by a second reader at block 26,700,000; MEDIUM kept (exposure rubric, step 3: a new contract the validators release the funds to).
- 2026-12-26: re-rated MEDIUM to CRITICAL for #5330 (R1, the owner, 2026-12-25; step 2: no fix can be counted on, and users can't leave without the forgeable parts).
