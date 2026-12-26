---
id: chainlinkv1randprovider-e901e31b-vrf-word-foreseen
format: 2
title: Art Gobblers' reveal seed comes from Chainlink VRF v1 over secp256k1
status: confirmed
severity: MEDIUM
justification: "A recovered v1 key foresees reveals; the Art Gobblers owner can name another provider, but no safe one exists yet."
category: quantum-exposure
pattern: PQ-11
study:
as_of: 2026-12-14
block: 26630000
contract:
  address: "0xe901e31b756a69abe8bb0fd37b5aa02a9173a4dc"
  name: "ChainlinkV1RandProvider"
  project: art-gobblers
  label:
  code: verified
  code_url: https://etherscan.io/address/0xe901e31b756a69abe8bb0fd37b5aa02a9173a4dc#code
  proxy_of:
  copies: 1
  family:
  upgradeable: "no"
  admin:
value:
  usd: 8603
  whose: operator
  basis: held
activity:
  txs_90d:
  last:
impact: funds-loss
action: "Build a provider on a post-quantum source of randomness, then name it with upgradeRandProvider."
evidence_level: source
checks:
- id: request
  source: '0xe901e31b756a69abe8bb0fd37b5aa02a9173a4dc'
  file: ChainlinkV1RandProvider.sol
  line: 67
  has: "emit RandomBytesRequested(requestId = requestRandomness(chainlinkKeyHash, chainlinkFee));"
  says: the provider pays the v1 coordinator's 2 LINK fee against its fixed key hash
  for:
  - what
  - evidence-1
  - justification
  - whose
- id: forward
  source: '0xe901e31b756a69abe8bb0fd37b5aa02a9173a4dc'
  file: ChainlinkV1RandProvider.sol
  line: 74
  has: "artGobblers.acceptRandomSeed(requestId, randomness);"
  says: the fulfilled word is forwarded only to the ArtGobblers contract
  for:
  - what
  - evidence-2
- id: seed
  source: '0x60bb1e2aa1c9acafb4d34f71585d7e959f387769'
  file: ArtGobblers.sol
  line: 570
  has: "gobblerRevealsData.randomSeed = uint64(randomness); // 64 bits of randomness is plenty."
  says: ArtGobblers stores the word as the seed that drives every gobbler reveal's rarity
  for:
  - what
  - evidence-3
- id: upgrade
  source: '0x60bb1e2aa1c9acafb4d34f71585d7e959f387769'
  file: ArtGobblers.sol
  line: 579
  has: "function upgradeRandProvider(RandProvider newRandProvider) external onlyOwner {"
  says: the Art Gobblers owner can swap the whole randomness provider
  for:
  - action
- id: team
  ref: "https://github.com/ArtGobblers/art-gobblers/blob/a18ea7fec3b766444a3277392c405e2a107a2d75/src/utils/rand/ChainlinkV1RandProvider.sol"
  says: the provider's source in the Art Gobblers project's repository
  for:
  - project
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
  note: "tools/verify_card.py, another model, from --prepare: Every claim is backed by a re-run check at the block: the provider pays the v1 coordinator's 2 LINK fee against its fixed key hash, forwards the fulfilled word only to ArtGobblers.acceptRandomSeed, ArtGobblers stores that word as the seed that drives every gobbler reveal's rarity, and the Art Gobblers owner can swap the whole randomness provider. The word is fixed by key and request, so a recovered key foresees reveals, not chooses them. LOW fits the rubric: one known operator changes a setting (upgradeRandProvider) to a post-quantum provider. Header facts re-read clean."
  claims: "831fbfadf9991de6d9c6cd580e31458ec7fe345e47a33e664671720caad1e533"
- who: "CPerezz:census-01a28342-StampE, Claude"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: Checks show the provider requests a Chainlink v1 word and forwards it only to ArtGobblers (line 74), which stores it as the reveal seed (line 570); the owner can swap providers."
  claims: "9e1b668896cd882c57786f2c33e401460879f5ac8f4622b305a15f14453fafab"
related: [vrfcoordinator-f0d54349-vrf-word-foreseen]
---

## What happens

Art Gobblers asks this provider for its reveal randomness; the provider pays Chainlink VRF v1's fee and forwards the word to ArtGobblers, which stores it as the seed setting every gobbler reveal's rarity. A quantum attacker with the oracle's key knows the seed before the reveal opens.

## Evidence

- The provider requests from the v1 coordinator against a fixed 2 LINK key. [ChainlinkV1RandProvider.sol](https://etherscan.io/address/0xe901e31b756a69abe8bb0fd37b5aa02a9173a4dc#code).
- The fulfilled word is forwarded only to ArtGobblers. [ChainlinkV1RandProvider.sol](https://etherscan.io/address/0xe901e31b756a69abe8bb0fd37b5aa02a9173a4dc#code).
- ArtGobblers stores the word as the reveal seed that fixes rarity. [ArtGobblers.sol](https://etherscan.io/address/0x60bb1e2aa1c9acafb4d34f71585d7e959f387769#code).

## Reviewer notes

### Mechanism

requestRandomBytes (line 62) reverts unless the caller is the ArtGobblers contract (line 64) and requestRandomness spends the provider's LINK against chainlinkKeyHash (line 67, fixed at construction with the v1 coordinator, line 48); fulfillRandomness (line 71) forwards the word to artGobblers.acceptRandomSeed (line 74), which stores uint64(randomness) as the reveal seed (line 570) and opens reveals. The v1 seed is consumer-supplied but ArtGobblers' request derives it from the provider, so the attacker predicts rather than chooses; upgradeRandProvider (line 579) is the owner's way out, with the reveal state reset if a seed was pending. The 1,212 LINK held at the block is the request-fee float. Ruled out: the provider redirecting the seed anywhere else.

Rated MEDIUM (step 3): upgradeRandProvider can only name another source of randomness, and none with a post-quantum check exists yet (the owner's census session, 2026-12-26).

### Checks

- eth_getCode at block 26,630,000: 1,536 bytes
- EIP-1967, EIP-1822, beacon and ZeppelinOS slots empty; not an EIP-1167 clone
- not a proxy: no DELEGATECALL opcode and no upgradeTo, upgradeToAndCall or upgrade selector
- owner() and admin() at block 26,630,000: no answer
- Sourcify/Blockscout/Routescan for 0xe901e31b756a69abe8bb0fd37b5aa02a9173a4dc: verified, name ChainlinkV1RandProvider
- value at block 26,630,000: 0.00 ETH + 1 priced token = $8,603

### History

- 2026-12-15: scaffolded by tools/new_finding.py at block 26630000.
- 2026-12-26: LOW to MEDIUM (#5330): a setting that can only name something with no post-quantum version yet is not a fix (the owner's census session, 2026-12-26).
