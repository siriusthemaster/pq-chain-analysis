---
id: market-1fd4985c-on-behalf-signature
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
  address: '0x1fd4985cdd57bdb1ed646b10b7952fcd58946916'
  name: Market
  project: null
  label: null
  code: verified
  code_url: https://etherscan.io/address/0x1fd4985cdd57bdb1ed646b10b7952fcd58946916#code
  proxy_of: null
  copies: 1
  family: null
  upgradeable: 'no'
  admin: null
value:
  usd: 1541710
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
  code: '0x1fd4985cdd57bdb1ed646b10b7952fcd58946916'
  is: contract
  bytes: 15387
  says: the market is a contract of 15,387 bytes at the block
  for:
  - notes
- id: withdraw-fn
  source: '0x1fd4985cdd57bdb1ed646b10b7952fcd58946916'
  file: src/Market.sol
  line: 504
  has: function withdrawOnBehalf(address from, uint amount, uint deadline, uint8 v, bytes32 r, bytes32 s) public
    {
  says: withdrawOnBehalf takes a user, an amount and an ECDSA signature
  for:
  - what
  - evidence-1
- id: withdraw-recover
  source: '0x1fd4985cdd57bdb1ed646b10b7952fcd58946916'
  file: src/Market.sol
  line: 507
  has: address recoveredAddress = ecrecover(
  says: withdrawOnBehalf recovers the signer with ecrecover
  for:
  - what
  - evidence-1
  - justification
- id: withdraw-from
  source: '0x1fd4985cdd57bdb1ed646b10b7952fcd58946916'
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
  source: '0x1fd4985cdd57bdb1ed646b10b7952fcd58946916'
  file: src/Market.sol
  line: 473
  has: escrow.pay(to, amount);
  says: withdrawInternal pays from the user's escrow to the given recipient
  for:
  - what
  - evidence-1
- id: borrow-fn
  source: '0x1fd4985cdd57bdb1ed646b10b7952fcd58946916'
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
  source: '0x1fd4985cdd57bdb1ed646b10b7952fcd58946916'
  file: src/Market.sol
  line: 433
  has: address recoveredAddress = ecrecover(
  says: borrowOnBehalf recovers the signer with ecrecover
  for:
  - what
  - evidence-2
- id: dola-to-caller
  source: '0x1fd4985cdd57bdb1ed646b10b7952fcd58946916'
  file: src/Market.sol
  line: 407
  has: dola.transfer(to, amount);
  says: borrowInternal sends the market's DOLA to the recipient
  for:
  - what
  - evidence-2
- id: no-1271
  bytecode: '0x1fd4985cdd57bdb1ed646b10b7952fcd58946916'
  has: 1626ba7e
  absent: true
  says: the code holds no ERC-1271 isValidSignature selector
  for:
  - what
  - justification
- id: test-withdraw
  call: '0x1fd4985cdd57bdb1ed646b10b7952fcd58946916'
  fn: withdrawOnBehalf(address,uint256,uint256,uint8,bytes32,bytes32)()
  args:
  - '0xea554efdb78936574cdd95c8debe8e9189aae9b8'
  - '0'
  - '1800000000'
  - '27'
  - '0x431b97be9c67349fe8eefa3f050b15ad1d6237b73d9aa05ab21d26e89474998e'
  - '0x1d8a4797f85b9ac4459a91a62c17b193c94f51f9730db55ce90902e5f91931d7'
  from: '0x00000000000000000000000000000000000c0ffe'
  is: 0x
  override:
    '0xe0b13e7eaed4f32c1519770c84763e0d05b2f6e2':
      code: '0x60206000f3'
    '0x1fd4985cdd57bdb1ed646b10b7952fcd58946916':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x000000000000000000000000e0b13e7eaed4f32c1519770c84763e0d05b2f6e2'
  says: a withdrawal signed by a test key for its own address goes through, with a stub escrow for that address
  for:
  - what
  - evidence-3
  - notes
- id: test-withdraw-wrong
  call: '0x1fd4985cdd57bdb1ed646b10b7952fcd58946916'
  fn: withdrawOnBehalf(address,uint256,uint256,uint8,bytes32,bytes32)()
  args:
  - '0x00000000000000000000000000000000000c0ffe'
  - '0'
  - '1800000000'
  - '27'
  - '0x431b97be9c67349fe8eefa3f050b15ad1d6237b73d9aa05ab21d26e89474998e'
  - '0x1d8a4797f85b9ac4459a91a62c17b193c94f51f9730db55ce90902e5f91931d7'
  from: '0x00000000000000000000000000000000000c0ffe'
  reverts_with: INVALID_SIGNER
  override:
    '0xe0b13e7eaed4f32c1519770c84763e0d05b2f6e2':
      code: '0x60206000f3'
    '0x1fd4985cdd57bdb1ed646b10b7952fcd58946916':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x000000000000000000000000e0b13e7eaed4f32c1519770c84763e0d05b2f6e2'
  says: the same signature offered for another user is refused
  for:
  - what
  - notes
- id: test-borrow
  call: '0x1fd4985cdd57bdb1ed646b10b7952fcd58946916'
  fn: borrowOnBehalf(address,uint256,uint256,uint8,bytes32,bytes32)()
  args:
  - '0xea554efdb78936574cdd95c8debe8e9189aae9b8'
  - '3000000000000000000000'
  - '1800000000'
  - '28'
  - '0x9885b547ffadf9fac6941f28b0427a969a6b0eea3d477178774e4a661cf8fc18'
  - '0x010903e96c0fe748198bde6f350a646b4ed8b39b254e67592b3a62fb52799463'
  from: '0x00000000000000000000000000000000000c0ffe'
  reverts_with: Exceeded credit limit
  override:
    '0xe0b13e7eaed4f32c1519770c84763e0d05b2f6e2':
      code: '0x60206000f3'
    '0x1fd4985cdd57bdb1ed646b10b7952fcd58946916':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x000000000000000000000000e0b13e7eaed4f32c1519770c84763e0d05b2f6e2'
  says: a borrow signed by the test key passes the signature and the borrow controller and stops at its empty credit
  for:
  - evidence-2
  - evidence-3
  - notes
- id: test-borrow-wrong
  call: '0x1fd4985cdd57bdb1ed646b10b7952fcd58946916'
  fn: borrowOnBehalf(address,uint256,uint256,uint8,bytes32,bytes32)()
  args:
  - '0x00000000000000000000000000000000000c0ffe'
  - '3000000000000000000000'
  - '1800000000'
  - '28'
  - '0x9885b547ffadf9fac6941f28b0427a969a6b0eea3d477178774e4a661cf8fc18'
  - '0x010903e96c0fe748198bde6f350a646b4ed8b39b254e67592b3a62fb52799463'
  from: '0x00000000000000000000000000000000000c0ffe'
  reverts_with: INVALID_SIGNER
  override:
    '0xe0b13e7eaed4f32c1519770c84763e0d05b2f6e2':
      code: '0x60206000f3'
    '0x1fd4985cdd57bdb1ed646b10b7952fcd58946916':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x000000000000000000000000e0b13e7eaed4f32c1519770c84763e0d05b2f6e2'
  says: the same borrow signature offered for another user is refused
  for:
  - what
  - notes
- id: withdraw-max
  source: '0x1fd4985cdd57bdb1ed646b10b7952fcd58946916'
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
  call: '0x1fd4985cdd57bdb1ed646b10b7952fcd58946916'
  fn: withdrawMaxOnBehalf(address,uint256,uint8,bytes32,bytes32)()
  args:
  - '0xea554efdb78936574cdd95c8debe8e9189aae9b8'
  - '1800000000'
  - '27'
  - '0xc068e8584abd26c24374d4d735bb6ab01467d0def6ae491a07c504b13ef48ef9'
  - '0x33b03ed7fc564e4f369df4f4d2431b735dfbb1b40a01f6bc4f32b2a30a813504'
  from: '0x00000000000000000000000000000000000c0ffe'
  is: 0x
  override:
    '0xe0b13e7eaed4f32c1519770c84763e0d05b2f6e2':
      code: '0x60206000f3'
    '0x1fd4985cdd57bdb1ed646b10b7952fcd58946916':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x000000000000000000000000e0b13e7eaed4f32c1519770c84763e0d05b2f6e2'
  says: a full withdrawal signed by the test key goes through with the stub escrow
  for:
  - notes
- id: limit-guard
  source: '0x1fd4985cdd57bdb1ed646b10b7952fcd58946916'
  file: src/Market.sol
  line: 470
  has: require(limit >= amount, "Insufficient withdrawal limit");
  says: a withdrawal is capped by the user's withdrawal limit
  for:
  - notes
- id: deficit-guard
  source: '0x1fd4985cdd57bdb1ed646b10b7952fcd58946916'
  file: src/Market.sol
  line: 471
  has: require(dbr.deficitOf(from) == 0
  says: a withdrawal needs the user to have no DBR deficit
  for:
  - notes
- id: pause-guard
  source: '0x1fd4985cdd57bdb1ed646b10b7952fcd58946916'
  file: src/Market.sol
  line: 398
  has: require(!borrowPaused, "Borrowing is paused");
  says: borrowing stops while borrowPaused is set
  for:
  - notes
- id: paused
  call: '0x1fd4985cdd57bdb1ed646b10b7952fcd58946916'
  fn: borrowPaused()(bool)
  is: 'false'
  says: borrowing is open at the block
  for:
  - evidence-3
  - notes
- id: pause-who
  source: '0x1fd4985cdd57bdb1ed646b10b7952fcd58946916'
  file: src/Market.sol
  line: 222
  has: require(msg.sender == pauseGuardian || msg.sender == gov
  says: the pause guardian or governance can pause borrowing
  for:
  - notes
  - action
- id: unpause-who
  source: '0x1fd4985cdd57bdb1ed646b10b7952fcd58946916'
  file: src/Market.sol
  line: 224
  has: require(msg.sender == gov, "Only governance can unpause");
  says: governance alone unpauses borrowing
  for:
  - notes
- id: gov
  call: '0x1fd4985cdd57bdb1ed646b10b7952fcd58946916'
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
  call: '0x1fd4985cdd57bdb1ed646b10b7952fcd58946916'
  fn: pauseGuardian()(address)
  is: '0xe3ed95e130ad9e15643f5a5f232a3dae980784cd'
  says: the pause guardian of the market
  for:
  - notes
- id: controller
  call: '0x1fd4985cdd57bdb1ed646b10b7952fcd58946916'
  fn: borrowController()(address)
  is: '0x01eca33e20a4c379bd8a5361f896a7dd2bae4ce8'
  says: the borrow controller the market asks
  for:
  - notes
- id: daily-limit
  call: '0x01eca33e20a4c379bd8a5361f896a7dd2bae4ce8'
  fn: availableBorrowLimit(address)(uint256)
  args:
  - '0x1fd4985cdd57bdb1ed646b10b7952fcd58946916'
  is: '250000000000000000000000'
  says: what the market may still lend today
  for:
  - notes
- id: min-debt
  call: '0x01eca33e20a4c379bd8a5361f896a7dd2bae4ce8'
  fn: minDebts(address)(uint256)
  args:
  - '0x1fd4985cdd57bdb1ed646b10b7952fcd58946916'
  is: '3000000000000000000000'
  says: the smallest debt the controller allows
  for:
  - notes
- id: dola-held
  call: '0x865377367054516e17014ccded1e7d814edc9ce4'
  fn: balanceOf(address)(uint256)
  args:
  - '0x1fd4985cdd57bdb1ed646b10b7952fcd58946916'
  is: '1461366000000000000000000'
  says: the DOLA the market holds for borrowers
  for:
  - notes
- id: total-debt
  call: '0x1fd4985cdd57bdb1ed646b10b7952fcd58946916'
  fn: totalDebt()(uint256)
  is: '1028634000000000000000000'
  says: the debt booked in the market
  for:
  - notes
- id: collateral
  call: '0x1fd4985cdd57bdb1ed646b10b7952fcd58946916'
  fn: collateral()(address)
  is: '0x7c439df9ade8831180ea4d546c1e910d4ba71a86'
  says: the collateral token of the market
  for:
  - notes
- id: collateral-symbol
  call: '0x7c439df9ade8831180ea4d546c1e910d4ba71a86'
  fn: symbol()(string)
  is: yvCurve-reUSD-sDOLA-f
  says: the collateral token's symbol
  for:
  - notes
- id: no-upgrade
  selector: '0x1fd4985cdd57bdb1ed646b10b7952fcd58946916'
  fn: upgradeTo(address)
  absent: true
  says: the market has no upgrade function, so a fix is a new market
  for:
  - action
  - justification
- id: no-upgrade-call
  selector: '0x1fd4985cdd57bdb1ed646b10b7952fcd58946916'
  fn: upgradeToAndCall(address,bytes)
  absent: true
  says: nor an upgrade-and-call function
  for:
  - action
  - justification
- id: deposit-escrow
  source: '0x1fd4985cdd57bdb1ed646b10b7952fcd58946916'
  file: src/Market.sol
  line: 288
  has: collateral.transferFrom(msg.sender, address(escrow), amount);
  says: a deposit goes into the escrow of the user it is made for, so each escrow holds that user's own collateral
  for:
  - whose
  - notes
- id: value-fn
  source: '0x1fd4985cdd57bdb1ed646b10b7952fcd58946916'
  file: src/Market.sol
  line: 323
  has: return collateralBalance * oracle.viewPrice(address(collateral), collateralFactorBps) / 1 ether;
  says: getCollateralValue prices a user's escrow balance at the market oracle's dollar price
  for:
  - notes
- id: escrow-value
  call: '0x0000000000000000000000000000000000005e55'
  data: '0x8406d1710000000000000000000000001fd4985cdd57bdb1ed646b10b7952fcd589469160000000000000000000000000000000000000000000000000000000000000040000000000000000000000000000000000000000000000000000000000000000d000000000000000000000000005ea0be32125792cbff9c6dbaf91a7001e432350000000000000000000000000cd7e1660d63a6aebda782a2eb7f2875716ac3e800000000000000000000000020a685f4915c9801313e07bf43a9a4c1eb80aadc000000000000000000000000372c50019fb522a96b24437dc8d981613c5e15ea0000000000000000000000003dc38866539b150e4ac7984cca42041e626243e000000000000000000000000062dfa6eba6a34e55c454894dd9b3e688f88cb09b00000000000000000000000071d92ce08bae1ecb7feea51e1ef0c2540d2b17510000000000000000000000008a0715a442b7506fd5663c23e6785e7dcc967bde0000000000000000000000009c0d1f4a029c46265831d120dee9cdc72f0ab3c3000000000000000000000000a05e21550eb86462388783047da318d2de20bbda000000000000000000000000aac0aa431c237c2c0b5f041c8e59b3f1a43ac78f000000000000000000000000e51d05913b0951cf8b48596274bd086efdcc3ed9000000000000000000000000e83159f6e5e8bff1a8b2dda19353116c190e7f22'
  is: '0x0000000000000000000000000000000000000000000146784934e6361a92a5900000000000000000000000000000000000000000000000000000000000000000'
  override:
    '0x0000000000000000000000000000000000005e55':
      code: '0x608060405234801561000f575f80fd5b5060043610610029575f3560e01c80638406d1711461002d575b5f80fd5b61004061003b3660046101ad565b610059565b6040805192835260208301919091520160405180910390f35b5f805f5b83811015610189575f80876001600160a01b03166397904e428888868181106100885761008861022c565b905060200201602081019061009d9190610240565b6040516001600160a01b0390911660248201526044016040516020818303038152906040529060e01b6020820180516001600160e01b0383818316178352505050506040516100ec9190610260565b5f60405180830381855afa9150503d805f8114610124576040519150601f19603f3d011682016040523d82523d5f602084013e610129565b606091505b509150915081801561013c575080516020145b156101665780806020019051810190610155919061028c565b61015f90866102b7565b9450610174565b83610170816102d0565b9450505b50508080610181906102d0565b91505061005d565b50935093915050565b80356001600160a01b03811681146101a8575f80fd5b919050565b5f805f604084860312156101bf575f80fd5b6101c884610192565b9250602084013567ffffffffffffffff808211156101e4575f80fd5b818601915086601f8301126101f7575f80fd5b813581811115610205575f80fd5b8760208260051b8501011115610219575f80fd5b6020830194508093505050509250925092565b634e487b7160e01b5f52603260045260245ffd5b5f60208284031215610250575f80fd5b61025982610192565b9392505050565b5f82515f5b8181101561027f5760208186018101518583015201610265565b505f920191825250919050565b5f6020828403121561029c575f80fd5b5051919050565b634e487b7160e01b5f52601160045260245ffd5b808201808211156102ca576102ca6102a3565b92915050565b5f600182016102e1576102e16102a3565b506001019056fea2646970667358221220b57257cfb500123b5debad7a94785f8580a86a33b6b39df22057f96c4bbf0bc364736f6c63430008140033'
  says: 'an override view contract sums getCollateralValue over the 13 listed borrowers: $1,541,710, 0 calls failing'
  for:
  - whose
  - notes
- id: escrow-impl-fixed
  source: '0x1fd4985cdd57bdb1ed646b10b7952fcd58946916'
  file: src/Market.sol
  line: 37
  has: address public immutable escrowImplementation;
  says: the escrow code every borrower's escrow clones is fixed when the market is deployed
  for:
  - justification
  - notes
- id: escrow-impl
  call: '0x1fd4985cdd57bdb1ed646b10b7952fcd58946916'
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
  data: '0x8406d1710000000000000000000000001fd4985cdd57bdb1ed646b10b7952fcd5894691600000000000000000000000000000000000000000000000000000000000000400000000000000000000000000000000000000000000000000000000000000002000000000000000000000000aac0aa431c237c2c0b5f041c8e59b3f1a43ac78f000000000000000000000000005ea0be32125792cbff9c6dbaf91a7001e43235'
  is: '0x00000000000000000000000000000000000000000000322b19ff19d3bd1675f60000000000000000000000000000000000000000000000000000000000000000'
  override:
    '0x0000000000000000000000000000000000005e55':
      code: '0x608060405234801561000f575f80fd5b5060043610610029575f3560e01c80638406d1711461002d575b5f80fd5b61004061003b3660046101ad565b610059565b6040805192835260208301919091520160405180910390f35b5f805f5b83811015610189575f80876001600160a01b031663c74e6d808888868181106100885761008861022c565b905060200201602081019061009d9190610240565b6040516001600160a01b0390911660248201526044016040516020818303038152906040529060e01b6020820180516001600160e01b0383818316178352505050506040516100ec9190610260565b5f60405180830381855afa9150503d805f8114610124576040519150601f19603f3d011682016040523d82523d5f602084013e610129565b606091505b509150915081801561013c575080516020145b156101665780806020019051810190610155919061028c565b61015f90866102b7565b9450610174565b83610170816102d0565b9450505b50508080610181906102d0565b91505061005d565b50935093915050565b80356001600160a01b03811681146101a8575f80fd5b919050565b5f805f604084860312156101bf575f80fd5b6101c884610192565b9250602084013567ffffffffffffffff808211156101e4575f80fd5b818601915086601f8301126101f7575f80fd5b813581811115610205575f80fd5b8760208260051b8501011115610219575f80fd5b6020830194508093505050509250925092565b634e487b7160e01b5f52603260045260245ffd5b5f60208284031215610250575f80fd5b61025982610192565b9392505050565b5f82515f5b8181101561027f5760208186018101518583015201610265565b505f920191825250919050565b5f6020828403121561029c575f80fd5b5051919050565b634e487b7160e01b5f52601160045260245ffd5b808201808211156102ca576102ca6102a3565b92915050565b5f600182016102e1576102e16102a3565b506001019056fea2646970667358221220b57257cfb500123b5debad7a94785f8580a86a33b6b39df22057f96c4bbf0bc364736f6c63430008140033'
  says: an override view contract sums getWithdrawalLimit over the 2 listed borrowers without real code
  for:
  - what
  - notes
- id: reach-price
  call: '0xabe146cf570fd27ddd985895ce9b138a7110cce8'
  fn: viewPrice(address,uint256)(uint256)
  args:
  - '0x7c439df9ade8831180ea4d546c1e910d4ba71a86'
  - 8500
  is: 1399467908558196493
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
  note: "tools/verify_card.py, another model, from --prepare: withdrawOnBehalf/borrowOnBehalf accept only ecrecover == from (Market.sol:530,456), no 1271 selector; signed withdrawal passes; borrowPaused false; market and escrow impl not upgradeable"
  claims: "d4c1c557b73a4849599642f971b1d7c11f503af49269a825a7ff18552c9ddd53"
- who: "skylenet:T-01a2824c-d277-7730-9dc6-3e689894cfad, DeepSeek"
  date: 2026-12-17
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: withdrawOnBehalf/borrowOnBehalf check ecrecover == from only (no ERC-1271, no code check); market and escrow implementation not upgradeable; borrowing open; escrow value $1,541,710 over the listed borrowers, whose users."
  claims: "483a8df39495b48f0ca3f884220d800bc67b85270eba5a9b76e10e25ae2ff0a9"
- who: "CPerezz:census-01a28342-StampA, Claude"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: withdrawOnBehalf/borrowOnBehalf accept ecrecover==user (Market.sol withdraw-from, borrow-fn), no 1271, test-key withdrawal passes, stated reach recomputes; PQ-19 card is another issue."
  claims: "24bd66e7d43579256eeabee1ef7190d4b1b016ed05955f57f6853b8f16d203ec"
related: []
---

## What happens

This market keeps each borrower's collateral in its own escrow. Whoever has a borrower's key can withdraw or borrow by signature, even after the account migrates. At the block that puts $331,553 within a forger's reach at once; the rest backs the borrowers' own debts.

## Evidence

- [withdrawOnBehalf](https://etherscan.io/address/0x1fd4985cdd57bdb1ed646b10b7952fcd58946916#code) accepts the call when ecrecover returns the named user, then pays that user's collateral from its escrow to the caller.
- [borrowOnBehalf](https://etherscan.io/address/0x1fd4985cdd57bdb1ed646b10b7952fcd58946916#code) books the debt to the named user and sends the market's DOLA to the caller.
- Borrowing is open in [this market](https://etherscan.io/address/0x1fd4985cdd57bdb1ed646b10b7952fcd58946916), and a withdrawal signed by a test key goes through at block 26,640,000.

## Reviewer notes

### Mechanism

withdrawOnBehalf (src/Market.sol, line 504) hashes an EIP-712 message over the caller, the user, the amount, the user's nonce and a deadline, recovers its signer with ecrecover (line 507) and requires it to be the user named in the call (line 530). withdrawInternal then checks the user's withdrawal limit (line 470) and that the user has no DBR deficit (line 471), and pays the amount from the user's escrow to the caller (line 473). borrowOnBehalf (line 430) runs the same check (line 456) and calls borrowInternal, which checks borrowPaused (line 398), the borrow controller and the user's credit limit, books the debt to the user and sends the market's DOLA to the caller (line 407). withdrawMaxOnBehalf (line 546) runs the same check and withdraws the user's whole withdrawal limit to the caller. A holder of a borrower's key withdraws the collateral the debt does not need, or borrows up to the credit limit and keeps the DOLA while the borrower keeps the debt.

### Checks

- not a proxy: no DELEGATECALL opcode and no upgradeTo, upgradeToAndCall or upgrade selector
- Live: signed withdrawals and signed borrows are both open at the block; the controller allows 250,000 DOLA more today with a minimum debt of 3,000 DOLA.
- Governance is the timelock 0x926df14a23be491164dcf93f4c468a50ef659d5b with a delay of 172,800 seconds; the pause guardian 0xe3ed95e130ad9e15643f5a5f232a3dae980784cd can pause borrowing, governance alone unpauses. The market has no upgrade function.
- Holdings at the block: the market holds 1,461,366 DOLA to lend and books 1,028,634 DOLA of debt; borrowers' yvCurve-reUSD-sDOLA-f collateral (0x7c439df9ade8831180ea4d546c1e910d4ba71a86) sits in their escrows, not at this address.

- Escrows: the 13 borrowers of this market's CreateEscrow events hold at least $1,541,710 of their own collateral at the oracle's price (escrow-value).
- Within reach at the block: a forged signature pays at most what the debt doesn't need (getWithdrawalLimit). Over the two borrowers with collateral whose own key can sign, an EIP-7702 account included, that is 236,913.4074 yvCurve-reUSD-sDOLA-f, $331,553 at the oracle's price. Each was withdrawn with a forged signature in a read-only run; another key's signature was refused. Repaying their 1,028,634 DOLA of debt first would free the other $1,210,158.
- The escrow implementation 0xc060…010f is immutable here and has no upgrade function, so nobody can change the check or move existing escrows.

### History

- 2026-12-17: scaffolded by tools/new_finding.py at block 26640000.
- 2026-12-17: judgment written for #3208.
- 2026-12-17: re-rated MEDIUM to HIGH for #3240 (step 2): nobody can change the verification or route existing escrows, and borrowers' own collateral stays forgeable after they migrate. value.basis set to escrow.
- 2026-12-26: #5330: the harm run for each borrower; the card now gives what a forger reaches at once. HIGH stands. value.usd stays what the escrows hold (the lead, #209, 2026-12-26).
