---
id: peggedtokenbridge-16365b45-signer-quorum
format: 2
title: Celer's pegged-token bridge mints on keys a quantum computer could forge
status: confirmed
severity: MEDIUM
justification: "Forged SGN keys mint unbacked tokens; each token's owner can move the mint right to a bridge with another check."
category: quantum-exposure
pattern: PQ-5
study:
as_of: 2026-12-13
block: 26620000
contract:
  address: "0x16365b45eb269b5b5dacb34b4a15399ec79b95eb"
  name: "PeggedTokenBridge"
  project: celer
  label:
  code: verified
  code_url: https://etherscan.io/address/0x16365b45eb269b5b5dacb34b4a15399ec79b95eb#code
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
  source: '0x16365b45eb269b5b5dacb34b4a15399ec79b95eb'
  file: contracts/pegged/PeggedTokenBridge.sol
  line: 51
  has: sigsVerifier.verifySigs(abi.encodePacked(domain, _request), _sigs, _signers, _powers);
  says: mint checks the signers' signatures before it decodes the request
  for:
  - what
  - evidence-1
  - justification
- id: immutable
  source: '0x16365b45eb269b5b5dacb34b4a15399ec79b95eb'
  file: contracts/pegged/PeggedTokenBridge.sol
  line: 17
  has: ISigsVerifier public immutable sigsVerifier;
  says: the verifier is fixed at deployment and has no setter
  for:
  - what
  - evidence-3
  - justification
  - action
- id: mint
  source: '0x16365b45eb269b5b5dacb34b4a15399ec79b95eb'
  file: contracts/pegged/PeggedTokenBridge.sol
  line: 71
  has: IPeggedToken(request.token).mint(request.account, request.amount);
  says: the signed request's token is minted to the account it names
  for:
  - what
  - evidence-1
  - justification
- id: delay
  source: '0x16365b45eb269b5b5dacb34b4a15399ec79b95eb'
  file: contracts/pegged/PeggedTokenBridge.sol
  line: 68
  has: if (delayThreshold > 0 && request.amount > delayThreshold) {
  says: a mint above the token's delay threshold is recorded instead of paid
  for:
  - what
  - notes
- id: delayed
  source: '0x16365b45eb269b5b5dacb34b4a15399ec79b95eb'
  file: contracts/pegged/PeggedTokenBridge.sol
  line: 109
  has: function executeDelayedTransfer(bytes32 id) external whenNotPaused {
  says: anyone can execute a recorded mint once the delay has passed
  for:
  - notes
- id: cap
  source: '0x16365b45eb269b5b5dacb34b4a15399ec79b95eb'
  file: contracts/safeguard/VolumeControl.sol
  line: 45
  has: require(volume <= cap, "volume exceeds cap");
  says: a mint that would pass the token's epoch cap reverts
  for:
  - what
  - notes
- id: governor
  source: '0x16365b45eb269b5b5dacb34b4a15399ec79b95eb'
  file: contracts/safeguard/VolumeControl.sol
  line: 21
  has: function setEpochVolumeCaps(address[] calldata _tokens, uint256[] calldata _caps) external onlyGovernor {
  says: a governor sets the caps, so the bound is a setting
  for:
  - notes
  - action
- id: verifier-call
  call: '0x16365b45eb269b5b5dacb34b4a15399ec79b95eb'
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
  call: '0x16365b45eb269b5b5dacb34b4a15399ec79b95eb'
  fn: epochLength()(uint256)
  is: '21600'
  says: the volume cap counts over six-hour epochs
  for:
  - notes
- id: delay-period
  call: '0x16365b45eb269b5b5dacb34b4a15399ec79b95eb'
  fn: delayPeriod()(uint256)
  is: '21600'
  says: a recorded mint can be executed after six hours
  for:
  - notes
- id: cap-aelin
  call: '0x16365b45eb269b5b5dacb34b4a15399ec79b95eb'
  fn: epochVolumeCaps(address)(uint256)
  args:
  - '0xa9c125bf4c8bb26f299c00969532b66732b1f758'
  is: '5000000000000000000'
  says: the AELIN pegged token's cap is five tokens per epoch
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
- id: aelin-bridgecap
  call: '0xa9c125bf4c8bb26f299c00969532b66732b1f758'
  fn: bridges(address)(uint256,uint256)
  args:
  - '0x16365b45eb269b5b5dacb34b4a15399ec79b95eb'
  is:
  - '115792089237316195423570985008687907853269984665640564039457584007913129639935'
  - '5247297222335790557'
  says: the AELIN token lets this bridge mint up to the maximum, so the token's own cap bounds nothing
  for:
  - notes
- id: aelin-owner
  call: '0xa9c125bf4c8bb26f299c00969532b66732b1f758'
  fn: owner()(address)
  is: '0xf380166f8490f24af32bf47d1aa217fba62b6575'
  says: the AELIN token is owned by the same SimpleGovernance
  for:
  - notes
- id: aelin-threshold
  call: '0x16365b45eb269b5b5dacb34b4a15399ec79b95eb'
  fn: delayThresholds(address)(uint256)
  args:
  - '0xa9c125bf4c8bb26f299c00969532b66732b1f758'
  is: '3000000000000000000'
  says: an AELIN mint above three tokens waits for the delay
  for:
  - notes
- id: docs
  ref: https://github.com/celer-network/cBridge-docs-gh/blob/e2a6f9a236556638dfc0e73a4d82403d17f6ba72/reference/contract-addresses.md
  says: Celer's own docs list this address as its pegged-token bridge on Ethereum
  for:
  - project
- id: aelin-setter
  source: "0xa9c125bf4c8bb26f299c00969532b66732b1f758"
  file: MultiBridgeToken.sol
  line: 51
  has: "function updateBridgeSupplyCap(address _bridge, uint256 _cap) external onlyOwner {"
  says: "the owner of AELIN decides which bridges may mint it, and how much"
  for: [evidence-3, justification, action, notes]
- id: aelin-revoke
  call: "0xa9c125bf4c8bb26f299c00969532b66732b1f758"
  data: "0x4ce2f71a00000000000000000000000016365b45eb269b5b5dacb34b4a15399ec79b95eb0000000000000000000000000000000000000000000000000000000000000000"
  from: "0xf380166f8490f24af32bf47d1aa217fba62b6575"
  is: "0x"
  says: "its owner can take the mint right from this bridge"
  for: [evidence-3, justification, action, notes]
- id: aelin-grant
  call: "0xa9c125bf4c8bb26f299c00969532b66732b1f758"
  data: "0x4ce2f71a000000000000000000000000616161616161616161616161616161616161616100000000000000000000000000000000000000000000d3c21bcecceda1000000"
  from: "0xf380166f8490f24af32bf47d1aa217fba62b6575"
  is: "0x"
  says: "and give it to another bridge"
  for: [evidence-3, justification, action, notes]
- id: aelin-stranger
  call: "0xa9c125bf4c8bb26f299c00969532b66732b1f758"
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
  note: "tools/verify_card.py, another model, from --prepare: mint calls the immutable sigsVerifier, Bridge 0x5427fefa, whose Signers recover ECDSA over a two-thirds power quorum, then mints the request's token; the AELIN token caps this bridge at the maximum"
  claims: "ec92edb1e6b3398a8ab7fdacb29dc445f59cc7dae72a10870d6eb1c94bbe091b"
- who: "parithosh:01a25a43-beea, Claude"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: mint trusts the immutable verifier's ECDSA quorum; the owner of every token it minted can take the mint right away, read by simulated calls; checks hold"
  claims: "1d17d080afc4d99cda23cd928b7cac912ad8c30ecca095da8578b494b0735fc4"
related:
- bridge-5427fefa-signer-quorum
- originaltokenvault-b37d31b2-signer-quorum
- originaltokenvaultv2-7510792a-signer-quorum
---

## What happens

Celer's pegged-token bridge mints a token when signers holding over two thirds of the SGN's signing power sign the request with ECDSA. A quantum attacker who derives enough signer keys mints unbacked tokens at the holders' expense. Each token's owner decides which bridge may mint.

## Evidence

- [mint](https://etherscan.io/address/0x16365b45eb269b5b5dacb34b4a15399ec79b95eb#code) checks the SGN signatures through the Bridge, then mints the token and account the signed request names.
- [Signers](https://etherscan.io/address/0x5427fefa711eff984124bfbb1ab6fbf5e3da1820#code) recovers each signature with ECDSA and needs over two thirds of the signing power.
- The [verifier is immutable](https://etherscan.io/address/0x16365b45eb269b5b5dacb34b4a15399ec79b95eb#code). The owner of [AELIN](https://etherscan.io/address/0xa9c125bf4c8bb26f299c00969532b66732b1f758#code), Celer's governance, can take the mint right from this bridge and give it to a new one.

## Reviewer notes

### Mechanism

mint(_request, _sigs, _signers, _powers) builds the domain keccak256(chainid, this, "Mint"), calls the immutable sigsVerifier.verifySigs over (domain, request) and only then decodes the request. The verifier is cBridge's Bridge 0x5427fefa, whose Signers code checks keccak256(signers, powers) against the stored ssHash, recovers each signature with ECDSA and sums the matching powers until over two thirds (Signers.sol 38-123). The bridge then records the mint id, applies the token's epoch volume cap (VolumeControl._updateVolume, cap per token over six-hour epochs) and, above the token's delay threshold, records a delayed transfer instead of minting; anyone can execute the delayed transfer after delayPeriod. Caps, thresholds and the delay period are per token and set by a governor. The signer set changes by updateSigners signed by over two thirds of the current power, or by resetSigners from the owner after a notice.

### Checks

- eth_getCode at block 26,620,000: 10,983 bytes; EIP-1967, EIP-1822, beacon and ZeppelinOS slots empty; not a clone; no DELEGATECALL, no upgrade selector
- sigsVerifier() at the block: 0x5427fefa711eff984124bfbb1ab6fbf5e3da1820
- signer set: the SignersUpdated event at block 26,616,918 lists 12 signers whose powers sum to 1,523,786,617,104,638,666,400,122,309; their keccak256 over the padded arrays equals ssHash 0x03162f941ef6ebe5fe83e505c304263662902594b92ed9a4fbab4c1986a1be57 read at the block, so a forged quorum needs over 1,015,857,744,736,425,777,600,081,540 of that power, which the five largest keys alone reach
- the Bridge's owner is SimpleGovernance 0xf380166f; noticePeriod 604,800 seconds and resetTime at its maximum, so no reset is pending
- delays: delayPeriod 21,600 seconds and epochLength 21,600 seconds; the AELIN pegged token's cap is five tokens per epoch with a threshold of three; the AELIN token's own cap on this bridge's mints is the maximum, so only the epoch cap bounds a forged mint
- value at the block: no ETH and no priced tokens; the pegged tokens it mints are not priced, and the tool's $0 is its holdings only
- Separate issues on the verifier: the Bridge's own card and the two vaults' cards, named in related
- Rated MEDIUM (R1): the verifier cannot be changed, but a token's owner ends the forgery for that token by moving the mint right to a new bridge, which has to be built first. Run on a fork at block 26,700,000 for AELIN: this bridge minted before and was refused after, and the new address minted. Holders keep their tokens. Owners of other pegged tokens were not read

### History

- 2026-12-14: scaffolded by tools/new_finding.py at block 26620000 and written from the checks above.
- 2026-12-14: confirmed for #2633: the tokens' own bridge caps, delay thresholds and owners read; MEDIUM kept.
- 2026-12-26: the token owners' control of the mint right named as the fix (#5330). MEDIUM kept.
