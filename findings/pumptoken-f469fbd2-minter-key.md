---
id: pumptoken-f469fbd2-minter-key
format: 2
title: pumpBTC mints on a minter key a quantum attacker could forge
status: candidate
severity: LOW
justification: Minters mint without a cap; the owner Safe replaces one with a single setMinter call, a setting.
category: quantum-exposure
pattern: PQ-4
study:
as_of: 2026-12-12
block: 26614000
contract:
  address: "0xf469fbd2abcd6b9de8e169d128226c0fc90a012e"
  name: "PumpToken"
  project:
  label:
  code: verified
  code_url: https://etherscan.io/address/0xf469fbd2abcd6b9de8e169d128226c0fc90a012e#code
  proxy_of:
  copies: 1
  family:
  upgradeable: "no"
  admin: "0x77a0545dc1dc6baee8d9c1d436c6688a75ae5777"
value:
  usd: 22425437
  whose: users
  basis: market-cap
activity:
  txs_90d:
  last:
impact: funds-loss
action: Call setMinter from the owner Safe to replace each minter with a post-quantum account, and revoke the old ones.
evidence_level: source
primitive: ecrecover
checks:
- id: only-minter
  source: '0xf469fbd2abcd6b9de8e169d128226c0fc90a012e'
  file: contracts/PumpToken.sol
  lines: [12, 14]
  has: 'require(isMinter[_msgSender()], "PumpToken: not the minter");'
  says: mint and burn accept only an account the owner has marked as minter
  for: [what, evidence-1]
- id: mint
  source: '0xf469fbd2abcd6b9de8e169d128226c0fc90a012e'
  file: contracts/PumpToken.sol
  lines: [24, 26]
  has: function mint(address to, uint256 amount) public onlyMinter {
  says: mint is one _mint call behind the minter check
  for: [what, evidence-1]
- id: mint-body
  source: '0xf469fbd2abcd6b9de8e169d128226c0fc90a012e'
  file: contracts/PumpToken.sol
  line: 25
  has: _mint(to, amount);
  says: the mint body has no cap, pause or end flag
  for: [what, justification]
- id: burn
  source: '0xf469fbd2abcd6b9de8e169d128226c0fc90a012e'
  file: contracts/PumpToken.sol
  lines: [28, 30]
  has: function burn(address from, uint256 amount) public onlyMinter {
  says: burn, the redemption side, takes the same minter accounts
  for: [what]
- id: set-minter
  source: '0xf469fbd2abcd6b9de8e169d128226c0fc90a012e'
  file: contracts/PumpToken.sol
  lines: [19, 22]
  has: function setMinter(address minter, bool isMinter_) public onlyOwner {
  says: the owner names and revokes minters with one call
  for: [what, action, justification]
- id: owner
  call: '0xf469fbd2abcd6b9de8e169d128226c0fc90a012e'
  fn: owner()(address)
  is: '0x77a0545dc1dc6baee8d9c1d436c6688a75ae5777'
  says: the owner is 0x77a0545d
  for: [what, evidence-2, action, justification]
- id: threshold
  call: '0x77a0545dc1dc6baee8d9c1d436c6688a75ae5777'
  fn: getThreshold()(uint256)
  is: '2'
  says: the owner is a Safe that needs two of its owners to act
  for: [justification, evidence-2, notes]
- id: owners
  call: '0x77a0545dc1dc6baee8d9c1d436c6688a75ae5777'
  fn: getOwners()(address[])
  is: ['0x34d21c893076552850f595e94449d490a69c3d81', '0x48c2c935363339dabb53a14f9626a8426e1ac162', '0x62fe55a5a59a0382aa16388077105771bd327a68']
  says: the Safe has three owners
  for: [evidence-2, justification, notes]
- id: set-minter-event
  source: '0xf469fbd2abcd6b9de8e169d128226c0fc90a012e'
  file: contracts/PumpToken.sol
  line: 21
  has: emit SetMinter(minter, isMinter_);
  says: setMinter emits SetMinter, so a minter change is an owner call
  for: [notes]
- id: nested-owner-code
  code: '0x34d21c893076552850f595e94449d490a69c3d81'
  is: contract
  says: one of the three owners is a contract, not an account with a key
  for: [notes]
- id: no-recent-mint
  logs: '0xf469fbd2abcd6b9de8e169d128226c0fc90a012e'
  topic: '0xddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef'
  topics: ['0x0000000000000000000000000000000000000000000000000000000000000000']
  from: 26612001
  to: 26614000
  count: 0
  says: no mint (Transfer from the zero address) in the 2,000 blocks to the block
  for: [notes]
- id: supply
  call: '0xf469fbd2abcd6b9de8e169d128226c0fc90a012e'
  fn: totalSupply()(uint256)
  is: '46968943426'
  says: 469.68943426 pumpBTC are outstanding, the supply a forged mint dilutes
  for: [evidence-3, what, notes]
- id: decimals
  call: '0xf469fbd2abcd6b9de8e169d128226c0fc90a012e'
  fn: decimals()(uint8)
  is: '8'
  says: the token has 8 decimals, so the raw supply is 469.68943426 tokens
  for: [notes, evidence-3]
- id: minter-1
  storage: '0xf469fbd2abcd6b9de8e169d128226c0fc90a012e'
  slot: '0xfef70bdc3e7457f883638c7d4fa5e8fd6d2fafff4a73c500f1d2927b59b8a2cc'
  is: 1
  says: 0x1fcca65f is marked as a minter at the block (isMinter at storage slot 6)
  for: [what, notes]
- id: minter-1-set
  logs: '0xf469fbd2abcd6b9de8e169d128226c0fc90a012e'
  topic: '0x1f96bc657d385fd83da973a43f2ad969e6d96b6779b779571a7306db7ca1cd00'
  from: 20205105
  to: 20207104
  has: '0000000000000000000000001fcca65fb6ae3b2758b9b2b394cb227eae404e1e0000000000000000000000000000000000000000000000000000000000000001'
  says: the owner enabled 0x1fcca65f as a minter in these blocks
  for: [notes]
- id: minter-2
  storage: '0xf469fbd2abcd6b9de8e169d128226c0fc90a012e'
  slot: '0xb41cffdccae89d6bc4e30bacbd190ad6b292d623e95552080ebcc597887d2ffe'
  is: 1
  says: 0x3a29cd30 is marked as a minter at the block (isMinter at storage slot 6)
  for: [what, notes]
- id: minter-2-set
  logs: '0xf469fbd2abcd6b9de8e169d128226c0fc90a012e'
  topic: '0x1f96bc657d385fd83da973a43f2ad969e6d96b6779b779571a7306db7ca1cd00'
  from: 20223105
  to: 20225104
  has: '0000000000000000000000003a29cd3052774224e7c2cf001254211c986967b20000000000000000000000000000000000000000000000000000000000000001'
  says: the owner enabled 0x3a29cd30 as a minter in these blocks
  for: [notes]
- id: minter-3
  storage: '0xf469fbd2abcd6b9de8e169d128226c0fc90a012e'
  slot: '0xd6c70d905dac3e7bc6c22a174337b9815c479c850b8f9d76a5a5b32e5138cfe3'
  is: 1
  says: 0x3d9bcca8 is marked as a minter at the block (isMinter at storage slot 6)
  for: [what, notes]
- id: minter-3-set
  logs: '0xf469fbd2abcd6b9de8e169d128226c0fc90a012e'
  topic: '0x1f96bc657d385fd83da973a43f2ad969e6d96b6779b779571a7306db7ca1cd00'
  from: 20233105
  to: 20235104
  has: '0000000000000000000000003d9bcca8bc7d438a4c5171435f41a0af5d5e60830000000000000000000000000000000000000000000000000000000000000001'
  says: the owner enabled 0x3d9bcca8 as a minter in these blocks
  for: [notes]
- id: minter-4
  storage: '0xf469fbd2abcd6b9de8e169d128226c0fc90a012e'
  slot: '0xeb40b1aa77c0577151a89cb03360fcaa8febf97aa6f927bebbbc49604c754f43'
  is: 1
  says: 0xc9cf7250 is marked as a minter at the block (isMinter at storage slot 6)
  for: [what, notes]
- id: minter-4-set
  logs: '0xf469fbd2abcd6b9de8e169d128226c0fc90a012e'
  topic: '0x1f96bc657d385fd83da973a43f2ad969e6d96b6779b779571a7306db7ca1cd00'
  from: 20277105
  to: 20279104
  has: '000000000000000000000000c9cf72500da54368bd82eb4d81a2d050792c7ed70000000000000000000000000000000000000000000000000000000000000001'
  says: the owner enabled 0xc9cf7250 as a minter in these blocks
  for: [notes]
- id: minter-5
  storage: '0xf469fbd2abcd6b9de8e169d128226c0fc90a012e'
  slot: '0xcad693bf65ecae435cb133c5c3071dc0b60ca6da993372df508441ca86f16287'
  is: 1
  says: 0xc0c687a1 is marked as a minter at the block (isMinter at storage slot 6)
  for: [what, notes]
- id: minter-5-set
  logs: '0xf469fbd2abcd6b9de8e169d128226c0fc90a012e'
  topic: '0x1f96bc657d385fd83da973a43f2ad969e6d96b6779b779571a7306db7ca1cd00'
  from: 20791105
  to: 20793104
  has: '000000000000000000000000c0c687a198d94b0315137a8eade116a579622f880000000000000000000000000000000000000000000000000000000000000001'
  says: the owner enabled 0xc0c687a1 as a minter in these blocks
  for: [notes]
- id: minter-safe-code
  code: '0x3a29cd3052774224e7c2cf001254211c986967b2'
  is: contract
  says: one minter is a contract (a Safe proxy), not an account with a key
  for: [what, notes]
- id: minter-safe-threshold
  call: '0x3a29cd3052774224e7c2cf001254211c986967b2'
  fn: getThreshold()(uint256)
  is: '2'
  says: that minter is a Safe that needs two of its owners
  for: [what, notes]
- id: minter-safe-owners
  call: '0x3a29cd3052774224e7c2cf001254211c986967b2'
  fn: getOwners()(address[])
  is: ['0x34d21c893076552850f595e94449d490a69c3d81', '0x48c2c935363339dabb53a14f9626a8426e1ac162', '0x62fe55a5a59a0382aa16388077105771bd327a68']
  says: it has the same three owners as the token's owner Safe
  for: [what, notes]
- id: bridge-minter-token
  call: '0xc9cf72500da54368bd82eb4d81a2d050792c7ed7'
  fn: tokenForIndex(uint8)(address)
  args: [193]
  is: '0xf469fbd2abcd6b9de8e169d128226c0fc90a012e'
  says: 0xc9cf7250 lists this token as one it mints
  for: [what, notes]
- id: bridge-minter-threshold
  call: '0xc9cf72500da54368bd82eb4d81a2d050792c7ed7'
  fn: exeThresholdForIndex(uint256)(uint256)
  args: [0]
  is: '2'
  says: the executor set at index 0 requires two signatures
  for: [what, notes]
- id: bridge-minter-executors
  call: '0xc9cf72500da54368bd82eb4d81a2d050792c7ed7'
  fn: executorsForIndex(uint256)(address[])
  args: [0]
  is: ['0x62fe55a5a59a0382aa16388077105771bd327a68', '0x48c2c935363339dabb53a14f9626a8426e1ac162', '0x9dbc04ade3be3aefdb4aecdb451942e41ae841a2']
  says: the executor set at index 0 has three addresses
  for: [what, notes]
- id: bridge-minter-ecrecover
  source: '0x90a9c0a1545dcc585c94d602ac64ed378f7d0170'
  file: contracts/Permissions.sol
  line: 300
  has: require(signer == ecrecover(digest, v, r, s), "Invalid signature");
  says: the executors' signatures are checked with ecrecover
  for: [what, notes]
- id: bridge-minter-mint
  source: '0x90a9c0a1545dcc585c94d602ac64ed378f7d0170'
  file: contracts/mint/AtomicMintContract.sol
  line: 84
  has: MintableERC20(tokenAddr).mint(recipient, amount);
  says: after the signatures pass, the minter calls mint on the token
  for: [what, notes]
- id: minter-1-code
  code: '0x1fcca65fb6ae3b2758b9b2b394cb227eae404e1e'
  is: contract
  says: minter 1 (0x1fcca65f) is a contract, not an account with a key
  for: [notes]
- id: minter-3-code
  code: '0x3d9bcca8bc7d438a4c5171435f41a0af5d5e6083'
  is: contract
  says: minter 3 (0x3d9bcca8) is a contract, not an account with a key
  for: [notes]
- id: minter-4-code
  code: '0xc9cf72500da54368bd82eb4d81a2d050792c7ed7'
  is: contract
  says: minter 4 (0xc9cf7250) is a contract, not an account with a key
  for: [notes]
- id: minter-5-code
  code: '0xc0c687a198d94b0315137a8eade116a579622f88'
  is: contract
  says: minter 5 (0xc0c687a1) is a contract, not an account with a key
  for: [notes]
- id: owner-48c2-code
  code: '0x48c2c935363339dabb53a14f9626a8426e1ac162'
  is: empty
  says: 0x48c2c935, an owner of the owner Safe, is an account with no code
  for: [notes]
- id: owner-62fe-code
  code: '0x62fe55a5a59a0382aa16388077105771bd327a68'
  is: empty
  says: 0x62fe55a5, an owner of the owner Safe, is an account with no code
  for: [notes]
- id: bridge-minter-impl
  storage: '0xc9cf72500da54368bd82eb4d81a2d050792c7ed7'
  slot: '0x360894a13ba1a3210667c828492db98dca3e2076cc3735a920a3ca505d382bbc'
  is: '0x00000000000000000000000090a9c0a1545dcc585c94d602ac64ed378f7d0170'
  says: minter 4 runs the implementation whose source the checks above read
  for: [what, notes]
- id: bridge-minter-exeindex
  source: '0x90a9c0a1545dcc585c94d602ac64ed378f7d0170'
  file: contracts/mint/AtomicMintContract.sol
  line: 68
  has: function executeMint(bytes32 reqId, bytes32[] memory r, bytes32[] memory yParityAndS, address[] memory executors, uint256 exeIndex) external {
  says: executeMint takes the executor set index as a parameter
  for: [notes]
- id: symbol
  call: '0xf469fbd2abcd6b9de8e169d128226c0fc90a012e'
  fn: symbol()(string)
  is: 'pumpBTC'
  says: the token's symbol is pumpBTC
  for: [what, evidence-3]
sources:
- who: "skylenet:T-01a26a97-2c6f-7080-a150-76f0457e366f, DeepSeek"
  date: 2026-12-12
  by: ai-assisted
  verdict: reported
reviews:
- who: "CPerezz:01a257fe, Claude"
  date: 2026-12-13
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: Every stated sentence is read by a check: minter flags, Safe owners/threshold, set-0 executors, ecrecover at Permissions.sol:300, mint call at AtomicMintContract.sol:84, symbol pumpBTC."
  claims: "909e4334d0ef3bd3fe0122c8601645a5cc1f3597ea46b5cb061847e72589435c"
- who: "CPerezz:census-01a28342-StampG, Claude"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: Uncapped onlyMinter mint (PumpToken.sol:12-26), setMinter onlyOwner Safe 2-of-3, minter 0xc9cf7250 mints on ecrecover executor signatures (Permissions.sol:300); 469.69 is a token amount; open questions stated."
  claims: "31c8256b68a05b9b17b405cb5579b23edb6160fefa416a36a8bf0d8690e8d2fd"
related: []
---

## What happens

pumpBTC mints for any account its owner marks as a minter, with no cap. One of its five minters mints on executor signatures checked with ecrecover, which a quantum attacker could forge. The owner Safe can give the mint to another account; two of that minter's three signers also own the Safe.

## Evidence

- [mint](https://etherscan.io/address/0xf469fbd2abcd6b9de8e169d128226c0fc90a012e#code) accepts only accounts the owner marked with setMinter, and has no cap.
- [The owner](https://etherscan.io/address/0x77a0545dc1dc6baee8d9c1d436c6688a75ae5777) is a Safe that needs two of its three owners to act.
- [pumpBTC](https://etherscan.io/token/0xf469fbd2abcd6b9de8e169d128226c0fc90a012e) has 469.69 tokens outstanding: an upper bound, not funds held.

## Reviewer notes

### Mechanism

PumpToken (contracts/PumpToken.sol) is a plain ERC20 with Ownable. `mint` and `burn` (lines 24-30) are `onlyMinter`, which reads `isMinter[_msgSender()]` (lines 12-14); the token verifies no signature. `setMinter` (lines 19-22) is `onlyOwner`. The mint body is one `_mint`: no cap, pause or end flag. The owner is a Safe with threshold 2 and three owners (two accounts with no code, one contract). Five addresses read 1 in the minter mapping at the block, each enabled by a SetMinter log; all five are contracts. One (0xc9cf7250) lists this token (index 193); its executor set at index 0 has three addresses and requires two signatures; signatures are checked with ecrecover (Permissions.sol line 300) and then mint is called (AtomicMintContract.sol line 84). executeMint takes the set index as a parameter (line 68); which set is active was not read. Another (0x3a29cd30) is a Safe with the same three owners as the owner Safe. Rated LOW (exposure rubric, step 3; the lead's ruling on #1838): the owner Safe, one known operator, changes a minter with one setting, and it can name an account, which can move to post-quantum authorisation (the owner's census session, 2026-12-26). Two of the bridge minter's three signers, 0x62fe55a5 and 0x48c2c935, are owners of that 2-of-3 Safe: whoever forges both holds the Safe too, so its keys must move first.

### Checks

Read at block 26,614,000: the verified source, `owner()`, the Safes' thresholds and owners, `totalSupply()`, `decimals()`, the five minter slots and their SetMinter logs, each minter's code, the bridge minter's implementation slot, token index, and the threshold and executors of set index 0. The token is not a proxy and has no upgrade function. The other minters' logic was not read. The team is not named: no check backs a project.

### History

- 2026-12-12: scaffolded by tools/new_finding.py at block 26614000; judgment written from the verified source and the reads above.
- 2026-12-12: #2148: found that one minter (0xc9cf7250) mints on executor ecrecover signatures; re-rated MEDIUM to LOW by step 3 (#1838).
- 2026-12-13: #2148: cut to what the checks read after a rejection (unproven): dropped the 2-of-5, staking, upgrade-admin, minimal-proxy and scan-completeness claims; added code checks for each minter and owner and the implementation-slot read.
- 2026-12-13: #2148: second rejection: the executor claims now name set index 0, and the set index parameter is a check; which set is active is a Question.
- 2026-12-13: #2148: third rejection: added a symbol() check that returns pumpBTC word for word, for the name in the title, What happens and Evidence.
- 2026-12-26: the signers the bridge minter shares with the owner Safe named (#5330); LOW kept.

### Questions

- Which executor set of the bridge minter is active? Only set index 0 was read.
- Is the mint live? No mint (Transfer from the zero address) appeared in the 2,000 blocks to the block; nothing else was read about it.
