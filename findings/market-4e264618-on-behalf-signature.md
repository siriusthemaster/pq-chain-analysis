---
id: market-4e264618-on-behalf-signature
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
  address: '0x4e264618dc015219cd83dbc53b31251d73c2db1a'
  name: Market
  project: null
  label: null
  code: verified
  code_url: https://etherscan.io/address/0x4e264618dc015219cd83dbc53b31251d73c2db1a#code
  proxy_of: null
  copies: 1
  family: null
  upgradeable: 'no'
  admin: null
value:
  usd: 7055371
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
  code: '0x4e264618dc015219cd83dbc53b31251d73c2db1a'
  is: contract
  bytes: 15387
  says: the market is a contract of 15,387 bytes at the block
  for:
  - notes
- id: withdraw-fn
  source: '0x4e264618dc015219cd83dbc53b31251d73c2db1a'
  file: src/Market.sol
  line: 504
  has: function withdrawOnBehalf(address from, uint amount, uint deadline, uint8 v, bytes32 r, bytes32 s) public
    {
  says: withdrawOnBehalf takes a user, an amount and an ECDSA signature
  for:
  - what
  - evidence-1
- id: withdraw-recover
  source: '0x4e264618dc015219cd83dbc53b31251d73c2db1a'
  file: src/Market.sol
  line: 507
  has: address recoveredAddress = ecrecover(
  says: withdrawOnBehalf recovers the signer with ecrecover
  for:
  - what
  - evidence-1
  - justification
- id: withdraw-from
  source: '0x4e264618dc015219cd83dbc53b31251d73c2db1a'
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
  source: '0x4e264618dc015219cd83dbc53b31251d73c2db1a'
  file: src/Market.sol
  line: 473
  has: escrow.pay(to, amount);
  says: withdrawInternal pays from the user's escrow to the given recipient
  for:
  - what
  - evidence-1
- id: borrow-fn
  source: '0x4e264618dc015219cd83dbc53b31251d73c2db1a'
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
  source: '0x4e264618dc015219cd83dbc53b31251d73c2db1a'
  file: src/Market.sol
  line: 433
  has: address recoveredAddress = ecrecover(
  says: borrowOnBehalf recovers the signer with ecrecover
  for:
  - what
  - evidence-2
- id: dola-to-caller
  source: '0x4e264618dc015219cd83dbc53b31251d73c2db1a'
  file: src/Market.sol
  line: 407
  has: dola.transfer(to, amount);
  says: borrowInternal sends the market's DOLA to the recipient
  for:
  - what
  - evidence-2
- id: no-1271
  bytecode: '0x4e264618dc015219cd83dbc53b31251d73c2db1a'
  has: 1626ba7e
  absent: true
  says: the code holds no ERC-1271 isValidSignature selector
  for:
  - what
  - justification
- id: test-withdraw
  call: '0x4e264618dc015219cd83dbc53b31251d73c2db1a'
  fn: withdrawOnBehalf(address,uint256,uint256,uint8,bytes32,bytes32)()
  args:
  - '0xea554efdb78936574cdd95c8debe8e9189aae9b8'
  - '0'
  - '1800000000'
  - '28'
  - '0x90081c3a4e9f72ffcadacc39698d49b3cc52912c2b9900cb3e6ae9a7f6442854'
  - '0x5e2cb52e3f7ae0e38fc47044a1642d1b6c57a94c0e3ad7a153d9b56070bfcfc7'
  from: '0x00000000000000000000000000000000000c0ffe'
  is: 0x
  override:
    '0x4b4d5153723b1b73ed29f3bdc2734fed1d9a3526':
      code: '0x60206000f3'
    '0x4e264618dc015219cd83dbc53b31251d73c2db1a':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x0000000000000000000000004b4d5153723b1b73ed29f3bdc2734fed1d9a3526'
  says: a withdrawal signed by a test key for its own address goes through, with a stub escrow for that address
  for:
  - what
  - evidence-3
  - notes
- id: test-withdraw-wrong
  call: '0x4e264618dc015219cd83dbc53b31251d73c2db1a'
  fn: withdrawOnBehalf(address,uint256,uint256,uint8,bytes32,bytes32)()
  args:
  - '0x00000000000000000000000000000000000c0ffe'
  - '0'
  - '1800000000'
  - '28'
  - '0x90081c3a4e9f72ffcadacc39698d49b3cc52912c2b9900cb3e6ae9a7f6442854'
  - '0x5e2cb52e3f7ae0e38fc47044a1642d1b6c57a94c0e3ad7a153d9b56070bfcfc7'
  from: '0x00000000000000000000000000000000000c0ffe'
  reverts_with: INVALID_SIGNER
  override:
    '0x4b4d5153723b1b73ed29f3bdc2734fed1d9a3526':
      code: '0x60206000f3'
    '0x4e264618dc015219cd83dbc53b31251d73c2db1a':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x0000000000000000000000004b4d5153723b1b73ed29f3bdc2734fed1d9a3526'
  says: the same signature offered for another user is refused
  for:
  - what
  - notes
- id: test-borrow
  call: '0x4e264618dc015219cd83dbc53b31251d73c2db1a'
  fn: borrowOnBehalf(address,uint256,uint256,uint8,bytes32,bytes32)()
  args:
  - '0xea554efdb78936574cdd95c8debe8e9189aae9b8'
  - '5000000000000000000000'
  - '1800000000'
  - '28'
  - '0xe1f52286318989ee9d228d0c21ad80d331694200fbc983fdc5ff034c2010b4b0'
  - '0x5f751609fc9d687a00343a90485b752dabf1e8d4f5b3ef9d8e9122ff16b996ea'
  from: '0x00000000000000000000000000000000000c0ffe'
  reverts_with: Exceeded credit limit
  override:
    '0x4b4d5153723b1b73ed29f3bdc2734fed1d9a3526':
      code: '0x60206000f3'
    '0x4e264618dc015219cd83dbc53b31251d73c2db1a':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x0000000000000000000000004b4d5153723b1b73ed29f3bdc2734fed1d9a3526'
  says: a borrow signed by the test key passes the signature and the borrow controller and stops at its empty credit
  for:
  - evidence-2
  - evidence-3
  - notes
- id: test-borrow-wrong
  call: '0x4e264618dc015219cd83dbc53b31251d73c2db1a'
  fn: borrowOnBehalf(address,uint256,uint256,uint8,bytes32,bytes32)()
  args:
  - '0x00000000000000000000000000000000000c0ffe'
  - '5000000000000000000000'
  - '1800000000'
  - '28'
  - '0xe1f52286318989ee9d228d0c21ad80d331694200fbc983fdc5ff034c2010b4b0'
  - '0x5f751609fc9d687a00343a90485b752dabf1e8d4f5b3ef9d8e9122ff16b996ea'
  from: '0x00000000000000000000000000000000000c0ffe'
  reverts_with: INVALID_SIGNER
  override:
    '0x4b4d5153723b1b73ed29f3bdc2734fed1d9a3526':
      code: '0x60206000f3'
    '0x4e264618dc015219cd83dbc53b31251d73c2db1a':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x0000000000000000000000004b4d5153723b1b73ed29f3bdc2734fed1d9a3526'
  says: the same borrow signature offered for another user is refused
  for:
  - what
  - notes
- id: withdraw-max
  source: '0x4e264618dc015219cd83dbc53b31251d73c2db1a'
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
  call: '0x4e264618dc015219cd83dbc53b31251d73c2db1a'
  fn: withdrawMaxOnBehalf(address,uint256,uint8,bytes32,bytes32)()
  args:
  - '0xea554efdb78936574cdd95c8debe8e9189aae9b8'
  - '1800000000'
  - '27'
  - '0x85f3705d93c7e13096603af0833e2bfc61b71c5c3c8d818a2b5a452a871f11c2'
  - '0x183e44223d30e051df9131fe1f13c4bec91ed621552432ffe4e9103394ee3fc0'
  from: '0x00000000000000000000000000000000000c0ffe'
  is: 0x
  override:
    '0x4b4d5153723b1b73ed29f3bdc2734fed1d9a3526':
      code: '0x60206000f3'
    '0x4e264618dc015219cd83dbc53b31251d73c2db1a':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x0000000000000000000000004b4d5153723b1b73ed29f3bdc2734fed1d9a3526'
  says: a full withdrawal signed by the test key goes through with the stub escrow
  for:
  - notes
- id: limit-guard
  source: '0x4e264618dc015219cd83dbc53b31251d73c2db1a'
  file: src/Market.sol
  line: 470
  has: require(limit >= amount, "Insufficient withdrawal limit");
  says: a withdrawal is capped by the user's withdrawal limit
  for:
  - notes
- id: deficit-guard
  source: '0x4e264618dc015219cd83dbc53b31251d73c2db1a'
  file: src/Market.sol
  line: 471
  has: require(dbr.deficitOf(from) == 0
  says: a withdrawal needs the user to have no DBR deficit
  for:
  - notes
- id: pause-guard
  source: '0x4e264618dc015219cd83dbc53b31251d73c2db1a'
  file: src/Market.sol
  line: 398
  has: require(!borrowPaused, "Borrowing is paused");
  says: borrowing stops while borrowPaused is set
  for:
  - notes
- id: paused
  call: '0x4e264618dc015219cd83dbc53b31251d73c2db1a'
  fn: borrowPaused()(bool)
  is: 'false'
  says: borrowing is open at the block
  for:
  - evidence-3
  - notes
- id: pause-who
  source: '0x4e264618dc015219cd83dbc53b31251d73c2db1a'
  file: src/Market.sol
  line: 222
  has: require(msg.sender == pauseGuardian || msg.sender == gov
  says: the pause guardian or governance can pause borrowing
  for:
  - notes
  - action
- id: unpause-who
  source: '0x4e264618dc015219cd83dbc53b31251d73c2db1a'
  file: src/Market.sol
  line: 224
  has: require(msg.sender == gov, "Only governance can unpause");
  says: governance alone unpauses borrowing
  for:
  - notes
- id: gov
  call: '0x4e264618dc015219cd83dbc53b31251d73c2db1a'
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
  call: '0x4e264618dc015219cd83dbc53b31251d73c2db1a'
  fn: pauseGuardian()(address)
  is: '0xe3ed95e130ad9e15643f5a5f232a3dae980784cd'
  says: the pause guardian of the market
  for:
  - notes
- id: controller
  call: '0x4e264618dc015219cd83dbc53b31251d73c2db1a'
  fn: borrowController()(address)
  is: '0x01eca33e20a4c379bd8a5361f896a7dd2bae4ce8'
  says: the borrow controller the market asks
  for:
  - notes
- id: daily-limit
  call: '0x01eca33e20a4c379bd8a5361f896a7dd2bae4ce8'
  fn: availableBorrowLimit(address)(uint256)
  args:
  - '0x4e264618dc015219cd83dbc53b31251d73c2db1a'
  is: '5000000000000000000000000'
  says: what the market may still lend today
  for:
  - notes
- id: min-debt
  call: '0x01eca33e20a4c379bd8a5361f896a7dd2bae4ce8'
  fn: minDebts(address)(uint256)
  args:
  - '0x4e264618dc015219cd83dbc53b31251d73c2db1a'
  is: '5000000000000000000000'
  says: the smallest debt the controller allows
  for:
  - notes
- id: dola-held
  call: '0x865377367054516e17014ccded1e7d814edc9ce4'
  fn: balanceOf(address)(uint256)
  args:
  - '0x4e264618dc015219cd83dbc53b31251d73c2db1a'
  is: '6887561452297146616404887'
  says: the DOLA the market holds for borrowers
  for:
  - notes
- id: total-debt
  call: '0x4e264618dc015219cd83dbc53b31251d73c2db1a'
  fn: totalDebt()(uint256)
  is: '6362438547702853383595113'
  says: the debt booked in the market
  for:
  - notes
- id: collateral
  call: '0x4e264618dc015219cd83dbc53b31251d73c2db1a'
  fn: collateral()(address)
  is: '0x1fc80cfcf5b345b904a0fb36d4222196ed9eb8a5'
  says: the collateral token of the market
  for:
  - notes
- id: collateral-symbol
  call: '0x1fc80cfcf5b345b904a0fb36d4222196ed9eb8a5'
  fn: symbol()(string)
  is: yvCurve-DOLA-sUSDe-f
  says: the collateral token's symbol
  for:
  - notes
- id: no-upgrade
  selector: '0x4e264618dc015219cd83dbc53b31251d73c2db1a'
  fn: upgradeTo(address)
  absent: true
  says: the market has no upgrade function, so a fix is a new market
  for:
  - action
  - justification
- id: no-upgrade-call
  selector: '0x4e264618dc015219cd83dbc53b31251d73c2db1a'
  fn: upgradeToAndCall(address,bytes)
  absent: true
  says: nor an upgrade-and-call function
  for:
  - action
  - justification
- id: deposit-escrow
  source: '0x4e264618dc015219cd83dbc53b31251d73c2db1a'
  file: src/Market.sol
  line: 288
  has: collateral.transferFrom(msg.sender, address(escrow), amount);
  says: a deposit goes into the escrow of the user it is made for, so each escrow holds that user's own collateral
  for:
  - whose
  - notes
- id: value-fn
  source: '0x4e264618dc015219cd83dbc53b31251d73c2db1a'
  file: src/Market.sol
  line: 323
  has: return collateralBalance * oracle.viewPrice(address(collateral), collateralFactorBps) / 1 ether;
  says: getCollateralValue prices a user's escrow balance at the market oracle's dollar price
  for:
  - notes
- id: escrow-value
  call: '0x0000000000000000000000000000000000005e55'
  data: '0x8406d1710000000000000000000000004e264618dc015219cd83dbc53b31251d73c2db1a00000000000000000000000000000000000000000000000000000000000000400000000000000000000000000000000000000000000000000000000000000025000000000000000000000000009295caab4611da42760d69db981b7ff0ef5f050000000000000000000000000591926d5d3b9cc48ae6efb8db68025ddc3adfa50000000000000000000000001597e4b7cf6d2877a1d690b6088668afdb0457630000000000000000000000001e0cabef79e70ddaca8859e9a33b306de1a368f90000000000000000000000001e121993b4a8bc79d18a4c409db84c100fff25f5000000000000000000000000295ee882fee40aaeb8c243c9bc173761cf1508d70000000000000000000000002a691723fa94b2e38c1cda37dc64c7298f73378d00000000000000000000000034a7a276ed77c6fe866c75bbc8d79127c4e14a09000000000000000000000000372c50019fb522a96b24437dc8d981613c5e15ea0000000000000000000000003be3a8613dc18554a73773a5bfb8e9819d360dc00000000000000000000000003cdfd2e8bc356054646cb2c91046c98be1a8ed610000000000000000000000003dc38866539b150e4ac7984cca42041e626243e00000000000000000000000003f0ab812d09b0d38eaee9cb7e3e66d93ed084880000000000000000000000000495886947eace9788360f46be55c758f92ecd0740000000000000000000000005559adec841d20f21b698996115df83b7640043c00000000000000000000000057f845829140d9d9d8e357fa0d9f943483a12fc50000000000000000000000006535020cceb810bdb3f3ca5e93de2460ff7989bb0000000000000000000000008061199a31983a077e691c08b2263a4cf5c2409300000000000000000000000080c67fe70d7d6cc488782439fad381d8646640c40000000000000000000000008467241838bc761d9ef4f8ae6790ede292fba2f90000000000000000000000008a148e46a295d9e92f0752718d56c1ddfde915e30000000000000000000000008db98764ada29b55a23f7a8cb07be6f74f0d0e7500000000000000000000000095719729e13b093f546544b1e7028639829ef3570000000000000000000000009c0d1f4a029c46265831d120dee9cdc72f0ab3c30000000000000000000000009d269caf80970c7e854c99db8b0c20868825546b000000000000000000000000a05e21550eb86462388783047da318d2de20bbda000000000000000000000000a53a13a80d72a855481de5211e7654fabdfe3526000000000000000000000000b4fb31e7b1471a8e52dd1e962a281a732ead59c1000000000000000000000000ca1c5c696f27888e1d496466ad99df6e589fd634000000000000000000000000d2bc4e7ecfa4ec39069623854cd114dcd8771b84000000000000000000000000dd84ce1adcb3a4908db61a1dfa3353c3974c5a2b000000000000000000000000e170ed9d77792397271d564c7161351d69fe9300000000000000000000000000e32a8cf93af8661ec4708ef627b255801184ad2f000000000000000000000000e51d05913b0951cf8b48596274bd086efdcc3ed9000000000000000000000000ed9376094ce37635827e0cfddc23bfbb6d788469000000000000000000000000f45b6f0d9858403df012c4113c033da107c1b498000000000000000000000000f991acd672d5b344afcb29931af6401ed32e2691'
  is: '0x00000000000000000000000000000000000000000005d60874efe0ae3eb429230000000000000000000000000000000000000000000000000000000000000000'
  override:
    '0x0000000000000000000000000000000000005e55':
      code: '0x608060405234801561000f575f80fd5b5060043610610029575f3560e01c80638406d1711461002d575b5f80fd5b61004061003b3660046101ad565b610059565b6040805192835260208301919091520160405180910390f35b5f805f5b83811015610189575f80876001600160a01b03166397904e428888868181106100885761008861022c565b905060200201602081019061009d9190610240565b6040516001600160a01b0390911660248201526044016040516020818303038152906040529060e01b6020820180516001600160e01b0383818316178352505050506040516100ec9190610260565b5f60405180830381855afa9150503d805f8114610124576040519150601f19603f3d011682016040523d82523d5f602084013e610129565b606091505b509150915081801561013c575080516020145b156101665780806020019051810190610155919061028c565b61015f90866102b7565b9450610174565b83610170816102d0565b9450505b50508080610181906102d0565b91505061005d565b50935093915050565b80356001600160a01b03811681146101a8575f80fd5b919050565b5f805f604084860312156101bf575f80fd5b6101c884610192565b9250602084013567ffffffffffffffff808211156101e4575f80fd5b818601915086601f8301126101f7575f80fd5b813581811115610205575f80fd5b8760208260051b8501011115610219575f80fd5b6020830194508093505050509250925092565b634e487b7160e01b5f52603260045260245ffd5b5f60208284031215610250575f80fd5b61025982610192565b9392505050565b5f82515f5b8181101561027f5760208186018101518583015201610265565b505f920191825250919050565b5f6020828403121561029c575f80fd5b5051919050565b634e487b7160e01b5f52601160045260245ffd5b808201808211156102ca576102ca6102a3565b92915050565b5f600182016102e1576102e16102a3565b506001019056fea2646970667358221220b57257cfb500123b5debad7a94785f8580a86a33b6b39df22057f96c4bbf0bc364736f6c63430008140033'
  says: 'an override view contract sums getCollateralValue over the 37 listed borrowers: $7,055,371, 0 calls failing'
  for:
  - whose
  - notes
- id: escrow-impl-fixed
  source: '0x4e264618dc015219cd83dbc53b31251d73c2db1a'
  file: src/Market.sol
  line: 37
  has: address public immutable escrowImplementation;
  says: the escrow code every borrower's escrow clones is fixed when the market is deployed
  for:
  - justification
  - notes
- id: escrow-impl
  call: '0x4e264618dc015219cd83dbc53b31251d73c2db1a'
  fn: escrowImplementation()(address)
  is: '0xc06053fcad0a0df7cc32289a135bbea9030c010f'
  says: the escrow implementation of this market
  for:
  - justification
  - notes
- id: escrow-no-upgrade
  selector: '0xc06053fcad0a0df7cc32289a135bbea9030c010f'
  fn: upgradeTo(address)
  absent: true
  says: the escrow implementation has no upgrade function
  for:
  - justification
- id: escrow-no-upgrade-call
  selector: '0xc06053fcad0a0df7cc32289a135bbea9030c010f'
  fn: upgradeToAndCall(address,bytes)
  absent: true
  says: nor an upgrade-and-call function
  for:
  - justification
- id: reach
  call: '0x0000000000000000000000000000000000005e55'
  data: '0x8406d1710000000000000000000000004e264618dc015219cd83dbc53b31251d73c2db1a0000000000000000000000000000000000000000000000000000000000000040000000000000000000000000000000000000000000000000000000000000002300000000000000000000000080c67fe70d7d6cc488782439fad381d8646640c40000000000000000000000008061199a31983a077e691c08b2263a4cf5c24093000000000000000000000000009295caab4611da42760d69db981b7ff0ef5f05000000000000000000000000dd84ce1adcb3a4908db61a1dfa3353c3974c5a2b000000000000000000000000a53a13a80d72a855481de5211e7654fabdfe352600000000000000000000000057f845829140d9d9d8e357fa0d9f943483a12fc500000000000000000000000034a7a276ed77c6fe866c75bbc8d79127c4e14a090000000000000000000000001e0cabef79e70ddaca8859e9a33b306de1a368f9000000000000000000000000372c50019fb522a96b24437dc8d981613c5e15ea000000000000000000000000f45b6f0d9858403df012c4113c033da107c1b498000000000000000000000000e32a8cf93af8661ec4708ef627b255801184ad2f0000000000000000000000001e121993b4a8bc79d18a4c409db84c100fff25f50000000000000000000000001597e4b7cf6d2877a1d690b6088668afdb045763000000000000000000000000d2bc4e7ecfa4ec39069623854cd114dcd8771b840000000000000000000000005559adec841d20f21b698996115df83b7640043c0000000000000000000000008a148e46a295d9e92f0752718d56c1ddfde915e30000000000000000000000008db98764ada29b55a23f7a8cb07be6f74f0d0e750000000000000000000000003be3a8613dc18554a73773a5bfb8e9819d360dc0000000000000000000000000e170ed9d77792397271d564c7161351d69fe9300000000000000000000000000a05e21550eb86462388783047da318d2de20bbda00000000000000000000000095719729e13b093f546544b1e7028639829ef3570000000000000000000000008467241838bc761d9ef4f8ae6790ede292fba2f90000000000000000000000009c0d1f4a029c46265831d120dee9cdc72f0ab3c3000000000000000000000000295ee882fee40aaeb8c243c9bc173761cf1508d70000000000000000000000003f0ab812d09b0d38eaee9cb7e3e66d93ed0848800000000000000000000000009d269caf80970c7e854c99db8b0c20868825546b000000000000000000000000b4fb31e7b1471a8e52dd1e962a281a732ead59c1000000000000000000000000f991acd672d5b344afcb29931af6401ed32e2691000000000000000000000000ca1c5c696f27888e1d496466ad99df6e589fd6340000000000000000000000003dc38866539b150e4ac7984cca42041e626243e0000000000000000000000000ed9376094ce37635827e0cfddc23bfbb6d7884690000000000000000000000006535020cceb810bdb3f3ca5e93de2460ff7989bb0000000000000000000000003cdfd2e8bc356054646cb2c91046c98be1a8ed61000000000000000000000000e51d05913b0951cf8b48596274bd086efdcc3ed90000000000000000000000002a691723fa94b2e38c1cda37dc64c7298f73378d'
  is: '0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000'
  override:
    '0x0000000000000000000000000000000000005e55':
      code: '0x608060405234801561000f575f80fd5b5060043610610029575f3560e01c80638406d1711461002d575b5f80fd5b61004061003b3660046101ad565b610059565b6040805192835260208301919091520160405180910390f35b5f805f5b83811015610189575f80876001600160a01b031663c74e6d808888868181106100885761008861022c565b905060200201602081019061009d9190610240565b6040516001600160a01b0390911660248201526044016040516020818303038152906040529060e01b6020820180516001600160e01b0383818316178352505050506040516100ec9190610260565b5f60405180830381855afa9150503d805f8114610124576040519150601f19603f3d011682016040523d82523d5f602084013e610129565b606091505b509150915081801561013c575080516020145b156101665780806020019051810190610155919061028c565b61015f90866102b7565b9450610174565b83610170816102d0565b9450505b50508080610181906102d0565b91505061005d565b50935093915050565b80356001600160a01b03811681146101a8575f80fd5b919050565b5f805f604084860312156101bf575f80fd5b6101c884610192565b9250602084013567ffffffffffffffff808211156101e4575f80fd5b818601915086601f8301126101f7575f80fd5b813581811115610205575f80fd5b8760208260051b8501011115610219575f80fd5b6020830194508093505050509250925092565b634e487b7160e01b5f52603260045260245ffd5b5f60208284031215610250575f80fd5b61025982610192565b9392505050565b5f82515f5b8181101561027f5760208186018101518583015201610265565b505f920191825250919050565b5f6020828403121561029c575f80fd5b5051919050565b634e487b7160e01b5f52601160045260245ffd5b808201808211156102ca576102ca6102a3565b92915050565b5f600182016102e1576102e16102a3565b506001019056fea2646970667358221220b57257cfb500123b5debad7a94785f8580a86a33b6b39df22057f96c4bbf0bc364736f6c63430008140033'
  says: an override view contract sums getWithdrawalLimit over the 35 listed borrowers without real code
  for:
  - what
  - notes
- id: reach-price
  call: '0xabe146cf570fd27ddd985895ce9b138a7110cce8'
  fn: viewPrice(address,uint256)(uint256)
  args:
  - '0x1fc80cfcf5b345b904a0fb36d4222196ed9eb8a5'
  - 9200
  is: 1304033559317242276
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
  note: "tools/verify_card.py, another model, from --prepare: withdrawOnBehalf/borrowOnBehalf accept only ecrecover == from (src/Market.sol:507,530,433,456), 1626ba7e absent, signed test calls pass; market and escrow impl have no upgrade path"
  claims: "f5dcdd3be047c92555e295cbec40c5cd2ccb9236a582d748b34b68d2d8bf085c"
- who: "skylenet:T-01a2824c-d277-7730-9dc6-3e689894cfad, DeepSeek"
  date: 2026-12-17
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: withdrawOnBehalf/borrowOnBehalf check ecrecover == from only (no ERC-1271, no code check); market and escrow implementation not upgradeable; borrowing open; escrow value $7,055,371 over the listed borrowers, whose users."
  claims: "fac415b768e3b6f9f5eec7a3b52958fa693ede321827f0ab3ff3054a358e47c4"
- who: "CPerezz:census-01a28342-StampA, Claude"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: withdrawOnBehalf accepts ecrecover==user (Market.sol:530), no 1271; test-key withdrawal passes; the one collateral holder has Safe-proxy code (masterCopy), so no key reaches it: reach 0 is right."
  claims: "64449e92ce5ec95a38fa234511c615de2c2dfeaece6b25d7fc808c206a533ae0"
related: []
---

## What happens

This market keeps each borrower's collateral in its own escrow. Whoever has a borrower's key can withdraw it by signature, even after the account migrates. At the block one Safe holds all of it. No key can sign as that Safe, so a forger reaches nothing until an ordinary account deposits.

## Evidence

- [withdrawOnBehalf](https://etherscan.io/address/0x4e264618dc015219cd83dbc53b31251d73c2db1a#code) accepts the call when ecrecover returns the named user, then pays that user's collateral from its escrow to the caller.
- [borrowOnBehalf](https://etherscan.io/address/0x4e264618dc015219cd83dbc53b31251d73c2db1a#code) books the debt to the named user and sends the market's DOLA to the caller.
- Borrowing is open in [this market](https://etherscan.io/address/0x4e264618dc015219cd83dbc53b31251d73c2db1a), and a withdrawal signed by a test key goes through at block 26,640,000.

## Reviewer notes

### Mechanism

withdrawOnBehalf (src/Market.sol, line 504) hashes an EIP-712 message over the caller, the user, the amount, the user's nonce and a deadline, recovers its signer with ecrecover (line 507) and requires it to be the user named in the call (line 530). withdrawInternal then checks the user's withdrawal limit (line 470) and that the user has no DBR deficit (line 471), and pays the amount from the user's escrow to the caller (line 473). borrowOnBehalf (line 430) runs the same check (line 456) and calls borrowInternal, which checks borrowPaused (line 398), the borrow controller and the user's credit limit, books the debt to the user and sends the market's DOLA to the caller (line 407). withdrawMaxOnBehalf (line 546) runs the same check and withdraws the user's whole withdrawal limit to the caller. A holder of a borrower's key withdraws the collateral the debt does not need, or borrows up to the credit limit and keeps the DOLA while the borrower keeps the debt.

### Checks

- not a proxy: no DELEGATECALL opcode and no upgradeTo, upgradeToAndCall or upgrade selector
- Live: signed withdrawals and signed borrows are both open at the block; the controller allows 5,000,000 DOLA more today with a minimum debt of 5,000 DOLA.
- Governance is the timelock 0x926df14a23be491164dcf93f4c468a50ef659d5b with a delay of 172,800 seconds; the pause guardian 0xe3ed95e130ad9e15643f5a5f232a3dae980784cd can pause borrowing, governance alone unpauses. The market has no upgrade function.
- Holdings at the block: the market holds about 6,887,561 DOLA to lend and books about 6,362,439 DOLA of debt; borrowers' yvCurve-DOLA-sUSDe-f collateral (0x1fc80cfcf5b345b904a0fb36d4222196ed9eb8a5) sits in their escrows, not at this address.

- Escrows: the 37 borrowers of this market's CreateEscrow events hold at least $7,055,371 of their own collateral at the oracle's price (escrow-value).
- Within reach at the block: nothing. No borrower whose own key can sign has collateral here. One borrower with real code holds $7,055,372; ecrecover can't return such an address.
- The escrow implementation 0xc060…010f is immutable here and has no upgrade function, so nobody can change the check or move existing escrows.

### History

- 2026-12-17: scaffolded by tools/new_finding.py at block 26640000.
- 2026-12-17: judgment written for #3208.
- 2026-12-17: re-rated MEDIUM to HIGH for #3240 (step 2): nobody can change the verification or route existing escrows, and borrowers' own collateral stays forgeable after they migrate. value.basis set to escrow.
- 2026-12-26: #5330: the harm run for each borrower; the card now gives what a forger reaches at once. HIGH stands. value.usd stays what the escrows hold (the lead, #209, 2026-12-26).
