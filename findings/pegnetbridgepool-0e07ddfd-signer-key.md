---
id: pegnetbridgepool-0e07ddfd-signer-key
format: 2
title: "PegNet pool pays out on its fixed owner's ECDSA key"
status: confirmed
severity: CRITICAL
justification: "One forged key takes the PEG and pUSD held; nobody can replace that key, and holders get out only on its signature."
category: quantum-exposure
pattern: PQ-4
study:
as_of: 2026-12-24
block: 26700000
contract:
  address: "0x0e07ddfd23c5fa254f55437519dbda2aa176fef8"
  name: "PegNetBridgePool"
  project:
  label:
  code: verified
  code_url: https://etherscan.io/address/0x0e07ddfd23c5fa254f55437519dbda2aa176fef8#code
  proxy_of:
  copies: 1
  family:
  upgradeable: "no"
  admin: "0xebef9cedbe4883a3679bf524d09dcd8fe2f58033"
value:
  usd: 0
  whose: users
  basis: held
activity:
  txs_90d:
  last:
impact: funds-loss
action: "Sign the remaining tokens out to their holders, then retire the pool."
evidence_level: source
checks:
- id: "digest"
  source: "0x0e07ddfd23c5fa254f55437519dbda2aa176fef8"
  file: "PegNetBridgePool.sol"
  line: 29
  has: "keccak256(abi.encodePacked(msg.sender, amount, nonce, tokenType, this))"
  says: "the signed message names the caller"
  for:
  - evidence-1
- id: "compare"
  source: "0x0e07ddfd23c5fa254f55437519dbda2aa176fef8"
  file: "PegNetBridgePool.sol"
  line: 31
  has: "require(recoverSigner(message, signature) == owner, \"Signature is not matched\");"
  says: "the recovered signer must be the owner; there is no other check"
  for:
  - evidence-1
  - what
- id: "used"
  tx: "0x6bcf52d6b8893c69b48072e7f5d599ca4bdca90009825787f887c3449738ba0a"
  to: "0x0e07ddfd23c5fa254f55437519dbda2aa176fef8"
  ok: true
  says: "a payout of 21 December 2021 went through"
  for:
  - evidence-2
- id: "recover"
  source: "0x0e07ddfd23c5fa254f55437519dbda2aa176fef8"
  file: "PegNetBridgePool.sol"
  line: 83
  has: "return ecrecover(message, v, r, s);"
  says: "the signer is recovered with ecrecover"
  for:
  - what
- id: "pay"
  source: "0x0e07ddfd23c5fa254f55437519dbda2aa176fef8"
  file: "PegNetBridgePool.sol"
  lines: [33, 43]
  has: "tokenOfPegNet.transfer(msg.sender, amount);"
  says: "the pool pays the caller in PEG or pUSD"
  for:
  - what
- id: "peg"
  call: "0x996b396b88cc4a1d8df3dbd1c088cdfaee17e6d4"
  fn: "balanceOf(address)(uint256)"
  args: ["0x0e07ddfd23c5fa254f55437519dbda2aa176fef8"]
  is: 464011203244617
  says: "it holds 4,640,112.03 PegnetToken at the block"
  for:
  - what
  - whose
- id: "ownervar"
  source: "0x0e07ddfd23c5fa254f55437519dbda2aa176fef8"
  file: "PegNetBridgePool.sol"
  line: 20
  has: "address public owner = msg.sender;"
  says: "the owner is the deployer, set at creation"
  for:
  - justification
  - action
- id: "nosetter"
  selector: "0x0e07ddfd23c5fa254f55437519dbda2aa176fef8"
  fn: "transferOwnership(address)"
  absent: true
  says: "the code has no transferOwnership"
  for:
  - justification
  - action
- id: "signer"
  call: "0x0e07ddfd23c5fa254f55437519dbda2aa176fef8"
  fn: "owner()(address)"
  is: "0xebef9cedbe4883a3679bf524d09dcd8fe2f58033"
  says: "the owner at the block"
  for:
  - justification
  - action
- id: "signercode"
  code: "0xebef9cedbe4883a3679bf524d09dcd8fe2f58033"
  is: "empty"
  says: "the owner's account has no code"
  for:
  - notes
  - what
- id: "pusd"
  call: "0x93d3296cac208422bf587c3597d116e809870f2b"
  fn: "balanceOf(address)(uint256)"
  args: ["0x0e07ddfd23c5fa254f55437519dbda2aa176fef8"]
  is: "9019504418684"
  says: "the pool holds about 90,195 pUSD (8 decimals)"
  for:
  - notes
  - what
- id: "slot0"
  storage: "0x0e07ddfd23c5fa254f55437519dbda2aa176fef8"
  slot: "0"
  is: "0x996b396b88cc4a1d8df3dbd1c088cdfaee17e6d4"
  says: "the pool pays this PEG token"
  for:
  - notes
  - what
- id: "slot1"
  storage: "0x0e07ddfd23c5fa254f55437519dbda2aa176fef8"
  slot: "1"
  is: "0x93d3296cac208422bf587c3597d116e809870f2b"
  says: "the pool pays this pUSD token"
  for:
  - notes
  - what
- id: "pegsym"
  call: "0x996b396b88cc4a1d8df3dbd1c088cdfaee17e6d4"
  fn: "symbol()(string)"
  is: "PEG"
  says: "the first token is PEG"
  for:
  - notes
  - what
- id: "pusdsym"
  call: "0x93d3296cac208422bf587c3597d116e809870f2b"
  fn: "symbol()(string)"
  is: "pUSD"
  says: "the second token is pUSD"
  for:
  - notes
  - what
- id: "owner-sent"
  nonce: "0xebef9cedbe4883a3679bf524d09dcd8fe2f58033"
  min: 3
  says: "the owner key has sent transactions"
  for:
  - notes
  - justification
- id: repoint
  source: "0x0e07ddfd23c5fa254f55437519dbda2aa176fef8"
  file: PegNetBridgePool.sol
  lines: [96, 98]
  has: 'tokenOfPegNet = ERC20Interface(_tokenPegNetAddr);'
  says: 'the owner can repoint the pool to other tokens, which moves none of those it holds'
  for: [evidence-3, justification, notes]
- id: shutdown
  source: "0x0e07ddfd23c5fa254f55437519dbda2aa176fef8"
  file: PegNetBridgePool.sol
  lines: [52, 53]
  has: 'selfdestruct(payable(msg.sender));'
  says: 'shutdown sends the pool''s ETH to the owner, not its tokens'
  for: [evidence-3, justification, notes]
sources:
- who: "parithosh:01a25a43-beea, Claude"
  date: 2026-12-24
  by: ai-assisted
  verdict: reported
reviews:
- who: "skylenet:T-01a2aa6c-fa11-722c-9c9b-9765603d93a4, Anthropic Claude"
  date: 2026-12-25
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: Fixed owner key, no setter or proxy, PEG and pUSD held read at the block; owner signs tokens out; MEDIUM per step 3."
  claims: "416a1055992335368e3b4492ed87cb6759589909132402977c5a64191cff0bfa"
- who: "siriusthemaster:reader-5473, Grok"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: All 18 checks re-ran ok at block 26700000: PegNetBridgePool pays PEG/pUSD on fixed constructor owner ECDSA signature via ecrecover, no setter/upgrade/token rescue."
  claims: "fca13705043439158325e51e01902e19e90b37a63621091b79feaa50dd4f7cc0"
related:
- pegnetbridgepool-0e07ddfd-fixed-signer
---

## What happens

This pool pays PEG and pUSD to users who bring its owner's ECDSA signature. The owner is set at deployment and can't change. A quantum attacker who derives that key can take all the tokens the pool holds. Holders have no other way to get them out.

## Evidence

- [getBridgeAmount](https://etherscan.io/address/0x0e07ddfd23c5fa254f55437519dbda2aa176fef8#code) reverts unless the signature, over the caller and the amount, recovers to the owner.
- [This payout](https://etherscan.io/tx/0x6bcf52d6b8893c69b48072e7f5d599ca4bdca90009825787f887c3449738ba0a) of December 2021 sent PEG to a user who submitted the owner's signature.
- The owner's two other functions, [setPegNetToken and shutdown](https://etherscan.io/address/0x0e07ddfd23c5fa254f55437519dbda2aa176fef8#code), repoint the pool and send out its ETH. Neither moves the tokens or replaces the key.

## Reviewer notes

### Mechanism

getBridgeAmount (lines 24-49) hashes msg.sender, the amount, a nonce, the token type and this address, recovers the signer with ecrecover (83) and requires it to equal owner (31). owner is set to the deployer when the contract is created (20) and is written nowhere else; the address is not a proxy. The owner is an account without code; nonces are single use; there is no pause or date. The latest payout found is of 21 December 2021 (a lead from XATU), so whether the team still signs was not established. Rated CRITICAL (exposure rubric, R1, the owner, 2026-12-25): the code and its key are fixed, setPegNetToken (96) and shutdown (52) move no tokens, and holders get out only on the same key's signature. A payout that key signs, even of the whole pool, is not a fix. At the block the pool holds about 4.64 million PEG and 90,195 pUSD; the owner is a key account that has sent three transactions, so it is presumed live and can still sign the holders' tokens out before a forgery.

### Checks

- eth_getCode at block 26,700,000: 4,697 bytes
- EIP-1967, EIP-1822, beacon and ZeppelinOS slots empty; not an EIP-1167 clone
- not a proxy: no DELEGATECALL opcode and no upgradeTo, upgradeToAndCall or upgrade selector
- owner() at block 26,700,000: 0xebef9cedbe4883a3679bf524d09dcd8fe2f58033
- Sourcify for 0x0e07ddfd23c5fa254f55437519dbda2aa176fef8: verified, name PegNetBridgePool
- value at block 26,700,000: 0.00 ETH + 0 priced tokens = $0
- Run at block 26,700,000: setPegNetToken and shutdown, called by the owner, moved no PEG and no pUSD; another caller was refused, and so was a payout with another key's signature.
- Ruled out: a way to pass the check without the key: each path above compares the recovered address.
- Checks taken over from the PQ-17 card on the same address, re-read at block 26,700,000.

### History

- 2026-12-24: scaffolded by tools/new_finding.py at block 26700000.

- 2026-12-24: confirmed by a second reader: the tokens held, the fixed owner and its account read at the block; MEDIUM kept (exposure rubric, step 3: the code cannot change, and the owner signs the tokens out).
- 2026-12-26: re-rated MEDIUM to CRITICAL for #5330 (R1, the owner, 2026-12-25; step 2: no fix can be counted on, and users can't leave without the forgeable parts).
