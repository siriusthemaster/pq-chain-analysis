---
id: market-27b6c301-on-behalf-signature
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
  address: '0x27b6c301fd441f3345d61b7a4245e1f823c3f9c4'
  name: Market
  project: null
  label: null
  code: verified
  code_url: https://etherscan.io/address/0x27b6c301fd441f3345d61b7a4245e1f823c3f9c4#code
  proxy_of: null
  copies: 1
  family: null
  upgradeable: 'no'
  admin: null
value:
  usd: 184241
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
  code: '0x27b6c301fd441f3345d61b7a4245e1f823c3f9c4'
  is: contract
  bytes: 13108
  says: the market is a contract of 13,108 bytes at the block
  for:
  - notes
- id: withdraw-fn
  source: '0x27b6c301fd441f3345d61b7a4245e1f823c3f9c4'
  file: src/Market.sol
  line: 482
  has: function withdrawOnBehalf(address from, uint amount, uint deadline, uint8 v, bytes32 r, bytes32 s) public
    {
  says: withdrawOnBehalf takes a user, an amount and an ECDSA signature
  for:
  - what
  - evidence-1
- id: withdraw-recover
  source: '0x27b6c301fd441f3345d61b7a4245e1f823c3f9c4'
  file: src/Market.sol
  line: 485
  has: address recoveredAddress = ecrecover(
  says: withdrawOnBehalf recovers the signer with ecrecover
  for:
  - what
  - evidence-1
  - justification
- id: withdraw-from
  source: '0x27b6c301fd441f3345d61b7a4245e1f823c3f9c4'
  file: src/Market.sol
  lines:
  - 508
  - 509
  has: require(recoveredAddress != address(0) && recoveredAddress == from, "INVALID_SIGNER"); withdrawInternal(from,
    msg.sender, amount);
  says: the recovered signer must be the named user, and the withdrawal goes to the caller
  for:
  - what
  - evidence-1
  - justification
- id: pay-caller
  source: '0x27b6c301fd441f3345d61b7a4245e1f823c3f9c4'
  file: src/Market.sol
  line: 451
  has: escrow.pay(to, amount);
  says: withdrawInternal pays from the user's escrow to the given recipient
  for:
  - what
  - evidence-1
- id: borrow-fn
  source: '0x27b6c301fd441f3345d61b7a4245e1f823c3f9c4'
  file: src/Market.sol
  lines:
  - 434
  - 435
  has: require(recoveredAddress != address(0) && recoveredAddress == from, "INVALID_SIGNER"); borrowInternal(from,
    msg.sender, amount);
  says: borrowOnBehalf accepts the named user's ECDSA signature and borrows for that user to the caller
  for:
  - what
  - evidence-2
  - justification
- id: borrow-recover
  source: '0x27b6c301fd441f3345d61b7a4245e1f823c3f9c4'
  file: src/Market.sol
  line: 411
  has: address recoveredAddress = ecrecover(
  says: borrowOnBehalf recovers the signer with ecrecover
  for:
  - what
  - evidence-2
- id: dola-to-caller
  source: '0x27b6c301fd441f3345d61b7a4245e1f823c3f9c4'
  file: src/Market.sol
  line: 385
  has: dola.transfer(to, amount);
  says: borrowInternal sends the market's DOLA to the recipient
  for:
  - what
  - evidence-2
- id: no-1271
  bytecode: '0x27b6c301fd441f3345d61b7a4245e1f823c3f9c4'
  has: 1626ba7e
  absent: true
  says: the code holds no ERC-1271 isValidSignature selector
  for:
  - what
  - justification
- id: test-withdraw
  call: '0x27b6c301fd441f3345d61b7a4245e1f823c3f9c4'
  fn: withdrawOnBehalf(address,uint256,uint256,uint8,bytes32,bytes32)()
  args:
  - '0xea554efdb78936574cdd95c8debe8e9189aae9b8'
  - '0'
  - '1800000000'
  - '28'
  - '0x0351d9a35051bd23baae2427c266177844cd18f130fc0ec4ddb294abbc487e9e'
  - '0x0164be697d9f309f193b51e78871c213fc804efdce182cc1045a1a3ee28a939b'
  from: '0x00000000000000000000000000000000000c0ffe'
  is: 0x
  override:
    '0xf2bf3cf62755730f660f87151755c931a6fd4e9f':
      code: '0x60206000f3'
    '0x27b6c301fd441f3345d61b7a4245e1f823c3f9c4':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x000000000000000000000000f2bf3cf62755730f660f87151755c931a6fd4e9f'
  says: a withdrawal signed by a test key for its own address goes through, with a stub escrow for that address
  for:
  - what
  - evidence-3
  - notes
- id: test-withdraw-wrong
  call: '0x27b6c301fd441f3345d61b7a4245e1f823c3f9c4'
  fn: withdrawOnBehalf(address,uint256,uint256,uint8,bytes32,bytes32)()
  args:
  - '0x00000000000000000000000000000000000c0ffe'
  - '0'
  - '1800000000'
  - '28'
  - '0x0351d9a35051bd23baae2427c266177844cd18f130fc0ec4ddb294abbc487e9e'
  - '0x0164be697d9f309f193b51e78871c213fc804efdce182cc1045a1a3ee28a939b'
  from: '0x00000000000000000000000000000000000c0ffe'
  reverts_with: INVALID_SIGNER
  override:
    '0xf2bf3cf62755730f660f87151755c931a6fd4e9f':
      code: '0x60206000f3'
    '0x27b6c301fd441f3345d61b7a4245e1f823c3f9c4':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x000000000000000000000000f2bf3cf62755730f660f87151755c931a6fd4e9f'
  says: the same signature offered for another user is refused
  for:
  - what
  - notes
- id: test-borrow
  call: '0x27b6c301fd441f3345d61b7a4245e1f823c3f9c4'
  fn: borrowOnBehalf(address,uint256,uint256,uint8,bytes32,bytes32)()
  args:
  - '0xea554efdb78936574cdd95c8debe8e9189aae9b8'
  - '3000000000000000000000'
  - '1800000000'
  - '27'
  - '0xb5c7eddcf0acaebe27a639db01aad00a0bcebac34e8f82cf053fc66aabc7e14b'
  - '0x6521b98975cb1648639b153c15f365c652249ed2ae9d18b90d9413355dcf276b'
  from: '0x00000000000000000000000000000000000c0ffe'
  reverts_with: Exceeded credit limit
  override:
    '0xf2bf3cf62755730f660f87151755c931a6fd4e9f':
      code: '0x60206000f3'
    '0x27b6c301fd441f3345d61b7a4245e1f823c3f9c4':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x000000000000000000000000f2bf3cf62755730f660f87151755c931a6fd4e9f'
  says: a borrow signed by the test key passes the signature and the borrow controller and stops at its empty credit
  for:
  - evidence-2
  - evidence-3
  - notes
- id: test-borrow-wrong
  call: '0x27b6c301fd441f3345d61b7a4245e1f823c3f9c4'
  fn: borrowOnBehalf(address,uint256,uint256,uint8,bytes32,bytes32)()
  args:
  - '0x00000000000000000000000000000000000c0ffe'
  - '3000000000000000000000'
  - '1800000000'
  - '27'
  - '0xb5c7eddcf0acaebe27a639db01aad00a0bcebac34e8f82cf053fc66aabc7e14b'
  - '0x6521b98975cb1648639b153c15f365c652249ed2ae9d18b90d9413355dcf276b'
  from: '0x00000000000000000000000000000000000c0ffe'
  reverts_with: INVALID_SIGNER
  override:
    '0xf2bf3cf62755730f660f87151755c931a6fd4e9f':
      code: '0x60206000f3'
    '0x27b6c301fd441f3345d61b7a4245e1f823c3f9c4':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x000000000000000000000000f2bf3cf62755730f660f87151755c931a6fd4e9f'
  says: the same borrow signature offered for another user is refused
  for:
  - what
  - notes
- id: withdraw-max
  source: '0x27b6c301fd441f3345d61b7a4245e1f823c3f9c4'
  file: src/Market.sol
  lines:
  - 549
  - 550
  has: require(recoveredAddress != address(0) && recoveredAddress == from, "INVALID_SIGNER"); withdrawInternal(from,
    msg.sender, getWithdrawalLimitInternal(from));
  says: withdrawMaxOnBehalf withdraws the named user's whole limit to the caller on the same check
  for:
  - notes
- id: test-withdraw-max
  call: '0x27b6c301fd441f3345d61b7a4245e1f823c3f9c4'
  fn: withdrawMaxOnBehalf(address,uint256,uint8,bytes32,bytes32)()
  args:
  - '0xea554efdb78936574cdd95c8debe8e9189aae9b8'
  - '1800000000'
  - '28'
  - '0xc6b621f1b862b9fc24289bc121eca149fd44fd3d31eb8d768b3c945d1c624934'
  - '0x722d2665e944fb36003d5f1a7cc21dba5aa12069a2099c75f5bdb7cc579988f6'
  from: '0x00000000000000000000000000000000000c0ffe'
  is: 0x
  override:
    '0xf2bf3cf62755730f660f87151755c931a6fd4e9f':
      code: '0x60206000f3'
    '0x27b6c301fd441f3345d61b7a4245e1f823c3f9c4':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x000000000000000000000000f2bf3cf62755730f660f87151755c931a6fd4e9f'
  says: a full withdrawal signed by the test key goes through with the stub escrow
  for:
  - notes
- id: limit-guard
  source: '0x27b6c301fd441f3345d61b7a4245e1f823c3f9c4'
  file: src/Market.sol
  line: 448
  has: require(limit >= amount, "Insufficient withdrawal limit");
  says: a withdrawal is capped by the user's withdrawal limit
  for:
  - notes
- id: deficit-guard
  source: '0x27b6c301fd441f3345d61b7a4245e1f823c3f9c4'
  file: src/Market.sol
  line: 449
  has: require(dbr.deficitOf(from) == 0
  says: a withdrawal needs the user to have no DBR deficit
  for:
  - notes
- id: pause-guard
  source: '0x27b6c301fd441f3345d61b7a4245e1f823c3f9c4'
  file: src/Market.sol
  line: 376
  has: require(!borrowPaused, "Borrowing is paused");
  says: borrowing stops while borrowPaused is set
  for:
  - notes
- id: paused
  call: '0x27b6c301fd441f3345d61b7a4245e1f823c3f9c4'
  fn: borrowPaused()(bool)
  is: 'false'
  says: borrowing is open at the block
  for:
  - evidence-3
  - notes
- id: pause-who
  source: '0x27b6c301fd441f3345d61b7a4245e1f823c3f9c4'
  file: src/Market.sol
  line: 200
  has: require(msg.sender == pauseGuardian || msg.sender == gov
  says: the pause guardian or governance can pause borrowing
  for:
  - notes
  - action
- id: unpause-who
  source: '0x27b6c301fd441f3345d61b7a4245e1f823c3f9c4'
  file: src/Market.sol
  line: 202
  has: require(msg.sender == gov, "Only governance can unpause");
  says: governance alone unpauses borrowing
  for:
  - notes
- id: gov
  call: '0x27b6c301fd441f3345d61b7a4245e1f823c3f9c4'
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
  call: '0x27b6c301fd441f3345d61b7a4245e1f823c3f9c4'
  fn: pauseGuardian()(address)
  is: '0xe3ed95e130ad9e15643f5a5f232a3dae980784cd'
  says: the pause guardian of the market
  for:
  - notes
- id: controller
  call: '0x27b6c301fd441f3345d61b7a4245e1f823c3f9c4'
  fn: borrowController()(address)
  is: '0x01eca33e20a4c379bd8a5361f896a7dd2bae4ce8'
  says: the borrow controller the market asks
  for:
  - notes
- id: daily-limit
  call: '0x01eca33e20a4c379bd8a5361f896a7dd2bae4ce8'
  fn: availableBorrowLimit(address)(uint256)
  args:
  - '0x27b6c301fd441f3345d61b7a4245e1f823c3f9c4'
  is: '50000000000000000000000'
  says: what the market may still lend today
  for:
  - notes
- id: min-debt
  call: '0x01eca33e20a4c379bd8a5361f896a7dd2bae4ce8'
  fn: minDebts(address)(uint256)
  args:
  - '0x27b6c301fd441f3345d61b7a4245e1f823c3f9c4'
  is: '3000000000000000000000'
  says: the smallest debt the controller allows
  for:
  - notes
- id: dola-held
  call: '0x865377367054516e17014ccded1e7d814edc9ce4'
  fn: balanceOf(address)(uint256)
  args:
  - '0x27b6c301fd441f3345d61b7a4245e1f823c3f9c4'
  is: '34661091401395098250585'
  says: the DOLA the market holds for borrowers
  for:
  - notes
- id: total-debt
  call: '0x27b6c301fd441f3345d61b7a4245e1f823c3f9c4'
  fn: totalDebt()(uint256)
  is: '57013726466911296316745'
  says: the debt booked in the market
  for:
  - notes
- id: collateral
  call: '0x27b6c301fd441f3345d61b7a4245e1f823c3f9c4'
  fn: collateral()(address)
  is: '0x27b5739e22ad9033bcbf192059122d163b60349d'
  says: the collateral token of the market
  for:
  - notes
- id: collateral-symbol
  call: '0x27b5739e22ad9033bcbf192059122d163b60349d'
  fn: symbol()(string)
  is: yvyCRV
  says: the collateral token's symbol
  for:
  - notes
- id: no-upgrade
  selector: '0x27b6c301fd441f3345d61b7a4245e1f823c3f9c4'
  fn: upgradeTo(address)
  absent: true
  says: the market has no upgrade function, so a fix is a new market
  for:
  - action
  - justification
- id: no-upgrade-call
  selector: '0x27b6c301fd441f3345d61b7a4245e1f823c3f9c4'
  fn: upgradeToAndCall(address,bytes)
  absent: true
  says: nor an upgrade-and-call function
  for:
  - action
  - justification
- id: deposit-escrow
  source: '0x27b6c301fd441f3345d61b7a4245e1f823c3f9c4'
  file: src/Market.sol
  line: 266
  has: collateral.transferFrom(msg.sender, address(escrow), amount);
  says: a deposit goes into the escrow of the user it is made for, so each escrow holds that user's own collateral
  for:
  - whose
  - notes
- id: value-fn
  source: '0x27b6c301fd441f3345d61b7a4245e1f823c3f9c4'
  file: src/Market.sol
  line: 301
  has: return collateralBalance * oracle.viewPrice(address(collateral), collateralFactorBps) / 1 ether;
  says: getCollateralValue prices a user's escrow balance at the market oracle's dollar price
  for:
  - notes
- id: escrow-value
  call: '0x0000000000000000000000000000000000005e55'
  data: '0x8406d17100000000000000000000000027b6c301fd441f3345d61b7a4245e1f823c3f9c40000000000000000000000000000000000000000000000000000000000000040000000000000000000000000000000000000000000000000000000000000001500000000000000000000000011de80492bad37366f6e982c178c64cc16738e140000000000000000000000001a31c94f97c649bc2a8adbceb54d1f4a075be4b100000000000000000000000020a685f4915c9801313e07bf43a9a4c1eb80aadc00000000000000000000000024f84bd39d4092f4c5e449ddf5f1d913210c5691000000000000000000000000305d1239e09103efed3f8a0e5e3770345ced81d6000000000000000000000000387acb7f56a6f29137a21d7eb755a3f638cab45b00000000000000000000000039415255619783a2e71fcf7d8f708a951d92e1b60000000000000000000000007a16ff8270133f063aab6c9977183d9e728354280000000000000000000000007ac06e1e8fe2d4243bad5fdbe624b5a7128639080000000000000000000000007bdfe11c4981dd4c33e1aa62457b8773253791b30000000000000000000000008061199a31983a077e691c08b2263a4cf5c240930000000000000000000000009c0d1f4a029c46265831d120dee9cdc72f0ab3c3000000000000000000000000a2b2be181d4cc8db35911ff4de753fb7f2fc80c1000000000000000000000000b6af7c04f67b5eb61f0dc7ac4a760888ec3e3887000000000000000000000000c1671c9efc9a2ecc347238bea054fc6d1c6c28f9000000000000000000000000d2bc4e7ecfa4ec39069623854cd114dcd8771b84000000000000000000000000e099941328548b69c9a9aa492eea08498d88b8f6000000000000000000000000e32a8cf93af8661ec4708ef627b255801184ad2f000000000000000000000000e7aeb97a47bbfd2a847eef30958fb11350967d4c000000000000000000000000e81b85cd6903deccfea9c4d3fa87d29bf02e5cc0000000000000000000000000fb2a4e6e2aa6fb965acbcf59e4cc51a751642dcd'
  is: '0x000000000000000000000000000000000000000000002703bc074060480ced4b0000000000000000000000000000000000000000000000000000000000000000'
  override:
    '0x0000000000000000000000000000000000005e55':
      code: '0x608060405234801561000f575f80fd5b5060043610610029575f3560e01c80638406d1711461002d575b5f80fd5b61004061003b3660046101ad565b610059565b6040805192835260208301919091520160405180910390f35b5f805f5b83811015610189575f80876001600160a01b03166397904e428888868181106100885761008861022c565b905060200201602081019061009d9190610240565b6040516001600160a01b0390911660248201526044016040516020818303038152906040529060e01b6020820180516001600160e01b0383818316178352505050506040516100ec9190610260565b5f60405180830381855afa9150503d805f8114610124576040519150601f19603f3d011682016040523d82523d5f602084013e610129565b606091505b509150915081801561013c575080516020145b156101665780806020019051810190610155919061028c565b61015f90866102b7565b9450610174565b83610170816102d0565b9450505b50508080610181906102d0565b91505061005d565b50935093915050565b80356001600160a01b03811681146101a8575f80fd5b919050565b5f805f604084860312156101bf575f80fd5b6101c884610192565b9250602084013567ffffffffffffffff808211156101e4575f80fd5b818601915086601f8301126101f7575f80fd5b813581811115610205575f80fd5b8760208260051b8501011115610219575f80fd5b6020830194508093505050509250925092565b634e487b7160e01b5f52603260045260245ffd5b5f60208284031215610250575f80fd5b61025982610192565b9392505050565b5f82515f5b8181101561027f5760208186018101518583015201610265565b505f920191825250919050565b5f6020828403121561029c575f80fd5b5051919050565b634e487b7160e01b5f52601160045260245ffd5b808201808211156102ca576102ca6102a3565b92915050565b5f600182016102e1576102e16102a3565b506001019056fea2646970667358221220b57257cfb500123b5debad7a94785f8580a86a33b6b39df22057f96c4bbf0bc364736f6c63430008140033'
  says: 'an override view contract sums getCollateralValue over the 21 listed borrowers: $184,241, 0 calls failing'
  for:
  - whose
  - notes
- id: escrow-impl-fixed
  source: '0x27b6c301fd441f3345d61b7a4245e1f823c3f9c4'
  file: src/Market.sol
  line: 15
  has: address public immutable escrowImplementation;
  says: the escrow code every borrower's escrow clones is fixed when the market is deployed
  for:
  - justification
  - notes
- id: escrow-impl
  call: '0x27b6c301fd441f3345d61b7a4245e1f823c3f9c4'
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
  data: '0x8406d17100000000000000000000000027b6c301fd441f3345d61b7a4245e1f823c3f9c400000000000000000000000000000000000000000000000000000000000000400000000000000000000000000000000000000000000000000000000000000004000000000000000000000000d2bc4e7ecfa4ec39069623854cd114dcd8771b840000000000000000000000001a31c94f97c649bc2a8adbceb54d1f4a075be4b100000000000000000000000020a685f4915c9801313e07bf43a9a4c1eb80aadc0000000000000000000000007ac06e1e8fe2d4243bad5fdbe624b5a712863908'
  is: '0x000000000000000000000000000000000000000000004a4744b594894b8935380000000000000000000000000000000000000000000000000000000000000000'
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
  - '0x27b5739e22ad9033bcbf192059122d163b60349d'
  - 4800
  is: 186625493614195408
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
  note: "tools/verify_card.py, another model, from --prepare: withdrawOnBehalf/borrowOnBehalf accept only ecrecover == from (Market.sol:508,434), no 1271 selector; signed withdrawal passes; borrowPaused false; market and escrow impl not upgradeable"
  claims: "c0d8f5aace82c28ac9e835ceccd9ad8d4d4bf54d94754fdfba13ea58aac159a4"
- who: "skylenet:T-01a2824c-d277-7730-9dc6-3e689894cfad, DeepSeek"
  date: 2026-12-17
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: withdrawOnBehalf/borrowOnBehalf check ecrecover == from only (no ERC-1271, no code check); market and escrow implementation not upgradeable; borrowing open; escrow value $184,241 over the listed borrowers, whose users."
  claims: "866fd95556ae3300cc8733a2a56c82e93f5492fc3d0922c45d5037886f1704ef"
- who: "CPerezz:census-01a28342-StampA, Claude"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: withdrawOnBehalf/borrowOnBehalf accept ecrecover==user (Market.sol withdraw-from, borrow-fn), no 1271, test-key withdrawal passes, stated reach recomputes; PQ-19 card is another issue."
  claims: "7565903c6ec03a112f35822643cdb04d295158704125ba6eeec59fc67541135a"
related:
- market-27b6c301-signed-shortcut-lost
---

## What happens

This market keeps each borrower's collateral in its own escrow. Whoever has a borrower's key can withdraw or borrow by signature, even after the account migrates. At the block that puts $65,463 within a forger's reach at once; the rest backs the borrowers' own debts.

## Evidence

- [withdrawOnBehalf](https://etherscan.io/address/0x27b6c301fd441f3345d61b7a4245e1f823c3f9c4#code) accepts the call when ecrecover returns the named user, then pays that user's collateral from its escrow to the caller.
- [borrowOnBehalf](https://etherscan.io/address/0x27b6c301fd441f3345d61b7a4245e1f823c3f9c4#code) books the debt to the named user and sends the market's DOLA to the caller.
- Borrowing is open in [this market](https://etherscan.io/address/0x27b6c301fd441f3345d61b7a4245e1f823c3f9c4), and a withdrawal signed by a test key goes through at block 26,640,000.

## Reviewer notes

### Mechanism

withdrawOnBehalf (src/Market.sol, line 482) hashes an EIP-712 message over the caller, the user, the amount, the user's nonce and a deadline, recovers its signer with ecrecover (line 485) and requires it to be the user named in the call (line 508). withdrawInternal then checks the user's withdrawal limit (line 448) and that the user has no DBR deficit (line 449), and pays the amount from the user's escrow to the caller (line 451). borrowOnBehalf (line 408) runs the same check (line 434) and calls borrowInternal, which checks borrowPaused (line 376), the borrow controller and the user's credit limit, books the debt to the user and sends the market's DOLA to the caller (line 385). withdrawMaxOnBehalf (line 524) runs the same check and withdraws the user's whole withdrawal limit to the caller. A holder of a borrower's key withdraws the collateral the debt does not need, or borrows up to the credit limit and keeps the DOLA while the borrower keeps the debt.

### Checks

- not a proxy: no DELEGATECALL opcode and no upgradeTo, upgradeToAndCall or upgrade selector
- Live: signed withdrawals and signed borrows are both open at the block; the controller allows 50,000 DOLA more today with a minimum debt of 3,000 DOLA.
- Governance is the timelock 0x926df14a23be491164dcf93f4c468a50ef659d5b with a delay of 172,800 seconds; the pause guardian 0xe3ed95e130ad9e15643f5a5f232a3dae980784cd can pause borrowing, governance alone unpauses. The market has no upgrade function.
- Holdings at the block: the market holds about 34,661 DOLA to lend and books about 57,014 DOLA of debt; borrowers' yvyCRV collateral (0x27b5739e22ad9033bcbf192059122d163b60349d) sits in their escrows, not at this address.

- Escrows: the 21 borrowers of this market's CreateEscrow events hold at least $184,241 of their own collateral at the oracle's price (escrow-value).
- Within reach at the block: a forged signature pays at most what the debt doesn't need (getWithdrawalLimit). Over the four borrowers with collateral whose own key can sign, an EIP-7702 account included, that is 350,769.7896 yvyCRV, $65,463 at the oracle's price. Each was withdrawn with a forged signature in a read-only run; another key's signature was refused. Repaying their 57,014 DOLA of debt first would free the other $118,779.
- The escrow implementation 0xc060…010f is immutable here and has no upgrade function, so nobody can change the check or move existing escrows.

### History

- 2026-12-17: scaffolded by tools/new_finding.py at block 26640000.
- 2026-12-17: judgment written for #3208.
- 2026-12-17: re-rated MEDIUM to HIGH for #3240 (step 2): nobody can change the verification or route existing escrows, and borrowers' own collateral stays forgeable after they migrate. value.basis set to escrow.
- 2026-12-26: #5330: the harm run for each borrower; the card now gives what a forger reaches at once. HIGH stands. value.usd stays what the escrows hold (the lead, #209, 2026-12-26).
