---
id: peggedtokenbridgev2-52e4f244-signer-quorum
format: 2
title: Celer's V2 pegged-token bridge mints on keys a quantum computer could forge
status: confirmed
severity: MEDIUM
justification: "Forged SGN keys mint unbacked tokens; each token's owner can move the mint right to a bridge with another check."
category: quantum-exposure
pattern: PQ-5
study:
as_of: 2026-12-13
block: 26620000
contract:
  address: "0x52e4f244f380f8fa51816c8a10a63105dd4de084"
  name: "PeggedTokenBridgeV2"
  project: celer
  label:
  code: verified
  code_url: https://etherscan.io/address/0x52e4f244f380f8fa51816c8a10a63105dd4de084#code
  proxy_of:
  copies: 1
  family:
  upgradeable: "no"
  admin: "0xf380166f8490f24af32bf47d1aa217fba62b6575"
value:
  usd: 0
  whose: users
  basis: held
activity:
  txs_90d:
  last:
impact: funds-loss
action: "Build a bridge that checks post-quantum signatures, and have each token's owner move the mint right to it."
evidence_level: source
checks:
- id: verifier
  source: '0x52e4f244f380f8fa51816c8a10a63105dd4de084'
  file: contracts/pegged-bridge/PeggedTokenBridgeV2.sol
  line: 73
  has: sigsVerifier.verifySigs(abi.encodePacked(domain, _request), _sigs, _signers, _powers);
  says: mint checks the signers' signatures before it decodes the request
  for:
  - what
  - evidence-1
  - justification
- id: immutable
  source: '0x52e4f244f380f8fa51816c8a10a63105dd4de084'
  file: contracts/pegged-bridge/PeggedTokenBridgeV2.sol
  line: 18
  has: ISigsVerifier public immutable sigsVerifier;
  says: the verifier is fixed at deployment and has no setter
  for:
  - what
  - evidence-3
  - justification
  - action
- id: mint
  source: '0x52e4f244f380f8fa51816c8a10a63105dd4de084'
  file: contracts/pegged-bridge/PeggedTokenBridgeV2.sol
  line: 94
  has: IPeggedToken(request.token).mint(request.account, request.amount);
  says: the signed request's token is minted to the account it names
  for:
  - what
  - evidence-1
  - justification
- id: supply
  source: '0x52e4f244f380f8fa51816c8a10a63105dd4de084'
  file: contracts/pegged-bridge/PeggedTokenBridgeV2.sol
  line: 96
  has: supplies[request.token] += request.amount;
  says: each mint adds to the supply the bridge tracks for that token
  for:
  - notes
- id: delay
  source: '0x52e4f244f380f8fa51816c8a10a63105dd4de084'
  file: contracts/pegged-bridge/PeggedTokenBridgeV2.sol
  line: 91
  has: if (delayThreshold > 0 && request.amount > delayThreshold) {
  says: a mint above the token's delay threshold is recorded instead of paid
  for:
  - what
  - notes
- id: delayed
  source: '0x52e4f244f380f8fa51816c8a10a63105dd4de084'
  file: contracts/pegged-bridge/PeggedTokenBridgeV2.sol
  line: 173
  has: function executeDelayedTransfer(bytes32 id) external whenNotPaused {
  says: anyone can execute a recorded mint once the delay has passed
  for:
  - notes
- id: cap
  source: '0x52e4f244f380f8fa51816c8a10a63105dd4de084'
  file: contracts/safeguard/VolumeControl.sol
  line: 45
  has: require(volume <= cap, "volume exceeds cap");
  says: a mint that would pass the token's epoch cap reverts
  for:
  - what
  - notes
- id: governor
  source: '0x52e4f244f380f8fa51816c8a10a63105dd4de084'
  file: contracts/safeguard/VolumeControl.sol
  line: 21
  has: function setEpochVolumeCaps(address[] calldata _tokens, uint256[] calldata _caps) external onlyGovernor {
  says: a governor sets the caps, so the bound is a setting
  for:
  - notes
  - action
- id: verifier-call
  call: '0x52e4f244f380f8fa51816c8a10a63105dd4de084'
  fn: sigsVerifier()(address)
  is: '0x5427fefa711eff984124bfbb1ab6fbf5e3da1820'
  says: it verifies through cBridge's Bridge, which holds the signer set
  for:
  - what
  - evidence-1
  - justification
- id: signers
  logs: '0x5427fefa711eff984124bfbb1ab6fbf5e3da1820'
  topic: '0xf126123539a68393c55697f617e7d1148e371988daed246c2f41da99965a23f8'
  from: 26616918
  to: 26616918
  count: 1
  has: '00000000000000000000000055f4a1bfc655cf55ed325f2338a1dee84f754df200000000000000000000000057c96a00f9ff7b25cb5cf964f1a191be9321b8c8000000000000000000000000954adc74481634b4d278c459853b4e6cc17ae8d200000000000000000000000098e9d288743839e96a8005a6b51c770bbf7788c00000000000000000000000009a66644084108a1bc23a9ccd50d6d63e53098db60000000000000000000000009ac5279013edfec74c5c2976fc831ad0527402e0000000000000000000000000a73b339c3fae27bedf7cb72d9d000b08fc899609000000000000000000000000bfa2f68bf9ad60dc3cfb1cef04730eb7fa251424000000000000000000000000c74acab8c0a340f585d008cb521d64d2554171a8000000000000000000000000cf12dd34d7597d06ff98f85d2b9483d9d5f7d952000000000000000000000000d10c833f4305e1053a64bc738c550381f48104ca000000000000000000000000f4151eebfa1b9c87dd92c8243a18b1baef8c1813'
  says: at block 26,616,918 the signer set became these 12 SGN keys
  for:
  - evidence-2
  - notes
- id: sshash
  call: '0x5427fefa711eff984124bfbb1ab6fbf5e3da1820'
  fn: ssHash()(bytes32)
  is: '0x03162f941ef6ebe5fe83e505c304263662902594b92ed9a4fbab4c1986a1be57'
  says: the stored hash of the signer set at the block
  for:
  - evidence-2
  - notes
- id: quorum
  source: '0x5427fefa711eff984124bfbb1ab6fbf5e3da1820'
  file: Signers.sol
  line: 100
  has: uint256 quorum = (totalPower * 2) / 3 + 1;
  says: a quorum is over two thirds of the total signing power
  for:
  - what
  - evidence-2
  - justification
- id: recover
  source: '0x5427fefa711eff984124bfbb1ab6fbf5e3da1820'
  file: Signers.sol
  line: 106
  has: address signer = _hash.recover(_sigs[i]);
  says: each signature is recovered with ECDSA
  for:
  - what
  - evidence-2
  - justification
- id: reset
  source: '0x5427fefa711eff984124bfbb1ab6fbf5e3da1820'
  file: Signers.sol
  line: 72
  has: function resetSigners(address[] calldata _signers, uint256[] calldata _powers) external onlyOwner {
  says: the owner can install another ECDSA signer set after a notice
  for:
  - evidence-3
  - justification
  - action
- id: owner
  call: '0x5427fefa711eff984124bfbb1ab6fbf5e3da1820'
  fn: owner()(address)
  is: '0xf380166f8490f24af32bf47d1aa217fba62b6575'
  says: the owner is Celer's SimpleGovernance vote contract
  for:
  - evidence-3
  - notes
  - action
- id: notice
  call: '0x5427fefa711eff984124bfbb1ab6fbf5e3da1820'
  fn: noticePeriod()(uint256)
  is: '604800'
  says: a reset needs a seven-day notice
  for:
  - evidence-3
  - action
- id: epoch
  call: '0x52e4f244f380f8fa51816c8a10a63105dd4de084'
  fn: epochLength()(uint256)
  is: '21600'
  says: the volume cap counts over six-hour epochs
  for:
  - notes
- id: delay-period
  call: '0x52e4f244f380f8fa51816c8a10a63105dd4de084'
  fn: delayPeriod()(uint256)
  is: '21600'
  says: a recorded mint can be executed after six hours
  for:
  - notes
- id: cap-woas
  call: '0x52e4f244f380f8fa51816c8a10a63105dd4de084'
  fn: epochVolumeCaps(address)(uint256)
  args:
  - '0x03b4bd7d900defe84098665e3d96dca73a1f608b'
  is: '1000000000000000000000000'
  says: the WOAS pegged token's cap is a million tokens per epoch
  for:
  - notes
- id: cap-ai
  call: '0x52e4f244f380f8fa51816c8a10a63105dd4de084'
  fn: epochVolumeCaps(address)(uint256)
  args:
  - '0x6ab4ce36260f201e4e2391eca2fd7538f71e4131'
  is: '100000000000000000000000'
  says: the AI pegged token's cap is a hundred thousand tokens per epoch
  for:
  - notes
- id: supply-woas
  call: '0x52e4f244f380f8fa51816c8a10a63105dd4de084'
  fn: supplies(address)(uint256)
  args:
  - '0x03b4bd7d900defe84098665e3d96dca73a1f608b'
  is: '144649281595307632648434453'
  says: the bridge has minted all of the WOAS supply it tracks
  for:
  - notes
- id: gov
  source: '0xf380166f8490f24af32bf47d1aa217fba62b6575'
  file: contracts/governed-owner/SimpleGovernance.sol
  line: 10
  has: contract SimpleGovernance {
  says: the Bridge's owner runs Celer's SimpleGovernance vote code
  for:
  - notes
- id: woas-bridgecap
  call: '0x03b4bd7d900defe84098665e3d96dca73a1f608b'
  fn: bridges(address)(uint256,uint256)
  args:
  - '0x52e4f244f380f8fa51816c8a10a63105dd4de084'
  is:
  - '115792089237316195423570985008687907853269984665640564039457584007913129639935'
  - '144649281595307632648434453'
  says: the WOAS token lets this bridge mint up to the maximum, so the token's own cap bounds nothing
  for:
  - notes
- id: woas-owner
  call: '0x03b4bd7d900defe84098665e3d96dca73a1f608b'
  fn: owner()(address)
  is: '0xf380166f8490f24af32bf47d1aa217fba62b6575'
  says: the WOAS token is owned by the same SimpleGovernance
  for:
  - notes
- id: woas-threshold
  call: '0x52e4f244f380f8fa51816c8a10a63105dd4de084'
  fn: delayThresholds(address)(uint256)
  args:
  - '0x03b4bd7d900defe84098665e3d96dca73a1f608b'
  is: '900000000000000000000000'
  says: a WOAS mint above 900,000 tokens waits for the delay
  for:
  - notes
- id: ai-bridgecap
  call: '0x6ab4ce36260f201e4e2391eca2fd7538f71e4131'
  fn: bridges(address)(uint256,uint256)
  args:
  - '0x52e4f244f380f8fa51816c8a10a63105dd4de084'
  is:
  - '115792089237316195423570985008687907853269984665640564039457584007913129639935'
  - '2771787720898141008661383'
  says: the AI token lets this bridge mint up to the maximum, so the token's own cap bounds nothing
  for:
  - notes
- id: ai-owner
  call: '0x6ab4ce36260f201e4e2391eca2fd7538f71e4131'
  fn: owner()(address)
  is: '0xcc2af90e8332ae4ee8733cff5db535aac7545359'
  says: the AI token is owned by 0xcc2af90e, who sets its bridge caps
  for:
  - notes
- id: ai-threshold
  call: '0x52e4f244f380f8fa51816c8a10a63105dd4de084'
  fn: delayThresholds(address)(uint256)
  args:
  - '0x6ab4ce36260f201e4e2391eca2fd7538f71e4131'
  is: '50000000000000000000000'
  says: an AI mint above 50,000 tokens waits for the delay
  for:
  - notes
- id: docs
  ref: https://github.com/celer-network/cBridge-docs-gh/blob/e2a6f9a236556638dfc0e73a4d82403d17f6ba72/reference/contract-addresses.md
  says: Celer's own docs list this address as its V2 pegged-token bridge on Ethereum
  for:
  - project
- id: woas-setter
  source: "0x03b4bd7d900defe84098665e3d96dca73a1f608b"
  file: MultiBridgeToken.sol
  line: 106
  has: "function updateBridgeSupplyCap(address _bridge, uint256 _cap) external onlyOwner {"
  says: "the owner of WOAS decides which bridges may mint it, and how much"
  for: [evidence-3, justification, action, notes]
- id: woas-revoke
  call: "0x03b4bd7d900defe84098665e3d96dca73a1f608b"
  data: "0x4ce2f71a00000000000000000000000052e4f244f380f8fa51816c8a10a63105dd4de0840000000000000000000000000000000000000000000000000000000000000000"
  from: "0xf380166f8490f24af32bf47d1aa217fba62b6575"
  is: "0x"
  says: "its owner can take the mint right from this bridge"
  for: [evidence-3, justification, action, notes]
- id: woas-grant
  call: "0x03b4bd7d900defe84098665e3d96dca73a1f608b"
  data: "0x4ce2f71a000000000000000000000000616161616161616161616161616161616161616100000000000000000000000000000000000000000000d3c21bcecceda1000000"
  from: "0xf380166f8490f24af32bf47d1aa217fba62b6575"
  is: "0x"
  says: "and give it to another bridge"
  for: [evidence-3, justification, action, notes]
- id: woas-stranger
  call: "0x03b4bd7d900defe84098665e3d96dca73a1f608b"
  data: "0x4ce2f71a000000000000000000000000616161616161616161616161616161616161616100000000000000000000000000000000000000000000d3c21bcecceda1000000"
  from: "0x000000000000000000000000000000000000dead"
  reverts: true
  says: "another account cannot"
  for: [notes]
- id: ai-setter
  source: "0x6ab4ce36260f201e4e2391eca2fd7538f71e4131"
  file: MultiBridgeToken.sol
  line: 106
  has: "function updateBridgeSupplyCap(address _bridge, uint256 _cap) external onlyOwner {"
  says: "the owner of AI decides which bridges may mint it, and how much"
  for: [evidence-3, justification, action, notes]
- id: ai-revoke
  call: "0x6ab4ce36260f201e4e2391eca2fd7538f71e4131"
  data: "0x4ce2f71a00000000000000000000000052e4f244f380f8fa51816c8a10a63105dd4de0840000000000000000000000000000000000000000000000000000000000000000"
  from: "0xcc2af90e8332ae4ee8733cff5db535aac7545359"
  is: "0x"
  says: "its owner can take the mint right from this bridge"
  for: [evidence-3, justification, action, notes]
- id: ai-grant
  call: "0x6ab4ce36260f201e4e2391eca2fd7538f71e4131"
  data: "0x4ce2f71a000000000000000000000000616161616161616161616161616161616161616100000000000000000000000000000000000000000000d3c21bcecceda1000000"
  from: "0xcc2af90e8332ae4ee8733cff5db535aac7545359"
  is: "0x"
  says: "and give it to another bridge"
  for: [evidence-3, justification, action, notes]
- id: ai-stranger
  call: "0x6ab4ce36260f201e4e2391eca2fd7538f71e4131"
  data: "0x4ce2f71a000000000000000000000000616161616161616161616161616161616161616100000000000000000000000000000000000000000000d3c21bcecceda1000000"
  from: "0x000000000000000000000000000000000000dead"
  reverts: true
  says: "another account cannot"
  for: [notes]
sources:
- who: "skylenet:T-01a2745a-9d12-759f-8d6d-741ffcc26b7a"
  date: 2026-12-14
  by: ai-assisted
  verdict: reported
reviews:
- who: "casparschwa:T-01a26d95-246f-7196-9e3e-daa632da0b73, Claude (Anthropic)"
  date: 2026-12-14
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: mint calls the immutable sigsVerifier, Bridge 0x5427fefa (ECDSA, two-thirds power), then mints; WOAS and AI let this bridge mint up to the maximum, so only epoch caps bound it"
  claims: "ecd150794e12ac84df04e1960a4b3abff9cfec7006fb64ec1b59e40e7b3704f9"
- who: "parithosh:01a25a43-beea, Claude"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: mint trusts the immutable verifier's ECDSA quorum; the owner or admin of every token it minted can take the mint right away, read by simulated calls; checks hold"
  claims: "a0c8d280eac6e33ae1bc99d996c97c44a95766a9329e04074eb68244d79e391d"
related:
- bridge-5427fefa-signer-quorum
- peggedtokenbridge-16365b45-signer-quorum
- originaltokenvaultv2-7510792a-signer-quorum
---

## What happens

Celer's V2 pegged-token bridge mints a token when signers holding over two thirds of the SGN's power sign the request with ECDSA. A quantum attacker who derives enough signer keys mints unbacked tokens at the holders' expense. Each token's owner decides which bridge may mint.

## Evidence

- [mint](https://etherscan.io/address/0x52e4f244f380f8fa51816c8a10a63105dd4de084#code) checks the SGN signatures through the Bridge, then mints the token and account the signed request names.
- [Signers](https://etherscan.io/address/0x5427fefa711eff984124bfbb1ab6fbf5e3da1820#code) recovers each signature with ECDSA and needs over two thirds of the signing power.
- The [verifier is immutable](https://etherscan.io/address/0x52e4f244f380f8fa51816c8a10a63105dd4de084#code). The owners of [WOAS](https://etherscan.io/address/0x03b4bd7d900defe84098665e3d96dca73a1f608b#code) and [AI](https://etherscan.io/address/0x6ab4ce36260f201e4e2391eca2fd7538f71e4131#code) can take the mint right from this bridge and give it to a new one.

## Reviewer notes

### Mechanism

mint(_request, _sigs, _signers, _powers) builds the domain keccak256(chainid, this, "Mint"), calls the immutable sigsVerifier.verifySigs over (domain, request) and only then decodes the request. The verifier is cBridge's Bridge 0x5427fefa, whose Signers code checks keccak256(signers, powers) against the stored ssHash, recovers each signature with ECDSA and sums the matching powers until over two thirds (Signers.sol 38-123). The bridge then records the mint id, applies the token's epoch volume cap (VolumeControl._updateVolume, cap per token over six-hour epochs), adds the amount to the token's tracked supply and, above the token's delay threshold, records a delayed transfer instead of minting; anyone can execute the delayed transfer after delayPeriod. Caps, thresholds and the delay period are per token and set by a governor. The signer set changes by updateSigners signed by over two thirds of the current power, or by resetSigners from the owner after a notice.

### Checks

- eth_getCode at block 26,620,000: 12,011 bytes; EIP-1967, EIP-1822, beacon and ZeppelinOS slots empty; not a clone; no DELEGATECALL, no upgrade selector
- sigsVerifier() at the block: 0x5427fefa711eff984124bfbb1ab6fbf5e3da1820
- signer set: the SignersUpdated event at block 26,616,918 lists 12 signers whose powers sum to 1,523,786,617,104,638,666,400,122,309; their keccak256 over the padded arrays equals ssHash 0x03162f941ef6ebe5fe83e505c304263662902594b92ed9a4fbab4c1986a1be57 read at the block, so a forged quorum needs over 1,015,857,744,736,425,777,600,081,540 of that power, which the five largest keys alone reach
- the Bridge's owner is SimpleGovernance 0xf380166f; noticePeriod 604,800 seconds and resetTime at its maximum, so no reset is pending
- delays: delayPeriod 21,600 seconds and epochLength 21,600 seconds; WOAS is capped at 1,000,000 tokens per epoch with a threshold of 900,000, AI at 100,000 with a threshold of 50,000; supplies(WOAS) is 144,649,281.60, the same total the WOAS token counts as minted by this bridge; both tokens let this bridge mint up to the maximum, so only the epoch caps bound a forged mint
- value at the block: no ETH and no priced tokens; the pegged tokens it mints are not priced, and the tool's $0 is its holdings only
- Rated MEDIUM (R1): the verifier cannot be changed, but a token's owner ends the forgery for that token by moving the mint right to a new bridge, which has to be built first. Run on a fork at block 26,700,000 for WOAS and AI: this bridge minted before and was refused after, and the new address minted. Holders keep their tokens. Owners of other pegged tokens were not read

### History

- 2026-12-14: scaffolded by tools/new_finding.py at block 26620000 and written from the checks above.
- 2026-12-14: confirmed for #2633: the tokens' own bridge caps, delay thresholds and owners read; MEDIUM kept.
- 2026-12-26: the token owners' control of the mint right named as the fix (#5330). MEDIUM kept.
