---
id: market-b427fc22-on-behalf-signature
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
  address: '0xb427fc22561f3963b04202f9bb5bcebd76c14a99'
  name: Market
  project: null
  label: null
  code: verified
  code_url: https://etherscan.io/address/0xb427fc22561f3963b04202f9bb5bcebd76c14a99#code
  proxy_of: null
  copies: 1
  family: null
  upgradeable: 'no'
  admin: null
value:
  usd: 20383315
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
  code: '0xb427fc22561f3963b04202f9bb5bcebd76c14a99'
  is: contract
  bytes: 15387
  says: the market is a contract of 15,387 bytes at the block
  for:
  - notes
- id: withdraw-fn
  source: '0xb427fc22561f3963b04202f9bb5bcebd76c14a99'
  file: src/Market.sol
  line: 504
  has: function withdrawOnBehalf(address from, uint amount, uint deadline, uint8 v, bytes32 r, bytes32 s) public
    {
  says: withdrawOnBehalf takes a user, an amount and an ECDSA signature
  for:
  - what
  - evidence-1
- id: withdraw-recover
  source: '0xb427fc22561f3963b04202f9bb5bcebd76c14a99'
  file: src/Market.sol
  line: 507
  has: address recoveredAddress = ecrecover(
  says: withdrawOnBehalf recovers the signer with ecrecover
  for:
  - what
  - evidence-1
  - justification
- id: withdraw-from
  source: '0xb427fc22561f3963b04202f9bb5bcebd76c14a99'
  file: src/Market.sol
  lines:
  - 530
  - 531
  has: require(recoveredAddress != address(0) && recoveredAddress == from, "INVALID_SIGNER"); withdrawInternal(from,
    msg.sender, amount);
  says: the recovered signer must be the named user, and the withdrawal goes to the caller
  for:
  - what
  - evidence-1
  - justification
- id: pay-caller
  source: '0xb427fc22561f3963b04202f9bb5bcebd76c14a99'
  file: src/Market.sol
  line: 473
  has: escrow.pay(to, amount);
  says: withdrawInternal pays from the user's escrow to the given recipient
  for:
  - what
  - evidence-1
- id: borrow-fn
  source: '0xb427fc22561f3963b04202f9bb5bcebd76c14a99'
  file: src/Market.sol
  lines:
  - 456
  - 457
  has: require(recoveredAddress != address(0) && recoveredAddress == from, "INVALID_SIGNER"); borrowInternal(from,
    msg.sender, amount);
  says: borrowOnBehalf accepts the named user's ECDSA signature and borrows for that user to the caller
  for:
  - what
  - evidence-2
  - justification
- id: borrow-recover
  source: '0xb427fc22561f3963b04202f9bb5bcebd76c14a99'
  file: src/Market.sol
  line: 433
  has: address recoveredAddress = ecrecover(
  says: borrowOnBehalf recovers the signer with ecrecover
  for:
  - what
  - evidence-2
- id: dola-to-caller
  source: '0xb427fc22561f3963b04202f9bb5bcebd76c14a99'
  file: src/Market.sol
  line: 407
  has: dola.transfer(to, amount);
  says: borrowInternal sends the market's DOLA to the recipient
  for:
  - what
  - evidence-2
- id: no-1271
  bytecode: '0xb427fc22561f3963b04202f9bb5bcebd76c14a99'
  has: 1626ba7e
  absent: true
  says: the code holds no ERC-1271 isValidSignature selector
  for:
  - what
  - justification
- id: test-withdraw
  call: '0xb427fc22561f3963b04202f9bb5bcebd76c14a99'
  fn: withdrawOnBehalf(address,uint256,uint256,uint8,bytes32,bytes32)()
  args:
  - '0xea554efdb78936574cdd95c8debe8e9189aae9b8'
  - '0'
  - '1800000000'
  - '28'
  - '0x4e342044ec3bfd685988eca347236874eba8788484d2eb8cda0f86aa0925fd1b'
  - '0x4329b78a6be062643c690dc8ab05493d4bede1d83f93a5f5b0595193e3818d6c'
  from: '0x00000000000000000000000000000000000c0ffe'
  is: 0x
  override:
    '0xa6e32d5a9712e72edf0aa536579095e42698ef39':
      code: '0x60206000f3'
    '0xb427fc22561f3963b04202f9bb5bcebd76c14a99':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x000000000000000000000000a6e32d5a9712e72edf0aa536579095e42698ef39'
  says: a withdrawal signed by a test key for its own address goes through, with a stub escrow for that address
  for:
  - what
  - evidence-3
  - notes
- id: test-withdraw-wrong
  call: '0xb427fc22561f3963b04202f9bb5bcebd76c14a99'
  fn: withdrawOnBehalf(address,uint256,uint256,uint8,bytes32,bytes32)()
  args:
  - '0x00000000000000000000000000000000000c0ffe'
  - '0'
  - '1800000000'
  - '28'
  - '0x4e342044ec3bfd685988eca347236874eba8788484d2eb8cda0f86aa0925fd1b'
  - '0x4329b78a6be062643c690dc8ab05493d4bede1d83f93a5f5b0595193e3818d6c'
  from: '0x00000000000000000000000000000000000c0ffe'
  reverts_with: INVALID_SIGNER
  override:
    '0xa6e32d5a9712e72edf0aa536579095e42698ef39':
      code: '0x60206000f3'
    '0xb427fc22561f3963b04202f9bb5bcebd76c14a99':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x000000000000000000000000a6e32d5a9712e72edf0aa536579095e42698ef39'
  says: the same signature offered for another user is refused
  for:
  - what
  - notes
- id: test-borrow
  call: '0xb427fc22561f3963b04202f9bb5bcebd76c14a99'
  fn: borrowOnBehalf(address,uint256,uint256,uint8,bytes32,bytes32)()
  args:
  - '0xea554efdb78936574cdd95c8debe8e9189aae9b8'
  - '5000000000000000000000'
  - '1800000000'
  - '27'
  - '0xe53285af9b9d6fb457ebf124f9d4f3c4224f80a348eaae1a8e793946f7600902'
  - '0x7116956a592a0e0366d470d5dc14af10c6fa87a0d1a0d0cf5ba6c2e2f46c9b7c'
  from: '0x00000000000000000000000000000000000c0ffe'
  reverts_with: Exceeded credit limit
  override:
    '0xa6e32d5a9712e72edf0aa536579095e42698ef39':
      code: '0x60206000f3'
    '0xb427fc22561f3963b04202f9bb5bcebd76c14a99':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x000000000000000000000000a6e32d5a9712e72edf0aa536579095e42698ef39'
  says: a borrow signed by the test key passes the signature and the borrow controller and stops at its empty credit
  for:
  - evidence-2
  - evidence-3
  - notes
- id: test-borrow-wrong
  call: '0xb427fc22561f3963b04202f9bb5bcebd76c14a99'
  fn: borrowOnBehalf(address,uint256,uint256,uint8,bytes32,bytes32)()
  args:
  - '0x00000000000000000000000000000000000c0ffe'
  - '5000000000000000000000'
  - '1800000000'
  - '27'
  - '0xe53285af9b9d6fb457ebf124f9d4f3c4224f80a348eaae1a8e793946f7600902'
  - '0x7116956a592a0e0366d470d5dc14af10c6fa87a0d1a0d0cf5ba6c2e2f46c9b7c'
  from: '0x00000000000000000000000000000000000c0ffe'
  reverts_with: INVALID_SIGNER
  override:
    '0xa6e32d5a9712e72edf0aa536579095e42698ef39':
      code: '0x60206000f3'
    '0xb427fc22561f3963b04202f9bb5bcebd76c14a99':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x000000000000000000000000a6e32d5a9712e72edf0aa536579095e42698ef39'
  says: the same borrow signature offered for another user is refused
  for:
  - what
  - notes
- id: withdraw-max
  source: '0xb427fc22561f3963b04202f9bb5bcebd76c14a99'
  file: src/Market.sol
  lines:
  - 571
  - 572
  has: require(recoveredAddress != address(0) && recoveredAddress == from, "INVALID_SIGNER"); withdrawInternal(from,
    msg.sender, getWithdrawalLimitInternal(from));
  says: withdrawMaxOnBehalf withdraws the named user's whole limit to the caller on the same check
  for:
  - notes
- id: test-withdraw-max
  call: '0xb427fc22561f3963b04202f9bb5bcebd76c14a99'
  fn: withdrawMaxOnBehalf(address,uint256,uint8,bytes32,bytes32)()
  args:
  - '0xea554efdb78936574cdd95c8debe8e9189aae9b8'
  - '1800000000'
  - '28'
  - '0x4d4dbd571e98c88005242db9154325759c341c0a7878957232f495cea1de8e1d'
  - '0x005648c2f2742f92b3f24dc3fd5cbbd8a9b9b82a814b6c314e00217d0dfec446'
  from: '0x00000000000000000000000000000000000c0ffe'
  is: 0x
  override:
    '0xa6e32d5a9712e72edf0aa536579095e42698ef39':
      code: '0x60206000f3'
    '0xb427fc22561f3963b04202f9bb5bcebd76c14a99':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x000000000000000000000000a6e32d5a9712e72edf0aa536579095e42698ef39'
  says: a full withdrawal signed by the test key goes through with the stub escrow
  for:
  - notes
- id: limit-guard
  source: '0xb427fc22561f3963b04202f9bb5bcebd76c14a99'
  file: src/Market.sol
  line: 470
  has: require(limit >= amount, "Insufficient withdrawal limit");
  says: a withdrawal is capped by the user's withdrawal limit
  for:
  - notes
- id: deficit-guard
  source: '0xb427fc22561f3963b04202f9bb5bcebd76c14a99'
  file: src/Market.sol
  line: 471
  has: require(dbr.deficitOf(from) == 0
  says: a withdrawal needs the user to have no DBR deficit
  for:
  - notes
- id: pause-guard
  source: '0xb427fc22561f3963b04202f9bb5bcebd76c14a99'
  file: src/Market.sol
  line: 398
  has: require(!borrowPaused, "Borrowing is paused");
  says: borrowing stops while borrowPaused is set
  for:
  - notes
- id: paused
  call: '0xb427fc22561f3963b04202f9bb5bcebd76c14a99'
  fn: borrowPaused()(bool)
  is: 'false'
  says: borrowing is open at the block
  for:
  - evidence-3
  - notes
- id: pause-who
  source: '0xb427fc22561f3963b04202f9bb5bcebd76c14a99'
  file: src/Market.sol
  line: 222
  has: require(msg.sender == pauseGuardian || msg.sender == gov
  says: the pause guardian or governance can pause borrowing
  for:
  - notes
  - action
- id: unpause-who
  source: '0xb427fc22561f3963b04202f9bb5bcebd76c14a99'
  file: src/Market.sol
  line: 224
  has: require(msg.sender == gov, "Only governance can unpause");
  says: governance alone unpauses borrowing
  for:
  - notes
- id: gov
  call: '0xb427fc22561f3963b04202f9bb5bcebd76c14a99'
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
  call: '0xb427fc22561f3963b04202f9bb5bcebd76c14a99'
  fn: pauseGuardian()(address)
  is: '0xe3ed95e130ad9e15643f5a5f232a3dae980784cd'
  says: the pause guardian of the market
  for:
  - notes
- id: controller
  call: '0xb427fc22561f3963b04202f9bb5bcebd76c14a99'
  fn: borrowController()(address)
  is: '0x01eca33e20a4c379bd8a5361f896a7dd2bae4ce8'
  says: the borrow controller the market asks
  for:
  - notes
- id: daily-limit
  call: '0x01eca33e20a4c379bd8a5361f896a7dd2bae4ce8'
  fn: availableBorrowLimit(address)(uint256)
  args:
  - '0xb427fc22561f3963b04202f9bb5bcebd76c14a99'
  is: '5000000000000000000000000'
  says: what the market may still lend today
  for:
  - notes
- id: min-debt
  call: '0x01eca33e20a4c379bd8a5361f896a7dd2bae4ce8'
  fn: minDebts(address)(uint256)
  args:
  - '0xb427fc22561f3963b04202f9bb5bcebd76c14a99'
  is: '5000000000000000000000'
  says: the smallest debt the controller allows
  for:
  - notes
- id: dola-held
  call: '0x865377367054516e17014ccded1e7d814edc9ce4'
  fn: balanceOf(address)(uint256)
  args:
  - '0xb427fc22561f3963b04202f9bb5bcebd76c14a99'
  is: '40332866023362366392149292'
  says: the DOLA the market holds for borrowers
  for:
  - notes
- id: total-debt
  call: '0xb427fc22561f3963b04202f9bb5bcebd76c14a99'
  fn: totalDebt()(uint256)
  is: '17989150683352871419631608'
  says: the debt booked in the market
  for:
  - notes
- id: collateral
  call: '0xb427fc22561f3963b04202f9bb5bcebd76c14a99'
  fn: collateral()(address)
  is: '0x744793b5110f6ca9cc7cdfe1ce16677c3eb192ef'
  says: the collateral token of the market
  for:
  - notes
- id: collateral-symbol
  call: '0x744793b5110f6ca9cc7cdfe1ce16677c3eb192ef'
  fn: symbol()(string)
  is: DOLA-sUSDe
  says: the collateral token's symbol
  for:
  - notes
- id: no-upgrade
  selector: '0xb427fc22561f3963b04202f9bb5bcebd76c14a99'
  fn: upgradeTo(address)
  absent: true
  says: the market has no upgrade function, so a fix is a new market
  for:
  - action
  - justification
- id: no-upgrade-call
  selector: '0xb427fc22561f3963b04202f9bb5bcebd76c14a99'
  fn: upgradeToAndCall(address,bytes)
  absent: true
  says: nor an upgrade-and-call function
  for:
  - action
  - justification
- id: deposit-escrow
  source: '0xb427fc22561f3963b04202f9bb5bcebd76c14a99'
  file: src/Market.sol
  line: 288
  has: collateral.transferFrom(msg.sender, address(escrow), amount);
  says: a deposit goes into the escrow of the user it is made for, so each escrow holds that user's own collateral
  for:
  - whose
  - notes
- id: value-fn
  source: '0xb427fc22561f3963b04202f9bb5bcebd76c14a99'
  file: src/Market.sol
  line: 323
  has: return collateralBalance * oracle.viewPrice(address(collateral), collateralFactorBps) / 1 ether;
  says: getCollateralValue prices a user's escrow balance at the market oracle's dollar price
  for:
  - notes
- id: escrow-value
  call: '0x0000000000000000000000000000000000005e55'
  data: '0x8406d171000000000000000000000000b427fc22561f3963b04202f9bb5bcebd76c14a990000000000000000000000000000000000000000000000000000000000000040000000000000000000000000000000000000000000000000000000000000002d0000000000000000000000000591926d5d3b9cc48ae6efb8db68025ddc3adfa50000000000000000000000001597e4b7cf6d2877a1d690b6088668afdb0457630000000000000000000000001e0cabef79e70ddaca8859e9a33b306de1a368f900000000000000000000000020a685f4915c9801313e07bf43a9a4c1eb80aadc0000000000000000000000003519ee4d387150f230baca90f5c50e9d296164c6000000000000000000000000363d1bc97415b2f12ea731df20d480d3c0d80b9e000000000000000000000000372c50019fb522a96b24437dc8d981613c5e15ea0000000000000000000000003be3a8613dc18554a73773a5bfb8e9819d360dc00000000000000000000000003cdfd2e8bc356054646cb2c91046c98be1a8ed610000000000000000000000003dc38866539b150e4ac7984cca42041e626243e00000000000000000000000003f0ab812d09b0d38eaee9cb7e3e66d93ed08488000000000000000000000000040693f5883921684d2dce68089c3dda14035e96b00000000000000000000000048d93dabf29aa5d86424a90ee60f419f1837649f00000000000000000000000049a9b46089bfb63d6bc17848fd9bd610ee9c2ddd0000000000000000000000005559adec841d20f21b698996115df83b7640043c00000000000000000000000057f845829140d9d9d8e357fa0d9f943483a12fc50000000000000000000000005a98dbceeca053b7845fc4dd79124f66908ade500000000000000000000000005baac7ccda079839c9524b90df81720834fc039f0000000000000000000000005c0642fe68fc72cf03f676b28faf5cf97cc0b26500000000000000000000000062dfa6eba6a34e55c454894dd9b3e688f88cb09b0000000000000000000000006535020cceb810bdb3f3ca5e93de2460ff7989bb0000000000000000000000006ed3c871ac6aae698a9d6e547a5f54873b091e180000000000000000000000007411356ea8c40bfdd70e7fff9c1a81ddc60ae9550000000000000000000000007c9063122c01837fe83da2521056e10c9b6dd12900000000000000000000000080b30e5bf6963c06c77a5050101c88c9e4319758000000000000000000000000811e8f6d80f38a2f0f8b606cb743a950638f0ad400000000000000000000000086dd1f01a8d94112b2427e1ee13d9c5ea9a436d3000000000000000000000000932c2069c19848fe4eb144803912a5c67ae509e10000000000000000000000009d269caf80970c7e854c99db8b0c20868825546b000000000000000000000000a05e21550eb86462388783047da318d2de20bbda000000000000000000000000a53a13a80d72a855481de5211e7654fabdfe3526000000000000000000000000aa34d20be3f9623ccf5bff53ef4dfa765c3f5dd5000000000000000000000000b4fb31e7b1471a8e52dd1e962a281a732ead59c1000000000000000000000000b6e2c2509808ff15b3fb88618505b3ba07953452000000000000000000000000be55e6b668d0478b0bc1953b93e8d80a0bd0e25c000000000000000000000000ca51baa502e0d08ef928a60e299fd7fd7b7cfb22000000000000000000000000d2bc4e7ecfa4ec39069623854cd114dcd8771b84000000000000000000000000dd049ecf890f9df27f013df408f11660ae6101cf000000000000000000000000dd84ce1adcb3a4908db61a1dfa3353c3974c5a2b000000000000000000000000e170ed9d77792397271d564c7161351d69fe9300000000000000000000000000e3a5bcb68ea2be70c029687bf02d3357417d8d67000000000000000000000000e51d05913b0951cf8b48596274bd086efdcc3ed9000000000000000000000000eaf1eaf9a95c7f1c37bceeaf49423dccdebfc6e1000000000000000000000000ed9376094ce37635827e0cfddc23bfbb6d788469000000000000000000000000f991acd672d5b344afcb29931af6401ed32e2691'
  is: '0x00000000000000000000000000000000000000000010dc55bf044c1b88f955460000000000000000000000000000000000000000000000000000000000000000'
  override:
    '0x0000000000000000000000000000000000005e55':
      code: '0x608060405234801561000f575f80fd5b5060043610610029575f3560e01c80638406d1711461002d575b5f80fd5b61004061003b3660046101ad565b610059565b6040805192835260208301919091520160405180910390f35b5f805f5b83811015610189575f80876001600160a01b03166397904e428888868181106100885761008861022c565b905060200201602081019061009d9190610240565b6040516001600160a01b0390911660248201526044016040516020818303038152906040529060e01b6020820180516001600160e01b0383818316178352505050506040516100ec9190610260565b5f60405180830381855afa9150503d805f8114610124576040519150601f19603f3d011682016040523d82523d5f602084013e610129565b606091505b509150915081801561013c575080516020145b156101665780806020019051810190610155919061028c565b61015f90866102b7565b9450610174565b83610170816102d0565b9450505b50508080610181906102d0565b91505061005d565b50935093915050565b80356001600160a01b03811681146101a8575f80fd5b919050565b5f805f604084860312156101bf575f80fd5b6101c884610192565b9250602084013567ffffffffffffffff808211156101e4575f80fd5b818601915086601f8301126101f7575f80fd5b813581811115610205575f80fd5b8760208260051b8501011115610219575f80fd5b6020830194508093505050509250925092565b634e487b7160e01b5f52603260045260245ffd5b5f60208284031215610250575f80fd5b61025982610192565b9392505050565b5f82515f5b8181101561027f5760208186018101518583015201610265565b505f920191825250919050565b5f6020828403121561029c575f80fd5b5051919050565b634e487b7160e01b5f52601160045260245ffd5b808201808211156102ca576102ca6102a3565b92915050565b5f600182016102e1576102e16102a3565b506001019056fea2646970667358221220b57257cfb500123b5debad7a94785f8580a86a33b6b39df22057f96c4bbf0bc364736f6c63430008140033'
  says: 'an override view contract sums getCollateralValue over the 45 listed borrowers: $20,383,315, 0 calls failing'
  for:
  - whose
  - notes
- id: escrow-impl-fixed
  source: '0xb427fc22561f3963b04202f9bb5bcebd76c14a99'
  file: src/Market.sol
  line: 37
  has: address public immutable escrowImplementation;
  says: the escrow code every borrower's escrow clones is fixed when the market is deployed
  for:
  - justification
  - notes
- id: escrow-impl
  call: '0xb427fc22561f3963b04202f9bb5bcebd76c14a99'
  fn: escrowImplementation()(address)
  is: '0x141e4a7efe8addb63d4a51b30a9a8656ce0678f5'
  says: the escrow implementation of this market
  for:
  - justification
  - notes
- id: escrow-no-upgrade
  selector: '0x141e4a7efe8addb63d4a51b30a9a8656ce0678f5'
  fn: upgradeTo(address)
  absent: true
  says: the escrow implementation has no upgrade function
  for:
  - justification
- id: escrow-no-upgrade-call
  selector: '0x141e4a7efe8addb63d4a51b30a9a8656ce0678f5'
  fn: upgradeToAndCall(address,bytes)
  absent: true
  says: nor an upgrade-and-call function
  for:
  - justification
- id: reach
  call: '0x0000000000000000000000000000000000005e55'
  data: '0x8406d171000000000000000000000000b427fc22561f3963b04202f9bb5bcebd76c14a990000000000000000000000000000000000000000000000000000000000000040000000000000000000000000000000000000000000000000000000000000000100000000000000000000000040693f5883921684d2dce68089c3dda14035e96b'
  is: '0x0000000000000000000000000000000000000000000000000000640b5eece0000000000000000000000000000000000000000000000000000000000000000000'
  override:
    '0x0000000000000000000000000000000000005e55':
      code: '0x608060405234801561000f575f80fd5b5060043610610029575f3560e01c80638406d1711461002d575b5f80fd5b61004061003b3660046101ad565b610059565b6040805192835260208301919091520160405180910390f35b5f805f5b83811015610189575f80876001600160a01b031663c74e6d808888868181106100885761008861022c565b905060200201602081019061009d9190610240565b6040516001600160a01b0390911660248201526044016040516020818303038152906040529060e01b6020820180516001600160e01b0383818316178352505050506040516100ec9190610260565b5f60405180830381855afa9150503d805f8114610124576040519150601f19603f3d011682016040523d82523d5f602084013e610129565b606091505b509150915081801561013c575080516020145b156101665780806020019051810190610155919061028c565b61015f90866102b7565b9450610174565b83610170816102d0565b9450505b50508080610181906102d0565b91505061005d565b50935093915050565b80356001600160a01b03811681146101a8575f80fd5b919050565b5f805f604084860312156101bf575f80fd5b6101c884610192565b9250602084013567ffffffffffffffff808211156101e4575f80fd5b818601915086601f8301126101f7575f80fd5b813581811115610205575f80fd5b8760208260051b8501011115610219575f80fd5b6020830194508093505050509250925092565b634e487b7160e01b5f52603260045260245ffd5b5f60208284031215610250575f80fd5b61025982610192565b9392505050565b5f82515f5b8181101561027f5760208186018101518583015201610265565b505f920191825250919050565b5f6020828403121561029c575f80fd5b5051919050565b634e487b7160e01b5f52601160045260245ffd5b808201808211156102ca576102ca6102a3565b92915050565b5f600182016102e1576102e16102a3565b506001019056fea2646970667358221220b57257cfb500123b5debad7a94785f8580a86a33b6b39df22057f96c4bbf0bc364736f6c63430008140033'
  says: an override view contract sums getWithdrawalLimit over the 1 listed borrowers without real code
  for:
  - what
  - notes
- id: reach-price
  call: '0xabe146cf570fd27ddd985895ce9b138a7110cce8'
  fn: viewPrice(address,uint256)(uint256)
  args:
  - '0x744793b5110f6ca9cc7cdfe1ce16677c3eb192ef'
  - 9200
  is: 1044772912045589860
  says: the oracle's price for the collateral at the block
  for:
  - what
  - notes
- id: code-0591926d
  code: '0x0591926d5d3b9cc48ae6efb8db68025ddc3adfa5'
  is: contract
  says: a borrower with collateral here has real code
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
  note: "tools/verify_card.py, another model, from --prepare: src/Market.sol:507/530, 433/456, 571: withdraw, withdrawMax and borrow OnBehalf accept only ecrecover == from, no 1626ba7e; test-key calls pass; no upgrade path"
  claims: "ebb37d96852dd41f1f15be69d70c68c49b9c96ee8e5e95758ddd0371a3dcd015"
- who: "skylenet:T-01a2824c-d277-7730-9dc6-3e689894cfad, DeepSeek"
  date: 2026-12-17
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: withdrawOnBehalf/borrowOnBehalf check ecrecover == from only (no ERC-1271, no code check); market and escrow implementation not upgradeable; borrowing open; escrow value $20,383,315 over the listed borrowers, whose users."
  claims: "4387b6b200d00118ad0aa7e106b107c98133f593b81a92f4fd3ebadaf4ab1ba2"
- who: "CPerezz:census-01a28342-StampB, Claude"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: ecrecover-only signed withdraw (Market.sol:507,530), immutable; the one borrower is a Safe v1.3.0 holding all $20.38M (node read), so reach $0 as stated"
  claims: "ba4fcff29ae488971459f0542f8bca3e30b57b6421a971f7fa8424bea9b40752"
related: []
---

## What happens

This market keeps each borrower's collateral in its own escrow. Whoever has a borrower's key can withdraw it by signature, even after the account migrates. At the block one Safe holds all of it. No key can sign as that Safe, so a forger reaches nothing until an ordinary account deposits.

## Evidence

- [withdrawOnBehalf](https://etherscan.io/address/0xb427fc22561f3963b04202f9bb5bcebd76c14a99#code) accepts the call when ecrecover returns the named user, then pays that user's collateral from its escrow to the caller.
- [borrowOnBehalf](https://etherscan.io/address/0xb427fc22561f3963b04202f9bb5bcebd76c14a99#code) books the debt to the named user and sends the market's DOLA to the caller.
- Borrowing is open in [this market](https://etherscan.io/address/0xb427fc22561f3963b04202f9bb5bcebd76c14a99), and a withdrawal signed by a test key goes through at block 26,640,000.

## Reviewer notes

### Mechanism

withdrawOnBehalf (src/Market.sol, line 504) hashes an EIP-712 message over the caller, the user, the amount, the user's nonce and a deadline, recovers its signer with ecrecover (line 507) and requires it to be the user named in the call (line 530). withdrawInternal then checks the user's withdrawal limit (line 470) and that the user has no DBR deficit (line 471), and pays the amount from the user's escrow to the caller (line 473). borrowOnBehalf (line 430) runs the same check (line 456) and calls borrowInternal, which checks borrowPaused (line 398), the borrow controller and the user's credit limit, books the debt to the user and sends the market's DOLA to the caller (line 407). withdrawMaxOnBehalf (line 546) runs the same check and withdraws the user's whole withdrawal limit to the caller. A holder of a borrower's key withdraws the collateral the debt does not need, or borrows up to the credit limit and keeps the DOLA while the borrower keeps the debt.

### Checks

- not a proxy: no DELEGATECALL opcode and no upgradeTo, upgradeToAndCall or upgrade selector
- Live: signed withdrawals and signed borrows are both open at the block; the controller allows 5,000,000 DOLA more today with a minimum debt of 5,000 DOLA.
- Governance is the timelock 0x926df14a23be491164dcf93f4c468a50ef659d5b with a delay of 172,800 seconds; the pause guardian 0xe3ed95e130ad9e15643f5a5f232a3dae980784cd can pause borrowing, governance alone unpauses. The market has no upgrade function.
- Holdings at the block: the market holds about 40,332,866 DOLA to lend and books about 17,989,151 DOLA of debt; borrowers' DOLA-sUSDe collateral (0x744793b5110f6ca9cc7cdfe1ce16677c3eb192ef) sits in their escrows, not at this address.

- Escrows: the 45 borrowers of this market's CreateEscrow events hold at least $20,383,315 of their own collateral at the oracle's price (escrow-value).
- Within reach at the block: a forged signature pays at most what the debt doesn't need (getWithdrawalLimit). Over the one borrower with collateral whose own key can sign, an EIP-7702 account included, that is 0.0001 DOLA-sUSDe, $0 at the oracle's price. Each was withdrawn with a forged signature in a read-only run; another key's signature was refused. One borrower with real code holds $20,383,315; ecrecover can't return such an address.
- The escrow implementation 0x141e…78f5 is immutable here and has no upgrade function, so nobody can change the check or move existing escrows.

### History

- 2026-12-17: scaffolded by tools/new_finding.py at block 26640000.
- 2026-12-17: judgment written for #3208.
- 2026-12-17: re-rated MEDIUM to HIGH for #3240 (step 2): nobody can change the verification or route existing escrows, and borrowers' own collateral stays forgeable after they migrate. value.basis set to escrow.
- 2026-12-26: #5330: the harm run for each borrower; the card now gives what a forger reaches at once. HIGH stands. value.usd stays what the escrows hold (the lead, #209, 2026-12-26).
