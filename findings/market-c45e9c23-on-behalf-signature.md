---
id: market-c45e9c23-on-behalf-signature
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
  address: '0xc45e9c231ab5d9bd3f1131e7901b100d8d236c4d'
  name: Market
  project: null
  label: null
  code: verified
  code_url: https://etherscan.io/address/0xc45e9c231ab5d9bd3f1131e7901b100d8d236c4d#code
  proxy_of: null
  copies: 1
  family: null
  upgradeable: 'no'
  admin: null
value:
  usd: 7175523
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
  code: '0xc45e9c231ab5d9bd3f1131e7901b100d8d236c4d'
  is: contract
  bytes: 15387
  says: the market is a contract of 15,387 bytes at the block
  for:
  - notes
- id: withdraw-fn
  source: '0xc45e9c231ab5d9bd3f1131e7901b100d8d236c4d'
  file: src/Market.sol
  line: 504
  has: function withdrawOnBehalf(address from, uint amount, uint deadline, uint8 v, bytes32 r, bytes32 s) public
    {
  says: withdrawOnBehalf takes a user, an amount and an ECDSA signature
  for:
  - what
  - evidence-1
- id: withdraw-recover
  source: '0xc45e9c231ab5d9bd3f1131e7901b100d8d236c4d'
  file: src/Market.sol
  line: 507
  has: address recoveredAddress = ecrecover(
  says: withdrawOnBehalf recovers the signer with ecrecover
  for:
  - what
  - evidence-1
  - justification
- id: withdraw-from
  source: '0xc45e9c231ab5d9bd3f1131e7901b100d8d236c4d'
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
  source: '0xc45e9c231ab5d9bd3f1131e7901b100d8d236c4d'
  file: src/Market.sol
  line: 473
  has: escrow.pay(to, amount);
  says: withdrawInternal pays from the user's escrow to the given recipient
  for:
  - what
  - evidence-1
- id: borrow-fn
  source: '0xc45e9c231ab5d9bd3f1131e7901b100d8d236c4d'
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
  source: '0xc45e9c231ab5d9bd3f1131e7901b100d8d236c4d'
  file: src/Market.sol
  line: 433
  has: address recoveredAddress = ecrecover(
  says: borrowOnBehalf recovers the signer with ecrecover
  for:
  - what
  - evidence-2
- id: dola-to-caller
  source: '0xc45e9c231ab5d9bd3f1131e7901b100d8d236c4d'
  file: src/Market.sol
  line: 407
  has: dola.transfer(to, amount);
  says: borrowInternal sends the market's DOLA to the recipient
  for:
  - what
  - evidence-2
- id: no-1271
  bytecode: '0xc45e9c231ab5d9bd3f1131e7901b100d8d236c4d'
  has: 1626ba7e
  absent: true
  says: the code holds no ERC-1271 isValidSignature selector
  for:
  - what
  - justification
- id: test-withdraw
  call: '0xc45e9c231ab5d9bd3f1131e7901b100d8d236c4d'
  fn: withdrawOnBehalf(address,uint256,uint256,uint8,bytes32,bytes32)()
  args:
  - '0xea554efdb78936574cdd95c8debe8e9189aae9b8'
  - '0'
  - '1800000000'
  - '27'
  - '0xe49f5079f2f9b66ff687bb66cdbf7e8e912242752079be44c64304572cc5b4ae'
  - '0x2290756bc06da4dfc6f02b69a06cb058e228e1b4f31b5500b1fa7d4fd1019b5d'
  from: '0x00000000000000000000000000000000000c0ffe'
  is: 0x
  override:
    '0xd857e82e3227171c4df7fa4526ad2e4b47f5cda5':
      code: '0x60206000f3'
    '0xc45e9c231ab5d9bd3f1131e7901b100d8d236c4d':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x000000000000000000000000d857e82e3227171c4df7fa4526ad2e4b47f5cda5'
  says: a withdrawal signed by a test key for its own address goes through, with a stub escrow for that address
  for:
  - what
  - evidence-3
  - notes
- id: test-withdraw-wrong
  call: '0xc45e9c231ab5d9bd3f1131e7901b100d8d236c4d'
  fn: withdrawOnBehalf(address,uint256,uint256,uint8,bytes32,bytes32)()
  args:
  - '0x00000000000000000000000000000000000c0ffe'
  - '0'
  - '1800000000'
  - '27'
  - '0xe49f5079f2f9b66ff687bb66cdbf7e8e912242752079be44c64304572cc5b4ae'
  - '0x2290756bc06da4dfc6f02b69a06cb058e228e1b4f31b5500b1fa7d4fd1019b5d'
  from: '0x00000000000000000000000000000000000c0ffe'
  reverts_with: INVALID_SIGNER
  override:
    '0xd857e82e3227171c4df7fa4526ad2e4b47f5cda5':
      code: '0x60206000f3'
    '0xc45e9c231ab5d9bd3f1131e7901b100d8d236c4d':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x000000000000000000000000d857e82e3227171c4df7fa4526ad2e4b47f5cda5'
  says: the same signature offered for another user is refused
  for:
  - what
  - notes
- id: test-borrow
  call: '0xc45e9c231ab5d9bd3f1131e7901b100d8d236c4d'
  fn: borrowOnBehalf(address,uint256,uint256,uint8,bytes32,bytes32)()
  args:
  - '0xea554efdb78936574cdd95c8debe8e9189aae9b8'
  - '3000000000000000000000'
  - '1800000000'
  - '27'
  - '0x20870552eac8d80c36d2d5f05f56a174bc1999196f63a4dbb255bf0a63a2c56a'
  - '0x64f78a5c06f13c069f615ec0af3d51d76acb4c8a74926628cc83fe60d7717946'
  from: '0x00000000000000000000000000000000000c0ffe'
  reverts_with: Exceeded credit limit
  override:
    '0xd857e82e3227171c4df7fa4526ad2e4b47f5cda5':
      code: '0x60206000f3'
    '0xc45e9c231ab5d9bd3f1131e7901b100d8d236c4d':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x000000000000000000000000d857e82e3227171c4df7fa4526ad2e4b47f5cda5'
  says: a borrow signed by the test key passes the signature and the borrow controller and stops at its empty credit
  for:
  - evidence-2
  - evidence-3
  - notes
- id: test-borrow-wrong
  call: '0xc45e9c231ab5d9bd3f1131e7901b100d8d236c4d'
  fn: borrowOnBehalf(address,uint256,uint256,uint8,bytes32,bytes32)()
  args:
  - '0x00000000000000000000000000000000000c0ffe'
  - '3000000000000000000000'
  - '1800000000'
  - '27'
  - '0x20870552eac8d80c36d2d5f05f56a174bc1999196f63a4dbb255bf0a63a2c56a'
  - '0x64f78a5c06f13c069f615ec0af3d51d76acb4c8a74926628cc83fe60d7717946'
  from: '0x00000000000000000000000000000000000c0ffe'
  reverts_with: INVALID_SIGNER
  override:
    '0xd857e82e3227171c4df7fa4526ad2e4b47f5cda5':
      code: '0x60206000f3'
    '0xc45e9c231ab5d9bd3f1131e7901b100d8d236c4d':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x000000000000000000000000d857e82e3227171c4df7fa4526ad2e4b47f5cda5'
  says: the same borrow signature offered for another user is refused
  for:
  - what
  - notes
- id: withdraw-max
  source: '0xc45e9c231ab5d9bd3f1131e7901b100d8d236c4d'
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
  call: '0xc45e9c231ab5d9bd3f1131e7901b100d8d236c4d'
  fn: withdrawMaxOnBehalf(address,uint256,uint8,bytes32,bytes32)()
  args:
  - '0xea554efdb78936574cdd95c8debe8e9189aae9b8'
  - '1800000000'
  - '28'
  - '0xeeaad2f5dbbea2acba28f0630d274d62ea14cac69d317e4df3b83395a64376fb'
  - '0x40b0d2b46380910be24f3801f117bbad4d589721c1927cb1eb44e63d72ca7734'
  from: '0x00000000000000000000000000000000000c0ffe'
  is: 0x
  override:
    '0xd857e82e3227171c4df7fa4526ad2e4b47f5cda5':
      code: '0x60206000f3'
    '0xc45e9c231ab5d9bd3f1131e7901b100d8d236c4d':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x000000000000000000000000d857e82e3227171c4df7fa4526ad2e4b47f5cda5'
  says: a full withdrawal signed by the test key goes through with the stub escrow
  for:
  - notes
- id: limit-guard
  source: '0xc45e9c231ab5d9bd3f1131e7901b100d8d236c4d'
  file: src/Market.sol
  line: 470
  has: require(limit >= amount, "Insufficient withdrawal limit");
  says: a withdrawal is capped by the user's withdrawal limit
  for:
  - notes
- id: deficit-guard
  source: '0xc45e9c231ab5d9bd3f1131e7901b100d8d236c4d'
  file: src/Market.sol
  line: 471
  has: require(dbr.deficitOf(from) == 0
  says: a withdrawal needs the user to have no DBR deficit
  for:
  - notes
- id: pause-guard
  source: '0xc45e9c231ab5d9bd3f1131e7901b100d8d236c4d'
  file: src/Market.sol
  line: 398
  has: require(!borrowPaused, "Borrowing is paused");
  says: borrowing stops while borrowPaused is set
  for:
  - notes
- id: paused
  call: '0xc45e9c231ab5d9bd3f1131e7901b100d8d236c4d'
  fn: borrowPaused()(bool)
  is: 'false'
  says: borrowing is open at the block
  for:
  - evidence-3
  - notes
- id: pause-who
  source: '0xc45e9c231ab5d9bd3f1131e7901b100d8d236c4d'
  file: src/Market.sol
  line: 222
  has: require(msg.sender == pauseGuardian || msg.sender == gov
  says: the pause guardian or governance can pause borrowing
  for:
  - notes
  - action
- id: unpause-who
  source: '0xc45e9c231ab5d9bd3f1131e7901b100d8d236c4d'
  file: src/Market.sol
  line: 224
  has: require(msg.sender == gov, "Only governance can unpause");
  says: governance alone unpauses borrowing
  for:
  - notes
- id: gov
  call: '0xc45e9c231ab5d9bd3f1131e7901b100d8d236c4d'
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
  call: '0xc45e9c231ab5d9bd3f1131e7901b100d8d236c4d'
  fn: pauseGuardian()(address)
  is: '0xe3ed95e130ad9e15643f5a5f232a3dae980784cd'
  says: the pause guardian of the market
  for:
  - notes
- id: controller
  call: '0xc45e9c231ab5d9bd3f1131e7901b100d8d236c4d'
  fn: borrowController()(address)
  is: '0x01eca33e20a4c379bd8a5361f896a7dd2bae4ce8'
  says: the borrow controller the market asks
  for:
  - notes
- id: daily-limit
  call: '0x01eca33e20a4c379bd8a5361f896a7dd2bae4ce8'
  fn: availableBorrowLimit(address)(uint256)
  args:
  - '0xc45e9c231ab5d9bd3f1131e7901b100d8d236c4d'
  is: '500000000000000000000000'
  says: what the market may still lend today
  for:
  - notes
- id: min-debt
  call: '0x01eca33e20a4c379bd8a5361f896a7dd2bae4ce8'
  fn: minDebts(address)(uint256)
  args:
  - '0xc45e9c231ab5d9bd3f1131e7901b100d8d236c4d'
  is: '3000000000000000000000'
  says: the smallest debt the controller allows
  for:
  - notes
- id: dola-held
  call: '0x865377367054516e17014ccded1e7d814edc9ce4'
  fn: balanceOf(address)(uint256)
  args:
  - '0xc45e9c231ab5d9bd3f1131e7901b100d8d236c4d'
  is: '3961342452258087533306146'
  says: the DOLA the market holds for borrowers
  for:
  - notes
- id: total-debt
  call: '0xc45e9c231ab5d9bd3f1131e7901b100d8d236c4d'
  fn: totalDebt()(uint256)
  is: '5988829763512149156355480'
  says: the debt booked in the market
  for:
  - notes
- id: collateral
  call: '0xc45e9c231ab5d9bd3f1131e7901b100d8d236c4d'
  fn: collateral()(address)
  is: '0x76a962ba6770068bcf454d34dde17175611e6637'
  says: the collateral token of the market
  for:
  - notes
- id: collateral-symbol
  call: '0x76a962ba6770068bcf454d34dde17175611e6637'
  fn: symbol()(string)
  is: savedola
  says: the collateral token's symbol
  for:
  - notes
- id: no-upgrade
  selector: '0xc45e9c231ab5d9bd3f1131e7901b100d8d236c4d'
  fn: upgradeTo(address)
  absent: true
  says: the market has no upgrade function, so a fix is a new market
  for:
  - action
  - justification
- id: no-upgrade-call
  selector: '0xc45e9c231ab5d9bd3f1131e7901b100d8d236c4d'
  fn: upgradeToAndCall(address,bytes)
  absent: true
  says: nor an upgrade-and-call function
  for:
  - action
  - justification
- id: deposit-escrow
  source: '0xc45e9c231ab5d9bd3f1131e7901b100d8d236c4d'
  file: src/Market.sol
  line: 288
  has: collateral.transferFrom(msg.sender, address(escrow), amount);
  says: a deposit goes into the escrow of the user it is made for, so each escrow holds that user's own collateral
  for:
  - whose
  - notes
- id: value-fn
  source: '0xc45e9c231ab5d9bd3f1131e7901b100d8d236c4d'
  file: src/Market.sol
  line: 323
  has: return collateralBalance * oracle.viewPrice(address(collateral), collateralFactorBps) / 1 ether;
  says: getCollateralValue prices a user's escrow balance at the market oracle's dollar price
  for:
  - notes
- id: escrow-value
  call: '0x0000000000000000000000000000000000005e55'
  data: '0x8406d171000000000000000000000000c45e9c231ab5d9bd3f1131e7901b100d8d236c4d000000000000000000000000000000000000000000000000000000000000004000000000000000000000000000000000000000000000000000000000000000100000000000000000000000000cd7e1660d63a6aebda782a2eb7f2875716ac3e80000000000000000000000003682fd39e64601650458bbb7b652783c38c2f7ea0000000000000000000000003e258aae11d7ea394b2eb1176ccd54d9eb83861b0000000000000000000000003fe2461f7cb328629f2924993c6218748c740c830000000000000000000000004daf8ce9d729ca4f121381ec4b22123627c1c00400000000000000000000000052f63971afd2a32524c859c29943f9bea38ca90700000000000000000000000062dfa6eba6a34e55c454894dd9b3e688f88cb09b0000000000000000000000006535020cceb810bdb3f3ca5e93de2460ff7989bb00000000000000000000000083c90e3b20e6d299a1807277d3f3a7dab186eade0000000000000000000000009d9c2d013f85f61badbd209c58eafb83b6e130a9000000000000000000000000a05e21550eb86462388783047da318d2de20bbda000000000000000000000000a1183e8a5d852f06b3a1c6d52ae4b5ef5bc9c12e000000000000000000000000a765a629f11f538f6d67e3fdf799baed1506017d000000000000000000000000ada66e3d530fb2febab1da1e6a1b0404b922a6e2000000000000000000000000e4a5b241f97a328e36556e05d28a95c02a57214a000000000000000000000000e837770fc477522360cf620bc15ba34cb9e4a6d0'
  is: '0x00000000000000000000000000000000000000000005ef79edf37158dc3fdb050000000000000000000000000000000000000000000000000000000000000000'
  override:
    '0x0000000000000000000000000000000000005e55':
      code: '0x608060405234801561000f575f80fd5b5060043610610029575f3560e01c80638406d1711461002d575b5f80fd5b61004061003b3660046101ad565b610059565b6040805192835260208301919091520160405180910390f35b5f805f5b83811015610189575f80876001600160a01b03166397904e428888868181106100885761008861022c565b905060200201602081019061009d9190610240565b6040516001600160a01b0390911660248201526044016040516020818303038152906040529060e01b6020820180516001600160e01b0383818316178352505050506040516100ec9190610260565b5f60405180830381855afa9150503d805f8114610124576040519150601f19603f3d011682016040523d82523d5f602084013e610129565b606091505b509150915081801561013c575080516020145b156101665780806020019051810190610155919061028c565b61015f90866102b7565b9450610174565b83610170816102d0565b9450505b50508080610181906102d0565b91505061005d565b50935093915050565b80356001600160a01b03811681146101a8575f80fd5b919050565b5f805f604084860312156101bf575f80fd5b6101c884610192565b9250602084013567ffffffffffffffff808211156101e4575f80fd5b818601915086601f8301126101f7575f80fd5b813581811115610205575f80fd5b8760208260051b8501011115610219575f80fd5b6020830194508093505050509250925092565b634e487b7160e01b5f52603260045260245ffd5b5f60208284031215610250575f80fd5b61025982610192565b9392505050565b5f82515f5b8181101561027f5760208186018101518583015201610265565b505f920191825250919050565b5f6020828403121561029c575f80fd5b5051919050565b634e487b7160e01b5f52601160045260245ffd5b808201808211156102ca576102ca6102a3565b92915050565b5f600182016102e1576102e16102a3565b506001019056fea2646970667358221220b57257cfb500123b5debad7a94785f8580a86a33b6b39df22057f96c4bbf0bc364736f6c63430008140033'
  says: 'an override view contract sums getCollateralValue over the 16 listed borrowers: $7,175,523, 0 calls failing'
  for:
  - whose
  - notes
- id: escrow-impl-fixed
  source: '0xc45e9c231ab5d9bd3f1131e7901b100d8d236c4d'
  file: src/Market.sol
  line: 37
  has: address public immutable escrowImplementation;
  says: the escrow code every borrower's escrow clones is fixed when the market is deployed
  for:
  - justification
  - notes
- id: escrow-impl
  call: '0xc45e9c231ab5d9bd3f1131e7901b100d8d236c4d'
  fn: escrowImplementation()(address)
  is: '0x88df2a32c1130ae8371bf6b5d5c644a485fc650b'
  says: the escrow implementation of this market
  for:
  - justification
  - notes
- id: escrow-no-upgrade
  selector: '0x88df2a32c1130ae8371bf6b5d5c644a485fc650b'
  fn: upgradeTo(address)
  absent: true
  says: the escrow implementation has no upgrade function
  for:
  - justification
- id: escrow-no-upgrade-call
  selector: '0x88df2a32c1130ae8371bf6b5d5c644a485fc650b'
  fn: upgradeToAndCall(address,bytes)
  absent: true
  says: nor an upgrade-and-call function
  for:
  - justification
- id: reach
  call: '0x0000000000000000000000000000000000005e55'
  data: '0x8406d171000000000000000000000000c45e9c231ab5d9bd3f1131e7901b100d8d236c4d00000000000000000000000000000000000000000000000000000000000000400000000000000000000000000000000000000000000000000000000000000007000000000000000000000000e837770fc477522360cf620bc15ba34cb9e4a6d00000000000000000000000003fe2461f7cb328629f2924993c6218748c740c8300000000000000000000000052f63971afd2a32524c859c29943f9bea38ca907000000000000000000000000a05e21550eb86462388783047da318d2de20bbda000000000000000000000000a765a629f11f538f6d67e3fdf799baed1506017d0000000000000000000000003e258aae11d7ea394b2eb1176ccd54d9eb83861b000000000000000000000000ada66e3d530fb2febab1da1e6a1b0404b922a6e2'
  is: '0x0000000000000000000000000000000000000000000034affbaf76fc643f34cb0000000000000000000000000000000000000000000000000000000000000000'
  override:
    '0x0000000000000000000000000000000000005e55':
      code: '0x608060405234801561000f575f80fd5b5060043610610029575f3560e01c80638406d1711461002d575b5f80fd5b61004061003b3660046101ad565b610059565b6040805192835260208301919091520160405180910390f35b5f805f5b83811015610189575f80876001600160a01b031663c74e6d808888868181106100885761008861022c565b905060200201602081019061009d9190610240565b6040516001600160a01b0390911660248201526044016040516020818303038152906040529060e01b6020820180516001600160e01b0383818316178352505050506040516100ec9190610260565b5f60405180830381855afa9150503d805f8114610124576040519150601f19603f3d011682016040523d82523d5f602084013e610129565b606091505b509150915081801561013c575080516020145b156101665780806020019051810190610155919061028c565b61015f90866102b7565b9450610174565b83610170816102d0565b9450505b50508080610181906102d0565b91505061005d565b50935093915050565b80356001600160a01b03811681146101a8575f80fd5b919050565b5f805f604084860312156101bf575f80fd5b6101c884610192565b9250602084013567ffffffffffffffff808211156101e4575f80fd5b818601915086601f8301126101f7575f80fd5b813581811115610205575f80fd5b8760208260051b8501011115610219575f80fd5b6020830194508093505050509250925092565b634e487b7160e01b5f52603260045260245ffd5b5f60208284031215610250575f80fd5b61025982610192565b9392505050565b5f82515f5b8181101561027f5760208186018101518583015201610265565b505f920191825250919050565b5f6020828403121561029c575f80fd5b5051919050565b634e487b7160e01b5f52601160045260245ffd5b808201808211156102ca576102ca6102a3565b92915050565b5f600182016102e1576102e16102a3565b506001019056fea2646970667358221220b57257cfb500123b5debad7a94785f8580a86a33b6b39df22057f96c4bbf0bc364736f6c63430008140033'
  says: an override view contract sums getWithdrawalLimit over the 7 listed borrowers without real code
  for:
  - what
  - notes
- id: reach-price
  call: '0xabe146cf570fd27ddd985895ce9b138a7110cce8'
  fn: viewPrice(address,uint256)(uint256)
  args:
  - '0x76a962ba6770068bcf454d34dde17175611e6637'
  - 8700
  is: 1172831690852874860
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
  note: "tools/verify_card.py, another model, from --prepare: withdrawOnBehalf/borrowOnBehalf accept only ecrecover == from (src/Market.sol:530,456), no 1271; borrowPaused false and signed test calls pass the signature at the block"
  claims: "d84e7492e88a17f31dd6353b544e7e63594b39a22054e1df56f615a94804cf76"
- who: "skylenet:T-01a2824c-d277-7730-9dc6-3e689894cfad, DeepSeek"
  date: 2026-12-17
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: withdrawOnBehalf/borrowOnBehalf check ecrecover == from only (no ERC-1271, no code check); market and escrow implementation not upgradeable; borrowing open; escrow value $7,175,523 over the listed borrowers, whose users."
  claims: "c9f3202f16140bf1a5de442e34dae36841a2c2bfb4fbf9d824e469a381458769"
- who: "CPerezz:census-01a28342-StampB, Claude"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: withdrawOnBehalf accepts only ecrecover==from (Market.sol:507,530), no ERC-1271, immutable market and escrow; reach $291,812 recomputed from its reach and price checks"
  claims: "93c255329505bacdb3e6ba466105de2b8e0c2fedcf6839edb4cb5b367d0deceb"
related: []
---

## What happens

This market keeps each borrower's collateral in its own escrow. Whoever has a borrower's key can withdraw or borrow by signature, even after the account migrates. At the block that puts $291,812 within a forger's reach at once; the rest backs the borrowers' own debts.

## Evidence

- [withdrawOnBehalf](https://etherscan.io/address/0xc45e9c231ab5d9bd3f1131e7901b100d8d236c4d#code) accepts the call when ecrecover returns the named user, then pays that user's collateral from its escrow to the caller.
- [borrowOnBehalf](https://etherscan.io/address/0xc45e9c231ab5d9bd3f1131e7901b100d8d236c4d#code) books the debt to the named user and sends the market's DOLA to the caller.
- Borrowing is open in [this market](https://etherscan.io/address/0xc45e9c231ab5d9bd3f1131e7901b100d8d236c4d), and a withdrawal signed by a test key goes through at block 26,640,000.

## Reviewer notes

### Mechanism

withdrawOnBehalf (src/Market.sol, line 504) hashes an EIP-712 message over the caller, the user, the amount, the user's nonce and a deadline, recovers its signer with ecrecover (line 507) and requires it to be the user named in the call (line 530). withdrawInternal then checks the user's withdrawal limit (line 470) and that the user has no DBR deficit (line 471), and pays the amount from the user's escrow to the caller (line 473). borrowOnBehalf (line 430) runs the same check (line 456) and calls borrowInternal, which checks borrowPaused (line 398), the borrow controller and the user's credit limit, books the debt to the user and sends the market's DOLA to the caller (line 407). withdrawMaxOnBehalf (line 546) runs the same check and withdraws the user's whole withdrawal limit to the caller. A holder of a borrower's key withdraws the collateral the debt does not need, or borrows up to the credit limit and keeps the DOLA while the borrower keeps the debt.

### Checks

- not a proxy: no DELEGATECALL opcode and no upgradeTo, upgradeToAndCall or upgrade selector
- Live: signed withdrawals and signed borrows are both open at the block; the controller allows 500,000 DOLA more today with a minimum debt of 3,000 DOLA.
- Governance is the timelock 0x926df14a23be491164dcf93f4c468a50ef659d5b with a delay of 172,800 seconds; the pause guardian 0xe3ed95e130ad9e15643f5a5f232a3dae980784cd can pause borrowing, governance alone unpauses. The market has no upgrade function.
- Holdings at the block: the market holds about 3,961,342 DOLA to lend and books about 5,988,830 DOLA of debt; borrowers' savedola collateral (0x76a962ba6770068bcf454d34dde17175611e6637) sits in their escrows, not at this address.

- Escrows: the 16 borrowers of this market's CreateEscrow events hold at least $7,175,523 of their own collateral at the oracle's price (escrow-value).
- Within reach at the block: a forged signature pays at most what the debt doesn't need (getWithdrawalLimit). Over the seven borrowers with collateral whose own key can sign, an EIP-7702 account included, that is 248,809.3732 savedola, $291,812 at the oracle's price. Each was withdrawn with a forged signature in a read-only run; another key's signature was refused. Repaying their 5,988,830 DOLA of debt first would free the other $6,883,712.
- The escrow implementation 0x88df…650b is immutable here and has no upgrade function, so nobody can change the check or move existing escrows.

### History

- 2026-12-17: scaffolded by tools/new_finding.py at block 26640000.
- 2026-12-17: judgment written for #3208.
- 2026-12-17: re-rated MEDIUM to HIGH for #3240 (step 2): nobody can change the verification or route existing escrows, and borrowers' own collateral stays forgeable after they migrate. value.basis set to escrow.
- 2026-12-26: #5330: the harm run for each borrower; the card now gives what a forger reaches at once. HIGH stands. value.usd stays what the escrows hold (the lead, #209, 2026-12-26).
