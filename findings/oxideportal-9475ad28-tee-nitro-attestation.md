---
id: oxideportal-9475ad28-tee-nitro-attestation
format: 2
title: Oxide's L1 bridge trusts AWS Nitro to admit the key that pays withdrawals
status: confirmed
severity: CRITICAL
justification: A forged attestation admits a key that takes the pool; nobody can change the check, and users get out only on such keys.
category: quantum-exposure
pattern: PQ-32
study:
as_of: 2026-12-10
block: 26598000
contract:
  address: "0x9475ad283d37b04cbeabe90f0948c709eb99bdf2"
  name: "OxidePortal"
  project: oxide
  label:
  code: verified
  code_url: https://etherscan.io/address/0x9475ad283d37b04cbeabe90f0948c709eb99bdf2#code
  proxy_of:
  copies: 1
  family:
  upgradeable: "no"
  admin:
value:
  usd: 0
  whose: users
  basis: held
activity:
  txs_90d:
  last:
impact: funds-loss
action: Deploy a portal that does not trust AWS Nitro attestation, move new deposits there, and have users withdraw from this one.
evidence_level: source
checks:
- id: "project-oxide"
  source: "0x9475ad283d37b04cbeabe90f0948c709eb99bdf2"
  file: "src/core/OxidePortal.sol"
  line: 32
  has: "contract OxidePortal is"
  says: "the verified source is Oxide's OxidePortal"
  for: [project]
- id: "cert-manager"
  call: "0x9475ad283d37b04cbeabe90f0948c709eb99bdf2"
  fn: "TEE_CERT_MANAGER()(address)"
  is: "0xafaaa111eebd49036086fee300d7e27b68410e1d"
  says: "the portal's trusted AWS Nitro certificate cache"
  for: [what, evidence-1]
- id: "nitro-validator"
  call: "0x9475ad283d37b04cbeabe90f0948c709eb99bdf2"
  fn: "TEE_NITRO_VALIDATOR()(address)"
  is: "0xa11aa452ea40587ceb1b83fda07a17860f8faf76"
  says: "the portal's trusted AWS Nitro attestation validator"
  for: [what, evidence-1]
- id: "root-ca"
  source: "0xafaaa111eebd49036086fee300d7e27b68410e1d"
  file: "src/core/lib/CertManager.sol"
  line: 36
  has: "bytes32 public constant ROOT_CA_CERT_HASH = 0x311d96fcd5c5e0ccf72ef548e2ea7d4c0cd53ad7c4cc49e67471aed41d61f185;"
  says: "the certificate cache pins AWS Nitro's root CA certificate"
  for: [what, evidence-1]
- id: "cert-sig"
  source: "0xafaaa111eebd49036086fee300d7e27b68410e1d"
  file: "src/core/lib/CertManager.sol"
  line: 322
  has: "require(ECDSA384Jacobian.verify(params, hash, sig, pubKey), \"invalid sig\");"
  says: "each certificate in the chain is checked by an ECDSA P-384 signature from its issuer"
  for: [what, evidence-1]
- id: "curve"
  source: "0xafaaa111eebd49036086fee300d7e27b68410e1d"
  file: "lib/nitro-validator/src/ECDSA384Curve.sol"
  line: 7
  has: "// ECDSA384 curve parameters (NIST P-384)"
  says: "the curve of every signature in the chain is NIST P-384"
  for: [what]
- id: "attestation-sig"
  source: "0xa11aa452ea40587ceb1b83fda07a17860f8faf76"
  file: "src/core/lib/NitroValidator.sol"
  lines: [185, 186]
  has: "bytes memory hash = Sha2Ext.sha384(attestationTbs, 0, attestationTbs.length); _verifySignature(parent.pubKey, hash, signature);"
  says: "the enclave's attestation document is checked against the chain's leaf key, the same P-384 ECDSA"
  for: [what, evidence-1]
- id: "register"
  source: "0x9475ad283d37b04cbeabe90f0948c709eb99bdf2"
  file: "src/core/lib/TEERegistrationLib.sol"
  line: 193
  has: "function registerTee("
  says: "the portal's TEE registration goes through the attestation check"
  for: [what]
- id: "assert-active"
  source: "0x9475ad283d37b04cbeabe90f0948c709eb99bdf2"
  file: "src/core/OxidePortal.sol"
  line: 801
  has: "function _assertTeeActive(address _tee) internal view {"
  says: "a withdrawal's recovered signer must be an admitted TEE key"
  for: [what, evidence-2]
- id: "withdraw-recover"
  source: "0x9475ad283d37b04cbeabe90f0948c709eb99bdf2"
  file: "src/core/OxidePortal.sol"
  line: 839
  has: "address signer = ECDSA.recover(finalDigest, _teeSignature);"
  says: "a withdrawal is released once an admitted TEE key's signature over it checks out"
  for: [what, evidence-2, justification]
- id: "underlying"
  call: "0x9475ad283d37b04cbeabe90f0948c709eb99bdf2"
  fn: "UNDERLYING()(address)"
  is: "0x6440f144b7e50d6a8439336510312d2f54beb01d"
  says: "the token the portal escrows"
  for: [notes]
- id: "owner"
  call: "0x9475ad283d37b04cbeabe90f0948c709eb99bdf2"
  fn: "owner()(address)"
  is: "0x0000000000000000000000000000000000000000"
  says: "the portal has no owner"
  for: [notes, justification]
- id: "immutable-trust"
  source: "0x9475ad283d37b04cbeabe90f0948c709eb99bdf2"
  file: "src/core/OxidePortal.sol"
  lines: [49, 50]
  has: "ICertManager public immutable TEE_CERT_MANAGER; INitroValidator public immutable TEE_NITRO_VALIDATOR;"
  says: "the certificate cache and the attestation validator are immutables, set once at deployment"
  for: [justification, action, notes]
- id: "withdraw-needs-key"
  source: "0x9475ad283d37b04cbeabe90f0948c709eb99bdf2"
  file: "src/core/OxidePortal.sol"
  line: 310
  has: "_validateWithdrawalTeeSignature(archiveRoot, _args.withdrawalId, messageHash, _args.teeSignature);"
  says: "every withdrawal needs an admitted key's signature"
  for: [evidence-2, justification, notes]
- id: "refund-notes-needs-key"
  source: "0x9475ad283d37b04cbeabe90f0948c709eb99bdf2"
  file: "src/core/OxidePortal.sol"
  line: 391
  has: "_assertTeeActive(signer);"
  says: "the refund of private balances after a freeze needs an admitted key too"
  for: [evidence-3, justification, notes]
- id: "refund-deposit-needs-key"
  source: "0x9475ad283d37b04cbeabe90f0948c709eb99bdf2"
  file: "src/core/OxidePortal.sol"
  line: 445
  has: "_assertTeeActive(signer);"
  says: "the refund of an unspent deposit after a freeze needs an admitted key too"
  for: [evidence-3, justification, notes]
- id: "refund-unprocessed-needs-key"
  source: "0x9475ad283d37b04cbeabe90f0948c709eb99bdf2"
  file: "src/core/OxidePortal.sol"
  line: 503
  has: "_validateUnprocessedDepositRefundTeeSignature(publicInputs, _args.teeSignature);"
  says: "the refund of an unprocessed deposit after a freeze needs one too"
  for: [evidence-3, justification, notes]
- id: "refund-withdrawal-needs-key"
  source: "0x9475ad283d37b04cbeabe90f0948c709eb99bdf2"
  file: "src/core/OxidePortal.sol"
  line: 559
  has: "_validateWithdrawalTeeSignature($freezeArchive, _args.withdrawalId, messageHash, _args.teeSignature);"
  says: "the refund of an unpaid withdrawal after a freeze needs one too"
  for: [evidence-3, justification, notes]
- id: "keys-stay"
  source: "0x9475ad283d37b04cbeabe90f0948c709eb99bdf2"
  file: "src/core/OxidePortal.sol"
  line: 792
  has: "the allow-list is append-only"
  says: "an admitted key can't be removed"
  for: [justification, notes]
- id: "epoch-verifier"
  call: "0x91ff8bbd8ebb07893010d50a48a1609e5ebd8e34"
  fn: "getEpochProofVerifier()(address)"
  is: "0x098f47c00f4df22a8030746eb11378236c24b4bc"
  says: "the rollup checks its epoch proofs with this verifier"
  for: [notes]
- id: "bn254-epoch"
  bytecode: "0x098f47c00f4df22a8030746eb11378236c24b4bc"
  has: "30644e72e131a029b85045b68181585d97816a916871ca8d3c208c16d87cfd47"
  says: "the rollup's proof verifier works over BN254"
  for: [notes]
- id: "bn254-refund-notes"
  bytecode: "0xf9b000e95f0f1af8ca54c1809a5424b73084466a"
  has: "30644e72e131a029b85045b68181585d97816a916871ca8d3c208c16d87cfd47"
  says: "the private-balance refund verifier works over BN254"
  for: [notes]
- id: "bn254-refund-deposit"
  bytecode: "0xbe6a9a547f52d6bc19f640fd76ffd66614948631"
  has: "30644e72e131a029b85045b68181585d97816a916871ca8d3c208c16d87cfd47"
  says: "the deposit refund verifier works over BN254"
  for: [notes]
- id: "bn254-refund-unprocessed"
  bytecode: "0xc22cc164f6c56dffd130211a1b099733ee133a77"
  has: "30644e72e131a029b85045b68181585d97816a916871ca8d3c208c16d87cfd47"
  says: "the unprocessed-deposit refund verifier works over BN254"
  for: [notes]
- id: "pool"
  call: "0x9475ad283d37b04cbeabe90f0948c709eb99bdf2"
  fn: "POOL()(address)"
  is: "0xf059e0473bbff0f0d0f562f0390a8be1891ee48f"
  says: "the reward pool, the only account that may call release"
  for: [notes]
- id: "pool-tips"
  source: "0xf059e0473bbff0f0d0f562f0390a8be1891ee48f"
  file: "src/periphery/Pool.sol"
  line: 411
  has: "_portal.release(_totalTip, _recipient);"
  says: "the pool calls release only for tips on processed withdrawals and claims"
  for: [notes]
sources:
- who: "casparschwa:T-01a25f50-1b78-7271-be26-94dccc8332eb, Claude"
  date: 2026-12-10
  by: ai-assisted
  verdict: reported
reviews:
- who: "parithosh:01a257b2-46d3, Claude"
  date: 2026-12-10
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: Every check re-ran ok at block 26598000: withdrawals need a signature by a TEE key admitted through an AWS Nitro attestation checked with P-384 ECDSA against a pinned root; registerTee is permissionless once the PCR0 is approved; trust root immutable, no owner: PQ-32, MEDIUM like the carded sibling."
  claims: "e15159455e17fcc1b7c882f9e0b8a15a61c43a6d75456b2cccdd315fef6bcfea"
- who: "siriusthemaster:reader-5492, Grok"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: All 26 checks re-ran ok at block 26598000: OxidePortal pays out only on admitted TEE keys from P-384 Nitro attestation, verifiers immutable, refunds need a key too."
  claims: "8f0ee5da86fdd42f8c092a7231127200bfcdb11387fdbefbc0261bc212357cc7"
related: []
---

## What happens

This bridge pays withdrawals only on a TEE key admitted through an AWS Nitro attestation, checked with P-384 ECDSA against a pinned root. A quantum attacker forging that root can attest its own signer and drain what is escrowed here.

## Evidence

- [CertManager](https://etherscan.io/address/0xafaaa111eebd49036086fee300d7e27b68410e1d#code) chains every certificate to a pinned AWS root with ECDSA P-384, and [NitroValidator](https://etherscan.io/address/0xa11aa452ea40587ceb1b83fda07a17860f8faf76#code) checks the enclave's attestation the same way.
- [Withdrawals](https://etherscan.io/address/0x9475ad283d37b04cbeabe90f0948c709eb99bdf2#code) recover the signer of a TEE signature and require it to be an admitted key before releasing funds.
- After a [freeze](https://etherscan.io/address/0x9475ad283d37b04cbeabe90f0948c709eb99bdf2#code), every refund needs an admitted key's signature as well, so users have no way out without one.

## Reviewer notes

### Mechanism

registerTee (TEERegistrationLib.sol:193) asks the NitroValidator 0xa11aa452 to parse the CBOR attestation, chain its certificates through the CertManager 0xafaaa111 up to AWS's pinned root (all ECDSA over NIST P-384) and check the document's COSE signature the same way. Once the owner has approved the enclave measurement (PCR0), the attested key becomes a TEE binding. Withdrawals recover an ECDSA signer and require it to be bound (_assertTeeActive, OxidePortal.sol:801). TEE_CERT_MANAGER and TEE_NITRO_VALIDATOR are immutables. A quantum computer that recovers AWS's root or an intermediate P-384 key signs an attestation naming its own key, with any measurement the portal approved, and then signs withdrawals.

Rated CRITICAL (exposure rubric, step 2; the owner's R1 of 2026-12-25). It has no owner, and nobody can remove an admitted key or replace a verifier. Every payout needs an admitted key's signature: withdraw (line 310) and each refund after a freeze (lines 391, 445, 503, 559). Withdrawals also need the rollup's proof and refunds a zero-knowledge proof, both over BN254, which a quantum computer forges too. The reward pool, fixed at deployment, calls release only for tips on withdrawals and claims that passed the same signature check.

### Checks

- eth_getCode at block 26,598,000: 20,655 bytes
- EIP-1967, EIP-1822, beacon and ZeppelinOS slots empty; not an EIP-1167 clone
- not a proxy: no DELEGATECALL opcode and no upgradeTo, upgradeToAndCall or upgrade selector
- owner() and admin() at block 26,598,000: no answer
- Sourcify/Blockscout for 0x9475ad283d37b04cbeabe90f0948c709eb99bdf2: verified, name OxidePortal
- value at block 26,598,000: 0.00 ETH + 0 priced tokens = $0

- Same code as the confirmed card oxideportal-df410ad4-tee-nitro-attestation; this is another OxidePortal deployment, found by the scan of #1140 (P-384 constants in runtime code, then the contracts that embed the CertManager and NitroValidator addresses).
- The owner at the block is 0x0000000000000000000000000000000000000000 (owner check); the certificate cache and the validator are immutables (immutable-trust), so no owner action replaces them.
- Run on a fork at block 26,700,000: every state-changing function, called with sample arguments as the owner address, the reward pool and a stranger. Only release, called as the reward pool, moved a token.

### History

- 2026-12-10: scaffolded by tools/new_finding.py at block 26598000.
- 2026-12-10: judgment written for issue #1140.
- 2026-12-26: MEDIUM to CRITICAL (#5330, step 2): a new portal that users move to is not a fix when they can leave only on keys that can be forged (R1); exits run on a fork.
