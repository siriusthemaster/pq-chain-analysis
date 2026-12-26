---
id: sponsorpaymaster-03df76c8-paymaster-signer
format: 2
title: SponsorPaymaster deposit open to a quantum-forged ECDSA sponsor signature
status: confirmed
severity: MEDIUM
justification: Any of its ECDSA signer keys authorizes spending the deposit; the owner can fix it by a UUPS upgrade, so MEDIUM.
category: quantum-exposure
pattern: PQ-4
study:
as_of: 2026-12-08
block: 26588900
contract:
  address: "0x03df76c8c30a88f424cf3cbbc36a1ca02763103b"
  name: "SponsorPaymaster"
  project:
  label:
  code: verified
  code_url: https://etherscan.io/address/0x03df76c8c30a88f424cf3cbbc36a1ca02763103b#code
  proxy_of: "0xb717f3b4c4d3aa40da1ee9c92f3d5e291bfd8d05"
  copies: 1
  family:
  upgradeable: "yes"
  admin: "0x199fc47fbcfd85d05b409d2333363b96beeeb0cf"
value:
  usd: 5197
  whose: operator
  basis: escrow
activity:
  txs_90d:
  last:
impact: funds-loss
action: Upgrade the implementation so that it verifies sponsor signatures with a post-quantum scheme.
evidence_level: source
checks:
- id: published-signer
  call: '0x0000000000000000000000000000000000000001'
  data: '0x83b53943ad78bb7aef18cd40cf01c9b1580b32a64d661ae1db3dd9b58d72ebb7000000000000000000000000000000000000000000000000000000000000001b5d6c3875125e993b001f5295f2915288fe28f901575622fd1e726cb5cecda5322dcbcfc88d1fa6f39443e975067ed8d9061849776f61201a55e214a6112a1eed'
  is: '0x000000000000000000000000f194bde4a6961ebeae5e4baa0a69fb84bddd54c5'
  says: a published sponsorship signature recovers an enabled signer, exposing its public key
  for: [what, notes]
- id: signature-tx
  tx: '0x4605dd434ddab9ce956dc4a6e96d787d2809b19d0ed54b30449edfc87e3402cd'
  to: '0x0000000071727de22e5e9d8baf0edac6f37da032'
  ok: true
  says: the transaction containing the recovered sponsor signature succeeded
  for: [notes]
- id: allowed-bundler
  call: '0x03df76c8c30a88f424cf3cbbc36a1ca02763103b'
  fn: isBundlerAllowed(address)(bool)
  args: ['0x2791a02da92175eb44d267cdcc954debf64ca31f']
  is: true
  says: a bundler whose key is exposed may submit sponsored operations
  for: [what, notes]
- id: bundler-exposed
  nonce: '0x2791a02da92175eb44d267cdcc954debf64ca31f'
  is: 21328
  says: the allowed bundler has signed transactions, exposing its ECDSA public key
  for: [what, notes]
- id: bundler-code
  code: '0x2791a02da92175eb44d267cdcc954debf64ca31f'
  is: empty
  says: the allowed bundler is an account without code
  for: [what, notes]
- id: unpaused
  call: '0x03df76c8c30a88f424cf3cbbc36a1ca02763103b'
  fn: paused()(bool)
  is: false
  says: sponsorship is not paused
  for: [what, notes]
- id: recover
  source: '0xb717f3b4c4d3aa40da1ee9c92f3d5e291bfd8d05'
  file: 'src/paymaster/v1/permissioned/SponsorPaymaster.sol'
  line: 258
  has: '(address recovered, ECDSA.RecoverError error,) = ECDSA.tryRecover(hash, signature);'
  says: 'the sponsor signature is recovered with ECDSA'
  for:
  - what
  - evidence-1
- id: contains
  source: '0xb717f3b4c4d3aa40da1ee9c92f3d5e291bfd8d05'
  file: 'src/paymaster/v1/permissioned/SponsorPaymaster.sol'
  line: 259
  has: 'if (error != ECDSA.RecoverError.NoError || !_containsVerifyingSigner(recovered)) {'
  says: 'the operation is sponsored if the recovered address is a verifying signer'
  for:
  - what
  - evidence-1
- id: allowlist
  source: '0xb717f3b4c4d3aa40da1ee9c92f3d5e291bfd8d05'
  file: 'src/paymaster/v1/permissioned/SponsorPaymaster.sol'
  line: 239
  has: 'if ($.enabled && !$.allowedBundlers.contains(tx.origin)) {'
  says: 'when the allowlist is on, only an allowed bundler can submit the sponsored operation'
  for:
  - notes
- id: addsigners
  source: '0xb717f3b4c4d3aa40da1ee9c92f3d5e291bfd8d05'
  file: 'src/paymaster/v1/permissioned/SponsorPaymaster.sol'
  line: 341
  has: 'function addVerifyingSigners(address[] calldata _newVerifyingSigners) external onlyOwner {'
  says: 'the owner adds signers by address, each again an ECDSA key'
  for:
  - evidence-2
  - justification
- id: upgrade
  source: '0xb717f3b4c4d3aa40da1ee9c92f3d5e291bfd8d05'
  file: 'src/paymaster/BasePaymaster.sol'
  line: 61
  has: 'function _authorizeUpgrade(address newImplementation) internal override onlyOwner {}'
  says: 'the owner authorizes UUPS upgrades, the fix path'
  for:
  - action
  - justification
- id: signers
  call: '0x03df76c8c30a88f424cf3cbbc36a1ca02763103b'
  fn: 'getAllSigners()(address[])'
  is:
  - '0xf194bde4a6961ebeae5e4baa0a69fb84bddd54c5'
  - '0xf281608be14d9a96ab417289737595c6c7de64ca'
  says: 'the verifying signers at the block'
  for:
  - notes
- id: allowlist-on
  call: '0x03df76c8c30a88f424cf3cbbc36a1ca02763103b'
  fn: 'isBundlerAllowlistEnabled()(bool)'
  is: 'true'
  says: 'the bundler allowlist is on at the block'
  for:
  - notes
- id: deposit
  call: '0x0000000071727de22e5e9d8baf0edac6f37da032'
  fn: 'balanceOf(address)(uint256)'
  args:
  - '0x03df76c8c30a88f424cf3cbbc36a1ca02763103b'
  is: '3645083281893720954'
  says: 'the paymaster''s deposit at EntryPoint v0.7, which pays the gas of the operations it sponsors'
  for:
  - what
  - justification
  - evidence-3
- id: "ep-deposit"
  call: "0x0000000071727de22e5e9d8baf0edac6f37da032"
  fn: "balanceOf(address)(uint256)"
  args: ["0x03df76c8c30a88f424cf3cbbc36a1ca02763103b"]
  is: 3645083281893720954
  says: "the operator's deposit for this paymaster at EntryPoint v0.7 is 3.6451 ETH"
  for: [notes, whose]
sources:
- who: "parithosh:01a257b2-46d3"
  date: 2026-12-09
  by: ai-assisted
  verdict: reported
reviews:
- who: "skylenet:T-01a25ad7-b947-72e8-b301-3725f781c131, OpenAI GPT"
  date: 2026-12-09
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: SponsorPaymaster accepts an exposed ECDSA sponsor; pinned checks establish an exposed allowed bundler, live sponsorship and a funded deposit, with owner-authorized upgrades available."
  claims: "8471106f74cfbebb4373ec74ed12154be162b7ec95777ca988ec2e497c0412bb"
- who: "CPerezz:census-01a28342-StampA, Claude"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: SponsorPaymaster.sol:239,258-259: allowed bundler tx.origin plus ECDSA-recovered verifying signer; both keys exposed EOAs, unpaused, deposit 3.6451 ETH; owner UUPS fix path."
  claims: "d3cc42fab5a3121c27660a792e3f0a0f040b36cd0671c8ab8f41f3488362331c"
related: []
---

## What happens

This paymaster pays gas when an allowed bundler submits an operation with a sponsor's ECDSA signature. A quantum attacker can recover an exposed sponsor key and an exposed allowed bundler key, then spend the paymaster's EntryPoint deposit on its own operations.

## Evidence

- [_validatePaymasterUserOp](https://etherscan.io/address/0xb717f3b4c4d3aa40da1ee9c92f3d5e291bfd8d05#code) recovers the sponsor with ECDSA tryRecover and accepts it if it is a verifying signer.
- [addVerifyingSigners](https://etherscan.io/address/0xb717f3b4c4d3aa40da1ee9c92f3d5e291bfd8d05#code) lets the owner add other addresses, each again checked with ECDSA.
- The paymaster's [deposit at EntryPoint v0.7](https://etherscan.io/address/0x0000000071727de22e5e9d8baf0edac6f37da032#readContract) is 3.6451 ETH at the block, what a forged sponsorship can spend.

## Reviewer notes

### Mechanism

The address is an ERC-1967 proxy to SponsorPaymaster 0xb717f3b4c4d3aa40da1ee9c92f3d5e291bfd8d05. _validatePaymasterUserOp (line 227) first requires tx.origin to be an allowed bundler when the allowlist is on (line 239; it is on at the block), then recovers the sponsor with ECDSA.tryRecover (line 258) and accepts it if _containsVerifyingSigner (259). EntryPoint v0.7 then charges the gas to the deposit. The allowlist limits who submits the bundle, not whose operation is sponsored: a forged sponsorship goes through any allowed bundler, and bundler keys are ECDSA too. The verifying signers at the block are [0xf194bde4a6961EbEae5E4baa0A69Fb84bddd54C5, 0xF281608be14D9A96AB417289737595c6C7De64cA]. addVerifyingSigners (341, onlyOwner) adds addresses only; _authorizeUpgrade (BasePaymaster line 61, onlyOwner) gates the fix. Nothing here asks an ERC-1271 contract or a post-quantum signer.

### Checks

- Decoded signature-tx's handleOps input, sliced paymasterAndData[116:], and called getHash at block 26,588,877. The EIP-191 digest and signature in published-signer recover the enabled signer. The transaction's origin is still allowed, has no code and has nonce 21,328; a quantum attacker can submit as that bundler without relying on its service accepting forged requests.
- Found among the paymasters named in UserOperationEvent logs of EntryPoint v0.6, v0.7 and v0.8 (XATU, blocks 17,000,000 to 26,589,000), ranked by sponsored operations; none had a card, entry or row on main.
- Value: value.usd counts what the address holds; the deposit it can lose sits in the EntryPoint (check `deposit`).
- eth_getCode at block 26,588,900: 133 bytes
- EIP-1967 implementation slot at block 26,588,900: 0xb717f3b4c4d3aa40da1ee9c92f3d5e291bfd8d05
- EIP-1967 admin slot empty; the implementation has an upgrade function; owner() at block 26,588,900: 0x199fc47fbcfd85d05b409d2333363b96beeeb0cf
- Sourcify/Blockscout for 0x03df76c8c30a88f424cf3cbbc36a1ca02763103b: verified, name ERC1967Proxy
- Sourcify/Blockscout for 0xb717f3b4c4d3aa40da1ee9c92f3d5e291bfd8d05: verified, name SponsorPaymaster
- value at block 26,588,900: 0.00 ETH + 0 priced tokens = $0
- Value: the 3.6451 ETH deposit at EntryPoint v0.7, counted as escrow: it sits in the EntryPoint, and forged sponsorships spend it as gas.

### History

- 2026-12-09: scaffolded by tools/new_finding.py at block 26588900.
- 2026-12-25: value 0 (held) to 5,197 (escrow): the EntryPoint deposit counted, for #5321. MEDIUM kept.
