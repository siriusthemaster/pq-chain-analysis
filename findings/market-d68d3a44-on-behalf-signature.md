---
id: market-d68d3a44-on-behalf-signature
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
  address: '0xd68d3a44d46dd50bfeba8cca544717b76e7c4b29'
  name: Market
  project: null
  label: null
  code: verified
  code_url: https://etherscan.io/address/0xd68d3a44d46dd50bfeba8cca544717b76e7c4b29#code
  proxy_of: null
  copies: 1
  family: null
  upgradeable: 'no'
  admin: null
value:
  usd: 3770849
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
  code: '0xd68d3a44d46dd50bfeba8cca544717b76e7c4b29'
  is: contract
  bytes: 15387
  says: the market is a contract of 15,387 bytes at the block
  for:
  - notes
- id: withdraw-fn
  source: '0xd68d3a44d46dd50bfeba8cca544717b76e7c4b29'
  file: src/Market.sol
  line: 504
  has: function withdrawOnBehalf(address from, uint amount, uint deadline, uint8 v, bytes32 r, bytes32 s) public
    {
  says: withdrawOnBehalf takes a user, an amount and an ECDSA signature
  for:
  - what
  - evidence-1
- id: withdraw-recover
  source: '0xd68d3a44d46dd50bfeba8cca544717b76e7c4b29'
  file: src/Market.sol
  line: 507
  has: address recoveredAddress = ecrecover(
  says: withdrawOnBehalf recovers the signer with ecrecover
  for:
  - what
  - evidence-1
  - justification
- id: withdraw-from
  source: '0xd68d3a44d46dd50bfeba8cca544717b76e7c4b29'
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
  source: '0xd68d3a44d46dd50bfeba8cca544717b76e7c4b29'
  file: src/Market.sol
  line: 473
  has: escrow.pay(to, amount);
  says: withdrawInternal pays from the user's escrow to the given recipient
  for:
  - what
  - evidence-1
- id: borrow-fn
  source: '0xd68d3a44d46dd50bfeba8cca544717b76e7c4b29'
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
  source: '0xd68d3a44d46dd50bfeba8cca544717b76e7c4b29'
  file: src/Market.sol
  line: 433
  has: address recoveredAddress = ecrecover(
  says: borrowOnBehalf recovers the signer with ecrecover
  for:
  - what
  - evidence-2
- id: dola-to-caller
  source: '0xd68d3a44d46dd50bfeba8cca544717b76e7c4b29'
  file: src/Market.sol
  line: 407
  has: dola.transfer(to, amount);
  says: borrowInternal sends the market's DOLA to the recipient
  for:
  - what
  - evidence-2
- id: no-1271
  bytecode: '0xd68d3a44d46dd50bfeba8cca544717b76e7c4b29'
  has: 1626ba7e
  absent: true
  says: the code holds no ERC-1271 isValidSignature selector
  for:
  - what
  - justification
- id: test-withdraw
  call: '0xd68d3a44d46dd50bfeba8cca544717b76e7c4b29'
  fn: withdrawOnBehalf(address,uint256,uint256,uint8,bytes32,bytes32)()
  args:
  - '0xea554efdb78936574cdd95c8debe8e9189aae9b8'
  - '0'
  - '1800000000'
  - '28'
  - '0x866b9bf0daa70aab5765f7a2fc3068a2c9d68c340c1ccf1cd81942cfd1cb7ce0'
  - '0x3a92c3c71ce7ea7a2d62fbe523bdfd5e3db5ee4dce16616822565e14d74e4898'
  from: '0x00000000000000000000000000000000000c0ffe'
  is: 0x
  override:
    '0xb75d0a3afbabe1921564d28f38b3d434f91b249b':
      code: '0x60206000f3'
    '0xd68d3a44d46dd50bfeba8cca544717b76e7c4b29':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x000000000000000000000000b75d0a3afbabe1921564d28f38b3d434f91b249b'
  says: a withdrawal signed by a test key for its own address goes through, with a stub escrow for that address
  for:
  - what
  - evidence-3
  - notes
- id: test-withdraw-wrong
  call: '0xd68d3a44d46dd50bfeba8cca544717b76e7c4b29'
  fn: withdrawOnBehalf(address,uint256,uint256,uint8,bytes32,bytes32)()
  args:
  - '0x00000000000000000000000000000000000c0ffe'
  - '0'
  - '1800000000'
  - '28'
  - '0x866b9bf0daa70aab5765f7a2fc3068a2c9d68c340c1ccf1cd81942cfd1cb7ce0'
  - '0x3a92c3c71ce7ea7a2d62fbe523bdfd5e3db5ee4dce16616822565e14d74e4898'
  from: '0x00000000000000000000000000000000000c0ffe'
  reverts_with: INVALID_SIGNER
  override:
    '0xb75d0a3afbabe1921564d28f38b3d434f91b249b':
      code: '0x60206000f3'
    '0xd68d3a44d46dd50bfeba8cca544717b76e7c4b29':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x000000000000000000000000b75d0a3afbabe1921564d28f38b3d434f91b249b'
  says: the same signature offered for another user is refused
  for:
  - what
  - notes
- id: test-borrow
  call: '0xd68d3a44d46dd50bfeba8cca544717b76e7c4b29'
  fn: borrowOnBehalf(address,uint256,uint256,uint8,bytes32,bytes32)()
  args:
  - '0xea554efdb78936574cdd95c8debe8e9189aae9b8'
  - '3000000000000000000000'
  - '1800000000'
  - '28'
  - '0xc1447dcdac6ee468712a5527d88b4954e917ab78971bb24bfad0ea42fd5310e8'
  - '0x0096a62fd427cbc8765c9d72d7eebf3c1cfa12b694c88035d01a0a8818128f80'
  from: '0x00000000000000000000000000000000000c0ffe'
  reverts_with: Exceeded credit limit
  override:
    '0xb75d0a3afbabe1921564d28f38b3d434f91b249b':
      code: '0x60206000f3'
    '0xd68d3a44d46dd50bfeba8cca544717b76e7c4b29':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x000000000000000000000000b75d0a3afbabe1921564d28f38b3d434f91b249b'
  says: a borrow signed by the test key passes the signature and the borrow controller and stops at its empty credit
  for:
  - evidence-2
  - evidence-3
  - notes
- id: test-borrow-wrong
  call: '0xd68d3a44d46dd50bfeba8cca544717b76e7c4b29'
  fn: borrowOnBehalf(address,uint256,uint256,uint8,bytes32,bytes32)()
  args:
  - '0x00000000000000000000000000000000000c0ffe'
  - '3000000000000000000000'
  - '1800000000'
  - '28'
  - '0xc1447dcdac6ee468712a5527d88b4954e917ab78971bb24bfad0ea42fd5310e8'
  - '0x0096a62fd427cbc8765c9d72d7eebf3c1cfa12b694c88035d01a0a8818128f80'
  from: '0x00000000000000000000000000000000000c0ffe'
  reverts_with: INVALID_SIGNER
  override:
    '0xb75d0a3afbabe1921564d28f38b3d434f91b249b':
      code: '0x60206000f3'
    '0xd68d3a44d46dd50bfeba8cca544717b76e7c4b29':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x000000000000000000000000b75d0a3afbabe1921564d28f38b3d434f91b249b'
  says: the same borrow signature offered for another user is refused
  for:
  - what
  - notes
- id: withdraw-max
  source: '0xd68d3a44d46dd50bfeba8cca544717b76e7c4b29'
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
  call: '0xd68d3a44d46dd50bfeba8cca544717b76e7c4b29'
  fn: withdrawMaxOnBehalf(address,uint256,uint8,bytes32,bytes32)()
  args:
  - '0xea554efdb78936574cdd95c8debe8e9189aae9b8'
  - '1800000000'
  - '28'
  - '0x7f649912fda3bf57cd5cd2a05cdc5ea2b6139193cd113441650319472f1c9ecd'
  - '0x6def063131917335e136784ec441af2348b6cffdecbc48223e4763bc15e883d2'
  from: '0x00000000000000000000000000000000000c0ffe'
  is: 0x
  override:
    '0xb75d0a3afbabe1921564d28f38b3d434f91b249b':
      code: '0x60206000f3'
    '0xd68d3a44d46dd50bfeba8cca544717b76e7c4b29':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x000000000000000000000000b75d0a3afbabe1921564d28f38b3d434f91b249b'
  says: a full withdrawal signed by the test key goes through with the stub escrow
  for:
  - notes
- id: limit-guard
  source: '0xd68d3a44d46dd50bfeba8cca544717b76e7c4b29'
  file: src/Market.sol
  line: 470
  has: require(limit >= amount, "Insufficient withdrawal limit");
  says: a withdrawal is capped by the user's withdrawal limit
  for:
  - notes
- id: deficit-guard
  source: '0xd68d3a44d46dd50bfeba8cca544717b76e7c4b29'
  file: src/Market.sol
  line: 471
  has: require(dbr.deficitOf(from) == 0
  says: a withdrawal needs the user to have no DBR deficit
  for:
  - notes
- id: pause-guard
  source: '0xd68d3a44d46dd50bfeba8cca544717b76e7c4b29'
  file: src/Market.sol
  line: 398
  has: require(!borrowPaused, "Borrowing is paused");
  says: borrowing stops while borrowPaused is set
  for:
  - notes
- id: paused
  call: '0xd68d3a44d46dd50bfeba8cca544717b76e7c4b29'
  fn: borrowPaused()(bool)
  is: 'false'
  says: borrowing is open at the block
  for:
  - evidence-3
  - notes
- id: pause-who
  source: '0xd68d3a44d46dd50bfeba8cca544717b76e7c4b29'
  file: src/Market.sol
  line: 222
  has: require(msg.sender == pauseGuardian || msg.sender == gov
  says: the pause guardian or governance can pause borrowing
  for:
  - notes
  - action
- id: unpause-who
  source: '0xd68d3a44d46dd50bfeba8cca544717b76e7c4b29'
  file: src/Market.sol
  line: 224
  has: require(msg.sender == gov, "Only governance can unpause");
  says: governance alone unpauses borrowing
  for:
  - notes
- id: gov
  call: '0xd68d3a44d46dd50bfeba8cca544717b76e7c4b29'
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
  call: '0xd68d3a44d46dd50bfeba8cca544717b76e7c4b29'
  fn: pauseGuardian()(address)
  is: '0xe3ed95e130ad9e15643f5a5f232a3dae980784cd'
  says: the pause guardian of the market
  for:
  - notes
- id: controller
  call: '0xd68d3a44d46dd50bfeba8cca544717b76e7c4b29'
  fn: borrowController()(address)
  is: '0x01eca33e20a4c379bd8a5361f896a7dd2bae4ce8'
  says: the borrow controller the market asks
  for:
  - notes
- id: daily-limit
  call: '0x01eca33e20a4c379bd8a5361f896a7dd2bae4ce8'
  fn: availableBorrowLimit(address)(uint256)
  args:
  - '0xd68d3a44d46dd50bfeba8cca544717b76e7c4b29'
  is: '2000000000000000000000000'
  says: what the market may still lend today
  for:
  - notes
- id: min-debt
  call: '0x01eca33e20a4c379bd8a5361f896a7dd2bae4ce8'
  fn: minDebts(address)(uint256)
  args:
  - '0xd68d3a44d46dd50bfeba8cca544717b76e7c4b29'
  is: '3000000000000000000000'
  says: the smallest debt the controller allows
  for:
  - notes
- id: dola-held
  call: '0x865377367054516e17014ccded1e7d814edc9ce4'
  fn: balanceOf(address)(uint256)
  args:
  - '0xd68d3a44d46dd50bfeba8cca544717b76e7c4b29'
  is: '7467922147474544084112445'
  says: the DOLA the market holds for borrowers
  for:
  - notes
- id: total-debt
  call: '0xd68d3a44d46dd50bfeba8cca544717b76e7c4b29'
  fn: totalDebt()(uint256)
  is: '3322077852525455915887555'
  says: the debt booked in the market
  for:
  - notes
- id: collateral
  call: '0xd68d3a44d46dd50bfeba8cca544717b76e7c4b29'
  fn: collateral()(address)
  is: '0x8b83c4aa949254895507d09365229bc3a8c7f710'
  says: the collateral token of the market
  for:
  - notes
- id: collateral-symbol
  call: '0x8b83c4aa949254895507d09365229bc3a8c7f710'
  fn: symbol()(string)
  is: DOLA-sUSDS
  says: the collateral token's symbol
  for:
  - notes
- id: no-upgrade
  selector: '0xd68d3a44d46dd50bfeba8cca544717b76e7c4b29'
  fn: upgradeTo(address)
  absent: true
  says: the market has no upgrade function, so a fix is a new market
  for:
  - action
  - justification
- id: no-upgrade-call
  selector: '0xd68d3a44d46dd50bfeba8cca544717b76e7c4b29'
  fn: upgradeToAndCall(address,bytes)
  absent: true
  says: nor an upgrade-and-call function
  for:
  - action
  - justification
- id: deposit-escrow
  source: '0xd68d3a44d46dd50bfeba8cca544717b76e7c4b29'
  file: src/Market.sol
  line: 288
  has: collateral.transferFrom(msg.sender, address(escrow), amount);
  says: a deposit goes into the escrow of the user it is made for, so each escrow holds that user's own collateral
  for:
  - whose
  - notes
- id: value-fn
  source: '0xd68d3a44d46dd50bfeba8cca544717b76e7c4b29'
  file: src/Market.sol
  line: 323
  has: return collateralBalance * oracle.viewPrice(address(collateral), collateralFactorBps) / 1 ether;
  says: getCollateralValue prices a user's escrow balance at the market oracle's dollar price
  for:
  - notes
- id: escrow-value
  call: '0x0000000000000000000000000000000000005e55'
  data: '0x8406d171000000000000000000000000d68d3a44d46dd50bfeba8cca544717b76e7c4b2900000000000000000000000000000000000000000000000000000000000000400000000000000000000000000000000000000000000000000000000000000018000000000000000000000000009295caab4611da42760d69db981b7ff0ef5f050000000000000000000000000591926d5d3b9cc48ae6efb8db68025ddc3adfa50000000000000000000000001597e4b7cf6d2877a1d690b6088668afdb0457630000000000000000000000001e0cabef79e70ddaca8859e9a33b306de1a368f9000000000000000000000000337866b3487919c9c436a9c6f67a4abf2dc907560000000000000000000000005559adec841d20f21b698996115df83b7640043c0000000000000000000000005baac7ccda079839c9524b90df81720834fc039f0000000000000000000000005c0642fe68fc72cf03f676b28faf5cf97cc0b2650000000000000000000000005eeed4e355efa76d706e8790e3fe5a637cbe511c000000000000000000000000617eb09d7869de4ea8a9768c5c657ff7c2d80f97000000000000000000000000736dde3e0f5c588ddc53ad7f0f65667c0cca280100000000000000000000000094fd7841c64b1c80aaeb46e20fdf538e24fd8c3e0000000000000000000000009d269caf80970c7e854c99db8b0c20868825546b000000000000000000000000a05e21550eb86462388783047da318d2de20bbda000000000000000000000000a53a13a80d72a855481de5211e7654fabdfe3526000000000000000000000000af9b98d2acde5f13eaeaeb0101273cdfa86dcc95000000000000000000000000b2043c543bb60fb7aa7265cdca359a35c4bc09fa000000000000000000000000c631fb8592415571022c0d66fbfdbae285e52813000000000000000000000000ca686974913389d42f3c5f61010503daccdb487a000000000000000000000000d2bc4e7ecfa4ec39069623854cd114dcd8771b84000000000000000000000000d74ba3faefbfcd51b2bef30fcac0898837bb3332000000000000000000000000d77fd38ecb4e231a4d7259efc7285ea6799ba597000000000000000000000000e170ed9d77792397271d564c7161351d69fe9300000000000000000000000000e1abbcb7776199fdda8c2c47d9cc3eb80917daf1'
  is: '0x000000000000000000000000000000000000000000031e82299a5902c65a89030000000000000000000000000000000000000000000000000000000000000000'
  override:
    '0x0000000000000000000000000000000000005e55':
      code: '0x608060405234801561000f575f80fd5b5060043610610029575f3560e01c80638406d1711461002d575b5f80fd5b61004061003b3660046101ad565b610059565b6040805192835260208301919091520160405180910390f35b5f805f5b83811015610189575f80876001600160a01b03166397904e428888868181106100885761008861022c565b905060200201602081019061009d9190610240565b6040516001600160a01b0390911660248201526044016040516020818303038152906040529060e01b6020820180516001600160e01b0383818316178352505050506040516100ec9190610260565b5f60405180830381855afa9150503d805f8114610124576040519150601f19603f3d011682016040523d82523d5f602084013e610129565b606091505b509150915081801561013c575080516020145b156101665780806020019051810190610155919061028c565b61015f90866102b7565b9450610174565b83610170816102d0565b9450505b50508080610181906102d0565b91505061005d565b50935093915050565b80356001600160a01b03811681146101a8575f80fd5b919050565b5f805f604084860312156101bf575f80fd5b6101c884610192565b9250602084013567ffffffffffffffff808211156101e4575f80fd5b818601915086601f8301126101f7575f80fd5b813581811115610205575f80fd5b8760208260051b8501011115610219575f80fd5b6020830194508093505050509250925092565b634e487b7160e01b5f52603260045260245ffd5b5f60208284031215610250575f80fd5b61025982610192565b9392505050565b5f82515f5b8181101561027f5760208186018101518583015201610265565b505f920191825250919050565b5f6020828403121561029c575f80fd5b5051919050565b634e487b7160e01b5f52601160045260245ffd5b808201808211156102ca576102ca6102a3565b92915050565b5f600182016102e1576102e16102a3565b506001019056fea2646970667358221220b57257cfb500123b5debad7a94785f8580a86a33b6b39df22057f96c4bbf0bc364736f6c63430008140033'
  says: 'an override view contract sums getCollateralValue over the 24 listed borrowers: $3,770,849, 0 calls failing'
  for:
  - whose
  - notes
- id: escrow-impl-fixed
  source: '0xd68d3a44d46dd50bfeba8cca544717b76e7c4b29'
  file: src/Market.sol
  line: 37
  has: address public immutable escrowImplementation;
  says: the escrow code every borrower's escrow clones is fixed when the market is deployed
  for:
  - justification
  - notes
- id: escrow-impl
  call: '0xd68d3a44d46dd50bfeba8cca544717b76e7c4b29'
  fn: escrowImplementation()(address)
  is: '0x44e2a62695d525caada1378405e4d565d8741df0'
  says: the escrow implementation of this market
  for:
  - justification
  - notes
- id: escrow-no-upgrade
  selector: '0x44e2a62695d525caada1378405e4d565d8741df0'
  fn: upgradeTo(address)
  absent: true
  says: the escrow implementation has no upgrade function
  for:
  - justification
- id: escrow-no-upgrade-call
  selector: '0x44e2a62695d525caada1378405e4d565d8741df0'
  fn: upgradeToAndCall(address,bytes)
  absent: true
  says: nor an upgrade-and-call function
  for:
  - justification
- id: reach
  call: '0x0000000000000000000000000000000000005e55'
  data: '0x8406d171000000000000000000000000d68d3a44d46dd50bfeba8cca544717b76e7c4b29000000000000000000000000000000000000000000000000000000000000004000000000000000000000000000000000000000000000000000000000000000170000000000000000000000001e0cabef79e70ddaca8859e9a33b306de1a368f9000000000000000000000000736dde3e0f5c588ddc53ad7f0f65667c0cca2801000000000000000000000000e1abbcb7776199fdda8c2c47d9cc3eb80917daf1000000000000000000000000617eb09d7869de4ea8a9768c5c657ff7c2d80f97000000000000000000000000d77fd38ecb4e231a4d7259efc7285ea6799ba597000000000000000000000000ca686974913389d42f3c5f61010503daccdb487a000000000000000000000000a53a13a80d72a855481de5211e7654fabdfe35260000000000000000000000001597e4b7cf6d2877a1d690b6088668afdb045763000000000000000000000000d2bc4e7ecfa4ec39069623854cd114dcd8771b840000000000000000000000005559adec841d20f21b698996115df83b7640043c0000000000000000000000005baac7ccda079839c9524b90df81720834fc039f000000000000000000000000009295caab4611da42760d69db981b7ff0ef5f0500000000000000000000000094fd7841c64b1c80aaeb46e20fdf538e24fd8c3e000000000000000000000000a05e21550eb86462388783047da318d2de20bbda000000000000000000000000e170ed9d77792397271d564c7161351d69fe9300000000000000000000000000c631fb8592415571022c0d66fbfdbae285e52813000000000000000000000000337866b3487919c9c436a9c6f67a4abf2dc907560000000000000000000000009d269caf80970c7e854c99db8b0c20868825546b000000000000000000000000d74ba3faefbfcd51b2bef30fcac0898837bb33320000000000000000000000005eeed4e355efa76d706e8790e3fe5a637cbe511c000000000000000000000000b2043c543bb60fb7aa7265cdca359a35c4bc09fa0000000000000000000000005c0642fe68fc72cf03f676b28faf5cf97cc0b265000000000000000000000000af9b98d2acde5f13eaeaeb0101273cdfa86dcc95'
  is: '0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000'
  override:
    '0x0000000000000000000000000000000000005e55':
      code: '0x608060405234801561000f575f80fd5b5060043610610029575f3560e01c80638406d1711461002d575b5f80fd5b61004061003b3660046101ad565b610059565b6040805192835260208301919091520160405180910390f35b5f805f5b83811015610189575f80876001600160a01b031663c74e6d808888868181106100885761008861022c565b905060200201602081019061009d9190610240565b6040516001600160a01b0390911660248201526044016040516020818303038152906040529060e01b6020820180516001600160e01b0383818316178352505050506040516100ec9190610260565b5f60405180830381855afa9150503d805f8114610124576040519150601f19603f3d011682016040523d82523d5f602084013e610129565b606091505b509150915081801561013c575080516020145b156101665780806020019051810190610155919061028c565b61015f90866102b7565b9450610174565b83610170816102d0565b9450505b50508080610181906102d0565b91505061005d565b50935093915050565b80356001600160a01b03811681146101a8575f80fd5b919050565b5f805f604084860312156101bf575f80fd5b6101c884610192565b9250602084013567ffffffffffffffff808211156101e4575f80fd5b818601915086601f8301126101f7575f80fd5b813581811115610205575f80fd5b8760208260051b8501011115610219575f80fd5b6020830194508093505050509250925092565b634e487b7160e01b5f52603260045260245ffd5b5f60208284031215610250575f80fd5b61025982610192565b9392505050565b5f82515f5b8181101561027f5760208186018101518583015201610265565b505f920191825250919050565b5f6020828403121561029c575f80fd5b5051919050565b634e487b7160e01b5f52601160045260245ffd5b808201808211156102ca576102ca6102a3565b92915050565b5f600182016102e1576102e16102a3565b506001019056fea2646970667358221220b57257cfb500123b5debad7a94785f8580a86a33b6b39df22057f96c4bbf0bc364736f6c63430008140033'
  says: an override view contract sums getWithdrawalLimit over the 23 listed borrowers without real code
  for:
  - what
  - notes
- id: reach-price
  call: '0xabe146cf570fd27ddd985895ce9b138a7110cce8'
  fn: viewPrice(address,uint256)(uint256)
  args:
  - '0x8b83c4aa949254895507d09365229bc3a8c7f710'
  - 9000
  is: 1034051639466074991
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
  note: "tools/verify_card.py, another model, from --prepare: withdrawOnBehalf/borrowOnBehalf accept only ecrecover == from (src/Market.sol:530,456), no 1271; borrowPaused false and signed test calls pass the signature at the block"
  claims: "679b5f6b648ecb99715c9a7d0f7b2574e3ef646fdcd1554205702224c4605480"
- who: "skylenet:T-01a2824c-d277-7730-9dc6-3e689894cfad, DeepSeek"
  date: 2026-12-17
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: withdrawOnBehalf/borrowOnBehalf check ecrecover == from only (no ERC-1271, no code check); market and escrow implementation not upgradeable; borrowing open; escrow value $3,770,849 over the listed borrowers, whose users."
  claims: "38bba6aa52a0e2f7fdce7955f59a461cf75560d336feae197bc687862b691c21"
- who: "CPerezz:census-01a28342-StampB, Claude"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: ecrecover-only signed withdraw (Market.sol:507,530), immutable; one Safe (v1.3.0 contract) holds all $3.77M (node read), so reach is $0 as stated"
  claims: "04ca0998f0a5615259d865207fe51432d4248d5ad6b68ef22590a8e3e6162d1b"
related: []
---

## What happens

This market keeps each borrower's collateral in its own escrow. Whoever has a borrower's key can withdraw it by signature, even after the account migrates. At the block one Safe holds all of it. No key can sign as that Safe, so a forger reaches nothing until an ordinary account deposits.

## Evidence

- [withdrawOnBehalf](https://etherscan.io/address/0xd68d3a44d46dd50bfeba8cca544717b76e7c4b29#code) accepts the call when ecrecover returns the named user, then pays that user's collateral from its escrow to the caller.
- [borrowOnBehalf](https://etherscan.io/address/0xd68d3a44d46dd50bfeba8cca544717b76e7c4b29#code) books the debt to the named user and sends the market's DOLA to the caller.
- Borrowing is open in [this market](https://etherscan.io/address/0xd68d3a44d46dd50bfeba8cca544717b76e7c4b29), and a withdrawal signed by a test key goes through at block 26,640,000.

## Reviewer notes

### Mechanism

withdrawOnBehalf (src/Market.sol, line 504) hashes an EIP-712 message over the caller, the user, the amount, the user's nonce and a deadline, recovers its signer with ecrecover (line 507) and requires it to be the user named in the call (line 530). withdrawInternal then checks the user's withdrawal limit (line 470) and that the user has no DBR deficit (line 471), and pays the amount from the user's escrow to the caller (line 473). borrowOnBehalf (line 430) runs the same check (line 456) and calls borrowInternal, which checks borrowPaused (line 398), the borrow controller and the user's credit limit, books the debt to the user and sends the market's DOLA to the caller (line 407). withdrawMaxOnBehalf (line 546) runs the same check and withdraws the user's whole withdrawal limit to the caller. A holder of a borrower's key withdraws the collateral the debt does not need, or borrows up to the credit limit and keeps the DOLA while the borrower keeps the debt.

### Checks

- not a proxy: no DELEGATECALL opcode and no upgradeTo, upgradeToAndCall or upgrade selector
- Live: signed withdrawals and signed borrows are both open at the block; the controller allows 2,000,000 DOLA more today with a minimum debt of 3,000 DOLA.
- Governance is the timelock 0x926df14a23be491164dcf93f4c468a50ef659d5b with a delay of 172,800 seconds; the pause guardian 0xe3ed95e130ad9e15643f5a5f232a3dae980784cd can pause borrowing, governance alone unpauses. The market has no upgrade function.
- Holdings at the block: the market holds about 7,467,922 DOLA to lend and books about 3,322,078 DOLA of debt; borrowers' DOLA-sUSDS collateral (0x8b83c4aa949254895507d09365229bc3a8c7f710) sits in their escrows, not at this address.

- Escrows: the 24 borrowers of this market's CreateEscrow events hold at least $3,770,849 of their own collateral at the oracle's price (escrow-value).
- Within reach at the block: nothing. No borrower whose own key can sign has collateral here. One borrower with real code holds $3,770,850; ecrecover can't return such an address.
- The escrow implementation 0x44e2…1df0 is immutable here and has no upgrade function, so nobody can change the check or move existing escrows.

### History

- 2026-12-17: scaffolded by tools/new_finding.py at block 26640000.
- 2026-12-17: judgment written for #3208.
- 2026-12-17: re-rated MEDIUM to HIGH for #3240 (step 2): nobody can change the verification or route existing escrows, and borrowers' own collateral stays forgeable after they migrate. value.basis set to escrow.
- 2026-12-26: #5330: the harm run for each borrower; the card now gives what a forger reaches at once. HIGH stands. value.usd stays what the escrows hold (the lead, #209, 2026-12-26).
