---
id: contract-39854df3-scroll-plonk-verifier-bn254
format: 2
title: Scroll version 7 and 8 bundle proofs rest on a forgeable BN254 verifier
status: candidate
severity: MEDIUM
justification: "A forged proof takes about $26 million; rejecting versions 7 and 8 leaves versions 9 and 10, forgeable too."
category: classical-exposure
pattern: PQ-7
study: top-callers-classification
as_of: 2026-11-18
block: 26438999
contract:
  address: '0x39854df30b3482ef546f68b8981fae5a2c426ea4'
  project: scroll
  code: bytecode
  code_url: https://etherscan.io/address/0x39854df30b3482ef546f68b8981fae5a2c426ea4#code
  copies: 1
  upgradeable: 'no'
value:
  usd: 25850916
  whose: users
  basis: escrow
activity:
  txs_90d: 0
impact: funds-loss
action: "Build a verifier with post-quantum security and register it for every open version (7 to 10) through updateVerifier."
evidence_level: executed
checks:
- id: sc-ver
  call: '0xa13baf47339d63b743e7da8741db5456dac1e556'
  fn: verifier()(address)
  is: '0x4cea3e866e7c57fd75cb0ca3e9f5f1151d4ead3f'
  says: ScrollChain checks bundle proofs through MultipleVersionRollupVerifier 0x4cea3e86
  for:
  - what
- id: get7
  call: '0x4cea3e866e7c57fd75cb0ca3e9f5f1151d4ead3f'
  fn: getVerifier(uint256,uint256)(address)
  args:
  - 7
  - 520997
  is: '0xc084a6de8b0f2742396572d6f110ec87ca9329ba'
  says: a version-7 bundle ending at the next batch is checked by 0xc084a6de
  for:
  - evidence-1
  - what
- id: get8
  call: '0x4cea3e866e7c57fd75cb0ca3e9f5f1151d4ead3f'
  fn: getVerifier(uint256,uint256)(address)
  args:
  - 8
  - 520997
  is: '0xa8d4702aa5c09af5dd1323e1842a43789021f485'
  says: a version-8 bundle ending at the next batch is checked by 0xa8d4702a
  for:
  - evidence-1
  - what
- id: plonk7
  call: '0xc084a6de8b0f2742396572d6f110ec87ca9329ba'
  fn: plonkVerifier()(address)
  is: '0x39854df30b3482ef546f68b8981fae5a2c426ea4'
  says: 0xc084a6de hands the proof to this contract
  for:
  - evidence-1
  - what
- id: plonk8
  call: '0xa8d4702aa5c09af5dd1323e1842a43789021f485'
  fn: plonkVerifier()(address)
  is: '0x39854df30b3482ef546f68b8981fae5a2c426ea4'
  says: 0xa8d4702a hands the proof to this contract
  for:
  - evidence-1
  - what
- id: fin-idx
  call: '0xa13baf47339d63b743e7da8741db5456dac1e556'
  fn: lastFinalizedBatchIndex()(uint256)
  is: 520996
  says: the last finalized batch is 520,996
  for:
  - what
- id: paused
  call: '0xa13baf47339d63b743e7da8741db5456dac1e556'
  fn: paused()(bool)
  is: false
  says: ScrollChain is not paused
  for:
  - what
- id: pair
  bytecode: '0x39854df30b3482ef546f68b8981fae5a2c426ea4'
  has: 60085afa
  says: the code calls the BN254 pairing precompile
  for:
  - evidence-3
  - what
- id: mul
  bytecode: '0x39854df30b3482ef546f68b8981fae5a2c426ea4'
  has: 60075afa
  says: the code calls the BN254 multiplication precompile
  for:
  - evidence-3
- id: code
  code: '0x39854df30b3482ef546f68b8981fae5a2c426ea4'
  is: contract
  bytes: 18498
  says: the address holds 18,498 bytes of code
  for:
  - evidence-3
- id: s-commit
  source: '0x0a20703878e68e587c59204cc0ea86098b8c3ba7'
  file: src/L1/rollup/ScrollChain.sol
  lines:
  - 342
  - 346
  has: external override OnlySequencer whenNotPaused whenEnforcedBatchNotEnabled
  says: the sequencer commits batches
  for:
  - what
- id: s-fin
  source: '0x0a20703878e68e587c59204cc0ea86098b8c3ba7'
  file: src/L1/rollup/ScrollChain.sol
  lines:
  - 374
  - 380
  has: external override OnlyProver whenNotPaused whenEnforcedBatchNotEnabled
  says: the prover finalizes bundles
  for:
  - what
- id: s-enf
  source: '0x0a20703878e68e587c59204cc0ea86098b8c3ba7'
  file: src/L1/rollup/ScrollChain.sol
  lines:
  - 398
  - 402
  has: external OnlyTopLevelCall
  says: in enforced batch mode any account can commit and finalize a batch
  for:
  - what
- id: s-ver
  source: '0x0a20703878e68e587c59204cc0ea86098b8c3ba7'
  file: src/L1/rollup/ScrollChain.sol
  lines:
  - 605
  - 607
  has: if (version < 7) {
  says: any batch version from 7 up is accepted
  for:
  - evidence-2
  - what
- id: s-proof
  source: '0x0a20703878e68e587c59204cc0ea86098b8c3ba7'
  file: src/L1/rollup/ScrollChain.sol
  line: 686
  has: IRollupVerifier(verifier).verifyBundleProof(version, batchIndex, aggrProof, publicInputs);
  says: finalizing checks the bundle proof for the batch's version
  for:
  - evidence-2
  - what
- id: s-root
  source: '0x0a20703878e68e587c59204cc0ea86098b8c3ba7'
  file: src/L1/rollup/ScrollChain.sol
  line: 577
  has: withdrawRoots[batchIndex] = withdrawRoot;
  says: a finalized bundle stores its withdraw root
  for:
  - what
- id: s-pause
  source: '0x0a20703878e68e587c59204cc0ea86098b8c3ba7'
  file: src/L1/rollup/ScrollChain.sol
  line: 497
  has: function setPause(bool _status) external onlyOwner {
  says: the owner can pause ScrollChain
  for:
  - justification
- id: m-owner
  call: '0x4cea3e866e7c57fd75cb0ca3e9f5f1151d4ead3f'
  fn: owner()(address)
  is: '0x798576400f7d662961ba15c6b3f3d813447a26a6'
  says: ScrollOwner 0x79857640 owns the verifier registry
  for:
  - justification
- id: upd-so
  call: '0x4cea3e866e7c57fd75cb0ca3e9f5f1151d4ead3f'
  data: '0x95512306000000000000000000000000000000000000000000000000000000000000000700000000000000000000000000000000000000000000000000000000000927c00000000000000000000000001111111111111111111111111111111111111111'
  from: '0x798576400f7d662961ba15c6b3f3d813447a26a6'
  is: 0x
  says: ScrollOwner can register a new version-7 verifier from batch 600,000
  for:
  - action
  - justification
- id: upd-x
  call: '0x4cea3e866e7c57fd75cb0ca3e9f5f1151d4ead3f'
  data: '0x95512306000000000000000000000000000000000000000000000000000000000000000700000000000000000000000000000000000000000000000000000000000927c00000000000000000000000001111111111111111111111111111111111111111'
  from: '0x1111111111111111111111111111111111111111'
  reverts_with: 'Ownable: caller is not the owner'
  says: a plain account cannot
  for:
  - notes
- id: so-role
  call: '0x798576400f7d662961ba15c6b3f3d813447a26a6'
  fn: callableRoles(address,bytes4)(bytes32[])
  args:
  - '0x4cea3e866e7c57fd75cb0ca3e9f5f1151d4ead3f'
  - '0x95512306'
  is:
  - '0xa35737ada2a80e3013b3b2c3a23e5f55c43393a64348742b3518ec0eff3de8e6'
  says: one role may call updateVerifier through ScrollOwner
  for:
  - justification
- id: so-n
  call: '0x798576400f7d662961ba15c6b3f3d813447a26a6'
  fn: getRoleMemberCount(bytes32)(uint256)
  args:
  - '0xa35737ada2a80e3013b3b2c3a23e5f55c43393a64348742b3518ec0eff3de8e6'
  is: 1
  says: one account holds it
  for:
  - justification
- id: so-m
  call: '0x798576400f7d662961ba15c6b3f3d813447a26a6'
  fn: getRoleMember(bytes32,uint256)(address)
  args:
  - '0xa35737ada2a80e3013b3b2c3a23e5f55c43393a64348742b3518ec0eff3de8e6'
  - 0
  is: '0x0cd4c0f24a0a9f3e2fe80ed385d8ad5a2ffeca44'
  says: the timelock 0x0cd4c0f2 holds it
  for:
  - action
  - justification
- id: t-delay
  call: '0x0cd4c0f24a0a9f3e2fe80ed385d8ad5a2ffeca44'
  fn: getMinDelay()(uint256)
  is: 0
  says: that timelock has no delay
  for:
  - justification
- id: t-prop
  call: '0x0cd4c0f24a0a9f3e2fe80ed385d8ad5a2ffeca44'
  fn: hasRole(bytes32,address)(bool)
  args:
  - '0xb09aa5aeb3702cfd50b6b62bc4532604938f21248a27a1d5ca736082b6819cc1'
  - '0xcca54b0916cee2186b47e9709bedcb7041a8f761'
  is: true
  says: Safe 0xcca54b09 is a proposer of the timelock
  for:
  - action
  - justification
- id: t-exec
  call: '0x0cd4c0f24a0a9f3e2fe80ed385d8ad5a2ffeca44'
  fn: hasRole(bytes32,address)(bool)
  args:
  - '0xd8aa0f3194971a2a116679f7c2090f6939c8d4e01a2a8d7e41d55e5351469e63'
  - '0xcca54b0916cee2186b47e9709bedcb7041a8f761'
  is: true
  says: and an executor
  for:
  - action
  - justification
- id: safe-thr
  call: '0xcca54b0916cee2186b47e9709bedcb7041a8f761'
  fn: getThreshold()(uint256)
  is: 3
  says: the Safe needs 3 signatures
  for:
  - justification
- id: safe-own
  call: '0xcca54b0916cee2186b47e9709bedcb7041a8f761'
  fn: getOwners()(address[])
  is:
  - '0x8460acc9a42d2cf07015a3e838df2e3ab37d30ae'
  - '0xebbeeaa424ae904508465a41c927be594c43dc68'
  - '0x6ae9233a6a66b5e4befb7f3d6bbad07873b1664b'
  - '0x716f84f747e2b75abb917ff0bcb0a71c41aa8831'
  says: of its 4 owners
  for:
  - notes
- id: msg-rollup
  call: '0x6774bcbd5cecef1336b5300fb5186a12ddd8b367'
  fn: rollup()(address)
  is: '0xa13baf47339d63b743e7da8741db5456dac1e556'
  says: the L1 messenger reads ScrollChain
  for:
  - what
  - whose
- id: msg-eth
  call: '0xca11bde05977b3631167028862be2a173976ca11'
  fn: getEthBalance(address)(uint256)
  args:
  - '0x6774bcbd5cecef1336b5300fb5186a12ddd8b367'
  is: '9534059722096410311309'
  says: the L1 messenger holds 9,534 ETH of bridged deposits
  for:
  - whose
- id: escrow-messenger-rollup
  call: '0x6774bcbd5cecef1336b5300fb5186a12ddd8b367'
  fn: rollup()(address)
  is: '0xa13baf47339d63b743e7da8741db5456dac1e556'
  says: L1ScrollMessenger trusts this ScrollChain.
  for:
  - what
  - notes
  - whose
- id: escrow-messenger-impl
  storage: '0x6774bcbd5cecef1336b5300fb5186a12ddd8b367'
  slot: '0x360894a13ba1a3210667c828492db98dca3e2076cc3735a920a3ca505d382bbc'
  is: '0x00000000000000000000000079b6eabffaa958fdf2aa2bf632878bd323dcbf69'
  says: L1ScrollMessenger runs the implementation at 0x79b6eabf.
  for:
  - what
  - notes
  - whose
- id: escrow-messenger-relay
  source: '0x79b6eabffaa958fdf2aa2bf632878bd323dcbf69'
  file: src/L1/L1ScrollMessenger.sol
  lines: [188, 189]
  has: require(IScrollChain(rollup).isBatchFinalized(_proof.batchIndex), "Batch is not finalized"); bytes32 _messageRoot = IScrollChain(rollup).withdrawRoots(_proof.batchIndex);
  says: The messenger relays an L2 message, with its ETH, against a finalized batch's withdraw root.
  for:
  - what
  - notes
  - whose
- id: escrow-messenger-eth
  call: '0xca11bde05977b3631167028862be2a173976ca11'
  fn: getEthBalance(address)(uint256)
  args:
  - '0x6774bcbd5cecef1336b5300fb5186a12ddd8b367'
  is: '9534059722096410311309'
  says: ETH held by L1ScrollMessenger, in wei.
  for:
  - what
  - notes
  - whose
- id: escrow-gateway-impl
  storage: '0xd8a791fe2be73eb6e6cf1eb0cb3f36adc9b3f8f9'
  slot: '0x360894a13ba1a3210667c828492db98dca3e2076cc3735a920a3ca505d382bbc'
  is: '0x000000000000000000000000ff8238be22cc583b3d69a76da9d84da7788c0ee9'
  says: The standard ERC20 gateway runs the implementation at 0xff8238be.
  for:
  - what
  - notes
  - whose
- id: escrow-gateway-pay
  source: '0xff8238be22cc583b3d69a76da9d84da7788c0ee9'
  file: src/L1/gateways/L1ERC20Gateway.sol
  lines: [69, 74]
  has: IERC20Upgradeable(_l1Token).safeTransfer(_to, _amount);
  says: A gateway pays out a withdrawal relayed by the messenger from its L2 counterpart.
  for:
  - what
  - notes
  - whose
- id: escrow-gateway-counterpart
  source: '0xff8238be22cc583b3d69a76da9d84da7788c0ee9'
  file: src/libraries/gateway/ScrollGatewayBase.sol
  line: 59
  has: if (counterpart != IScrollMessenger(messenger).xDomainMessageSender()) {
  says: The gateway accepts only a message the messenger relays from its counterpart.
  for:
  - what
  - notes
  - whose
- id: escrow-gw-default
  call: '0xf8b1378579659d8f7ee5f3c929c2f3e332e41fd6'
  fn: defaultERC20Gateway()(address)
  is: '0xd8a791fe2be73eb6e6cf1eb0cb3f36adc9b3f8f9'
  says: Scroll's gateway router sends tokens with no gateway of their own through the standard ERC20 gateway.
  for:
  - what
  - notes
  - whose
- id: escrow-gw-usdc
  call: '0xf8b1378579659d8f7ee5f3c929c2f3e332e41fd6'
  fn: getERC20Gateway(address)(address)
  args:
  - '0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48'
  is: '0xf1af3b23de0a5ca3cab7261cb0061c0d779a5c7b'
  says: Scroll's gateway router sends USDC through this gateway.
  for:
  - what
  - notes
  - whose
- id: escrow-gw-wsteth
  call: '0xf8b1378579659d8f7ee5f3c929c2f3e332e41fd6'
  fn: getERC20Gateway(address)(address)
  args:
  - '0x7f39c581f595b53c5cb19bd0b3f8da6c935e2ca0'
  is: '0x6625c6332c9f91f2d27c304e729b86db87a3f504'
  says: Scroll's gateway router sends wstETH through this gateway.
  for:
  - what
  - notes
  - whose
- id: escrow-gw-dai
  call: '0xf8b1378579659d8f7ee5f3c929c2f3e332e41fd6'
  fn: getERC20Gateway(address)(address)
  args:
  - '0x6b175474e89094c44da98b954eedeac495271d0f'
  is: '0x67260a8b73c5b77b55c1805218a42a7a6f98f515'
  says: Scroll's gateway router sends DAI through this gateway.
  for:
  - what
  - notes
  - whose
- id: escrow-usdt
  call: '0xdac17f958d2ee523a2206206994597c13d831ec7'
  fn: balanceOf(address)(uint256)
  args:
  - '0xd8a791fe2be73eb6e6cf1eb0cb3f36adc9b3f8f9'
  is: '4129438382165'
  says: USDT held by Scroll's standard ERC20 gateway, in raw token units.
  for:
  - what
  - notes
  - whose
- id: escrow-usdc
  call: '0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48'
  fn: balanceOf(address)(uint256)
  args:
  - '0xf1af3b23de0a5ca3cab7261cb0061c0d779a5c7b'
  is: '3907017615715'
  says: USDC held by Scroll's USDC gateway, in raw token units.
  for:
  - what
  - notes
  - whose
- id: escrow-wsteth
  call: '0x7f39c581f595b53c5cb19bd0b3f8da6c935e2ca0'
  fn: balanceOf(address)(uint256)
  args:
  - '0x6625c6332c9f91f2d27c304e729b86db87a3f504'
  is: '132725821873502182915'
  says: wstETH held by Scroll's wstETH gateway, in raw token units.
  for:
  - what
  - notes
  - whose
- id: escrow-wbtc
  call: '0x2260fac5e5542a773aa44fbcfedf7c193bc2c599'
  fn: balanceOf(address)(uint256)
  args:
  - '0xd8a791fe2be73eb6e6cf1eb0cb3f36adc9b3f8f9'
  is: '379805315'
  says: WBTC held by Scroll's standard ERC20 gateway, in raw token units.
  for:
  - what
  - notes
  - whose
- id: escrow-dai
  call: '0x6b175474e89094c44da98b954eedeac495271d0f'
  fn: balanceOf(address)(uint256)
  args:
  - '0x67260a8b73c5b77b55c1805218a42a7a6f98f515'
  is: '55701598057834655132192'
  says: DAI held by Scroll's DAI gateway, in raw token units.
  for:
  - what
  - notes
  - whose
- id: escrow-weeth
  call: '0xcd5fe23c85820f7b72d0926fc9b05b43e359b7ee'
  fn: balanceOf(address)(uint256)
  args:
  - '0xd8a791fe2be73eb6e6cf1eb0cb3f36adc9b3f8f9'
  is: '2569026889957972256'
  says: weETH held by Scroll's standard ERC20 gateway, in raw token units.
  for:
  - what
  - notes
  - whose
- id: escrow-reth
  call: '0xae78736cd615f374d3085123a210448e74fc6393'
  fn: balanceOf(address)(uint256)
  args:
  - '0xd8a791fe2be73eb6e6cf1eb0cb3f36adc9b3f8f9'
  is: '3488656340747395088'
  says: rETH held by Scroll's standard ERC20 gateway, in raw token units.
  for:
  - what
  - notes
  - whose
- id: escrow-uni
  call: '0x1f9840a85d5af5bf1d1762f925bdaddc4201f984'
  fn: balanceOf(address)(uint256)
  args:
  - '0xd8a791fe2be73eb6e6cf1eb0cb3f36adc9b3f8f9'
  is: '688924870658712573328'
  says: UNI held by Scroll's standard ERC20 gateway, in raw token units.
  for:
  - what
  - notes
  - whose
- id: escrow-aave
  call: '0x7fc66500c84a76ad7e9c93437bfc5ac33e2ddae9'
  fn: balanceOf(address)(uint256)
  args:
  - '0xd8a791fe2be73eb6e6cf1eb0cb3f36adc9b3f8f9'
  is: '2178807450984278964'
  says: AAVE held by Scroll's standard ERC20 gateway, in raw token units.
  for:
  - what
  - notes
  - whose
- id: escrow-crv
  call: '0xd533a949740bb3306d119cc777fa900ba034cd52'
  fn: balanceOf(address)(uint256)
  args:
  - '0xd8a791fe2be73eb6e6cf1eb0cb3f36adc9b3f8f9'
  is: '216098245128865133065'
  says: CRV held by Scroll's standard ERC20 gateway, in raw token units.
  for:
  - what
  - notes
  - whose
- id: escrow-lusd
  call: '0x5f98805a4e8be255a32880fdec7f6728c6568ba0'
  fn: balanceOf(address)(uint256)
  args:
  - '0xd8a791fe2be73eb6e6cf1eb0cb3f36adc9b3f8f9'
  is: '670735457834987565074'
  says: LUSD held by Scroll's standard ERC20 gateway, in raw token units.
  for:
  - what
  - notes
  - whose
- id: "false-root-pays"
  call: "0xca11bde05977b3631167028862be2a173976ca11"
  data: "0x82ad56cb0000000000000000000000000000000000000000000000000000000000000020000000000000000000000000000000000000000000000000000000000000000400000000000000000000000000000000000000000000000000000000000000800000000000000000000000000000000000000000000000000000000000000260000000000000000000000000000000000000000000000000000000000000054000000000000000000000000000000000000000000000000000000000000006000000000000000000000000006774bcbd5cecef1336b5300fb5186a12ddd8b367000000000000000000000000000000000000000000000000000000000000000100000000000000000000000000000000000000000000000000000000000000600000000000000000000000000000000000000000000000000000000000000144c311b6fc000000000000000000000000bebebebebebebebebebebebebebebebebebebebe000000000000000000000000bebebebebebebebebebebebebebebebebebebebe000000000000000000000000000000000000000000000204d7a863a223ff3a8d000000000000000000000000000000000000000000000000000000000000000100000000000000000000000000000000000000000000000000000000000000c000000000000000000000000000000000000000000000000000000000000000e00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000007f32400000000000000000000000000000000000000000000000000000000000000400000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000006774bcbd5cecef1336b5300fb5186a12ddd8b367000000000000000000000000000000000000000000000000000000000000000100000000000000000000000000000000000000000000000000000000000000600000000000000000000000000000000000000000000000000000000000000244c311b6fc000000000000000000000000e2b4795039517653c5ae8c2a9bfdd783b48f447a000000000000000000000000d8a791fe2be73eb6e6cf1eb0cb3f36adc9b3f8f90000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000200000000000000000000000000000000000000000000000000000000000000c000000000000000000000000000000000000000000000000000000000000001e000000000000000000000000000000000000000000000000000000000000000e484bd13b0000000000000000000000000dac17f958d2ee523a2206206994597c13d831ec7000000000000000000000000f55bec9cafdbe8730f096aa55dad6d22d44099df000000000000000000000000bebebebebebebebebebebebebebebebebebebebe000000000000000000000000bebebebebebebebebebebebebebebebebebebebe000000000000000000000000000000000000000000000000000003c175b5385500000000000000000000000000000000000000000000000000000000000000c0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000007f3230000000000000000000000000000000000000000000000000000000000000040000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000ca11bde05977b3631167028862be2a173976ca110000000000000000000000000000000000000000000000000000000000000001000000000000000000000000000000000000000000000000000000000000006000000000000000000000000000000000000000000000000000000000000000244d2301cc000000000000000000000000bebebebebebebebebebebebebebebebebebebebe00000000000000000000000000000000000000000000000000000000000000000000000000000000dac17f958d2ee523a2206206994597c13d831ec700000000000000000000000000000000000000000000000000000000000000010000000000000000000000000000000000000000000000000000000000000060000000000000000000000000000000000000000000000000000000000000002470a08231000000000000000000000000bebebebebebebebebebebebebebebebebebebebe00000000000000000000000000000000000000000000000000000000"
  is: "0x00000000000000000000000000000000000000000000000000000000000000200000000000000000000000000000000000000000000000000000000000000004000000000000000000000000000000000000000000000000000000000000008000000000000000000000000000000000000000000000000000000000000000e0000000000000000000000000000000000000000000000000000000000000014000000000000000000000000000000000000000000000000000000000000001c0000000000000000000000000000000000000000000000000000000000000000100000000000000000000000000000000000000000000000000000000000000400000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000100000000000000000000000000000000000000000000000000000000000000400000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000100000000000000000000000000000000000000000000000000000000000000400000000000000000000000000000000000000000000000000000000000000020000000000000000000000000000000000000000000000204d7a863a223ff3a8d000000000000000000000000000000000000000000000000000000000000000100000000000000000000000000000000000000000000000000000000000000400000000000000000000000000000000000000000000000000000000000000020000000000000000000000000000000000000000000000000000003c175b53855"
  override: {"0xa13baf47339d63b743e7da8741db5456dac1e556": {"stateDiff": {"0x2707c91e9e9b42d83ef49f68642da9964f2d428ee00b16d9a0b234a19a83ce87": "0xb8233d5a7e4dc993a489428bb2418ec6f665149e7ba432c0e482a63f75ddeb43", "0x69059ae6402371b40f03f3436118007a529ed2e94f865e0d6b687a88098379aa": "0x4ad2146ca8a1d64edde3e09f0b3890df5c315c611ed6ba58176a19ebda917038"}}}
  says: "with false withdraw roots stored, the messenger pays its 9,534.06 ETH and a gateway its 4,129,438.38 USDT"
  for: [what, justification, notes]
- id: "true-root-refused"
  call: "0xca11bde05977b3631167028862be2a173976ca11"
  data: "0x82ad56cb0000000000000000000000000000000000000000000000000000000000000020000000000000000000000000000000000000000000000000000000000000000400000000000000000000000000000000000000000000000000000000000000800000000000000000000000000000000000000000000000000000000000000260000000000000000000000000000000000000000000000000000000000000054000000000000000000000000000000000000000000000000000000000000006000000000000000000000000006774bcbd5cecef1336b5300fb5186a12ddd8b367000000000000000000000000000000000000000000000000000000000000000100000000000000000000000000000000000000000000000000000000000000600000000000000000000000000000000000000000000000000000000000000144c311b6fc000000000000000000000000bebebebebebebebebebebebebebebebebebebebe000000000000000000000000bebebebebebebebebebebebebebebebebebebebe000000000000000000000000000000000000000000000204d7a863a223ff3a8d000000000000000000000000000000000000000000000000000000000000000100000000000000000000000000000000000000000000000000000000000000c000000000000000000000000000000000000000000000000000000000000000e00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000007f32400000000000000000000000000000000000000000000000000000000000000400000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000006774bcbd5cecef1336b5300fb5186a12ddd8b367000000000000000000000000000000000000000000000000000000000000000100000000000000000000000000000000000000000000000000000000000000600000000000000000000000000000000000000000000000000000000000000244c311b6fc000000000000000000000000e2b4795039517653c5ae8c2a9bfdd783b48f447a000000000000000000000000d8a791fe2be73eb6e6cf1eb0cb3f36adc9b3f8f90000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000200000000000000000000000000000000000000000000000000000000000000c000000000000000000000000000000000000000000000000000000000000001e000000000000000000000000000000000000000000000000000000000000000e484bd13b0000000000000000000000000dac17f958d2ee523a2206206994597c13d831ec7000000000000000000000000f55bec9cafdbe8730f096aa55dad6d22d44099df000000000000000000000000bebebebebebebebebebebebebebebebebebebebe000000000000000000000000bebebebebebebebebebebebebebebebebebebebe000000000000000000000000000000000000000000000000000003c175b5385500000000000000000000000000000000000000000000000000000000000000c0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000007f3230000000000000000000000000000000000000000000000000000000000000040000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000ca11bde05977b3631167028862be2a173976ca110000000000000000000000000000000000000000000000000000000000000001000000000000000000000000000000000000000000000000000000000000006000000000000000000000000000000000000000000000000000000000000000244d2301cc000000000000000000000000bebebebebebebebebebebebebebebebebebebebe00000000000000000000000000000000000000000000000000000000000000000000000000000000dac17f958d2ee523a2206206994597c13d831ec700000000000000000000000000000000000000000000000000000000000000010000000000000000000000000000000000000000000000000000000000000060000000000000000000000000000000000000000000000000000000000000002470a08231000000000000000000000000bebebebebebebebebebebebebebebebebebebebe00000000000000000000000000000000000000000000000000000000"
  is: "0x0000000000000000000000000000000000000000000000000000000000000020000000000000000000000000000000000000000000000000000000000000000400000000000000000000000000000000000000000000000000000000000000800000000000000000000000000000000000000000000000000000000000000160000000000000000000000000000000000000000000000000000000000000024000000000000000000000000000000000000000000000000000000000000002c000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000040000000000000000000000000000000000000000000000000000000000000006408c379a00000000000000000000000000000000000000000000000000000000000000020000000000000000000000000000000000000000000000000000000000000000d496e76616c69642070726f6f66000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000040000000000000000000000000000000000000000000000000000000000000006408c379a00000000000000000000000000000000000000000000000000000000000000020000000000000000000000000000000000000000000000000000000000000000d496e76616c69642070726f6f66000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000010000000000000000000000000000000000000000000000000000000000000040000000000000000000000000000000000000000000000000000000000000002000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000001000000000000000000000000000000000000000000000000000000000000004000000000000000000000000000000000000000000000000000000000000000200000000000000000000000000000000000000000000000000000000000000000"
  says: "against the real roots the same withdrawals are refused"
  for: [notes]
- id: "escrow-version-10"
  call: '0x4cea3e866e7c57fd75cb0ca3e9f5f1151d4ead3f'
  fn: latestVerifier(uint256)(uint64,address)
  args:
  - 10
  is: [0, '0xb15417122fb6e853d84e498517268d33d7301e74']
  says: The rollup verifier's latest verifier for batch version 10.
  for: [notes]
- id: setting-run
  ref: 'https://github.com/ethereum/pq-chain-analysis/blob/f804ff9add0552adf6bf62fb62e7c2a21a69f3f5/study-low/README.md'
  says: the record of the fork run of this setting, with its scripts and output
  for:
  - justification
  - action
  - evidence-2
  - notes
sources:
- study: top-callers-classification
  who: hand classification (Claude Opus agents reading verified source and bytecode)
  date: 2026-11-04
  by: ai-assisted
  verdict: reported
  rating: ''
- study: top-callers-classification
  who: hand classification (Claude Opus agents reading verified source and bytecode), for 0x9f66505c
  date: 2026-11-04
  by: ai-assisted
  verdict: reported
  rating: ''
- study: top-callers-classification
  who: Review13 (0x9f66505c deployer, wrapper and caller trace; Scroll verifier registry reads)
  date: 2026-11-17
  by: ai-assisted
  verdict: confirmed
  rating: LOW
- study: top-callers-classification
  who: Review14 (verified source of the current verifier, verifier registry and bridge reads)
  date: 2026-11-17
  by: ai-assisted
  verdict: confirmed
  rating: MEDIUM
- study: top-callers-classification
  who: hand classification (Claude Opus agents reading verified source and bytecode), for 0x39854df3
  date: 2026-11-04
  by: ai-assisted
  verdict: reported
  rating: ''
- study: top-callers-classification
  who: Review01 (0x39854df3 creator, last caller trace, bytecode constants, verifier registry reads)
  date: 2026-11-17
  by: ai-assisted
  verdict: confirmed
  rating: MEDIUM
reviews:
- who: r-39854df3, the row's refuter
  date: 2026-12-01
  by: ai-assisted
  verdict: confirmed
  note: agree, no objection
- who: reader-1, the reader who settled the row
  date: 2026-12-01
  by: ai-assisted
  verdict: confirmed
  rating: LOW
  note: 're-rated: Quantum exposure (PQ-7): Scroll''s version 7 and 8 bundles still reach this BN254 PLONK verifier;
    the Safe 0xcca54b09 can replace it or pause ScrollChain through a timelock with no delay (other proposers not
    listed): LOW (candidate). Re-rated MEDIUM to LOW. Refuter agreed.'
- who: "parithosh:01a25a43-beea, Claude"
  date: 2026-12-25
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: Versions 7 and 8 still resolve to wrappers on this verifier; with a false root stored the messenger pays its 9,534.06 ETH and a gateway its USDT, and against the real roots neither pays."
  claims: "a290185bd2a967313042087bd4637be0d4dfb1b56f45def80170d54e368e33b5"
- who: "CPerezz:census-01a28342-StampE, Claude"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: Checks show versions 7 and 8 route to this BN254 verifier, ScrollChain stores the withdraw root after verifyBundleProof, the messenger/gateways pay against it; no other card covers it."
  claims: "eafd295ca0ecd472fbf84aa940840cad80ed22c0504e06fd859209fbacb33a66"
related:
- contract-749fc77a-scroll-plonk-verifier-bn254
- openvmhalo2verifier-0d2a59fd-plonk-verifier-bn254
---

## What happens

ScrollChain checks version 7 and 8 bundle proofs with this contract, and a new batch may still use them. With the setup trapdoor, a sequencer and prover, or anyone in enforced batch mode, finalizes a false withdraw root. Scroll's messenger and gateways, about $26 million, then pay out against it.

## Evidence

- [MultipleVersionRollupVerifier](https://etherscan.io/address/0x4cea3e866e7c57fd75cb0ca3e9f5f1151d4ead3f#code) routes versions 7 and 8 to wrappers whose plonkVerifier is this contract.
- [ScrollChain](https://etherscan.io/address/0x0a20703878e68e587c59204cc0ea86098b8c3ba7#code) accepts any batch version from 7 up. In a [fork run](https://github.com/ethereum/pq-chain-analysis/blob/f804ff9add0552adf6bf62fb62e7c2a21a69f3f5/study-low/README.md), after Scroll's Safe made versions 7 and 8 reject every proof, versions 9 and 10 took the same forgery.
- [The code](https://etherscan.io/address/0x39854df30b3482ef546f68b8981fae5a2c426ea4#code) calls the BN254 multiplication and pairing precompiles.

## Reviewer notes

### Mechanism

ScrollChain (proxy 0xa13baf47, implementation 0x0a207038) has an immutable verifier, MultipleVersionRollupVerifier 0x4cea3e86. finalizeBundlePostEuclidV2 (OnlyProver, whenNotPaused) and, in enforced batch mode, commitAndFinalizeBatch (any top-level caller) call verifyBundleProof(version, batchIndex, ...) and then store the withdraw root (line 577). Commits accept any version >= 7 (line 605). getVerifier(7, 520997) and getVerifier(8, 520997) return 0xc084a6de and 0xa8d4702a, whose plonkVerifier() is this contract, a Halo2 KZG verifier using BN254 ecMul, ecAdd and pairing. With the BN254 setup trapdoor a quantum attacker proves a false bundle under version 7 or 8. Gates before the proof: the sequencer and prover allow-lists in normal mode (their ECDSA keys are themselves forgeable), or the enforced-mode delays, after which anyone may commit and finalize. updateVerifier on the registry is onlyOwner; the owner is ScrollOwner 0x79857640, where one role, held only by timelock 0x0cd4c0f2 (min delay 0), may call it; Safe 1.4.1 0xcca54b09 (3 of 4) is that timelock's proposer and executor. Registering a new verifier from the next batch index closes the path; the Safe owners' ECDSA keys could reopen it.

### Checks

- Header facts: this address alone, at block 26,438,999.
- Ruled out: Newer versions 9 and 10 use other wrappers; they do not remove versions 7 and 8, which still resolve for the next batch (get7, get8).
- Ruled out: Other timelock proposers may exist: the role is not enumerable, and only the Scroll Safes named in public lists were tested.
- Ruled out: Existing candidate card contract-39854df3-plonk-verifier-bn254 covers this address.
- Value: the messenger's ETH and the priced tokens of Scroll's gateways, the same money as on the version 10 verifier's card (0x0d2a59fd): don't add them up. No delay or cap follows once a bundle is final.
- Fork run at block 26,700,000: before the setting, versions 7 and 8 released all of the messenger's ETH and the USDT gateway's balance. After it, versions 9 and 10 released the same.
- The sibling contract-749fc77a counts the same $25,850,916: don't add them up.

### History

- 2026-11-04: reported by study top-callers-classification.
- 2026-12-01: reviewed again and rewritten from checks that were re-run.
- 2026-12-25: valued at what a forged proof or signature releases, as escrow (was 0, held), for #5321; the payout against a false root simulated. LOW kept under R1/R2.
- 2026-12-26: LOW to MEDIUM (step 3): the setting leaves versions 9 and 10, which accept the same forgery. No post-quantum verifier exists to switch to (the owner's reason of 2026-12-26).
