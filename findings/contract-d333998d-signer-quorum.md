---
id: contract-d333998d-signer-quorum
format: 2
title: "Hyperlane module for three chains trusts two of three ECDSA validator keys"
status: confirmed
severity: MEDIUM
justification: "Two forged keys pass any message; the owner can switch the module, but no post-quantum one exists to switch to."
category: quantum-exposure
pattern: PQ-5
study:
as_of: 2026-12-24
block: 26700000
contract:
  address: "0xd333998d75e49efc88037aacc07a357e4b17e808"
  name:
  project:
  label:
  code: bytecode
  code_url: https://etherscan.io/address/0xd333998d75e49efc88037aacc07a357e4b17e808#code
  proxy_of:
  copies: 1
  family:
  upgradeable: "no"
  admin: "none"
value:
  usd: 55290749
  whose: users
  basis: "escrow"
activity:
  txs_90d:
  last:
impact: funds-loss
action: "Deploy a module that checks post-quantum signatures and make it the default; pause the bridge if a forgery got in first."
evidence_level: bytecode
checks:
- id: vt
  call: '0xd333998d75e49efc88037aacc07a357e4b17e808'
  fn: validatorsAndThreshold(bytes)(address[],uint8)
  args:
  - 0x
  is:
  - - '0x56b6550f73b888906a3a510cc6defcfa62e6754a'
    - '0xc350b0c4f7d852a8b4678c350d93998604d357a7'
    - '0xd1c2e530023ac78687404650cff9f458500c3343'
  - 2
  says: the module names 3 validators and a threshold of 2
  for:
  - evidence-1
  - what
- id: set-in-code
  bytecode: '0xd333998d75e49efc88037aacc07a357e4b17e808'
  has: 00000000000000000000000056b6550f73b888906a3a510cc6defcfa62e6754a000000000000000000000000c350b0c4f7d852a8b4678c350d93998604d357a7000000000000000000000000d1c2e530023ac78687404650cff9f458500c3343
  says: the validators stand in the module's own code, so nothing can change them
  for:
  - evidence-1
  - upgradeable
- id: recover
  bytecode: '0x6ce8c44716bd11ffbeacc23687b43b87495a479d'
  has: 6020604051602081039080840390855afa
  says: the implementation calls ecrecover with all remaining gas
  for:
  - evidence-1
  - what
- id: clone
  bytecode: '0xd333998d75e49efc88037aacc07a357e4b17e808'
  has: 736ce8c44716bd11ffbeacc23687b43b87495a479d
  says: the code is a small proxy that pushes this one implementation address
  for:
  - notes
- id: no-owner
  call: '0xd333998d75e49efc88037aacc07a357e4b17e808'
  fn: owner()(address)
  reverts: true
  says: the module answers no owner call
  for:
  - notes
- id: route-ism
  call: '0x8932fe7726c1ee743f662f485c3e5a5d1d595f71'
  data: '0xde523cf3'
  reverts: true
  says: the route names no module of its own, so the Mailbox default applies
  for:
  - evidence-2
  - what
- id: default-ism
  call: '0x599899e6b3b1362ba2460d125756a738ec1592d6'
  data: '0x6e5f516e'
  is: '0x0000000000000000000000000973ca0311c5603460d486ac3e37180c6e92a213'
  says: the Mailbox's default module
  for:
  - evidence-2
  - what
- id: step-1
  call: '0x0973ca0311c5603460d486ac3e37180c6e92a213'
  data: '0x15ce45a2000000000000000000000000000000000000000000000000000000000000002000000000000000000000000000000000000000000000000000000000000000cd03000c4ea6000000380000000000000000000000008932fe7726c1ee743f662f485c3e5a5d1d595f71000000010000000000000000000000008932fe7726c1ee743f662f485c3e5a5d1d595f710000000000000000000000000000000000000000000000000000000000000001a5e92f3efb6826155f1f728e162af9d7cda33a574a1153b58f03ea01cc37e5680000000000000000000000001649cbfe6ca337d4203c19d583a581cef478aa57000000000000000000000000000000000000000000000001e5b8fa8fe2ac000000000000000000000000000000000000000000'
  is: '0x000000000000000000000000d333998d75e49efc88037aacc07a357e4b17e808'
  says: for a message from Binance Smart Chain, 0x0973ca03 hands the check to 0xd333998d
  for:
  - evidence-2
- id: holds-8932fe-dai
  call: '0x6b175474e89094c44da98b954eedeac495271d0f'
  fn: balanceOf(address)(uint256)
  args:
  - '0x8932fe7726c1ee743f662f485c3e5a5d1d595f71'
  is: '52888401613158195267015398'
  says: the route 0x8932fe77 holds 52,888,401.6132 DAI
  for:
  - what
  - evidence-2
- id: holds-8932fe-usdt
  call: '0xdac17f958d2ee523a2206206994597c13d831ec7'
  fn: balanceOf(address)(uint256)
  args:
  - '0x8932fe7726c1ee743f662f485c3e5a5d1d595f71'
  is: '1310744421543'
  says: the route 0x8932fe77 holds 1,310,744.4215 USDT
  for:
  - what
  - evidence-2
- id: holds-8932fe-usdc
  call: '0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48'
  fn: balanceOf(address)(uint256)
  args:
  - '0x8932fe7726c1ee743f662f485c3e5a5d1d595f71'
  is: '602682795963'
  says: the route 0x8932fe77 holds 602,682.7960 USDC
  for:
  - what
  - evidence-2
- id: dai-limit
  call: '0x8932fe7726c1ee743f662f485c3e5a5d1d595f71'
  data: '0x35075b52a5e92f3efb6826155f1f728e162af9d7cda33a574a1153b58f03ea01cc37e568'
  is: '0x000000000000000000000000000000000000000000108b2a2c280290940000000000000000000000000000000000000000000000000007def408d1ea382bc00000000000000000000000000000000000000000000010834b381f30a65bd44000000000000000000000000000000000000000000000000000000000006b2bc9d7'
  says: the bridge's limit is 20 million DAI a day
  for:
  - what
  - notes
- id: limit-src
  source: '0xc625deaabc944b503d81dd2f8b39f844c2b04791'
  file: contracts/HyperlaneTokenBridge.sol
  line: 294
  has: if (cfg.current24hAmount + amountLocal > cfg.dailyLimit) {
  says: a message above the daily limit is booked as a claim, not paid
  for:
  - what
  - notes
- id: limit-usdt
  call: '0x8932fe7726c1ee743f662f485c3e5a5d1d595f71'
  data: '0x35075b528b1a1d9c2b109e527c9134b25b1a1833b16b6594f92daa9f6d9b7a6024bce9d0'
  is: '0x000000000000000000000000000000000000000000000000000009184e72a00000000000000000000000000000000000000000000000000000000000289fd3860000000000000000000000000000000000000000000000000000091825d2cc7a000000000000000000000000000000000000000000000000000000006b2bc1df'
  says: the bridge's daily limit for USDT
  for:
  - notes
- id: limit-usdc
  call: '0x8932fe7726c1ee743f662f485c3e5a5d1d595f71'
  data: '0x35075b52d6aca1be9729c13d677335161321649cccae6a591554772516700f986f942eaa'
  is: '0x000000000000000000000000000000000000000000000000000009184e72a0000000000000000000000000000000000000000000000000000000000000f29d60000000000000000000000000000000000000000000000000000009184d8002a0000000000000000000000000000000000000000000000000000000006b2bb513'
  says: the bridge's daily limit for USDC
  for:
  - notes
- id: limit-eth
  call: '0x8932fe7726c1ee743f662f485c3e5a5d1d595f71'
  data: '0x35075b52aaaebeba3810b1e6b70781f14b2d72c1cb89c0b2b320c43bb67ff79f562f5ff4'
  is: '0x00000000000000000000000000000000000000000000d3c21bcecceda1000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000d3c21bcecceda1000000000000000000000000000000000000000000000000000000000000006b2d04d7'
  says: the bridge's daily limit for ETH
  for:
  - notes
- id: owner-upgrades
  call: '0x8932fe7726c1ee743f662f485c3e5a5d1d595f71'
  data: '0x4f1ef286000000000000000000000000c625deaabc944b503d81dd2f8b39f844c2b0479100000000000000000000000000000000000000000000000000000000000000400000000000000000000000000000000000000000000000000000000000000000'
  from: '0x73d7297753f47414a436c1b4123c5113917a496d'
  is: 0x
  says: the owner account can upgrade the bridge at the block
  for:
  - what
  - evidence-3
  - notes
- id: other-upgrades
  call: '0x8932fe7726c1ee743f662f485c3e5a5d1d595f71'
  data: '0x4f1ef286000000000000000000000000c625deaabc944b503d81dd2f8b39f844c2b0479100000000000000000000000000000000000000000000000000000000000000400000000000000000000000000000000000000000000000000000000000000000'
  from: '0x2222222222222222222222222222222222222222'
  reverts: true
  says: another account cannot
  for:
  - evidence-3
  - notes
- id: bridge-owner
  call: '0x8932fe7726c1ee743f662f485c3e5a5d1d595f71'
  fn: owner()(address)
  is: '0x73d7297753f47414a436c1b4123c5113917a496d'
  says: the owner of the bridge
  for:
  - evidence-3
  - justification
  - action
  - notes
- id: owner-sent
  nonce: '0x73d7297753f47414a436c1b4123c5113917a496d'
  min: 10
  says: the owner has sent transactions, so its public key is known
  for:
  - evidence-3
  - notes
- id: proxy-admin
  storage: '0x599899e6b3b1362ba2460d125756a738ec1592d6'
  slot: '0xb53127684a568b3173ae13b9f8a6016e243e63b6e8ee1178d6a717850b5d6103'
  is: '0x000000000000000000000000f1075ad0d1d3a28820aa69c913dbeab339f7388d'
  says: the proxy admin that can upgrade the Mailbox
  for:
  - action
  - notes
- id: proxy-admin-owner
  call: '0xf1075ad0d1d3a28820aa69c913dbeab339f7388d'
  fn: owner()(address)
  is: '0x73d7297753f47414a436c1b4123c5113917a496d'
  says: the same account owns that proxy admin
  for:
  - justification
  - action
  - notes
- id: can-change
  call: '0x599899e6b3b1362ba2460d125756a738ec1592d6'
  fn: owner()(address)
  is: '0x73d7297753f47414a436c1b4123c5113917a496d'
  says: the owner of the Mailbox, who sets its default module, one account
  for:
  - justification
  - action
  - notes
- id: setter-owner
  call: '0x599899e6b3b1362ba2460d125756a738ec1592d6'
  data: '0xf794687a000000000000000000000000d333998d75e49efc88037aacc07a357e4b17e808'
  from: '0x73d7297753f47414a436c1b4123c5113917a496d'
  is: 0x
  says: the Mailbox owner can change its default module
  for:
  - justification
  - action
  - notes
- id: setter-other
  call: '0x599899e6b3b1362ba2460d125756a738ec1592d6'
  data: '0xf794687a000000000000000000000000d333998d75e49efc88037aacc07a357e4b17e808'
  from: '0x2222222222222222222222222222222222222222'
  reverts: true
  says: another account cannot change it
  for:
  - notes
- id: owner-code
  code: '0x73d7297753f47414a436c1b4123c5113917a496d'
  is: empty
  says: the owner is an account without code
  for:
  - what
  - notes
- id: route-handle
  source: '0xc625deaabc944b503d81dd2f8b39f844c2b04791'
  file: contracts/HyperlaneTokenBridge.sol
  has: function handle(uint32 _origin, bytes32 _sender, bytes calldata _message) external payable override onlyMailbox whenNotPaused nonReentrant {
  says: the route accepts a message only from its Mailbox and the enrolled sender
  for:
  - what
  - evidence-2
  lines:
  - 279
  - 292
- id: route-router
  source: '0xc625deaabc944b503d81dd2f8b39f844c2b04791'
  file: contracts/HyperlaneTokenBridge.sol
  line: 289
  has: require(_sender == remoteRouters[tokenId][_origin], "Invalid remote router");
  says: the route accepts a message only from its Mailbox and the enrolled sender
  for:
  - what
  - evidence-2
- id: route-pay
  source: '0xc625deaabc944b503d81dd2f8b39f844c2b04791'
  file: contracts/HyperlaneTokenBridge.sol
  has: IERC20(_token).safeTransfer(_recipient, _amount);
  says: a delivered message pays the recipient from the route's balance
  for:
  - what
  - evidence-2
  line: 423
- id: pause-other
  call: '0x8932fe7726c1ee743f662f485c3e5a5d1d595f71'
  data: '0xbedb86fb0000000000000000000000000000000000000000000000000000000000000001'
  from: '0x2222222222222222222222222222222222222222'
  reverts: true
  says: another account cannot pause it
  for:
  - notes
- id: holds-8932fe-eth
  call: '0xca11bde05977b3631167028862be2a173976ca11'
  fn: getEthBalance(address)(uint256)
  args:
  - '0x8932fe7726c1ee743f662f485c3e5a5d1d595f71'
  is: '320620886637391811437'
  says: the route 0x8932fe77 holds 320.6209 ETH
  for:
  - what
  - notes
- id: pause-owner
  call: '0x8932fe7726c1ee743f662f485c3e5a5d1d595f71'
  data: '0xbedb86fb0000000000000000000000000000000000000000000000000000000000000001'
  from: '0x73d7297753f47414a436c1b4123c5113917a496d'
  is: 0x
  says: the owner can pause the bridge
  for:
  - action
  - evidence-3
  - notes
- id: route-mailbox
  call: '0x8932fe7726c1ee743f662f485c3e5a5d1d595f71'
  fn: mailbox()(address)
  is: '0x599899e6b3b1362ba2460d125756a738ec1592d6'
  says: the bridge's Mailbox, whose default module this is
  for:
  - what
  - evidence-2
  - notes
- id: paused
  call: '0x8932fe7726c1ee743f662f485c3e5a5d1d595f71'
  fn: paused()(bool)
  is: false
  says: the bridge is not paused at the block
  for:
  - what
  - notes
- id: mailbox-process
  source: '0x5a197a5f488fc9ff4c5d4c2af7884e974b51256b'
  file: Mailbox.sol
  line: 236
  has: ism.verify(_metadata, _message),
  says: the Mailbox delivers a message only after the recipient's module verifies it
  for:
  - what
  - evidence-2
- id: mailbox-fallback
  source: '0x5a197a5f488fc9ff4c5d4c2af7884e974b51256b'
  file: Mailbox.sol
  lines:
  - 401
  - 421
  has: return defaultIsm;
  says: a recipient that names no module of its own uses the Mailbox's default module
  for:
  - what
  - evidence-2
  - notes
- id: remote-dai-56
  call: '0x8932fe7726c1ee743f662f485c3e5a5d1d595f71'
  fn: remoteRouters(bytes32,uint32)(bytes32)
  args:
  - 'a5e92f3efb6826155f1f728e162af9d7cda33a574a1153b58f03ea01cc37e568'
  - 56
  is: '0x0000000000000000000000008932fe7726c1ee743f662f485c3e5a5d1d595f71'
  says: the bridge accepts DAI messages from Binance Smart Chain
  for:
  - what
  - evidence-2
- id: remote-dai-137
  call: '0x8932fe7726c1ee743f662f485c3e5a5d1d595f71'
  fn: remoteRouters(bytes32,uint32)(bytes32)
  args:
  - 'a5e92f3efb6826155f1f728e162af9d7cda33a574a1153b58f03ea01cc37e568'
  - 137
  is: '0x0000000000000000000000008932fe7726c1ee743f662f485c3e5a5d1d595f71'
  says: the bridge accepts DAI messages from Polygon
  for:
  - what
  - evidence-2
- id: remote-dai-6714
  call: '0x8932fe7726c1ee743f662f485c3e5a5d1d595f71'
  fn: remoteRouters(bytes32,uint32)(bytes32)
  args:
  - 'a5e92f3efb6826155f1f728e162af9d7cda33a574a1153b58f03ea01cc37e568'
  - 6714
  is: '0x0000000000000000000000008932fe7726c1ee743f662f485c3e5a5d1d595f71'
  says: the bridge accepts DAI messages from chain 6714
  for:
  - what
  - evidence-2
- id: token-dai
  call: '0x8932fe7726c1ee743f662f485c3e5a5d1d595f71'
  fn: getToken(bytes32)(bool,bool,address,uint256,uint256,uint256)
  args:
  - 'a5e92f3efb6826155f1f728e162af9d7cda33a574a1153b58f03ea01cc37e568'
  is:
  - true
  - true
  - '0x6b175474e89094c44da98b954eedeac495271d0f'
  - '20000000000000000000000000'
  - '37169327100000000000000'
  - '1798031831'
  says: the DAI token ID is registered as DAI
  for:
  - what
  - notes
- id: token-usdt
  call: '0x8932fe7726c1ee743f662f485c3e5a5d1d595f71'
  fn: getToken(bytes32)(bool,bool,address,uint256,uint256,uint256)
  args:
  - '8b1a1d9c2b109e527c9134b25b1a1833b16b6594f92daa9f6d9b7a6024bce9d0'
  is:
  - true
  - true
  - '0xdac17f958d2ee523a2206206994597c13d831ec7'
  - '10000000000000'
  - '681563014'
  - '1798029791'
  says: the USDT token ID is registered as USDT
  for:
  - what
  - notes
- id: token-usdc
  call: '0x8932fe7726c1ee743f662f485c3e5a5d1d595f71'
  fn: getToken(bytes32)(bool,bool,address,uint256,uint256,uint256)
  args:
  - 'd6aca1be9729c13d677335161321649cccae6a591554772516700f986f942eaa'
  is:
  - true
  - true
  - '0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48'
  - '10000000000000'
  - '15900000'
  - '1798026515'
  says: the USDC token ID is registered as USDC
  for:
  - what
  - notes
- id: token-eth
  call: '0x8932fe7726c1ee743f662f485c3e5a5d1d595f71'
  fn: getToken(bytes32)(bool,bool,address,uint256,uint256,uint256)
  args:
  - 'aaaebeba3810b1e6b70781f14b2d72c1cb89c0b2b320c43bb67ff79f562f5ff4'
  is:
  - true
  - true
  - '0x0000000000000000000000000000000000000000'
  - '1000000000000000000000000'
  - '1000000000000000000'
  - '1797989327'
  says: the ETH token ID is registered as ETH
  for:
  - what
  - notes
- id: step-2
  call: '0x0973ca0311c5603460d486ac3e37180c6e92a213'
  data: '0x15ce45a2000000000000000000000000000000000000000000000000000000000000002000000000000000000000000000000000000000000000000000000000000000cd03000c4ea6000000890000000000000000000000008932fe7726c1ee743f662f485c3e5a5d1d595f71000000010000000000000000000000008932fe7726c1ee743f662f485c3e5a5d1d595f710000000000000000000000000000000000000000000000000000000000000001a5e92f3efb6826155f1f728e162af9d7cda33a574a1153b58f03ea01cc37e5680000000000000000000000001649cbfe6ca337d4203c19d583a581cef478aa57000000000000000000000000000000000000000000000001e5b8fa8fe2ac000000000000000000000000000000000000000000'
  is: '0x000000000000000000000000d333998d75e49efc88037aacc07a357e4b17e808'
  says: for a message from Polygon, 0x0973ca03 hands the check to 0xd333998d
  for:
  - evidence-2
- id: step-3
  call: '0x0973ca0311c5603460d486ac3e37180c6e92a213'
  data: '0x15ce45a2000000000000000000000000000000000000000000000000000000000000002000000000000000000000000000000000000000000000000000000000000000cd03000c4ea600001a3a0000000000000000000000008932fe7726c1ee743f662f485c3e5a5d1d595f71000000010000000000000000000000008932fe7726c1ee743f662f485c3e5a5d1d595f710000000000000000000000000000000000000000000000000000000000000001a5e92f3efb6826155f1f728e162af9d7cda33a574a1153b58f03ea01cc37e5680000000000000000000000001649cbfe6ca337d4203c19d583a581cef478aa57000000000000000000000000000000000000000000000001e5b8fa8fe2ac000000000000000000000000000000000000000000'
  is: '0x000000000000000000000000d333998d75e49efc88037aacc07a357e4b17e808'
  says: for a message from chain 6714, 0x0973ca03 hands the check to 0xd333998d
  for:
  - evidence-2
- id: owner-signed
  nonce: '0x73d7297753f47414a436c1b4123c5113917a496d'
  min: 1
  says: the owner has sent transactions, so its public key is known
  for:
  - what
  - notes
- id: claim-booked
  source: '0xc625deaabc944b503d81dd2f8b39f844c2b04791'
  file: contracts/HyperlaneTokenBridge.sol
  line: 295
  has: pendingClaims[tokenId][recipient] += amountLocal;
  says: a message above the daily limit books a claim for its recipient
  for:
  - evidence-3
  - notes
- id: claim-pays
  source: '0xc625deaabc944b503d81dd2f8b39f844c2b04791'
  file: contracts/HyperlaneTokenBridge.sol
  line: 356
  has: function claimPending(bytes32 _tokenId, address _recipient, uint256 _amount) external whenNotPaused nonReentrant {
  says: a booked claim is paid without asking the module again, unless the bridge is paused
  for:
  - evidence-3
  - action
  - notes
- id: switch-run
  ref: 'https://github.com/ethereum/pq-chain-analysis/blob/b9502aba0ebb2eb27523cb53deea0a5140a394d9/verifier-switch/README.md'
  says: the record of the fork run, with its script and output
  for:
  - justification
  - action
  - evidence-3
  - notes
sources:
- who: "parithosh:01a25a43-beea, Claude"
  date: 2026-12-24
  by: ai-assisted
  verdict: reported
reviews:
- who: "skylenet:T-01a2aab2-699a-75af-ad88-03f4a2f1762d, DeepSeek"
  date: 2026-12-25
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: Every claim holds: the module fixes two of three validators in code, bridge 0x8932fe77 uses it as the Mailbox default and accepts three chains, and the Mailbox owner can switch modules in one call."
  claims: "29f0f9b45c876af3989fe86a8fc9690a0dd1468079091bff1588dc8fcfe9d2c5"
- who: "skylenet:T-01a2aab2-699a-75af-ad88-03f4a2f1762d, DeepSeek"
  date: 2026-12-25
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: Every claim holds: the module fixes two of three validators in code, bridge 0x8932fe77 uses it as the Mailbox default and holds 52.9M DAI and more across three chains, its daily limits are checked, and Mailbox owner 0x73d72977 can switch the default module in one call or upgrade the bridge."
  claims: "f2aecbfe0c3974027f91d993932dd10a0eb44c510eb0e31965f993f11969ae93"
- who: "CPerezz:census-01a28342-StampE, Claude"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: Checks show the module fixes 3 validators with threshold 2 via ecrecover, three chains route a DAI/USDT/USDC bridge through it, and one owner switch; the PQ-17 card is a different issue."
  claims: "ef4aef4b04ec4bae65d45642012f69e6863703ad0d17ca505bcf3e777dd688a1"
related:
- contract-d333998d-fixed-signer
---

## What happens

This Hyperlane module accepts messages from three chains once two of its three validators sign with ECDSA. One bridge relies on it and holds 52.9 million DAI and $2.4 million more. A quantum attacker with two of the keys can take 20 million DAI a day; with the owner's key, all at once.

## Evidence

- [The module](https://etherscan.io/address/0xd333998d75e49efc88037aacc07a357e4b17e808#code) names its three validators and the threshold of two in its own code, so nothing can change them.
- [One route](https://etherscan.io/address/0x8932fe7726c1ee743f662f485c3e5a5d1d595f71) holds 52,888,401.61 DAI and 1,310,744.42 USDT and accepts messages from three chains through this module.
- [One account](https://etherscan.io/address/0x73d7297753f47414a436c1b4123c5113917a496d) owns bridge and Mailbox. In a [fork run](https://github.com/ethereum/pq-chain-analysis/blob/b9502aba0ebb2eb27523cb53deea0a5140a394d9/verifier-switch/README.md) it replaced the module: new forgeries failed, but a claim booked before still paid out until a pause.

## Reviewer notes

### Mechanism

verify(metadata, message) recovers two signatures over the message's checkpoint with ecrecover and wants each to match the next listed validator. The Mailbox hands a message to its recipient once the recipient's module accepts it. Routes were found from every address that ever received or sent a message through the Mailboxes of Ethereum: each one's module, or its Mailbox's default, was followed at the block through routing and aggregation modules for each chain it has a remote router for. One of them reaches this module: the bridge accepts DAI, USDT and USDC messages from Binance Smart Chain, Polygon and chain 6714, and ETH from chain 6714. Value basis escrow: what those routes hold in ETH and priced tokens (0x8932fe77 52,888,401.61 DAI, 1,310,744.42 USDT and 602,682.80 USDC; 320.6209 ETH). The bridge pays at most 20,000,000 DAI, 10,000,000 USDT, 10,000,000 USDC and 1,000,000 ETH a day, each on its own count; anything above is booked as a claim that is paid out on later days under the same limit. One account owns the Mailbox, its proxy admin and the bridge itself. It can name another module or pause the bridge. It has sent transactions, so its key is exposed too: whoever derives it can upgrade the bridge and take everything at once, whatever the daily limit says. No second module can pass the same messages, so the threshold that counts for the route is two. Rated LOW (exposure rubric, step 3): the Mailbox's owner 0x73d7297753f47414a436c1b4123c5113917a496d, one account, can switch to another module with one setter call.

### Checks

- eth_getCode at block 26,700,000: 278 bytes
- EIP-1967, EIP-1822, beacon and ZeppelinOS slots empty; not an EIP-1167 clone
- meta-proxy: the runtime pushes the implementation address in its code and delegatecalls it; the validators and threshold stand in its own code, so it is not upgradeable
- owner() and admin() at block 26,700,000: no answer
- Sourcify and Etherscan for 0xd333998d75e49efc88037aacc07a357e4b17e808: not verified
- value at block 26,700,000: 0.00 ETH + 0 priced tokens = $0
- Ruled out: a caller check: any account can deliver a message.
- Ruled out: a setter: the validators are part of the code.

- Fork run at the block with test keys: a forged message paid 20 million DAI, a second booked the other 32,888,402 as a claim. After the owner's setDefaultIsm to a hash-based test module, forgeries were refused, but the booked claim paid 20 million DAI a day later; paused, it was refused.
- The same owner holds the bridge 0x250ba4e7 and its Mailbox.

### History

- 2026-12-24: scaffolded by tools/new_finding.py at block 26700000.
- 2026-12-25: re-rated MEDIUM to LOW (exposure rubric, step 3): the Mailbox's owner can switch to another module with one setter call.
- 2026-12-26: LOW to MEDIUM: no post-quantum module is deployed to switch to (the owner's reason of 2026-12-26 for LayerZero applications, applied here).
