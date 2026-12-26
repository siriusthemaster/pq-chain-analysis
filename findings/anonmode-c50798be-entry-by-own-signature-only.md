---
id: anonmode-c50798be-entry-by-own-signature-only
format: 2
title: Buyers whose accounts take real code cannot use ANONmode's allowlist mints
status: confirmed
severity: INFORMATIONAL
justification: Breaks only for a buyer that moves its account to real code; tokens already minted are not affected.
category: migration-notice
pattern: PQ-21
study: eip-8151-impact
as_of: 2026-11-18
block: 26438999
contract:
  address: '0xc50798bef32f8008b75bc428e4ecef65a656bd55'
  name: ANONMODE
  code: verified
  code_url: https://etherscan.io/address/0xc50798bef32f8008b75bc428e4ecef65a656bd55#code
  copies: 1
  upgradeable: 'no'
  admin: '0xc69e18207b9e099788b82d153f2ae176533adcd5'
value:
  usd: 0
  basis: held
activity:
  txs_90d: 0
impact: liveness
action: Mint before moving an account to real code, or keep an EIP-7702 delegation, which still recovers.
evidence_level: source
checks:
- id: wl1
  source: '0xc50798bef32f8008b75bc428e4ecef65a656bd55'
  file: ANONmode.sol
  line: 68
  has: require(check(name, signature) == msg.sender, "Signature Invalid");
  says: mintWhitelist1 requires the recovered signer to be the caller
  for:
  - action
  - evidence-1
  - justification
  - what
- id: wl2
  source: '0xc50798bef32f8008b75bc428e4ecef65a656bd55'
  file: ANONmode.sol
  line: 82
  has: require(check(name, signature) == msg.sender, "Signature Invalid");
  says: mintWhitelist2 requires the recovered signer to be the caller
  for:
  - evidence-1
  - what
- id: wl3
  source: '0xc50798bef32f8008b75bc428e4ecef65a656bd55'
  file: ANONmode.sol
  line: 98
  has: require(check(name, signature) == msg.sender, "Signature Invalid");
  says: mintWhitelist3 requires the recovered signer to be the caller
  for:
  - evidence-1
  - what
- id: verify
  source: '0xc50798bef32f8008b75bc428e4ecef65a656bd55'
  file: ANONmode.sol
  lines:
  - 147
  - 150
  has: return ECDSA.recover(digest, signature);
  says: the signer is recovered with ECDSA from an EIP-712 digest of the name
  for:
  - action
  - evidence-1
  - justification
  - what
- id: ecr
  source: '0xc50798bef32f8008b75bc428e4ecef65a656bd55'
  file: ECDSA.sol
  line: 169
  has: address signer = ecrecover(hash, v, r, s);
  says: ECDSA.recover uses the ecrecover precompile
  for:
  - action
  - justification
  - what
- id: s1
  call: '0xc50798bef32f8008b75bc428e4ecef65a656bd55'
  fn: whitelist1Status()(bool)
  is: 'false'
  says: the first allowlist sale is closed
  for:
  - what
- id: s2
  call: '0xc50798bef32f8008b75bc428e4ecef65a656bd55'
  fn: whitelist2Status()(bool)
  is: 'false'
  says: the second allowlist sale is closed
  for:
  - what
- id: s3
  call: '0xc50798bef32f8008b75bc428e4ecef65a656bd55'
  fn: whitelist3Status()(bool)
  is: 'false'
  says: the third allowlist sale is closed
  for:
  - what
- id: sp
  call: '0xc50798bef32f8008b75bc428e4ecef65a656bd55'
  fn: publicStatus()(bool)
  is: 'false'
  says: the public sale is closed
  for:
  - what
- id: setwl
  source: '0xc50798bef32f8008b75bc428e4ecef65a656bd55'
  file: ANONmode.sol
  lines:
  - 231
  - 242
  has: function setWhitelist1(bool _wlstatus) public onlyOwner {
  says: the owner sets each sale's status flag
  for:
  - what
- id: owner
  call: '0xc50798bef32f8008b75bc428e4ecef65a656bd55'
  fn: owner()(address)
  is: '0xc69e18207b9e099788b82d153f2ae176533adcd5'
  says: the owner at the block
  for:
  - what
- id: ownercode
  code: '0xc69e18207b9e099788b82d153f2ae176533adcd5'
  is: empty
  says: the owner is an account without code
  for:
  - what
- id: ownernonce
  nonce: '0xc69e18207b9e099788b82d153f2ae176533adcd5'
  min: 46
  says: the owner has sent transactions
  for:
  - what
- id: bal
  call: '0xca11bde05977b3631167028862be2a173976ca11'
  fn: getEthBalance(address)(uint256)
  args:
  - '0xc50798bef32f8008b75bc428e4ecef65a656bd55'
  is: '0'
  says: the contract holds no ETH
  for:
  - notes
sources:
- study: eip-8151-impact
  who: Claude (families read, judged from bytecode or placed by measured rules)
  date: 2026-11-19
  by: ai-assisted
  verdict: reported
  rating: LOW
  pattern: PQ-20
reviews:
- who: r-c50798be, the row's refuter
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: agree, no objection
- who: reader-140, the reader who settled the row
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  rating: INFORMATIONAL
  note: 'moved: Moved from 7702-own-key-only to entry-by-own-signature-only (PQ-21), INFORMATIONAL: ANONmode is
    a verified NFT sale contract, not EIP-7702 account logic. Its three allowlist mints require a typed-data signature
    that recovers to the caller (ANONmode.sol 68, 82, 98), with no ERC-1271 path, so a buyer whose account has real
    code cannot use them. All four sales are closed at the block and the live owner can reopen them; 1,259 of 8,888
    tokens are minted. mintPublic is another sale at another price. The buyer sends the mint itself, so its account
    can vouch first: the amended EIP-8151 covers it. Refuter agreed; no corrections.'
- who: "reader-140"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: ANONmode.sol 68/82/98 require the recovered signer to be msg.sender, no 1271; all flags false, live owner can reopen; mintPublic is another sale at another price; buyer sends, so vouch covers it"
  claims: "3ddcdbed095acff04e8777236df6c7fb0daf4f554cd236ba1c0ab1fa2721410f"
related: []
---

## What happens

ANONmode's three allowlist mints require a typed-data signature that recovers to the buyer itself. A buyer whose account takes real code can no longer use them; an EIP-7702 delegation keeps working. All four sales are closed at the block, and the owner can reopen them.

## Evidence

- [mintWhitelist1](https://etherscan.io/address/0xc50798bef32f8008b75bc428e4ecef65a656bd55#code) requires the signer recovered from the buyer's signature to equal the caller; the other two allowlist mints do the same.

## Reviewer notes

### Mechanism

mintWhitelist1, mintWhitelist2 and mintWhitelist3 (ANONmode.sol lines 66-110) each start with require(check(name, signature) == msg.sender). check calls _verify (lines 143-150), which hashes the name as EIP-712 typed data and calls OpenZeppelin ECDSA.recover, which uses the ecrecover precompile (ECDSA.sol line 169) and reverts when it returns zero. Under EIP-8151 a buyer whose account has real code recovers nothing, so the mint reverts. Each sale also needs its status flag; all three allowlist flags and the public flag are false at block 26,438,999, and the owner (an account without code, nonce 46) can set them again with setWhitelist1-3 and setP (lines 231-242). Under the amended text the buyer is the sender and its own wallet can vouch for its signature in the same transaction.

### Checks

- Header facts: this address alone, at block 26,438,999.
- Ruled out: an ERC-1271 path: _verify only calls ECDSA.recover (lines 147-150).
- Ruled out: a direct path for the same act: mintPublic (lines 112-123) mints without a signature but is a separate sale at another price behind its own flag, false at the block; gift (lines 126-141) is owner-only.
- Ruled out: path closed for good: the owner is a live account without code and can reopen every sale with its setters.
- Ruled out: funds waiting on the signature: the contract holds no ETH at the block; withdraw (lines 249-252) is owner-only and checks no signature.
- Ruled out: the old root issue (account logic for EIP-7702): this is an NFT sale contract that compares the recovered address with the caller, not with its own address.

### History

- 2026-11-19: reported by study eip-8151-impact.
- 2026-12-26: reviewed again and rewritten from checks that were re-run.
