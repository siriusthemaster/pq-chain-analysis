---
id: commitstore-e4167750-ocr-don-ecdsa-signers
format: 2
title: Chainlink CCIP CommitStore accepts commit reports a quantum attacker could forge
status: confirmed
severity: LOW
justification: "Six forged signer keys release pooled tokens; one router setting closes this old lane, and a newer one serves the chain."
category: quantum-exposure
pattern: PQ-5
study: top-callers-classification
as_of: 2026-12-24
block: 26700000
contract:
  address: '0xe41677500b425999cb4133950ca3ab79ea7470a6'
  name: CommitStore
  project: chainlink
  code: verified
  code_url: https://etherscan.io/address/0xe41677500b425999cb4133950ca3ab79ea7470a6#code
  copies: 1
  upgradeable: 'no'
  admin: '0x44835bbba9d40deda9b64858095ecfb2693c9449'
value:
  usd: 25887094
  whose: users
  basis: escrow
activity:
  txs_90d: 31
impact: funds-loss
action: "Take this off-ramp off the CCIP Router: the newer lane already serves this chain."
evidence_level: executed
checks:
- id: s-root
  source: '0xe41677500b425999cb4133950ca3ab79ea7470a6'
  file: src/v0.8/ccip/CommitStore.sol
  has: s_roots[report.merkleRoot] = block.timestamp;
  line: 231
  says: Accepted reports store a Merkle root.
  for:
  - evidence-3
  - what
- id: s-price
  source: '0xe41677500b425999cb4133950ca3ab79ea7470a6'
  file: src/v0.8/ccip/CommitStore.sol
  has: IPriceRegistry(s_dynamicConfig.priceRegistry).updatePrices(report.priceUpdates);
  line: 207
  says: Accepted reports update prices.
  for:
  - what
- id: ecrecover
  source: '0xe41677500b425999cb4133950ca3ab79ea7470a6'
  file: src/v0.8/ccip/ocr/OCR2Base.sol
  line: 256
  has: address signer = ecrecover(h, uint8(rawVs[i]) + 27, rs[i], ss[i]);
  says: each commit report signature is recovered with ecrecover
  for:
  - what
  - evidence-1
  - justification
- id: signer-role
  source: '0xe41677500b425999cb4133950ca3ab79ea7470a6'
  file: src/v0.8/ccip/ocr/OCR2Base.sol
  line: 260
  has: if (oracle.role != Role.Signer) revert UnauthorizedSigner();
  says: each recovered address must be a configured signer
  for:
  - what
  - evidence-1
- id: f-plus-one
  source: '0xe41677500b425999cb4133950ca3ab79ea7470a6'
  file: src/v0.8/ccip/ocr/OCR2Base.sol
  line: 228
  has: expectedNumSignatures = configInfo.f + 1;
  says: a report needs f+1 signatures
  for:
  - what
  - evidence-1
- id: not-unique
  source: '0xe41677500b425999cb4133950ca3ab79ea7470a6'
  file: src/v0.8/ccip/CommitStore.sol
  line: 92
  has: OCR2Base(false)
  says: the commit store uses the f+1 rule, not the unique-reports rule
  for:
  - what
  - evidence-1
- id: transmitter
  source: '0xe41677500b425999cb4133950ca3ab79ea7470a6'
  file: src/v0.8/ccip/ocr/OCR2Base.sol
  line: 237
  has: if (!(transmitter.role == Role.Transmitter && msg.sender == s_transmitters[transmitter.index])) {
  says: the report must be sent by a configured transmitter
  for:
  - what
- id: f-n
  storage: '0xe41677500b425999cb4133950ca3ab79ea7470a6'
  slot: '0x3'
  is: '0x0000000000000000000000000000000000000000000000000000000000001005'
  says: the config holds f = 5 and n = 16, so 6 of 16 signers sign a report
  for:
  - what
  - evidence-1
  - justification
- id: signers
  storage: '0xe41677500b425999cb4133950ca3ab79ea7470a6'
  slot: '0x6'
  is: '0x0000000000000000000000000000000000000000000000000000000000000010'
  says: 16 signers are configured
  for:
  - what
  - evidence-1
- id: transmitters
  storage: '0xe41677500b425999cb4133950ca3ab79ea7470a6'
  slot: '0x7'
  is: '0x0000000000000000000000000000000000000000000000000000000000000010'
  says: 16 transmitters are configured
  for:
  - what
- id: signer-eoa
  code: '0x08eaee68e44caae09aa94367181470d92946310e'
  is: empty
  says: a configured signer, 0x08eaee68, is an account without code
  for:
  - notes
- id: live
  call: '0xe41677500b425999cb4133950ca3ab79ea7470a6'
  fn: isUnpausedAndNotCursed()(bool)
  is: true
  says: the commit store is neither paused nor cursed for its source chain, so reports are taken
  for:
  - what
  - notes
- id: source-chain
  call: '0xe41677500b425999cb4133950ca3ab79ea7470a6'
  fn: getStaticConfig()((uint64,uint64,address,address))
  is:
  - 5009297550715157269
  - 6916147374840168594
  - '0x02b60267bceeafdc45005e0fa0dd783efebc9f1b'
  - '0x411de17f12d1a34ecc7f45f49844626267c75e81'
  says: the commit store takes roots from source chain 6916147374840168594 and asks the risk network proxy 0x411de17f
  for:
  - what
  - notes
- id: verify-blessed
  source: '0xe41677500b425999cb4133950ca3ab79ea7470a6'
  file: src/v0.8/ccip/CommitStore.sol
  line: 178
  has: if (!isBlessed(root)) {
  says: a root counts only if the risk network blesses it
  for:
  - evidence-2
  - notes
- id: arm
  call: '0x411de17f12d1a34ecc7f45f49844626267c75e81'
  fn: getARM()(address)
  is: '0x0b047953451a207743fb62541b21199b95190602'
  says: the risk network proxy points at 0x0b047953
  for:
  - evidence-2
- id: always-blessed
  source: '0x0b047953451a207743fb62541b21199b95190602'
  file: RMN.sol
  lines:
  - 133
  - 137
  has: external pure override returns (bool) { return true; }
  says: that risk network answers every blessing query with true
  for:
  - what
  - evidence-2
  - justification
- id: blessed-now
  call: '0x411de17f12d1a34ecc7f45f49844626267c75e81'
  fn: isBlessed((address,bytes32))(bool)
  args:
  - - '0xe41677500b425999cb4133950ca3ab79ea7470a6'
    - '0x1111111111111111111111111111111111111111111111111111111111111111'
  is: true
  says: an arbitrary root is reported blessed at the block
  for:
  - what
  - evidence-2
- id: not-paused
  call: '0xe41677500b425999cb4133950ca3ab79ea7470a6'
  fn: paused()(bool)
  is: false
  says: the commit store is not paused
  for:
  - notes
- id: offramp-store
  call: '0x9a3ed7007809cfd666999e439076b4ce4120528d'
  fn: getStaticConfig()((address,uint64,uint64,address,address,address,address))
  is:
  - '0xe41677500b425999cb4133950ca3ab79ea7470a6'
  - 5009297550715157269
  - 6916147374840168594
  - '0x02b60267bceeafdc45005e0fa0dd783efebc9f1b'
  - '0x0000000000000000000000000000000000000000'
  - '0x411de17f12d1a34ecc7f45f49844626267c75e81'
  - '0xb22764f98dd05c789929716d677382df22c05cb6'
  says: the off-ramp 0x9a3ed700 executes messages against this commit store
  for:
  - what
  - notes
- id: router
  call: '0x80226fc0ee2b096224eeac085bb9a8cba1146f7d'
  fn: isOffRamp(uint64,address)(bool)
  args:
  - '6916147374840168594'
  - '0x9a3ed7007809cfd666999e439076b4ce4120528d'
  is: true
  says: the CCIP Router accepts that off-ramp for this source chain
  for:
  - what
  - notes
- id: manual
  source: '0x9a3ed7007809cfd666999e439076b4ce4120528d'
  file: ccip/offRamp/EVM2EVMOffRamp.sol
  line: 337
  has: (block.timestamp - timestampCommitted) > s_dynamicConfig.permissionLessExecutionThresholdSeconds;
  says: anyone may execute a committed message once the threshold has passed
  for:
  - what
  - notes
- id: threshold
  call: '0x9a3ed7007809cfd666999e439076b4ce4120528d'
  data: '0x7437ff9f'
  is: '0x00000000000000000000000000000000000000000000000000000000000002580000000000000000000000000000000000000000000000000000000000007530000000000000000000000000000000000000000000000000000000000000000100000000000000000000000080226fc0ee2b096224eeac085bb9a8cba1146f7d0000000000000000000000008c9b2efb7c64c394119270bfece7f54763b958ad'
  says: the off-ramp threshold is 600 seconds (its first word)
  for:
  - what
  - notes
- id: owner
  call: '0xe41677500b425999cb4133950ca3ab79ea7470a6'
  fn: owner()(address)
  is: '0x44835bbba9d40deda9b64858095ecfb2693c9449'
  says: the owner is 0x44835bbb, which sets signers and transmitters
  for:
  - action
  - notes
- id: owner-delay
  call: '0x44835bbba9d40deda9b64858095ecfb2693c9449'
  fn: getMinDelay()(uint256)
  is: 10800
  says: the owner is a timelock with a three-hour minimum delay
  for:
  - notes
- id: offramp-limit
  call: '0x9a3ed7007809cfd666999e439076b4ce4120528d'
  fn: currentRateLimiterState()((uint128,uint32,bool,uint128,uint128))
  is:
  - 0
  - 1798112471
  - false
  - 0
  - 0
  says: the off-ramp's own aggregate rate limit is off
  for:
  - notes
- id: rmn-version
  call: '0x0b047953451a207743fb62541b21199b95190602'
  fn: typeAndVersion()(string)
  is: RMN 2.1.0
  says: the risk network is RMN 2.1.0
  for:
  - notes
- id: "held-1b74"
  call: "0x514910771af9ca656af840dff83e8264ecf986ca"
  fn: "balanceOf(address)(uint256)"
  args: ["0x1b7492c3bd23a4adb448710e4275ff14a5288932"]
  is: 317696891154022012738809
  says: "the LINK pool holds 317,697 LINK"
  for: [what, evidence-3, justification, notes, whose]
- id: "registry-1b74"
  call: "0xb22764f98dd05c789929716d677382df22c05cb6"
  fn: "getPool(address)(address)"
  args: ["0x514910771af9ca656af840dff83e8264ecf986ca"]
  is: "0x1b7492c3bd23a4adb448710e4275ff14a5288932"
  says: "the token registry names that pool for LINK"
  for: [notes]
- id: "limit-1b74"
  call: "0x1b7492c3bd23a4adb448710e4275ff14a5288932"
  data: "0xaf58d59f0000000000000000000000000000000000000000000000005ffb1764e3994092"
  is: "0x000000000000000000000000000000000000000000000a968163f0a57b400000000000000000000000000000000000000000000000000000000000006b2d04d70000000000000000000000000000000000000000000000000000000000000001000000000000000000000000000000000000000000000a968163f0a57b400000000000000000000000000000000000000000000000000000404110781e0f0000"
  says: "its limit for that chain lets out 50,000 LINK now and refills 400,032 a day"
  for: [what, evidence-3, justification, notes, whose]
- id: "release-1b74"
  call: "0x1b7492c3bd23a4adb448710e4275ff14a5288932"
  data: "0x39077537000000000000000000000000000000000000000000000000000000000000002000000000000000000000000000000000000000000000000000000000000001000000000000000000000000000000000000000000000000005ffb1764e3994092000000000000000000000000000000000000000000000000000000000000dead000000000000000000000000000000000000000000000a968163f0a57b400000000000000000000000000000514910771af9ca656af840dff83e8264ecf986ca0000000000000000000000000000000000000000000000000000000000000140000000000000000000000000000000000000000000000000000000000000018000000000000000000000000000000000000000000000000000000000000001a00000000000000000000000000000000000000000000000000000000000000020111111111111111111111111111111111111111111111111111111111111111100000000000000000000000000000000000000000000000000000000000000200000000000000000000000004f94f32a22d31b51e1574d28fffa9d33b0a5a73300000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000"
  from: "0x9a3ed7007809cfd666999e439076b4ce4120528d"
  is: "0x000000000000000000000000000000000000000000000a968163f0a57b400000"
  says: "on the off-ramp's word the pool pays 50,000 LINK to an account it names"
  for: [what, evidence-3, justification, notes, whose]
- id: "held-3a2e"
  call: "0xae78736cd615f374d3085123a210448e74fc6393"
  fn: "balanceOf(address)(uint256)"
  args: ["0x3a2ea8bae01410425d01c2c5f488e4777daa54df"]
  is: 43239119136523079837
  says: "the rETH pool holds 43 rETH"
  for: [what, evidence-3, justification, notes, whose]
- id: "registry-3a2e"
  call: "0xb22764f98dd05c789929716d677382df22c05cb6"
  fn: "getPool(address)(address)"
  args: ["0xae78736cd615f374d3085123a210448e74fc6393"]
  is: "0x3a2ea8bae01410425d01c2c5f488e4777daa54df"
  says: "the token registry names that pool for rETH"
  for: [notes]
- id: "limit-3a2e"
  call: "0x3a2ea8bae01410425d01c2c5f488e4777daa54df"
  data: "0xaf58d59f0000000000000000000000000000000000000000000000005ffb1764e3994092"
  is: "0x00000000000000000000000000000000000000000000006194049f30f7200000000000000000000000000000000000000000000000000000000000006b2d04d7000000000000000000000000000000000000000000000000000000000000000100000000000000000000000000000000000000000000006194049f30f720000000000000000000000000000000000000000000000000000000148f3eef50b000"
  says: "its limit for that chain lets out 1,800 rETH now and refills 500 a day"
  for: [what, evidence-3, justification, notes, whose]
- id: "release-3a2e"
  call: "0x3a2ea8bae01410425d01c2c5f488e4777daa54df"
  data: "0x39077537000000000000000000000000000000000000000000000000000000000000002000000000000000000000000000000000000000000000000000000000000001000000000000000000000000000000000000000000000000005ffb1764e3994092000000000000000000000000000000000000000000000000000000000000dead000000000000000000000000000000000000000000000002581035c39540d09d000000000000000000000000ae78736cd615f374d3085123a210448e74fc63930000000000000000000000000000000000000000000000000000000000000140000000000000000000000000000000000000000000000000000000000000018000000000000000000000000000000000000000000000000000000000000001a0000000000000000000000000000000000000000000000000000000000000002011111111111111111111111111111111111111111111111111111111111111110000000000000000000000000000000000000000000000000000000000000020000000000000000000000000cd4ee1110707d79704d6881a4fef158e5fdb334b00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000"
  from: "0x9a3ed7007809cfd666999e439076b4ce4120528d"
  is: "0x000000000000000000000000000000000000000000000002581035c39540d09d"
  says: "on the off-ramp's word the pool pays 43 rETH to an account it names"
  for: [what, evidence-3, justification, notes, whose]
- id: "box-3c59"
  call: "0x8481657529cdfbf4a8a6fe240bf556ccaf935f5b"
  fn: "getLockBox(uint64)(address)"
  args: ["6916147374840168594"]
  is: "0x3c59ab731a7d34d4ea293f343710555db967e2da"
  says: "the WETH pool keeps its tokens in the lock box 0x3c59ab73"
  for: [what, evidence-3, justification, notes, whose]
- id: "held-3c59"
  call: "0xc02aaa39b223fe8d0a0e5c4f27ead9083c756cc2"
  fn: "balanceOf(address)(uint256)"
  args: ["0x3c59ab731a7d34d4ea293f343710555db967e2da"]
  is: 14848184050971026028330
  says: "that box holds 14,848 WETH"
  for: [what, evidence-3, justification, notes, whose]
- id: "limit-3c59"
  call: "0x8481657529cdfbf4a8a6fe240bf556ccaf935f5b"
  data: "0x2422ac450000000000000000000000000000000000000000000000005ffb1764e39940920000000000000000000000000000000000000000000000000000000000000000"
  is: "0x0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000006b2d04d70000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000006b2d04d7000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000"
  says: "its inbound limit for that chain is off"
  for: [what, evidence-3, justification, notes, whose]
- id: "release-3c59"
  call: "0x8481657529cdfbf4a8a6fe240bf556ccaf935f5b"
  data: "0x39077537000000000000000000000000000000000000000000000000000000000000002000000000000000000000000000000000000000000000000000000000000001000000000000000000000000000000000000000000000000005ffb1764e3994092000000000000000000000000000000000000000000000000000000000000dead000000000000000000000000000000000000000000000324ebf2954eb492772a000000000000000000000000c02aaa39b223fe8d0a0e5c4f27ead9083c756cc20000000000000000000000000000000000000000000000000000000000000140000000000000000000000000000000000000000000000000000000000000018000000000000000000000000000000000000000000000000000000000000001a000000000000000000000000000000000000000000000000000000000000000201111111111111111111111111111111111111111111111111111111111111111000000000000000000000000000000000000000000000000000000000000002000000000000000000000000016d313bd248bf3a9513719c1a9d188fe7ff65cf800000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000"
  from: "0x9a3ed7007809cfd666999e439076b4ce4120528d"
  is: "0x000000000000000000000000000000000000000000000324ebf2954eb492772a"
  says: "on the off-ramp's word the pool pays 14,848 WETH from the box to an account it names"
  for: [what, evidence-3, justification, notes, whose]
- id: "box-04de"
  call: "0xd69c2e9aafa500f66275740750ce43c16302aa74"
  fn: "getLockBox(uint64)(address)"
  args: ["6916147374840168594"]
  is: "0x04de7c86776ee8773927748daf4f3f565e2cee80"
  says: "the WBTC pool keeps its tokens in the lock box 0x04de7c86"
  for: [notes, whose]
- id: "held-04de"
  call: "0x2260fac5e5542a773aa44fbcfedf7c193bc2c599"
  fn: "balanceOf(address)(uint256)"
  args: ["0x04de7c86776ee8773927748daf4f3f565e2cee80"]
  is: 306149211
  says: "that box holds 3.06 WBTC"
  for: [notes, whose]
- id: "limit-04de"
  call: "0xd69c2e9aafa500f66275740750ce43c16302aa74"
  data: "0x2422ac450000000000000000000000000000000000000000000000005ffb1764e39940920000000000000000000000000000000000000000000000000000000000000000"
  is: "0x00000000000000000000000000000000000000000000000000000000e14e3900000000000000000000000000000000000000000000000000000000006b2d04d7000000000000000000000000000000000000000000000000000000000000000100000000000000000000000000000000000000000000000000000000e14e3900000000000000000000000000000000000000000000000000000000000000aae600000000000000000000000000000000000000000000000000000000fa56ea00000000000000000000000000000000000000000000000000000000006b2d04d7000000000000000000000000000000000000000000000000000000000000000100000000000000000000000000000000000000000000000000000000fa56ea00000000000000000000000000000000000000000000000000000000000000bde2"
  says: "its limit for that chain lets out 42.00 WBTC now and refills 42.00 a day"
  for: [notes]
- id: "release-04de"
  call: "0xd69c2e9aafa500f66275740750ce43c16302aa74"
  data: "0x39077537000000000000000000000000000000000000000000000000000000000000002000000000000000000000000000000000000000000000000000000000000001000000000000000000000000000000000000000000000000005ffb1764e3994092000000000000000000000000000000000000000000000000000000000000dead00000000000000000000000000000000000000000000000000000000123f775b0000000000000000000000002260fac5e5542a773aa44fbcfedf7c193bc2c5990000000000000000000000000000000000000000000000000000000000000140000000000000000000000000000000000000000000000000000000000000018000000000000000000000000000000000000000000000000000000000000001a000000000000000000000000000000000000000000000000000000000000000201111111111111111111111111111111111111111111111111111111111111111000000000000000000000000000000000000000000000000000000000000002000000000000000000000000057c6e9e48476b4d08ceac0ba885d34f7de71f32300000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000"
  from: "0x9a3ed7007809cfd666999e439076b4ce4120528d"
  is: "0x00000000000000000000000000000000000000000000000000000000123f775b"
  says: "on the off-ramp's word the pool pays 3.06 WBTC from the box to an account it names"
  for: [notes, whose]
- id: "close-lane"
  call: "0x80226fc0ee2b096224eeac085bb9a8cba1146f7d"
  fn: "applyRampUpdates((uint64,address)[],(uint64,address)[],(uint64,address)[])()"
  args: [[], [["6916147374840168594", "0x9a3ed7007809cfd666999e439076b4ce4120528d"]], []]
  from: "0x44835bbba9d40deda9b64858095ecfb2693c9449"
  is: ""
  says: "one call by the router's owner takes this off-ramp off the router"
  for: [justification, action, notes]
- id: "close-owner"
  call: "0x80226fc0ee2b096224eeac085bb9a8cba1146f7d"
  fn: "owner()(address)"
  is: "0x44835bbba9d40deda9b64858095ecfb2693c9449"
  says: "the router's owner is CCIP's timelock"
  for: [justification, action, notes]
- id: "newer-lane"
  call: "0x80226fc0ee2b096224eeac085bb9a8cba1146f7d"
  fn: "isOffRamp(uint64,address)(bool)"
  args: ["6916147374840168594", "0x408428bca0e24a25ac8baac1b70f64af257717c3"]
  is: true
  says: "the router also lists off-ramp 0x408428bc for this chain"
  for: [justification, notes]
- id: "newer-version"
  call: "0x408428bca0e24a25ac8baac1b70f64af257717c3"
  fn: "typeAndVersion()(string)"
  is: "OffRamp 2.0.0"
  says: "that off-ramp is the newer version"
  for: [justification, notes]
sources:
- study: top-callers-classification
  who: hand classification (Claude Opus agents reading verified source and bytecode)
  date: 2026-11-04
  by: ai-assisted
  verdict: reported
  rating: ''
- study: top-callers-classification
  who: Review11 (Claude), finding review
  date: 2026-11-17
  by: ai-assisted
  verdict: confirmed
  rating: MEDIUM
reviews:
- who: "parithosh:01a257b2-46d3, Claude"
  date: 2026-12-25
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: 6-of-16 ecrecover quorum, RMN blessing always true, off-ramp manual execution open to anyone, and each pool's release simulated from the listed off-ramp settle every claim; the value sums those pools"
  claims: "636d61d006c563773202df3b454ce01d2e53677d7ff769252fbd3f3d86511efd"
- who: "CPerezz:census-01a28342-StampB, Claude"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: ecrecover over 6 of 16 OCR signers (f+1), isBlessed pure true, manual exec after 3,600s; figures recomputed from feeds and syrup rates at block: pools $25.89M"
  claims: "b761761ecd30fe949c64717e1d13d2ce098a07867b5f316b8378ef6c99231d10"
related: []
---

## What happens

This CommitStore takes message roots for CCIP's Ronin lane. It accepts a report that 6 of 16 signers signed with ECDSA and a transmitter sent. Forged keys commit invented messages, which anyone can execute ten minutes later, and token pools holding $26 million pay out on them.

## Evidence

- The [commit store](https://etherscan.io/address/0xe41677500b425999cb4133950ca3ab79ea7470a6#code) recovers each report signature with ecrecover and needs f+1 of them: 6 of its 16 signers.
- Its [risk network](https://etherscan.io/address/0x0b047953451a207743fb62541b21199b95190602#code) answers every blessing query with true, so no second check applies.
- The [WETH lock box](https://etherscan.io/address/0x3c59ab731a7d34d4ea293f343710555db967e2da) holds 14,848 WETH, and its pool pays all of it on one forged message from Ronin: no limit is set.

## Reviewer notes

### Mechanism

Path: OCR2Base.transmit (line 192) runs CommitStore._report, which checks the curse and stores the root with a timestamp, then requires a configured transmitter as msg.sender (line 237) and exactly f+1 signatures (line 228; the commit store uses OCR2Base(false)), each recovered with ecrecover (line 256) to a distinct configured signer. At the block f = 5 and n = 16, so 6 signer keys and 1 transmitter key, 7 in all, commit any root. CommitStore.verify returns a root's timestamp only if isBlessed, but the risk network behind proxy 0x411de17f is RMN 2.1.0, whose isBlessed is pure and returns true: the blessing adds no key. The off-ramp 0x9a3ed700 (EVM2EVMOffRamp 1.5.0) executes a committed message manually for anyone once 600 seconds have passed (line 337), so no execution key is needed; it calls the pool the token admin registry names, and the pool checks only that the Router lists the off-ramp. Its own aggregate rate limit is off. All 65 commit stores behind the Router's 1.2 and 1.5 off-ramps share these 16 signers and 16 transmitters, so the same 7 keys open every such lane. The owner, timelock 0x44835bbb (three-hour delay), can only set other ECDSA signers.

### Checks

- Header facts: this address alone, at block 26,700,000. It holds nothing itself; the value is what the pools and their lock boxes hold on this lane, $25,887,094, by basis `escrow`.
- What each pool holds and pays on this lane: LINK 317,697, 50,000 now and 400,032 a day; rETH 43, 1,800 now and 500 a day. Each release was simulated from the off-ramp.
- The same money is on the holders' own cards (1b7492c3, 3a2ea8ba) and on those of the other lanes: it must not be added up.
- Signers and transmitters are read from storage slots 6 and 7 (16 each). All 65 commit stores in use share them.
- Rated LOW (#5421, the lead, 2026-12-26): one router call by its owner, simulated, takes this off-ramp off; 0x408428bc (2.0.0) serves the chain. Not checked: that every token works there.
- The Router also lists off-ramp 2.0.0 (0x408428bc) for Ronin; each of the two is enough for a release.
- Lock boxes (widest lane): WETH 14,848 (3c59ab73), no limit; 1 smaller, $147,584.

### History

- 2026-11-04: reported by study top-callers-classification.
- 2026-11-22: reviewed again and rewritten from checks that were re-run.
- 2026-12-25: value moved from $0 to what the pools of this lane hold (`escrow`), read at block 26,700,000; releases simulated.
- 2026-12-25: lock boxes of version 2.0 pools added, which the first count missed ($2,585,874 became $25,887,094); releases simulated.
- 2026-12-26: MEDIUM to LOW (#5421): one router setting closes the lane.
