---
id: fwa-b276f62d-vrf-word-foreseen
format: 2
title: FWA allocates listings on a Chainlink VRF word a quantum attacker learns early
status: confirmed
severity: MEDIUM
justification: "A recovered oracle key learns each allocation early; the owner can name another coordinator, but no safe one exists yet."
category: quantum-exposure
pattern: PQ-11
study:
as_of: 2026-12-14
block: 26630000
contract:
  address: "0xb276f62db0ce8ca2ca5bc522695be604521eac1c"
  name: "FWA"
  project:
  label:
  code: verified
  code_url: https://etherscan.io/address/0xb276f62db0ce8ca2ca5bc522695be604521eac1c#code
  proxy_of:
  copies: 1
  family:
  upgradeable: "no"
  admin: "0x019817ad02a31b990433542097be29d97613e8cb"
value:
  usd: 142055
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
  source: '0xb276f62db0ce8ca2ca5bc522695be604521eac1c'
  file: FWA.sol
  line: 1480
  has: "if (msg.sender != address(s_vrfCoordinator)) revert OnlyCoordinator();"
  says: the fulfillment is accepted only from the configured coordinator
  for:
  - what
  - evidence-1
  - justification
- id: word
  source: '0xb276f62db0ce8ca2ca5bc522695be604521eac1c'
  file: FWA.sol
  line: 1657
  has: "uint256 target = randomWord % totalWeight;"
  says: the word's weighted target selects the listing the buyer's fee is settled against
  for:
  - what
  - evidence-2
- id: switch
  source: '0xb276f62db0ce8ca2ca5bc522695be604521eac1c'
  file: FWA.sol
  line: 2325
  has: "s_vrfCoordinator = IVRFCoordinatorV2Plus(value);"
  says: the owner re-points the coordinator by the VRF_COORDINATOR setting
  for:
  - action
  - evidence-3
- id: whose
  source: '0xb276f62db0ce8ca2ca5bc522695be604521eac1c'
  file: FWA.sol
  line: 122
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
  note: "tools/verify_card.py, another model, from --prepare: Every claim is backed by a re-run check at the block: fulfillment is accepted only from the configured coordinator, the word's weighted target selects the listing the buyer's fee settles against, the owner re-points the coordinator by the VRF_COORDINATOR setting, and the held ETH is buyers' escrowed acquisition fees. The word is fixed by key and request, so a recovered key predicts, not chooses. LOW fits the rubric: the fix is one known operator changing a setting to a post-quantum coordinator. Header facts re-read clean."
  claims: "9dcd092cf71575d1e0e5bd4cc1fe54c99a0c5aed9c0912249a695e1c3c10143e"
- who: "CPerezz:census-01a28342-StampG, Claude"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: Chainlink word accepted from the coordinator only (FWA.sol:1480), target = word % totalWeight (1657); setAddr(VRF_COORDINATOR) onlyOwner (2318-2325); no ERC-1271 path involved."
  claims: "1c501b2201ba2ecb4d058d8d6a183360c0da265120a1aa9c09ad8a6ebb81750f"
related: [vrfcoordinatorv2-5-d7f86b4b-vrf-secp256k1]
---

## What happens

FWA escrows a buyer's acquisition fee, requests a Chainlink v2.5 word, and allocates the NFT listing the word's weighted target selects. A quantum attacker who recovers the oracle's key learns each pending allocation before it settles and can act on it first.

## Evidence

- fulfillRandomWords accepts the word only from the configured coordinator. [FWA.sol](https://etherscan.io/address/0xb276f62db0ce8ca2ca5bc522695be604521eac1c#code).
- The word's weighted target selects the listing the buyer receives. [FWA.sol](https://etherscan.io/address/0xb276f62db0ce8ca2ca5bc522695be604521eac1c#code).
- The owner can re-point the coordinator without a redeploy. [FWA.sol](https://etherscan.io/address/0xb276f62db0ce8ca2ca5bc522695be604521eac1c#code).

## Reviewer notes

### Mechanism

rawFulfillRandomWords (line 1479) accepts the word only from s_vrfCoordinator; fulfillRandomWords caches it (meta.randomWord, line 1517) and the later allocation computes target = randomWord % totalWeight (line 1657) over the live listing pool. The word is fixed by the key and the request: prediction, not choice, plus early fulfillment through the coordinator. setAddr(VRF_COORDINATOR) (line 2318, the branch at 2323-2325) is onlyOwner and locks while acquisitions are unsettled. Ruled out: redirecting escrow.

Rated MEDIUM (step 3): the owner's setting can only name another source of randomness, and none with a post-quantum check exists yet (the owner's census session, 2026-12-26).

### Checks

- eth_getCode at block 26,630,000: 21,425 bytes
- EIP-1967, EIP-1822, beacon and ZeppelinOS slots empty; not an EIP-1167 clone
- not a proxy: no DELEGATECALL opcode and no upgradeTo, upgradeToAndCall or upgrade selector
- owner() at block 26,630,000: 0x019817ad02a31b990433542097be29d97613e8cb
- Sourcify/Blockscout/Routescan for 0xb276f62db0ce8ca2ca5bc522695be604521eac1c: verified, name FWA
- value at block 26,630,000: 98.50 ETH + 1 priced token = $142,055

### History

- 2026-12-15: scaffolded by tools/new_finding.py at block 26630000.

- 2026-12-15: confirmed; the operator question closed - the verified source names no operator; the owner address read at the block is the outreach lead, and the finding does not rest on who holds it.
- 2026-12-26: LOW to MEDIUM (#5330): a setting that can only name something with no post-quantum version yet is not a fix (the owner's census session, 2026-12-26).
