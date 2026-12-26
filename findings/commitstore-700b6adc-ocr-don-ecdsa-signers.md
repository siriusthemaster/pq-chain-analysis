---
id: commitstore-700b6adc-ocr-don-ecdsa-signers
format: 2
title: "CCIP commit store accepts roots signed by 6 forgeable keys"
status: confirmed
severity: LOW
justification: "Six forged signer keys release pooled tokens; one router setting closes this old lane, and a newer one serves the chain."
category: quantum-exposure
pattern: PQ-5
study:
as_of: 2026-12-24
block: 26700000
contract:
  address: "0x700b6adccfaa4c66638b1ad36bdefe2038794e02"
  name: "CommitStore"
  project:
  label:
  code: verified
  code_url: https://etherscan.io/address/0x700b6adccfaa4c66638b1ad36bdefe2038794e02#code
  proxy_of:
  copies: 1
  family:
  upgradeable: "no"
  admin: "0x44835bbba9d40deda9b64858095ecfb2693c9449"
value:
  usd: 695311578
  whose: users
  basis: escrow
activity:
  txs_90d: 0
  last:
impact: funds-loss
action: "Take this off-ramp off the CCIP Router: the newer lane already serves this chain."
evidence_level: executed
checks:
- id: ecrecover
  source: '0x700b6adccfaa4c66638b1ad36bdefe2038794e02'
  file: ccip/ocr/OCR2Base.sol
  line: 256
  has: address signer = ecrecover(h, uint8(rawVs[i]) + 27, rs[i], ss[i]);
  says: each commit report signature is recovered with ecrecover
  for:
  - what
  - evidence-1
  - justification
- id: signer-role
  source: '0x700b6adccfaa4c66638b1ad36bdefe2038794e02'
  file: ccip/ocr/OCR2Base.sol
  line: 260
  has: if (oracle.role != Role.Signer) revert UnauthorizedSigner();
  says: each recovered address must be a configured signer
  for:
  - what
  - evidence-1
- id: f-plus-one
  source: '0x700b6adccfaa4c66638b1ad36bdefe2038794e02'
  file: ccip/ocr/OCR2Base.sol
  line: 228
  has: expectedNumSignatures = configInfo.f + 1;
  says: a report needs f+1 signatures
  for:
  - what
  - evidence-1
- id: not-unique
  source: '0x700b6adccfaa4c66638b1ad36bdefe2038794e02'
  file: ccip/CommitStore.sol
  line: 92
  has: OCR2Base(false)
  says: the commit store uses the f+1 rule, not the unique-reports rule
  for:
  - what
  - evidence-1
- id: transmitter
  source: '0x700b6adccfaa4c66638b1ad36bdefe2038794e02'
  file: ccip/ocr/OCR2Base.sol
  line: 237
  has: if (!(transmitter.role == Role.Transmitter && msg.sender == s_transmitters[transmitter.index])) {
  says: the report must be sent by a configured transmitter
  for:
  - what
- id: f-n
  storage: '0x700b6adccfaa4c66638b1ad36bdefe2038794e02'
  slot: '0x3'
  is: '0x0000000000000000000000000000000000000000000000000000000000001005'
  says: the config holds f = 5 and n = 16, so 6 of 16 signers sign a report
  for:
  - what
  - evidence-1
  - justification
- id: signers
  storage: '0x700b6adccfaa4c66638b1ad36bdefe2038794e02'
  slot: '0x6'
  is: '0x0000000000000000000000000000000000000000000000000000000000000010'
  says: 16 signers are configured
  for:
  - what
  - evidence-1
- id: transmitters
  storage: '0x700b6adccfaa4c66638b1ad36bdefe2038794e02'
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
  call: '0x700b6adccfaa4c66638b1ad36bdefe2038794e02'
  fn: isUnpausedAndNotCursed()(bool)
  is: true
  says: the commit store is neither paused nor cursed for its source chain, so reports are taken
  for:
  - what
  - notes
- id: source-chain
  call: '0x700b6adccfaa4c66638b1ad36bdefe2038794e02'
  fn: getStaticConfig()((uint64,uint64,address,address))
  is:
  - 5009297550715157269
  - 3461204551265785888
  - '0x288ad43143e135c4e350b23162c538e83ff1fcf5'
  - '0x411de17f12d1a34ecc7f45f49844626267c75e81'
  says: the commit store takes roots from source chain 3461204551265785888 and asks the risk network proxy 0x411de17f
  for:
  - what
  - notes
- id: verify-blessed
  source: '0x700b6adccfaa4c66638b1ad36bdefe2038794e02'
  file: ccip/CommitStore.sol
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
  - - '0x700b6adccfaa4c66638b1ad36bdefe2038794e02'
    - '0x1111111111111111111111111111111111111111111111111111111111111111'
  is: true
  says: an arbitrary root is reported blessed at the block
  for:
  - what
  - evidence-2
- id: not-paused
  call: '0x700b6adccfaa4c66638b1ad36bdefe2038794e02'
  fn: paused()(bool)
  is: false
  says: the commit store is not paused
  for:
  - notes
- id: offramp-store
  call: '0x0f1b1a46adeadf3c0d583ac86f40bc9e0b2e4ba2'
  fn: getStaticConfig()((address,uint64,uint64,address,address,address,address))
  is:
  - '0x700b6adccfaa4c66638b1ad36bdefe2038794e02'
  - 5009297550715157269
  - 3461204551265785888
  - '0x288ad43143e135c4e350b23162c538e83ff1fcf5'
  - '0x0000000000000000000000000000000000000000'
  - '0x411de17f12d1a34ecc7f45f49844626267c75e81'
  - '0xb22764f98dd05c789929716d677382df22c05cb6'
  says: the off-ramp 0x0f1b1a46 executes messages against this commit store
  for:
  - what
  - notes
- id: router
  call: '0x80226fc0ee2b096224eeac085bb9a8cba1146f7d'
  fn: isOffRamp(uint64,address)(bool)
  args:
  - '3461204551265785888'
  - '0x0f1b1a46adeadf3c0d583ac86f40bc9e0b2e4ba2'
  is: true
  says: the CCIP Router accepts that off-ramp for this source chain
  for:
  - what
  - notes
- id: manual
  source: '0x0f1b1a46adeadf3c0d583ac86f40bc9e0b2e4ba2'
  file: ccip/offRamp/EVM2EVMOffRamp.sol
  line: 337
  has: (block.timestamp - timestampCommitted) > s_dynamicConfig.permissionLessExecutionThresholdSeconds;
  says: anyone may execute a committed message once the threshold has passed
  for:
  - what
  - notes
- id: threshold
  call: '0x0f1b1a46adeadf3c0d583ac86f40bc9e0b2e4ba2'
  data: '0x7437ff9f'
  is: '0x0000000000000000000000000000000000000000000000000000000000000e100000000000000000000000000000000000000000000000000000000000007530000000000000000000000000000000000000000000000000000000000000000100000000000000000000000080226fc0ee2b096224eeac085bb9a8cba1146f7d0000000000000000000000008c9b2efb7c64c394119270bfece7f54763b958ad'
  says: the off-ramp threshold is 3,600 seconds (its first word)
  for:
  - what
  - notes
- id: owner
  call: '0x700b6adccfaa4c66638b1ad36bdefe2038794e02'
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
  call: '0x0f1b1a46adeadf3c0d583ac86f40bc9e0b2e4ba2'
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
- id: "held-0617"
  call: "0x40d16fc0246ad3160ccc09b8d0d3a2cd28ae6c2f"
  fn: "balanceOf(address)(uint256)"
  args: ["0x06179f7c1be40863405f374e7f5f8806c728660a"]
  is: 128634223768899948476489631
  says: "the GHO pool holds 128,634,224 GHO"
  for: [what, evidence-3, justification, notes, whose]
- id: "registry-0617"
  call: "0xb22764f98dd05c789929716d677382df22c05cb6"
  fn: "getPool(address)(address)"
  args: ["0x40d16fc0246ad3160ccc09b8d0d3a2cd28ae6c2f"]
  is: "0x06179f7c1be40863405f374e7f5f8806c728660a"
  says: "the token registry names that pool for GHO"
  for: [notes]
- id: "limit-0617"
  call: "0x06179f7c1be40863405f374e7f5f8806c728660a"
  data: "0xaf58d59f0000000000000000000000000000000000000000000000003008ab337d299820"
  is: "0x0000000000000000000000000000000000000000000422ca8b0a00a425000000000000000000000000000000000000000000000000000000000000006b2d04d700000000000000000000000000000000000000000000000000000000000000010000000000000000000000000000000000000000000422ca8b0a00a42500000000000000000000000000000000000000000000000000003635c9adc5dea00000"
  says: "its limit for that chain lets out 5,000,000 GHO now and refills 86,400,000 a day"
  for: [what, evidence-3, justification, notes, whose]
- id: "release-0617"
  call: "0x06179f7c1be40863405f374e7f5f8806c728660a"
  data: "0x39077537000000000000000000000000000000000000000000000000000000000000002000000000000000000000000000000000000000000000000000000000000001000000000000000000000000000000000000000000000000003008ab337d299820000000000000000000000000000000000000000000000000000000000000dead0000000000000000000000000000000000000000000422ca8b0a00a42500000000000000000000000000000040d16fc0246ad3160ccc09b8d0d3a2cd28ae6c2f0000000000000000000000000000000000000000000000000000000000000140000000000000000000000000000000000000000000000000000000000000018000000000000000000000000000000000000000000000000000000000000001a0000000000000000000000000000000000000000000000000000000000000002011111111111111111111111111111111111111111111111111111111111111110000000000000000000000000000000000000000000000000000000000000020000000000000000000000000de6539018b095353a40753dc54c91c68c9487d4e00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000"
  from: "0x0f1b1a46adeadf3c0d583ac86f40bc9e0b2e4ba2"
  is: "0x0000000000000000000000000000000000000000000422ca8b0a00a425000000"
  says: "on the off-ramp's word the pool pays 5,000,000 GHO to an account it names"
  for: [what, evidence-3, justification, notes, whose]
- id: "held-55e5"
  call: "0xa1290d69c65a6fe4df752f95823fae25cb99e5a7"
  fn: "balanceOf(address)(uint256)"
  args: ["0x55e5a21b4ccc7fa502434ab1109d4ede0397ab25"]
  is: 12080366357037789794714
  says: "the rsETH pool holds 12,080 rsETH"
  for: [what, evidence-3, justification, notes, whose]
- id: "registry-55e5"
  call: "0xb22764f98dd05c789929716d677382df22c05cb6"
  fn: "getPool(address)(address)"
  args: ["0xa1290d69c65a6fe4df752f95823fae25cb99e5a7"]
  is: "0x55e5a21b4ccc7fa502434ab1109d4ede0397ab25"
  says: "the token registry names that pool for rsETH"
  for: [notes]
- id: "limit-55e5"
  call: "0x55e5a21b4ccc7fa502434ab1109d4ede0397ab25"
  data: "0xaf58d59f0000000000000000000000000000000000000000000000003008ab337d299820"
  is: "0x00000000000000000000000000000000000000000000001043561a8829300000000000000000000000000000000000000000000000000000000000006b2d04d7000000000000000000000000000000000000000000000000000000000000000100000000000000000000000000000000000000000000001043561a8829300000000000000000000000000000000000000000000000000000000c55f7bc23038e"
  says: "its limit for that chain lets out 300 rsETH now and refills 300 a day"
  for: [what, evidence-3, justification, notes, whose]
- id: "release-55e5"
  call: "0x55e5a21b4ccc7fa502434ab1109d4ede0397ab25"
  data: "0x39077537000000000000000000000000000000000000000000000000000000000000002000000000000000000000000000000000000000000000000000000000000001000000000000000000000000000000000000000000000000003008ab337d299820000000000000000000000000000000000000000000000000000000000000dead00000000000000000000000000000000000000000000001043561a8829300000000000000000000000000000a1290d69c65a6fe4df752f95823fae25cb99e5a70000000000000000000000000000000000000000000000000000000000000140000000000000000000000000000000000000000000000000000000000000018000000000000000000000000000000000000000000000000000000000000001a00000000000000000000000000000000000000000000000000000000000000020111111111111111111111111111111111111111111111111111111111111111100000000000000000000000000000000000000000000000000000000000000200000000000000000000000000fc90feec60939765ac40839515537fe2306f2f800000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000"
  from: "0x0f1b1a46adeadf3c0d583ac86f40bc9e0b2e4ba2"
  is: "0x00000000000000000000000000000000000000000000001043561a8829300000"
  says: "on the off-ramp's word the pool pays 300 rsETH to an account it names"
  for: [what, evidence-3, justification, notes, whose]
- id: "held-1b74"
  call: "0x514910771af9ca656af840dff83e8264ecf986ca"
  fn: "balanceOf(address)(uint256)"
  args: ["0x1b7492c3bd23a4adb448710e4275ff14a5288932"]
  is: 317696891154022012738809
  says: "the LINK pool holds 317,697 LINK"
  for: [what, notes, whose]
- id: "registry-1b74"
  call: "0xb22764f98dd05c789929716d677382df22c05cb6"
  fn: "getPool(address)(address)"
  args: ["0x514910771af9ca656af840dff83e8264ecf986ca"]
  is: "0x1b7492c3bd23a4adb448710e4275ff14a5288932"
  says: "the token registry names that pool for LINK"
  for: [notes]
- id: "limit-1b74"
  call: "0x1b7492c3bd23a4adb448710e4275ff14a5288932"
  data: "0xaf58d59f0000000000000000000000000000000000000000000000003008ab337d299820"
  is: "0x000000000000000000000000000000000000000000000ba58e545582d4800000000000000000000000000000000000000000000000000000000000006b2d04d70000000000000000000000000000000000000000000000000000000000000001000000000000000000000000000000000000000000000ba58e545582d4800000000000000000000000000000000000000000000000000000d3e2d51b4eaa0800"
  says: "its limit for that chain lets out 55,000 LINK now and refills 1,319,155 a day"
  for: [notes]
- id: "release-1b74"
  call: "0x1b7492c3bd23a4adb448710e4275ff14a5288932"
  data: "0x39077537000000000000000000000000000000000000000000000000000000000000002000000000000000000000000000000000000000000000000000000000000001000000000000000000000000000000000000000000000000003008ab337d299820000000000000000000000000000000000000000000000000000000000000dead000000000000000000000000000000000000000000000ba58e545582d4800000000000000000000000000000514910771af9ca656af840dff83e8264ecf986ca0000000000000000000000000000000000000000000000000000000000000140000000000000000000000000000000000000000000000000000000000000018000000000000000000000000000000000000000000000000000000000000001a0000000000000000000000000000000000000000000000000000000000000002011111111111111111111111111111111111111111111111111111111111111110000000000000000000000000000000000000000000000000000000000000020000000000000000000000000582ad348891b451c76b6ed3dfa57e5fe2c199ce200000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000"
  from: "0x0f1b1a46adeadf3c0d583ac86f40bc9e0b2e4ba2"
  is: "0x000000000000000000000000000000000000000000000ba58e545582d4800000"
  says: "on the off-ramp's word the pool pays 55,000 LINK to an account it names"
  for: [notes]
- id: "box-94ba"
  call: "0x8384b14aef34bd0a9925354765afd1f12e057a6d"
  fn: "getLockBox()(address)"
  is: "0x94ba4a8dfd54d9ae5d2399a5a848b0cade6b581d"
  says: "the syrupUSDG pool keeps its tokens in the lock box 0x94ba4a8d"
  for: [what, evidence-3, justification, notes, whose]
- id: "held-94ba"
  call: "0x87b65c4aaffa76881f9e96f3e7ed945ddfc3cd7a"
  fn: "balanceOf(address)(uint256)"
  args: ["0x94ba4a8dfd54d9ae5d2399a5a848b0cade6b581d"]
  is: 260832953468745
  says: "that box holds 260,832,953 syrupUSDG"
  for: [what, evidence-3, justification, notes, whose]
- id: "limit-94ba"
  call: "0x8384b14aef34bd0a9925354765afd1f12e057a6d"
  data: "0x2422ac450000000000000000000000000000000000000000000000003008ab337d2998200000000000000000000000000000000000000000000000000000000000000000"
  is: "0x000000000000000000000000000000000000000000000000000009184e72a000000000000000000000000000000000000000000000000000000000006b2d04d70000000000000000000000000000000000000000000000000000000000000001000000000000000000000000000000000000000000000000000009184e72a00000000000000000000000000000000000000000000000000000000000a585a84000000000000000000000000000000000000000000000000000000a012317b000000000000000000000000000000000000000000000000000000000006b2d04d7000000000000000000000000000000000000000000000000000000000000000100000000000000000000000000000000000000000000000000000a012317b00000000000000000000000000000000000000000000000000000000000b61305e0"
  says: "its limit for that chain lets out 11,000,000 syrupUSDG now and refills 263,926,080 a day"
  for: [what, evidence-3, justification, notes, whose]
- id: "release-94ba"
  call: "0x8384b14aef34bd0a9925354765afd1f12e057a6d"
  data: "0x39077537000000000000000000000000000000000000000000000000000000000000002000000000000000000000000000000000000000000000000000000000000001000000000000000000000000000000000000000000000000003008ab337d299820000000000000000000000000000000000000000000000000000000000000dead00000000000000000000000000000000000000000000000000000a012317b00000000000000000000000000087b65c4aaffa76881f9e96f3e7ed945ddfc3cd7a0000000000000000000000000000000000000000000000000000000000000140000000000000000000000000000000000000000000000000000000000000018000000000000000000000000000000000000000000000000000000000000001a0000000000000000000000000000000000000000000000000000000000000002011111111111111111111111111111111111111111111111111111111111111110000000000000000000000000000000000000000000000000000000000000020000000000000000000000000376d6f0e7718b6f5642d92f13ca516c8b4f5a91f00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000"
  from: "0x0f1b1a46adeadf3c0d583ac86f40bc9e0b2e4ba2"
  is: "0x00000000000000000000000000000000000000000000000000000a012317b000"
  says: "on the off-ramp's word the pool pays 11,000,000 syrupUSDG from the box to an account it names"
  for: [what, evidence-3, justification, notes, whose]
- id: "box-8037"
  call: "0x50c57d3ecb41f5d917b5a6b4fcb86122d9dc6c3e"
  fn: "getLockBox()(address)"
  is: "0x80376edaad8f6a836973c5938273048c17c68767"
  says: "the syrupUSDC pool keeps its tokens in the lock box 0x80376eda"
  for: [what, evidence-3, justification, notes, whose]
- id: "held-8037"
  call: "0x80ac24aa929eaf5013f6436cda2a7ba190f5cc0b"
  fn: "balanceOf(address)(uint256)"
  args: ["0x80376edaad8f6a836973c5938273048c17c68767"]
  is: 179862342935744
  says: "that box holds 179,862,343 syrupUSDC"
  for: [what, evidence-3, justification, notes, whose]
- id: "limit-8037"
  call: "0x50c57d3ecb41f5d917b5a6b4fcb86122d9dc6c3e"
  data: "0x2422ac450000000000000000000000000000000000000000000000003008ab337d2998200000000000000000000000000000000000000000000000000000000000000000"
  is: "0x000000000000000000000000000000000000000000000000000007d7291b0640000000000000000000000000000000000000000000000000000000006b2d04d70000000000000000000000000000000000000000000000000000000000000001000000000000000000000000000000000000000000000000000007d7291b0640000000000000000000000000000000000000000000000000000000008eb18a800000000000000000000000000000000000000000000000000000089fe06a86e0000000000000000000000000000000000000000000000000000000006b2d04d700000000000000000000000000000000000000000000000000000000000000010000000000000000000000000000000000000000000000000000089fe06a86e0000000000000000000000000000000000000000000000000000000009cf67ec0"
  says: "its limit for that chain lets out 9,482,758 syrupUSDC now and refills 227,525,760 a day"
  for: [what, evidence-3, justification, notes, whose]
- id: "release-8037"
  call: "0x50c57d3ecb41f5d917b5a6b4fcb86122d9dc6c3e"
  data: "0x39077537000000000000000000000000000000000000000000000000000000000000002000000000000000000000000000000000000000000000000000000000000001000000000000000000000000000000000000000000000000003008ab337d299820000000000000000000000000000000000000000000000000000000000000dead0000000000000000000000000000000000000000000000000000089fe06a86e000000000000000000000000080ac24aa929eaf5013f6436cda2a7ba190f5cc0b0000000000000000000000000000000000000000000000000000000000000140000000000000000000000000000000000000000000000000000000000000018000000000000000000000000000000000000000000000000000000000000001a0000000000000000000000000000000000000000000000000000000000000002011111111111111111111111111111111111111111111111111111111111111110000000000000000000000000000000000000000000000000000000000000020000000000000000000000000eaf5b8241d843439994725cfb21b98d726d21d8e00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000"
  from: "0x0f1b1a46adeadf3c0d583ac86f40bc9e0b2e4ba2"
  is: "0x0000000000000000000000000000000000000000000000000000089fe06a86e0"
  says: "on the off-ramp's word the pool pays 9,482,758 syrupUSDC from the box to an account it names"
  for: [what, evidence-3, justification, notes, whose]
- id: "box-55d5"
  call: "0x79209c183527bb0f1a8b51cd3c1a885d0021d429"
  fn: "getLockBox()(address)"
  is: "0x55d5cd350527a43b5061dc0dbdfcd3592560fadb"
  says: "the syrupUSDT pool keeps its tokens in the lock box 0x55d5cd35"
  for: [notes, whose]
- id: "held-55d5"
  call: "0x356b8d89c1e1239cbbb9de4815c39a1474d5ba7d"
  fn: "balanceOf(address)(uint256)"
  args: ["0x55d5cd350527a43b5061dc0dbdfcd3592560fadb"]
  is: 52561236471864
  says: "that box holds 52,561,236 syrupUSDT"
  for: [notes, whose]
- id: "limit-55d5"
  call: "0x79209c183527bb0f1a8b51cd3c1a885d0021d429"
  data: "0x2422ac450000000000000000000000000000000000000000000000003008ab337d2998200000000000000000000000000000000000000000000000000000000000000000"
  is: "0x0000000000000000000000000000000000000000000000000000080c72b38f40000000000000000000000000000000000000000000000000000000006b2d04d700000000000000000000000000000000000000000000000000000000000000010000000000000000000000000000000000000000000000000000080c72b38f400000000000000000000000000000000000000000000000000000000092821a80000000000000000000000000000000000000000000000000000008da7e2bea60000000000000000000000000000000000000000000000000000000006b2d04d70000000000000000000000000000000000000000000000000000000000000001000000000000000000000000000000000000000000000000000008da7e2bea6000000000000000000000000000000000000000000000000000000000a128b6c0"
  says: "its limit for that chain lets out 9,734,513 syrupUSDT now and refills 233,608,320 a day"
  for: [notes]
- id: "release-55d5"
  call: "0x79209c183527bb0f1a8b51cd3c1a885d0021d429"
  data: "0x39077537000000000000000000000000000000000000000000000000000000000000002000000000000000000000000000000000000000000000000000000000000001000000000000000000000000000000000000000000000000003008ab337d299820000000000000000000000000000000000000000000000000000000000000dead000000000000000000000000000000000000000000000000000008da7e2bea60000000000000000000000000356b8d89c1e1239cbbb9de4815c39a1474d5ba7d0000000000000000000000000000000000000000000000000000000000000140000000000000000000000000000000000000000000000000000000000000018000000000000000000000000000000000000000000000000000000000000001a00000000000000000000000000000000000000000000000000000000000000020111111111111111111111111111111111111111111111111111111111111111100000000000000000000000000000000000000000000000000000000000000200000000000000000000000009547164b7b6451bd0ce32cd88d39df243efc6cf300000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000"
  from: "0x0f1b1a46adeadf3c0d583ac86f40bc9e0b2e4ba2"
  is: "0x000000000000000000000000000000000000000000000000000008da7e2bea60"
  says: "on the off-ramp's word the pool pays 9,734,513 syrupUSDT from the box to an account it names"
  for: [notes, whose]
- id: "close-lane"
  call: "0x80226fc0ee2b096224eeac085bb9a8cba1146f7d"
  fn: "applyRampUpdates((uint64,address)[],(uint64,address)[],(uint64,address)[])()"
  args: [[], [["3461204551265785888", "0x0f1b1a46adeadf3c0d583ac86f40bc9e0b2e4ba2"]], []]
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
  args: ["3461204551265785888", "0x408428bca0e24a25ac8baac1b70f64af257717c3"]
  is: true
  says: "the router also lists off-ramp 0x408428bc for this chain"
  for: [justification, notes]
- id: "newer-version"
  call: "0x408428bca0e24a25ac8baac1b70f64af257717c3"
  fn: "typeAndVersion()(string)"
  is: "OffRamp 2.0.0"
  says: "that off-ramp is the newer version"
  for: [justification, notes]
- id: "price-syrupusdg"
  call: "0x87b65c4aaffa76881f9e96f3e7ed945ddfc3cd7a"
  fn: "convertToAssets(uint256)(uint256)"
  args: [1000000]
  is: 1024320
  says: "one syrupUSDG redeems for 1.024320 USDG, which sets its price here"
  for: [notes, whose]
- id: "price-syrupusdc"
  call: "0x80ac24aa929eaf5013f6436cda2a7ba190f5cc0b"
  fn: "convertToAssets(uint256)(uint256)"
  args: [1000000]
  is: 1199552
  says: "one syrupUSDC redeems for 1.199552 USDC, which sets its price here"
  for: [notes, whose]
- id: "price-syrupusdt"
  call: "0x356b8d89c1e1239cbbb9de4815c39a1474d5ba7d"
  fn: "convertToAssets(uint256)(uint256)"
  args: [1000000]
  is: 1158592
  says: "one syrupUSDT redeems for 1.158592 USDT, which sets its price here"
  for: [notes, whose]
- id: "price-usdg"
  call: "0x14f0737d6b705259e521ea6e9e3506ac78dbd311"
  fn: "latestAnswer()(int256)"
  is: 100004731
  says: "Chainlink prices USDG at $1.00004731"
  for: [notes, whose]
sources:
- who: "parithosh:01a257b2-46d3"
  date: 2026-12-13
  by: ai-assisted
  verdict: reported
reviews:
- who: "skylenet:T-01a272a2-f258-70fc-b7c1-ca813ab10d10, Claude"
  date: 2026-12-14
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: 6-of-16 ecrecover (OCR2Base 228-260), RMN 2.1.0 isBlessed pure true, off-ramp manual exec after 3,600 s and a pool supporting the chain settle every claim"
  claims: "a57a5384d6d3689103074e9d36edd801de978d1ae7062d248b475581de8905cf"
- who: "parithosh:01a257b2-46d3, Claude"
  date: 2026-12-25
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: 6-of-16 ecrecover quorum, RMN blessing always true, off-ramp manual execution open to anyone, and each pool's release simulated from the listed off-ramp settle every claim; the value sums those pools"
  claims: "08486b1a6a2168c59540608902f775f34ec1e2a0b75cab8acc36426d700a9335"
- who: "CPerezz:census-01a28342-StampB, Claude"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: ecrecover over 6 of 16 OCR signers (f+1), isBlessed pure true, manual exec after 3,600s; figures recomputed from feeds and syrup rates at block: $39.8M once, $638.6M day, $695.3M pools"
  claims: "dac2a5796dd383b50f8a66adefaf6ad15bdddb663348592091fde0981611fe4a"
related:
- commitstore-e4167750-ocr-don-ecdsa-signers
- commitstore-700b6adc-rotate-signer-before-migrating
- upgradeablelockreleasetokenpool-06179f7c-ccip-commit-signers
---

## What happens

This CommitStore takes message roots for CCIP's Ink lane, on ECDSA signatures by 6 of 16 keys. Forged keys let anyone run fake messages an hour later. They pay about $40 million at once and $639 million in a day, from pools and lock boxes that hold $695 million.

## Evidence

- The [commit store](https://etherscan.io/address/0x700b6adccfaa4c66638b1ad36bdefe2038794e02#code) recovers each report signature with ecrecover and needs f+1 of them: 6 of its 16 signers.
- Its [risk network](https://etherscan.io/address/0x0b047953451a207743fb62541b21199b95190602#code) answers every blessing query with true, so no second check applies.
- The [syrupUSDG lock box](https://etherscan.io/address/0x94ba4a8dfd54d9ae5d2399a5a848b0cade6b581d) holds 260.8 million, and its pool pays a forged message from Ink: 11.0 million at once, then 264 million a day.

## Reviewer notes

### Mechanism

Path: OCR2Base.transmit (line 192) runs CommitStore._report, which checks the curse and stores the root with a timestamp, then requires a configured transmitter as msg.sender (line 237) and exactly f+1 signatures (line 228; the commit store uses OCR2Base(false)), each recovered with ecrecover (line 256) to a distinct configured signer. At the block f = 5 and n = 16, so 6 signer keys and 1 transmitter key, 7 in all, commit any root. CommitStore.verify returns a root's timestamp only if isBlessed, but the risk network behind proxy 0x411de17f is RMN 2.1.0, whose isBlessed is pure and returns true: the blessing adds no key. The off-ramp 0x0f1b1a46 (EVM2EVMOffRamp 1.5.0) executes a committed message manually for anyone once 3,600 seconds have passed (line 337), so no execution key is needed; it calls the pool the token admin registry names, and the pool checks only that the Router lists the off-ramp. Its own aggregate rate limit is off. All 65 commit stores behind the Router's 1.2 and 1.5 off-ramps share these 16 signers and 16 transmitters, so the same 7 keys open every such lane. The owner, timelock 0x44835bbb (three-hour delay), can only set other ECDSA signers.

### Checks

- Header facts at block 26,700,000. It holds nothing itself; the value is what the pools and their lock boxes hold on this lane, $695,311,578, by basis `escrow`.
- What each pool holds and pays on this lane: GHO 128,634,224, 5,000,000 now and 86,400,000 a day; rsETH 12,080, 300 now and 300 a day; LINK 317,697, 55,000 now and 1,319,155 a day. Each release was simulated from the off-ramp.
- The same money is on the holders' own cards (06179f7c, 55e5a21b, 1b7492c3) and on those of the other lanes: never add up the value or the amounts below.
- At block 26,700,000 forged messages on this lane pay about $39.8 million at once and $638.6 million in the first 24 hours: per priced pool or box, its balance or its limit plus a day's refill, the smaller.
- Signers and transmitters are read from storage slots 6 and 7 (16 each).
- Rated LOW (#5421, the lead, 2026-12-26): one router call by its owner, simulated, takes this off-ramp off; 0x408428bc (2.0.0) serves the chain. Not checked: that every token works there.
- Lock boxes: syrupUSDG 260,832,953 (94ba4a8d), 11,000,000 now, 263,926,080 a day; syrupUSDC 179,862,343 (80376eda), 9,482,758 now, 227,525,760 a day; syrupUSDT 52,561,236 (55d5cd35), 9,734,513 now, 233,608,320 a day.
- Not in the value (no on-chain price): smaller ones.

### History

- 2026-12-13: scaffolded by tools/new_finding.py at block 26590000.
- 2026-12-14: confirmed MEDIUM by a second reader.
- 2026-12-25: value from $0 to what the pools and lock boxes hold; releases simulated.
- 2026-12-26: MEDIUM to LOW (#5421): one router setting closes the lane.
- 2026-12-26: syrup tokens priced and counted (#5500): $151,583,112 to $695,311,578.
