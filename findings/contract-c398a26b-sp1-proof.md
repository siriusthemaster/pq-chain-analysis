---
id: contract-c398a26b-sp1-proof
format: 2
title: A USDC vault pays out on SP1 proofs a quantum computer could forge
status: confirmed
severity: CRITICAL
justification: 'A forged proof takes the vault''s USDC; the vault''s verifier can''t change, and deposits leave only on such a proof.'
category: classical-exposure
pattern: PQ-7
study:
as_of: 2026-12-08
block: 26588000
contract:
  address: "0xc398a26bd997168c3c966763b0a97829d14db655"
  name:
  project:
  label:
  code: decompiled
  code_url: code/0xbe4f974fe001792e00ed6c5a95bb1433e7212fbaa239c970a440a7646f649ee4.sol
  proxy_of:
  copies: 1
  family:
  upgradeable: "no"
  admin:
value:
  usd: 452
  whose: users
  basis: escrow
activity:
  txs_90d:
  last:
impact: funds-loss
action: 'Stop taking deposits, pay out what is owed, and move to a vault whose verifier checks a post-quantum proof.'
evidence_level: trace
checks:
- id: selector
  bytecode: '0xc398a26bd997168c3c966763b0a97829d14db655'
  has: 41493c60
  says: the code holds the selector of SP1's verifyProof(bytes32,bytes,bytes)
  for: [what, evidence-1]
- id: gateway-in-code
  bytecode: '0xc398a26bd997168c3c966763b0a97829d14db655'
  has: 397a5f7f3dbd538f23de225b51f532c34448da9b
  says: the code holds the address of Succinct's SP1 verifier gateway
  for: [what, evidence-2, justification, action]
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
- id: vault-verifier
  call: '0xe7a432a28b20621a70e845c7f202004cf98e7a2c'
  fn: finalityVerifier()(address)
  is: '0xc398a26bd997168c3c966763b0a97829d14db655'
  says: the USDC vault 0xe7a432a2 uses this contract as its finality verifier
  for: [what, evidence-1]
- id: release-tx
  tx: '0x710747c57956b67c6a6e9d8353ab576b3de8f5b9478edfe3b8f4e35254a22080'
  to: '0xe7a432a28b20621a70e845c7f202004cf98e7a2c'
  ok: true
  says: a call to the vault ran this contract's check, which called the gateway and v6.1.0, then paid out USDC
  for: [what, evidence-1]
- id: release-transfer
  logs: '0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48'
  topic: '0xddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef'
  topics:
  - '0x000000000000000000000000e7a432a28b20621a70e845c7f202004cf98e7a2c'
  from: 26579485
  to: 26579485
  count: 1
  says: in that block the vault sent out one USDC transfer
  for: [what, evidence-1]
- id: vault-usdc
  call: '0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48'
  fn: balanceOf(address)(uint256)
  args: ['0xe7a432a28b20621a70e845c7f202004cf98e7a2c']
  is: '452612524'
  says: USDC held by the vault, in 6-decimal units (452.61 USDC)
  for: [notes]
- id: vault-obligations
  call: '0xe7a432a28b20621a70e845c7f202004cf98e7a2c'
  fn: totalObligations()(uint256)
  is: '452612524'
  says: the vault owes all of it to depositors
  for: [whose, notes]
- id: groth16-verification
  source: '0xb69f2584cbcff99a58c4e7002e8b89af54a6f4e2'
  file: SP1VerifierGroth16.sol
  line: 80
  has: this.verifyProof(proof, inputs);
  says: the v6.1.0 verifier checks the Groth16 proof against the public inputs
  for: [what, evidence-2]
- id: freeze-route
  source: '0x397a5f7f3dbd538f23de225b51f532c34448da9b'
  file: SP1VerifierGateway.sol
  line: 54
  has: 'function freezeRoute(bytes4 selector) external onlyOwner {'
  says: the gateway's owner can freeze a route
  for: [justification, action, notes]
- id: gateway-owner
  call: '0x397a5f7f3dbd538f23de225b51f532c34448da9b'
  fn: owner()(address)
  is: '0xcafef00d348adbd57c37d1b77e0619c6244c6878'
  says: the gateway's owner, a Safe
  for: [justification, notes]
- id: vault-one-exit
  bytecode: '0xe7a432a28b20621a70e845c7f202004cf98e7a2c'
  has: 63a9059cbb
  says: 'the vault code holds the USDC transfer call that pays a deposit out'
  for: [notes]
- id: vault-no-setter
  selector: '0xe7a432a28b20621a70e845c7f202004cf98e7a2c'
  fn: setFinalityVerifier(address)
  absent: true
  says: 'the vault has no function to name another verifier'
  for: [justification, notes]
- id: vault-no-upgrade
  storage: '0xe7a432a28b20621a70e845c7f202004cf98e7a2c'
  slot: '0x360894a13ba1a3210667c828492db98dca3e2076cc3735a920a3ca505d382bbc'
  is: '0x0000000000000000000000000000000000000000000000000000000000000000'
  says: 'the vault is not an upgradeable proxy'
  for: [justification, notes]
sources:
- who: "parithosh:01a257b2-46d3"
  date: 2026-12-09
  by: ai-assisted
  verdict: reported
reviews:
- who: "skylenet:T-01a25b7d-4c67-75ec-b1c1-ed04ce5b3a90, Z.ai GLM"
  date: 2026-12-09
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, cmd:python3 -I /home/user/glm-reader glm-5.3-flash-uncensored {prompt} {folder}: Checks and trace 0x710747c5 settle it: the vault's finalityVerifier is this contract, which verified via the gateway's unfrozen v6.1.0 Groth16/BN254 route before the USDC payout"
  claims: "33dad093789345b53cb96914c4db456a049bb2d895f36a608995df2221a25ae3"
- who: "siriusthemaster:reader-5626, Grok"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: All 15 checks re-ran ok at block 26588000: fixed finality verifier of USDC vault 0xe7a432a2 calls fixed SP1 gateway v6.1.0 Groth16/BN254, no vault setter or upgrade."
  claims: "22113650406297886d5f5d961ff5179df1f87573d83a88c0c70e1cc54eed5be6"
related: []
---

## What happens

This unverified contract is the finality verifier of a USDC vault: the vault pays out deposits once this contract accepts an SP1 proof, checked through Succinct's gateway, whose v6.1.0 route runs Groth16 on BN254. A quantum computer could forge such a proof and release the vault's USDC.

## Evidence

- The [vault](https://etherscan.io/address/0xe7a432a28b20621a70e845c7f202004cf98e7a2c#code) names this contract as its finality verifier and paid out USDC in a [transaction](https://etherscan.io/tx/0x710747c57956b67c6a6e9d8353ab576b3de8f5b9478edfe3b8f4e35254a22080) after its proof check passed.
- Its verifier is the [SP1 gateway](https://etherscan.io/address/0x397a5f7f3dbd538f23de225b51f532c34448da9b#code), fixed in its code, whose v6.1.0 route goes to a Groth16 verifier over BN254.

## Reviewer notes

### Mechanism

In transaction 0x710747c5 the vault 0xe7a432a2 (unverified) calls this contract (0x54b83fbf), which calls the gateway's verifyProof with a v6.1.0 proof (selector 0x4388a21c); the vault then transfers USDC out. The decompiled code holds the gateway and USDC as constants, so the gateway cannot change here. The vault's finalityVerifier is this contract and it holds 452.61 USDC, all owed to depositors (totalObligations). The vault's code has no DELEGATECALL. Its bytecode has one USDC transfer out, and it comes after its one call to this contract; the owner's functions in the decompiled code only pause the vault and hand over its ownership. So depositors have no way out but a proof. Succinct can freeze the route, but it doesn't administer the vault, and a freeze leaves the deposits stuck: CRITICAL.

### Checks

- eth_getCode at block 26,588,000: 11,319 bytes
- EIP-1967, EIP-1822, beacon and ZeppelinOS slots empty; not an EIP-1167 clone
- not a proxy: no DELEGATECALL opcode and no upgradeTo, upgradeToAndCall or upgrade selector
- owner() and admin() at block 26,588,000: no answer
- Sourcify/Blockscout for 0xc398a26bd997168c3c966763b0a97829d14db655: not verified
- value at block 26,588,000: 0.00 ETH + 0 priced tokens = $0
- Decompiled with heimdall 0.9.2 from the runtime code at the block (this contract and the vault); the release read from its call tree with debug_traceTransaction.
- Value: escrow, the vault's USDC that a forged proof could release (vault-usdc), priced at $1.

### History

- 2026-12-09: scaffolded by tools/new_finding.py at block 26588000.
- 2026-12-09: judgment written for issue #388 from #350's list; left a candidate with its questions.
- 2026-12-09: linked to the USDC vault by transaction 0x710747c5 (Xatu traces, then its call tree on an archive node) and the vault's finalityVerifier.
- 2026-12-09: valued at the vault's USDC (escrow, was 0 held): what a forged proof could release elsewhere.
- 2026-12-09: rated LOW (step 2): the gateway is fixed in its code and its owner can freeze the route.
- 2026-12-26: LOW to CRITICAL: Succinct's freeze isn't the vault's fix (AGENTS.md, the owner, 2026-12-25), and nothing in the vault can switch the verifier.
