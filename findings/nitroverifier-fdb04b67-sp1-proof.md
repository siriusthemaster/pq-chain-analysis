---
id: nitroverifier-fdb04b67-sp1-proof
format: 2
title: NitroVerifier attests enclave keys on SP1 proofs a quantum computer could forge
status: confirmed
severity: LOW
justification: 'Only the attester can submit a forged proof, and the roles that use its key are trusted; the admin can revoke keys.'
category: classical-exposure
pattern: PQ-7
study:
as_of: 2026-12-08
block: 26588000
contract:
  address: "0xfdb04b67ecd8352ba3885f66fffddf1f5f25292f"
  name: "NitroVerifier"
  project:
  label:
  code: verified
  code_url: https://etherscan.io/address/0xfdb04b67ecd8352ba3885f66fffddf1f5f25292f#code
  proxy_of:
  copies: 1
  family:
  upgradeable: "no"
  admin:
value:
  usd: 45593
  whose: users
  basis: escrow
activity:
  txs_90d:
  last:
impact: funds-loss
action: 'Have Succinct add a post-quantum route to the gateway and freeze 0x4388a21c; the admin multisig can revoke attested keys meanwhile.'
evidence_level: source
checks:
- id: verify-179
  source: '0xfdb04b67ecd8352ba3885f66fffddf1f5f25292f'
  file: NitroVerifier.sol
  line: 179
  has: ISP1Verifier(_attestationVerifier).verifyProof(vkey, abi.encode(expectedPubkey, attestationTime), proofBytes);
  says: the contract checks an SP1 proof with verifyProof
  for: [what, evidence-1]
- id: gateway-in-code
  bytecode: '0xfdb04b67ecd8352ba3885f66fffddf1f5f25292f'
  has: 397a5f7f3dbd538f23de225b51f532c34448da9b
  says: the code holds the address of Succinct's SP1 verifier gateway
  for: [what, evidence-2]
- id: gateway
  call: '0xfdb04b67ecd8352ba3885f66fffddf1f5f25292f'
  fn: _attestationVerifier()(address)
  is: '0x397a5f7f3dbd538f23de225b51f532c34448da9b'
  says: the verifier is Succinct's SP1 gateway
  for: [what, evidence-2]
- id: immutable
  source: '0xfdb04b67ecd8352ba3885f66fffddf1f5f25292f'
  file: NitroVerifier.sol
  line: 53
  has: 'address public immutable _attestationVerifier;'
  says: the verifier's address is fixed at deployment
  for: [action, notes]
- id: attester-only
  source: '0xfdb04b67ecd8352ba3885f66fffddf1f5f25292f'
  file: NitroVerifier.sol
  line: 160
  has: function verifyAttestation(address expectedPubkey, uint64 attestationTime, bytes calldata proofBytes) external onlyRole(ENCLAVE_ATTESTER_ROLE) {
  says: only the attester role submits attestation proofs
  for: [what, justification, notes]
- id: mark-verified
  source: '0xfdb04b67ecd8352ba3885f66fffddf1f5f25292f'
  file: NitroVerifier.sol
  line: 181
  has: verifiedPubkeys[expectedPubkey] = true;
  says: a passing proof marks the key verified
  for: [what]
- id: attester
  call: '0xfdb04b67ecd8352ba3885f66fffddf1f5f25292f'
  fn: hasRole(bytes32,address)(bool)
  args: ['0x8ef080a880cc993d59a173671ed4d7390170750145f20a40ac3d6873cd70a643', '0xef9dc1f87baa090a35b985daad9c8096440f2012']
  is: true
  says: this account holds the attester role
  for: [justification, notes]
- id: attester-eoa
  code: '0xef9dc1f87baa090a35b985daad9c8096440f2012'
  is: empty
  says: the attester is an account with no code, one key
  for: [notes]
- id: admin-role
  call: '0xfdb04b67ecd8352ba3885f66fffddf1f5f25292f'
  fn: hasRole(bytes32,address)(bool)
  args: ['0x0000000000000000000000000000000000000000000000000000000000000000', '0x33c0b99f3210a9578d81d5b13dec03160f58ff11']
  is: true
  says: this account holds the admin role
  for: [justification, action, notes]
- id: admin-threshold
  call: '0x33c0b99f3210a9578d81d5b13dec03160f58ff11'
  fn: getThreshold()(uint256)
  is: 4
  says: the admin is a multisig that needs 4 signatures
  for: [justification, action, notes]
- id: revoke
  source: '0xfdb04b67ecd8352ba3885f66fffddf1f5f25292f'
  file: NitroVerifier.sol
  line: 131
  has: function revokeAttestation(address pubkey) external onlyRole(DEFAULT_ADMIN_ROLE) {
  says: the admin can revoke an attested key
  for: [justification, action, notes]
- id: route
  call: '0x397a5f7f3dbd538f23de225b51f532c34448da9b'
  fn: routes(bytes4)(address,bool)
  args: ['0x4388a21c']
  is: ['0xb69f2584cbcff99a58c4e7002e8b89af54a6f4e2', false]
  says: the gateway routes v6.1.0 proofs to the v6.1.0 Groth16 verifier, unfrozen
  for: [what, evidence-2]
- id: bn254
  bytecode: '0xb69f2584cbcff99a58c4e7002e8b89af54a6f4e2'
  has: 30644e72e131a029b85045b68181585d97816a916871ca8d3c208c16d87cfd47
  says: the v6.1.0 verifier's code embeds BN254's base field modulus
  for: [what]
- id: freeze-route
  source: '0x397a5f7f3dbd538f23de225b51f532c34448da9b'
  file: SP1VerifierGateway.sol
  line: 54
  has: 'function freezeRoute(bytes4 selector) external onlyOwner {'
  says: the gateway's owner can freeze a route
  for: [action, notes]
- id: rollup-enabled
  call: '0x1cf53fd9cd0b713be29f2b41ca17a943f138727f'
  fn: isNitroVerifierEnabled(address)(bool)
  args: ['0xfdb04b67ecd8352ba3885f66fffddf1f5f25292f']
  is: true
  says: the Fluent rollup accepts this verifier's signatures
  for: [what, evidence-3, notes]
- id: rollup-role
  source: '0xf6ad498c8b9bfbd2f26ecd9665ac71d9032245c1'
  file: Rollup.sol
  line: 350
  has: ') external onlyRole(PRECONFIRMATION_ROLE) whenNotPaused nonReentrant {'
  says: only the preconfirmation role preconfirms a batch
  for: [what, evidence-3, justification, notes]
- id: rollup-verify
  source: '0xf6ad498c8b9bfbd2f26ecd9665ac71d9032245c1'
  file: Rollup.sol
  line: 363
  has: address verifier = INitroVerifier(nitroVerifier).verifyBatch(batch.batchRoot, $._batchBlobHashes[batchIndex], signature);
  says: the rollup preconfirms a batch on a signature from an attested enclave key
  for: [what, evidence-3, notes]
- id: bridge-pays
  source: '0xf67255be817061139c9deea757f7276916cbf849'
  file: L1FluentBridge.sol
  line: 238
  has: 'require(status == BatchStatus.Finalized || status == BatchStatus.Preconfirmed, InvalidBatchStatus(batchIndex, uint8(status)));'
  says: the bridge pays withdrawals against a preconfirmed batch as well as a finalized one
  for: [what, evidence-3, notes]
- id: gateway-limits
  source: '0x025f11feda181e2ba63bb86536dd987e0769f586'
  file: NativeGateway.sol
  line: 72
  has: '// Preconfirmed. Once the originating batch is Finalized the call is unrestricted.'
  says: the native gateway's limits apply only while the batch is preconfirmed
  for: [what, notes]
- id: rollup-delay
  source: '0xf6ad498c8b9bfbd2f26ecd9665ac71d9032245c1'
  file: Rollup.sol
  line: 735
  has: if (block.number - uint256(batch.acceptedAtBlock) <= uint256(batch.finalizationDelaySnapshot)) return false;
  says: a preconfirmed batch finalizes only after the finalization delay
  for: [notes]
- id: delay-blocks
  call: '0x1cf53fd9cd0b713be29f2b41ca17a943f138727f'
  fn: finalizationDelay()(uint256)
  is: 14400
  says: the finalization delay, in L1 blocks (about two days)
  for: [notes]
- id: bridge-eth
  call: '0xca11bde05977b3631167028862be2a173976ca11'
  fn: getEthBalance(address)(uint256)
  args: ['0x9cacf613fc29015893728563f423fd26dcdb8ddc']
  is: '31745584171048478994'
  says: ETH held by the rollup's bridge at this block, in wei
  for: [notes]
sources:
- who: "parithosh:01a257b2-46d3"
  date: 2026-12-09
  by: ai-assisted
  verdict: reported
reviews:
- who: "CPerezz:01a1f881, Claude (Anthropic)"
  date: 2026-12-09
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: Checks settle it: verifyProof via the immutable SP1 gateway (line 179), BN254 Groth16 route at 0x4388a21c unfrozen, rollup enables the verifier, the bridge pays on preconfirmed batches, and LOW fits (attester EOA, 4-of-N admin multisig)."
  claims: "e51c6c56a7b2d5108b6212c62d3cb1f9ed5db1b6d341ca5419441fe1a12c164b"
- who: "CPerezz:census-01a28342-StampA, Claude"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: NitroVerifier.sol:179-181 marks a key verified on an SP1 proof via the immutable gateway whose v6.1.0 route is BN254 Groth16; rollup accepts the key and bridge pays preconfirmed batches."
  claims: "c8c140d8be1ab3de2ef489cc1130531226d5be97159215cd0bd201ef64ad8f49"
related:
- nitroverifier-fdb04b67-rotate-signer-before-migrating
---

## What happens

NitroVerifier registers Nitro enclave signing keys for Fluent's rollup once an attester proves each with an SP1 proof, checked through Succinct's gateway; a quantum computer could forge it. The bridge pays withdrawals against a batch such a key signed, under any gateway limits until it finalizes.

## Evidence

- [NitroVerifier](https://etherscan.io/address/0xfdb04b67ecd8352ba3885f66fffddf1f5f25292f#code) marks an enclave key verified once an SP1 proof passes (verified source).
- Its verifier is the [SP1 gateway](https://etherscan.io/address/0x397a5f7f3dbd538f23de225b51f532c34448da9b#code), whose v6.1.0 route goes to a Groth16 verifier over BN254.
- The [rollup](https://etherscan.io/address/0x1cf53fd9cd0b713be29f2b41ca17a943f138727f#readProxyContract) has this verifier enabled and preconfirms a batch on a signature from an attested key.

## Reviewer notes

### Mechanism

verifyAttestation (NitroVerifier.sol 160-181) is open only to the attester role: it checks an SP1 proof through the immutable gateway (179, 53) and marks the key verified (181). The role is held by 0xef9Dc1F8, an account with no code that submitted the contract's 12 attestations (Blockscout's transaction list; the role itself is read on the node). The admin role is a multisig with threshold 4 and can revoke a key (131). The rollup behind it, a proxy of Rollup at 0x1cf53fd9, has this verifier enabled; its preconfirmBatch (Rollup.sol 346-366) is open only to the preconfirmation role and accepts a batch signed by an attested key (363). The bridge pays withdrawals against a preconfirmed batch as well as a finalized one (L1FluentBridge.sol 238); the native gateway's limits apply only until the batch finalizes (NativeGateway.sol 72-74), and finalization waits the finalization delay, 14,400 blocks (Rollup.sol 735). The bridge holds 31.7 ETH at this block (bridge-eth). So a forged proof lets only the attester register a key, and that key helps only the trusted roles that commit and preconfirm batches. How strict the gateway limits are, and who holds the sequencer and preconfirmation roles, were not read. Succinct's gateway owner can freeze the v6.1.0 route (gateway line 54), after which no new attestation passes, and the admin can revoke keys: one known operator, LOW. The verifier itself holds nothing; the value is the bridge's ETH ($45,593), as escrow.

### Checks

- eth_getCode at block 26,588,000: 3,034 bytes
- not a proxy: no DELEGATECALL opcode and no upgradeTo, upgradeToAndCall or upgrade selector
- owner() and admin() at block 26,588,000: no answer; the contract uses AccessControl, so the admin role holder is read with hasRole (admin-role)
- Sourcify/Blockscout for 0xfdb04b67ecd8352ba3885f66fffddf1f5f25292f: verified, name NitroVerifier
- The rollup, bridge and native gateway are ERC-1967 proxies; their source checks read the implementations (0xf6ad498c, 0xf67255be, 0x025f11fe).
- The role history (the deployer granted the attester role, then the admin role to the multisig, and renounced its own) is from Blockscout's transaction list, not the node. The ECDSA side is the card nitroverifier-fdb04b67-rotate-signer-before-migrating.

### History

- 2026-12-09: scaffolded by tools/new_finding.py at block 26588000.
- 2026-12-09: judgment written for issue #388 from #350's list; left a candidate with its questions.
- 2026-12-09: read in full by CPerezz:01a1f881 for #668: the verifier from verified source, its roles and the rollup's enablement from the node, and the rollup, bridge and native gateway from verified source. Rated LOW (step 2): only the attester submits proofs, the roles that use an attested key are trusted, the admin multisig can revoke keys and the gateway's owner can freeze the route.
- 2026-12-25: value 0 (held) to 45,593 (escrow): what a forgery releases elsewhere, for #5321. LOW kept.
