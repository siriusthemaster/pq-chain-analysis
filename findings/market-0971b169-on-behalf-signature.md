---
id: market-0971b169-on-behalf-signature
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
  address: '0x0971b1690d101169bfca4715897ad3a9b3c39b26'
  name: Market
  project: null
  label: null
  code: verified
  code_url: https://etherscan.io/address/0x0971b1690d101169bfca4715897ad3a9b3c39b26#code
  proxy_of: null
  copies: 1
  family: null
  upgradeable: 'no'
  admin: null
value:
  usd: 38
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
  code: '0x0971b1690d101169bfca4715897ad3a9b3c39b26'
  is: contract
  bytes: 13108
  says: the market is a contract of 13,108 bytes at the block
  for:
  - notes
- id: withdraw-fn
  source: '0x0971b1690d101169bfca4715897ad3a9b3c39b26'
  file: src/Market.sol
  line: 509
  has: function withdrawOnBehalf(address from, uint amount, uint deadline, uint8 v, bytes32 r, bytes32 s) public
    {
  says: withdrawOnBehalf takes a user, an amount and an ECDSA signature
  for:
  - what
  - evidence-1
- id: withdraw-recover
  source: '0x0971b1690d101169bfca4715897ad3a9b3c39b26'
  file: src/Market.sol
  line: 512
  has: address recoveredAddress = ecrecover(
  says: withdrawOnBehalf recovers the signer with ecrecover
  for:
  - what
  - evidence-1
  - justification
- id: withdraw-from
  source: '0x0971b1690d101169bfca4715897ad3a9b3c39b26'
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
  source: '0x0971b1690d101169bfca4715897ad3a9b3c39b26'
  file: src/Market.sol
  line: 478
  has: escrow.pay(to, amount);
  says: withdrawInternal pays from the user's escrow to the given recipient
  for:
  - what
  - evidence-1
- id: borrow-fn
  source: '0x0971b1690d101169bfca4715897ad3a9b3c39b26'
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
  source: '0x0971b1690d101169bfca4715897ad3a9b3c39b26'
  file: src/Market.sol
  line: 438
  has: address recoveredAddress = ecrecover(
  says: borrowOnBehalf recovers the signer with ecrecover
  for:
  - what
  - evidence-2
- id: dola-to-caller
  source: '0x0971b1690d101169bfca4715897ad3a9b3c39b26'
  file: src/Market.sol
  line: 412
  has: dola.transfer(to, amount);
  says: borrowInternal sends the market's DOLA to the recipient
  for:
  - what
  - evidence-2
- id: no-1271
  bytecode: '0x0971b1690d101169bfca4715897ad3a9b3c39b26'
  has: 1626ba7e
  absent: true
  says: the code holds no ERC-1271 isValidSignature selector
  for:
  - what
  - justification
- id: test-withdraw
  call: '0x0971b1690d101169bfca4715897ad3a9b3c39b26'
  fn: withdrawOnBehalf(address,uint256,uint256,uint8,bytes32,bytes32)()
  args:
  - '0xea554efdb78936574cdd95c8debe8e9189aae9b8'
  - '0'
  - '1800000000'
  - '27'
  - '0x368b2a1ef83b880e492b64283e26dbefdaca9a3238665678d3bbb054272c9776'
  - '0x6ab3c4beec8215ffd8eb7dcb567516fdc7e7aa505c3b00bb6288b6c06b2af7c9'
  from: '0x00000000000000000000000000000000000c0ffe'
  is: 0x
  override:
    '0x8adc3f40bc217cf7a11c5ce2ea17de8443ce40d1':
      code: '0x60206000f3'
    '0x0971b1690d101169bfca4715897ad3a9b3c39b26':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x0000000000000000000000008adc3f40bc217cf7a11c5ce2ea17de8443ce40d1'
  says: a withdrawal signed by a test key for its own address goes through, with a stub escrow for that address
  for:
  - what
  - evidence-3
  - notes
- id: test-withdraw-wrong
  call: '0x0971b1690d101169bfca4715897ad3a9b3c39b26'
  fn: withdrawOnBehalf(address,uint256,uint256,uint8,bytes32,bytes32)()
  args:
  - '0x00000000000000000000000000000000000c0ffe'
  - '0'
  - '1800000000'
  - '27'
  - '0x368b2a1ef83b880e492b64283e26dbefdaca9a3238665678d3bbb054272c9776'
  - '0x6ab3c4beec8215ffd8eb7dcb567516fdc7e7aa505c3b00bb6288b6c06b2af7c9'
  from: '0x00000000000000000000000000000000000c0ffe'
  reverts_with: INVALID_SIGNER
  override:
    '0x8adc3f40bc217cf7a11c5ce2ea17de8443ce40d1':
      code: '0x60206000f3'
    '0x0971b1690d101169bfca4715897ad3a9b3c39b26':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x0000000000000000000000008adc3f40bc217cf7a11c5ce2ea17de8443ce40d1'
  says: the same signature offered for another user is refused
  for:
  - what
  - notes
- id: test-borrow
  call: '0x0971b1690d101169bfca4715897ad3a9b3c39b26'
  fn: borrowOnBehalf(address,uint256,uint256,uint8,bytes32,bytes32)()
  args:
  - '0xea554efdb78936574cdd95c8debe8e9189aae9b8'
  - '0'
  - '1800000000'
  - '28'
  - '0x0ab9fe236f7f6cf266d838a7d90a2a4d72cab7d6c44e1626912f702a0f8c059d'
  - '0x09b69a79203f5a48f39f1a75cb5c36c36d4cc9b3f3705a735fd346c079429543'
  from: '0x00000000000000000000000000000000000c0ffe'
  reverts_with: Borrowing is paused
  override:
    '0x8adc3f40bc217cf7a11c5ce2ea17de8443ce40d1':
      code: '0x60206000f3'
    '0x0971b1690d101169bfca4715897ad3a9b3c39b26':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x0000000000000000000000008adc3f40bc217cf7a11c5ce2ea17de8443ce40d1'
  says: a borrow signed by the test key passes the signature and stops at the pause
  for:
  - evidence-2
  - evidence-3
  - notes
- id: test-borrow-wrong
  call: '0x0971b1690d101169bfca4715897ad3a9b3c39b26'
  fn: borrowOnBehalf(address,uint256,uint256,uint8,bytes32,bytes32)()
  args:
  - '0x00000000000000000000000000000000000c0ffe'
  - '0'
  - '1800000000'
  - '28'
  - '0x0ab9fe236f7f6cf266d838a7d90a2a4d72cab7d6c44e1626912f702a0f8c059d'
  - '0x09b69a79203f5a48f39f1a75cb5c36c36d4cc9b3f3705a735fd346c079429543'
  from: '0x00000000000000000000000000000000000c0ffe'
  reverts_with: INVALID_SIGNER
  override:
    '0x8adc3f40bc217cf7a11c5ce2ea17de8443ce40d1':
      code: '0x60206000f3'
    '0x0971b1690d101169bfca4715897ad3a9b3c39b26':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x0000000000000000000000008adc3f40bc217cf7a11c5ce2ea17de8443ce40d1'
  says: the same borrow signature offered for another user is refused
  for:
  - what
  - notes
- id: withdraw-max
  source: '0x0971b1690d101169bfca4715897ad3a9b3c39b26'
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
  call: '0x0971b1690d101169bfca4715897ad3a9b3c39b26'
  fn: withdrawMaxOnBehalf(address,uint256,uint8,bytes32,bytes32)()
  args:
  - '0xea554efdb78936574cdd95c8debe8e9189aae9b8'
  - '1800000000'
  - '28'
  - '0x74a6bc4e7345f47d13003240aadca7efedc93a644bcbebbc7307b5e8b39c38fd'
  - '0x4572d1247f8adef24d69f9f34f94659b9693adc4d7b09657e77b1484b2580a34'
  from: '0x00000000000000000000000000000000000c0ffe'
  is: 0x
  override:
    '0x8adc3f40bc217cf7a11c5ce2ea17de8443ce40d1':
      code: '0x60206000f3'
    '0x0971b1690d101169bfca4715897ad3a9b3c39b26':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x0000000000000000000000008adc3f40bc217cf7a11c5ce2ea17de8443ce40d1'
  says: a full withdrawal signed by the test key goes through with the stub escrow
  for:
  - notes
- id: limit-guard
  source: '0x0971b1690d101169bfca4715897ad3a9b3c39b26'
  file: src/Market.sol
  line: 475
  has: require(limit >= amount, "Insufficient withdrawal limit");
  says: a withdrawal is capped by the user's withdrawal limit
  for:
  - notes
- id: deficit-guard
  source: '0x0971b1690d101169bfca4715897ad3a9b3c39b26'
  file: src/Market.sol
  line: 476
  has: require(dbr.deficitOf(from) == 0
  says: a withdrawal needs the user to have no DBR deficit
  for:
  - notes
- id: pause-guard
  source: '0x0971b1690d101169bfca4715897ad3a9b3c39b26'
  file: src/Market.sol
  line: 403
  has: require(!borrowPaused, "Borrowing is paused");
  says: borrowing stops while borrowPaused is set
  for:
  - notes
- id: paused
  call: '0x0971b1690d101169bfca4715897ad3a9b3c39b26'
  fn: borrowPaused()(bool)
  is: 'true'
  says: borrowing is paused at the block
  for:
  - evidence-3
  - notes
- id: pause-who
  source: '0x0971b1690d101169bfca4715897ad3a9b3c39b26'
  file: src/Market.sol
  line: 227
  has: require(msg.sender == pauseGuardian || msg.sender == gov
  says: the pause guardian or governance can pause borrowing
  for:
  - notes
  - action
- id: unpause-who
  source: '0x0971b1690d101169bfca4715897ad3a9b3c39b26'
  file: src/Market.sol
  line: 229
  has: require(msg.sender == gov, "Only governance can unpause");
  says: governance alone unpauses borrowing
  for:
  - notes
- id: gov
  call: '0x0971b1690d101169bfca4715897ad3a9b3c39b26'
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
  call: '0x0971b1690d101169bfca4715897ad3a9b3c39b26'
  fn: pauseGuardian()(address)
  is: '0xe3ed95e130ad9e15643f5a5f232a3dae980784cd'
  says: the pause guardian of the market
  for:
  - notes
- id: controller
  call: '0x0971b1690d101169bfca4715897ad3a9b3c39b26'
  fn: borrowController()(address)
  is: '0xeebea1ed06eeb120cbf72fad195683746b5a5245'
  says: the borrow controller the market asks
  for:
  - notes
- id: dola-held
  call: '0x865377367054516e17014ccded1e7d814edc9ce4'
  fn: balanceOf(address)(uint256)
  args:
  - '0x0971b1690d101169bfca4715897ad3a9b3c39b26'
  is: '30768306677362962459'
  says: the DOLA the market holds for borrowers
  for:
  - notes
- id: total-debt
  call: '0x0971b1690d101169bfca4715897ad3a9b3c39b26'
  fn: totalDebt()(uint256)
  is: '26231693322637037541'
  says: the debt booked in the market
  for:
  - notes
- id: collateral
  call: '0x0971b1690d101169bfca4715897ad3a9b3c39b26'
  fn: collateral()(address)
  is: '0x6b175474e89094c44da98b954eedeac495271d0f'
  says: the collateral token of the market
  for:
  - notes
- id: collateral-symbol
  call: '0x6b175474e89094c44da98b954eedeac495271d0f'
  fn: symbol()(string)
  is: DAI
  says: the collateral token's symbol
  for:
  - notes
- id: no-upgrade
  selector: '0x0971b1690d101169bfca4715897ad3a9b3c39b26'
  fn: upgradeTo(address)
  absent: true
  says: the market has no upgrade function, so a fix is a new market
  for:
  - action
  - justification
- id: no-upgrade-call
  selector: '0x0971b1690d101169bfca4715897ad3a9b3c39b26'
  fn: upgradeToAndCall(address,bytes)
  absent: true
  says: nor an upgrade-and-call function
  for:
  - action
  - justification
- id: deposit-escrow
  source: '0x0971b1690d101169bfca4715897ad3a9b3c39b26'
  file: src/Market.sol
  line: 293
  has: collateral.transferFrom(msg.sender, address(escrow), amount);
  says: a deposit goes into the escrow of the user it is made for, so each escrow holds that user's own collateral
  for:
  - whose
  - notes
- id: value-fn
  source: '0x0971b1690d101169bfca4715897ad3a9b3c39b26'
  file: src/Market.sol
  line: 328
  has: return collateralBalance * oracle.viewPrice(address(collateral), collateralFactorBps) / 1 ether;
  says: getCollateralValue prices a user's escrow balance at the market oracle's dollar price
  for:
  - notes
- id: escrow-value
  call: '0x0000000000000000000000000000000000005e55'
  data: '0x8406d1710000000000000000000000000971b1690d101169bfca4715897ad3a9b3c39b2600000000000000000000000000000000000000000000000000000000000000400000000000000000000000000000000000000000000000000000000000000022000000000000000000000000009295caab4611da42760d69db981b7ff0ef5f050000000000000000000000001077c146d9df21155413e85700405814bd75532f000000000000000000000000154001a2f9f816389b2f6d9e07563ce0359d813d0000000000000000000000001e0cabef79e70ddaca8859e9a33b306de1a368f90000000000000000000000002346f0aa609f71434a4a1e2afe2a0f30f4a26a6d00000000000000000000000023727b54163f63cffdd8b7769e0ecb13df253b4e000000000000000000000000294fd17c700331aad5cc480400050e1005d2c5310000000000000000000000002dde9499fe9103cefe85da05025a368749f5e89200000000000000000000000034a7a276ed77c6fe866c75bbc8d79127c4e14a09000000000000000000000000355c3ffc1714e29a6ac56cbda2f2ae932c9d46520000000000000000000000003b15cec2d922ab0ef74688bcc1056461049f89cb0000000000000000000000004cc47062a8c94550489fedebd7229a59a1b92ae0000000000000000000000000516e5b72c3fd2d2e59835c82005ba6a2bc5788a4000000000000000000000000617eb09d7869de4ea8a9768c5c657ff7c2d80f970000000000000000000000006feb7be522db641a5c0f246924d8a92cf32186920000000000000000000000007a4ec309a1e144c4eaf82d2e644817e41675cf830000000000000000000000007b2ffb7db6f82ea5527f4b6e22ebf39b4abc4f360000000000000000000000008899faed2e1b0e9b7f41e08b79be71ec3d1f9ec10000000000000000000000008d1b878509562fe8c097536e6e8da5bdeed05d1b0000000000000000000000009c0d1f4a029c46265831d120dee9cdc72f0ab3c3000000000000000000000000a4459ccbd068f1f1b00315110b012afe823bed59000000000000000000000000a53a13a80d72a855481de5211e7654fabdfe3526000000000000000000000000aa17879e7cac3aee12d6aa568691e638ef0c57f0000000000000000000000000b1bd5762faf7d6f86f965a3ff324bd81bb746d00000000000000000000000000b49abf40bec8d69b154dd1fed14e83491d71716f000000000000000000000000be55e6b668d0478b0bc1953b93e8d80a0bd0e25c000000000000000000000000c4dd018f8c281bd4a7df9777546d1c0fde3826f9000000000000000000000000ca686974913389d42f3c5f61010503daccdb487a000000000000000000000000cc1d834533db49d3f2ce9632ced272a74a89de74000000000000000000000000d3110181a7e799e9778baf27a0e6a4b0c1687942000000000000000000000000dd84ce1adcb3a4908db61a1dfa3353c3974c5a2b000000000000000000000000ed9376094ce37635827e0cfddc23bfbb6d788469000000000000000000000000f6da9e9d73d7893223578d32a95d6d7de5522767000000000000000000000000fe70e4fdd19489d1384e50cc2dbfe993f7b94589'
  is: '0x0000000000000000000000000000000000000000000000021743a5e4aa4b2e230000000000000000000000000000000000000000000000000000000000000000'
  override:
    '0x0000000000000000000000000000000000005e55':
      code: '0x608060405234801561000f575f80fd5b5060043610610029575f3560e01c80638406d1711461002d575b5f80fd5b61004061003b3660046101ad565b610059565b6040805192835260208301919091520160405180910390f35b5f805f5b83811015610189575f80876001600160a01b03166397904e428888868181106100885761008861022c565b905060200201602081019061009d9190610240565b6040516001600160a01b0390911660248201526044016040516020818303038152906040529060e01b6020820180516001600160e01b0383818316178352505050506040516100ec9190610260565b5f60405180830381855afa9150503d805f8114610124576040519150601f19603f3d011682016040523d82523d5f602084013e610129565b606091505b509150915081801561013c575080516020145b156101665780806020019051810190610155919061028c565b61015f90866102b7565b9450610174565b83610170816102d0565b9450505b50508080610181906102d0565b91505061005d565b50935093915050565b80356001600160a01b03811681146101a8575f80fd5b919050565b5f805f604084860312156101bf575f80fd5b6101c884610192565b9250602084013567ffffffffffffffff808211156101e4575f80fd5b818601915086601f8301126101f7575f80fd5b813581811115610205575f80fd5b8760208260051b8501011115610219575f80fd5b6020830194508093505050509250925092565b634e487b7160e01b5f52603260045260245ffd5b5f60208284031215610250575f80fd5b61025982610192565b9392505050565b5f82515f5b8181101561027f5760208186018101518583015201610265565b505f920191825250919050565b5f6020828403121561029c575f80fd5b5051919050565b634e487b7160e01b5f52601160045260245ffd5b808201808211156102ca576102ca6102a3565b92915050565b5f600182016102e1576102e16102a3565b506001019056fea2646970667358221220b57257cfb500123b5debad7a94785f8580a86a33b6b39df22057f96c4bbf0bc364736f6c63430008140033'
  says: 'an override view contract sums getCollateralValue over the 34 listed borrowers: $38, 0 calls failing'
  for:
  - whose
  - notes
- id: escrow-impl-fixed
  source: '0x0971b1690d101169bfca4715897ad3a9b3c39b26'
  file: src/Market.sol
  line: 42
  has: address public immutable escrowImplementation;
  says: the escrow code every borrower's escrow clones is fixed when the market is deployed
  for:
  - justification
  - notes
- id: escrow-impl
  call: '0x0971b1690d101169bfca4715897ad3a9b3c39b26'
  fn: escrowImplementation()(address)
  is: '0xccabad4923c14e48c9c27e6c4556c1caf4e91ebb'
  says: the escrow implementation of this market
  for:
  - justification
  - notes
- id: escrow-no-upgrade
  selector: '0xccabad4923c14e48c9c27e6c4556c1caf4e91ebb'
  fn: upgradeTo(address)
  absent: true
  says: the escrow implementation has no upgrade function
  for:
  - justification
- id: escrow-no-upgrade-call
  selector: '0xccabad4923c14e48c9c27e6c4556c1caf4e91ebb'
  fn: upgradeToAndCall(address,bytes)
  absent: true
  says: nor an upgrade-and-call function
  for:
  - justification
- id: timelock-admin
  call: '0x926df14a23be491164dcf93f4c468a50ef659d5b'
  fn: admin()(address)
  is: '0xbeccb6bb0aa4ab551966a7e4b97cec74bb359bf6'
  says: the timelock acts for the GovernorMills contract
  for:
  - notes
- id: gov-vote-sig
  source: '0xbeccb6bb0aa4ab551966a7e4b97cec74bb359bf6'
  file: contracts/token/GovernorMills.sol
  line: 385
  has: address signatory = ecrecover(digest, v, r, s);
  says: the governor counts votes signed with an ECDSA key
  for:
  - notes
- id: reach
  call: '0x0000000000000000000000000000000000005e55'
  data: '0x8406d1710000000000000000000000000971b1690d101169bfca4715897ad3a9b3c39b2600000000000000000000000000000000000000000000000000000000000000400000000000000000000000000000000000000000000000000000000000000007000000000000000000000000ed9376094ce37635827e0cfddc23bfbb6d788469000000000000000000000000294fd17c700331aad5cc480400050e1005d2c531000000000000000000000000a4459ccbd068f1f1b00315110b012afe823bed590000000000000000000000007a4ec309a1e144c4eaf82d2e644817e41675cf830000000000000000000000002dde9499fe9103cefe85da05025a368749f5e892000000000000000000000000009295caab4611da42760d69db981b7ff0ef5f05000000000000000000000000dd84ce1adcb3a4908db61a1dfa3353c3974c5a2b'
  is: '0x00000000000000000000000000000000000000000000000078313757be08a3d20000000000000000000000000000000000000000000000000000000000000000'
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
  - '0x6b175474e89094c44da98b954eedeac495271d0f'
  - 9000
  is: 1000067000000000000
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
  note: "tools/verify_card.py, another model, from --prepare: withdrawOnBehalf/borrowOnBehalf accept only ecrecover == from (Market.sol:535,461), no 1271 selector; test signed withdrawal passes at the block; borrowPaused true, no upgrade path"
  claims: "fc1e3f63ea95d83b94b3451e995ecbf62f0a685aeff9a3fb161423554d1e1332"
- who: "skylenet:T-01a2824c-d277-7730-9dc6-3e689894cfad, DeepSeek"
  date: 2026-12-17
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: withdrawOnBehalf/borrowOnBehalf check ecrecover == from only (no ERC-1271, no code check); market and escrow implementation not upgradeable; borrowing paused; escrow value $38 over the listed borrowers, whose users."
  claims: "1c89ffa6c2dcc3af87486efb26080ae26c5f5601ee785e1052e66f8fd409d4a0"
- who: "CPerezz:census-01a28342-StampA, Claude"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: withdrawOnBehalf/borrowOnBehalf accept ecrecover==user (Market.sol withdraw-from, borrow-fn), no 1271, test-key withdrawal passes, stated reach recomputes; PQ-19 card is another issue."
  claims: "abad7ebe3260cf1248930c721791e97e8a017136307bb31cb22826dc02d3f468"
related:
- market-0971b169-signed-shortcut-lost
---

## What happens

This market keeps each borrower's collateral in its own escrow. Whoever has a borrower's key can withdraw by signature, even after the account migrates. At the block that puts $9 within a forger's reach at once; the rest backs the borrowers' own debts.

## Evidence

- [withdrawOnBehalf](https://etherscan.io/address/0x0971b1690d101169bfca4715897ad3a9b3c39b26#code) accepts the call when ecrecover returns the named user, then pays that user's collateral from its escrow to the caller.
- [borrowOnBehalf](https://etherscan.io/address/0x0971b1690d101169bfca4715897ad3a9b3c39b26#code) books the debt to the named user and sends the market's DOLA to the caller.
- Borrowing is paused in [this market](https://etherscan.io/address/0x0971b1690d101169bfca4715897ad3a9b3c39b26), but a withdrawal signed by a test key still goes through at block 26,640,000.

## Reviewer notes

### Mechanism

withdrawOnBehalf (src/Market.sol, line 509) hashes an EIP-712 message over the caller, the user, the amount, the user's nonce and a deadline, recovers its signer with ecrecover (line 512) and requires it to be the user named in the call (line 535). withdrawInternal then checks the user's withdrawal limit (line 475) and that the user has no DBR deficit (line 476), and pays the amount from the user's escrow to the caller (line 478). borrowOnBehalf (line 435) runs the same check (line 461) and calls borrowInternal, which checks borrowPaused (line 403), the borrow controller and the user's credit limit, books the debt to the user and sends the market's DOLA to the caller (line 412). withdrawMaxOnBehalf (line 551) runs the same check and withdraws the user's whole withdrawal limit to the caller. A holder of a borrower's key withdraws the collateral the debt does not need, or borrows up to the credit limit and keeps the DOLA while the borrower keeps the debt.

### Checks

- not a proxy: no DELEGATECALL opcode and no upgradeTo, upgradeToAndCall or upgrade selector
- Live or closed: signed withdrawals are live (no pause guards them); signed borrows are closed while borrowPaused is set, which governance can clear through pauseBorrows(false).
- Governance is the timelock 0x926df14a23be491164dcf93f4c468a50ef659d5b with a delay of 172,800 seconds. The market has no upgrade function.
- Holdings at the block: the market holds about 31 DOLA to lend and books about 26 DOLA of debt; borrowers' DAI collateral (0x6b175474e89094c44da98b954eedeac495271d0f) sits in their escrows, not at this address.

- Escrows: the 34 borrowers of this market's CreateEscrow events hold at least $38 of their own collateral at the oracle's price (escrow-value).
- Within reach at the block: a forged signature pays at most what the debt doesn't need (getWithdrawalLimit). Over the seven borrowers with collateral whose own key can sign, an EIP-7702 account included, that is 8.6608 DAI, $9 at the oracle's price. Each was withdrawn with a forged signature in a read-only run; another key's signature was refused. Repaying their 26 DOLA of debt first would free the other $29.
- The escrow implementation 0xccab…1ebb is immutable here and has no upgrade function, so nobody can change the check or move existing escrows.
- The governor behind the timelock counts ECDSA-signed votes, so the borrow pause rests on pre-quantum keys and is not counted on.

### History

- 2026-12-17: scaffolded by tools/new_finding.py at block 26640000.
- 2026-12-17: judgment written for #3208.
- 2026-12-17: re-rated MEDIUM to HIGH for #3240 (step 2): nobody can change the verification or route existing escrows, and borrowers' own collateral stays forgeable after they migrate. value.basis set to escrow.
- 2026-12-26: #5330: the harm run for each borrower; the card now gives what a forger reaches at once. HIGH stands. value.usd stays what the escrows hold (the lead, #209, 2026-12-26).
