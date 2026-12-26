---
id: fwav2-958c4118-vrf-word-foreseen
format: 2
title: FWAV2 buys NFTs on a Chainlink VRF word a quantum attacker learns early
status: confirmed
severity: MEDIUM
justification: "A recovered oracle key learns each allocation early; the owner can name another coordinator, but no safe one exists yet."
category: quantum-exposure
pattern: PQ-11
study:
as_of: 2026-12-14
block: 26630000
contract:
  address: "0x958c41181182e76f221331b2755b77d9e1426a98"
  name: "FWAV2"
  project:
  label:
  code: verified
  code_url: https://etherscan.io/address/0x958c41181182e76f221331b2755b77d9e1426a98#code
  proxy_of:
  copies: 1
  family:
  upgradeable: "no"
  admin: "0x019817ad02a31b990433542097be29d97613e8cb"
value:
  usd: 301715
  whose: users
  basis: held
activity:
  txs_90d:
  last:
impact: funds-loss
action: "Once a post-quantum source of randomness exists, name it with setAddr(VRF_COORDINATOR)."
evidence_level: source
checks:
- id: caller
  source: '0x958c41181182e76f221331b2755b77d9e1426a98'
  file: FWAV2.sol
  line: 1647
  has: "if (msg.sender != address(s_vrfCoordinator)) revert OnlyCoordinator();"
  says: the fulfillment is accepted only from the configured coordinator
  for:
  - what
  - evidence-1
  - justification
- id: word
  source: '0x958c41181182e76f221331b2755b77d9e1426a98'
  file: FWAV2.sol
  line: 1684
  has: "meta.randomWord = randomWords[0];"
  says: the coordinator's word is cached per acquisition and later settles it
  for:
  - what
  - evidence-2
- id: switch
  source: '0x958c41181182e76f221331b2755b77d9e1426a98'
  file: FWAV2.sol
  line: 2648
  has: "s_vrfCoordinator = IVRFCoordinatorV2Plus(value);"
  says: the owner re-points the coordinator by the VRF_COORDINATOR setting
  for:
  - action
  - evidence-3
- id: owner
  call: '0x958c41181182e76f221331b2755b77d9e1426a98'
  fn: owner()(address)
  is: '0x000000000000000000000000019817ad02a31b990433542097be29d97613e8cb'
  says: the setting that re-points the coordinator has one known holder
  for:
  - action
- id: whose
  source: '0x958c41181182e76f221331b2755b77d9e1426a98'
  file: FWAV2.sol
  line: 134
  has: "priceEscrowed; // acquisition fee held until the acquisition settles"
  says: the ETH it holds is buyers' escrowed acquisition fees
  for:
  - whose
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
  note: "tools/verify_card.py, another model, from --prepare: Every claim is backed by a re-run check at the block: fulfillment is accepted only from the configured coordinator, the word is cached per acquisition and later settles it, the owner re-points the coordinator by the VRF_COORDINATOR setting, owner() reads one known holder, and the held ETH is buyers' escrowed acquisition fees. The word is fixed by key and request, so a recovered key predicts, not chooses, and can fulfil early. LOW fits the rubric: the fix is one known operator changing a setting to a post-quantum coordinator. Header facts re-read clean."
  claims: "1d2881937febc627bf86658607b4e71a95a2bcc8fae8e90826b010a7a17335eb"
- who: "CPerezz:census-01a28342-StampG, Claude"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: Coordinator-only fulfilment caches the word (FWAV2.sol:1647,1684); setAddr(VRF_COORDINATOR) onlyOwner, locked while acquisitions unsettled (2648); owner read at block."
  claims: "2a5324b74e1b1d9e63527f898dc39afca2470705065ec70d91c40f8b9879dfbe"
related: [vrfcoordinatorv2-5-d7f86b4b-vrf-secp256k1]
---

## What happens

FWAV2 escrows a buyer's acquisition fee, requests a Chainlink v2.5 word, and allocates the NFT listing the word's weighted target selects. A quantum attacker who recovers the oracle's key learns each pending allocation before it settles and can act on it first.

## Evidence

- fulfillRandomWords caches the coordinator's word per acquisition. [FWAV2.sol](https://etherscan.io/address/0x958c41181182e76f221331b2755b77d9e1426a98#code).
- The cached word's weighted target selects the listing the buyer receives. [FWAV2.sol](https://etherscan.io/address/0x958c41181182e76f221331b2755b77d9e1426a98#code).
- The owner can re-point the coordinator without a redeploy. [FWAV2.sol](https://etherscan.io/address/0x958c41181182e76f221331b2755b77d9e1426a98#code).

## Reviewer notes

### Mechanism

rawFulfillRandomWords (line 1646) accepts the word only from s_vrfCoordinator and fulfillRandomWords (line 1654) caches it as meta.randomWord (line 1684); settlement later computes target = word % totalWeight and allocates the listing whose cumulative weight covers the target. The word is fixed by the key and the request, so an attacker holding the oracle key predicts, not chooses; they can also fulfil the request early through the coordinator. setAddr(VRF_COORDINATOR) (line 2635, the branch at 2648) is onlyOwner and requires no unsettled acquisitions. Ruled out: redirecting escrow (the word only picks the listing).

Rated MEDIUM (step 3): the owner's setting can only name another source of randomness, and none with a post-quantum check exists yet (the owner's census session, 2026-12-26).

### Checks

- eth_getCode at block 26,630,000: 24,390 bytes
- EIP-1967, EIP-1822, beacon and ZeppelinOS slots empty; not an EIP-1167 clone
- not a proxy: no DELEGATECALL opcode and no upgradeTo, upgradeToAndCall or upgrade selector
- owner() at block 26,630,000: 0x019817ad02a31b990433542097be29d97613e8cb
- Sourcify/Blockscout/Routescan for 0x958c41181182e76f221331b2755b77d9e1426a98: verified, name FWAV2
- value at block 26,630,000: 209.21 ETH + 1 priced token = $301,715

### History

- 2026-12-15: scaffolded by tools/new_finding.py at block 26630000.

- 2026-12-15: confirmed; the operator question closed - the verified source names no operator; the owner address read at the block is the outreach lead, and the finding does not rest on who holds it.
- 2026-12-26: LOW to MEDIUM (#5330): a setting that can only name something with no post-quantum version yet is not a fix (the owner's census session, 2026-12-26).
