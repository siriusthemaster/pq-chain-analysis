---
id: market-48ba574e-on-behalf-signature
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
  address: '0x48ba574edf0bc4e2e40b529863aaa6a67c264e7c'
  name: Market
  project: null
  label: null
  code: verified
  code_url: https://etherscan.io/address/0x48ba574edf0bc4e2e40b529863aaa6a67c264e7c#code
  proxy_of: null
  copies: 1
  family: null
  upgradeable: 'no'
  admin: null
value:
  usd: 215600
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
  code: '0x48ba574edf0bc4e2e40b529863aaa6a67c264e7c'
  is: contract
  bytes: 12841
  says: the market is a contract of 12,841 bytes at the block
  for:
  - notes
- id: withdraw-fn
  source: '0x48ba574edf0bc4e2e40b529863aaa6a67c264e7c'
  file: Market.sol
  line: 522
  has: function withdrawOnBehalf(address from, uint amount, uint deadline, uint8 v, bytes32 r, bytes32 s) public
    {
  says: withdrawOnBehalf takes a user, an amount and an ECDSA signature
  for:
  - what
  - evidence-1
- id: withdraw-recover
  source: '0x48ba574edf0bc4e2e40b529863aaa6a67c264e7c'
  file: Market.sol
  line: 525
  has: address recoveredAddress = ecrecover(
  says: withdrawOnBehalf recovers the signer with ecrecover
  for:
  - what
  - evidence-1
  - justification
- id: withdraw-from
  source: '0x48ba574edf0bc4e2e40b529863aaa6a67c264e7c'
  file: Market.sol
  lines:
  - 548
  - 549
  has: require(recoveredAddress != address(0) && recoveredAddress == from, "INVALID_SIGNER"); withdrawInternal(from,
    msg.sender, amount);
  says: the recovered signer must be the named user, and the withdrawal goes to the caller
  for:
  - what
  - evidence-1
  - justification
- id: pay-caller
  source: '0x48ba574edf0bc4e2e40b529863aaa6a67c264e7c'
  file: Market.sol
  line: 491
  has: escrow.pay(to, amount);
  says: withdrawInternal pays from the user's escrow to the given recipient
  for:
  - what
  - evidence-1
- id: borrow-fn
  source: '0x48ba574edf0bc4e2e40b529863aaa6a67c264e7c'
  file: Market.sol
  lines:
  - 474
  - 475
  has: require(recoveredAddress != address(0) && recoveredAddress == from, "INVALID_SIGNER"); borrowInternal(from,
    msg.sender, amount);
  says: borrowOnBehalf accepts the named user's ECDSA signature and borrows for that user to the caller
  for:
  - what
  - evidence-2
  - justification
- id: borrow-recover
  source: '0x48ba574edf0bc4e2e40b529863aaa6a67c264e7c'
  file: Market.sol
  line: 451
  has: address recoveredAddress = ecrecover(
  says: borrowOnBehalf recovers the signer with ecrecover
  for:
  - what
  - evidence-2
- id: dola-to-caller
  source: '0x48ba574edf0bc4e2e40b529863aaa6a67c264e7c'
  file: Market.sol
  line: 425
  has: dola.transfer(to, amount);
  says: borrowInternal sends the market's DOLA to the recipient
  for:
  - what
  - evidence-2
- id: no-1271
  bytecode: '0x48ba574edf0bc4e2e40b529863aaa6a67c264e7c'
  has: 1626ba7e
  absent: true
  says: the code holds no ERC-1271 isValidSignature selector
  for:
  - what
  - justification
- id: test-withdraw
  call: '0x48ba574edf0bc4e2e40b529863aaa6a67c264e7c'
  fn: withdrawOnBehalf(address,uint256,uint256,uint8,bytes32,bytes32)()
  args:
  - '0xea554efdb78936574cdd95c8debe8e9189aae9b8'
  - '0'
  - '1800000000'
  - '27'
  - '0x997cb04e9132e718901fd635571ed5082d217d7bf081c25fe60c618efa398cc6'
  - '0x1ea1d18941b70642d41c79e2dba728dd4f8b7238b844bd5341b7960bf6822106'
  from: '0x00000000000000000000000000000000000c0ffe'
  is: 0x
  override:
    '0x792fd88f4ddeda9f288ab52c84b42628f3bd6c09':
      code: '0x60206000f3'
    '0x48ba574edf0bc4e2e40b529863aaa6a67c264e7c':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x000000000000000000000000792fd88f4ddeda9f288ab52c84b42628f3bd6c09'
  says: a withdrawal signed by a test key for its own address goes through, with a stub escrow for that address
  for:
  - what
  - evidence-3
  - notes
- id: test-withdraw-wrong
  call: '0x48ba574edf0bc4e2e40b529863aaa6a67c264e7c'
  fn: withdrawOnBehalf(address,uint256,uint256,uint8,bytes32,bytes32)()
  args:
  - '0x00000000000000000000000000000000000c0ffe'
  - '0'
  - '1800000000'
  - '27'
  - '0x997cb04e9132e718901fd635571ed5082d217d7bf081c25fe60c618efa398cc6'
  - '0x1ea1d18941b70642d41c79e2dba728dd4f8b7238b844bd5341b7960bf6822106'
  from: '0x00000000000000000000000000000000000c0ffe'
  reverts_with: INVALID_SIGNER
  override:
    '0x792fd88f4ddeda9f288ab52c84b42628f3bd6c09':
      code: '0x60206000f3'
    '0x48ba574edf0bc4e2e40b529863aaa6a67c264e7c':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x000000000000000000000000792fd88f4ddeda9f288ab52c84b42628f3bd6c09'
  says: the same signature offered for another user is refused
  for:
  - what
  - notes
- id: test-borrow
  call: '0x48ba574edf0bc4e2e40b529863aaa6a67c264e7c'
  fn: borrowOnBehalf(address,uint256,uint256,uint8,bytes32,bytes32)()
  args:
  - '0xea554efdb78936574cdd95c8debe8e9189aae9b8'
  - '3000000000000000000000'
  - '1800000000'
  - '27'
  - '0x0b37be5dca4e44ee190f833f107a4db6030271bacc83691f92895fe19034f741'
  - '0x080800dc2f8c15340eaa12c2c88d3acf8537ef5d877002d3fd87c2af84a4b6cf'
  from: '0x00000000000000000000000000000000000c0ffe'
  reverts_with: Exceeded credit limit
  override:
    '0x792fd88f4ddeda9f288ab52c84b42628f3bd6c09':
      code: '0x60206000f3'
    '0x48ba574edf0bc4e2e40b529863aaa6a67c264e7c':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x000000000000000000000000792fd88f4ddeda9f288ab52c84b42628f3bd6c09'
  says: a borrow signed by the test key passes the signature and the borrow controller and stops at its empty credit
  for:
  - evidence-2
  - evidence-3
  - notes
- id: test-borrow-wrong
  call: '0x48ba574edf0bc4e2e40b529863aaa6a67c264e7c'
  fn: borrowOnBehalf(address,uint256,uint256,uint8,bytes32,bytes32)()
  args:
  - '0x00000000000000000000000000000000000c0ffe'
  - '3000000000000000000000'
  - '1800000000'
  - '27'
  - '0x0b37be5dca4e44ee190f833f107a4db6030271bacc83691f92895fe19034f741'
  - '0x080800dc2f8c15340eaa12c2c88d3acf8537ef5d877002d3fd87c2af84a4b6cf'
  from: '0x00000000000000000000000000000000000c0ffe'
  reverts_with: INVALID_SIGNER
  override:
    '0x792fd88f4ddeda9f288ab52c84b42628f3bd6c09':
      code: '0x60206000f3'
    '0x48ba574edf0bc4e2e40b529863aaa6a67c264e7c':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x000000000000000000000000792fd88f4ddeda9f288ab52c84b42628f3bd6c09'
  says: the same borrow signature offered for another user is refused
  for:
  - what
  - notes
- id: withdraw-max
  source: '0x48ba574edf0bc4e2e40b529863aaa6a67c264e7c'
  file: Market.sol
  lines:
  - 589
  - 590
  has: require(recoveredAddress != address(0) && recoveredAddress == from, "INVALID_SIGNER"); withdrawInternal(from,
    msg.sender, getWithdrawalLimitInternal(from));
  says: withdrawMaxOnBehalf withdraws the named user's whole limit to the caller on the same check
  for:
  - notes
- id: test-withdraw-max
  call: '0x48ba574edf0bc4e2e40b529863aaa6a67c264e7c'
  fn: withdrawMaxOnBehalf(address,uint256,uint8,bytes32,bytes32)()
  args:
  - '0xea554efdb78936574cdd95c8debe8e9189aae9b8'
  - '1800000000'
  - '27'
  - '0x422d5a5d14ab1ed68f6ebe66ed3c47a10953f73ef5bc8e95b91e4cb9bd6d7b8a'
  - '0x01122c2ba14b9374129ef14e5537ed5b2685352efd3e131fc1053d14558a0095'
  from: '0x00000000000000000000000000000000000c0ffe'
  is: 0x
  override:
    '0x792fd88f4ddeda9f288ab52c84b42628f3bd6c09':
      code: '0x60206000f3'
    '0x48ba574edf0bc4e2e40b529863aaa6a67c264e7c':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x000000000000000000000000792fd88f4ddeda9f288ab52c84b42628f3bd6c09'
  says: a full withdrawal signed by the test key goes through with the stub escrow
  for:
  - notes
- id: limit-guard
  source: '0x48ba574edf0bc4e2e40b529863aaa6a67c264e7c'
  file: Market.sol
  line: 488
  has: require(limit >= amount, "Insufficient withdrawal limit");
  says: a withdrawal is capped by the user's withdrawal limit
  for:
  - notes
- id: deficit-guard
  source: '0x48ba574edf0bc4e2e40b529863aaa6a67c264e7c'
  file: Market.sol
  line: 489
  has: require(dbr.deficitOf(from) == 0
  says: a withdrawal needs the user to have no DBR deficit
  for:
  - notes
- id: pause-guard
  source: '0x48ba574edf0bc4e2e40b529863aaa6a67c264e7c'
  file: Market.sol
  line: 416
  has: require(!borrowPaused, "Borrowing is paused");
  says: borrowing stops while borrowPaused is set
  for:
  - notes
- id: paused
  call: '0x48ba574edf0bc4e2e40b529863aaa6a67c264e7c'
  fn: borrowPaused()(bool)
  is: 'false'
  says: borrowing is open at the block
  for:
  - evidence-3
  - notes
- id: pause-who
  source: '0x48ba574edf0bc4e2e40b529863aaa6a67c264e7c'
  file: Market.sol
  line: 240
  has: require(msg.sender == pauseGuardian || msg.sender == gov
  says: the pause guardian or governance can pause borrowing
  for:
  - notes
  - action
- id: unpause-who
  source: '0x48ba574edf0bc4e2e40b529863aaa6a67c264e7c'
  file: Market.sol
  line: 242
  has: require(msg.sender == gov, "Only governance can unpause");
  says: governance alone unpauses borrowing
  for:
  - notes
- id: gov
  call: '0x48ba574edf0bc4e2e40b529863aaa6a67c264e7c'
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
  call: '0x48ba574edf0bc4e2e40b529863aaa6a67c264e7c'
  fn: pauseGuardian()(address)
  is: '0xe3ed95e130ad9e15643f5a5f232a3dae980784cd'
  says: the pause guardian of the market
  for:
  - notes
- id: controller
  call: '0x48ba574edf0bc4e2e40b529863aaa6a67c264e7c'
  fn: borrowController()(address)
  is: '0x01eca33e20a4c379bd8a5361f896a7dd2bae4ce8'
  says: the borrow controller the market asks
  for:
  - notes
- id: daily-limit
  call: '0x01eca33e20a4c379bd8a5361f896a7dd2bae4ce8'
  fn: availableBorrowLimit(address)(uint256)
  args:
  - '0x48ba574edf0bc4e2e40b529863aaa6a67c264e7c'
  is: '2000000000000000000000000'
  says: what the market may still lend today
  for:
  - notes
- id: min-debt
  call: '0x01eca33e20a4c379bd8a5361f896a7dd2bae4ce8'
  fn: minDebts(address)(uint256)
  args:
  - '0x48ba574edf0bc4e2e40b529863aaa6a67c264e7c'
  is: '3000000000000000000000'
  says: the smallest debt the controller allows
  for:
  - notes
- id: dola-held
  call: '0x865377367054516e17014ccded1e7d814edc9ce4'
  fn: balanceOf(address)(uint256)
  args:
  - '0x48ba574edf0bc4e2e40b529863aaa6a67c264e7c'
  is: '1925458464553762752268586'
  says: the DOLA the market holds for borrowers
  for:
  - notes
- id: total-debt
  call: '0x48ba574edf0bc4e2e40b529863aaa6a67c264e7c'
  fn: totalDebt()(uint256)
  is: '67830083450689134623488'
  says: the debt booked in the market
  for:
  - notes
- id: collateral
  call: '0x48ba574edf0bc4e2e40b529863aaa6a67c264e7c'
  fn: collateral()(address)
  is: '0x2260fac5e5542a773aa44fbcfedf7c193bc2c599'
  says: the collateral token of the market
  for:
  - notes
- id: collateral-symbol
  call: '0x2260fac5e5542a773aa44fbcfedf7c193bc2c599'
  fn: symbol()(string)
  is: WBTC
  says: the collateral token's symbol
  for:
  - notes
- id: no-upgrade
  selector: '0x48ba574edf0bc4e2e40b529863aaa6a67c264e7c'
  fn: upgradeTo(address)
  absent: true
  says: the market has no upgrade function, so a fix is a new market
  for:
  - action
  - justification
- id: no-upgrade-call
  selector: '0x48ba574edf0bc4e2e40b529863aaa6a67c264e7c'
  fn: upgradeToAndCall(address,bytes)
  absent: true
  says: nor an upgrade-and-call function
  for:
  - action
  - justification
- id: deposit-escrow
  source: '0x48ba574edf0bc4e2e40b529863aaa6a67c264e7c'
  file: Market.sol
  line: 306
  has: collateral.transferFrom(msg.sender, address(escrow), amount);
  says: a deposit goes into the escrow of the user it is made for, so each escrow holds that user's own collateral
  for:
  - whose
  - notes
- id: value-fn
  source: '0x48ba574edf0bc4e2e40b529863aaa6a67c264e7c'
  file: Market.sol
  line: 341
  has: return collateralBalance * oracle.viewPrice(address(collateral), collateralFactorBps) / 1 ether;
  says: getCollateralValue prices a user's escrow balance at the market oracle's dollar price
  for:
  - notes
- id: escrow-value
  call: '0x0000000000000000000000000000000000005e55'
  data: '0x8406d17100000000000000000000000048ba574edf0bc4e2e40b529863aaa6a67c264e7c0000000000000000000000000000000000000000000000000000000000000040000000000000000000000000000000000000000000000000000000000000001b000000000000000000000000009295caab4611da42760d69db981b7ff0ef5f050000000000000000000000000e79368b079910b31e71ce1b2ae510461359128d000000000000000000000000154001a2f9f816389b2f6d9e07563ce0359d813d0000000000000000000000001b9cb67ce100d4e49e4f33bf8c846813b237e79200000000000000000000000034a7a276ed77c6fe866c75bbc8d79127c4e14a0900000000000000000000000036cc7b13029b5dee4034745fb4f24034f3f2ffc600000000000000000000000046529c318f2e861b816ebdf47913e19453be611e0000000000000000000000004cc47062a8c94550489fedebd7229a59a1b92ae000000000000000000000000052555b437eee8f55a7897b4e1f8fb3e7edb2b3440000000000000000000000005be9a4959308a0d0c7bc0870e319314d8d957dbb0000000000000000000000005e5d086781ec430e56bd4410b0af106b8629233900000000000000000000000062dfa6eba6a34e55c454894dd9b3e688f88cb09b00000000000000000000000066be2b7ec3c5524c2c741e9421714b39079969e400000000000000000000000069f5ef7b3f5bc2777e11a3042d8db692760ca43b0000000000000000000000007fb778baaa42d224ed6866334ed985f5d1105f3d000000000000000000000000875f90e4b0087770ba7225a7380ba1e4eb7f60660000000000000000000000009445e93057f3f5e3452ce50fc867b22a48b4d82a000000000000000000000000a6912c7a5f4e809fb1f1b08407d9370606c546a2000000000000000000000000b53d014ff74c58787649604002fc6af7f8d179d8000000000000000000000000bd8b192d2081b77e148095c08dcc719e61c2d826000000000000000000000000ca686974913389d42f3c5f61010503daccdb487a000000000000000000000000e58ed128325a33afd08e90187db0640619819413000000000000000000000000e837770fc477522360cf620bc15ba34cb9e4a6d0000000000000000000000000ebe2eb875eccfb50a99675420f58174ddf564cf7000000000000000000000000f1903b940a19349fd3bada1c00a5bf668e912a79000000000000000000000000f45b6f0d9858403df012c4113c033da107c1b498000000000000000000000000f6da9e9d73d7893223578d32a95d6d7de5522767'
  is: '0x000000000000000000000000000000000000000000002da7be534cb1ffb185a50000000000000000000000000000000000000000000000000000000000000000'
  override:
    '0x0000000000000000000000000000000000005e55':
      code: '0x608060405234801561000f575f80fd5b5060043610610029575f3560e01c80638406d1711461002d575b5f80fd5b61004061003b3660046101ad565b610059565b6040805192835260208301919091520160405180910390f35b5f805f5b83811015610189575f80876001600160a01b03166397904e428888868181106100885761008861022c565b905060200201602081019061009d9190610240565b6040516001600160a01b0390911660248201526044016040516020818303038152906040529060e01b6020820180516001600160e01b0383818316178352505050506040516100ec9190610260565b5f60405180830381855afa9150503d805f8114610124576040519150601f19603f3d011682016040523d82523d5f602084013e610129565b606091505b509150915081801561013c575080516020145b156101665780806020019051810190610155919061028c565b61015f90866102b7565b9450610174565b83610170816102d0565b9450505b50508080610181906102d0565b91505061005d565b50935093915050565b80356001600160a01b03811681146101a8575f80fd5b919050565b5f805f604084860312156101bf575f80fd5b6101c884610192565b9250602084013567ffffffffffffffff808211156101e4575f80fd5b818601915086601f8301126101f7575f80fd5b813581811115610205575f80fd5b8760208260051b8501011115610219575f80fd5b6020830194508093505050509250925092565b634e487b7160e01b5f52603260045260245ffd5b5f60208284031215610250575f80fd5b61025982610192565b9392505050565b5f82515f5b8181101561027f5760208186018101518583015201610265565b505f920191825250919050565b5f6020828403121561029c575f80fd5b5051919050565b634e487b7160e01b5f52601160045260245ffd5b808201808211156102ca576102ca6102a3565b92915050565b5f600182016102e1576102e16102a3565b506001019056fea2646970667358221220b57257cfb500123b5debad7a94785f8580a86a33b6b39df22057f96c4bbf0bc364736f6c63430008140033'
  says: 'an override view contract sums getCollateralValue over the 27 listed borrowers: $215,600, 0 calls failing'
  for:
  - whose
  - notes
- id: escrow-impl-fixed
  source: '0x48ba574edf0bc4e2e40b529863aaa6a67c264e7c'
  file: Market.sol
  line: 55
  has: address public immutable escrowImplementation;
  says: the escrow code every borrower's escrow clones is fixed when the market is deployed
  for:
  - justification
  - notes
- id: escrow-impl
  call: '0x48ba574edf0bc4e2e40b529863aaa6a67c264e7c'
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
  data: '0x8406d17100000000000000000000000048ba574edf0bc4e2e40b529863aaa6a67c264e7c0000000000000000000000000000000000000000000000000000000000000040000000000000000000000000000000000000000000000000000000000000000400000000000000000000000052555b437eee8f55a7897b4e1f8fb3e7edb2b344000000000000000000000000875f90e4b0087770ba7225a7380ba1e4eb7f60660000000000000000000000007fb778baaa42d224ed6866334ed985f5d1105f3d00000000000000000000000046529c318f2e861b816ebdf47913e19453be611e'
  is: '0x000000000000000000000000000000000000000000000000000000001218799d0000000000000000000000000000000000000000000000000000000000000000'
  override:
    '0x0000000000000000000000000000000000005e55':
      code: '0x608060405234801561000f575f80fd5b5060043610610029575f3560e01c80638406d1711461002d575b5f80fd5b61004061003b3660046101ad565b610059565b6040805192835260208301919091520160405180910390f35b5f805f5b83811015610189575f80876001600160a01b031663c74e6d808888868181106100885761008861022c565b905060200201602081019061009d9190610240565b6040516001600160a01b0390911660248201526044016040516020818303038152906040529060e01b6020820180516001600160e01b0383818316178352505050506040516100ec9190610260565b5f60405180830381855afa9150503d805f8114610124576040519150601f19603f3d011682016040523d82523d5f602084013e610129565b606091505b509150915081801561013c575080516020145b156101665780806020019051810190610155919061028c565b61015f90866102b7565b9450610174565b83610170816102d0565b9450505b50508080610181906102d0565b91505061005d565b50935093915050565b80356001600160a01b03811681146101a8575f80fd5b919050565b5f805f604084860312156101bf575f80fd5b6101c884610192565b9250602084013567ffffffffffffffff808211156101e4575f80fd5b818601915086601f8301126101f7575f80fd5b813581811115610205575f80fd5b8760208260051b8501011115610219575f80fd5b6020830194508093505050509250925092565b634e487b7160e01b5f52603260045260245ffd5b5f60208284031215610250575f80fd5b61025982610192565b9392505050565b5f82515f5b8181101561027f5760208186018101518583015201610265565b505f920191825250919050565b5f6020828403121561029c575f80fd5b5051919050565b634e487b7160e01b5f52601160045260245ffd5b808201808211156102ca576102ca6102a3565b92915050565b5f600182016102e1576102e16102a3565b506001019056fea2646970667358221220b57257cfb500123b5debad7a94785f8580a86a33b6b39df22057f96c4bbf0bc364736f6c63430008140033'
  says: an override view contract sums getWithdrawalLimit over the 4 listed borrowers without real code
  for:
  - what
  - notes
- id: reach-price
  call: '0xabe146cf570fd27ddd985895ce9b138a7110cce8'
  fn: viewPrice(address,uint256)(uint256)
  args:
  - '0x2260fac5e5542a773aa44fbcfedf7c193bc2c599'
  - 8500
  is: 447163156559164788350000000000000
  says: the oracle's price for the collateral at the block
  for:
  - what
  - notes
- id: code-5be9a495
  code: '0x5be9a4959308a0d0c7bc0870e319314d8d957dbb'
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
  note: "tools/verify_card.py, another model, from --prepare: withdrawOnBehalf/borrowOnBehalf accept only ecrecover == from (Market.sol:525,548,451,474), 1626ba7e absent, signed test calls pass; market and escrow impl have no upgrade path"
  claims: "9d1a81a59442952a789c272d0868b4158bed42b12eac4aaf957a2c35e2c37b18"
- who: "skylenet:T-01a2824c-d277-7730-9dc6-3e689894cfad, DeepSeek"
  date: 2026-12-17
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: withdrawOnBehalf/borrowOnBehalf check ecrecover == from only (no ERC-1271, no code check); market and escrow implementation not upgradeable; borrowing open; escrow value $215,600 over the listed borrowers, whose users."
  claims: "590664d4e1d6e9f892baed2be06226b4d79ee76e7445e5b3441daab3356b7064"
- who: "CPerezz:census-01a28342-StampA, Claude"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: withdrawOnBehalf/borrowOnBehalf accept ecrecover==user (Market.sol withdraw-from, borrow-fn), no 1271, test-key withdrawal passes, stated reach recomputes; PQ-19 card is another issue."
  claims: "71f546f84b70a7dea09225f4c5dd4994401b30d81906f38131aef4955f56361d"
related: []
---

## What happens

This market keeps each borrower's collateral in its own escrow. Whoever has a borrower's key can withdraw or borrow by signature, even after the account migrates. At the block that puts $135,756 within a forger's reach at once; the rest backs the borrowers' own debts.

## Evidence

- [withdrawOnBehalf](https://etherscan.io/address/0x48ba574edf0bc4e2e40b529863aaa6a67c264e7c#code) accepts the call when ecrecover returns the named user, then pays that user's collateral from its escrow to the caller.
- [borrowOnBehalf](https://etherscan.io/address/0x48ba574edf0bc4e2e40b529863aaa6a67c264e7c#code) books the debt to the named user and sends the market's DOLA to the caller.
- Borrowing is open in [this market](https://etherscan.io/address/0x48ba574edf0bc4e2e40b529863aaa6a67c264e7c), and a withdrawal signed by a test key goes through at block 26,640,000.

## Reviewer notes

### Mechanism

withdrawOnBehalf (Market.sol, line 522) hashes an EIP-712 message over the caller, the user, the amount, the user's nonce and a deadline, recovers its signer with ecrecover (line 525) and requires it to be the user named in the call (line 548). withdrawInternal then checks the user's withdrawal limit (line 488) and that the user has no DBR deficit (line 489), and pays the amount from the user's escrow to the caller (line 491). borrowOnBehalf (line 448) runs the same check (line 474) and calls borrowInternal, which checks borrowPaused (line 416), the borrow controller and the user's credit limit, books the debt to the user and sends the market's DOLA to the caller (line 425). withdrawMaxOnBehalf (line 564) runs the same check and withdraws the user's whole withdrawal limit to the caller. A holder of a borrower's key withdraws the collateral the debt does not need, or borrows up to the credit limit and keeps the DOLA while the borrower keeps the debt.

### Checks

- not a proxy: no DELEGATECALL opcode and no upgradeTo, upgradeToAndCall or upgrade selector
- Live: signed withdrawals and signed borrows are both open at the block; the controller allows 2,000,000 DOLA more today with a minimum debt of 3,000 DOLA.
- Governance is the timelock 0x926df14a23be491164dcf93f4c468a50ef659d5b with a delay of 172,800 seconds. The market has no upgrade function.
- Holdings at the block: the market holds about 1,925,458 DOLA to lend and books about 67,830 DOLA of debt; borrowers' WBTC collateral (0x2260fac5e5542a773aa44fbcfedf7c193bc2c599) sits in their escrows, not at this address.

- Escrows: the 27 borrowers of this market's CreateEscrow events hold at least $215,600 of their own collateral at the oracle's price (escrow-value).
- Within reach at the block: a forged signature pays at most what the debt doesn't need (getWithdrawalLimit). Over the four borrowers with collateral whose own key can sign, an EIP-7702 account included, that is 3.0359 WBTC, $135,756 at the oracle's price. Each was withdrawn with a forged signature in a read-only run; another key's signature was refused. Repaying their 67,830 DOLA of debt first would free the other $79,800. One of them first needs 0.3 DBR, which anyone can send. One borrower with real code holds $45; ecrecover can't return such an address.
- The escrow implementation 0xc060…010f is immutable here and has no upgrade function, so nobody can change the check or move existing escrows.

### History

- 2026-12-17: scaffolded by tools/new_finding.py at block 26640000.
- 2026-12-17: judgment written for #3208.
- 2026-12-17: re-rated MEDIUM to HIGH for #3240 (step 2): nobody can change the verification or route existing escrows, and borrowers' own collateral stays forgeable after they migrate. value.basis set to escrow.
- 2026-12-26: #5330: the harm run for each borrower; the card now gives what a forger reaches at once. HIGH stands. value.usd stays what the escrows hold (the lead, #209, 2026-12-26).
