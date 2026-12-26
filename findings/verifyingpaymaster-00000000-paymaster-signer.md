---
id: verifyingpaymaster-00000000-paymaster-signer
format: 2
title: Alchemy-style paymaster deposit open to a quantum-forged ECDSA sponsor signature
status: confirmed
severity: MEDIUM
justification: One ECDSA key authorizes spending the deposit; the owner can fix it by a UUPS upgrade, so MEDIUM.
category: quantum-exposure
pattern: PQ-4
study:
as_of: 2026-12-08
block: 26588900
contract:
  address: "0x000000000804ff442be7d200445362c46a008add"
  name: "VerifyingPaymaster"
  project:
  label:
  code: verified
  code_url: https://etherscan.io/address/0x000000000804ff442be7d200445362c46a008add#code
  proxy_of: "0x084d630715520df7be84ed75cf7b5b4744669868"
  copies: 1
  family:
  upgradeable: "yes"
  admin: "0xddf32240b4ca3184de7ec8f0d5aba27dec8b7a5c"
value:
  usd: 75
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
  data: '0x913986aa9612906af98dea945464114320bf63a5a9d908d5c73653562f1ba22e000000000000000000000000000000000000000000000000000000000000001b421e71f95be264da8a2663cf879012ca6a05763471f52142985172196b6f85a44e069b64d4625d76b358fcc56975fb8e79c84c3ed4beabe1ac2bf7f052590a21'
  is: '0x00000000000000000000000013dc4c4458941ef33e02c9b5a34c4d55b6f5dbc2'
  says: a published sponsorship signature recovers the current signer, exposing its public key
  for: [what, notes]
- id: signature-tx
  tx: '0x9ea5cfde6cd39368c2076e499d7c82187118624252ec1f58815a0d7f2193fad1'
  to: '0x4337084d9e255ff0702461cf8895ce9e3b5ff108'
  ok: true
  says: the transaction containing the recovered sponsor signature succeeded
  for: [notes]
- id: registry
  call: '0x000000000804ff442be7d200445362c46a008add'
  fn: allowedSenderRegistryAddress()(address)
  is: '0x4237fb143d80dd916647f1263541e107ed4a7405'
  says: submission is gated by this registry
  for: [what, notes]
- id: allowed-bundler
  call: '0x4237fb143d80dd916647f1263541e107ed4a7405'
  fn: isAllowedSender(address)(bool)
  args: ['0x0e902b2d0408754271c9e97d81fd2ede279cade6']
  is: true
  says: this transaction origin is allowed to submit
  for: [what, notes]
- id: bundler-exposed
  nonce: '0x0e902b2d0408754271c9e97d81fd2ede279cade6'
  is: 14683
  says: the allowed bundler has exposed its ECDSA public key by signing transactions
  for: [what, notes]
- id: bundler-code
  code: '0x0e902b2d0408754271c9e97d81fd2ede279cade6'
  is: empty
  says: the allowed bundler is an account without code
  for: [what, notes]
- id: live-entrypoint
  call: '0x000000000804ff442be7d200445362c46a008add'
  fn: entryPoint()(address)
  is: '0x4337084d9e255ff0702461cf8895ce9e3b5ff108'
  says: the EntryPoint has not been zeroed by pause
  for: [what, notes]
- id: recover
  source: '0x084d630715520df7be84ed75cf7b5b4744669868'
  file: 'src/VerifyingPaymaster.sol'
  line: 221
  has: 'if (verifyingSigner != hash.toEthSignedMessageHash().recover(paymasterData)) {'
  says: 'sponsorship is valid only if ECDSA recovers verifyingSigner'
  for:
  - what
  - evidence-1
- id: update
  source: '0x084d630715520df7be84ed75cf7b5b4744669868'
  file: 'src/VerifyingPaymaster.sol'
  line: 112
  has: 'function updateVerifyingSigner(address newVerifyingSigner) external onlyOwner {'
  says: 'the owner can replace the signer, but only with another address checked by ECDSA'
  for:
  - evidence-2
  - justification
- id: upgrade
  source: '0x084d630715520df7be84ed75cf7b5b4744669868'
  file: 'src/VerifyingPaymaster.sol'
  line: 403
  has: 'function _authorizeUpgrade('
  says: 'the owner authorizes UUPS upgrades, the fix path'
  for:
  - action
  - justification
- id: signer
  call: '0x000000000804ff442be7d200445362c46a008add'
  fn: 'verifyingSigner()(address)'
  is: '0x13dc4c4458941Ef33E02c9b5a34c4d55b6F5dbC2'
  says: 'the one key whose signature spends the deposit'
  for:
  - what
  - notes
- id: deposit
  call: '0x4337084d9e255ff0702461cf8895ce9e3b5ff108'
  fn: 'balanceOf(address)(uint256)'
  args:
  - '0x000000000804ff442be7d200445362c46a008add'
  is: '52607007645232060'
  says: 'the paymaster''s deposit at EntryPoint v0.8, which pays the gas of the operations it sponsors'
  for:
  - what
  - justification
  - evidence-3
- id: "ep-deposit"
  call: "0x4337084d9e255ff0702461cf8895ce9e3b5ff108"
  fn: "balanceOf(address)(uint256)"
  args: ["0x000000000804ff442be7d200445362c46a008add"]
  is: 52607007645232060
  says: "the operator's deposit for this paymaster at EntryPoint v0.8 is 0.0526 ETH"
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
  note: "tools/verify_card.py, another model, from --prepare: Source confirms ECDSA-only sponsorship and owner-authorized upgrades; pinned reads and the successful trace establish exposed sponsor and allowed bundler keys and a funded, live EntryPoint path."
  claims: "42e4ece4ff879e571cb0a651f782dc1099f2eed4f2e90fe90b60b04636669d69"
- who: "CPerezz:census-01a28342-StampA, Claude"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: VerifyingPaymaster.sol:221 requires ECDSA recovery equal verifyingSigner (exposed EOA), allowed bundler exposed, EntryPoint deposit 0.0526 ETH; sibling card is another address."
  claims: "f7d340ded4b1559a259e1a54ae201b32144cc243701bcd3afb0ddff7569b0001"
related: []
---

## What happens

This paymaster pays gas when an allowed bundler submits an operation with its sponsor's ECDSA signature. A quantum attacker can recover the exposed sponsor key and an exposed allowed bundler key, then spend the paymaster's EntryPoint deposit on its own operations.

## Evidence

- [_validatePaymasterUserOp](https://etherscan.io/address/0x084d630715520df7be84ed75cf7b5b4744669868#code) fails the operation unless ECDSA recovers verifyingSigner from the sponsor signature.
- [updateVerifyingSigner](https://etherscan.io/address/0x084d630715520df7be84ed75cf7b5b4744669868#code) lets the owner swap in another address, which is again checked with ECDSA.
- The paymaster's [deposit at EntryPoint v0.8](https://etherscan.io/address/0x4337084d9e255ff0702461cf8895ce9e3b5ff108#readContract) is 0.0526 ETH at the block, what a forged sponsorship can spend.

## Reviewer notes

### Mechanism

The address is an ERC-1967 proxy to VerifyingPaymaster 0x084d630715520df7be84ed75cf7b5b4744669868. _validatePaymasterUserOp (line 187) hashes the operation and, in the sponsorship mode, compares verifyingSigner with the address recovered from the signature (line 221); on a match EntryPoint v0.8 charges the gas to the paymaster's deposit. updateVerifyingSigner (line 112, onlyOwner) only replaces the address; _authorizeUpgrade (line 403, onlyOwner) gates the upgrade that is the fix. verifyingSigner is 0x13dc4c4458941Ef33E02c9b5a34c4d55b6F5dbC2 at the block. Nothing here asks an ERC-1271 contract or a post-quantum signer.

### Checks

- Decoded signature-tx's handleOps input and standard-mode paymaster signature, called getHash at block 26,588,764, then applied EIP-191. published-signer recovers the current signer. The transaction's origin remains allowed, has no code and has nonce 14,683. The registry guard at implementation lines 192-197 is therefore passable with its exposed bundler key; pause zeroes entryPoint (123-125), which remains nonzero.
- Found among the paymasters named in UserOperationEvent logs of EntryPoint v0.6, v0.7 and v0.8 (XATU, blocks 17,000,000 to 26,589,000), ranked by sponsored operations; none had a card, entry or row on main.
- Value: value.usd counts what the address holds; the deposit it can lose sits in the EntryPoint (check `deposit`).
- eth_getCode at block 26,588,900: 183 bytes
- EIP-1967 implementation slot at block 26,588,900: 0x084d630715520df7be84ed75cf7b5b4744669868
- EIP-1967 admin slot empty; the implementation has an upgrade function; owner() at block 26,588,900: 0xddf32240b4ca3184de7ec8f0d5aba27dec8b7a5c
- Sourcify/Blockscout for 0x000000000804ff442be7d200445362c46a008add: verified, name ERC1967Proxy
- Sourcify/Blockscout for 0x084d630715520df7be84ed75cf7b5b4744669868: verified, name VerifyingPaymaster
- value at block 26,588,900: 0.00 ETH + 0 priced tokens = $0
- Value: the 0.0526 ETH deposit at EntryPoint v0.8, counted as escrow: it sits in the EntryPoint, and forged sponsorships spend it as gas.

### History

- 2026-12-09: scaffolded by tools/new_finding.py at block 26588900.
- 2026-12-25: value 0 (held) to 75 (escrow): the EntryPoint deposit counted, for #5321. MEDIUM kept.
