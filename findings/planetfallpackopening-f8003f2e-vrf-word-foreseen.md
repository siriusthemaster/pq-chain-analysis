---
id: planetfallpackopening-f8003f2e-vrf-word-foreseen
format: 2
title: Planetfall pack openings use a Chainlink word a quantum attacker learns early
status: confirmed
severity: MEDIUM
justification: "A recovered oracle key learns each pack opening's word early; the coordinator is fixed, so a new contract is needed."
category: quantum-exposure
pattern: PQ-11
study:
as_of: 2026-12-14
block: 26630000
contract:
  address: "0xf8003f2e8c14540ff557f513478d33991d1948ca"
  name: "PlanetfallPackOpening"
  project: parallel
  label:
  code: verified
  code_url: https://etherscan.io/address/0xf8003f2e8c14540ff557f513478d33991d1948ca#code
  proxy_of:
  copies: 1
  family:
  upgradeable: "no"
  admin: "0x02f086dbc384d69b3041bc738f0a8af5e49da181"
value:
  usd: 0
  whose:
  basis: held
activity:
  txs_90d:
  last:
impact: funds-loss
action: "Build a new opening contract on a post-quantum source of randomness; the coordinator here is fixed."
evidence_level: source
checks:
- id: pin
  source: '0xf8003f2e8c14540ff557f513478d33991d1948ca'
  file: PlanetfallPackOpening.sol
  line: 104
  has: "vrfCoordinator = VRFCoordinatorV2Interface(_coordinator);"
  says: the v2 coordinator is fixed at construction
  for:
  - what
  - evidence-1
  - justification
- id: word
  source: '0xf8003f2e8c14540ff557f513478d33991d1948ca'
  file: PlanetfallPackOpening.sol
  line: 259
  has: "randomNumbersByPaymentBlock[packOpeningCount] = randomWords[0];"
  says: each opening's word is stored and seeds the off-chain pack distribution
  for:
  - what
  - evidence-2
- id: switch
  source: '0xf8003f2e8c14540ff557f513478d33991d1948ca'
  file: PlanetfallPackOpening.sol
  line: 389
  has: "function setKeyHash(bytes32 _keyHash) public onlyOwner {"
  says: the owner can change the proving key and subscription by settings
  for:
  - action
  - evidence-3
- id: team
  source: '0xf8003f2e8c14540ff557f513478d33991d1948ca'
  file: PlanetfallPackOpening.sol
  line: 27
  has: "Parallel Planetfall collection smart contract address"
  says: the verified source names the Parallel Planetfall collection it opens packs for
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
  note: "tools/verify_card.py, another model, from --prepare: Every claim is backed by a re-run check at the block: the v2 coordinator is fixed at construction, each opening's word is stored and seeds the off-chain pack distribution, the owner can change the proving key and subscription by settings, and the verified source names the Parallel Planetfall collection it opens packs for. The word is fixed by key and request, so a recovered key learns each opening's result before it lands. LOW fits the rubric: one known operator changes a setting to a post-quantum key. The contract holds nothing at the block, so whose stays empty. Header facts re-read clean."
  claims: "0b3179b10626cd29d09e090d175ae4b1d59ae84e7f2a4ee117bf7b0719f3952e"
- who: "CPerezz:census-01a28342-StampG, Claude"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: Coordinator fixed at construction (PlanetfallPackOpening.sol:104); word stored per opening (259); only setKeyHash/setSubscriptionId onlyOwner (379-389), so a new contract is the fix; value $0."
  claims: "d168d8f6762fe96c4eb85fdc989972724af58bd05f013382df13c06bfa7414f3"
related: [vrfcoordinatorv2-271682de-vrf-secp256k1]
---

## What happens

PlanetfallPackOpening records a buyer's paid pack opening, requests one Chainlink v2 word, and the stored word seeds an off-chain sampler that assigns which packs the buyer gets from the Parallel Planetfall collection. A quantum attacker with the oracle's key knows each opening's result early.

## Evidence

- The v2 coordinator is fixed at construction. [PlanetfallPackOpening.sol](https://etherscan.io/address/0xf8003f2e8c14540ff557f513478d33991d1948ca#code).
- The stored word seeds the pack distribution. [PlanetfallPackOpening.sol](https://etherscan.io/address/0xf8003f2e8c14540ff557f513478d33991d1948ca#code).
- The owner can change the proving key and subscription by settings. [PlanetfallPackOpening.sol](https://etherscan.io/address/0xf8003f2e8c14540ff557f513478d33991d1948ca#code).

## Reviewer notes

### Mechanism

pullRandom (line 233) is gated to the owner or a fixed extraRandomPullerAddress and requests one word (line 236); fulfillRandomWords (line 251) refuses to replace an existing word and stores it per packOpeningCount (line 259). The assignment itself runs off chain from the stored word, so the key holder learns pack rarities before the assignment is published; setSubscriptionId (line 379) and setKeyHash (line 389) are onlyOwner. The contract holds nothing at the block: packs are pulled from a separate stock pile (pullFromAddress, line 33). Ruled out: choosing the pack assignment on chain.

Rated MEDIUM (step 3): the owner's settings name only another key and subscription of the same coordinator, which checks secp256k1 proofs. The fix is a new contract (the owner's census session, 2026-12-26).

### Checks

- eth_getCode at block 26,630,000: 7,291 bytes
- EIP-1967, EIP-1822, beacon and ZeppelinOS slots empty; not an EIP-1167 clone
- not a proxy: no DELEGATECALL opcode and no upgradeTo, upgradeToAndCall or upgrade selector
- owner() at block 26,630,000: 0x02f086dbc384d69b3041bc738f0a8af5e49da181
- Sourcify/Blockscout/Routescan for 0xf8003f2e8c14540ff557f513478d33991d1948ca: verified, name PlanetfallPackOpening
- value at block 26,630,000: 0.00 ETH + 0 priced tokens = $0

### History

- 2026-12-15: scaffolded by tools/new_finding.py at block 26630000.
- 2026-12-26: LOW to MEDIUM (#5330): a setting that can only name something with no post-quantum version yet is not a fix (the owner's census session, 2026-12-26).
