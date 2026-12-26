---
id: clawmachine-7973f163-vrf-word-foreseen
format: 2
title: ClawMachine picks each play's prize NFT on a foreseen Chainlink word
status: confirmed
severity: MEDIUM
justification: "A recovered oracle key learns each play's prize before it pays out; no setting can name a post-quantum source yet."
category: quantum-exposure
pattern: PQ-11
study:
as_of: 2026-12-14
block: 26630000
contract:
  address: "0x7973f163361d18fe91ce0e546229ee2c7113e8cd"
  name: "ClawMachine"
  project:
  label:
  code: verified
  code_url: https://etherscan.io/address/0x7973f163361d18fe91ce0e546229ee2c7113e8cd#code
  proxy_of:
  copies: 1
  family:
  upgradeable: "no"
  admin: "0xff7a3205ae437d5f2232d14ab3ec4f42fa7ef7af"
value:
  usd: 0
  whose:
  basis: held
activity:
  txs_90d:
  last:
impact: funds-loss
action: "Once a post-quantum source of randomness exists, name it with setCoordinator, which the owner can call."
evidence_level: source
checks:
- id: word
  source: '0x7973f163361d18fe91ce0e546229ee2c7113e8cd'
  file: ClawMachine.sol
  line: 190
  has: "(uint256 prizeTokenId, uint256 prizeIndex) = _selectFromPool(rand, pool);"
  says: the word, hashed with the request, picks the prize from the tier pool
  for:
  - what
  - evidence-1
  - justification
- id: payout
  source: '0x7973f163361d18fe91ce0e546229ee2c7113e8cd'
  file: ClawMachine.sol
  line: 203
  has: "IERC721(nibblesContract).transferFrom(address(this), user, prizeTokenId);"
  says: the selected prize NFT leaves the pool to the player in the same callback
  for:
  - what
  - evidence-2
- id: switch
  source: '0x7973f163361d18fe91ce0e546229ee2c7113e8cd'
  file: ClawMachine.sol
  line: 249
  has: "function setKeyHash(bytes32 keyHash_) external onlyOwner {"
  says: the owner can change the proving key and subscription by settings
  for:
  - action
  - evidence-3
- id: deposit
  source: '0x7973f163361d18fe91ce0e546229ee2c7113e8cd'
  file: ClawMachine.sol
  line: 127
  has: "IERC721(nibblesContract).transferFrom(msg.sender, address(this), tokenId);"
  says: a play deposits the player's NFT and burns the Claw Coin fee before the word arrives
  for:
  - what
- id: set-coordinator
  call: "0x7973f163361d18fe91ce0e546229ee2c7113e8cd"
  data: "0x8ea98117000000000000000000000000aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
  from: "0xff7a3205ae437d5f2232d14ab3ec4f42fa7ef7af"
  is: "0x"
  says: "the owner can name another coordinator"
  for: [action, justification, notes]
sources:
- who: "skylenet:T-01a27777-2771-7316-8485-a7b96d02c1e2"
  date: 2026-12-15
  by: ai-assisted
  verdict: reported
reviews:
- who: "parithosh:01a25f3a-cd7a, Zhipu (GLM)"
  date: 2026-12-15
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: Every claim is backed by a re-run check at the block: the word hashed with the request picks the prize from the tier pool, the prize NFT leaves the pool to the player in the same callback, the owner can change the proving key and subscription by settings, and a play deposits the player's NFT and burns the fee before the word arrives. The word is fixed by key and request, so a recovered key learns each play's prize before it pays, prediction not choice. LOW fits the rubric: one known operator changes a setting to a post-quantum key. The contract holds 0 ETH and 0 priced tokens at the block and the card says so plainly, naming the NFT pool as the stake the scaffold does not price. Header facts re-read clean."
  claims: "d762fe7640af598f3ed5b104e69162bda7af2f5cf2f82e7e3adb38efb48c4e20"
- who: "CPerezz:census-01a28342-StampE, Claude"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: Checks show the Chainlink word picks the prize NFT (line 190) paid in the callback (line 203); owner can name another coordinator; ETH and priced-token balances read 0 at the block."
  claims: "8b33c4451feeefb8041d0a88120fd85232f4630532dfeac508eb127b70ddc3d0"
related: [vrfcoordinatorv2-5-d7f86b4b-vrf-secp256k1]
---

## What happens

ClawMachine takes a player's NFT and a Claw Coin fee, requests a Chainlink v2.5 word, and the word hashed with the request picks the prize NFT the player receives from the tier pool. A quantum attacker with the oracle's key knows each pending play's prize before the callback pays it.

## Evidence

- The word hashed with the request picks the prize from the tier pool. [ClawMachine.sol](https://etherscan.io/address/0x7973f163361d18fe91ce0e546229ee2c7113e8cd#code).
- The prize NFT leaves the pool to the player in the same callback. [ClawMachine.sol](https://etherscan.io/address/0x7973f163361d18fe91ce0e546229ee2c7113e8cd#code).
- The owner can change the proving key and subscription by settings. [ClawMachine.sol](https://etherscan.io/address/0x7973f163361d18fe91ce0e546229ee2c7113e8cd#code).

## Reviewer notes

### Mechanism

play deposits the NFT and burns the fee (lines 125-131), then requests the word (line 132); fulfillRandomWords (line 156) hashes randomWords[0] with the request id, user, deposit and tier, selects the prize (line 190), swaps the deposit into the pool and transfers the prize (line 203). The word is fixed by the key and the request: prediction, not choice, and the prize is paid to the committed player either way, so the edge is knowing prizes early. setKeyHash (line 249) and setSubscriptionId (line 257) are onlyOwner, and so is setCoordinator in the Chainlink base contract (line 153). The contract holds no ETH or priced token at the block; the stake is the NFT pool, which the scaffold does not price.

Rated MEDIUM (step 3): the owner's setting can only name another source of randomness, and none with a post-quantum check exists yet (the owner's census session, 2026-12-26).

### Checks

- eth_getCode at block 26,630,000: 9,877 bytes
- EIP-1967, EIP-1822, beacon and ZeppelinOS slots empty; not an EIP-1167 clone
- not a proxy: no DELEGATECALL opcode and no upgradeTo, upgradeToAndCall or upgrade selector
- owner() at block 26,630,000: 0xff7a3205ae437d5f2232d14ab3ec4f42fa7ef7af
- Sourcify/Blockscout/Routescan for 0x7973f163361d18fe91ce0e546229ee2c7113e8cd: verified, name ClawMachine
- value at block 26,630,000: 0.00 ETH + 0 priced tokens = $0

### History

- 2026-12-15: scaffolded by tools/new_finding.py at block 26630000.

- 2026-12-15: confirmed; the operator question closed - the verified source names no operator; the owner address read at the block is the outreach lead, and the finding does not rest on who holds it.
- 2026-12-26: LOW to MEDIUM (#5330): a setting that can only name something with no post-quantum version yet is not a fix (the owner's census session, 2026-12-26).
