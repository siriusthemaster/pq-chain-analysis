---
id: fwaclonevrfservice-a4adfc35-vrf-word-foreseen
format: 2
title: FWA's clone VRF service caches each pool's word a quantum attacker learns early
status: confirmed
severity: MEDIUM
justification: "A recovered oracle key learns each pool's word early; the setting here can name only another Chainlink key."
category: quantum-exposure
pattern: PQ-11
study:
as_of: 2026-12-14
block: 26630000
contract:
  address: "0xa4adfc35db18326efb3b5d9bf66a8103ec2d5ee2"
  name: "FWACloneVRFService"
  project:
  label:
  code: verified
  code_url: https://etherscan.io/address/0xa4adfc35db18326efb3b5d9bf66a8103ec2d5ee2#code
  proxy_of:
  copies: 1
  family:
  upgradeable: "no"
  admin: "0xf5a3a153164791ab579c3d9ba5dbecf7cdfd300c"
value:
  usd: 15663
  whose: operator
  basis: held
activity:
  txs_90d:
  last:
impact: funds-loss
action: "Once a post-quantum source of randomness exists, build a service that uses it and register the pools there."
evidence_level: source
checks:
- id: store
  source: '0xa4adfc35db18326efb3b5d9bf66a8103ec2d5ee2'
  file: FWACloneVRFService.sol
  line: 487
  has: "storedRandomWord[requestId] = randomWords[0];"
  says: the service caches the coordinator's word per request and delivers it to the asking pool
  for:
  - what
  - evidence-1
  - justification
- id: rotate
  source: '0xa4adfc35db18326efb3b5d9bf66a8103ec2d5ee2'
  file: FWACloneVRFService.sol
  line: 673
  has: "approvedVrfKeyHash = newKeyHash;"
  says: the factory rotates the gas lane for a coordinator migration
  for:
  - action
  - evidence-2
- id: whose
  source: '0xa4adfc35db18326efb3b5d9bf66a8103ec2d5ee2'
  file: FWACloneVRFService.sol
  line: 80
  has: "mapping(address pool => uint256 outstanding) public coordinatorOutstandingFor;"
  says: the ETH it holds tracks request liabilities of the registered clone pools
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
  note: "tools/verify_card.py, another model, from --prepare: Every claim is backed by a re-run check at the block: the service caches the coordinator's word per request and delivers it to the asking pool, and the factory rotates the approved gas lane for a coordinator migration, with owner() reading one known holder. The word is fixed by key and request, so a recovered key predicts, not chooses, and can deliver early. LOW fits the rubric: the fix is the known operator changing a setting to a post-quantum lane. whose=operator holds up: the outstanding accounting runs between the operator's own factory, service and clone pools, and no end user claims the balance directly. Header facts re-read clean."
  claims: "75ed6ca736f07de33514652a830d72cdfc1e76f20248eef161bc994a69f0a579"
- who: "CPerezz:census-01a28342-StampG, Claude"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: Coordinator-only fulfilment stores the word (FWACloneVRFService.sol:487); setVrfKeyHash onlyFactory (660-673) requires the same coordinator, so no PQ source can be named; no dollar claim beyond header."
  claims: "7a1a8811cb96a4cafbda5e7b841451bb6742677322e21697de18761de873e9a9"
related: [vrfcoordinatorv2-5-d7f86b4b-vrf-secp256k1]
---

## What happens

The service requests Chainlink v2.5 words for FWA-family clone pools, caches each word and delivers it to the pool that asked. A quantum attacker who recovers the oracle's key learns each pool's word before delivery and can act on the allocation it selects.

## Evidence

- fulfillRandomWords caches the word per request and attempts delivery. [FWACloneVRFService.sol](https://etherscan.io/address/0xa4adfc35db18326efb3b5d9bf66a8103ec2d5ee2#code).
- The factory can rotate the gas lane after an official coordinator migration. [FWACloneVRFService.sol](https://etherscan.io/address/0xa4adfc35db18326efb3b5d9bf66a8103ec2d5ee2#code).

## Reviewer notes

### Mechanism

Registered pools prepare credits, then requestRandomWords (line 410) converts one credit into one coordinator liability and requests against the approved key hash; fulfillRandomWords (line 475) accepts the word from the coordinator only, stores it (line 487) and calls _attemptDelivery; anyone can retry delivery (deliverRandomness, line 498). The word is fixed by key and request: prediction, not choice. setVrfKeyHash (line 660, the write at 673) is onlyFactory and requires the factory's config to name the same coordinator, prepared for Chainlink's own migration path. Ruled out: the service reordering or altering a stored word.

Rated MEDIUM (step 3): setVrfKeyHash names another key of the same Chainlink coordinator, which checks secp256k1 proofs. A post-quantum source has to exist, and be built in, first (the owner's census session, 2026-12-26).

### Checks

- eth_getCode at block 26,630,000: 15,687 bytes
- EIP-1967, EIP-1822, beacon and ZeppelinOS slots empty; not an EIP-1167 clone
- not a proxy: no DELEGATECALL opcode and no upgradeTo, upgradeToAndCall or upgrade selector
- owner() at block 26,630,000: 0xf5a3a153164791ab579c3d9ba5dbecf7cdfd300c
- Sourcify/Blockscout/Routescan for 0xa4adfc35db18326efb3b5d9bf66a8103ec2d5ee2: verified, name FWACloneVRFService
- value at block 26,630,000: 10.86 ETH + 0 priced tokens = $15,663

### History

- 2026-12-15: scaffolded by tools/new_finding.py at block 26630000.

- 2026-12-15: confirmed; the operator question closed - the verified source names no operator; the owner address read at the block is the outreach lead, and the finding does not rest on who holds it.
- 2026-12-26: LOW to MEDIUM (#5330): a setting that can only name something with no post-quantum version yet is not a fix (the owner's census session, 2026-12-26).
