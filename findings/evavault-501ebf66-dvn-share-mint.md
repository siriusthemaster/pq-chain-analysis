---
id: evavault-501ebf66-dvn-share-mint
format: 2
title: "Eva vault mints shares on forgeable DVN signatures"
status: confirmed
severity: MEDIUM
justification: "A forged delivery mints vault shares redeemable for its USDT; the delegate can switch DVNs."
category: quantum-exposure
pattern: PQ-5
study:
as_of: 2026-12-08
block: 26588000
contract:
  address: "0x501ebf66d76a96d4fb26ccead42957653e16b8b8"
  name: "EvaVault"
  project:
  label:
  code: verified
  code_url: https://etherscan.io/address/0x501ebf66d76a96d4fb26ccead42957653e16b8b8#code
  proxy_of: "0xdc9f47c2cc5647be812f9ba3e2fc94ae16582e2e"
  copies: 1
  family:
  upgradeable: "yes"
  admin: "0x19d1db3abe8d6eb7ac53a13e39615224c0b84357"
value:
  usd: 1931237
  whose: users
  basis: escrow
activity:
  txs_90d:
  last:
impact: funds-loss
action: "Move the receive config to DVNs that verify post-quantum signatures, once such DVNs exist."
evidence_level: source
checks:
- id: c1
  source: "0xdc9f47c2cc5647be812f9ba3e2fc94ae16582e2e"
  file: "src/EvaOFTUpgradeable.sol"
  line: 52
  has: "_mint(_to, _amountLD);"
  says: "a delivered transfer mints vault shares"
  for:
  - what
  - evidence-1
- id: c2
  source: "0xdc9f47c2cc5647be812f9ba3e2fc94ae16582e2e"
  file: "src/EvaVault.sol"
  line: 180
  has: "function requestRedeem(uint256 _amountOfShares) external nonReentrant {"
  says: "any holder can request a redemption"
  for:
  - what
- id: c3
  call: "0xdac17f958d2ee523a2206206994597c13d831ec7"
  fn: "balanceOf(address)(uint256)"
  args: ["0x501ebf66d76a96d4fb26ccead42957653e16b8b8"]
  is: 119662303851
  says: "it holds 119,662 USDT"
  for:
  - what
  - evidence-3
  - whose
- id: c4
  call: "0x1a44076050125825900e736c501f859c50fe728c"
  fn: "getReceiveLibrary(address,uint32)(address,bool)"
  args: ["0x501ebf66d76a96d4fb26ccead42957653e16b8b8", 30332]
  is: ["0xc02ab410f0734efa3f14628780e6e695156024c2", false]
  says: "the receive library for eid 30332"
  for:
  - evidence-2
  - notes
- id: c5
  call: "0xc02ab410f0734efa3f14628780e6e695156024c2"
  data: "0x43ea4fa9000000000000000000000000501ebf66d76a96d4fb26ccead42957653e16b8b8000000000000000000000000000000000000000000000000000000000000767c"
  is: "0x0000000000000000000000000000000000000000000000000000000000000020000000000000000000000000000000000000000000000000000000000000001400000000000000000000000000000000000000000000000000000000000000040000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000c000000000000000000000000000000000000000000000000000000000000001600000000000000000000000000000000000000000000000000000000000000004000000000000000000000000380275805876ff19055ea900cdb2b46a94ecf20d000000000000000000000000589dedbd617e0cbcb916a9223f4d1300c294236b000000000000000000000000a4fe5a5b9a846458a70cd0748228aed3bf65c2cd000000000000000000000000a59ba433ac34d2927232918ef5b2eaafcf130ba50000000000000000000000000000000000000000000000000000000000000000"
  says: "the ULN config for eid 30332 needs 4 required DVNs and no optional ones"
  for:
  - what
  - justification
- id: c6
  call: "0x1a44076050125825900e736c501f859c50fe728c"
  fn: "delegates(address)(address)"
  args: ["0x501ebf66d76a96d4fb26ccead42957653e16b8b8"]
  is: "0xc672cb223c11c7db2c99ce739629a4366ecab8ff"
  says: "the endpoint delegate that can change the OApp's config"
  for:
  - justification
  - action
- id: r1
  call: "0x501ebf66d76a96d4fb26ccead42957653e16b8b8"
  fn: "totalAssets()(uint256)"
  is: 1931236588842
  says: "the shares redeem against 1,931,237 USDT of assets"
  for:
  - what
  - evidence-3
  - notes
- id: r2
  call: "0x501ebf66d76a96d4fb26ccead42957653e16b8b8"
  fn: "market()(address)"
  is: "0x5ab22e9c360807f16dfa34ad5c589055d2871a5b"
  says: "the assets sit in the Wildcat market 0x5ab22e9c"
  for:
  - what
  - notes
  - evidence-3
- id: r3
  source: "0xdc9f47c2cc5647be812f9ba3e2fc94ae16582e2e"
  file: "src/EvaVault.sol"
  line: 355
  has: "onlyAuthorized"
  says: "queueing requests for withdrawal is the operator's"
  for:
  - what
  - notes
  - evidence-1
- id: r4
  source: "0xdc9f47c2cc5647be812f9ba3e2fc94ae16582e2e"
  file: "src/EvaVault.sol"
  line: 326
  has: "underlying.safeTransfer(recipient, requestAmount);"
  says: "a claimed request pays the holder"
  for:
  - what
  - evidence-1
- id: supply
  source: "0xdc9f47c2cc5647be812f9ba3e2fc94ae16582e2e"
  file: "src/EvaVault.sol"
  line: 96
  has: "return EvaStorage.layout().virtualShares;"
  says: "totalSupply is the virtual share count, not the ERC20 supply a forged mint adds to"
  for:
  - what
  - notes
- id: preview
  source: "0xdc9f47c2cc5647be812f9ba3e2fc94ae16582e2e"
  file: "node_modules/@openzeppelin/contracts-upgradeable/token/ERC20/extensions/ERC4626Upgradeable.sol"
  line: 189
  has: "return _convertToAssets(shares, Math.Rounding.Floor);"
  says: "a redemption is priced at assets times shares over the virtual share count"
  for:
  - what
  - justification
  - notes
- id: claim
  source: "0xdc9f47c2cc5647be812f9ba3e2fc94ae16582e2e"
  file: "src/EvaVault.sol"
  line: 310
  has: "if (request.expiry == 0) revert Errors.RequestNotQueued();"
  says: "a request nobody has queued cannot be claimed"
  for:
  - what
  - evidence-1
  - notes
- id: claim-cash
  source: "0xdc9f47c2cc5647be812f9ba3e2fc94ae16582e2e"
  file: "src/EvaVault.sol"
  line: 325
  has: "if (underlying.balanceOf(address(this)) < requestAmount) revert Errors.InsufficientBalance();"
  says: "a claim pays in full from money the vault has back, or not at all"
  for:
  - what
  - notes
- id: market-free
  call: "0x5ab22e9c360807f16dfa34ad5c589055d2871a5b"
  fn: "borrowableAssets()(uint256)"
  is: 201682008836
  says: "the market has 201,682 USDT it neither lent out nor reserved"
  for:
  - what
  - evidence-3
  - notes
sources:
- who: "parithosh:01a257b2-5f1e"
  date: 2026-12-09
  by: ai-assisted
  verdict: reported
reviews:
- who: "skylenet:T-01a25bf3-060b-7013-b9c9-10341d57cc08, Z.ai GLM"
  date: 2026-12-09
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, cmd:python3 -I /home/user/glm-reader glm-5.3-flash-uncensored {prompt} {folder}: All checks ok: _credit mints on delivery (c1), eid 30332 needs 4 required DVNs (c5), redemption pays from 1,931,237 USDT (r1-r4); PQ-5 names LayerZero DVNs."
  claims: "324e7003629c76280be3f29c84e7bccc841cfa3ca0b69be6dd30739086b83f85"
- who: "qu0b:coord-20261209, DeepSeek"
  date: 2026-12-09
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: Holds at block 26,588,000. _credit mints shares for a delivered amount, and the questions are answered by the source: totalSupply() returns virtualShares (EvaVault.sol 95-96) while the mint does not touch it, so previewRedeem (ERC4626Upgradeable.sol 188-189) prices forged shares at assets over virtual shares; _requestRedeem then burns them, subtracts both virtualShares and the payout from virtualAssets and books the payout as debt, so forged shares redeem at the vault's price and the shortfall stays with the remaining holders - the virtual totals do not cap them. The operator is not needed: requestRedeem is permissionless (line 180) and claimRequest (line 220) pays out with no role once the batch settles; queueRequestsBatch (352, onlyAuthorized) only draws the market's liquidity. The 1,931,237 USDT in Wildcat market 0x5ab22e9c and 4 required DVNs with delegate 0xc672cb22 able to change them make MEDIUM fit."
  claims: "f96aa202aac1df9e8be4617104559ebb00b0e842b113aa2374acdc5ad7c9b037"
- who: "CPerezz:census-01a28342-StampA, Claude"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: _credit mints shares on LayerZero delivery (EvaOFTUpgradeable.sol:52), ULN needs only DVN ECDSA attestations, redemption priced and claim-gated as stated; the other card is a different address."
  claims: "59f4434a296134ce0bbb9a8faf067bdb0b5fd7480c2d6b41eb2e6c860e0b36fa"
related:
- dvn-38027580-dvn-ecdsa-signers
- dvn-589dedbd-ecdsa-signer-quorum
- dvn-a4fe5a5b-dvn-ecdsa-signers
- dvn-a59ba433-dvn-ecdsa-signers
---

## What happens

This Eva vault mints shares when LayerZero delivers a transfer from another chain. A forged delivery mints shares that redeem for its 1,931,237 USDT. The operator must queue each redemption, and the Wildcat market holding the money pays only what it has not lent out.

## Evidence

- [_credit](https://etherscan.io/address/0xdc9f47c2cc5647be812f9ba3e2fc94ae16582e2e#code) mints shares; [claimRequest](https://etherscan.io/address/0xdc9f47c2cc5647be812f9ba3e2fc94ae16582e2e#code) pays their holder, but only after the vault's operator has queued the request.
- Its [receive library](https://etherscan.io/address/0xc02ab410f0734efa3f14628780e6e695156024c2#readContract) needs 4 required DVNs for messages from eid 30332.
- The vault holds 119,662 USDT itself; the rest of its 1,931,237 is in a [Wildcat market](https://etherscan.io/address/0x5ab22e9c360807f16dfa34ad5c589055d2871a5b) with 201,682 USDT not lent out.

## Reviewer notes

### Mechanism

EvaVault (implementation 0xdc9f47c2, shared by 0x741bd193 and 0x501ebf66) is an ERC-4626 with EvaOFTUpgradeable. _credit (EvaOFTUpgradeable.sol lines 40-54) mints shares. Holders redeem through requestRedeem (EvaVault.sol line 180), which burns shares, books the assets as pending debt and settles in batches: queueRequestsBatch (line 352) is onlyAuthorized (the mastermind, its governance or operator), and claimRequest (line 220) pays the holder after the batch expires (line 326). The assets are in the Wildcat market 0x5ab22e9c. For eid 30332, its busiest source over the 90 days to the block, ReceiveUln302 requires DVNs 0x38027580, 0x589dedbd, 0xa4fe5a5b, 0xa59ba433 and no optional ones; the endpoint delegate 0xc672cb22 can change that config.

### Checks

- eth_getCode at block 26,588,000: 793 bytes
- EIP-1967 implementation slot at block 26,588,000: 0xdc9f47c2cc5647be812f9ba3e2fc94ae16582e2e
- EIP-1967 admin slot at block 26,588,000: 0x19d1db3abe8d6eb7ac53a13e39615224c0b84357
- Sourcify/Blockscout for 0x501ebf66d76a96d4fb26ccead42957653e16b8b8: verified, name TransparentUpgradeableProxy
- Sourcify/Blockscout for 0xdc9f47c2cc5647be812f9ba3e2fc94ae16582e2e: verified, name EvaVault
- value at block 26,588,000: 0.00 ETH + 1 priced token = $119,590
- The virtual totals do not bound a forged mint: totalSupply() returns virtualShares (EvaVault.sol 95-96), previewRedeem prices a redemption at assets times shares over it (ERC4626Upgradeable.sol 188-189) and _requestRedeem subtracts the payout from virtualAssets, so forged shares redeem at the same price and the shortfall stays with the remaining holders.
- Run on a fork at block 26,700,000 with test keys for the 4 DVNs: the forged delivery minted shares for everything, and with one DVN's key missing it was refused. The forger cannot queue its own request; once the operator queued it, it paid only free money. At block 26,700,000 the market had nothing free, and the vault 119,676 USDT: a request for 100,000 was paid, one for 200,000 was not, and one for the full amount failed for 40 days.
- Found for issue #404 from XATU traces of lzReceive calls by EndpointV2, blocks 25,940,000 to 26,588,000.
- Value basis escrow: totalAssets() is 1,931,237 USDT, held in the Wildcat market 0x5ab22e9c; the vault's own idle balance is part of it.

### History

- 2026-12-09: scaffolded by tools/new_finding.py at block 26588000.
- 2026-12-09: judgment written for issue #404; proposed MEDIUM.
- 2026-12-09: the virtual totals shown not to cap a forged mint and claimRequest shown permissionless; confirmed.
- 2026-12-09: redeem path and value basis added for issue #404 (lead, 2026-12-09: minting shares counts as a release).
- 2026-12-26: run end to end for #5330: the operator's part and the money not lent out added, and the note that no operator is needed removed. MEDIUM kept.
