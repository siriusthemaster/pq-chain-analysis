---
id: contract-922f9a47-rotate-signer-before-migrating
format: 2
title: Hand-written account's co-signer check stops if its key moves to code
status: candidate
severity: INFORMATIONAL
justification: A co-signer key that moves to code stops recovering and has no ERC-1271 fallback; the admin can replace it first.
category: migration-notice
pattern: PQ-17
study:
as_of: 2026-12-09
block: 26590000
contract:
  address: "0x922f9a474fa2737f9b2e5e86d8c2f3df1ccd7651"
  name:
  project:
  label:
  code: bytecode
  code_url: https://etherscan.io/address/0x922f9a474fa2737f9b2e5e86d8c2f3df1ccd7651#code
  proxy_of:
  copies: 1
  family:
  upgradeable:
  admin: "0x000000000035d750d1f69a9849e8a976f25c01ef"
value:
  usd: 0
  whose: users
  basis: held
activity:
  txs_90d:
  last:
impact: liveness
action: Replace the co-signer key through the admin contract before that key's account moves to code.
evidence_level: bytecode
checks:
- id: ecrecover
  bytecode: "0x922f9a474fa2737f9b2e5e86d8c2f3df1ccd7651"
  has: 60015afa
  says: the code calls the ecrecover precompile once, in a recovery helper
  for: [what, evidence-1]
- id: eip712-domain
  bytecode: "0x922f9a474fa2737f9b2e5e86d8c2f3df1ccd7651"
  has: 8b73c3c69bb8fe3d512ecc4cf759cc79239f7b179b0ffacaa9a75d522b39400f
  says: the code embeds the EIP-712 domain type hash, the digest its relayed entry has the main key sign; it is not a P-256 constant
  for: [notes]
- id: quot-entry
  bytecode: "0x922f9a474fa2737f9b2e5e86d8c2f3df1ccd7651"
  has: 6351554f548b146105e257
  says: a call with selector 0x51554f54 branches to the block that builds the EIP-712 digest
  for: [notes]
- id: quot-check
  bytecode: "0x922f9a474fa2737f9b2e5e86d8c2f3df1ccd7651"
  has: 9061091a56
  says: that digest goes to the same two-step checker (ecrecover, then ERC-1271 when the key has code) as the main key's signature
  for: [notes]
- id: cosign-digest
  bytecode: "0x922f9a474fa2737f9b2e5e86d8c2f3df1ccd7651"
  has: 601960f81b5f523060601b60025246
  says: an optional co-signature on an action hashes 0x19 0x00, the account's address and the chain id (EIP-191 version 0)
  for: [notes]
- id: admin-gate
  bytecode: "0x922f9a474fa2737f9b2e5e86d8c2f3df1ccd7651"
  has: 7f000000000000000000000000000000000035d750d1f69a9849e8a976f25c01ef331461076b57
  says: the code compares the caller with a hard-coded address and sends that caller to its settings block
  for: [admin, evidence-2]
- id: admin-code
  code: "0x000000000035d750d1f69a9849e8a976f25c01ef"
  is: contract
  says: the hard-coded admin is a contract
  for: [admin]
- id: admin-impl
  storage: "0x000000000035d750d1f69a9849e8a976f25c01ef"
  slot: "0x360894a13ba1a3210667c828492db98dca3e2076cc3735a920a3ca505d382bbc"
  is: "0x000000000000000000000000e8d3160d0254c9c7cb39780d8dae17aed4f49814"
  says: the admin contract is an EIP-1967 proxy of 0xe8d3160d…
  for: [notes]
- id: erc1271
  bytecode: "0x922f9a474fa2737f9b2e5e86d8c2f3df1ccd7651"
  has: 1626ba7e
  says: the account answers ERC-1271
  for: [what]
- id: slot1
  storage: "0x922f9a474fa2737f9b2e5e86d8c2f3df1ccd7651"
  slot: "0x01"
  is: "0x000000000000000000000000a0017f68386d8d8d598022b6bfb5b26147391ab1"
  says: slot 1 holds the main key at the block, with its flag bits clear
  for: [what, notes]
- id: slot2
  storage: "0x922f9a474fa2737f9b2e5e86d8c2f3df1ccd7651"
  slot: "0x02"
  is: "0x0"
  says: slot 2, the only caller the ERC-1271 check answers, is empty at the block
  for: [evidence-2]
- id: slot3
  storage: "0x922f9a474fa2737f9b2e5e86d8c2f3df1ccd7651"
  slot: "0x03"
  is: "0x0000000000000000000000008c1fd9d392b9ac879795fa4f4a16a615075597dd"
  says: slot 3 holds the co-signer key at the block
  for: [what, evidence-1]
- id: cosigner-code
  code: "0x8c1fd9d392b9ac879795fa4f4a16a615075597dd"
  is: empty
  says: the co-signer key's account has no code today, so it still signs
  for: [justification]
- id: key-code
  code: "0xa0017f68386d8d8d598022b6bfb5b26147391ab1"
  is: empty
  says: the main key's account has no code today
  for: [notes]
- id: two-sigs
  call: "0x922f9a474fa2737f9b2e5e86d8c2f3df1ccd7651"
  data: "0x1626ba7e111111111111111111111111111111111111111111111111111111111111111100000000000000000000000000000000000000000000000000000000000000400000000000000000000000000000000000000000000000000000000000000082e7c93726a865578504442b1a6827f676e0ed74bdff2be3960d1e253bbcfc44626aa772b878bc912bdbb33a0014ec507c4b3896ea85aa914b74dee9b7ac3e56da1c144d2c0dfa2d656b9f6736754f15f806b19484bf79e1137610484e3255f5c727642d4e9ee513301ff0f7ab76dadd6bb85dfdda9972dda8c9c92d6b3c890e7ac61c000000000000000000000000000000000000000000000000000000000000"
  from: "0x1234567890123456789012345678901234567890"
  is: "0x1626ba7e00000000000000000000000000000000000000000000000000000000"
  override:
    '0x922f9a474fa2737f9b2e5e86d8c2f3df1ccd7651':
      stateDiff:
        '0x0000000000000000000000000000000000000000000000000000000000000001': '0x0000000000000000000000002b5ad5c4795c026514f8317c7a215e218dccd6cf'
        '0x0000000000000000000000000000000000000000000000000000000000000002': '0x0000000000000000000000001234567890123456789012345678901234567890'
        '0x0000000000000000000000000000000000000000000000000000000000000003': '0x0000000000000000000000007e5f4552091a69125d5dfcb7b8c2659029395bdf'
  says: with slot 1, 2 and 3 set to keys we hold and the call from slot 2, a slot-3 signature then a slot-1 signature over the hash pass
  for: [what, evidence-1, notes]
- id: order
  call: "0x922f9a474fa2737f9b2e5e86d8c2f3df1ccd7651"
  data: "0x1626ba7e111111111111111111111111111111111111111111111111111111111111111100000000000000000000000000000000000000000000000000000000000000400000000000000000000000000000000000000000000000000000000000000082144d2c0dfa2d656b9f6736754f15f806b19484bf79e1137610484e3255f5c727642d4e9ee513301ff0f7ab76dadd6bb85dfdda9972dda8c9c92d6b3c890e7ac61ce7c93726a865578504442b1a6827f676e0ed74bdff2be3960d1e253bbcfc44626aa772b878bc912bdbb33a0014ec507c4b3896ea85aa914b74dee9b7ac3e56da1c000000000000000000000000000000000000000000000000000000000000"
  from: "0x1234567890123456789012345678901234567890"
  is: "0xffffffff00000000000000000000000000000000000000000000000000000000"
  override:
    '0x922f9a474fa2737f9b2e5e86d8c2f3df1ccd7651':
      stateDiff:
        '0x0000000000000000000000000000000000000000000000000000000000000001': '0x0000000000000000000000002b5ad5c4795c026514f8317c7a215e218dccd6cf'
        '0x0000000000000000000000000000000000000000000000000000000000000002': '0x0000000000000000000000001234567890123456789012345678901234567890'
        '0x0000000000000000000000000000000000000000000000000000000000000003': '0x0000000000000000000000007e5f4552091a69125d5dfcb7b8c2659029395bdf'
  says: the same two signatures in the other order fail, so the first 65 bytes are checked against slot 3 and the rest against slot 1
  for: [what, evidence-1, notes]
- id: main-1271
  call: "0x922f9a474fa2737f9b2e5e86d8c2f3df1ccd7651"
  data: "0x1626ba7e111111111111111111111111111111111111111111111111111111111111111100000000000000000000000000000000000000000000000000000000000000400000000000000000000000000000000000000000000000000000000000000082e7c93726a865578504442b1a6827f676e0ed74bdff2be3960d1e253bbcfc44626aa772b878bc912bdbb33a0014ec507c4b3896ea85aa914b74dee9b7ac3e56da1ce7c93726a865578504442b1a6827f676e0ed74bdff2be3960d1e253bbcfc44626aa772b878bc912bdbb33a0014ec507c4b3896ea85aa914b74dee9b7ac3e56da1c000000000000000000000000000000000000000000000000000000000000"
  from: "0x1234567890123456789012345678901234567890"
  is: "0x1626ba7e00000000000000000000000000000000000000000000000000000000"
  override:
    '0x922f9a474fa2737f9b2e5e86d8c2f3df1ccd7651':
      stateDiff:
        '0x0000000000000000000000000000000000000000000000000000000000000001': '0x00000000000000000000000000000000000000000000000000000000000c0de1'
        '0x0000000000000000000000000000000000000000000000000000000000000002': '0x0000000000000000000000001234567890123456789012345678901234567890'
        '0x0000000000000000000000000000000000000000000000000000000000000003': '0x0000000000000000000000007e5f4552091a69125d5dfcb7b8c2659029395bdf'
    '0x00000000000000000000000000000000000c0de1':
      code: '0x631626ba7e60e01b5f5260205ff3'
  says: when the slot-1 key has code that answers ERC-1271, a wrong second signature still passes through that fallback
  for: [what, evidence-1, notes]
- id: main-no-code
  call: "0x922f9a474fa2737f9b2e5e86d8c2f3df1ccd7651"
  data: "0x1626ba7e111111111111111111111111111111111111111111111111111111111111111100000000000000000000000000000000000000000000000000000000000000400000000000000000000000000000000000000000000000000000000000000082e7c93726a865578504442b1a6827f676e0ed74bdff2be3960d1e253bbcfc44626aa772b878bc912bdbb33a0014ec507c4b3896ea85aa914b74dee9b7ac3e56da1ce7c93726a865578504442b1a6827f676e0ed74bdff2be3960d1e253bbcfc44626aa772b878bc912bdbb33a0014ec507c4b3896ea85aa914b74dee9b7ac3e56da1c000000000000000000000000000000000000000000000000000000000000"
  from: "0x1234567890123456789012345678901234567890"
  is: "0xffffffff00000000000000000000000000000000000000000000000000000000"
  override:
    '0x922f9a474fa2737f9b2e5e86d8c2f3df1ccd7651':
      stateDiff:
        '0x0000000000000000000000000000000000000000000000000000000000000001': '0x00000000000000000000000000000000000000000000000000000000000c0de1'
        '0x0000000000000000000000000000000000000000000000000000000000000002': '0x0000000000000000000000001234567890123456789012345678901234567890'
        '0x0000000000000000000000000000000000000000000000000000000000000003': '0x0000000000000000000000007e5f4552091a69125d5dfcb7b8c2659029395bdf'
  says: the same call fails when that slot-1 address has no code, so the pass above came from its ERC-1271 answer
  for: [notes]
- id: cosigner-no-1271
  call: "0x922f9a474fa2737f9b2e5e86d8c2f3df1ccd7651"
  data: "0x1626ba7e111111111111111111111111111111111111111111111111111111111111111100000000000000000000000000000000000000000000000000000000000000400000000000000000000000000000000000000000000000000000000000000082144d2c0dfa2d656b9f6736754f15f806b19484bf79e1137610484e3255f5c727642d4e9ee513301ff0f7ab76dadd6bb85dfdda9972dda8c9c92d6b3c890e7ac61c144d2c0dfa2d656b9f6736754f15f806b19484bf79e1137610484e3255f5c727642d4e9ee513301ff0f7ab76dadd6bb85dfdda9972dda8c9c92d6b3c890e7ac61c000000000000000000000000000000000000000000000000000000000000"
  from: "0x1234567890123456789012345678901234567890"
  is: "0xffffffff00000000000000000000000000000000000000000000000000000000"
  override:
    '0x922f9a474fa2737f9b2e5e86d8c2f3df1ccd7651':
      stateDiff:
        '0x0000000000000000000000000000000000000000000000000000000000000001': '0x0000000000000000000000002b5ad5c4795c026514f8317c7a215e218dccd6cf'
        '0x0000000000000000000000000000000000000000000000000000000000000002': '0x0000000000000000000000001234567890123456789012345678901234567890'
        '0x0000000000000000000000000000000000000000000000000000000000000003': '0x00000000000000000000000000000000000000000000000000000000000c0de1'
    '0x00000000000000000000000000000000000c0de1':
      code: '0x631626ba7e60e01b5f5260205ff3'
  says: when the slot-3 key has code that answers ERC-1271, the check still fails, so the co-signer has no fallback
  for: [what, evidence-1, justification]
- id: slot2-gate
  call: "0x922f9a474fa2737f9b2e5e86d8c2f3df1ccd7651"
  data: "0x1626ba7e111111111111111111111111111111111111111111111111111111111111111100000000000000000000000000000000000000000000000000000000000000400000000000000000000000000000000000000000000000000000000000000082e7c93726a865578504442b1a6827f676e0ed74bdff2be3960d1e253bbcfc44626aa772b878bc912bdbb33a0014ec507c4b3896ea85aa914b74dee9b7ac3e56da1c144d2c0dfa2d656b9f6736754f15f806b19484bf79e1137610484e3255f5c727642d4e9ee513301ff0f7ab76dadd6bb85dfdda9972dda8c9c92d6b3c890e7ac61c000000000000000000000000000000000000000000000000000000000000"
  from: "0x1234567890123456789012345678901234567890"
  is: "0xffffffff00000000000000000000000000000000000000000000000000000000"
  override:
    '0x922f9a474fa2737f9b2e5e86d8c2f3df1ccd7651':
      stateDiff:
        '0x0000000000000000000000000000000000000000000000000000000000000001': '0x0000000000000000000000002b5ad5c4795c026514f8317c7a215e218dccd6cf'
        '0x0000000000000000000000000000000000000000000000000000000000000003': '0x0000000000000000000000007e5f4552091a69125d5dfcb7b8c2659029395bdf'
  says: with slot 2 left as it is at the block (empty), the valid pair of signatures is refused
  for: [evidence-2, notes]
- id: set-cosigner
  call: "0x922f9a474fa2737f9b2e5e86d8c2f3df1ccd7651"
  data: "0x06000000000000000000000000abababababababababababababababababababab"
  from: "0x000000000035d750d1f69a9849e8a976f25c01ef"
  is: "0x"
  says: the hard-coded admin contract can write a new co-signer (operation 6)
  for: [evidence-2, action, admin]
- id: set-caller
  call: "0x922f9a474fa2737f9b2e5e86d8c2f3df1ccd7651"
  data: "0x05000000000000000000000000abababababababababababababababababababab"
  from: "0x000000000035d750d1f69a9849e8a976f25c01ef"
  is: "0x"
  says: the hard-coded admin contract can set the caller in slot 2 (operation 5)
  for: [evidence-2, notes]
- id: set-cosigner-other
  call: "0x922f9a474fa2737f9b2e5e86d8c2f3df1ccd7651"
  data: "0x06000000000000000000000000abababababababababababababababababababab"
  from: "0x1234567890123456789012345678901234567890"
  reverts: true
  says: the same write from any other caller reverts
  for: [admin]
- id: set-cosigner-main
  call: "0x922f9a474fa2737f9b2e5e86d8c2f3df1ccd7651"
  data: "0x06000000000000000000000000a0017f68386d8d8d598022b6bfb5b26147391ab1"
  from: "0x000000000035d750d1f69a9849e8a976f25c01ef"
  reverts: true
  says: the admin cannot make the main key the co-signer
  for: [notes]
- id: sweep
  ref: https://github.com/ethereum/pq-chain-analysis/blob/c195e945cb142b34eb671c9b87dadddad77c5ff3/review/sweeps/post-snapshot-rows.tsv#L15
  says: the post-snapshot bytecode sweep found this account comparing an ecrecover result with a stored address
  for: [what]
- id: eip
  ref: https://github.com/ethereum/EIPs/blob/8194528a2ee9a4893a398a5871c470ab0ac3b09a/EIPS/eip-8151.md
  says: ecrecover returns nothing for an account with real code; an EIP-7702 delegation still recovers
  for: [what, justification]
- id: admin-owner
  call: "0x000000000035d750d1f69a9849e8a976f25c01ef"
  fn: owner()(address)
  is: "0x7b97c2cfd814f03af3da7d793ad9aafd3dea1b47"
  says: "the admin proxy (PropAMMEthereumFront) is owned by a verified TimelockController"
  for: [notes]
- id: admin-timelock-delay
  call: "0x7b97c2cfd814f03af3da7d793ad9aafd3dea1b47"
  fn: getMinDelay()(uint256)
  is: "86400"
  says: "the owner TimelockController enforces a 24-hour (86,400 s) delay"
  for: [notes]
sources:
- who: "skylenet:T-01a25f62-501b-7426-8751-299c03618695 (Claude)"
  date: 2026-12-10
  by: ai-assisted
  verdict: reported
reviews:
- who: "siriusthemaster:reader-4589, Grok"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: Verified on-chain at block 26590000: co-signer slot 3 uses ECDSA without ERC-1271 fallback; admin proxy (PropAMMEthereumFront) is owned by TimelockController 0x7b97c2cf (86400s delay); kept candidate on bit 204."
  claims: "1688a9ee5a689c53f38b54359d082536ce455da48b5c48d58d1936b621075b18"
related: []
---

## What happens

This hand-written account answers ERC-1271 only for one stored caller, and needs two signatures: an ECDSA one from a
stored co-signer key, then one from its main key, which may also answer through ERC-1271. If the co-signer's account
takes real code, its signature stops recovering.

## Evidence

- The [code](https://etherscan.io/address/0x922f9a474fa2737f9b2e5e86d8c2f3df1ccd7651#code) checks the first 65 bytes
  with ecrecover against the co-signer 0x8c1fd9d3… in slot 3, with no ERC-1271 fallback; the main key in slot 1 has one.
- The caller slot is empty at block 26,590,000; a hard-coded admin contract can set it and replace the co-signer.
  ([the account](https://etherscan.io/address/0x922f9a474fa2737f9b2e5e86d8c2f3df1ccd7651))

## Reviewer notes

### Mechanism

Hand-written runtime. A caller equal to the hard-coded contract 0x000000000035d750… reaches a settings block: 33-byte
calls whose first byte picks an operation; 5 writes slot 2 (the ERC-1271 caller), 6 writes slot 3 (the co-signer, never
the main key), 2 and 3 change slot 1's flag and counter bits. isValidSignature answers 0x1626ba7e only when the caller is
slot 2, slot 1's bit 224 is clear and slots 1 and 3 are set: the first 65 bytes must recover to slot 3 (ecrecover only),
the rest must match slot 1 through the two-step checker (ecrecover when 65 bytes, else or on mismatch ERC-1271 on slot
1 when it has code). Actions run when the caller is the slot-1 key, or by anyone under selector 0x51554f54 with an
EIP-712 signature (name, version "1", chain id, this address) checked by the same two-step checker against slot 1. A
flag bit in an action asks for a slot-3 co-signature over an EIP-191 version-0 digest and marks the stored record.

### Checks

- Simulated isValidSignature with storage overrides and keys we hold: slot-3 then slot-1 order passes, the reverse
  fails; a slot-1 address with ERC-1271 code passes a wrong second signature; a slot-3 address with the same code fails.
- The block's empty slot 2 refuses a valid pair. Operations 5 and 6 succeed from the hard-coded admin; 6 from anyone
  else reverts, and 6 with the main key reverts.
- The earlier P-256 reading was wrong: 0xc3c69bb8… is part of the EIP-712 domain type hash; no P-256 path exists.
- Which stored key the 0x51554f54 entry checks was read by following the stack from pc 0x12a to pc 0x6b5 (slot 1).
- Both keys have no code at the block. Not verified on Sourcify or Etherscan. Value $0 (scaffold).

- No verified source on Sourcify, Etherscan or Routescan (2026-12-26; stays bytecode).
- Admin proxy 0x000000000035d750... (PropAMMEthereumFront) is owned by verified TimelockController 0x7b97c2cf... (86,400 s delay).

### History

- 2026-12-10: scaffolded by tools/new_finding.py at block 26590000.
- 2026-12-10: judged from bytecode (task #536, rows 401 to 500).
- 2026-12-11: second reading from source and bytecode (task #1637).
- 2026-12-12: stored keys settled by simulated calls (slot 3 ECDSA only, slot 1 with ERC-1271 fallback); P-256 claim
  withdrawn; card refocused on the co-signer (task #1637).
- 2026-12-14: the main key's ECDSA-then-ERC-1271 check is not affected under the #1030 ruling; the co-signer's
  ECDSA-only check, which only a 65-byte signature passes, keeps the notice (task #1637).

- 2026-12-26: #4589: no verified source (stays bytecode); admin owner resolved (TimelockController 0x7b97c2cf..., 86,400 s delay); kept candidate on bit 204.

### Questions

- What a co-signed record unlocks later (its bit 204) is not resolved.
