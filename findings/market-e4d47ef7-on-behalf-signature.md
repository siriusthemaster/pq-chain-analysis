---
id: market-e4d47ef7-on-behalf-signature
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
  address: '0xe4d47ef77ac2c3fa4019cd169ac1dd9e27cb12e4'
  name: Market
  project: null
  label: null
  code: verified
  code_url: https://etherscan.io/address/0xe4d47ef77ac2c3fa4019cd169ac1dd9e27cb12e4#code
  proxy_of: null
  copies: 1
  family: null
  upgradeable: 'no'
  admin: null
value:
  usd: 0
  whose: null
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
  code: '0xe4d47ef77ac2c3fa4019cd169ac1dd9e27cb12e4'
  is: contract
  bytes: 15387
  says: the market is a contract of 15,387 bytes at the block
  for:
  - notes
- id: withdraw-fn
  source: '0xe4d47ef77ac2c3fa4019cd169ac1dd9e27cb12e4'
  file: src/Market.sol
  line: 504
  has: function withdrawOnBehalf(address from, uint amount, uint deadline, uint8 v, bytes32 r, bytes32 s) public
    {
  says: withdrawOnBehalf takes a user, an amount and an ECDSA signature
  for:
  - what
  - evidence-1
- id: withdraw-recover
  source: '0xe4d47ef77ac2c3fa4019cd169ac1dd9e27cb12e4'
  file: src/Market.sol
  line: 507
  has: address recoveredAddress = ecrecover(
  says: withdrawOnBehalf recovers the signer with ecrecover
  for:
  - what
  - evidence-1
  - justification
- id: withdraw-from
  source: '0xe4d47ef77ac2c3fa4019cd169ac1dd9e27cb12e4'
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
  source: '0xe4d47ef77ac2c3fa4019cd169ac1dd9e27cb12e4'
  file: src/Market.sol
  line: 473
  has: escrow.pay(to, amount);
  says: withdrawInternal pays from the user's escrow to the given recipient
  for:
  - what
  - evidence-1
- id: borrow-fn
  source: '0xe4d47ef77ac2c3fa4019cd169ac1dd9e27cb12e4'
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
  source: '0xe4d47ef77ac2c3fa4019cd169ac1dd9e27cb12e4'
  file: src/Market.sol
  line: 433
  has: address recoveredAddress = ecrecover(
  says: borrowOnBehalf recovers the signer with ecrecover
  for:
  - what
  - evidence-2
- id: dola-to-caller
  source: '0xe4d47ef77ac2c3fa4019cd169ac1dd9e27cb12e4'
  file: src/Market.sol
  line: 407
  has: dola.transfer(to, amount);
  says: borrowInternal sends the market's DOLA to the recipient
  for:
  - what
  - evidence-2
- id: no-1271
  bytecode: '0xe4d47ef77ac2c3fa4019cd169ac1dd9e27cb12e4'
  has: 1626ba7e
  absent: true
  says: the code holds no ERC-1271 isValidSignature selector
  for:
  - what
  - justification
- id: test-withdraw
  call: '0xe4d47ef77ac2c3fa4019cd169ac1dd9e27cb12e4'
  fn: withdrawOnBehalf(address,uint256,uint256,uint8,bytes32,bytes32)()
  args:
  - '0xea554efdb78936574cdd95c8debe8e9189aae9b8'
  - '0'
  - '1800000000'
  - '28'
  - '0x91f74fc1c7acf96d4c65c53a1e11f9ed8c378fb63a0397ac07d24f857d1d9353'
  - '0x0243cb8f1b0d78907540639e89b47f1ed9f2403346b37a16c570a298c63635ed'
  from: '0x00000000000000000000000000000000000c0ffe'
  is: 0x
  override:
    '0x0a8cee86f130101c1626bb6faa57a84bcd7248a8':
      code: '0x60206000f3'
    '0xe4d47ef77ac2c3fa4019cd169ac1dd9e27cb12e4':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x0000000000000000000000000a8cee86f130101c1626bb6faa57a84bcd7248a8'
  says: a withdrawal signed by a test key for its own address goes through, with a stub escrow for that address
  for:
  - what
  - evidence-3
  - notes
- id: test-withdraw-wrong
  call: '0xe4d47ef77ac2c3fa4019cd169ac1dd9e27cb12e4'
  fn: withdrawOnBehalf(address,uint256,uint256,uint8,bytes32,bytes32)()
  args:
  - '0x00000000000000000000000000000000000c0ffe'
  - '0'
  - '1800000000'
  - '28'
  - '0x91f74fc1c7acf96d4c65c53a1e11f9ed8c378fb63a0397ac07d24f857d1d9353'
  - '0x0243cb8f1b0d78907540639e89b47f1ed9f2403346b37a16c570a298c63635ed'
  from: '0x00000000000000000000000000000000000c0ffe'
  reverts_with: INVALID_SIGNER
  override:
    '0x0a8cee86f130101c1626bb6faa57a84bcd7248a8':
      code: '0x60206000f3'
    '0xe4d47ef77ac2c3fa4019cd169ac1dd9e27cb12e4':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x0000000000000000000000000a8cee86f130101c1626bb6faa57a84bcd7248a8'
  says: the same signature offered for another user is refused
  for:
  - what
  - notes
- id: test-borrow
  call: '0xe4d47ef77ac2c3fa4019cd169ac1dd9e27cb12e4'
  fn: borrowOnBehalf(address,uint256,uint256,uint8,bytes32,bytes32)()
  args:
  - '0xea554efdb78936574cdd95c8debe8e9189aae9b8'
  - '0'
  - '1800000000'
  - '27'
  - '0x201147c1d79d3abc4f5e2b73df6da5abb9370e02696045524bc38721f4280341'
  - '0x16598f9f55e9cecb965b645d4287a515abfb082b016eec007014c75e7fe640ae'
  from: '0x00000000000000000000000000000000000c0ffe'
  reverts_with: Borrowing is paused
  override:
    '0x0a8cee86f130101c1626bb6faa57a84bcd7248a8':
      code: '0x60206000f3'
    '0xe4d47ef77ac2c3fa4019cd169ac1dd9e27cb12e4':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x0000000000000000000000000a8cee86f130101c1626bb6faa57a84bcd7248a8'
  says: a borrow signed by the test key passes the signature and stops at the pause
  for:
  - evidence-2
  - evidence-3
  - notes
- id: test-borrow-wrong
  call: '0xe4d47ef77ac2c3fa4019cd169ac1dd9e27cb12e4'
  fn: borrowOnBehalf(address,uint256,uint256,uint8,bytes32,bytes32)()
  args:
  - '0x00000000000000000000000000000000000c0ffe'
  - '0'
  - '1800000000'
  - '27'
  - '0x201147c1d79d3abc4f5e2b73df6da5abb9370e02696045524bc38721f4280341'
  - '0x16598f9f55e9cecb965b645d4287a515abfb082b016eec007014c75e7fe640ae'
  from: '0x00000000000000000000000000000000000c0ffe'
  reverts_with: INVALID_SIGNER
  override:
    '0x0a8cee86f130101c1626bb6faa57a84bcd7248a8':
      code: '0x60206000f3'
    '0xe4d47ef77ac2c3fa4019cd169ac1dd9e27cb12e4':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x0000000000000000000000000a8cee86f130101c1626bb6faa57a84bcd7248a8'
  says: the same borrow signature offered for another user is refused
  for:
  - what
  - notes
- id: withdraw-max
  source: '0xe4d47ef77ac2c3fa4019cd169ac1dd9e27cb12e4'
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
  call: '0xe4d47ef77ac2c3fa4019cd169ac1dd9e27cb12e4'
  fn: withdrawMaxOnBehalf(address,uint256,uint8,bytes32,bytes32)()
  args:
  - '0xea554efdb78936574cdd95c8debe8e9189aae9b8'
  - '1800000000'
  - '27'
  - '0x1b6a9a9ab4d4925f23a462bfac13e9dd7471981abb219ce627d3ec9482db03c6'
  - '0x05d571d53d9bf128788bc53a9bd9f58967f47e54ca8075e4a588a4eb52e414c0'
  from: '0x00000000000000000000000000000000000c0ffe'
  is: 0x
  override:
    '0x0a8cee86f130101c1626bb6faa57a84bcd7248a8':
      code: '0x60206000f3'
    '0xe4d47ef77ac2c3fa4019cd169ac1dd9e27cb12e4':
      stateDiff:
        '0x0bca5d230f8945479c84419922812369db8713be90b5a416793aab0b87237f13': '0x0000000000000000000000000a8cee86f130101c1626bb6faa57a84bcd7248a8'
  says: a full withdrawal signed by the test key goes through with the stub escrow
  for:
  - notes
- id: limit-guard
  source: '0xe4d47ef77ac2c3fa4019cd169ac1dd9e27cb12e4'
  file: src/Market.sol
  line: 470
  has: require(limit >= amount, "Insufficient withdrawal limit");
  says: a withdrawal is capped by the user's withdrawal limit
  for:
  - notes
- id: deficit-guard
  source: '0xe4d47ef77ac2c3fa4019cd169ac1dd9e27cb12e4'
  file: src/Market.sol
  line: 471
  has: require(dbr.deficitOf(from) == 0
  says: a withdrawal needs the user to have no DBR deficit
  for:
  - notes
- id: pause-guard
  source: '0xe4d47ef77ac2c3fa4019cd169ac1dd9e27cb12e4'
  file: src/Market.sol
  line: 398
  has: require(!borrowPaused, "Borrowing is paused");
  says: borrowing stops while borrowPaused is set
  for:
  - notes
- id: paused
  call: '0xe4d47ef77ac2c3fa4019cd169ac1dd9e27cb12e4'
  fn: borrowPaused()(bool)
  is: 'true'
  says: borrowing is paused at the block
  for:
  - evidence-3
  - notes
- id: pause-who
  source: '0xe4d47ef77ac2c3fa4019cd169ac1dd9e27cb12e4'
  file: src/Market.sol
  line: 222
  has: require(msg.sender == pauseGuardian || msg.sender == gov
  says: the pause guardian or governance can pause borrowing
  for:
  - notes
  - action
- id: unpause-who
  source: '0xe4d47ef77ac2c3fa4019cd169ac1dd9e27cb12e4'
  file: src/Market.sol
  line: 224
  has: require(msg.sender == gov, "Only governance can unpause");
  says: governance alone unpauses borrowing
  for:
  - notes
- id: gov
  call: '0xe4d47ef77ac2c3fa4019cd169ac1dd9e27cb12e4'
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
  call: '0xe4d47ef77ac2c3fa4019cd169ac1dd9e27cb12e4'
  fn: pauseGuardian()(address)
  is: '0xe3ed95e130ad9e15643f5a5f232a3dae980784cd'
  says: the pause guardian of the market
  for:
  - notes
- id: controller
  call: '0xe4d47ef77ac2c3fa4019cd169ac1dd9e27cb12e4'
  fn: borrowController()(address)
  is: '0x01eca33e20a4c379bd8a5361f896a7dd2bae4ce8'
  says: the borrow controller the market asks
  for:
  - notes
- id: dola-held
  call: '0x865377367054516e17014ccded1e7d814edc9ce4'
  fn: balanceOf(address)(uint256)
  args:
  - '0xe4d47ef77ac2c3fa4019cd169ac1dd9e27cb12e4'
  is: '0'
  says: the DOLA the market holds for borrowers
  for:
  - notes
- id: total-debt
  call: '0xe4d47ef77ac2c3fa4019cd169ac1dd9e27cb12e4'
  fn: totalDebt()(uint256)
  is: '0'
  says: the debt booked in the market
  for:
  - notes
- id: collateral
  call: '0xe4d47ef77ac2c3fa4019cd169ac1dd9e27cb12e4'
  fn: collateral()(address)
  is: '0x64273624eb57c5ca961d366cbf3968e760bf0452'
  says: the collateral token of the market
  for:
  - notes
- id: collateral-symbol
  call: '0x64273624eb57c5ca961d366cbf3968e760bf0452'
  fn: symbol()(string)
  is: DOLAwstUSR
  says: the collateral token's symbol
  for:
  - notes
- id: no-upgrade
  selector: '0xe4d47ef77ac2c3fa4019cd169ac1dd9e27cb12e4'
  fn: upgradeTo(address)
  absent: true
  says: the market has no upgrade function, so a fix is a new market
  for:
  - action
  - justification
- id: no-upgrade-call
  selector: '0xe4d47ef77ac2c3fa4019cd169ac1dd9e27cb12e4'
  fn: upgradeToAndCall(address,bytes)
  absent: true
  says: nor an upgrade-and-call function
  for:
  - action
  - justification
- id: deposit-escrow
  source: '0xe4d47ef77ac2c3fa4019cd169ac1dd9e27cb12e4'
  file: src/Market.sol
  line: 288
  has: collateral.transferFrom(msg.sender, address(escrow), amount);
  says: a deposit goes into the escrow of the user it is made for, so each escrow holds that user's own collateral
  for:
  - notes
- id: value-fn
  source: '0xe4d47ef77ac2c3fa4019cd169ac1dd9e27cb12e4'
  file: src/Market.sol
  line: 323
  has: return collateralBalance * oracle.viewPrice(address(collateral), collateralFactorBps) / 1 ether;
  says: getCollateralValue prices a user's escrow balance at the market oracle's dollar price
  for:
  - notes
- id: escrow-value
  call: '0x0000000000000000000000000000000000005e55'
  data: '0x8406d171000000000000000000000000e4d47ef77ac2c3fa4019cd169ac1dd9e27cb12e40000000000000000000000000000000000000000000000000000000000000040000000000000000000000000000000000000000000000000000000000000000d0000000000000000000000000591926d5d3b9cc48ae6efb8db68025ddc3adfa50000000000000000000000003519ee4d387150f230baca90f5c50e9d296164c600000000000000000000000052f63971afd2a32524c859c29943f9bea38ca90700000000000000000000000057cbca814addfc64cc86622ee55a9dfbeb5ef6b80000000000000000000000005cec8bc00b554b13b10c1dadf96cca7412ff12be000000000000000000000000676da63196881b896f6031b4b8050578286b0e0900000000000000000000000080b30e5bf6963c06c77a5050101c88c9e4319758000000000000000000000000811e8f6d80f38a2f0f8b606cb743a950638f0ad40000000000000000000000009d269caf80970c7e854c99db8b0c20868825546b000000000000000000000000a05e21550eb86462388783047da318d2de20bbda000000000000000000000000b4fb31e7b1471a8e52dd1e962a281a732ead59c1000000000000000000000000c0c251b1b62db704a2771600c40ffe0bfb2cd4cd000000000000000000000000e837770fc477522360cf620bc15ba34cb9e4a6d0'
  is: '0x0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000d'
  override:
    '0x0000000000000000000000000000000000005e55':
      code: '0x608060405234801561000f575f80fd5b5060043610610029575f3560e01c80638406d1711461002d575b5f80fd5b61004061003b3660046101ad565b610059565b6040805192835260208301919091520160405180910390f35b5f805f5b83811015610189575f80876001600160a01b03166397904e428888868181106100885761008861022c565b905060200201602081019061009d9190610240565b6040516001600160a01b0390911660248201526044016040516020818303038152906040529060e01b6020820180516001600160e01b0383818316178352505050506040516100ec9190610260565b5f60405180830381855afa9150503d805f8114610124576040519150601f19603f3d011682016040523d82523d5f602084013e610129565b606091505b509150915081801561013c575080516020145b156101665780806020019051810190610155919061028c565b61015f90866102b7565b9450610174565b83610170816102d0565b9450505b50508080610181906102d0565b91505061005d565b50935093915050565b80356001600160a01b03811681146101a8575f80fd5b919050565b5f805f604084860312156101bf575f80fd5b6101c884610192565b9250602084013567ffffffffffffffff808211156101e4575f80fd5b818601915086601f8301126101f7575f80fd5b813581811115610205575f80fd5b8760208260051b8501011115610219575f80fd5b6020830194508093505050509250925092565b634e487b7160e01b5f52603260045260245ffd5b5f60208284031215610250575f80fd5b61025982610192565b9392505050565b5f82515f5b8181101561027f5760208186018101518583015201610265565b505f920191825250919050565b5f6020828403121561029c575f80fd5b5051919050565b634e487b7160e01b5f52601160045260245ffd5b808201808211156102ca576102ca6102a3565b92915050565b5f600182016102e1576102e16102a3565b506001019056fea2646970667358221220b57257cfb500123b5debad7a94785f8580a86a33b6b39df22057f96c4bbf0bc364736f6c63430008140033'
  says: 'an override view contract sums getCollateralValue over the 13 listed borrowers: all 13 calls fail'
  for:
  - notes
- id: oracle-no-price
  call: '0xabe146cf570fd27ddd985895ce9b138a7110cce8'
  fn: viewPrice(address,uint256)(uint256)
  args:
  - '0x64273624eb57c5ca961d366cbf3968e760bf0452'
  - '9000'
  reverts: true
  says: the market's oracle gives no price for the collateral at the block
  for:
  - notes
- id: escrow-balances
  call: '0x0000000000000000000000000000000000005e55'
  data: '0x8406d171000000000000000000000000e4d47ef77ac2c3fa4019cd169ac1dd9e27cb12e40000000000000000000000000000000000000000000000000000000000000040000000000000000000000000000000000000000000000000000000000000000d0000000000000000000000000591926d5d3b9cc48ae6efb8db68025ddc3adfa50000000000000000000000003519ee4d387150f230baca90f5c50e9d296164c600000000000000000000000052f63971afd2a32524c859c29943f9bea38ca90700000000000000000000000057cbca814addfc64cc86622ee55a9dfbeb5ef6b80000000000000000000000005cec8bc00b554b13b10c1dadf96cca7412ff12be000000000000000000000000676da63196881b896f6031b4b8050578286b0e0900000000000000000000000080b30e5bf6963c06c77a5050101c88c9e4319758000000000000000000000000811e8f6d80f38a2f0f8b606cb743a950638f0ad40000000000000000000000009d269caf80970c7e854c99db8b0c20868825546b000000000000000000000000a05e21550eb86462388783047da318d2de20bbda000000000000000000000000b4fb31e7b1471a8e52dd1e962a281a732ead59c1000000000000000000000000c0c251b1b62db704a2771600c40ffe0bfb2cd4cd000000000000000000000000e837770fc477522360cf620bc15ba34cb9e4a6d0'
  is: '0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000'
  override:
    '0x0000000000000000000000000000000000005e55':
      code: '0x608060405234801561000f575f5ffd5b5060043610610029575f3560e01c80638406d1711461002d575b5f5ffd5b610047600480360381019061004291906102b0565b61005e565b604051610055929190610325565b60405180910390f35b5f5f5f5b848490508110156101e4575f8673ffffffffffffffffffffffffffffffffffffffff1663477230b287878581811061009d5761009c61034c565b5b90506020020160208101906100b29190610379565b6040518263ffffffff1660e01b81526004016100ce91906103b3565b602060405180830381865afa1580156100e9573d5f5f3e3d5ffd5b505050506040513d601f19601f8201168201806040525081019061010d91906103e0565b90505f73ffffffffffffffffffffffffffffffffffffffff168173ffffffffffffffffffffffffffffffffffffffff160361014857506101d9565b8073ffffffffffffffffffffffffffffffffffffffff1663b69ef8a86040518163ffffffff1660e01b8152600401602060405180830381865afa9250505080156101b057506040513d601f19601f820116820180604052508101906101ad9190610435565b60015b6101c75782806101bf9061048d565b9350506101d7565b80856101d391906104d4565b9450505b505b806001019050610062565b50935093915050565b5f5ffd5b5f5ffd5b5f73ffffffffffffffffffffffffffffffffffffffff82169050919050565b5f61021e826101f5565b9050919050565b61022e81610214565b8114610238575f5ffd5b50565b5f8135905061024981610225565b92915050565b5f5ffd5b5f5ffd5b5f5ffd5b5f5f83601f8401126102705761026f61024f565b5b8235905067ffffffffffffffff81111561028d5761028c610253565b5b6020830191508360208202830111156102a9576102a8610257565b5b9250929050565b5f5f5f604084860312156102c7576102c66101ed565b5b5f6102d48682870161023b565b935050602084013567ffffffffffffffff8111156102f5576102f46101f1565b5b6103018682870161025b565b92509250509250925092565b5f819050919050565b61031f8161030d565b82525050565b5f6040820190506103385f830185610316565b6103456020830184610316565b9392505050565b7f4e487b71000000000000000000000000000000000000000000000000000000005f52603260045260245ffd5b5f6020828403121561038e5761038d6101ed565b5b5f61039b8482850161023b565b91505092915050565b6103ad81610214565b82525050565b5f6020820190506103c65f8301846103a4565b92915050565b5f815190506103da81610225565b92915050565b5f602082840312156103f5576103f46101ed565b5b5f610402848285016103cc565b91505092915050565b6104148161030d565b811461041e575f5ffd5b50565b5f8151905061042f8161040b565b92915050565b5f6020828403121561044a576104496101ed565b5b5f61045784828501610421565b91505092915050565b7f4e487b71000000000000000000000000000000000000000000000000000000005f52601160045260245ffd5b5f6104978261030d565b91507fffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff82036104c9576104c8610460565b5b600182019050919050565b5f6104de8261030d565b91506104e98361030d565b925082820190508082111561050157610500610460565b5b9291505056fea264697066735822122009a836423ac0cd1248606a8a6cca9009dcb4c0684773afbfe0f3783eb02e509464736f6c63430008270033'
  says: "an override view contract sums the listed borrowers' escrow balances: 0, no call fails"
  for:
  - notes
- id: oracle
  call: '0xe4d47ef77ac2c3fa4019cd169ac1dd9e27cb12e4'
  fn: oracle()(address)
  is: '0xabe146cf570fd27ddd985895ce9b138a7110cce8'
  says: the market's oracle
  for:
  - notes
- id: cf
  call: '0xe4d47ef77ac2c3fa4019cd169ac1dd9e27cb12e4'
  fn: collateralFactorBps()(uint256)
  is: '9000'
  says: the collateral factor the oracle is asked with
  for:
  - notes
- id: escrow-impl-fixed
  source: '0xe4d47ef77ac2c3fa4019cd169ac1dd9e27cb12e4'
  file: src/Market.sol
  line: 37
  has: address public immutable escrowImplementation;
  says: the escrow code every borrower's escrow clones is fixed when the market is deployed
  for:
  - justification
  - notes
- id: escrow-impl
  call: '0xe4d47ef77ac2c3fa4019cd169ac1dd9e27cb12e4'
  fn: escrowImplementation()(address)
  is: '0x7d85f47e93df278a4d6f4d6d0b680d1a8a060602'
  says: the escrow implementation of this market
  for:
  - justification
  - notes
- id: escrow-no-upgrade
  selector: '0x7d85f47e93df278a4d6f4d6d0b680d1a8a060602'
  fn: upgradeTo(address)
  absent: true
  says: the escrow implementation has no upgrade function
  for:
  - justification
- id: escrow-no-upgrade-call
  selector: '0x7d85f47e93df278a4d6f4d6d0b680d1a8a060602'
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
  note: "tools/verify_card.py, another model, from --prepare: withdrawOnBehalf/borrowOnBehalf accept only ecrecover == from (Market.sol:507,530,433,456), no 1626ba7e; test-key withdrawal passes at the block; escrow impl immutable, no upgrade"
  claims: "c7a30af48c3d8c4a7b802b44fdd2a73aa58998f14dcaaa83d349b50c8c3476ec"
- who: "skylenet:T-01a2824c-d277-7730-9dc6-3e689894cfad, DeepSeek"
  date: 2026-12-17
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: withdrawOnBehalf/borrowOnBehalf check ecrecover == from only (no ERC-1271, no code check); market and escrow implementation not upgradeable; borrowing paused; escrow value $0 over the listed borrowers."
  claims: "c6d342fd9e5b1bfc0f4b3349cb5247744b363a74c55453b4fb75cd1b36adf77c"
- who: "CPerezz:census-01a28342-StampB, Claude"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: ecrecover-only signed withdraw and borrow (Market.sol:507,530,456), immutable, withdrawals live; borrowing paused and escrows empty are both stated"
  claims: "bb091fcd8443d1a91bf14d964d500848b2e0ffe487461f185e661ed7ad024590"
related: []
---

## What happens

This market keeps each borrower's collateral in its own escrow. withdrawOnBehalf and borrowOnBehalf act for the named user when ecrecover returns that user, with no code check, so whoever computes a borrower's key takes the collateral, even after migration. Borrowing is paused; withdrawals are not.

## Evidence

- [withdrawOnBehalf](https://etherscan.io/address/0xe4d47ef77ac2c3fa4019cd169ac1dd9e27cb12e4#code) accepts the call when ecrecover returns the named user, then pays that user's collateral from its escrow to the caller.
- [borrowOnBehalf](https://etherscan.io/address/0xe4d47ef77ac2c3fa4019cd169ac1dd9e27cb12e4#code) books the debt to the named user and sends the market's DOLA to the caller.
- Borrowing is paused in [this market](https://etherscan.io/address/0xe4d47ef77ac2c3fa4019cd169ac1dd9e27cb12e4), but a withdrawal signed by a test key still goes through at block 26,640,000.

## Reviewer notes

### Mechanism

withdrawOnBehalf (src/Market.sol, line 504) hashes an EIP-712 message over the caller, the user, the amount, the user's nonce and a deadline, recovers its signer with ecrecover (line 507) and requires it to be the user named in the call (line 530). withdrawInternal then checks the user's withdrawal limit (line 470) and that the user has no DBR deficit (line 471), and pays the amount from the user's escrow to the caller (line 473). borrowOnBehalf (line 430) runs the same check (line 456) and calls borrowInternal, which checks borrowPaused (line 398), the borrow controller and the user's credit limit, books the debt to the user and sends the market's DOLA to the caller (line 407). withdrawMaxOnBehalf (line 546) runs the same check and withdraws the user's whole withdrawal limit to the caller. No ERC-1271 path exists. A holder of a borrower's key withdraws the collateral the debt does not need, or borrows up to the credit limit and keeps the DOLA while the borrower keeps the debt.

### Checks

- not a proxy: no DELEGATECALL opcode and no upgradeTo, upgradeToAndCall or upgrade selector
- Live or closed: signed withdrawals are live (no pause guards them); signed borrows are closed while borrowPaused is set, which governance can clear through pauseBorrows(false).
- Governance is the timelock 0x926df14a23be491164dcf93f4c468a50ef659d5b with a delay of 172,800 seconds; the pause guardian 0xe3ed95e130ad9e15643f5a5f232a3dae980784cd can pause borrowing, governance alone unpauses. The market has no upgrade function.
- Holdings at the block: the market holds 0 DOLA to lend and books 0 DOLA of debt; borrowers' DOLAwstUSR collateral (0x64273624eb57c5ca961d366cbf3968e760bf0452) sits in their escrows, not at this address.

- Escrows: the 13 listed borrowers' escrows hold nothing: their balance calls succeed and sum to 0 (escrow-balances); the oracle gives no price at the block (oracle-no-price), so the escrow value is 0.
- Still open to a borrower: deposit reverts ("pool is closed", the Convex pool behind it is shut for good), but deposit(0) creates the escrow and a plain transfer of the collateral to it counts as a deposit. On a fork at block 26,700,000 a forged signature then took 1 unit put in that way.
- The escrow implementation 0x7d85…0602 is immutable here and has no upgrade function, so nobody can change the check or move existing escrows.
- The governor behind the timelock counts ECDSA-signed votes, so the borrow pause rests on pre-quantum keys and is not counted on.

### History

- 2026-12-17: scaffolded by tools/new_finding.py at block 26640000.
- 2026-12-17: judgment written for #3208.
- 2026-12-17: re-rated MEDIUM to HIGH for #3240 (step 2): nobody can change the verification or route existing escrows, and borrowers' own collateral stays forgeable after they migrate. value.basis set to escrow.
- 2026-12-17: second reading for #3257 (DeepSeek): corrected.
