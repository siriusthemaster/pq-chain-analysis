---
id: singletonpaymasterv7-fc7035c3-paymaster-signer
format: 2
title: A copy of Pimlico's paymaster whose deposit forged ECDSA sponsorships can spend
status: confirmed
severity: MEDIUM
justification: Sponsor keys are ECDSA, so rotating them does not help; a new deployment fixes it, so MEDIUM.
category: quantum-exposure
pattern: PQ-4
study:
as_of: 2026-12-08
block: 26588900
contract:
  address: "0xfc7035c3013c1759ed0faeacc1bb6f094b2fc23d"
  name: "SingletonPaymasterV7"
  project:
  label:
  code: verified
  code_url: https://etherscan.io/address/0xfc7035c3013c1759ed0faeacc1bb6f094b2fc23d#code
  proxy_of:
  copies: 1
  family:
  upgradeable: "no"
  admin:
value:
  usd: 115
  whose: operator
  basis: escrow
activity:
  txs_90d:
  last:
impact: funds-loss
action: Deploy a paymaster that verifies sponsorship with a post-quantum scheme, and move the deposit to it.
evidence_level: source
checks:
- id: recover
  source: '0xfc7035c3013c1759ed0faeacc1bb6f094b2fc23d'
  file: 'src/SingletonPaymasterV7.sol'
  line: 170
  has: 'address recoveredSigner = ECDSA.recover(hash, signature);'
  says: 'verifying mode recovers the sponsor with ECDSA'
  for:
  - what
  - evidence-1
- id: valid
  source: '0xfc7035c3013c1759ed0faeacc1bb6f094b2fc23d'
  file: 'src/SingletonPaymasterV7.sol'
  line: 172
  has: 'bool isSignatureValid = signers[recoveredSigner];'
  says: 'the operation is sponsored if the recovered address is a signer'
  for:
  - what
  - evidence-1
- id: recover20
  source: '0xfc7035c3013c1759ed0faeacc1bb6f094b2fc23d'
  file: 'src/SingletonPaymasterV7.sol'
  line: 199
  has: 'address recoveredSigner = ECDSA.recover(hash, cfg.signature);'
  says: 'ERC-20 mode recovers the sponsor with ECDSA'
  for:
  - evidence-1
- id: addsigner
  source: '0xfc7035c3013c1759ed0faeacc1bb6f094b2fc23d'
  file: 'src/base/MultiSigner.sol'
  line: 48
  has: 'function addSigner(address _signer) public onlyAdminOrManager {'
  says: 'the admin or manager adds signers by address, each again an ECDSA key'
  for:
  - evidence-2
  - justification
  - action
- id: author
  source: '0xfc7035c3013c1759ed0faeacc1bb6f094b2fc23d'
  file: 'src/SingletonPaymasterV7.sol'
  line: 20
  has: '/// @author Pimlico (https://github.com/pimlicolabs/singleton-paymaster/blob/main/src/SingletonPaymasterV7.sol)'
  says: 'the verified code is Pimlico''s SingletonPaymasterV7'
  for:
  - notes
- id: current-signer
  call: '0xfc7035c3013c1759ed0faeacc1bb6f094b2fc23d'
  fn: 'signers(address)(bool)'
  args: ['0x1e2dd8cde384812a2911d4b8a291d5a72f2c59a2']
  is: true
  says: 'this signer remains enabled at the block'
  for: [what, justification, notes]
- id: signer-exposed
  nonce: '0x1e2dd8cde384812a2911d4b8a291d5a72f2c59a2'
  is: 964
  says: 'the enabled signer has sent transactions, exposing its public key'
  for: [what, justification, notes]
- id: deposit
  call: '0x0000000071727de22e5e9d8baf0edac6f37da032'
  fn: 'balanceOf(address)(uint256)'
  args:
  - '0xfc7035c3013c1759ed0faeacc1bb6f094b2fc23d'
  is: '80706247111989070'
  says: 'the paymaster''s deposit at EntryPoint v0.7, which pays the gas of the operations it sponsors'
  for:
  - what
  - justification
  - evidence-3
- id: "ep-deposit"
  call: "0x0000000071727de22e5e9d8baf0edac6f37da032"
  fn: "balanceOf(address)(uint256)"
  args: ["0xfc7035c3013c1759ed0faeacc1bb6f094b2fc23d"]
  is: 80706247111989070
  says: "the operator's deposit for this paymaster at EntryPoint v0.7 is 0.0807 ETH"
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
  note: "tools/verify_card.py, another model, from --prepare: ECDSA recovery and signer membership authorize sponsorship; pinned reads confirm an exposed enabled signer and 0.0807 ETH in the EntryPoint deposit, with no duplicate listed."
  claims: "38cc6efd81da28196177bce0c217f50777e78da3ff20ebba6de66d2ecd9bea5f"
- who: "CPerezz:census-01a28342-StampA, Claude"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: SingletonPaymasterV7.sol:170-172 recovers ECDSA and sponsors if the signer is enabled; signer 0x1e2dd8cd is enabled and exposed (964 txs); the EntryPoint deposit is 0.0807 ETH."
  claims: "33490bf66df36645d8aaf3d9ecf278b30d67636d7c79f524e6a8643c478524d7"
related: []
---

## What happens

This ERC-4337 paymaster sponsors a user operation when ECDSA recovers a sponsor address in its signers set. A quantum attacker who derives a signer key signs sponsorships for its own operations and spends the paymaster's EntryPoint deposit.

## Evidence

- [_validateVerifyingMode](https://etherscan.io/address/0xfc7035c3013c1759ed0faeacc1bb6f094b2fc23d#code) recovers the sponsor with ECDSA and accepts it if it is in signers.
- [addSigner](https://etherscan.io/address/0xfc7035c3013c1759ed0faeacc1bb6f094b2fc23d#code) lets the admin or manager add another address, so a new signer is still an ECDSA key.
- The paymaster's [deposit at EntryPoint v0.7](https://etherscan.io/address/0x0000000071727de22e5e9d8baf0edac6f37da032#readContract) is 0.0807 ETH at the block, what a forged sponsorship can spend.

## Reviewer notes

### Mechanism

SingletonPaymasterV7, Pimlico's code (line 20), deployed again at this address; who operates this copy is not established. _validateVerifyingMode runs ECDSA.recover (line 170) and sets isSignatureValid = signers[recoveredSigner] (172); _validateERC20Mode does the same at lines 199-201. The result is packed into validationData, and EntryPoint v0.7 pays the gas from the deposit. Signers are managed by addSigner and removeSigner (onlyAdminOrManager); every signer is an ECDSA address. The code has no upgrade function. Nothing here asks an ERC-1271 contract or a post-quantum signer.

### Checks

- Found among the paymasters named in UserOperationEvent logs of EntryPoint v0.6, v0.7 and v0.8 (XATU, blocks 17,000,000 to 26,589,000), ranked by sponsored operations; none had a card, entry or row on main.
- Value: value.usd counts what the address holds; the deposit it can lose sits in the EntryPoint (check `deposit`).
- eth_getCode at block 26,588,900: 14,941 bytes
- EIP-1967, EIP-1822, beacon and ZeppelinOS slots empty; not an EIP-1167 clone
- not a proxy: no DELEGATECALL opcode and no upgradeTo, upgradeToAndCall or upgrade selector
- owner() and admin() at block 26,588,900: no answer
- Sourcify/Blockscout for 0xfc7035c3013c1759ed0faeacc1bb6f094b2fc23d: verified, name SingletonPaymasterV7
- value at block 26,588,900: 0.00 ETH + 0 priced tokens = $0
- Value: the 0.0807 ETH deposit at EntryPoint v0.7, counted as escrow: it sits in the EntryPoint, and forged sponsorships spend it as gas.

### History

- 2026-12-09: scaffolded by tools/new_finding.py at block 26588900.
- 2026-12-25: value 0 (held) to 115 (escrow): the EntryPoint deposit counted, for #5321. MEDIUM kept.
