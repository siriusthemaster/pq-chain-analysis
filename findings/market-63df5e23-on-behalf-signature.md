---
id: market-63df5e23-on-behalf-signature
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
  address: '0x63df5e23db45a2066508318f172ba45b9cd37035'
  name: Market
  project: null
  label: null
  code: verified
  code_url: https://etherscan.io/address/0x63df5e23db45a2066508318f172ba45b9cd37035#code
  proxy_of: null
  copies: 1
  family: null
  upgradeable: 'no'
  admin: null
value:
  usd: 75726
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
  code: '0x63df5e23db45a2066508318f172ba45b9cd37035'
  is: contract
  bytes: 12482
  says: the market is a contract of 12,482 bytes at the block
  for:
  - notes
- id: withdraw-fn
  source: '0x63df5e23db45a2066508318f172ba45b9cd37035'
  file: Market.sol
  line: 500
  has: function withdrawOnBehalf(address from, uint amount, uint deadline, uint8 v, bytes32 r, bytes32 s) public
    {
  says: withdrawOnBehalf takes a user, an amount and an ECDSA signature
  for:
  - what
  - evidence-1
- id: withdraw-recover
  source: '0x63df5e23db45a2066508318f172ba45b9cd37035'
  file: Market.sol
  line: 503
  has: address recoveredAddress = ecrecover(
  says: withdrawOnBehalf recovers the signer with ecrecover
  for:
  - what
  - evidence-1
  - justification
- id: withdraw-from
  source: '0x63df5e23db45a2066508318f172ba45b9cd37035'
  file: Market.sol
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
  source: '0x63df5e23db45a2066508318f172ba45b9cd37035'
  file: Market.sol
  line: 478
  has: escrow.pay(to, amount);
  says: withdrawInternal pays from the user's escrow to the given recipient
  for:
  - what
  - evidence-1
- id: borrow-fn
  source: '0x63df5e23db45a2066508318f172ba45b9cd37035'
  file: Market.sol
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
  source: '0x63df5e23db45a2066508318f172ba45b9cd37035'
  file: Market.sol
  line: 438
  has: address recoveredAddress = ecrecover(
  says: borrowOnBehalf recovers the signer with ecrecover
  for:
  - what
  - evidence-2
- id: dola-to-caller
  source: '0x63df5e23db45a2066508318f172ba45b9cd37035'
  file: Market.sol
  line: 412
  has: dola.transfer(to, amount);
  says: borrowInternal sends the market's DOLA to the recipient
  for:
  - what
  - evidence-2
- id: no-1271
  bytecode: '0x63df5e23db45a2066508318f172ba45b9cd37035'
  has: 1626ba7e
  absent: true
  says: the code holds no ERC-1271 isValidSignature selector
  for:
  - what
  - justification
- id: test-withdraw
  call: '0x63df5e23db45a2066508318f172ba45b9cd37035'
  fn: withdrawOnBehalf(address,uint256,uint256,uint8,bytes32,bytes32)()
  args:
  - '0xea554efdb78936574cdd95c8debe8e9189aae9b8'
  - '0'
  - '1800000000'
  - '27'
  - '0x322c3f4ace0e55044ba155c9742d88844ac41f5df82eed540b507159ac0f3521'
  - '0x48abb0b592cddc7f818a1cfc25912ae44d61dcd48d727da4794809a791be9c35'
  from: '0x00000000000000000000000000000000000c0ffe'
  is: 0x
  override:
    '0x44476900829838e1af5f693064b742ad67b9a0c8':
      code: '0x60206000f3'
    '0x63df5e23db45a2066508318f172ba45b9cd37035':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x00000000000000000000000044476900829838e1af5f693064b742ad67b9a0c8'
  says: a withdrawal signed by a test key for its own address goes through, with a stub escrow for that address
  for:
  - what
  - evidence-3
  - notes
- id: test-withdraw-wrong
  call: '0x63df5e23db45a2066508318f172ba45b9cd37035'
  fn: withdrawOnBehalf(address,uint256,uint256,uint8,bytes32,bytes32)()
  args:
  - '0x00000000000000000000000000000000000c0ffe'
  - '0'
  - '1800000000'
  - '27'
  - '0x322c3f4ace0e55044ba155c9742d88844ac41f5df82eed540b507159ac0f3521'
  - '0x48abb0b592cddc7f818a1cfc25912ae44d61dcd48d727da4794809a791be9c35'
  from: '0x00000000000000000000000000000000000c0ffe'
  reverts_with: INVALID_SIGNER
  override:
    '0x44476900829838e1af5f693064b742ad67b9a0c8':
      code: '0x60206000f3'
    '0x63df5e23db45a2066508318f172ba45b9cd37035':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x00000000000000000000000044476900829838e1af5f693064b742ad67b9a0c8'
  says: the same signature offered for another user is refused
  for:
  - what
  - notes
- id: test-borrow
  call: '0x63df5e23db45a2066508318f172ba45b9cd37035'
  fn: borrowOnBehalf(address,uint256,uint256,uint8,bytes32,bytes32)()
  args:
  - '0xea554efdb78936574cdd95c8debe8e9189aae9b8'
  - '3000000000000000000000'
  - '1800000000'
  - '27'
  - '0x28c00d6729ae2354ba2764f788d5cc928fd4e216b0b7510627f128f7ff61a1f2'
  - '0x4da2462111eab802c7792aa2bedec99e43b95d22200a9a4cea925b661261f298'
  from: '0x00000000000000000000000000000000000c0ffe'
  reverts_with: Exceeded credit limit
  override:
    '0x44476900829838e1af5f693064b742ad67b9a0c8':
      code: '0x60206000f3'
    '0x63df5e23db45a2066508318f172ba45b9cd37035':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x00000000000000000000000044476900829838e1af5f693064b742ad67b9a0c8'
  says: a borrow signed by the test key passes the signature and the borrow controller and stops at its empty credit
  for:
  - evidence-2
  - evidence-3
  - notes
- id: test-borrow-wrong
  call: '0x63df5e23db45a2066508318f172ba45b9cd37035'
  fn: borrowOnBehalf(address,uint256,uint256,uint8,bytes32,bytes32)()
  args:
  - '0x00000000000000000000000000000000000c0ffe'
  - '3000000000000000000000'
  - '1800000000'
  - '27'
  - '0x28c00d6729ae2354ba2764f788d5cc928fd4e216b0b7510627f128f7ff61a1f2'
  - '0x4da2462111eab802c7792aa2bedec99e43b95d22200a9a4cea925b661261f298'
  from: '0x00000000000000000000000000000000000c0ffe'
  reverts_with: INVALID_SIGNER
  override:
    '0x44476900829838e1af5f693064b742ad67b9a0c8':
      code: '0x60206000f3'
    '0x63df5e23db45a2066508318f172ba45b9cd37035':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x00000000000000000000000044476900829838e1af5f693064b742ad67b9a0c8'
  says: the same borrow signature offered for another user is refused
  for:
  - what
  - notes
- id: limit-guard
  source: '0x63df5e23db45a2066508318f172ba45b9cd37035'
  file: Market.sol
  line: 475
  has: require(limit >= amount, "Insufficient withdrawal limit");
  says: a withdrawal is capped by the user's withdrawal limit
  for:
  - notes
- id: deficit-guard
  source: '0x63df5e23db45a2066508318f172ba45b9cd37035'
  file: Market.sol
  line: 476
  has: require(dbr.deficitOf(from) == 0
  says: a withdrawal needs the user to have no DBR deficit
  for:
  - notes
- id: pause-guard
  source: '0x63df5e23db45a2066508318f172ba45b9cd37035'
  file: Market.sol
  line: 403
  has: require(!borrowPaused, "Borrowing is paused");
  says: borrowing stops while borrowPaused is set
  for:
  - notes
- id: paused
  call: '0x63df5e23db45a2066508318f172ba45b9cd37035'
  fn: borrowPaused()(bool)
  is: 'false'
  says: borrowing is open at the block
  for:
  - evidence-3
  - notes
- id: pause-who
  source: '0x63df5e23db45a2066508318f172ba45b9cd37035'
  file: Market.sol
  line: 227
  has: require(msg.sender == pauseGuardian || msg.sender == gov
  says: the pause guardian or governance can pause borrowing
  for:
  - notes
  - action
- id: unpause-who
  source: '0x63df5e23db45a2066508318f172ba45b9cd37035'
  file: Market.sol
  line: 229
  has: require(msg.sender == gov, "Only governance can unpause");
  says: governance alone unpauses borrowing
  for:
  - notes
- id: gov
  call: '0x63df5e23db45a2066508318f172ba45b9cd37035'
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
  call: '0x63df5e23db45a2066508318f172ba45b9cd37035'
  fn: pauseGuardian()(address)
  is: '0xe3ed95e130ad9e15643f5a5f232a3dae980784cd'
  says: the pause guardian of the market
  for:
  - notes
- id: controller
  call: '0x63df5e23db45a2066508318f172ba45b9cd37035'
  fn: borrowController()(address)
  is: '0x01eca33e20a4c379bd8a5361f896a7dd2bae4ce8'
  says: the borrow controller the market asks
  for:
  - notes
- id: daily-limit
  call: '0x01eca33e20a4c379bd8a5361f896a7dd2bae4ce8'
  fn: availableBorrowLimit(address)(uint256)
  args:
  - '0x63df5e23db45a2066508318f172ba45b9cd37035'
  is: '2000000000000000000000000'
  says: what the market may still lend today
  for:
  - notes
- id: min-debt
  call: '0x01eca33e20a4c379bd8a5361f896a7dd2bae4ce8'
  fn: minDebts(address)(uint256)
  args:
  - '0x63df5e23db45a2066508318f172ba45b9cd37035'
  is: '3000000000000000000000'
  says: the smallest debt the controller allows
  for:
  - notes
- id: dola-held
  call: '0x865377367054516e17014ccded1e7d814edc9ce4'
  fn: balanceOf(address)(uint256)
  args:
  - '0x63df5e23db45a2066508318f172ba45b9cd37035'
  is: '1945041126153331914536116'
  says: the DOLA the market holds for borrowers
  for:
  - notes
- id: total-debt
  call: '0x63df5e23db45a2066508318f172ba45b9cd37035'
  fn: totalDebt()(uint256)
  is: '45126034573278423314690'
  says: the debt booked in the market
  for:
  - notes
- id: collateral
  call: '0x63df5e23db45a2066508318f172ba45b9cd37035'
  fn: collateral()(address)
  is: '0xc02aaa39b223fe8d0a0e5c4f27ead9083c756cc2'
  says: the collateral token of the market
  for:
  - notes
- id: collateral-symbol
  call: '0xc02aaa39b223fe8d0a0e5c4f27ead9083c756cc2'
  fn: symbol()(string)
  is: WETH
  says: the collateral token's symbol
  for:
  - notes
- id: no-upgrade
  selector: '0x63df5e23db45a2066508318f172ba45b9cd37035'
  fn: upgradeTo(address)
  absent: true
  says: the market has no upgrade function, so a fix is a new market
  for:
  - action
  - justification
- id: no-upgrade-call
  selector: '0x63df5e23db45a2066508318f172ba45b9cd37035'
  fn: upgradeToAndCall(address,bytes)
  absent: true
  says: nor an upgrade-and-call function
  for:
  - action
  - justification
- id: deposit-escrow
  source: '0x63df5e23db45a2066508318f172ba45b9cd37035'
  file: Market.sol
  line: 293
  has: collateral.transferFrom(msg.sender, address(escrow), amount);
  says: a deposit goes into the escrow of the user it is made for, so each escrow holds that user's own collateral
  for:
  - whose
  - notes
- id: value-fn
  source: '0x63df5e23db45a2066508318f172ba45b9cd37035'
  file: Market.sol
  line: 328
  has: return collateralBalance * oracle.viewPrice(address(collateral), collateralFactorBps) / 1 ether;
  says: getCollateralValue prices a user's escrow balance at the market oracle's dollar price
  for:
  - notes
- id: escrow-value
  call: '0x0000000000000000000000000000000000005e55'
  data: '0x8406d17100000000000000000000000063df5e23db45a2066508318f172ba45b9cd3703500000000000000000000000000000000000000000000000000000000000000400000000000000000000000000000000000000000000000000000000000000030000000000000000000000000022ed785debd674f473ee74557b6712f47ec55f0000000000000000000000000082f554a92da8311a8b6c62ba432b24f3379045800000000000000000000000016ec2aea80863c1fb4e13440778d0c9967fc51cb00000000000000000000000019dfdc194bb5cf599af78b1967dbb3783c5907200000000000000000000000001c8156d576aabe2025ed5c031d869b8c0a7123d200000000000000000000000021515f765b58bb110f68135f4a49ccd2d8a63bba00000000000000000000000022c8a1b295f7bc4c338d3d191a56aff3353a5cce0000000000000000000000002723723fdd3db8ba2d6f0e1b333e90a7e60a041100000000000000000000000034a7a276ed77c6fe866c75bbc8d79127c4e14a090000000000000000000000003519ee4d387150f230baca90f5c50e9d296164c6000000000000000000000000387acb7f56a6f29137a21d7eb755a3f638cab45b0000000000000000000000003dcecfbb90d33413fcb929a22081aa47399484190000000000000000000000004cc47062a8c94550489fedebd7229a59a1b92ae00000000000000000000000004daf8ce9d729ca4f121381ec4b22123627c1c004000000000000000000000000598c5e19a132a5c433a80c908f05d87bfdaac4ae0000000000000000000000005be9a4959308a0d0c7bc0870e319314d8d957dbb0000000000000000000000005d1124fb77c539ec92e3ef853053bbce1e98271b0000000000000000000000006535020cceb810bdb3f3ca5e93de2460ff7989bb0000000000000000000000007d5caa6804574381986d60a8d0de555e45c2e7000000000000000000000000007dce5b6d8da4a81d040b39cd4abf285a3255cdb30000000000000000000000007fc530b07d5b4ce4d31255a2ee23af254db12932000000000000000000000000875f90e4b0087770ba7225a7380ba1e4eb7f6066000000000000000000000000887c3599c4826f7b3cde82003b894430f27d5b920000000000000000000000008d8b838fce3450a99dd7722b216a2946fed905e400000000000000000000000093621dca56fe26cdee86e4f6b18e116e9758ff11000000000000000000000000961eed3b7d4b7c261ee5b023e5f857af5af1e700000000000000000000000000962228a90eac69238c7d1f216d80037e61ea92550000000000000000000000009648b93cd94b6ff50892a511769705497c3ce65c0000000000000000000000009fc3dc011b461664c835f2527fffb1169b3c213e000000000000000000000000b49abf40bec8d69b154dd1fed14e83491d71716f000000000000000000000000b4fb31e7b1471a8e52dd1e962a281a732ead59c1000000000000000000000000bb20d477d4f22d7169ad4c5bd67984362be8bad0000000000000000000000000bd8b192d2081b77e148095c08dcc719e61c2d826000000000000000000000000be55e6b668d0478b0bc1953b93e8d80a0bd0e25c000000000000000000000000c555347d2b369b074be94fe6f7ae9ab43966b884000000000000000000000000ca686974913389d42f3c5f61010503daccdb487a000000000000000000000000cc2cfff9d225a2ac8c5bc3a40ab9675052753f8a000000000000000000000000d5dad5db8c8839b15db820c870222e698b91dab5000000000000000000000000def961d0e1027da97700b15c6579382317af4705000000000000000000000000e32a8cf93af8661ec4708ef627b255801184ad2f000000000000000000000000e3c8adda6a3c44c1be6cabe46d747302ef0511e2000000000000000000000000e58ed128325a33afd08e90187db0640619819413000000000000000000000000e837770fc477522360cf620bc15ba34cb9e4a6d0000000000000000000000000e9964fd89a66b3748adccf6ac3d65b50e67f7c38000000000000000000000000ed9376094ce37635827e0cfddc23bfbb6d788469000000000000000000000000ef628c724ad2843d12e060f0a5da00403e77ed6d000000000000000000000000f6f58ab516bac998ac7194a658e64e136c895f51000000000000000000000000f991acd672d5b344afcb29931af6401ed32e2691'
  is: '0x00000000000000000000000000000000000000000000100929b50927a0d8e0000000000000000000000000000000000000000000000000000000000000000000'
  override:
    '0x0000000000000000000000000000000000005e55':
      code: '0x608060405234801561000f575f80fd5b5060043610610029575f3560e01c80638406d1711461002d575b5f80fd5b61004061003b3660046101ad565b610059565b6040805192835260208301919091520160405180910390f35b5f805f5b83811015610189575f80876001600160a01b03166397904e428888868181106100885761008861022c565b905060200201602081019061009d9190610240565b6040516001600160a01b0390911660248201526044016040516020818303038152906040529060e01b6020820180516001600160e01b0383818316178352505050506040516100ec9190610260565b5f60405180830381855afa9150503d805f8114610124576040519150601f19603f3d011682016040523d82523d5f602084013e610129565b606091505b509150915081801561013c575080516020145b156101665780806020019051810190610155919061028c565b61015f90866102b7565b9450610174565b83610170816102d0565b9450505b50508080610181906102d0565b91505061005d565b50935093915050565b80356001600160a01b03811681146101a8575f80fd5b919050565b5f805f604084860312156101bf575f80fd5b6101c884610192565b9250602084013567ffffffffffffffff808211156101e4575f80fd5b818601915086601f8301126101f7575f80fd5b813581811115610205575f80fd5b8760208260051b8501011115610219575f80fd5b6020830194508093505050509250925092565b634e487b7160e01b5f52603260045260245ffd5b5f60208284031215610250575f80fd5b61025982610192565b9392505050565b5f82515f5b8181101561027f5760208186018101518583015201610265565b505f920191825250919050565b5f6020828403121561029c575f80fd5b5051919050565b634e487b7160e01b5f52601160045260245ffd5b808201808211156102ca576102ca6102a3565b92915050565b5f600182016102e1576102e16102a3565b506001019056fea2646970667358221220b57257cfb500123b5debad7a94785f8580a86a33b6b39df22057f96c4bbf0bc364736f6c63430008140033'
  says: 'an override view contract sums getCollateralValue over the 48 listed borrowers: $75,726, 0 calls failing'
  for:
  - whose
  - notes
- id: escrow-impl-fixed
  source: '0x63df5e23db45a2066508318f172ba45b9cd37035'
  file: Market.sol
  line: 42
  has: address public immutable escrowImplementation;
  says: the escrow code every borrower's escrow clones is fixed when the market is deployed
  for:
  - justification
  - notes
- id: escrow-impl
  call: '0x63df5e23db45a2066508318f172ba45b9cd37035'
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
  data: '0x8406d17100000000000000000000000063df5e23db45a2066508318f172ba45b9cd3703500000000000000000000000000000000000000000000000000000000000000400000000000000000000000000000000000000000000000000000000000000004000000000000000000000000f6f58ab516bac998ac7194a658e64e136c895f5100000000000000000000000093621dca56fe26cdee86e4f6b18e116e9758ff11000000000000000000000000082f554a92da8311a8b6c62ba432b24f337904580000000000000000000000005d1124fb77c539ec92e3ef853053bbce1e98271b'
  is: '0x000000000000000000000000000000000000000000000000e0769b1841ad81ed0000000000000000000000000000000000000000000000000000000000000000'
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
  - '0xc02aaa39b223fe8d0a0e5c4f27ead9083c756cc2'
  - 8500
  is: 1393906351360000000000
  says: the oracle's price for the collateral at the block
  for:
  - what
  - notes
- id: code-9fc3dc01
  code: '0x9fc3dc011b461664c835f2527fffb1169b3c213e'
  is: contract
  says: a borrower with collateral here has real code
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
  note: "tools/verify_card.py, another model, from --prepare: withdrawOnBehalf (Market.sol:503,526-527) accepts only ecrecover == from and pays the escrow to the caller; immutable market and escrow, no ERC-1271, signed paths live at the block"
  claims: "03e13581d37899c6f21961c174a636ef50b9c7ce7aa7bd387cff85ef737686dc"
- who: "skylenet:T-01a2824c-d277-7730-9dc6-3e689894cfad, DeepSeek"
  date: 2026-12-17
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: withdrawOnBehalf/borrowOnBehalf check ecrecover == from only (no ERC-1271, no code check); market and escrow implementation not upgradeable; borrowing open; escrow value $75,726 over the listed borrowers, whose users."
  claims: "7ae9ab6afc7dfdd679165f05141696aa1634db5031fd5e30f69f6a72c3c44cd0"
- who: "CPerezz:census-01a28342-StampA, Claude"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: withdrawOnBehalf/borrowOnBehalf accept ecrecover==user (Market.sol withdraw-from, borrow-fn), no 1271, test-key withdrawal passes, stated reach recomputes; PQ-19 card is another issue."
  claims: "310f1a2feae973e3e3b010b02320c9d54b27be01642734d25901dac133742db6"
related:
- market-63df5e23-signed-shortcut-lost
---

## What happens

This market keeps each borrower's collateral in its own escrow. Whoever has a borrower's key can withdraw or borrow by signature, even after the account migrates. At the block that puts $22,545 within a forger's reach at once; the rest backs the borrowers' own debts.

## Evidence

- [withdrawOnBehalf](https://etherscan.io/address/0x63df5e23db45a2066508318f172ba45b9cd37035#code) accepts the call when ecrecover returns the named user, then pays that user's collateral from its escrow to the caller.
- [borrowOnBehalf](https://etherscan.io/address/0x63df5e23db45a2066508318f172ba45b9cd37035#code) books the debt to the named user and sends the market's DOLA to the caller.
- Borrowing is open in [this market](https://etherscan.io/address/0x63df5e23db45a2066508318f172ba45b9cd37035), and a withdrawal signed by a test key goes through at block 26,640,000.

## Reviewer notes

### Mechanism

withdrawOnBehalf (Market.sol, line 500) hashes an EIP-712 message over the caller, the user, the amount, the user's nonce and a deadline, recovers its signer with ecrecover (line 503) and requires it to be the user named in the call (line 526). withdrawInternal then checks the user's withdrawal limit (line 475) and that the user has no DBR deficit (line 476), and pays the amount from the user's escrow to the caller (line 478). borrowOnBehalf (line 435) runs the same check (line 461) and calls borrowInternal, which checks borrowPaused (line 403), the borrow controller and the user's credit limit, books the debt to the user and sends the market's DOLA to the caller (line 412). A holder of a borrower's key withdraws the collateral the debt does not need, or borrows up to the credit limit and keeps the DOLA while the borrower keeps the debt.

### Checks

- not a proxy: no DELEGATECALL opcode and no upgradeTo, upgradeToAndCall or upgrade selector
- Live: signed withdrawals and signed borrows are both open at the block; the controller allows 2,000,000 DOLA more today with a minimum debt of 3,000 DOLA.
- Governance is the timelock 0x926df14a23be491164dcf93f4c468a50ef659d5b with a delay of 172,800 seconds; the pause guardian 0xe3ed95e130ad9e15643f5a5f232a3dae980784cd can pause borrowing, governance alone unpauses. The market has no upgrade function.
- Holdings at the block: the market holds about 1,945,041 DOLA to lend and books about 45,126 DOLA of debt; borrowers' WETH collateral (0xc02aaa39b223fe8d0a0e5c4f27ead9083c756cc2) sits in their escrows, not at this address.

- Escrows: the 48 borrowers of this market's CreateEscrow events hold at least $75,726 of their own collateral at the oracle's price (escrow-value).
- Within reach at the block: a forged signature pays at most what the debt doesn't need (getWithdrawalLimit). Over the four borrowers with collateral whose own key can sign, an EIP-7702 account included, that is 16.1743 WETH, $22,545 at the oracle's price. Each was withdrawn with a forged signature in a read-only run; another key's signature was refused. Repaying their 45,126 DOLA of debt first would free the other $53,089. Two borrowers with real code hold $92; ecrecover can't return such an address.
- The escrow implementation 0xc060…010f is immutable here and has no upgrade function, so nobody can change the check or move existing escrows.

### History

- 2026-12-17: scaffolded by tools/new_finding.py at block 26640000.
- 2026-12-17: judgment written for #3208.
- 2026-12-17: re-rated MEDIUM to HIGH for #3240 (step 2): nobody can change the verification or route existing escrows, and borrowers' own collateral stays forgeable after they migrate. value.basis set to escrow.
- 2026-12-26: #5330: the harm run for each borrower; the card now gives what a forger reaches at once. HIGH stands. value.usd stays what the escrows hold (the lead, #209, 2026-12-26).
