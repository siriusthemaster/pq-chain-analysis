---
id: contract-02b4e089-bulletproof-confidential-pool
format: 2
title: This confidential pool's BN254 proofs are forgeable by a quantum computer
status: confirmed
severity: HIGH
justification: Deposit and transfer proofs rest on BN254 discrete logs; the contract is immutable, so only a redeploy fixes it.
category: classical-exposure
pattern: PQ-31
study:
as_of: 2026-12-08
block: 26588000
contract:
  address: "0x02b4e089e96a0a672de0a0d93e2869b899b15a44"
  name:
  project:
  label:
  code: bytecode
  code_url: https://etherscan.io/address/0x02b4e089e96a0a672de0a0d93e2869b899b15a44#code
  proxy_of:
  copies: 1
  family:
  upgradeable: "no"
  admin: "0xa4ce902da7a007dbaa2bdfab82b64f3738d609ad"
value:
  usd: 14
  whose: users
  basis: held
activity:
  txs_90d: 0
  last: 2026-06-24
impact: funds-loss
action: Redeploy with a post-quantum proof system (hash-based) and have depositors withdraw from this pool.
evidence_level: bytecode
checks:
- id: admin
  storage: "0x02b4e089e96a0a672de0a0d93e2869b899b15a44"
  slot: 0
  is: "0xa4ce902da7a007dbaa2bdfab82b64f3738d609ad"
  says: slot 0 holds an address that every "Only admin can change ..." check in the code compares the caller to
  for: [admin, justification, action]
- id: ecadd
  bytecode: "0x02b4e089e96a0a672de0a0d93e2869b899b15a44"
  has: "60065afa"
  says: a point-addition routine forwards all remaining gas to a STATICCALL on the BN254 ecAdd precompile (0x06)
  for: [what, evidence-1]
- id: ecmul
  bytecode: "0x02b4e089e96a0a672de0a0d93e2869b899b15a44"
  has: "60075afa"
  says: a scalar-multiplication routine forwards all remaining gas to a STATICCALL on the BN254 ecMul precompile (0x07)
  for: [what, evidence-1]
- id: no-pairing
  bytecode: "0x02b4e089e96a0a672de0a0d93e2869b899b15a44"
  has: "60085afa"
  absent: true
  says: no STATICCALL anywhere in the code is preceded by PUSH1 0x08; there is no trusted setup to break instead
  for: [what]
- id: proof-strings
  bytecode: "0x02b4e089e96a0a672de0a0d93e2869b899b15a44"
  has: "5472616e736665722070726f6f6620766572696669636174696f6e206661696c"
  says: the code embeds the revert string "Transfer proof verification fail", for a transfer-proof check
  for: [what, evidence-2]
- id: registration-string
  bytecode: "0x02b4e089e96a0a672de0a0d93e2869b899b15a44"
  has: "496e76616c696420726567697374726174696f6e207369676e617475726521"
  says: the code embeds the revert string "Invalid registration signature!", for a registration proof check
  for: [evidence-2]
- id: set-epoch-length
  selector: "0x02b4e089e96a0a672de0a0d93e2869b899b15a44"
  fn: "setEpochLength(uint256)"
  says: the code has this setter, one of six
  for: [notes]
- id: set-epoch-base
  selector: "0x02b4e089e96a0a672de0a0d93e2869b899b15a44"
  fn: "setEpochBase(uint256)"
  says: the code has this setter, one of six
  for: [notes]
- id: set-unit
  selector: "0x02b4e089e96a0a672de0a0d93e2869b899b15a44"
  fn: "setUnit(uint256)"
  says: the code has this setter, one of six
  for: [notes]
- id: set-transfer-fee
  selector: "0x02b4e089e96a0a672de0a0d93e2869b899b15a44"
  fn: "setTransferFeeStrategy(uint256,uint256)"
  says: the code has this setter, one of six
  for: [notes]
- id: set-burn-fee
  selector: "0x02b4e089e96a0a672de0a0d93e2869b899b15a44"
  fn: "setBurnFeeStrategy(uint256,uint256)"
  says: the code has this setter, one of six
  for: [notes]
- id: set-agency
  selector: "0x02b4e089e96a0a672de0a0d93e2869b899b15a44"
  fn: "setSuterAgency(address)"
  says: the code has this setter, one of six
  for: [notes]
- id: no-token
  selector: "0x02b4e089e96a0a672de0a0d93e2869b899b15a44"
  fn: "transferFrom(address,address,uint256)"
  absent: true
  says: the code never calls an ERC-20 transferFrom, so deposits are ETH
  for: [what, notes]
- id: no-token-out
  selector: "0x02b4e089e96a0a672de0a0d93e2869b899b15a44"
  fn: "transfer(address,uint256)"
  absent: true
  says: nor an ERC-20 transfer
  for: [notes]
- id: admin-key
  code: "0xa4ce902da7a007dbaa2bdfab82b64f3738d609ad"
  is: empty
  says: the admin is an account without code
  for: [notes]
sources:
- who: "CPerezz:01a257fe, Claude"
  date: 2026-12-09
  by: ai-assisted
  verdict: reported
reviews:
- who: "parithosh:01a25bae-faff, Zhipu (GLM)"
  date: 2026-12-09
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: ecAdd/ecMul with no ecPairing and the proof revert strings settle the BN254 claims; the admin cannot change the proofs, so only a redeploy fixes it."
  claims: "0f1f693ebf907d80057b62b1f60da6a10275b8c859421c225261c99c7250aea7"
- who: "CPerezz:census-01a28342-StampD, Claude"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: Bytecode has one ecAdd and one ecMul STATICCALL, none to ecPairing, ETH-only (no transferFrom/transfer selectors), immutable with an EOA admin; no dollar figure beyond header $14 (0.01 ETH)."
  claims: "1d788db32fcb44cbc81e4146d7b3cad8b701cda119f298dd1d282127f88306b0"
related: []
---

## What happens

This unverified pool holds registered users' ETH deposits in confidential balances, checked with BN254 Sigma and Bulletproof-style proofs with no trusted setup. A discrete log between the proof's generators lets anyone forge a proof and withdraw more than they deposited.

## Evidence

- The [code](https://etherscan.io/address/0x02b4e089e96a0a672de0a0d93e2869b899b15a44#code) directly calls BN254 ecAdd (0x06) and ecMul (0x07) (`60065afa`, `60075afa`); no call reaches ecPairing (0x08).
- Its own [revert strings](https://etherscan.io/address/0x02b4e089e96a0a672de0a0d93e2869b899b15a44#code) include "Transfer proof verification fail" and "Invalid registration signature!".

## Reviewer notes

### Mechanism

The code at this address is not verified (Sourcify and Blockscout both report no match); the mechanism is read
from revert strings and precompile calls, not named source lines. Its error strings name a register/deposit/
transfer/burn flow guarded by "Only admin can change <epoch length|epoch base|unit|agency|transfer fee strategy|
burn fee strategy>" and by proof checks ("Invalid registration signature!", "Transfer proof verification fail",
"Burn proof verification failed!"), matching a Zether/Suterusu-style confidential-transfer pool: registration and
transfers over Pedersen/ElGamal commitments, proven with Sigma protocols and a Bulletproof-style inner-product
argument, over one curve with no pairing. The bytecode calls `STATICCALL` on the BN254 ecAdd (0x06) and ecMul (0x07)
precompiles (one site each, at offsets 8,016 and 8,157) and never on ecPairing (0x08) anywhere in its 16,718
bytes, ruling out a pairing-based (PQ-7) SNARK. As in PQ-31 generally: a discrete log between the Pedersen
generators these proofs share lets an attacker open a committed amount two ways and pass a transfer or burn proof
for more than its real balance, releasing funds the pool never received. Slot 0 holds a single admin address (an
EOA, nonce 65 at this block). Its six admin-gated setters (setEpochLength, setEpochBase, setUnit,
setTransferFeeStrategy, setBurnFeeStrategy, setSuterAgency) change timing, unit, fees and the agency; none of
their refusals names the proof system, so this admin has no known way to swap in another verifier.

### Checks

- eth_getCode at block 26,588,000: 16,718 bytes; EIP-1967, EIP-1822, beacon and ZeppelinOS slots empty; no
  DELEGATECALL opcode and no `upgradeTo`/`upgradeToAndCall`/`upgrade` selector: not a proxy.
- One `STATICCALL` in the disassembled code is preceded by `PUSH1 0x06` (offset 8,016) and one by `PUSH1 0x07`
  (offset 8,157); no `STATICCALL` in the code is preceded by `PUSH1 0x08`.
- Sourcify and Blockscout both report no match for this address, so `code: bytecode` and `name`/`project` stay empty.
- Value at block 26,588,000: 0.01 ETH, $14 in all, and no priced token; the code holds no ERC-20 selector; last transaction block 25,388,306
  (2026-06-24), 152 transactions total, 0 in the 90 days to this block.

### History

- 2026-12-09: scaffolded by tools/new_finding.py at block 26588000.
- 2026-12-09: judgment written for the discrete-log-proof discover task #411 (from the census of #307, the unnamed
  `bn254_add`/`bn254_mul`-without-pairing codes); rated HIGH, matching the PrivateDEX PQ-11 precedent for an
  immutable BN254 verifier whose proofs the admin cannot change.
- 2026-12-09: confirmed for #675 by a participant other than the finder (parithosh:01a25bae-faff), as filed; HIGH
  matches the confirmed PrivateDEX PQ-31 cards with the same fix.
- 2026-12-26: corrected after skylenet's second reading (#5441): six setters, one call site for each precompile, ETH only.
