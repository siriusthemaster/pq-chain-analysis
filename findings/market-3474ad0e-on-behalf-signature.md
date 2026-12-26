---
id: market-3474ad0e-on-behalf-signature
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
  address: '0x3474ad0e3a9775c9f68b415a7a9880b0cab9397a'
  name: Market
  project: null
  label: null
  code: verified
  code_url: https://etherscan.io/address/0x3474ad0e3a9775c9f68b415a7a9880b0cab9397a#code
  proxy_of: null
  copies: 1
  family: null
  upgradeable: 'no'
  admin: null
value:
  usd: 242269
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
  code: '0x3474ad0e3a9775c9f68b415a7a9880b0cab9397a'
  is: contract
  bytes: 12576
  says: the market is a contract of 12,576 bytes at the block
  for:
  - notes
- id: withdraw-fn
  source: '0x3474ad0e3a9775c9f68b415a7a9880b0cab9397a'
  file: src/Market.sol
  line: 500
  has: function withdrawOnBehalf(address from, uint amount, uint deadline, uint8 v, bytes32 r, bytes32 s) public
    {
  says: withdrawOnBehalf takes a user, an amount and an ECDSA signature
  for:
  - what
  - evidence-1
- id: withdraw-recover
  source: '0x3474ad0e3a9775c9f68b415a7a9880b0cab9397a'
  file: src/Market.sol
  line: 503
  has: address recoveredAddress = ecrecover(
  says: withdrawOnBehalf recovers the signer with ecrecover
  for:
  - what
  - evidence-1
  - justification
- id: withdraw-from
  source: '0x3474ad0e3a9775c9f68b415a7a9880b0cab9397a'
  file: src/Market.sol
  lines:
  - 526
  - 527
  has: require(recoveredAddress != address(0) && recoveredAddress == from, "INVALID_SIGNER"); withdrawInternal(from,
    msg.sender, amount);
  says: the recovered signer must be the named user, and the withdrawal goes to the caller
  for:
  - what
  - evidence-1
  - justification
- id: pay-caller
  source: '0x3474ad0e3a9775c9f68b415a7a9880b0cab9397a'
  file: src/Market.sol
  line: 478
  has: escrow.pay(to, amount);
  says: withdrawInternal pays from the user's escrow to the given recipient
  for:
  - what
  - evidence-1
- id: borrow-fn
  source: '0x3474ad0e3a9775c9f68b415a7a9880b0cab9397a'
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
  source: '0x3474ad0e3a9775c9f68b415a7a9880b0cab9397a'
  file: src/Market.sol
  line: 438
  has: address recoveredAddress = ecrecover(
  says: borrowOnBehalf recovers the signer with ecrecover
  for:
  - what
  - evidence-2
- id: dola-to-caller
  source: '0x3474ad0e3a9775c9f68b415a7a9880b0cab9397a'
  file: src/Market.sol
  line: 412
  has: dola.transfer(to, amount);
  says: borrowInternal sends the market's DOLA to the recipient
  for:
  - what
  - evidence-2
- id: no-1271
  bytecode: '0x3474ad0e3a9775c9f68b415a7a9880b0cab9397a'
  has: 1626ba7e
  absent: true
  says: the code holds no ERC-1271 isValidSignature selector
  for:
  - what
  - justification
- id: test-withdraw
  call: '0x3474ad0e3a9775c9f68b415a7a9880b0cab9397a'
  fn: withdrawOnBehalf(address,uint256,uint256,uint8,bytes32,bytes32)()
  args:
  - '0xea554efdb78936574cdd95c8debe8e9189aae9b8'
  - '0'
  - '1800000000'
  - '28'
  - '0x69c7539db0e8ea40443fab53ed32c24a13ae2ad0a5b3e7e1e9f3b195a5656b0b'
  - '0x220815bfd62f542665c3fca003b46c1349abd11949bf20cf0abb316344d51bf5'
  from: '0x00000000000000000000000000000000000c0ffe'
  is: 0x
  override:
    '0x9381f91f6a007f75a30155f085705bee2236bc8d':
      code: '0x60206000f3'
    '0x3474ad0e3a9775c9f68b415a7a9880b0cab9397a':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x0000000000000000000000009381f91f6a007f75a30155f085705bee2236bc8d'
  says: a withdrawal signed by a test key for its own address goes through, with a stub escrow for that address
  for:
  - what
  - evidence-3
  - notes
- id: test-withdraw-wrong
  call: '0x3474ad0e3a9775c9f68b415a7a9880b0cab9397a'
  fn: withdrawOnBehalf(address,uint256,uint256,uint8,bytes32,bytes32)()
  args:
  - '0x00000000000000000000000000000000000c0ffe'
  - '0'
  - '1800000000'
  - '28'
  - '0x69c7539db0e8ea40443fab53ed32c24a13ae2ad0a5b3e7e1e9f3b195a5656b0b'
  - '0x220815bfd62f542665c3fca003b46c1349abd11949bf20cf0abb316344d51bf5'
  from: '0x00000000000000000000000000000000000c0ffe'
  reverts_with: INVALID_SIGNER
  override:
    '0x9381f91f6a007f75a30155f085705bee2236bc8d':
      code: '0x60206000f3'
    '0x3474ad0e3a9775c9f68b415a7a9880b0cab9397a':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x0000000000000000000000009381f91f6a007f75a30155f085705bee2236bc8d'
  says: the same signature offered for another user is refused
  for:
  - what
  - notes
- id: test-borrow
  call: '0x3474ad0e3a9775c9f68b415a7a9880b0cab9397a'
  fn: borrowOnBehalf(address,uint256,uint256,uint8,bytes32,bytes32)()
  args:
  - '0xea554efdb78936574cdd95c8debe8e9189aae9b8'
  - '3000000000000000000000'
  - '1800000000'
  - '28'
  - '0xf501d26e3aebcb8a3cfca02373e3ab98ed1354daecdd39cf77c3e9d722266124'
  - '0x2c5bf738882b617525b8d14b51be497bbb8b568c17a8459a70260334fd3f3428'
  from: '0x00000000000000000000000000000000000c0ffe'
  reverts_with: Exceeded credit limit
  override:
    '0x9381f91f6a007f75a30155f085705bee2236bc8d':
      code: '0x60206000f3'
    '0x3474ad0e3a9775c9f68b415a7a9880b0cab9397a':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x0000000000000000000000009381f91f6a007f75a30155f085705bee2236bc8d'
  says: a borrow signed by the test key passes the signature and the borrow controller and stops at its empty credit
  for:
  - evidence-2
  - evidence-3
  - notes
- id: test-borrow-wrong
  call: '0x3474ad0e3a9775c9f68b415a7a9880b0cab9397a'
  fn: borrowOnBehalf(address,uint256,uint256,uint8,bytes32,bytes32)()
  args:
  - '0x00000000000000000000000000000000000c0ffe'
  - '3000000000000000000000'
  - '1800000000'
  - '28'
  - '0xf501d26e3aebcb8a3cfca02373e3ab98ed1354daecdd39cf77c3e9d722266124'
  - '0x2c5bf738882b617525b8d14b51be497bbb8b568c17a8459a70260334fd3f3428'
  from: '0x00000000000000000000000000000000000c0ffe'
  reverts_with: INVALID_SIGNER
  override:
    '0x9381f91f6a007f75a30155f085705bee2236bc8d':
      code: '0x60206000f3'
    '0x3474ad0e3a9775c9f68b415a7a9880b0cab9397a':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x0000000000000000000000009381f91f6a007f75a30155f085705bee2236bc8d'
  says: the same borrow signature offered for another user is refused
  for:
  - what
  - notes
- id: limit-guard
  source: '0x3474ad0e3a9775c9f68b415a7a9880b0cab9397a'
  file: src/Market.sol
  line: 475
  has: require(limit >= amount, "Insufficient withdrawal limit");
  says: a withdrawal is capped by the user's withdrawal limit
  for:
  - notes
- id: deficit-guard
  source: '0x3474ad0e3a9775c9f68b415a7a9880b0cab9397a'
  file: src/Market.sol
  line: 476
  has: require(dbr.deficitOf(from) == 0
  says: a withdrawal needs the user to have no DBR deficit
  for:
  - notes
- id: pause-guard
  source: '0x3474ad0e3a9775c9f68b415a7a9880b0cab9397a'
  file: src/Market.sol
  line: 403
  has: require(!borrowPaused, "Borrowing is paused");
  says: borrowing stops while borrowPaused is set
  for:
  - notes
- id: paused
  call: '0x3474ad0e3a9775c9f68b415a7a9880b0cab9397a'
  fn: borrowPaused()(bool)
  is: 'false'
  says: borrowing is open at the block
  for:
  - evidence-3
  - notes
- id: pause-who
  source: '0x3474ad0e3a9775c9f68b415a7a9880b0cab9397a'
  file: src/Market.sol
  line: 227
  has: require(msg.sender == pauseGuardian || msg.sender == gov
  says: the pause guardian or governance can pause borrowing
  for:
  - notes
  - action
- id: unpause-who
  source: '0x3474ad0e3a9775c9f68b415a7a9880b0cab9397a'
  file: src/Market.sol
  line: 229
  has: require(msg.sender == gov, "Only governance can unpause");
  says: governance alone unpauses borrowing
  for:
  - notes
- id: gov
  call: '0x3474ad0e3a9775c9f68b415a7a9880b0cab9397a'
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
  call: '0x3474ad0e3a9775c9f68b415a7a9880b0cab9397a'
  fn: pauseGuardian()(address)
  is: '0xe3ed95e130ad9e15643f5a5f232a3dae980784cd'
  says: the pause guardian of the market
  for:
  - notes
- id: controller
  call: '0x3474ad0e3a9775c9f68b415a7a9880b0cab9397a'
  fn: borrowController()(address)
  is: '0x01eca33e20a4c379bd8a5361f896a7dd2bae4ce8'
  says: the borrow controller the market asks
  for:
  - notes
- id: daily-limit
  call: '0x01eca33e20a4c379bd8a5361f896a7dd2bae4ce8'
  fn: availableBorrowLimit(address)(uint256)
  args:
  - '0x3474ad0e3a9775c9f68b415a7a9880b0cab9397a'
  is: '500000000000000000000000'
  says: what the market may still lend today
  for:
  - notes
- id: min-debt
  call: '0x01eca33e20a4c379bd8a5361f896a7dd2bae4ce8'
  fn: minDebts(address)(uint256)
  args:
  - '0x3474ad0e3a9775c9f68b415a7a9880b0cab9397a'
  is: '3000000000000000000000'
  says: the smallest debt the controller allows
  for:
  - notes
- id: dola-held
  call: '0x865377367054516e17014ccded1e7d814edc9ce4'
  fn: balanceOf(address)(uint256)
  args:
  - '0x3474ad0e3a9775c9f68b415a7a9880b0cab9397a'
  is: '54562998416791046413227'
  says: the DOLA the market holds for borrowers
  for:
  - notes
- id: total-debt
  call: '0x3474ad0e3a9775c9f68b415a7a9880b0cab9397a'
  fn: totalDebt()(uint256)
  is: '75407539723874841974053'
  says: the debt booked in the market
  for:
  - notes
- id: collateral
  call: '0x3474ad0e3a9775c9f68b415a7a9880b0cab9397a'
  fn: collateral()(address)
  is: '0x62b9c7356a2dc64a1969e19c23e4f579f9810aa7'
  says: the collateral token of the market
  for:
  - notes
- id: collateral-symbol
  call: '0x62b9c7356a2dc64a1969e19c23e4f579f9810aa7'
  fn: symbol()(string)
  is: cvxCRV
  says: the collateral token's symbol
  for:
  - notes
- id: no-upgrade
  selector: '0x3474ad0e3a9775c9f68b415a7a9880b0cab9397a'
  fn: upgradeTo(address)
  absent: true
  says: the market has no upgrade function, so a fix is a new market
  for:
  - action
  - justification
- id: no-upgrade-call
  selector: '0x3474ad0e3a9775c9f68b415a7a9880b0cab9397a'
  fn: upgradeToAndCall(address,bytes)
  absent: true
  says: nor an upgrade-and-call function
  for:
  - action
  - justification
- id: deposit-escrow
  source: '0x3474ad0e3a9775c9f68b415a7a9880b0cab9397a'
  file: src/Market.sol
  line: 293
  has: collateral.transferFrom(msg.sender, address(escrow), amount);
  says: a deposit goes into the escrow of the user it is made for, so each escrow holds that user's own collateral
  for:
  - whose
  - notes
- id: value-fn
  source: '0x3474ad0e3a9775c9f68b415a7a9880b0cab9397a'
  file: src/Market.sol
  line: 328
  has: return collateralBalance * oracle.viewPrice(address(collateral), collateralFactorBps) / 1 ether;
  says: getCollateralValue prices a user's escrow balance at the market oracle's dollar price
  for:
  - notes
- id: escrow-value
  call: '0x0000000000000000000000000000000000005e55'
  data: '0x8406d1710000000000000000000000003474ad0e3a9775c9f68b415a7a9880b0cab9397a00000000000000000000000000000000000000000000000000000000000000400000000000000000000000000000000000000000000000000000000000000039000000000000000000000000009d13e9bec94bf16791098ce4e5c168d27a9f07000000000000000000000000022ed785debd674f473ee74557b6712f47ec55f0000000000000000000000000154001a2f9f816389b2f6d9e07563ce0359d813d0000000000000000000000001e0cabef79e70ddaca8859e9a33b306de1a368f90000000000000000000000001e121993b4a8bc79d18a4c409db84c100fff25f500000000000000000000000024f84bd39d4092f4c5e449ddf5f1d913210c569100000000000000000000000036cc7b13029b5dee4034745fb4f24034f3f2ffc6000000000000000000000000387acb7f56a6f29137a21d7eb755a3f638cab45b00000000000000000000000039415255619783a2e71fcf7d8f708a951d92e1b60000000000000000000000003c57cb6c743b190cec13cd804afd753531b94ea80000000000000000000000003f3140067291c27ccf93b436155b34c5f6d6a22400000000000000000000000040995be626b14c1e02434fa6976434d245bbf99000000000000000000000000041d7e3da4678ac1f5b7f607c9f6f2140b87adc7c00000000000000000000000048d93dabf29aa5d86424a90ee60f419f1837649f0000000000000000000000004a1b88c916aa34fec3210b88e31a248caac155350000000000000000000000004daf8ce9d729ca4f121381ec4b22123627c1c0040000000000000000000000005a34897a6c1607811ae763350839720c021076820000000000000000000000005fc79e21ceca2aa0f7a0aac71ef3ddde8f004e9e00000000000000000000000062dfa6eba6a34e55c454894dd9b3e688f88cb09b00000000000000000000000066be2b7ec3c5524c2c741e9421714b39079969e400000000000000000000000069f5ef7b3f5bc2777e11a3042d8db692760ca43b0000000000000000000000007a16ff8270133f063aab6c9977183d9e728354280000000000000000000000007bdfe11c4981dd4c33e1aa62457b8773253791b300000000000000000000000081da4f0bcea8d330d790da28bf5349d29ad51fda0000000000000000000000008d46f6e3b726d17139238d8d1d372838be422dbe00000000000000000000000093272a0a576891254403570acd8f04a49efded4200000000000000000000000093e225d4cbf1913c30409a75201f6ed32a6b6f770000000000000000000000009648b93cd94b6ff50892a511769705497c3ce65c000000000000000000000000972132eb3642d47842c837a68c5bb18521a9ad380000000000000000000000009799270e37c9dc0f830165c4be838f03a11cfbb90000000000000000000000009b422e571eb2cb9837efdc4f9087194d65fb070a0000000000000000000000009bb98140f36553db71fe4a570ac0b1401bc61b4f0000000000000000000000009c0d1f4a029c46265831d120dee9cdc72f0ab3c3000000000000000000000000a1f0aee15a81aa288d7f3d2c225b4e6b98efb748000000000000000000000000a2b2be181d4cc8db35911ff4de753fb7f2fc80c1000000000000000000000000a6912c7a5f4e809fb1f1b08407d9370606c546a2000000000000000000000000aac0aa431c237c2c0b5f041c8e59b3f1a43ac78f000000000000000000000000b0e83c2d71a991017e0116d58c5765abc57384af000000000000000000000000b34304ae0234e50e723a6d6ece336471be878a9f000000000000000000000000b53d014ff74c58787649604002fc6af7f8d179d8000000000000000000000000b577517fb7a0a174551d6933c7ff2f0eea3004b6000000000000000000000000b6af7c04f67b5eb61f0dc7ac4a760888ec3e3887000000000000000000000000b957dccaa1ccfb1eb78b495b499801d591d8a403000000000000000000000000bdeeca88ea1c490c59e104e486de5702bfd38601000000000000000000000000c1671c9efc9a2ecc347238bea054fc6d1c6c28f9000000000000000000000000c4dd018f8c281bd4a7df9777546d1c0fde3826f9000000000000000000000000c72aed14386158960d0e93fecb83642e68482e4b000000000000000000000000d614fb72baa5229f07a7f915f1b6ba3ecedcf860000000000000000000000000d74ba3faefbfcd51b2bef30fcac0898837bb3332000000000000000000000000d9cf40843b0f056f3113bec6fc3a032278d45e0b000000000000000000000000e32a8cf93af8661ec4708ef627b255801184ad2f000000000000000000000000e81b85cd6903deccfea9c4d3fa87d29bf02e5cc0000000000000000000000000ebe2eb875eccfb50a99675420f58174ddf564cf7000000000000000000000000f516199866cff36a03069e459827996e5cfb33f7000000000000000000000000f8c2903d903774bbc543d5cdbe15396e60d7760f000000000000000000000000f9a2fa22cb7df26e3a10622c696f37fc345c6239000000000000000000000000fb2a4e6e2aa6fb965acbcf59e4cc51a751642dcd'
  is: '0x00000000000000000000000000000000000000000000334d73536bd271d661a50000000000000000000000000000000000000000000000000000000000000000'
  override:
    '0x0000000000000000000000000000000000005e55':
      code: '0x608060405234801561000f575f80fd5b5060043610610029575f3560e01c80638406d1711461002d575b5f80fd5b61004061003b3660046101ad565b610059565b6040805192835260208301919091520160405180910390f35b5f805f5b83811015610189575f80876001600160a01b03166397904e428888868181106100885761008861022c565b905060200201602081019061009d9190610240565b6040516001600160a01b0390911660248201526044016040516020818303038152906040529060e01b6020820180516001600160e01b0383818316178352505050506040516100ec9190610260565b5f60405180830381855afa9150503d805f8114610124576040519150601f19603f3d011682016040523d82523d5f602084013e610129565b606091505b509150915081801561013c575080516020145b156101665780806020019051810190610155919061028c565b61015f90866102b7565b9450610174565b83610170816102d0565b9450505b50508080610181906102d0565b91505061005d565b50935093915050565b80356001600160a01b03811681146101a8575f80fd5b919050565b5f805f604084860312156101bf575f80fd5b6101c884610192565b9250602084013567ffffffffffffffff808211156101e4575f80fd5b818601915086601f8301126101f7575f80fd5b813581811115610205575f80fd5b8760208260051b8501011115610219575f80fd5b6020830194508093505050509250925092565b634e487b7160e01b5f52603260045260245ffd5b5f60208284031215610250575f80fd5b61025982610192565b9392505050565b5f82515f5b8181101561027f5760208186018101518583015201610265565b505f920191825250919050565b5f6020828403121561029c575f80fd5b5051919050565b634e487b7160e01b5f52601160045260245ffd5b808201808211156102ca576102ca6102a3565b92915050565b5f600182016102e1576102e16102a3565b506001019056fea2646970667358221220b57257cfb500123b5debad7a94785f8580a86a33b6b39df22057f96c4bbf0bc364736f6c63430008140033'
  says: 'an override view contract sums getCollateralValue over the 57 listed borrowers: $242,269, 0 calls failing'
  for:
  - whose
  - notes
- id: escrow-impl-fixed
  source: '0x3474ad0e3a9775c9f68b415a7a9880b0cab9397a'
  file: src/Market.sol
  line: 42
  has: address public immutable escrowImplementation;
  says: the escrow code every borrower's escrow clones is fixed when the market is deployed
  for:
  - justification
  - notes
- id: escrow-impl
  call: '0x3474ad0e3a9775c9f68b415a7a9880b0cab9397a'
  fn: escrowImplementation()(address)
  is: '0x2f32a5e5e000d1a7257090df260fc08f0bab2125'
  says: the escrow implementation of this market
  for:
  - justification
  - notes
- id: escrow-no-upgrade
  selector: '0x2f32a5e5e000d1a7257090df260fc08f0bab2125'
  fn: upgradeTo(address)
  absent: true
  says: the escrow implementation has no upgrade function
  for:
  - justification
- id: escrow-no-upgrade-call
  selector: '0x2f32a5e5e000d1a7257090df260fc08f0bab2125'
  fn: upgradeToAndCall(address,bytes)
  absent: true
  says: nor an upgrade-and-call function
  for:
  - justification
- id: reach
  call: '0x0000000000000000000000000000000000005e55'
  data: '0x8406d1710000000000000000000000003474ad0e3a9775c9f68b415a7a9880b0cab9397a0000000000000000000000000000000000000000000000000000000000000040000000000000000000000000000000000000000000000000000000000000000c0000000000000000000000009bb98140f36553db71fe4a570ac0b1401bc61b4f00000000000000000000000024f84bd39d4092f4c5e449ddf5f1d913210c5691000000000000000000000000ebe2eb875eccfb50a99675420f58174ddf564cf7000000000000000000000000022ed785debd674f473ee74557b6712f47ec55f0000000000000000000000000972132eb3642d47842c837a68c5bb18521a9ad3800000000000000000000000041d7e3da4678ac1f5b7f607c9f6f2140b87adc7c000000000000000000000000154001a2f9f816389b2f6d9e07563ce0359d813d000000000000000000000000b577517fb7a0a174551d6933c7ff2f0eea3004b60000000000000000000000005a34897a6c1607811ae763350839720c02107682000000000000000000000000387acb7f56a6f29137a21d7eb755a3f638cab45b000000000000000000000000b0e83c2d71a991017e0116d58c5765abc57384af00000000000000000000000062dfa6eba6a34e55c454894dd9b3e688f88cb09b'
  is: '0x000000000000000000000000000000000000000000015397b708c9c9761cdf1a0000000000000000000000000000000000000000000000000000000000000000'
  override:
    '0x0000000000000000000000000000000000005e55':
      code: '0x608060405234801561000f575f80fd5b5060043610610029575f3560e01c80638406d1711461002d575b5f80fd5b61004061003b3660046101ad565b610059565b6040805192835260208301919091520160405180910390f35b5f805f5b83811015610189575f80876001600160a01b031663c74e6d808888868181106100885761008861022c565b905060200201602081019061009d9190610240565b6040516001600160a01b0390911660248201526044016040516020818303038152906040529060e01b6020820180516001600160e01b0383818316178352505050506040516100ec9190610260565b5f60405180830381855afa9150503d805f8114610124576040519150601f19603f3d011682016040523d82523d5f602084013e610129565b606091505b509150915081801561013c575080516020145b156101665780806020019051810190610155919061028c565b61015f90866102b7565b9450610174565b83610170816102d0565b9450505b50508080610181906102d0565b91505061005d565b50935093915050565b80356001600160a01b03811681146101a8575f80fd5b919050565b5f805f604084860312156101bf575f80fd5b6101c884610192565b9250602084013567ffffffffffffffff808211156101e4575f80fd5b818601915086601f8301126101f7575f80fd5b813581811115610205575f80fd5b8760208260051b8501011115610219575f80fd5b6020830194508093505050509250925092565b634e487b7160e01b5f52603260045260245ffd5b5f60208284031215610250575f80fd5b61025982610192565b9392505050565b5f82515f5b8181101561027f5760208186018101518583015201610265565b505f920191825250919050565b5f6020828403121561029c575f80fd5b5051919050565b634e487b7160e01b5f52601160045260245ffd5b808201808211156102ca576102ca6102a3565b92915050565b5f600182016102e1576102e16102a3565b506001019056fea2646970667358221220b57257cfb500123b5debad7a94785f8580a86a33b6b39df22057f96c4bbf0bc364736f6c63430008140033'
  says: an override view contract sums getWithdrawalLimit over the 12 listed borrowers without real code
  for:
  - what
  - notes
- id: reach-price
  call: '0xabe146cf570fd27ddd985895ce9b138a7110cce8'
  fn: viewPrice(address,uint256)(uint256)
  args:
  - '0x62b9c7356a2dc64a1969e19c23e4f579f9810aa7'
  - 4800
  is: 53109293579722509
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
  note: "tools/verify_card.py, another model, from --prepare: withdrawOnBehalf/borrowOnBehalf accept the user's ecrecover only (src/Market.sol:526,461); test-withdraw passes, wrong-user reverts, borrowPaused false, no 1271 or upgrade"
  claims: "58787c882470813ab31f351bc3a26c8964d302c9f278f5dc771480a1aafc967d"
- who: "skylenet:T-01a2824c-d277-7730-9dc6-3e689894cfad, DeepSeek"
  date: 2026-12-17
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: withdrawOnBehalf/borrowOnBehalf check ecrecover == from only (no ERC-1271, no code check); market and escrow implementation not upgradeable; borrowing open; escrow value $242,269 over the listed borrowers, whose users."
  claims: "4dc44c335a836525da120a80f0016e52e13dc84b0fc56af766efd14a1c742f83"
- who: "CPerezz:census-01a28342-StampA, Claude"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: withdrawOnBehalf/borrowOnBehalf accept ecrecover==user (Market.sol withdraw-from, borrow-fn), no 1271, test-key withdrawal passes, stated reach recomputes; PQ-19 card is another issue."
  claims: "4652d7246b7e4fb0b197c045031267c94da5d10283046b7674c6133fd185bc04"
related:
- market-3474ad0e-signed-shortcut-lost
---

## What happens

This market keeps each borrower's collateral in its own escrow. Whoever has a borrower's key can withdraw or borrow by signature, even after the account migrates. At the block that puts $85,170 within a forger's reach at once; the rest backs the borrowers' own debts.

## Evidence

- [withdrawOnBehalf](https://etherscan.io/address/0x3474ad0e3a9775c9f68b415a7a9880b0cab9397a#code) accepts the call when ecrecover returns the named user, then pays that user's collateral from its escrow to the caller.
- [borrowOnBehalf](https://etherscan.io/address/0x3474ad0e3a9775c9f68b415a7a9880b0cab9397a#code) books the debt to the named user and sends the market's DOLA to the caller.
- Borrowing is open in [this market](https://etherscan.io/address/0x3474ad0e3a9775c9f68b415a7a9880b0cab9397a), and a withdrawal signed by a test key goes through at block 26,640,000.

## Reviewer notes

### Mechanism

withdrawOnBehalf (src/Market.sol, line 500) hashes an EIP-712 message over the caller, the user, the amount, the user's nonce and a deadline, recovers its signer with ecrecover (line 503) and requires it to be the user named in the call (line 526). withdrawInternal then checks the user's withdrawal limit (line 475) and that the user has no DBR deficit (line 476), and pays the amount from the user's escrow to the caller (line 478). borrowOnBehalf (line 435) runs the same check (line 461) and calls borrowInternal, which checks borrowPaused (line 403), the borrow controller and the user's credit limit, books the debt to the user and sends the market's DOLA to the caller (line 412). A holder of a borrower's key withdraws the collateral the debt does not need, or borrows up to the credit limit and keeps the DOLA while the borrower keeps the debt.

### Checks

- not a proxy: no DELEGATECALL opcode and no upgradeTo, upgradeToAndCall or upgrade selector
- Live: signed withdrawals and signed borrows are both open at the block; the controller allows 500,000 DOLA more today with a minimum debt of 3,000 DOLA.
- Governance is the timelock 0x926df14a23be491164dcf93f4c468a50ef659d5b with a delay of 172,800 seconds; the pause guardian 0xe3ed95e130ad9e15643f5a5f232a3dae980784cd can pause borrowing, governance alone unpauses. The market has no upgrade function.
- Holdings at the block: the market holds about 54,563 DOLA to lend and books about 75,408 DOLA of debt; borrowers' cvxCRV collateral (0x62b9c7356a2dc64a1969e19c23e4f579f9810aa7) sits in their escrows, not at this address.

- Escrows: the 57 borrowers of this market's CreateEscrow events hold at least $242,269 of their own collateral at the oracle's price (escrow-value).
- Within reach at the block: a forged signature pays at most what the debt doesn't need (getWithdrawalLimit). Over the 12 borrowers with collateral whose own key can sign, an EIP-7702 account included, that is 1,603,680.8851 cvxCRV, $85,170 at the oracle's price. Each was withdrawn with a forged signature in a read-only run; another key's signature was refused. Repaying their 75,408 DOLA of debt first would free the other $157,099.
- The escrow implementation 0x2f32…2125 is immutable here and has no upgrade function, so nobody can change the check or move existing escrows.

### History

- 2026-12-17: scaffolded by tools/new_finding.py at block 26640000.
- 2026-12-17: judgment written for #3208.
- 2026-12-17: re-rated MEDIUM to HIGH for #3240 (step 2): nobody can change the verification or route existing escrows, and borrowers' own collateral stays forgeable after they migrate. value.basis set to escrow.
- 2026-12-26: #5330: the harm run for each borrower; the card now gives what a forger reaches at once. HIGH stands. value.usd stays what the escrows hold (the lead, #209, 2026-12-26).
