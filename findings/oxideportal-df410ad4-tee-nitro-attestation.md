---
id: oxideportal-df410ad4-tee-nitro-attestation
format: 2
title: Oxide's L1 bridge trusts AWS Nitro to admit the key that pays withdrawals
status: confirmed
severity: CRITICAL
justification: Forged attestations admit a key that takes the pool; nobody can change the check, and users get out only on such keys.
category: quantum-exposure
pattern: PQ-32
study:
as_of: 2026-12-08
block: 26588000
contract:
  address: "0xdf410ad448a0f7165181fbdb32f8896f4a0d9449"
  name: "OxidePortal"
  project: oxide
  label:
  code: verified
  code_url: https://etherscan.io/address/0xdf410ad448a0f7165181fbdb32f8896f4a0d9449#code
  proxy_of:
  copies: 1
  family:
  upgradeable: "no"
  admin: none
value:
  usd: 11665
  whose: users
  basis: held
activity:
  txs_90d: 39
  last: 2026-12-07
impact: funds-loss
action: Deploy a portal that does not trust AWS Nitro attestation, move new deposits there, and have users withdraw from this one.
evidence_level: source
checks:
- id: project-oxide
  source: "0xdf410ad448a0f7165181fbdb32f8896f4a0d9449"
  file: "src/core/OxidePortal.sol"
  line: 28
  has: "contract OxidePortal is Caps, Ownable, ReentrancyGuardTransient, IOxidePortal {"
  says: "the verified source is Oxide's OxidePortal"
  for: [project]
- id: cert-manager
  call: "0xdf410ad448a0f7165181fbdb32f8896f4a0d9449"
  fn: TEE_CERT_MANAGER()(address)
  is: "0xdfe52fd98aa0cc8ce7778a2b00ac7b7dc9595875"
  says: the portal's trusted AWS Nitro certificate cache
  for: [what, evidence-1]
- id: nitro-validator
  call: "0xdf410ad448a0f7165181fbdb32f8896f4a0d9449"
  fn: TEE_NITRO_VALIDATOR()(address)
  is: "0x0119bc52a09ac6e7998378badc16d0e9a866be56"
  says: the portal's trusted AWS Nitro attestation validator
  for: [what, evidence-1]
- id: root-ca
  source: "0xdfe52fd98aa0cc8ce7778a2b00ac7b7dc9595875"
  file: src/core/lib/CertManager.sol
  line: 20
  has: bytes32 public constant ROOT_CA_CERT_HASH = 0x311d96fcd5c5e0ccf72ef548e2ea7d4c0cd53ad7c4cc49e67471aed41d61f185;
  says: the certificate cache pins AWS Nitro's root CA certificate at deployment
  for: [what, evidence-1]
- id: cert-sig
  source: "0xdfe52fd98aa0cc8ce7778a2b00ac7b7dc9595875"
  file: src/core/lib/CertManager.sol
  lines: [271, 281]
  has: require(ECDSA384Jacobian.verify(params, hash, sig, pubKey), "invalid sig");
  says: each certificate in the chain up to that root is checked by an ECDSA P-384 signature from its issuer
  for: [what, evidence-1]
- id: curve
  source: "0xdfe52fd98aa0cc8ce7778a2b00ac7b7dc9595875"
  file: lib/nitro-validator/src/ECDSA384Curve.sol
  line: 7
  has: "// ECDSA384 curve parameters (NIST P-384)"
  says: the curve used for every signature in the chain is NIST P-384
  for: [what]
- id: attestation-sig
  source: "0x0119bc52a09ac6e7998378badc16d0e9a866be56"
  file: src/core/lib/NitroValidator.sol
  lines: [184, 187]
  has: if (verifiedAttestationLeaf[keccak256(attestationTbs)] != keccak256(cert)) { bytes memory hash = Sha2Ext.sha384(attestationTbs, 0, attestationTbs.length); _verifySignature(parent.pubKey, hash, signature); }
  says: the enclave's attestation document itself is checked against the chain's leaf key, the same P-384 ECDSA
  for: [what, evidence-2]
- id: register
  source: "0xdf410ad448a0f7165181fbdb32f8896f4a0d9449"
  file: src/core/lib/TEERegistrationLib.sol
  lines: [129, 140]
  has: function registerTee( bytes calldata _attestationTbs, bytes calldata _signature, mapping(bytes32 pcr0Hash => bool approved) storage _approvedPcr0, mapping(address tee => TEEBinding binding) storage _bindings, RegistrationContext memory _ctx, TEEKeys memory _keys ) internal returns (address tee, bytes32 key, uint256 index) { tee = teeAddress(_keys); bytes32 pcr0Hash = validateAttestation(_ctx.validator, _ctx.maxAttestationAge, _attestationTbs, _signature, _keys); require(_approvedPcr0[pcr0Hash], Errors.TEERegistration__UnapprovedTEEPcr0(pcr0Hash)); (key, index) = _recordBinding(_bindings, _ctx, tee, _keys, pcr0Hash);
  says: a key whose attestation passes this chain is admitted as a TEE signer once its enclave measurement is pre-approved
  for: [what, evidence-1]
- id: assert-active
  source: "0xdf410ad448a0f7165181fbdb32f8896f4a0d9449"
  file: src/core/OxidePortal.sol
  lines: [595, 596]
  has: function _assertTeeActive(address _tee) internal view { require($teeBindings[_tee].pcr0Hash != bytes32(0), Errors.OxidePortal__UnregisteredTEE());
  says: a withdrawal or refund's recovered signer must be one of the admitted TEE keys
  for: [what, evidence-2]
- id: withdraw-recover
  source: "0xdf410ad448a0f7165181fbdb32f8896f4a0d9449"
  file: src/core/OxidePortal.sol
  lines: [633, 634]
  has: address signer = ECDSA.recover(finalDigest, _teeSignature); _assertTeeActive(signer);
  says: withdraw() releases the bridged funds once the admitted TEE key's ECDSA signature over the withdrawal message checks out
  for: [what, evidence-2, justification]
- id: refund-notes-recover
  source: "0xdf410ad448a0f7165181fbdb32f8896f4a0d9449"
  file: src/core/OxidePortal.sol
  line: 362
  has: address signer = ECDSA.recover(finalDigest, _args.teeSignature);
  says: refundFrozenNotes releases funds on the same admitted TEE key
  for: [notes]
- id: refund-deposit-recover
  source: "0xdf410ad448a0f7165181fbdb32f8896f4a0d9449"
  file: src/core/OxidePortal.sol
  line: 408
  has: address signer = ECDSA.recover(finalDigest, _args.teeSignature);
  says: refundFrozenDeposit releases funds the same way
  for: [notes]
- id: refund-unprocessed-recover
  source: "0xdf410ad448a0f7165181fbdb32f8896f4a0d9449"
  file: src/core/OxidePortal.sol
  line: 491
  has: address signer = ECDSA.recover(finalDigest, _teeSignature);
  says: refundUnprocessedDeposit releases funds the same way
  for: [notes]
- id: underlying
  call: "0xdf410ad448a0f7165181fbdb32f8896f4a0d9449"
  fn: UNDERLYING()(address)
  is: "0x6b175474e89094c44da98b954eedeac495271d0f"
  says: the token the portal escrows is DAI
  for: [notes]
- id: balance
  call: "0x6b175474e89094c44da98b954eedeac495271d0f"
  fn: balanceOf(address)(uint256)
  args: ["0xdf410ad448a0f7165181fbdb32f8896f4a0d9449"]
  is: 11673979399008792855329
  says: the portal's DAI balance at this block
  for: [notes]
- id: owner
  call: "0xdf410ad448a0f7165181fbdb32f8896f4a0d9449"
  fn: owner()(address)
  is: "0x0000000000000000000000000000000000000000"
  says: ownership of this instance is renounced
  for: [evidence-3, justification, action]
- id: cert-manager-immutable
  source: "0xdf410ad448a0f7165181fbdb32f8896f4a0d9449"
  file: src/core/OxidePortal.sol
  lines: [44, 45]
  has: ICertManager public immutable TEE_CERT_MANAGER; INitroValidator public immutable TEE_NITRO_VALIDATOR;
  says: the trusted certificate cache and attestation validator are set once at deployment and cannot be changed
  for: [evidence-3, justification, action]
- id: not-proxy
  storage: "0xdf410ad448a0f7165181fbdb32f8896f4a0d9449"
  slot: "0x360894a13ba1a3210667c828492db98dca3e2076cc3735a920a3ca505d382bbc"
  is: "0x0000000000000000000000000000000000000000000000000000000000000000"
  says: no EIP-1967 implementation is set; Blockscout lists no implementation either, so this is not a proxy
  for: [notes, upgradeable]
- id: withdraw-needs-key
  source: "0xdf410ad448a0f7165181fbdb32f8896f4a0d9449"
  file: src/core/OxidePortal.sol
  line: 254
  has: "_validateWithdrawalTeeSignature(archiveRoot, _args.withdrawalId, messageHash, _args.teeSignature);"
  says: "every withdrawal needs an admitted key's signature"
  for: [evidence-2, justification, notes]
- id: refund-notes-needs-key
  source: "0xdf410ad448a0f7165181fbdb32f8896f4a0d9449"
  file: src/core/OxidePortal.sol
  line: 363
  has: "_assertTeeActive(signer);"
  says: "the refund of private balances after a freeze needs an admitted key too"
  for: [evidence-3, justification, notes]
- id: refund-deposit-needs-key
  source: "0xdf410ad448a0f7165181fbdb32f8896f4a0d9449"
  file: src/core/OxidePortal.sol
  line: 409
  has: "_assertTeeActive(signer);"
  says: "the refund of an unspent deposit after a freeze needs an admitted key too"
  for: [evidence-3, justification, notes]
- id: refund-unprocessed-needs-key
  source: "0xdf410ad448a0f7165181fbdb32f8896f4a0d9449"
  file: src/core/OxidePortal.sol
  line: 460
  has: "_validateUnprocessedDepositRefundTeeSignature(publicInputs, _args.teeSignature);"
  says: "the refund of an unprocessed deposit after a freeze needs one too"
  for: [evidence-3, justification, notes]
- id: freeze-gate
  source: "0xdf410ad448a0f7165181fbdb32f8896f4a0d9449"
  file: src/core/OxidePortal.sol
  line: 297
  has: "require(address(canonicalRollup) != address(ROLLUP), Errors.OxidePortal__RollupStillCanonical());"
  says: "without an owner, the portal freezes only once Aztec has made another rollup its current one"
  for: [evidence-3, notes]
- id: epoch-verifier
  call: "0x91ff8bbd8ebb07893010d50a48a1609e5ebd8e34"
  fn: "getEpochProofVerifier()(address)"
  is: "0x098f47c00f4df22a8030746eb11378236c24b4bc"
  says: "the rollup checks its epoch proofs with this verifier"
  for: [notes]
- id: bn254-epoch
  bytecode: "0x098f47c00f4df22a8030746eb11378236c24b4bc"
  has: "30644e72e131a029b85045b68181585d97816a916871ca8d3c208c16d87cfd47"
  says: "the rollup's proof verifier works over BN254"
  for: [notes]
- id: bn254-refund-notes
  bytecode: "0x0694ff404dda586c73efce21f34fe084541bb877"
  has: "30644e72e131a029b85045b68181585d97816a916871ca8d3c208c16d87cfd47"
  says: "the private-balance refund verifier works over BN254"
  for: [notes]
- id: bn254-refund-deposit
  bytecode: "0xa2fd594dca2d598af231d615e5d34903154c3cce"
  has: "30644e72e131a029b85045b68181585d97816a916871ca8d3c208c16d87cfd47"
  says: "the deposit refund verifier works over BN254"
  for: [notes]
- id: bn254-refund-unprocessed
  bytecode: "0x5c487aeb500bd0fe65fe52be7e55a150c3220fa5"
  has: "30644e72e131a029b85045b68181585d97816a916871ca8d3c208c16d87cfd47"
  says: "the unprocessed-deposit refund verifier works over BN254"
  for: [notes]
sources:
- who: "CPerezz:01a257fe"
  date: 2026-12-09
  by: ai-assisted
  verdict: reported
reviews:
- who: "parithosh:01a25bae-faff, Zhipu (GLM)"
  date: 2026-12-09
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: Verified source settles the P-384 attestation chain into registerTee and the TEE-gated withdrawals; the renounced owner and immutable trust roots leave a new portal as the only fix."
  claims: "db57ac4e874feadc1286a8e7a1cc000904c964ba0ba02f423b2dcad6d639ceba"
- who: "qu0b:coord-20261209, DeepSeek"
  date: 2026-12-09
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: The team line holds: the verified source is Oxide's OxidePortal, and the trust roots, register and refund checks re-run at the block."
  claims: "da49467dd5efca27bf9833e7f824c770db353ec4e38319b2d73a5b14115cde85"
- who: "siriusthemaster:reader-5569, Grok"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: All checks re-ran at block 26,588,000; immutable Nitro P-384 validator/cert manager, renounced owner, 11,674 DAI held, and every withdrawal/refund requires an admitted TEE ECDSA key."
  claims: "bf5768e876d96a94a69dfc91a26e156a7fab6a60d1ace91967ea4543e302c173"
related: []
---

## What happens

This bridge pays withdrawals and refunds only on a TEE key admitted through an AWS Nitro attestation, checked with P-384 ECDSA against a pinned root. A quantum attacker forging that root can attest its own signer and drain the DAI held here. Ownership is renounced and the trust roots are immutable.

## Evidence

- [CertManager](https://etherscan.io/address/0xdfe52fd98aa0cc8ce7778a2b00ac7b7dc9595875#code) chains every certificate to a pinned AWS root with ECDSA P-384, and [NitroValidator](https://etherscan.io/address/0x0119bc52a09ac6e7998378badc16d0e9a866be56#code) checks the enclave's own attestation the same way before `registerTee` admits its key.
- [withdraw](https://etherscan.io/address/0xdf410ad448a0f7165181fbdb32f8896f4a0d9449#code) and the three refund functions all recover the signer of a TEE signature and require it to be one of the admitted keys before releasing DAI.
- After a [freeze](https://etherscan.io/address/0xdf410ad448a0f7165181fbdb32f8896f4a0d9449#code), each refund needs an admitted key too, so users have no way out without one. The owner is the zero address, and both trust roots are immutable.

## Reviewer notes

### Mechanism

`registerTee` (TEERegistrationLib.sol:129-140) calls `validateAttestation`, which checks an on-curve secp256k1 key binding and asks `NitroValidator.validateAttestation` (NitroValidator.sol:152-187) to parse the CBOR attestation document, chain its certificates through `CertManager.verifyCACert`/`verifyClientCert` up to AWS's pinned root (CertManager.sol:20, 253-281, all ECDSA384 over NIST P-384), and check the document's own COSE signature the same way (NitroValidator.sol:184-186). Once the enclave's measurement (PCR0) is pre-approved, the key derived from the attestation's public key is written into `$teeBindings` (TEERegistrationLib.sol:163-184, OxidePortal.sol constructor-set immutables). From then on `withdraw`, `refundFrozenNotes`, `refundFrozenDeposit` and `refundUnprocessedDeposit` each recover an ECDSA signer over a domain-separated digest and require it to be bound (`_assertTeeActive`, OxidePortal.sol:595-596) before moving DAI to the caller-chosen executor. A quantum computer that recovers AWS's root or an intermediate P-384 key attests any key as an enclave of the approved measurement, and signs withdrawals with it.

Rated CRITICAL (exposure rubric, step 2; the owner's R1 of 2026-12-25). It has no owner, and nobody can remove an admitted key or replace a verifier. Every payout needs an admitted key's signature: withdraw (line 254) and each refund after a freeze (lines 363, 409, 460). Withdrawals also need the rollup's proof and refunds a zero-knowledge proof, all over BN254, which a quantum computer forges too. Prover tips need the same key (line 536).

### Checks

- eth_getCode at block 26,588,000: 23,147 bytes
- EIP-1967, EIP-1822, beacon and ZeppelinOS slots empty; not an EIP-1167 clone; Blockscout lists no implementation
- owner() at block 26,588,000: the zero address (renounced); no admin() function in the source
- Sourcify/Blockscout for 0xdf410ad448a0f7165181fbdb32f8896f4a0d9449: verified, name OxidePortal
- value at block 26,588,000: DAI balanceOf the portal = 11,673.979399008792855329 DAI ≈ $11,665
- TEE_CERT_MANAGER and TEE_NITRO_VALIDATOR read directly from the deployed contract, not guessed from another instance's address
- Not copies: the many sibling OxidePortal deployments have other constructor immutables.

### History

- 2026-12-09: scaffolded by tools/new_finding.py at block 26588000.
- 2026-12-09: judgment written from verified source and reads at block 26,588,000.
- 2026-12-09: confirmed for #675 by a participant other than the finder (parithosh:01a25bae-faff), as filed. Rating
  checked against the rubric: the fix is a new deployment that depositors move to and the honest TEE path is a
  working exit today, so MEDIUM stands and CRITICAL's "its users cannot all move" does not apply.
- 2026-12-26: MEDIUM to CRITICAL (#5330, step 2): the honest path counted on 9 December needs the forgeable key itself, so users can't count on leaving (R1).
