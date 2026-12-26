---
id: evault-797dd806-oracle-committee-price
format: 2
title: "Euler's eUSDC-2 vault lends on oracle reports a quantum computer could forge"
status: confirmed
severity: MEDIUM
justification: "A forged ETH price lets a borrower take the vault's USDC; the Safe can switch feeds, but no post-quantum one exists yet."
category: quantum-exposure
pattern: PQ-5
study:
as_of: 2026-12-10
block: 26600000
contract:
  address: "0x797dd80692c3b2dadabce8e30c07fde5307d48a9"
  name: "EVault"
  project: euler
  label:
  code: verified
  code_url: https://etherscan.io/address/0x797dd80692c3b2dadabce8e30c07fde5307d48a9#code
  proxy_of: "0x8ff1c814719096b61abf00bb46ead0c9a529dd7d"
  copies: 1
  family:
  upgradeable: "yes"
  admin: "0x2f13256e04022d6356d8ce8c53c7364e13dc1f3d"
value:
  usd: 540445
  whose: users
  basis: held
activity:
  txs_90d:
  last:
impact: funds-loss
action: "Build or find an ETH / USD feed with post-quantum signatures, then name it in the vault's price router."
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
- id: coll-value
  source: "0x8ff1c814719096b61abf00bb46ead0c9a529dd7d"
  file: "lib/euler-vault-kit/src/EVault/shared/LiquidityUtils.sol"
  line: 116
  has: "(currentCollateralValue,) = vaultCache.oracle.getQuotes(balance, collateral, vaultCache.unitOfAccount);"
  says: "each collateral is valued by the vault's price router"
  for: [what, evidence-1]
- id: coll-ltv
  call: "0x797dd80692c3b2dadabce8e30c07fde5307d48a9"
  fn: "LTVBorrow(address)(uint16)"
  args: ["0xd8b27cf359b7d15710a5be299af6e7bf904984c2"]
  is: 8400
  says: "the vault lends against eWETH-2 at a borrow LTV of 84%"
  for: [what, notes]
- id: coll-resolve
  call: "0x83b3b76873d36a28440cf53371df404c42497136"
  fn: "resolvedVaults(address)(address)"
  args: ["0xd8b27cf359b7d15710a5be299af6e7bf904984c2"]
  is: "0xc02aaa39b223fe8d0a0e5c4f27ead9083c756cc2"
  says: "the router prices eWETH-2 shares as the WETH they redeem for"
  for: [what, notes]
- id: project
  source: "0x8ff1c814719096b61abf00bb46ead0c9a529dd7d"
  file: "lib/euler-vault-kit/src/EVault/EVault.sol"
  line: 9
  has: "/// @author Euler Labs (https://www.eulerlabs.com/)"
  says: "the verified source names Euler Labs"
  for: [project]
- id: vault-router
  call: "0x797dd80692c3b2dadabce8e30c07fde5307d48a9"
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
  args: ["0xc02aaa39b223fe8d0a0e5c4f27ead9083c756cc2", "0x0000000000000000000000000000000000000348"]
  is: "0x10674c8c1ae2072d4a75fe83f1e159425fd84e1d"
  says: "the router prices WETH in dollars through the Chainlink adapter 0x10674c8c"
  for: [what, evidence-2, notes]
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
  fn: "maxAnswer()(int256)"
  is: 95780971304118053647396689196894323976171195136475135
  says: "the aggregator's upper bound on an answer is far above any real price"
  for: [notes]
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
  call: "0x797dd80692c3b2dadabce8e30c07fde5307d48a9"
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
  call: "0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48"
  fn: "balanceOf(address)(uint256)"
  args: ["0x797dd80692c3b2dadabce8e30c07fde5307d48a9"]
  is: 540479756933
  says: "the vault holds 540,479 USDC that a borrow can take"
  for: [notes]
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
  note: "tools/verify_card.py, another model, from --prepare: All checks pass at block 26600000: vault oracle router 0x83b3b768 -> Chainlink adapter -> OCR2 aggregator with f+1 ecrecover signatures; router governor Safe 0x060db084 (v1.4.1, threshold 1)."
  claims: "ce78cad971efac66eb86ebb1296ae0790f943e9497e2e18316230d37d3e8040c"
- who: "CPerezz:census-01a28342-StampE, Claude"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: Checks show eUSDC-2 pays borrows from cash after checkLiquidity, valuing eWETH-2 collateral via the router's ETH/USD OCR feed (ECDSA f+1); sibling vault cards are other addresses."
  claims: "f39fe229a875d18bd7e1394c2a423b2e2fbb588edae201eca0f8f1591e4ec8d1"
related: []
---

## What happens

Euler's eUSDC-2 vault lends USDC against eWETH-2 deposits, which its price router values at Chainlink's ETH / USD report, signed by a committee of node keys with ECDSA. A forged high ETH price lets a borrower withdraw the USDC the vault holds.

## Evidence

- [checkLiquidity](https://etherscan.io/address/0x8ff1c814719096b61abf00bb46ead0c9a529dd7d#code) lets a borrow through when collateral, valued by the vault's price router, exceeds the debt; a borrow is paid from the vault's cash.
- The [price router](https://etherscan.io/address/0x83b3b76873d36a28440cf53371df404c42497136#code) quotes ETH from the [ETH / USD aggregator](https://etherscan.io/address/0x7d4e742018fb52e48b08be73d041c18b21de6fb5#code), which needs f + 1 node signatures checked with ECDSA.

## Reviewer notes

### Mechanism

borrow (Borrowing.sol line 65) pays from the vault's cash (lines 71, 75); the EVC then runs checkAccountStatus, whose checkLiquidity passes when collateral exceeds debt (LiquidityUtils line 51). Collateral is valued with getQuotes on the vault's oracle (line 116), the EulerRouter 0x83b3b768, which prices eWETH-2 shares as WETH (resolvedVaults) and WETH through the ChainlinkOracle adapter 0x10674c8c (router line 96). The adapter takes latestRoundData from the ETH / USD proxy 0x5f4ec3df and rejects only a non-positive or stale answer (lines 66-69). The proxy reads OCR aggregator 0x7d4e7420: a report needs exactly f + 1 signatures (line 665), each recovered with ecrecover (line 677); maxAnswer is about 9.6e52. A small eWETH-2 deposit at a forged high ETH price, at the 84% LTV, borrows the vault's idle USDC. A forged low price also lets liquidations seize healthy positions.

### Checks

- Value basis held: what the vault holds at block 26,600,000, priced by the scaffold; its idle cash is 540,479 USDC (check v-cash). The vault shares router 0x83b3b768 and governor with Euler's other Prime vaults (eUSDC-2, eWETH-2, ewstETH-2, eUSDT-2), each filed on its own.
- Who can fix it: the router's governor, the Safe 0x060db084 with a threshold of 1 and two owners, sets the adapter for any pair with govSetConfig (line 56), and is also the vault's governor. Rated MEDIUM (step 3): that setting can only name another price feed, and none whose reports carry post-quantum signatures exists yet (the owner's census session, 2026-12-26). Chainlink's proxy owner 0x21f73d42 can also point ETH / USD at another aggregator.
- Upgrades: the vault is a beacon proxy of the factory 0x29a56a1b, whose upgradeAdmin, the FactoryGovernor 0x2f13256e, sets the implementation (line 154).
- Only the ETH / USD path was followed; other collateral adapters of this vault were not read.
- eth_getCode at block 26,600,000: 366 bytes
- EIP-1967 beacon slot at block 26,600,000: beacon 0x29a56a1b8214d9cf7c5561811750d5cbdb45cc8e, implementation() 0x8ff1c814719096b61abf00bb46ead0c9a529dd7d
- owner() of the beacon at block 26,600,000: no answer
- Sourcify/Blockscout for 0x797dd80692c3b2dadabce8e30c07fde5307d48a9: verified, name BeaconProxy
- Sourcify/Blockscout for 0x8ff1c814719096b61abf00bb46ead0c9a529dd7d: verified, name EVault
- value at block 26,600,000: 0.00 ETH + 2 priced tokens = $540,445

### History

- 2026-12-10: scaffolded by tools/new_finding.py at block 26600000.
- 2026-12-10: judgment written for issue #1276; proposed LOW (a governor Safe changes a setting).
- 2026-12-26: LOW to MEDIUM (#5330): a setting that can only name something with no post-quantum version yet is not a fix (the owner's census session, 2026-12-26).
