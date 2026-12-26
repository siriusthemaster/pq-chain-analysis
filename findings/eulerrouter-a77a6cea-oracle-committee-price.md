---
id: eulerrouter-a77a6cea-oracle-committee-price
format: 2
title: "Euler's shared price router trusts reports a quantum computer could forge"
status: confirmed
severity: MEDIUM
justification: "A forged USDC report misprices loans in the vaults that use it; its Safe can switch feeds, but no safe one exists."
category: quantum-exposure
pattern: PQ-5
study:
as_of: 2026-12-10
block: 26600000
contract:
  address: "0xa77a6ceabd36b261c4ddea5a7528efed7299f627"
  name: "EulerRouter"
  project: euler
  label:
  code: verified
  code_url: https://etherscan.io/address/0xa77a6ceabd36b261c4ddea5a7528efed7299f627#code
  proxy_of:
  copies: 1
  family:
  upgradeable: config-only
  admin: "0x060db084bf41872861f175d83f3cb1b5566dfea3"
value:
  usd: 0
  whose: users
  basis: held
activity:
  txs_90d:
  last:
impact: funds-loss
action: "Point the router's Chainlink-priced pairs at feeds verified with post-quantum signatures once they exist."
evidence_level: source
checks:
- id: router-gov-set
  source: "0xa77a6ceabd36b261c4ddea5a7528efed7299f627"
  file: "lib/euler-price-oracle/src/EulerRouter.sol"
  line: 56
  has: "function govSetConfig(address base, address quote, address oracle) external onlyEVCAccountOwner onlyGovernor {"
  says: "only the router's governor sets the oracle for a pair"
  for: [justification, action, upgradeable, admin]
- id: router-getquote
  source: "0xa77a6ceabd36b261c4ddea5a7528efed7299f627"
  file: "lib/euler-price-oracle/src/EulerRouter.sol"
  line: 88
  has: "return IPriceOracle(oracle).getQuote(inAmount, base, quote);"
  says: "a quote is answered by the oracle configured for the pair"
  for: [what, evidence-1]
- id: router-resolve
  source: "0xa77a6ceabd36b261c4ddea5a7528efed7299f627"
  file: "lib/euler-price-oracle/src/EulerRouter.sol"
  line: 123
  has: "function resolveOracle(uint256 inAmount, address base, address quote)"
  says: "the router resolves an ERC4626 collateral to its asset before it looks up a pair"
  for: [what, evidence-1, notes]
- id: project
  source: "0xa77a6ceabd36b261c4ddea5a7528efed7299f627"
  file: "lib/euler-price-oracle/src/EulerRouter.sol"
  line: 11
  has: "@author Euler Labs (https://www.eulerlabs.com/)"
  says: "the verified source names Euler Labs"
  for: [project]
- id: only-governor
  source: "0xa77a6ceabd36b261c4ddea5a7528efed7299f627"
  file: "lib/euler-price-oracle/src/lib/Governable.sol"
  line: 33
  has: "modifier onlyGovernor() {"
  says: "the governor is the only address that reaches the setter"
  for: [justification, action, upgradeable, admin]
- id: governor
  call: "0xa77a6ceabd36b261c4ddea5a7528efed7299f627"
  fn: "governor()(address)"
  is: "0x060db084bf41872861f175d83f3cb1b5566dfea3"
  says: "the router's governor is 0x060db084"
  for: [admin, justification, action, upgradeable]
- id: pair-usdc
  call: "0xa77a6ceabd36b261c4ddea5a7528efed7299f627"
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
  call: "0xe0a80d35bb6618cba260120b279d357978c42bce"
  fn: "oracle()(address)"
  is: "0xa77a6ceabd36b261c4ddea5a7528efed7299f627"
  says: "eUSDC-22 names this router as its oracle"
  for: [what, notes]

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
- id: held-usdc
  call: "0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48"
  fn: "balanceOf(address)(uint256)"
  args: ["0xa77a6ceabd36b261c4ddea5a7528efed7299f627"]
  is: 0
  says: "The router holds 0 USDC at the block"
  for: [notes]
- id: held-weth
  call: "0xc02aaa39b223fe8d0a0e5c4f27ead9083c756cc2"
  fn: "balanceOf(address)(uint256)"
  args: ["0xa77a6ceabd36b261c4ddea5a7528efed7299f627"]
  is: 0
  says: "The router holds 0 WETH at the block"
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
  claims: "3df7df042fa58c62d747f2dd664bbb5011029a8a7e884a6af23f02ba4b296821"
- who: "CPerezz:01a257fe, Claude (Anthropic)"
  date: 2026-12-11
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: Checks settle router->ChainlinkOracle adapter->OCR2 aggregator ecrecover (line 677, f+1), vault eUSDC-22 naming the router, and the governor Safe (threshold 1) that can switch the adapter."
  claims: "3647a5b08bc0d6f973948321b76a5e6061ce1e4b8857efc0bcb7a41582bbc5de"
- who: "CPerezz:census-01a28342-StampE, Claude"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: Checks show the router resolves USDC/USD to the ChainlinkOracle adapter over the OCR feed whose aggregator recovers node signatures with ecrecover; the Safe governs the router; no other card covers it."
  claims: "4cd361914fd98c57e04ecc6545d7ae614a58d9f8571206207ea21a93920030e7"
related: []
---

## What happens

Euler's price router prices the collateral and debt of many Euler vaults. For USDC it resolves to an Euler adapter over Chainlink's USDC / USD report, signed by node keys with ECDSA; a forged report changes what a vault lends against, so a borrower over-borrows.

## Evidence

- The [router](https://etherscan.io/address/0xa77a6ceabd36b261c4ddea5a7528efed7299f627#code) resolves a pair to a configured oracle and calls its getQuote.
- For USDC / USD it returns a [ChainlinkOracle adapter](https://etherscan.io/address/0x6213f24332d35519039f2afa7e3bffe105a37d3f#code) over the USDC / USD feed.
- The feed's [OCR aggregator](https://etherscan.io/address/0x54bcc589d9743e521c64233706fc8cb36d275b07#code) recovers every node signature with ecrecover; a report needs f + 1 keys.

## Reviewer notes

### Mechanism

EulerRouter.getQuote (line 84) resolves the pair with resolveOracle (line 123): a configured oracle for (base, quote), else an ERC4626 vault converted to its asset, else the fallback oracle, and calls getQuote on it (line 88). getConfiguredOracle(USDC, USD) returns the Euler ChainlinkOracle adapter 0x6213f24332d35519039f2afa7e3bffe105a37d3f, whose feed() is 0x8fffffd4afb6115b954bd326cbe7b4ba576818f6 (description "USDC / USD", aggregator 0x54bcc589d9743e521c64233706fc8cb36d275b07), base USDC and quote USD. The adapter reads latestRoundData (ChainlinkOracle.sol line 66) and refuses an answer older than 90000 seconds (line 69); a fresh forged answer passes. Each aggregator needs f + 1 signatures (OCR2Aggregator.sol line 665), recovered with ecrecover (line 677). Euler vaults price both sides through their oracle(): the debt asset (LiquidityUtils line 89) and each collateral (line 113). eUSDC-22 names this router as its oracle (check vault-oracle); other vaults that name it, and its other pairs, were not each read. The governor 0x060db084bf41872861f175d83f3cb1b5566dfea3 (a Safe with a threshold of 1 and two owners) can repoint any pair with govSetConfig (line 56).

### Checks

- What the router holds: at block 26,600,000 its USDC and WETH balances are 0 (checks held-usdc, held-weth); ETH and other tokens were not read. The verified source has no payable function and none that sends tokens or ETH out; the governor only sets pairs, resolved vaults, the fallback oracle and the governor. The value at risk is what the vaults that name it lend against a price it returns.
- Who can fix it: the governor 0x060db084bf41872861f175d83f3cb1b5566dfea3 (a Safe with a threshold of 1 and two owners) sets any pair with govSetConfig (line 56). Rated MEDIUM (step 3): that setting can only name another price feed, and none with post-quantum signatures exists yet (the owner's census session, 2026-12-26).
- The router is not upgradeable; only its configuration changes, so config-only is stated with the govSetConfig and governor checks.
- eth_getCode at block 26,600,000: 4,597 bytes; EIP-1967, EIP-1822, beacon and ZeppelinOS slots empty; no DELEGATECALL opcode and no upgrade selector. owner() and admin() gave no answer.
- Sourcify for 0xa77a6ceabd36b261c4ddea5a7528efed7299f627: verified, name EulerRouter. value: 0.00 ETH + 0 priced tokens = $0

### History

- 2026-12-10: scaffolded by tools/new_finding.py at block 26600000.
- 2026-12-10: judgment written for issue #1276; proposed LOW (a governor Safe changes a setting).
- 2026-12-11: checked by casparschwa (Claude): the governor Safe's threshold and owners read; unbacked pair and vault counts dropped; LOW kept.
- 2026-12-26: LOW to MEDIUM (#5330): a setting that can only name something with no post-quantum version yet is not a fix (the owner's census session, 2026-12-26).
