---
id: eulerrouter-f16977be-oracle-committee-price
format: 2
title: "Euler's eUSDC-132 price router trusts a report a quantum computer could forge"
status: confirmed
severity: MEDIUM
justification: "A forged USDC report shrinks eUSDC-132's debt value; its Safe can switch feeds, but no post-quantum one exists yet."
category: quantum-exposure
pattern: PQ-5
study:
as_of: 2026-12-10
block: 26600000
contract:
  address: "0xf16977be89ed783ceecad338a38771315e355d20"
  name:
  project: euler
  label:
  code: bytecode
  code_url: https://etherscan.io/address/0xf16977be89ed783ceecad338a38771315e355d20#code
  proxy_of:
  copies: 1
  family:
  upgradeable: config-only
  admin: "0xb3cf59a5f12ca319861376c5e63eef4790a42b44"
value:
  usd: 0
  whose: users
  basis: held
activity:
  txs_90d:
  last:
impact: funds-loss
action: "Point the router's USDC / USD pair at a feed verified with post-quantum signatures once one exists."
evidence_level: source
checks:
- id: same-code
  call: "0x1111111111111111111111111111111111111111"
  data: "0x00000000"
  override: {"0x1111111111111111111111111111111111111111": {"code": "0x73f16977be89ed783ceecad338a38771315e355d203f7383b3b76873d36a28440cf53371df404c424971363f1460005260206000f3"}}
  is: "0x0000000000000000000000000000000000000000000000000000000000000001"
  says: "the router runs exactly the code of 0x83b3b768, an EulerRouter whose source is verified"
  for: [what, evidence-1, justification, action, upgradeable, admin, project, notes]
- id: router-gov-set
  source: "0x83b3b76873d36a28440cf53371df404c42497136"
  file: "lib/euler-price-oracle/src/EulerRouter.sol"
  line: 56
  has: "function govSetConfig(address base, address quote, address oracle) external onlyEVCAccountOwner onlyGovernor {"
  says: "only the router's governor sets the oracle for a pair"
  for: [justification, action, upgradeable, admin]
- id: router-getquote
  source: "0x83b3b76873d36a28440cf53371df404c42497136"
  file: "lib/euler-price-oracle/src/EulerRouter.sol"
  line: 88
  has: "return IPriceOracle(oracle).getQuote(inAmount, base, quote);"
  says: "a quote is answered by the oracle configured for the pair"
  for: [what, evidence-1]
- id: router-resolve
  source: "0x83b3b76873d36a28440cf53371df404c42497136"
  file: "lib/euler-price-oracle/src/EulerRouter.sol"
  line: 123
  has: "function resolveOracle(uint256 inAmount, address base, address quote)"
  says: "the router resolves an ERC4626 collateral to its asset before it looks up a pair"
  for: [what, evidence-1, notes]
- id: project
  source: "0x83b3b76873d36a28440cf53371df404c42497136"
  file: "lib/euler-price-oracle/src/EulerRouter.sol"
  line: 11
  has: "@author Euler Labs (https://www.eulerlabs.com/)"
  says: "the verified source names Euler Labs"
  for: [project]
- id: only-governor
  source: "0x83b3b76873d36a28440cf53371df404c42497136"
  file: "lib/euler-price-oracle/src/lib/Governable.sol"
  line: 33
  has: "modifier onlyGovernor() {"
  says: "the governor is the only address that reaches the setter"
  for: [justification, action, upgradeable, admin]
- id: governor
  call: "0xf16977be89ed783ceecad338a38771315e355d20"
  fn: "governor()(address)"
  is: "0xb3cf59a5f12ca319861376c5e63eef4790a42b44"
  says: "the router's governor is 0xb3cf59a5"
  for: [admin, justification, action, upgradeable]
- id: pair-usdc
  call: "0xf16977be89ed783ceecad338a38771315e355d20"
  fn: "getConfiguredOracle(address,address)(address)"
  args: ["0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48", "0x0000000000000000000000000000000000000348"]
  is: "0x6213f24332d35519039f2afa7e3bffe105a37d3f"
  says: "the router prices USDC in USD through this adapter"
  for: [what, evidence-2]
- id: adapter-feed
  call: "0x6213f24332d35519039f2afa7e3bffe105a37d3f"
  fn: "feed()(address)"
  is: "0x8fffffd4afb6115b954bd326cbe7b4ba576818f6"
  says: "the adapter reads this Chainlink proxy"
  for: [evidence-2, notes]
- id: adapter-pair
  call: "0x6213f24332d35519039f2afa7e3bffe105a37d3f"
  fn: "base()(address)"
  is: "0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48"
  says: "the adapter's base is USDC"
  for: [evidence-2, notes]
- id: adapter-quote
  call: "0x6213f24332d35519039f2afa7e3bffe105a37d3f"
  fn: "quote()(address)"
  is: "0x0000000000000000000000000000000000000348"
  says: "the adapter's quote is USD"
  for: [evidence-2, notes]
- id: adapter-staleness
  call: "0x6213f24332d35519039f2afa7e3bffe105a37d3f"
  fn: "maxStaleness()(uint256)"
  is: 90000
  says: "the adapter refuses an answer older than 25 hours"
  for: [notes]
- id: feed-desc
  call: "0x8fffffd4afb6115b954bd326cbe7b4ba576818f6"
  fn: "description()(string)"
  is: "USDC / USD"
  says: "the proxy names itself USDC / USD"
  for: [evidence-2]
- id: feed-agg
  call: "0x8fffffd4afb6115b954bd326cbe7b4ba576818f6"
  fn: "aggregator()(address)"
  is: "0x54bcc589d9743e521c64233706fc8cb36d275b07"
  says: "the proxy reads this OCR aggregator"
  for: [evidence-2]
- id: adapter-read
  source: "0x6213f24332d35519039f2afa7e3bffe105a37d3f"
  file: "lib/euler-price-oracle/src/adapter/chainlink/ChainlinkOracle.sol"
  line: 66
  has: "(, int256 answer,, uint256 updatedAt,) = AggregatorV3Interface(feed).latestRoundData();"
  says: "the adapter's price is the feed's latest answer"
  for: [what, evidence-2]
- id: adapter-stale-check
  source: "0x6213f24332d35519039f2afa7e3bffe105a37d3f"
  file: "lib/euler-price-oracle/src/adapter/chainlink/ChainlinkOracle.sol"
  line: 69
  has: "if (staleness > maxStaleness) revert Errors.PriceOracle_TooStale(staleness, maxStaleness);"
  says: "an answer older than the bound is refused; a fresh forged one passes"
  for: [notes]
- id: agg-sig
  source: "0x54bcc589d9743e521c64233706fc8cb36d275b07"
  file: "src/OCR2Aggregator.sol"
  line: 677
  has: "address signerAddress = ecrecover(h, uint8(rawVs[i])+27, rs[i], ss[i]);"
  says: "each node signature on a report is checked with ECDSA recovery"
  for: [what, evidence-3]
- id: agg-count
  source: "0x54bcc589d9743e521c64233706fc8cb36d275b07"
  file: "src/OCR2Aggregator.sol"
  line: 665
  has: "require(rs.length == hotVars.f + 1, \"wrong number of signatures\");"
  says: "a report needs f + 1 signatures"
  for: [notes]
- id: vault-liability
  source: "0x8ff1c814719096b61abf00bb46ead0c9a529dd7d"
  file: "lib/euler-vault-kit/src/EVault/shared/LiquidityUtils.sol"
  line: 89
  has: "value = vaultCache.oracle.getQuote(owedAssets, address(vaultCache.asset), vaultCache.unitOfAccount);"
  says: "a vault prices its own asset, its debt, through this router"
  for: [what, notes]
- id: vault-collateral
  source: "0x8ff1c814719096b61abf00bb46ead0c9a529dd7d"
  file: "lib/euler-vault-kit/src/EVault/shared/LiquidityUtils.sol"
  line: 113
  has: "currentCollateralValue = vaultCache.oracle.getQuote(balance, collateral, vaultCache.unitOfAccount);"
  says: "a vault prices each collateral through this router"
  for: [what, notes]
- id: vault-oracle
  call: "0xf26c68e6d26f725858e7cc353ee30e43adf0b732"
  fn: "oracle()(address)"
  is: "0xf16977be89ed783ceecad338a38771315e355d20"
  says: "eUSDC-132 names this router as its oracle"
  for: [what, notes]
- id: vault-oracle-2
  call: "0xa10bdc927d70325326d71fa7971f7b0e4afff702"
  fn: "oracle()(address)"
  is: "0xf16977be89ed783ceecad338a38771315e355d20"
  says: "eHYBOND-1 names this router as its oracle"
  for: [what, notes]

- id: safe-threshold
  call: "0xb3cf59a5f12ca319861376c5e63eef4790a42b44"
  fn: "getThreshold()(uint256)"
  is: 3
  says: "the Safe acts on three owners' signatures"
  for: [justification, notes]
- id: safe-owners
  call: "0xb3cf59a5f12ca319861376c5e63eef4790a42b44"
  data: "0xa0e67e2b"
  is: "0x00000000000000000000000000000000000000000000000000000000000000200000000000000000000000000000000000000000000000000000000000000006000000000000000000000000be5f13f80d7b13a47a1a5021f43fd7e88bbc0f0d000000000000000000000000136839c9e969792743dd886904070aab031b9872000000000000000000000000ea228caf98b22de75f4c34a2d762dfffe958d98b00000000000000000000000078bae3c309c999f05a1eba243c71d06b0f3203ff0000000000000000000000008c5fdde03dfd6ac0d3d492321974f2ff573de1bd00000000000000000000000022965d7c0877bac81ca48a7ef80cdcbda0e8171a"
  says: "the Safe has six owners"
  for: [notes]
sources:
- who: "skylenet:T-01a26241-0c96-7246-b52e-e3d612eddbb8"
  date: 2026-12-10
  by: ai-assisted
  verdict: reported
reviews:
- who: "casparschwa:T-01a26287-60ca-704a-8c10-d31a92fc1703, Claude (Anthropic)"
  date: 2026-12-11
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: router returns the configured ChainlinkOracle adapter quote (EulerRouter.sol 88); USDC / USD OCR aggregator checks f+1 ecrecover sigs (665, 677); governor Safe can repoint (56)"
  claims: "9a848b1864096c18004daecab9fbf8c1358fc4a672cff65d8f067e38e6d63ca1"
- who: "CPerezz:census-01a28342-StampE, Claude"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: Checks show this same-code router resolves USDC/USD to the Chainlink adapter over the ECDSA-signed OCR feed, with its own governor Safe able to switch feeds; no other card covers this address."
  claims: "3e18ebd93bc44e80259af9db40045605f98c6ca379ac943b09a152acf052e733"
related: []
---

## What happens

Euler's price router prices loans for Euler vaults. For eUSDC-132 it prices USDC, the vault's debt asset, with an Euler adapter over Chainlink's USDC / USD report, signed by node keys with ECDSA; a forged low report shrinks the debt value, so a borrower can over-borrow.

## Evidence

- The [router](https://etherscan.io/address/0xf16977be89ed783ceecad338a38771315e355d20#code) runs the code of [a verified one](https://etherscan.io/address/0x83b3b76873d36a28440cf53371df404c42497136#code): it resolves a pair to a configured oracle and calls its getQuote.
- For USDC / USD it returns a [ChainlinkOracle adapter](https://etherscan.io/address/0x6213f24332d35519039f2afa7e3bffe105a37d3f#code) over the USDC / USD feed.
- The feed's [OCR aggregator](https://etherscan.io/address/0x54bcc589d9743e521c64233706fc8cb36d275b07#code) recovers every node signature with ecrecover; a report needs f + 1 keys.

## Reviewer notes

### Mechanism

EulerRouter.getQuote (line 84) resolves the pair with resolveOracle (line 123) and calls getQuote on the configured oracle (line 88). getConfiguredOracle(USDC, USD) returns the Euler ChainlinkOracle adapter 0x6213f24332d35519039f2afa7e3bffe105a37d3f, whose feed() is 0x8fffffd4afb6115b954bd326cbe7b4ba576818f6 (description "USDC / USD", aggregator 0x54bcc589d9743e521c64233706fc8cb36d275b07), base USDC and quote USD. Its other pair, for HYBOND, was not read here. The adapter reads latestRoundData (ChainlinkOracle.sol line 66) and refuses an answer older than 90000 seconds (line 69); a fresh forged answer passes. Each aggregator needs f + 1 signatures (OCR2Aggregator.sol line 665), recovered with ecrecover (line 677). eUSDC-132 names this router as its oracle and prices its debt asset USDC through it (LiquidityUtils line 89). eHYBOND-1 also names this router (check vault-oracle-2). The governor 0xb3cf59a5f12ca319861376c5e63eef4790a42b44 (a Safe with a threshold of 3 and six owners) can repoint any pair with govSetConfig (line 56).

### Checks

- What the router holds: $0 at block 26,600,000. It holds no funds; the value at risk is what the vaults that name it lend against a price it returns.
- Who can fix it: the governor 0xb3cf59a5f12ca319861376c5e63eef4790a42b44 (a Safe with a threshold of 3 and six owners) sets any pair with govSetConfig (line 56). Rated MEDIUM (step 3): that setting can only name another price feed, and none with post-quantum signatures exists yet (the owner's census session, 2026-12-26).
- The router is not upgradeable; only its configuration changes, so config-only is stated with the govSetConfig and governor checks.
- eth_getCode at block 26,600,000: 4,597 bytes; EIP-1967, EIP-1822, beacon and ZeppelinOS slots empty; no DELEGATECALL opcode and no upgrade selector. owner() and admin() gave no answer.
- Source: Etherscan shows only a Similar Match, so the source checks read 0x83b3b768, whose code is the same byte for byte. value: 0.00 ETH + 0 priced tokens = $0

### History

- 2026-12-10: scaffolded by tools/new_finding.py at block 26600000.
- 2026-12-10: judgment written for issue #1276; proposed LOW (a governor Safe changes a setting).
- 2026-12-11: checked by casparschwa (Claude): the governor Safe's threshold and owners read; unbacked pair and vault counts dropped; LOW kept.
- 2026-12-26: LOW to MEDIUM (#5330): a setting that can only name something with no post-quantum version yet is not a fix (the owner's census session, 2026-12-26).
