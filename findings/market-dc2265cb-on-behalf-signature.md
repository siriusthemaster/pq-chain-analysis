---
id: market-dc2265cb-on-behalf-signature
format: 2
title: A forged user signature withdraws a borrower's collateral from this market
status: confirmed
severity: HIGH
justification: Borrowers' collateral stays forgeable after they migrate, and nobody can change the signed check
  or move the escrows.
category: quantum-exposure
pattern: PQ-1
study: null
as_of: 2026-12-16
block: 26640000
contract:
  address: '0xdc2265cbd15bed67b5f2c0b82e23fce4a07ddf6b'
  name: Market
  project: null
  label: null
  code: verified
  code_url: https://etherscan.io/address/0xdc2265cbd15bed67b5f2c0b82e23fce4a07ddf6b#code
  proxy_of: null
  copies: 1
  family: null
  upgradeable: 'no'
  admin: null
value:
  usd: 142604
  whose: users
  basis: escrow
activity:
  txs_90d: null
  last: null
impact: funds-loss
action: Deploy markets whose signed withdraw and borrow take ERC-1271 or a post-quantum scheme, and move borrowers
  to them.
evidence_level: source
checks:
- id: code
  code: '0xdc2265cbd15bed67b5f2c0b82e23fce4a07ddf6b'
  is: contract
  bytes: 13108
  says: the market is a contract of 13,108 bytes at the block
  for:
  - notes
- id: withdraw-fn
  source: '0xdc2265cbd15bed67b5f2c0b82e23fce4a07ddf6b'
  file: src/Market.sol
  line: 509
  has: function withdrawOnBehalf(address from, uint amount, uint deadline, uint8 v, bytes32 r, bytes32 s) public
    {
  says: withdrawOnBehalf takes a user, an amount and an ECDSA signature
  for:
  - what
  - evidence-1
- id: withdraw-recover
  source: '0xdc2265cbd15bed67b5f2c0b82e23fce4a07ddf6b'
  file: src/Market.sol
  line: 512
  has: address recoveredAddress = ecrecover(
  says: withdrawOnBehalf recovers the signer with ecrecover
  for:
  - what
  - evidence-1
  - justification
- id: withdraw-from
  source: '0xdc2265cbd15bed67b5f2c0b82e23fce4a07ddf6b'
  file: src/Market.sol
  lines:
  - 535
  - 536
  has: require(recoveredAddress != address(0) && recoveredAddress == from, "INVALID_SIGNER"); withdrawInternal(from,
    msg.sender, amount);
  says: the recovered signer must be the named user, and the withdrawal goes to the caller
  for:
  - what
  - evidence-1
  - justification
- id: pay-caller
  source: '0xdc2265cbd15bed67b5f2c0b82e23fce4a07ddf6b'
  file: src/Market.sol
  line: 478
  has: escrow.pay(to, amount);
  says: withdrawInternal pays from the user's escrow to the given recipient
  for:
  - what
  - evidence-1
- id: borrow-fn
  source: '0xdc2265cbd15bed67b5f2c0b82e23fce4a07ddf6b'
  file: src/Market.sol
  lines:
  - 461
  - 462
  has: require(recoveredAddress != address(0) && recoveredAddress == from, "INVALID_SIGNER"); borrowInternal(from,
    msg.sender, amount);
  says: borrowOnBehalf accepts the named user's ECDSA signature and borrows for that user to the caller
  for:
  - what
  - evidence-2
  - justification
- id: borrow-recover
  source: '0xdc2265cbd15bed67b5f2c0b82e23fce4a07ddf6b'
  file: src/Market.sol
  line: 438
  has: address recoveredAddress = ecrecover(
  says: borrowOnBehalf recovers the signer with ecrecover
  for:
  - what
  - evidence-2
- id: dola-to-caller
  source: '0xdc2265cbd15bed67b5f2c0b82e23fce4a07ddf6b'
  file: src/Market.sol
  line: 412
  has: dola.transfer(to, amount);
  says: borrowInternal sends the market's DOLA to the recipient
  for:
  - what
  - evidence-2
- id: no-1271
  bytecode: '0xdc2265cbd15bed67b5f2c0b82e23fce4a07ddf6b'
  has: 1626ba7e
  absent: true
  says: the code holds no ERC-1271 isValidSignature selector
  for:
  - what
  - justification
- id: test-withdraw
  call: '0xdc2265cbd15bed67b5f2c0b82e23fce4a07ddf6b'
  fn: withdrawOnBehalf(address,uint256,uint256,uint8,bytes32,bytes32)()
  args:
  - '0xea554efdb78936574cdd95c8debe8e9189aae9b8'
  - '0'
  - '1800000000'
  - '27'
  - '0xf5d29247d248548a9065ca9b0724baeea5fd3e4da85d40061da87bcff83d1bd6'
  - '0x38102235cc7d918ed76ff5b920b6e553c112b800bee42c88469f118ba1195ce6'
  from: '0x00000000000000000000000000000000000c0ffe'
  is: 0x
  override:
    '0x1241a12855bff12e7109b57772c606f2376aa808':
      code: '0x60206000f3'
    '0xdc2265cbd15bed67b5f2c0b82e23fce4a07ddf6b':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x0000000000000000000000001241a12855bff12e7109b57772c606f2376aa808'
  says: a withdrawal signed by a test key for its own address goes through, with a stub escrow for that address
  for:
  - what
  - evidence-3
  - notes
- id: test-withdraw-wrong
  call: '0xdc2265cbd15bed67b5f2c0b82e23fce4a07ddf6b'
  fn: withdrawOnBehalf(address,uint256,uint256,uint8,bytes32,bytes32)()
  args:
  - '0x00000000000000000000000000000000000c0ffe'
  - '0'
  - '1800000000'
  - '27'
  - '0xf5d29247d248548a9065ca9b0724baeea5fd3e4da85d40061da87bcff83d1bd6'
  - '0x38102235cc7d918ed76ff5b920b6e553c112b800bee42c88469f118ba1195ce6'
  from: '0x00000000000000000000000000000000000c0ffe'
  reverts_with: INVALID_SIGNER
  override:
    '0x1241a12855bff12e7109b57772c606f2376aa808':
      code: '0x60206000f3'
    '0xdc2265cbd15bed67b5f2c0b82e23fce4a07ddf6b':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x0000000000000000000000001241a12855bff12e7109b57772c606f2376aa808'
  says: the same signature offered for another user is refused
  for:
  - what
  - notes
- id: test-borrow
  call: '0xdc2265cbd15bed67b5f2c0b82e23fce4a07ddf6b'
  fn: borrowOnBehalf(address,uint256,uint256,uint8,bytes32,bytes32)()
  args:
  - '0xea554efdb78936574cdd95c8debe8e9189aae9b8'
  - '3000000000000000000000'
  - '1800000000'
  - '28'
  - '0x9e6ca93500e8cface1826e65acdacd06e3875146b0fcdd5e8efc863e6dc5b411'
  - '0x2d75ef7841aecdefea3bdf30735de4e021820199dd2867c93b2c0efe92ff8803'
  from: '0x00000000000000000000000000000000000c0ffe'
  reverts_with: Exceeded credit limit
  override:
    '0x1241a12855bff12e7109b57772c606f2376aa808':
      code: '0x60206000f3'
    '0xdc2265cbd15bed67b5f2c0b82e23fce4a07ddf6b':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x0000000000000000000000001241a12855bff12e7109b57772c606f2376aa808'
  says: a borrow signed by the test key passes the signature and the borrow controller and stops at its empty credit
  for:
  - evidence-2
  - evidence-3
  - notes
- id: test-borrow-wrong
  call: '0xdc2265cbd15bed67b5f2c0b82e23fce4a07ddf6b'
  fn: borrowOnBehalf(address,uint256,uint256,uint8,bytes32,bytes32)()
  args:
  - '0x00000000000000000000000000000000000c0ffe'
  - '3000000000000000000000'
  - '1800000000'
  - '28'
  - '0x9e6ca93500e8cface1826e65acdacd06e3875146b0fcdd5e8efc863e6dc5b411'
  - '0x2d75ef7841aecdefea3bdf30735de4e021820199dd2867c93b2c0efe92ff8803'
  from: '0x00000000000000000000000000000000000c0ffe'
  reverts_with: INVALID_SIGNER
  override:
    '0x1241a12855bff12e7109b57772c606f2376aa808':
      code: '0x60206000f3'
    '0xdc2265cbd15bed67b5f2c0b82e23fce4a07ddf6b':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x0000000000000000000000001241a12855bff12e7109b57772c606f2376aa808'
  says: the same borrow signature offered for another user is refused
  for:
  - what
  - notes
- id: withdraw-max
  source: '0xdc2265cbd15bed67b5f2c0b82e23fce4a07ddf6b'
  file: src/Market.sol
  lines:
  - 576
  - 577
  has: require(recoveredAddress != address(0) && recoveredAddress == from, "INVALID_SIGNER"); withdrawInternal(from,
    msg.sender, getWithdrawalLimitInternal(from));
  says: withdrawMaxOnBehalf withdraws the named user's whole limit to the caller on the same check
  for:
  - notes
- id: test-withdraw-max
  call: '0xdc2265cbd15bed67b5f2c0b82e23fce4a07ddf6b'
  fn: withdrawMaxOnBehalf(address,uint256,uint8,bytes32,bytes32)()
  args:
  - '0xea554efdb78936574cdd95c8debe8e9189aae9b8'
  - '1800000000'
  - '28'
  - '0xe646b4bbdc67ada5bc6967301fc59080b0132ab247e75a26dcdcecbbce34f8a2'
  - '0x5a87ba2389f09a3be18d5da7a472321bf56b81d7d52de942116291c55e78e160'
  from: '0x00000000000000000000000000000000000c0ffe'
  is: 0x
  override:
    '0x1241a12855bff12e7109b57772c606f2376aa808':
      code: '0x60206000f3'
    '0xdc2265cbd15bed67b5f2c0b82e23fce4a07ddf6b':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x0000000000000000000000001241a12855bff12e7109b57772c606f2376aa808'
  says: a full withdrawal signed by the test key goes through with the stub escrow
  for:
  - notes
- id: limit-guard
  source: '0xdc2265cbd15bed67b5f2c0b82e23fce4a07ddf6b'
  file: src/Market.sol
  line: 475
  has: require(limit >= amount, "Insufficient withdrawal limit");
  says: a withdrawal is capped by the user's withdrawal limit
  for:
  - notes
- id: deficit-guard
  source: '0xdc2265cbd15bed67b5f2c0b82e23fce4a07ddf6b'
  file: src/Market.sol
  line: 476
  has: require(dbr.deficitOf(from) == 0
  says: a withdrawal needs the user to have no DBR deficit
  for:
  - notes
- id: pause-guard
  source: '0xdc2265cbd15bed67b5f2c0b82e23fce4a07ddf6b'
  file: src/Market.sol
  line: 403
  has: require(!borrowPaused, "Borrowing is paused");
  says: borrowing stops while borrowPaused is set
  for:
  - notes
- id: paused
  call: '0xdc2265cbd15bed67b5f2c0b82e23fce4a07ddf6b'
  fn: borrowPaused()(bool)
  is: 'false'
  says: borrowing is open at the block
  for:
  - evidence-3
  - notes
- id: pause-who
  source: '0xdc2265cbd15bed67b5f2c0b82e23fce4a07ddf6b'
  file: src/Market.sol
  line: 227
  has: require(msg.sender == pauseGuardian || msg.sender == gov
  says: the pause guardian or governance can pause borrowing
  for:
  - notes
  - action
- id: unpause-who
  source: '0xdc2265cbd15bed67b5f2c0b82e23fce4a07ddf6b'
  file: src/Market.sol
  line: 229
  has: require(msg.sender == gov, "Only governance can unpause");
  says: governance alone unpauses borrowing
  for:
  - notes
- id: gov
  call: '0xdc2265cbd15bed67b5f2c0b82e23fce4a07ddf6b'
  fn: gov()(address)
  is: '0x926df14a23be491164dcf93f4c468a50ef659d5b'
  says: governance is the timelock
  for:
  - notes
  - action
  - justification
- id: timelock-delay
  call: '0x926df14a23be491164dcf93f4c468a50ef659d5b'
  fn: delay()(uint256)
  is: '172800'
  says: the timelock waits two days
  for:
  - notes
- id: guardian
  call: '0xdc2265cbd15bed67b5f2c0b82e23fce4a07ddf6b'
  fn: pauseGuardian()(address)
  is: '0xe3ed95e130ad9e15643f5a5f232a3dae980784cd'
  says: the pause guardian of the market
  for:
  - notes
- id: controller
  call: '0xdc2265cbd15bed67b5f2c0b82e23fce4a07ddf6b'
  fn: borrowController()(address)
  is: '0x01eca33e20a4c379bd8a5361f896a7dd2bae4ce8'
  says: the borrow controller the market asks
  for:
  - notes
- id: daily-limit
  call: '0x01eca33e20a4c379bd8a5361f896a7dd2bae4ce8'
  fn: availableBorrowLimit(address)(uint256)
  args:
  - '0xdc2265cbd15bed67b5f2c0b82e23fce4a07ddf6b'
  is: '500000000000000000000000'
  says: what the market may still lend today
  for:
  - notes
- id: min-debt
  call: '0x01eca33e20a4c379bd8a5361f896a7dd2bae4ce8'
  fn: minDebts(address)(uint256)
  args:
  - '0xdc2265cbd15bed67b5f2c0b82e23fce4a07ddf6b'
  is: '3000000000000000000000'
  says: the smallest debt the controller allows
  for:
  - notes
- id: dola-held
  call: '0x865377367054516e17014ccded1e7d814edc9ce4'
  fn: balanceOf(address)(uint256)
  args:
  - '0xdc2265cbd15bed67b5f2c0b82e23fce4a07ddf6b'
  is: '524902602596769774444736'
  says: the DOLA the market holds for borrowers
  for:
  - notes
- id: total-debt
  call: '0xdc2265cbd15bed67b5f2c0b82e23fce4a07ddf6b'
  fn: totalDebt()(uint256)
  is: '26701437174329907372643'
  says: the debt booked in the market
  for:
  - notes
- id: collateral
  call: '0xdc2265cbd15bed67b5f2c0b82e23fce4a07ddf6b'
  fn: collateral()(address)
  is: '0x4e3fbd56cd56c3e72c1403e103b45db9da5b9d2b'
  says: the collateral token of the market
  for:
  - notes
- id: collateral-symbol
  call: '0x4e3fbd56cd56c3e72c1403e103b45db9da5b9d2b'
  fn: symbol()(string)
  is: CVX
  says: the collateral token's symbol
  for:
  - notes
- id: no-upgrade
  selector: '0xdc2265cbd15bed67b5f2c0b82e23fce4a07ddf6b'
  fn: upgradeTo(address)
  absent: true
  says: the market has no upgrade function, so a fix is a new market
  for:
  - action
  - justification
- id: no-upgrade-call
  selector: '0xdc2265cbd15bed67b5f2c0b82e23fce4a07ddf6b'
  fn: upgradeToAndCall(address,bytes)
  absent: true
  says: nor an upgrade-and-call function
  for:
  - action
  - justification
- id: deposit-escrow
  source: '0xdc2265cbd15bed67b5f2c0b82e23fce4a07ddf6b'
  file: src/Market.sol
  line: 293
  has: collateral.transferFrom(msg.sender, address(escrow), amount);
  says: a deposit goes into the escrow of the user it is made for, so each escrow holds that user's own collateral
  for:
  - whose
  - notes
- id: value-fn
  source: '0xdc2265cbd15bed67b5f2c0b82e23fce4a07ddf6b'
  file: src/Market.sol
  line: 328
  has: return collateralBalance * oracle.viewPrice(address(collateral), collateralFactorBps) / 1 ether;
  says: getCollateralValue prices a user's escrow balance at the market oracle's dollar price
  for:
  - notes
- id: escrow-value
  call: '0x0000000000000000000000000000000000005e55'
  data: '0x8406d171000000000000000000000000dc2265cbd15bed67b5f2c0b82e23fce4a07ddf6b0000000000000000000000000000000000000000000000000000000000000040000000000000000000000000000000000000000000000000000000000000005e00000000000000000000000001ac1386a47b460c9186dc9662e533fe5f3bedca000000000000000000000000022ed785debd674f473ee74557b6712f47ec55f00000000000000000000000000326cb1c3e88ed2ea0e541dbe550f575b5d26eab000000000000000000000000066cea7e05483b6ef8aa1aa2eadf6dcea7de0a9e0000000000000000000000000898512055826732026ac02242e7d7b66fccc2b000000000000000000000000010ba44df917fbbc67f3b5e7fd6320707b66000a60000000000000000000000001aab2dbcfa3a34a61928c3e1b6399269449412270000000000000000000000001e0cabef79e70ddaca8859e9a33b306de1a368f90000000000000000000000001e121993b4a8bc79d18a4c409db84c100fff25f500000000000000000000000020023e9c1e71e94c86fe720bf963f420280f7ec900000000000000000000000020907a020a4a85669f2940d645e94c5b6490d1ad00000000000000000000000028b7ec763fd69f42eeb16ff6621e7c5f2f5e09ea0000000000000000000000002d54246cbb8c75c7782bd1b83c863d98193f192700000000000000000000000031bc74806e7d7ab8571d94b2dafa5d6734a6d1e900000000000000000000000031d71c9f00c4ce70ae78069a3306ac38e263cbe000000000000000000000000033a4f7f492b80424e71d12f40b532a7558c87d5d000000000000000000000000387acb7f56a6f29137a21d7eb755a3f638cab45b00000000000000000000000039aa3cee83202e68d86a93e9f9279f2a10ee5f160000000000000000000000003c57cb6c743b190cec13cd804afd753531b94ea80000000000000000000000003dc38866539b150e4ac7984cca42041e626243e00000000000000000000000003f3140067291c27ccf93b436155b34c5f6d6a2240000000000000000000000003f47a66ada01491c3d364599e5bcbf80a1a6709200000000000000000000000044cf0820f21125436213164addedd275506fa1d300000000000000000000000046d27ce3acda6632ce2e4737a4b9170241ffbf4500000000000000000000000048d93dabf29aa5d86424a90ee60f419f1837649f0000000000000000000000004a1b88c916aa34fec3210b88e31a248caac155350000000000000000000000004a4037e53306f284cf214b733e9a54d6a59398180000000000000000000000004a803ec1d0bc2073649b26820773a2821acea0ec0000000000000000000000004bb7fba588b4254536de4316e8fb346bbe275ecb0000000000000000000000004ce05777f540341d2edea8d1b6b105c4afe3ac4f0000000000000000000000005309c85c96ad89b9e17009065b57fdbd030d23bc0000000000000000000000005998fff8b8a51af65f2983f7f09ef563a27534280000000000000000000000005a34897a6c1607811ae763350839720c021076820000000000000000000000005f2aaae0c5617966024de4d6732f72b093311fc9000000000000000000000000617bd37f151a9ce672b7e6f5c9b9bee80e09384e00000000000000000000000062151c0e69d03e2fb1f16b7657d12e0f4eff1cee0000000000000000000000006585e7057b6ca0b436f7ab32f65dea3a57935ac900000000000000000000000066be2b7ec3c5524c2c741e9421714b39079969e400000000000000000000000066f4254e6d2c509a5e5eb3686e1644cdf3f4986600000000000000000000000069f5ef7b3f5bc2777e11a3042d8db692760ca43b0000000000000000000000006aa615f8df23f10603653769e19bf37458ec50d400000000000000000000000070a885bb94c2293356d9a54c9d3568dda0c167ba000000000000000000000000717c4624365beb1aea1b1486d87372d488794a2100000000000000000000000074287a882bb68f679ba44725d0f70aaf3b44dd4a0000000000000000000000007a16ff8270133f063aab6c9977183d9e728354280000000000000000000000007bdfe11c4981dd4c33e1aa62457b8773253791b30000000000000000000000007c24998cf29917fcb94a020bcb161cb9113219d80000000000000000000000007fb778baaa42d224ed6866334ed985f5d1105f3d00000000000000000000000081da4f0bcea8d330d790da28bf5349d29ad51fda000000000000000000000000873525b1b479431bd713d59897218bfdc341c0cf0000000000000000000000008784bb8acd338c96bbe486e8aa47237252ada4ab000000000000000000000000887c3599c4826f7b3cde82003b894430f27d5b9200000000000000000000000088ed4ce34fc3f54a24768a5acd08d59ae860e0790000000000000000000000008b096af1a5279242908347dfe7229c4fba8d80700000000000000000000000008e99d4ecb0690b81c7eb818e1903023620d46aff00000000000000000000000093272a0a576891254403570acd8f04a49efded420000000000000000000000009445e93057f3f5e3452ce50fc867b22a48b4d82a000000000000000000000000961eed3b7d4b7c261ee5b023e5f857af5af1e700000000000000000000000000972132eb3642d47842c837a68c5bb18521a9ad38000000000000000000000000992dac69827a200ba112a0303fe8f79f03c37d9d0000000000000000000000009b422e571eb2cb9837efdc4f9087194d65fb070a0000000000000000000000009c0d1f4a029c46265831d120dee9cdc72f0ab3c3000000000000000000000000a2b2be181d4cc8db35911ff4de753fb7f2fc80c1000000000000000000000000a6912c7a5f4e809fb1f1b08407d9370606c546a2000000000000000000000000a8eaca2c40d20832a77f4f757564246640cb57fb000000000000000000000000ac48a1164b96e5028937a3bcf509203def0840fc000000000000000000000000ae5eacaf9c6b9111fd53034a602c192a04e082ed000000000000000000000000b53d014ff74c58787649604002fc6af7f8d179d8000000000000000000000000b6af7c04f67b5eb61f0dc7ac4a760888ec3e3887000000000000000000000000b6dd3dd179d472dcc0e6d7b0d427edf9b256498f000000000000000000000000b82be987cf6f25d0f040ca4567e3dacb4b92aa91000000000000000000000000c02bfc8c96477d82ae78d3212b802c4bfc820f90000000000000000000000000c696481349f868f720fa40af1514362ee87b7458000000000000000000000000c9dd66594aae0d91b0cda3aa0b856066c0a2c125000000000000000000000000ca0073964efe7f9422ceb16901018b1db0cc4785000000000000000000000000cba1a275e2d858ecffaf7a87f606f74b719a8a93000000000000000000000000cd186f64c15c382da5135afece139c3b2948a4b2000000000000000000000000ce1493417f9d3dc90fc40fea44750212f619d0e6000000000000000000000000cf339235b44198c990bc0d674cc6c7f3bffe1d1a000000000000000000000000cf7337eddf50817934629b4b88b3eb9892592a30000000000000000000000000d1abe5db14d073883f2084c2af105652102bdefc000000000000000000000000d4dd37696c9c7d7c95277c41c4e40c85ec725a90000000000000000000000000d792b9d938424645996c6a6fef667d45f2bdb5eb000000000000000000000000dbc9e41d5e083884f2cb172bb3a17ab09a528101000000000000000000000000dd84ce1adcb3a4908db61a1dfa3353c3974c5a2b000000000000000000000000e4295a6625737caffe89c3aeafd8e93b734d53a6000000000000000000000000e502a83d3c2eaf800b9581d0ca9ed36069f71a34000000000000000000000000e5350e927b904fdb4d2af55c566e269bb3df1941000000000000000000000000e7c7e2dd86f5a2cb8fb0f0ddaaee25016b603831000000000000000000000000e81b85cd6903deccfea9c4d3fa87d29bf02e5cc0000000000000000000000000ed9376094ce37635827e0cfddc23bfbb6d788469000000000000000000000000f45b6f0d9858403df012c4113c033da107c1b498000000000000000000000000fb2a4e6e2aa6fb965acbcf59e4cc51a751642dcd000000000000000000000000fb305a40dac406bdcf3b85f6311e5430770f44ba'
  is: '0x000000000000000000000000000000000000000000001e32958087fdaafecd990000000000000000000000000000000000000000000000000000000000000000'
  override:
    '0x0000000000000000000000000000000000005e55':
      code: '0x608060405234801561000f575f80fd5b5060043610610029575f3560e01c80638406d1711461002d575b5f80fd5b61004061003b3660046101ad565b610059565b6040805192835260208301919091520160405180910390f35b5f805f5b83811015610189575f80876001600160a01b03166397904e428888868181106100885761008861022c565b905060200201602081019061009d9190610240565b6040516001600160a01b0390911660248201526044016040516020818303038152906040529060e01b6020820180516001600160e01b0383818316178352505050506040516100ec9190610260565b5f60405180830381855afa9150503d805f8114610124576040519150601f19603f3d011682016040523d82523d5f602084013e610129565b606091505b509150915081801561013c575080516020145b156101665780806020019051810190610155919061028c565b61015f90866102b7565b9450610174565b83610170816102d0565b9450505b50508080610181906102d0565b91505061005d565b50935093915050565b80356001600160a01b03811681146101a8575f80fd5b919050565b5f805f604084860312156101bf575f80fd5b6101c884610192565b9250602084013567ffffffffffffffff808211156101e4575f80fd5b818601915086601f8301126101f7575f80fd5b813581811115610205575f80fd5b8760208260051b8501011115610219575f80fd5b6020830194508093505050509250925092565b634e487b7160e01b5f52603260045260245ffd5b5f60208284031215610250575f80fd5b61025982610192565b9392505050565b5f82515f5b8181101561027f5760208186018101518583015201610265565b505f920191825250919050565b5f6020828403121561029c575f80fd5b5051919050565b634e487b7160e01b5f52601160045260245ffd5b808201808211156102ca576102ca6102a3565b92915050565b5f600182016102e1576102e16102a3565b506001019056fea2646970667358221220b57257cfb500123b5debad7a94785f8580a86a33b6b39df22057f96c4bbf0bc364736f6c63430008140033'
  says: 'an override view contract sums getCollateralValue over the 94 listed borrowers: $142,604, 0 calls failing'
  for:
  - whose
  - notes
- id: escrow-impl-fixed
  source: '0xdc2265cbd15bed67b5f2c0b82e23fce4a07ddf6b'
  file: src/Market.sol
  line: 42
  has: address public immutable escrowImplementation;
  says: the escrow code every borrower's escrow clones is fixed when the market is deployed
  for:
  - justification
  - notes
- id: escrow-impl
  call: '0xdc2265cbd15bed67b5f2c0b82e23fce4a07ddf6b'
  fn: escrowImplementation()(address)
  is: '0xf2a2b6c1f47c75ffacdbf60b35f2ed2d35f0a9c1'
  says: the escrow implementation of this market
  for:
  - justification
  - notes
- id: escrow-no-upgrade
  selector: '0xf2a2b6c1f47c75ffacdbf60b35f2ed2d35f0a9c1'
  fn: upgradeTo(address)
  absent: true
  says: the escrow implementation has no upgrade function
  for:
  - justification
- id: escrow-no-upgrade-call
  selector: '0xf2a2b6c1f47c75ffacdbf60b35f2ed2d35f0a9c1'
  fn: upgradeToAndCall(address,bytes)
  absent: true
  says: nor an upgrade-and-call function
  for:
  - justification
- id: reach
  call: '0x0000000000000000000000000000000000005e55'
  data: '0x8406d171000000000000000000000000dc2265cbd15bed67b5f2c0b82e23fce4a07ddf6b000000000000000000000000000000000000000000000000000000000000004000000000000000000000000000000000000000000000000000000000000000110000000000000000000000009c0d1f4a029c46265831d120dee9cdc72f0ab3c300000000000000000000000069f5ef7b3f5bc2777e11a3042d8db692760ca43b000000000000000000000000b6af7c04f67b5eb61f0dc7ac4a760888ec3e3887000000000000000000000000022ed785debd674f473ee74557b6712f47ec55f0000000000000000000000000b6dd3dd179d472dcc0e6d7b0d427edf9b256498f000000000000000000000000dbc9e41d5e083884f2cb172bb3a17ab09a528101000000000000000000000000972132eb3642d47842c837a68c5bb18521a9ad3800000000000000000000000033a4f7f492b80424e71d12f40b532a7558c87d5d0000000000000000000000000898512055826732026ac02242e7d7b66fccc2b0000000000000000000000000a8eaca2c40d20832a77f4f757564246640cb57fb000000000000000000000000617bd37f151a9ce672b7e6f5c9b9bee80e09384e0000000000000000000000006aa615f8df23f10603653769e19bf37458ec50d40000000000000000000000002d54246cbb8c75c7782bd1b83c863d98193f19270000000000000000000000007fb778baaa42d224ed6866334ed985f5d1105f3d0000000000000000000000005309c85c96ad89b9e17009065b57fdbd030d23bc000000000000000000000000cf7337eddf50817934629b4b88b3eb9892592a30000000000000000000000000066cea7e05483b6ef8aa1aa2eadf6dcea7de0a9e'
  is: '0x0000000000000000000000000000000000000000000019d9dcf43cb65b94125c0000000000000000000000000000000000000000000000000000000000000000'
  override:
    '0x0000000000000000000000000000000000005e55':
      code: '0x608060405234801561000f575f80fd5b5060043610610029575f3560e01c80638406d1711461002d575b5f80fd5b61004061003b3660046101ad565b610059565b6040805192835260208301919091520160405180910390f35b5f805f5b83811015610189575f80876001600160a01b031663c74e6d808888868181106100885761008861022c565b905060200201602081019061009d9190610240565b6040516001600160a01b0390911660248201526044016040516020818303038152906040529060e01b6020820180516001600160e01b0383818316178352505050506040516100ec9190610260565b5f60405180830381855afa9150503d805f8114610124576040519150601f19603f3d011682016040523d82523d5f602084013e610129565b606091505b509150915081801561013c575080516020145b156101665780806020019051810190610155919061028c565b61015f90866102b7565b9450610174565b83610170816102d0565b9450505b50508080610181906102d0565b91505061005d565b50935093915050565b80356001600160a01b03811681146101a8575f80fd5b919050565b5f805f604084860312156101bf575f80fd5b6101c884610192565b9250602084013567ffffffffffffffff808211156101e4575f80fd5b818601915086601f8301126101f7575f80fd5b813581811115610205575f80fd5b8760208260051b8501011115610219575f80fd5b6020830194508093505050509250925092565b634e487b7160e01b5f52603260045260245ffd5b5f60208284031215610250575f80fd5b61025982610192565b9392505050565b5f82515f5b8181101561027f5760208186018101518583015201610265565b505f920191825250919050565b5f6020828403121561029c575f80fd5b5051919050565b634e487b7160e01b5f52601160045260245ffd5b808201808211156102ca576102ca6102a3565b92915050565b5f600182016102e1576102e16102a3565b506001019056fea2646970667358221220b57257cfb500123b5debad7a94785f8580a86a33b6b39df22057f96c4bbf0bc364736f6c63430008140033'
  says: an override view contract sums getWithdrawalLimit over the 17 listed borrowers without real code
  for:
  - what
  - notes
- id: reach-price
  call: '0xabe146cf570fd27ddd985895ce9b138a7110cce8'
  fn: viewPrice(address,uint256)(uint256)
  args:
  - '0x4e3fbd56cd56c3e72c1403e103b45db9da5b9d2b'
  - 6500
  is: 831640000000000000
  says: the oracle's price for the collateral at the block
  for:
  - what
  - notes
sources:
- who: "parithosh:01a25a43-beea, Claude"
  date: 2026-12-17
  by: ai-assisted
  verdict: reported
reviews:
- who: "casparschwa:T-01a268eb-b31c-7271-9eeb-465fa927f9f1, Claude (Anthropic)"
  date: 2026-12-17
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: withdrawOnBehalf/borrowOnBehalf accept only ecrecover == from (src/Market.sol:535,461), no 1271; borrowPaused false and signed test calls pass the signature at the block"
  claims: "6df0334dd8a0f35f5b03b26bb369c14ee3abf54a081f94a236fed4b2f4aee9a8"
- who: "skylenet:T-01a2824c-d277-7730-9dc6-3e689894cfad, DeepSeek"
  date: 2026-12-17
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: withdrawOnBehalf/borrowOnBehalf check ecrecover == from only (no ERC-1271, no code check); market and escrow implementation not upgradeable; borrowing open; escrow value $142,604 over the listed borrowers, whose users."
  claims: "d98434f623a501f082c7dfec0390f11fe1f02864026c791f78201fdad986eb5f"
- who: "CPerezz:census-01a28342-StampB, Claude"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: withdrawOnBehalf accepts only ecrecover==from (Market.sol:507,530), no ERC-1271, immutable market and escrow; reach $101,525 recomputed from its reach and price checks"
  claims: "ff7d630fdd251e13e9d6065c1178719b89e16cae1fb64e15f771c7d43cbe070a"
related: []
---

## What happens

This market keeps each borrower's collateral in its own escrow. Whoever has a borrower's key can withdraw or borrow by signature, even after the account migrates. At the block that puts $101,525 within a forger's reach at once; the rest backs the borrowers' own debts.

## Evidence

- [withdrawOnBehalf](https://etherscan.io/address/0xdc2265cbd15bed67b5f2c0b82e23fce4a07ddf6b#code) accepts the call when ecrecover returns the named user, then pays that user's collateral from its escrow to the caller.
- [borrowOnBehalf](https://etherscan.io/address/0xdc2265cbd15bed67b5f2c0b82e23fce4a07ddf6b#code) books the debt to the named user and sends the market's DOLA to the caller.
- Borrowing is open in [this market](https://etherscan.io/address/0xdc2265cbd15bed67b5f2c0b82e23fce4a07ddf6b), and a withdrawal signed by a test key goes through at block 26,640,000.

## Reviewer notes

### Mechanism

withdrawOnBehalf (src/Market.sol, line 509) hashes an EIP-712 message over the caller, the user, the amount, the user's nonce and a deadline, recovers its signer with ecrecover (line 512) and requires it to be the user named in the call (line 535). withdrawInternal then checks the user's withdrawal limit (line 475) and that the user has no DBR deficit (line 476), and pays the amount from the user's escrow to the caller (line 478). borrowOnBehalf (line 435) runs the same check (line 461) and calls borrowInternal, which checks borrowPaused (line 403), the borrow controller and the user's credit limit, books the debt to the user and sends the market's DOLA to the caller (line 412). withdrawMaxOnBehalf (line 551) runs the same check and withdraws the user's whole withdrawal limit to the caller. A holder of a borrower's key withdraws the collateral the debt does not need, or borrows up to the credit limit and keeps the DOLA while the borrower keeps the debt.

### Checks

- not a proxy: no DELEGATECALL opcode and no upgradeTo, upgradeToAndCall or upgrade selector
- Live: signed withdrawals and signed borrows are both open at the block; the controller allows 500,000 DOLA more today with a minimum debt of 3,000 DOLA.
- Governance is the timelock 0x926df14a23be491164dcf93f4c468a50ef659d5b with a delay of 172,800 seconds; the pause guardian 0xe3ed95e130ad9e15643f5a5f232a3dae980784cd can pause borrowing, governance alone unpauses. The market has no upgrade function.
- Holdings at the block: the market holds about 524,903 DOLA to lend and books about 26,701 DOLA of debt; borrowers' CVX collateral (0x4e3fbd56cd56c3e72c1403e103b45db9da5b9d2b) sits in their escrows, not at this address.

- Escrows: the 94 borrowers of this market's CreateEscrow events hold at least $142,604 of their own collateral at the oracle's price (escrow-value).
- Within reach at the block: a forged signature pays at most what the debt doesn't need (getWithdrawalLimit). Over the 17 borrowers with collateral whose own key can sign, an EIP-7702 account included, that is 122,078.0270 CVX, $101,525 at the oracle's price. Each was withdrawn with a forged signature in a read-only run; another key's signature was refused. Repaying their 26,701 DOLA of debt first would free the other $41,079.
- The escrow implementation 0xf2a2…a9c1 is immutable here and has no upgrade function, so nobody can change the check or move existing escrows.

### History

- 2026-12-17: scaffolded by tools/new_finding.py at block 26640000.
- 2026-12-17: judgment written for #3208.
- 2026-12-17: re-rated MEDIUM to HIGH for #3240 (step 2): nobody can change the verification or route existing escrows, and borrowers' own collateral stays forgeable after they migrate. value.basis set to escrow.
- 2026-12-26: #5330: the harm run for each borrower; the card now gives what a forger reaches at once. HIGH stands. value.usd stays what the escrows hold (the lead, #209, 2026-12-26).
