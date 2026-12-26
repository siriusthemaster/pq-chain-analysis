---
id: evault-bc4b4ac4-oracle-committee-price
format: 2
title: "Euler's ewstETH-2 vault lends on oracle reports a quantum computer could forge"
status: confirmed
severity: MEDIUM
justification: "A forged ETH price lets a borrower take the vault's wstETH; both prices need a post-quantum feed, and none exists yet."
category: quantum-exposure
pattern: PQ-5
study:
as_of: 2026-12-10
block: 26600000
contract:
  address: "0xbc4b4ac47582c3e38ce5940b80da65401f4628f1"
  name: "EVault"
  project: euler
  label:
  code: verified
  code_url: https://etherscan.io/address/0xbc4b4ac47582c3e38ce5940b80da65401f4628f1#code
  proxy_of: "0x8ff1c814719096b61abf00bb46ead0c9a529dd7d"
  copies: 1
  family:
  upgradeable: "yes"
  admin: "0x2f13256e04022d6356d8ce8c53c7364e13dc1f3d"
value:
  usd: 892634
  whose: users
  basis: held
activity:
  txs_90d:
  last:
impact: funds-loss
action: "Once an ETH / USD feed with post-quantum signatures exists, name it for ETH and, by a second adapter, for wstETH."
evidence_level: source
checks:
- id: borrow-cash
  source: "0x8ff1c814719096b61abf00bb46ead0c9a529dd7d"
  file: "lib/euler-vault-kit/src/EVault/modules/Borrowing.sol"
  line: 71
  has: "if (assets > vaultCache.cash) revert E_InsufficientCash();"
  says: "a borrow is paid from the cash the vault holds"
  for: [what, notes]
- id: borrow-push
  source: "0x8ff1c814719096b61abf00bb46ead0c9a529dd7d"
  file: "lib/euler-vault-kit/src/EVault/modules/Borrowing.sol"
  line: 75
  has: "pushAssets(vaultCache, receiver, assets);"
  says: "the borrowed assets are sent to the receiver"
  for: [what, notes]
- id: liquidity-pass
  source: "0x8ff1c814719096b61abf00bb46ead0c9a529dd7d"
  file: "lib/euler-vault-kit/src/EVault/shared/LiquidityUtils.sol"
  line: 51
  has: "if (collateralValue > liabilityValue) return;"
  says: "the account check passes when collateral value exceeds debt value"
  for: [what, evidence-1]
- id: debt-value
  source: "0x8ff1c814719096b61abf00bb46ead0c9a529dd7d"
  file: "lib/euler-vault-kit/src/EVault/shared/LiquidityUtils.sol"
  line: 92
  has: "(, value) = vaultCache.oracle.getQuotes(owedAssets, address(vaultCache.asset), vaultCache.unitOfAccount);"
  says: "a borrower's debt is valued by the vault's price router"
  for: [what, evidence-1]
- id: coll-ltv
  call: "0xbc4b4ac47582c3e38ce5940b80da65401f4628f1"
  fn: "LTVBorrow(address)(uint16)"
  args: ["0x797dd80692c3b2dadabce8e30c07fde5307d48a9"]
  is: 8100
  says: "the vault lends against eUSDC-2 at a borrow LTV of 81%"
  for: [what, notes]
- id: project
  source: "0x8ff1c814719096b61abf00bb46ead0c9a529dd7d"
  file: "lib/euler-vault-kit/src/EVault/EVault.sol"
  line: 9
  has: "/// @author Euler Labs (https://www.eulerlabs.com/)"
  says: "the verified source names Euler Labs"
  for: [project]
- id: vault-router
  call: "0xbc4b4ac47582c3e38ce5940b80da65401f4628f1"
  fn: "oracle()(address)"
  is: "0x83b3b76873d36a28440cf53371df404c42497136"
  says: "the vault's price oracle is the router 0x83b3b768"
  for: [what, evidence-2, notes]
- id: router-quotes
  source: "0x83b3b76873d36a28440cf53371df404c42497136"
  file: "lib/euler-price-oracle/src/EulerRouter.sol"
  line: 96
  has: "return IPriceOracle(oracle).getQuotes(inAmount, base, quote);"
  says: "the router returns the configured adapter's quote"
  for: [what, evidence-2]
- id: router-cfg
  call: "0x83b3b76873d36a28440cf53371df404c42497136"
  fn: "getConfiguredOracle(address,address)(address)"
  args: ["0x7f39c581f595b53c5cb19bd0b3f8da6c935e2ca0", "0x0000000000000000000000000000000000000348"]
  is: "0x6fa8e73139e3e9dbcf3be9d3f185ffbc2f58c957"
  says: "the router prices wstETH in dollars through the cross adapter 0x6fa8e731"
  for: [what, evidence-2, notes]
- id: cross-quote
  call: "0x6fa8e73139e3e9dbcf3be9d3f185ffbc2f58c957"
  fn: "oracleCrossQuote()(address)"
  is: "0x10674c8c1ae2072d4a75fe83f1e159425fd84e1d"
  says: "the cross adapter takes its WETH / USD leg from the Chainlink adapter 0x10674c8c"
  for: [what, evidence-2, notes]
- id: cross-base
  call: "0x6fa8e73139e3e9dbcf3be9d3f185ffbc2f58c957"
  fn: "oracleBaseCross()(address)"
  is: "0x7c37ab8cd76ee8888ad7f19c1f8a3a6d1622e9b8"
  says: "its wstETH / WETH leg is the Lido rate adapter 0x7c37ab8c, which no report signs"
  for: [notes]
- id: adapter-feed
  call: "0x10674c8c1ae2072d4a75fe83f1e159425fd84e1d"
  fn: "feed()(address)"
  is: "0x5f4ec3df9cbd43714fe2740f5e3616155c5b8419"
  says: "the adapter reads the Chainlink ETH / USD proxy 0x5f4ec3df"
  for: [what, evidence-2, notes]
- id: adapter-read
  source: "0x10674c8c1ae2072d4a75fe83f1e159425fd84e1d"
  file: "lib/euler-price-oracle/src/adapter/chainlink/ChainlinkOracle.sol"
  line: 66
  has: "(, int256 answer,, uint256 updatedAt,) = AggregatorV3Interface(feed).latestRoundData();"
  says: "the adapter takes the feed's latest answer"
  for: [what, notes]
- id: adapter-bound
  source: "0x10674c8c1ae2072d4a75fe83f1e159425fd84e1d"
  file: "lib/euler-price-oracle/src/adapter/chainlink/ChainlinkOracle.sol"
  line: 67
  has: "if (answer <= 0) revert Errors.PriceOracle_InvalidAnswer();"
  says: "it rejects only an answer that is not positive, besides a stale one"
  for: [notes]
- id: feed-agg
  call: "0x5f4ec3df9cbd43714fe2740f5e3616155c5b8419"
  fn: "aggregator()(address)"
  is: "0x7d4e742018fb52e48b08be73d041c18b21de6fb5"
  says: "the ETH / USD proxy reads the OCR aggregator 0x7d4e7420"
  for: [evidence-2, notes]
- id: agg-sig
  source: "0x7d4e742018fb52e48b08be73d041c18b21de6fb5"
  file: "src/OCR2Aggregator.sol"
  line: 677
  has: "address signerAddress = ecrecover(h, uint8(rawVs[i])+27, rs[i], ss[i]);"
  says: "each node signature on a report is checked with ECDSA recovery"
  for: [what, evidence-2]
- id: agg-quorum
  source: "0x7d4e742018fb52e48b08be73d041c18b21de6fb5"
  file: "src/OCR2Aggregator.sol"
  line: 665
  has: "require(rs.length == hotVars.f + 1, \"wrong number of signatures\");"
  says: "a report carries f + 1 node signatures"
  for: [evidence-2, notes]
- id: agg-bound
  call: "0x7d4e742018fb52e48b08be73d041c18b21de6fb5"
  fn: "minAnswer()(int256)"
  is: 1
  says: "the aggregator accepts any answer down to 1"
  for: [what, notes]
- id: feed-owner
  call: "0x5f4ec3df9cbd43714fe2740f5e3616155c5b8419"
  fn: "owner()(address)"
  is: "0x21f73d42eb58ba49ddb685dc29d3bf5c0f0373ca"
  says: "the Chainlink proxy's owner 0x21f73d42 can point it at another aggregator"
  for: [notes]
- id: router-set
  source: "0x83b3b76873d36a28440cf53371df404c42497136"
  file: "lib/euler-price-oracle/src/EulerRouter.sol"
  line: 56
  has: "function govSetConfig(address base, address quote, address oracle) external onlyEVCAccountOwner onlyGovernor {"
  says: "the router's governor sets the adapter for a pair"
  for: [justification, action, notes]
- id: router-gov
  call: "0x83b3b76873d36a28440cf53371df404c42497136"
  fn: "governor()(address)"
  is: "0x060db084bf41872861f175d83f3cb1b5566dfea3"
  says: "the router's governor is the Safe 0x060db084"
  for: [justification, action, notes]
- id: vault-gov
  call: "0xbc4b4ac47582c3e38ce5940b80da65401f4628f1"
  fn: "governorAdmin()(address)"
  is: "0x060db084bf41872861f175d83f3cb1b5566dfea3"
  says: "the vault's governor, which sets its collateral LTVs, is the same Safe"
  for: [justification, notes]
- id: safe-threshold
  call: "0x060db084bf41872861f175d83f3cb1b5566dfea3"
  fn: "getThreshold()(uint256)"
  is: 1
  says: "the Safe acts on one owner's signature"
  for: [justification, notes]
- id: safe-owners
  call: "0x060db084bf41872861f175d83f3cb1b5566dfea3"
  data: "0xa0e67e2b"
  is: "0x00000000000000000000000000000000000000000000000000000000000000200000000000000000000000000000000000000000000000000000000000000002000000000000000000000000349bb895db64f74ab9788693a16ee03776195504000000000000000000000000aa10a4d3fc764f8d0a7ce9e2adf54aa4d36251c7"
  says: "the Safe has two owners, 0x349bb895 and 0xaa10a4d3"
  for: [notes]
- id: upgrade-admin
  call: "0x29a56a1b8214d9cf7c5561811750d5cbdb45cc8e"
  fn: "upgradeAdmin()(address)"
  is: "0x2f13256e04022d6356d8ce8c53c7364e13dc1f3d"
  says: "the vault factory's upgrade admin is the FactoryGovernor 0x2f13256e"
  for: [admin, upgradeable]
- id: upgrade-set
  source: "0x29a56a1b8214d9cf7c5561811750d5cbdb45cc8e"
  file: "lib/euler-vault-kit/src/GenericFactory/GenericFactory.sol"
  line: 154
  has: "function setImplementation(address newImplementation) external nonReentrant adminOnly {"
  says: "the upgrade admin sets the implementation the factory's upgradeable vaults run"
  for: [admin, upgradeable]
- id: v-cash
  call: "0x7f39c581f595b53c5cb19bd0b3f8da6c935e2ca0"
  fn: "balanceOf(address)(uint256)"
  args: ["0xbc4b4ac47582c3e38ce5940b80da65401f4628f1"]
  is: 484628964250082306402
  says: "the vault holds 484.63 wstETH that a borrow can take"
  for: [notes]
- id: set-eth
  call: "0x83b3b76873d36a28440cf53371df404c42497136"
  data: "0x06c570c1000000000000000000000000c02aaa39b223fe8d0a0e5c4f27ead9083c756cc20000000000000000000000000000000000000000000000000000000000000348000000000000000000000000aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
  from: "0x060db084bf41872861f175d83f3cb1b5566dfea3"
  is: "0x"
  says: "the Safe can name another feed for ETH"
  for: [justification, action, notes]
- id: set-wsteth
  call: "0x83b3b76873d36a28440cf53371df404c42497136"
  data: "0x06c570c10000000000000000000000007f39c581f595b53c5cb19bd0b3f8da6c935e2ca00000000000000000000000000000000000000000000000000000000000000348000000000000000000000000aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
  from: "0x060db084bf41872861f175d83f3cb1b5566dfea3"
  is: "0x"
  says: "and another adapter for wstETH"
  for: [justification, action, notes, evidence-2]
- id: set-stranger
  call: "0x83b3b76873d36a28440cf53371df404c42497136"
  data: "0x06c570c10000000000000000000000007f39c581f595b53c5cb19bd0b3f8da6c935e2ca00000000000000000000000000000000000000000000000000000000000000348000000000000000000000000aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
  from: "0x000000000000000000000000000000000000dead"
  reverts_with: "0xf9e36c03"
  says: "another account cannot"
  for: [notes]
- id: false-price
  call: "0x060db084bf41872861f175d83f3cb1b5566dfea3"
  data: "0x00000000"
  from: "0x1111111111111111111111111111111111111111"
  is: "0x000000000000000000000000000000000000000000000000000472480512015e"
  override: {"0x5f4ec3df9cbd43714fe2740f5e3616155c5b8419": {"code": "0x7f00000000000000000000000000000000000000000000000700000000000092166000527f00000000000000000000000000000000000000000000000000000000000186a06020527f000000000000000000000000000000000000000000000000000000006b1aa35e6040527f000000000000000000000000000000000000000000000000000000006b1aa37b6060527f000000000000000000000000000000000000000000000007000000000000921660805260a05ff3"}, "0xaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa": {"code": "0x7f000000000000000000000000000000000000000000000064a2c92741d4130a7d60005260205ff3"}, "0x060db084bf41872861f175d83f3cb1b5566dfea3": {"code": "0x7fae68676c0000000000000000000000000000000000000000000000000de0b6b36000527fa76400000000000000000000000000007f39c581f595b53c5cb19bd0b3f8da6c6020527f935e2ca0000000000000000000000000000000000000000000000000000000006040527f000003480000000000000000000000000000000000000000000000000000000060605260205f60645f7383b3b76873d36a28440cf53371df404c424971365afa5060205ff3"}}
  says: "with a false ETH price the router quotes one wstETH at $0.001"
  for: [what, notes]
- id: false-price-one-setting
  call: "0x060db084bf41872861f175d83f3cb1b5566dfea3"
  data: "0x00000000"
  from: "0x1111111111111111111111111111111111111111"
  is: "0x000000000000000000000000000000000000000000000000000472480512015e"
  override: {"0x5f4ec3df9cbd43714fe2740f5e3616155c5b8419": {"code": "0x7f00000000000000000000000000000000000000000000000700000000000092166000527f00000000000000000000000000000000000000000000000000000000000186a06020527f000000000000000000000000000000000000000000000000000000006b1aa35e6040527f000000000000000000000000000000000000000000000000000000006b1aa37b6060527f000000000000000000000000000000000000000000000007000000000000921660805260a05ff3"}, "0xaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa": {"code": "0x7f000000000000000000000000000000000000000000000064a2c92741d4130a7d60005260205ff3"}, "0x060db084bf41872861f175d83f3cb1b5566dfea3": {"code": "0x7f06c570c1000000000000000000000000c02aaa39b223fe8d0a0e5c4f27ead9086000527f3c756cc2000000000000000000000000000000000000000000000000000000006020527f00000348000000000000000000000000aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa6040527faaaaaaaa000000000000000000000000000000000000000000000000000000006060525f5f60645f5f7383b3b76873d36a28440cf53371df404c424971365af16100b8573d5f5f3e3d5ffd5b7fae68676c0000000000000000000000000000000000000000000000000de0b6b36000527fa76400000000000000000000000000007f39c581f595b53c5cb19bd0b3f8da6c6020527f935e2ca0000000000000000000000000000000000000000000000000000000006040527f000003480000000000000000000000000000000000000000000000000000000060605260205f60645f7383b3b76873d36a28440cf53371df404c424971365afa5060205ff3"}}
  says: "with only the ETH feed switched to a test one, it still does"
  for: [justification, action, evidence-2, notes]
- id: false-price-both
  call: "0x060db084bf41872861f175d83f3cb1b5566dfea3"
  data: "0x00000000"
  from: "0x1111111111111111111111111111111111111111"
  is: "0x000000000000000000000000000000000000000000000064a2c92741d4130a7d"
  override: {"0x5f4ec3df9cbd43714fe2740f5e3616155c5b8419": {"code": "0x7f00000000000000000000000000000000000000000000000700000000000092166000527f00000000000000000000000000000000000000000000000000000000000186a06020527f000000000000000000000000000000000000000000000000000000006b1aa35e6040527f000000000000000000000000000000000000000000000000000000006b1aa37b6060527f000000000000000000000000000000000000000000000007000000000000921660805260a05ff3"}, "0xaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa": {"code": "0x7f000000000000000000000000000000000000000000000064a2c92741d4130a7d60005260205ff3"}, "0x060db084bf41872861f175d83f3cb1b5566dfea3": {"code": "0x7f06c570c1000000000000000000000000c02aaa39b223fe8d0a0e5c4f27ead9086000527f3c756cc2000000000000000000000000000000000000000000000000000000006020527f00000348000000000000000000000000aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa6040527faaaaaaaa000000000000000000000000000000000000000000000000000000006060525f5f60645f5f7383b3b76873d36a28440cf53371df404c424971365af16100b8573d5f5f3e3d5ffd5b7f06c570c10000000000000000000000007f39c581f595b53c5cb19bd0b3f8da6c6000527f935e2ca0000000000000000000000000000000000000000000000000000000006020527f00000348000000000000000000000000aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa6040527faaaaaaaa000000000000000000000000000000000000000000000000000000006060525f5f60645f5f7383b3b76873d36a28440cf53371df404c424971365af1610171573d5f5f3e3d5ffd5b7fae68676c0000000000000000000000000000000000000000000000000de0b6b36000527fa76400000000000000000000000000007f39c581f595b53c5cb19bd0b3f8da6c6020527f935e2ca0000000000000000000000000000000000000000000000000000000006040527f000003480000000000000000000000000000000000000000000000000000000060605260205f60645f7383b3b76873d36a28440cf53371df404c424971365afa5060205ff3"}}
  says: "with the wstETH adapter switched too, it quotes the real $1,856.40"
  for: [justification, action, evidence-2, notes]
sources:
- who: "skylenet:T-01a26128-f84c-70d0-8530-c8ed1bfbbfd8"
  date: 2026-12-10
  by: ai-assisted
  verdict: reported
reviews:
- who: "parithosh:01a25a43-beea, claude"
  date: 2026-12-10
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: debt valued via router getQuotes (LiquidityUtils.sol:92) whose wstETH/USD cross leg reads Chainlink ETH/USD, f+1 ecrecover sigs (OCR2Aggregator.sol:665,677); node re-read matches"
  claims: "ec6eefccb772824717f85d137fd4285627dd253bc0a33fb85c3f62312d94c30f"
- who: "CPerezz:census-01a28342-StampE, Claude"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: Checks show ewstETH-2 values debt via the ETH/USD feed twice (cross adapter); the $0.001 and $1,856.40 quotes match the router's own oracle at the block; sibling cards are other addresses."
  claims: "df209da79053a86aa291bbbeda2d24af04258741fe4f59f0f400ccb5509f9181"
related: []
---

## What happens

Euler's ewstETH-2 vault lends wstETH, whose debt its price router values at Chainlink's ETH / USD report, signed by a committee of node keys with ECDSA. A forged low ETH price shrinks a debt, so a borrower with eUSDC-2 collateral withdraws the wstETH the vault holds.

## Evidence

- [checkLiquidity](https://etherscan.io/address/0x8ff1c814719096b61abf00bb46ead0c9a529dd7d#code) values a borrower's debt through the vault's price router and lets a borrow through when collateral exceeds it; a borrow is paid from cash.
- The [price router](https://etherscan.io/address/0x83b3b76873d36a28440cf53371df404c42497136#code) quotes ETH from the [ETH / USD aggregator](https://etherscan.io/address/0x7d4e742018fb52e48b08be73d041c18b21de6fb5#code), which needs f + 1 ECDSA signatures. It prices wstETH by a second setting, with the same feed inside.

## Reviewer notes

### Mechanism

borrow (Borrowing.sol line 65) pays from the vault's cash (lines 71, 75); the EVC then runs checkAccountStatus, whose checkLiquidity passes when collateral exceeds debt (LiquidityUtils line 51). The debt is valued with getQuotes on the vault's oracle (line 92), the EulerRouter 0x83b3b768, which prices wstETH through the CrossAdapter 0x6fa8e731, whose WETH / USD leg is the ChainlinkOracle adapter 0x10674c8c and whose wstETH / WETH leg is the Lido rate adapter 0x7c37ab8c (router line 96). The Chainlink adapter takes latestRoundData from the ETH / USD proxy 0x5f4ec3df and rejects only a non-positive or stale answer (lines 66-69). The proxy reads OCR aggregator 0x7d4e7420: a report needs exactly f + 1 signatures (line 665), each recovered with ecrecover (line 677); minAnswer is 1. A forged ETH price near zero values any wstETH debt near zero, so an eUSDC-2 deposit (81% LTV), priced by a separate USDC / USD adapter, borrows all the vault's idle wstETH.

### Checks

- Value basis held: what the vault holds at block 26,600,000, priced by the scaffold; its idle cash is 484.63 wstETH (check v-cash). The vault shares router 0x83b3b768 and governor with Euler's other Prime vaults (eUSDC-2, eWETH-2, ewstETH-2, eUSDT-2), each filed on its own.
- Who can fix it: the router's governor, the Safe 0x060db084 with a threshold of 1 and two owners, sets the adapter for any pair with govSetConfig (line 56), and is also the vault's governor. Rated MEDIUM (step 3): that setting can only name another price feed, and none whose reports carry post-quantum signatures exists yet (the owner's census session, 2026-12-26). Two settings are involved: the ETH / USD pair, and the wstETH / USD pair, whose cross adapter 0x6fa8e731 keeps its own ETH / USD leg. Simulated with a false ETH price: with only the first changed, the router still quotes wstETH at $0.001; with both changed, at $1,856.40. Chainlink's proxy owner 0x21f73d42 can also point ETH / USD at another aggregator.
- Upgrades: the vault is a beacon proxy of the factory 0x29a56a1b, whose upgradeAdmin, the FactoryGovernor 0x2f13256e, sets the implementation (line 154).
- Only the ETH / USD path was followed; other collateral adapters of this vault were not read.
- EIP-1967 beacon slot at block 26,600,000: beacon 0x29a56a1b8214d9cf7c5561811750d5cbdb45cc8e, implementation() 0x8ff1c814719096b61abf00bb46ead0c9a529dd7d
- Sourcify/Blockscout for 0xbc4b4ac47582c3e38ce5940b80da65401f4628f1: verified, name BeaconProxy
- Sourcify/Blockscout for 0x8ff1c814719096b61abf00bb46ead0c9a529dd7d: verified, name EVault
- value at block 26,600,000: 0.00 ETH + 2 priced tokens = $892,634

### History

- 2026-12-10: scaffolded by tools/new_finding.py at block 26600000.
- 2026-12-10: judgment written for issue #1276; proposed LOW (a governor Safe changes a setting).
- 2026-12-26: LOW to MEDIUM (#5330): a setting that can only name something with no post-quantum version yet is not a fix (the owner's census session, 2026-12-26).
