---
id: commitstore-d8f93aff-ocr-don-ecdsa-signers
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
  address: "0xd8f93aff87dc2aeee0d0b0df347bada861bff802"
  name: "CommitStore"
  project:
  label:
  code: verified
  code_url: https://etherscan.io/address/0xd8f93aff87dc2aeee0d0b0df347bada861bff802#code
  proxy_of:
  copies: 1
  family:
  upgradeable: "no"
  admin: "0x44835bbba9d40deda9b64858095ecfb2693c9449"
value:
  usd: 233282770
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
  source: '0xd8f93aff87dc2aeee0d0b0df347bada861bff802'
  file: ccip/ocr/OCR2Base.sol
  line: 256
  has: address signer = ecrecover(h, uint8(rawVs[i]) + 27, rs[i], ss[i]);
  says: each commit report signature is recovered with ecrecover
  for:
  - what
  - evidence-1
  - justification
- id: signer-role
  source: '0xd8f93aff87dc2aeee0d0b0df347bada861bff802'
  file: ccip/ocr/OCR2Base.sol
  line: 260
  has: if (oracle.role != Role.Signer) revert UnauthorizedSigner();
  says: each recovered address must be a configured signer
  for:
  - what
  - evidence-1
- id: f-plus-one
  source: '0xd8f93aff87dc2aeee0d0b0df347bada861bff802'
  file: ccip/ocr/OCR2Base.sol
  line: 228
  has: expectedNumSignatures = configInfo.f + 1;
  says: a report needs f+1 signatures
  for:
  - what
  - evidence-1
- id: not-unique
  source: '0xd8f93aff87dc2aeee0d0b0df347bada861bff802'
  file: ccip/CommitStore.sol
  line: 92
  has: OCR2Base(false)
  says: the commit store uses the f+1 rule, not the unique-reports rule
  for:
  - what
  - evidence-1
- id: transmitter
  source: '0xd8f93aff87dc2aeee0d0b0df347bada861bff802'
  file: ccip/ocr/OCR2Base.sol
  line: 237
  has: if (!(transmitter.role == Role.Transmitter && msg.sender == s_transmitters[transmitter.index])) {
  says: the report must be sent by a configured transmitter
  for:
  - what
- id: f-n
  storage: '0xd8f93aff87dc2aeee0d0b0df347bada861bff802'
  slot: '0x3'
  is: '0x0000000000000000000000000000000000000000000000000000000000001005'
  says: the config holds f = 5 and n = 16, so 6 of 16 signers sign a report
  for:
  - what
  - evidence-1
  - justification
- id: signers
  storage: '0xd8f93aff87dc2aeee0d0b0df347bada861bff802'
  slot: '0x6'
  is: '0x0000000000000000000000000000000000000000000000000000000000000010'
  says: 16 signers are configured
  for:
  - what
  - evidence-1
- id: transmitters
  storage: '0xd8f93aff87dc2aeee0d0b0df347bada861bff802'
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
  call: '0xd8f93aff87dc2aeee0d0b0df347bada861bff802'
  fn: isUnpausedAndNotCursed()(bool)
  is: true
  says: the commit store is neither paused nor cursed for its source chain, so reports are taken
  for:
  - what
  - notes
- id: source-chain
  call: '0xd8f93aff87dc2aeee0d0b0df347bada861bff802'
  fn: getStaticConfig()((uint64,uint64,address,address))
  is:
  - 5009297550715157269
  - 1556008542357238666
  - '0xa18bc8b64a863db34199f7e59f3a3d051aba413d'
  - '0x411de17f12d1a34ecc7f45f49844626267c75e81'
  says: the commit store takes roots from source chain 1556008542357238666 and asks the risk network proxy 0x411de17f
  for:
  - what
  - notes
- id: verify-blessed
  source: '0xd8f93aff87dc2aeee0d0b0df347bada861bff802'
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
  - - '0xd8f93aff87dc2aeee0d0b0df347bada861bff802'
    - '0x1111111111111111111111111111111111111111111111111111111111111111'
  is: true
  says: an arbitrary root is reported blessed at the block
  for:
  - what
  - evidence-2
- id: not-paused
  call: '0xd8f93aff87dc2aeee0d0b0df347bada861bff802'
  fn: paused()(bool)
  is: false
  says: the commit store is not paused
  for:
  - notes
- id: offramp-store
  call: '0x5b859e596c4285bf489e1bfa222b97db431da7ec'
  fn: getStaticConfig()((address,uint64,uint64,address,address,address,address))
  is:
  - '0xd8f93aff87dc2aeee0d0b0df347bada861bff802'
  - 5009297550715157269
  - 1556008542357238666
  - '0xa18bc8b64a863db34199f7e59f3a3d051aba413d'
  - '0x0000000000000000000000000000000000000000'
  - '0x411de17f12d1a34ecc7f45f49844626267c75e81'
  - '0xb22764f98dd05c789929716d677382df22c05cb6'
  says: the off-ramp 0x5b859e59 executes messages against this commit store
  for:
  - what
  - notes
- id: router
  call: '0x80226fc0ee2b096224eeac085bb9a8cba1146f7d'
  fn: isOffRamp(uint64,address)(bool)
  args:
  - '1556008542357238666'
  - '0x5b859e596c4285bf489e1bfa222b97db431da7ec'
  is: true
  says: the CCIP Router accepts that off-ramp for this source chain
  for:
  - what
  - notes
- id: manual
  source: '0x5b859e596c4285bf489e1bfa222b97db431da7ec'
  file: ccip/offRamp/EVM2EVMOffRamp.sol
  line: 337
  has: (block.timestamp - timestampCommitted) > s_dynamicConfig.permissionLessExecutionThresholdSeconds;
  says: anyone may execute a committed message once the threshold has passed
  for:
  - what
  - notes
- id: threshold
  call: '0x5b859e596c4285bf489e1bfa222b97db431da7ec'
  data: '0x7437ff9f'
  is: '0x0000000000000000000000000000000000000000000000000000000000000e100000000000000000000000000000000000000000000000000000000000007530000000000000000000000000000000000000000000000000000000000000000100000000000000000000000080226fc0ee2b096224eeac085bb9a8cba1146f7d0000000000000000000000008c9b2efb7c64c394119270bfece7f54763b958ad'
  says: the off-ramp threshold is 3,600 seconds (its first word)
  for:
  - what
  - notes
- id: owner
  call: '0xd8f93aff87dc2aeee0d0b0df347bada861bff802'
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
  call: '0x5b859e596c4285bf489e1bfa222b97db431da7ec'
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
  data: "0xaf58d59f00000000000000000000000000000000000000000000000015980d8672ad338a"
  is: "0x0000000000000000000000000000000000000000000422ca8b0a00a425000000000000000000000000000000000000000000000000000000000000006b2d04d700000000000000000000000000000000000000000000000000000000000000010000000000000000000000000000000000000000000422ca8b0a00a42500000000000000000000000000000000000000000000000000003635c9adc5dea00000"
  says: "its limit for that chain lets out 5,000,000 GHO now and refills 86,400,000 a day"
  for: [what, evidence-3, justification, notes, whose]
- id: "release-0617"
  call: "0x06179f7c1be40863405f374e7f5f8806c728660a"
  data: "0x390775370000000000000000000000000000000000000000000000000000000000000020000000000000000000000000000000000000000000000000000000000000010000000000000000000000000000000000000000000000000015980d8672ad338a000000000000000000000000000000000000000000000000000000000000dead0000000000000000000000000000000000000000000422ca8b0a00a42500000000000000000000000000000040d16fc0246ad3160ccc09b8d0d3a2cd28ae6c2f0000000000000000000000000000000000000000000000000000000000000140000000000000000000000000000000000000000000000000000000000000018000000000000000000000000000000000000000000000000000000000000001a0000000000000000000000000000000000000000000000000000000000000002011111111111111111111111111111111111111111111111111111111111111110000000000000000000000000000000000000000000000000000000000000020000000000000000000000000de6539018b095353a40753dc54c91c68c9487d4e00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000"
  from: "0x5b859e596c4285bf489e1bfa222b97db431da7ec"
  is: "0x0000000000000000000000000000000000000000000422ca8b0a00a425000000"
  says: "on the off-ramp's word the pool pays 5,000,000 GHO to an account it names"
  for: [what, evidence-3, justification, notes, whose]
- id: "held-36a7"
  call: "0x8d0d000ee44948fc98c9b98a4fa4921476f08b0d"
  fn: "balanceOf(address)(uint256)"
  args: ["0x36a72ed0096b414521c45e3ddc9ed657d1d9c141"]
  is: 20902661511034577446692059
  says: "the USD1 pool holds 20,902,662 USD1"
  for: [what, evidence-3, justification, notes, whose]
- id: "registry-36a7"
  call: "0xb22764f98dd05c789929716d677382df22c05cb6"
  fn: "getPool(address)(address)"
  args: ["0x8d0d000ee44948fc98c9b98a4fa4921476f08b0d"]
  is: "0x36a72ed0096b414521c45e3ddc9ed657d1d9c141"
  says: "the token registry names that pool for USD1"
  for: [notes]
- id: "limit-36a7"
  call: "0x36a72ed0096b414521c45e3ddc9ed657d1d9c141"
  data: "0xaf58d59f00000000000000000000000000000000000000000000000015980d8672ad338a"
  is: "0x0000000000000000000000000000000000000000001232ae63c59c6d00000000000000000000000000000000000000000000000000000000000000006b2d04d700000000000000000000000000000000000000000000000000000000000000010000000000000000000000000000000000000000001232ae63c59c6d0000000000000000000000000000000000000000000000000000000dc6588bb872c28000"
  says: "its limit for that chain lets out 22,000,000 USD1 now and refills 21,954,240 a day"
  for: [what, evidence-3, justification, notes, whose]
- id: "release-36a7"
  call: "0x36a72ed0096b414521c45e3ddc9ed657d1d9c141"
  data: "0x390775370000000000000000000000000000000000000000000000000000000000000020000000000000000000000000000000000000000000000000000000000000010000000000000000000000000000000000000000000000000015980d8672ad338a000000000000000000000000000000000000000000000000000000000000dead000000000000000000000000000000000000000000114a4f8d1196dbc99ae4db0000000000000000000000008d0d000ee44948fc98c9b98a4fa4921476f08b0d0000000000000000000000000000000000000000000000000000000000000140000000000000000000000000000000000000000000000000000000000000018000000000000000000000000000000000000000000000000000000000000001a0000000000000000000000000000000000000000000000000000000000000002011111111111111111111111111111111111111111111111111111111111111110000000000000000000000000000000000000000000000000000000000000020000000000000000000000000f58a2e303e519f6a1b772137995871967e30391a00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000"
  from: "0x5b859e596c4285bf489e1bfa222b97db431da7ec"
  is: "0x000000000000000000000000000000000000000000114a4f8d1196dbc99ae4db"
  says: "on the off-ramp's word the pool pays 20,902,662 USD1 to an account it names"
  for: [what, evidence-3, justification, notes, whose]
- id: "held-55e5"
  call: "0xa1290d69c65a6fe4df752f95823fae25cb99e5a7"
  fn: "balanceOf(address)(uint256)"
  args: ["0x55e5a21b4ccc7fa502434ab1109d4ede0397ab25"]
  is: 12080366357037789794714
  says: "the rsETH pool holds 12,080 rsETH"
  for: [what, notes, whose]
- id: "registry-55e5"
  call: "0xb22764f98dd05c789929716d677382df22c05cb6"
  fn: "getPool(address)(address)"
  args: ["0xa1290d69c65a6fe4df752f95823fae25cb99e5a7"]
  is: "0x55e5a21b4ccc7fa502434ab1109d4ede0397ab25"
  says: "the token registry names that pool for rsETH"
  for: [notes]
- id: "limit-55e5"
  call: "0x55e5a21b4ccc7fa502434ab1109d4ede0397ab25"
  data: "0xaf58d59f00000000000000000000000000000000000000000000000015980d8672ad338a"
  is: "0x00000000000000000000000000000000000000000000001043561a8829300000000000000000000000000000000000000000000000000000000000006b2d04d7000000000000000000000000000000000000000000000000000000000000000100000000000000000000000000000000000000000000001043561a8829300000000000000000000000000000000000000000000000000000000c55f7bc23038e"
  says: "its limit for that chain lets out 300 rsETH now and refills 300 a day"
  for: [notes]
- id: "release-55e5"
  call: "0x55e5a21b4ccc7fa502434ab1109d4ede0397ab25"
  data: "0x390775370000000000000000000000000000000000000000000000000000000000000020000000000000000000000000000000000000000000000000000000000000010000000000000000000000000000000000000000000000000015980d8672ad338a000000000000000000000000000000000000000000000000000000000000dead00000000000000000000000000000000000000000000001043561a8829300000000000000000000000000000a1290d69c65a6fe4df752f95823fae25cb99e5a70000000000000000000000000000000000000000000000000000000000000140000000000000000000000000000000000000000000000000000000000000018000000000000000000000000000000000000000000000000000000000000001a0000000000000000000000000000000000000000000000000000000000000002011111111111111111111111111111111111111111111111111111111111111110000000000000000000000000000000000000000000000000000000000000020000000000000000000000000d68fefd0febf69b33ffa7c0d92c35a8532f77c8000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000"
  from: "0x5b859e596c4285bf489e1bfa222b97db431da7ec"
  is: "0x00000000000000000000000000000000000000000000001043561a8829300000"
  says: "on the off-ramp's word the pool pays 300 rsETH to an account it names"
  for: [notes]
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
  data: "0xaf58d59f00000000000000000000000000000000000000000000000015980d8672ad338a"
  is: "0x000000000000000000000000000000000000000000000ba58e545582d4800000000000000000000000000000000000000000000000000000000000006b2d04d70000000000000000000000000000000000000000000000000000000000000001000000000000000000000000000000000000000000000ba58e545582d4800000000000000000000000000000000000000000000000000000d3e2d51b4eaa0800"
  says: "its limit for that chain lets out 55,000 LINK now and refills 1,319,155 a day"
  for: [notes]
- id: "release-1b74"
  call: "0x1b7492c3bd23a4adb448710e4275ff14a5288932"
  data: "0x390775370000000000000000000000000000000000000000000000000000000000000020000000000000000000000000000000000000000000000000000000000000010000000000000000000000000000000000000000000000000015980d8672ad338a000000000000000000000000000000000000000000000000000000000000dead000000000000000000000000000000000000000000000ba58e545582d4800000000000000000000000000000514910771af9ca656af840dff83e8264ecf986ca0000000000000000000000000000000000000000000000000000000000000140000000000000000000000000000000000000000000000000000000000000018000000000000000000000000000000000000000000000000000000000000001a0000000000000000000000000000000000000000000000000000000000000002011111111111111111111111111111111111111111111111111111111111111110000000000000000000000000000000000000000000000000000000000000020000000000000000000000000fd61734df1ebb174d9d8a743b825ca9b7c82151600000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000"
  from: "0x5b859e596c4285bf489e1bfa222b97db431da7ec"
  is: "0x000000000000000000000000000000000000000000000ba58e545582d4800000"
  says: "on the off-ramp's word the pool pays 55,000 LINK to an account it names"
  for: [notes]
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
  data: "0x2422ac4500000000000000000000000000000000000000000000000015980d8672ad338a0000000000000000000000000000000000000000000000000000000000000000"
  is: "0x0000000000000000000000000000000000000000000000000000080c72b38f40000000000000000000000000000000000000000000000000000000006b2d04d700000000000000000000000000000000000000000000000000000000000000010000000000000000000000000000000000000000000000000000080c72b38f400000000000000000000000000000000000000000000000000000000092821a80000000000000000000000000000000000000000000000000000008da7e2bea60000000000000000000000000000000000000000000000000000000006b2d04d70000000000000000000000000000000000000000000000000000000000000001000000000000000000000000000000000000000000000000000008da7e2bea6000000000000000000000000000000000000000000000000000000000a128b6c0"
  says: "its limit for that chain lets out 9,734,513 syrupUSDT now and refills 233,608,320 a day"
  for: [notes]
- id: "release-55d5"
  call: "0x79209c183527bb0f1a8b51cd3c1a885d0021d429"
  data: "0x390775370000000000000000000000000000000000000000000000000000000000000020000000000000000000000000000000000000000000000000000000000000010000000000000000000000000000000000000000000000000015980d8672ad338a000000000000000000000000000000000000000000000000000000000000dead000000000000000000000000000000000000000000000000000008da7e2bea60000000000000000000000000356b8d89c1e1239cbbb9de4815c39a1474d5ba7d0000000000000000000000000000000000000000000000000000000000000140000000000000000000000000000000000000000000000000000000000000018000000000000000000000000000000000000000000000000000000000000001a0000000000000000000000000000000000000000000000000000000000000002011111111111111111111111111111111111111111111111111111111111111110000000000000000000000000000000000000000000000000000000000000020000000000000000000000000329ba3067e7b7a192463aed8ab4735d4c5454d2b00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000"
  from: "0x5b859e596c4285bf489e1bfa222b97db431da7ec"
  is: "0x000000000000000000000000000000000000000000000000000008da7e2bea60"
  says: "on the off-ramp's word the pool pays 9,734,513 syrupUSDT from the box to an account it names"
  for: [notes, whose]
- id: "close-lane"
  call: "0x80226fc0ee2b096224eeac085bb9a8cba1146f7d"
  fn: "applyRampUpdates((uint64,address)[],(uint64,address)[],(uint64,address)[])()"
  args: [[], [["1556008542357238666", "0x5b859e596c4285bf489e1bfa222b97db431da7ec"]], []]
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
  args: ["1556008542357238666", "0x408428bca0e24a25ac8baac1b70f64af257717c3"]
  is: true
  says: "the router also lists off-ramp 0x408428bc for this chain"
  for: [justification, notes]
- id: "newer-version"
  call: "0x408428bca0e24a25ac8baac1b70f64af257717c3"
  fn: "typeAndVersion()(string)"
  is: "OffRamp 2.0.0"
  says: "that off-ramp is the newer version"
  for: [justification, notes]
- id: "price-syrupusdt"
  call: "0x356b8d89c1e1239cbbb9de4815c39a1474d5ba7d"
  fn: "convertToAssets(uint256)(uint256)"
  args: [1000000]
  is: 1158592
  says: "one syrupUSDT redeems for 1.158592 USDT, which sets its price here"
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
  claims: "3fe31e297dc2acf2f4c8a9bb11c6e789b7ca0b80c1b629a46b850017b1d2827a"
- who: "parithosh:01a257b2-46d3, Claude"
  date: 2026-12-25
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: 6-of-16 ecrecover quorum, RMN blessing always true, off-ramp manual execution open to anyone, and each pool's release simulated from the listed off-ramp settle every claim; the value sums those pools"
  claims: "af8de3f02fc1742b8ea7825530527dc8eb7be60790f4d7d27fba28ae4f5df5cf"
- who: "CPerezz:census-01a28342-StampB, Claude"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: ecrecover over 6 of 16 OCR signers (f+1), isBlessed pure true, manual exec after 3,600s; figures recomputed from feeds and syrup rates at block: $38.1M once, $176.6M day, $233.3M pools"
  claims: "8e2c31abea00a03bc29410d3081b32cfb0553f781f33be7ab9208f17b50129bb"
related:
- commitstore-e4167750-ocr-don-ecdsa-signers
- commitstore-d8f93aff-rotate-signer-before-migrating
- hybridwithexternalmintertokenpool-36a72ed0-ccip-commit-signers
---

## What happens

This CommitStore takes message roots for CCIP's Mantle lane, on ECDSA signatures by 6 of 16 keys. Forged keys let anyone run fake messages an hour later. They pay about $38 million at once and $177 million in a day, from pools and lock boxes that hold $233 million.

## Evidence

- The [commit store](https://etherscan.io/address/0xd8f93aff87dc2aeee0d0b0df347bada861bff802#code) recovers each report signature with ecrecover and needs f+1 of them: 6 of its 16 signers.
- Its [risk network](https://etherscan.io/address/0x0b047953451a207743fb62541b21199b95190602#code) answers every blessing query with true, so no second check applies.
- The [GHO pool](https://etherscan.io/address/0x06179f7c1be40863405f374e7f5f8806c728660a) pays a forged message from Mantle: it holds 128.6 million GHO, with a limit of 5.0 million at once and 86.4 million a day.

## Reviewer notes

### Mechanism

Path: OCR2Base.transmit (line 192) runs CommitStore._report, which checks the curse and stores the root with a timestamp, then requires a configured transmitter as msg.sender (line 237) and exactly f+1 signatures (line 228; the commit store uses OCR2Base(false)), each recovered with ecrecover (line 256) to a distinct configured signer. At the block f = 5 and n = 16, so 6 signer keys and 1 transmitter key, 7 in all, commit any root. CommitStore.verify returns a root's timestamp only if isBlessed, but the risk network behind proxy 0x411de17f is RMN 2.1.0, whose isBlessed is pure and returns true: the blessing adds no key. The off-ramp 0x5b859e59 (EVM2EVMOffRamp 1.5.0) executes a committed message manually for anyone once 3,600 seconds have passed (line 337), so no execution key is needed; it calls the pool the token admin registry names, and the pool checks only that the Router lists the off-ramp. Its own aggregate rate limit is off. All 65 commit stores behind the Router's 1.2 and 1.5 off-ramps share these 16 signers and 16 transmitters, so the same 7 keys open every such lane. The owner, timelock 0x44835bbb (three-hour delay), can only set other ECDSA signers.

### Checks

- Header facts at block 26,700,000. It holds nothing itself; the value is what the pools and their lock boxes hold on this lane, $233,282,770, by basis `escrow`.
- What each pool holds and pays on this lane: GHO 128,634,224, 5,000,000 now and 86,400,000 a day; USD1 20,902,662, 22,000,000 now and 21,954,240 a day; rsETH 12,080, 300 now and 300 a day; LINK 317,697, 55,000 now and 1,319,155 a day. Each release was simulated from the off-ramp.
- The same money is on the holders' own cards (06179f7c, 36a72ed0, 55e5a21b, 1b7492c3) and on those of the other lanes: never add up the value or the amounts below.
- At block 26,700,000 forged messages on this lane pay about $38.1 million at once and $176.6 million in the first 24 hours: per priced pool or box, its balance or its limit plus a day's refill, the smaller.
- Signers and transmitters are read from storage slots 6 and 7 (16 each).
- Rated LOW (#5421, the lead, 2026-12-26): one router call by its owner, simulated, takes this off-ramp off; 0x408428bc (2.0.0) serves the chain. Not checked: that every token works there.
- Lock boxes: syrupUSDT 52,561,236 (55d5cd35), 9,734,513 now, 233,608,320 a day.
- Not in the value (no on-chain price): smaller ones.

### History

- 2026-12-13: scaffolded by tools/new_finding.py at block 26590000.
- 2026-12-14: confirmed MEDIUM by a second reader.
- 2026-12-25: value from $0 to what the pools and lock boxes hold; releases simulated.
- 2026-12-26: MEDIUM to LOW (#5421): one router setting closes the lane.
- 2026-12-26: syrup tokens priced and counted (#5500): $172,460,910 to $233,282,770.
