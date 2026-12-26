---
id: tokenbridge-884edd76-signer-key
format: 2
title: "TokenBridge pays withdrawals on any one listed signer's ECDSA key"
status: confirmed
severity: MEDIUM
justification: "One forged key takes the tokens held; both listed signers can hand the list to a contract with a post-quantum check."
category: quantum-exposure
pattern: PQ-4
study:
as_of: 2026-12-24
block: 26700000
contract:
  address: "0x884edd7637165c24149aeb91aabb71e25d2a1edf"
  name: "TokenBridge"
  project:
  label:
  code: verified
  code_url: https://etherscan.io/address/0x884edd7637165c24149aeb91aabb71e25d2a1edf#code
  proxy_of:
  copies: 1
  family:
  upgradeable: "no"
  admin: "0x7e82595806fb2af307452dad0dcb9df4b94f6439"
value:
  usd: 0
  whose:
  basis: held
activity:
  txs_90d:
  last:
impact: funds-loss
action: "Have both listed signers hand the signer list to a contract that checks a post-quantum signature for each payout."
evidence_level: source
checks:
- id: "recover"
  source: "0x884edd7637165c24149aeb91aabb71e25d2a1edf"
  file: "contracts/TokenBridge.sol"
  line: 46
  has: "require(isSigner(ecrecover(message, signature.v, signature.r, signature.s)), \"sign error\");"
  says: "withdraw recovers a signer with ECDSA"
  for:
  - evidence-1
  - what
- id: "setter"
  source: "0x884edd7637165c24149aeb91aabb71e25d2a1edf"
  file: "contracts/SignerRole.sol"
  line: 61
  has: "function addSigner"
  says: "addSigner changes who may sign"
  for:
  - evidence-2
  - what
  - justification
  - action
- id: "owner-now"
  call: "0x884edd7637165c24149aeb91aabb71e25d2a1edf"
  fn: "owner()(address)"
  is: "0x7e82595806fb2af307452dad0dcb9df4b94f6439"
  says: "the owner at the block, one account"
  for:
  - justification
  - notes
- id: "test-signer"
  call: "0x884edd7637165c24149aeb91aabb71e25d2a1edf"
  data: "0x1c495cb9000000000000000000000000bbd900e05b4af2124390d206f70bc4e583b1be85000000000000000000000000000000000000000000000000000000003b9aca0000000000000000000000000000000000000000000000000000000000000000380000000000000000000000000000000000000000000000000000000000000007000000000000000000000000000000000000000000000000000000000000001c02d3691e46b179917d1c8f72838adbba3be049432fc0e6646783e5ebf17a66a91b063ad391327a62c2b496055d58789aedb1d90b793f0df532deadce50a8a0ec"
  from: "0x000000000000000000000000000000000000dead"
  override:
    "0x884edd7637165c24149aeb91aabb71e25d2a1edf":
      stateDiff:
        "0x8106c013befa7fc094acd463dd9d8a22877f32b8c5dd316d5f3add4cdc32907b": "0x0000000000000000000000000000000000000000000000000000000000000001"
  is: "0x"
  says: "with a test key added to the signer set, its signature withdraws 1 MINTYS to the caller"
  for:
  - evidence-1
  - what
  - justification
- id: "real-signers"
  call: "0x884edd7637165c24149aeb91aabb71e25d2a1edf"
  data: "0x1c495cb9000000000000000000000000bbd900e05b4af2124390d206f70bc4e583b1be85000000000000000000000000000000000000000000000000000000003b9aca0000000000000000000000000000000000000000000000000000000000000000380000000000000000000000000000000000000000000000000000000000000007000000000000000000000000000000000000000000000000000000000000001c02d3691e46b179917d1c8f72838adbba3be049432fc0e6646783e5ebf17a66a91b063ad391327a62c2b496055d58789aedb1d90b793f0df532deadce50a8a0ec"
  from: "0x000000000000000000000000000000000000dead"
  reverts_with: "sign error"
  says: "the same withdrawal is refused with the real signer set"
  for:
  - evidence-1
- id: "add-gate"
  source: "0x884edd7637165c24149aeb91aabb71e25d2a1edf"
  file: "contracts/SignerRole.sol"
  line: 61
  has: "function addSigner(address account) public onlySigner {"
  says: "only a signer can add a signer"
  for:
  - evidence-2
  - justification
- id: "signer-a"
  call: "0x884edd7637165c24149aeb91aabb71e25d2a1edf"
  fn: "isSigner(address)(bool)"
  args: ["0xb2b68cabfbff48d02e6bceed78e59683f0ee1755"]
  is: true
  says: "0xb2b6...1755 is a signer"
  for:
  - what
  - notes
- id: "signer-b"
  call: "0x884edd7637165c24149aeb91aabb71e25d2a1edf"
  fn: "isSigner(address)(bool)"
  args: ["0x7e82595806fb2af307452dad0dcb9df4b94f6439"]
  is: true
  says: "the deployer and owner 0x7e82...6439 is a signer"
  for:
  - what
  - notes
- id: "mintys-held"
  call: "0xbbd900e05b4af2124390d206f70bc4e583b1be85"
  fn: "balanceOf(address)(uint256)"
  args: ["0x884edd7637165c24149aeb91aabb71e25d2a1edf"]
  is: 1340264305463
  says: "the bridge holds 1,340 MINTYS (9 decimals), unpriced"
  for:
  - what
  - notes
- id: "owner-eth"
  source: "0x884edd7637165c24149aeb91aabb71e25d2a1edf"
  file: "contracts/TokenBridge.sol"
  lines: [56, 57]
  has: "payable(msg.sender).transfer(address(this).balance);"
  says: "the owner's one function sends out ETH, not tokens"
  for: [what, evidence-3, justification, notes]
- id: "only-payout"
  source: "0x884edd7637165c24149aeb91aabb71e25d2a1edf"
  file: "contracts/TokenBridge.sol"
  lines: [46, 47]
  has: "IERC20(token).safeTransfer(msg.sender, amount);"
  says: "tokens leave only here, right after the signature check"
  for: [what, evidence-3, justification, notes]
- id: route-run
  ref: "https://github.com/ethereum/pq-chain-analysis/blob/8ae11e676f178e34766380c8be089b355617ace6/README.md"
  says: "the record of the fork run, with the contract that takes over, its script and its output"
  for: [justification, action, evidence-3, notes]
sources:
- who: "parithosh:01a25a43-beea, Claude"
  date: 2026-12-24
  by: ai-assisted
  verdict: reported
reviews:
- who: "skylenet:T-01a2aa5f-6fa3-74cf-a037-3964981392cc, Anthropic Claude"
  date: 2026-12-25
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: withdraw pays on one listed ECDSA signer with no pause; signers add signers and the contract cannot be upgraded, so the fix is a new deployment: MEDIUM fits. Test-key and holding checks pass."
  claims: "14594f67ab5eebaf83af24d3af0cc0248aaf1cb26fdf65da89465d69e7a44ae9"
- who: "skylenet:T-01a2aa5f-6fa3-74cf-a037-3964981392cc, Anthropic Claude"
  date: 2026-12-25
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: withdraw pays on one listed ECDSA signer with no pause; signers add signers and the contract cannot be upgraded, so the fix is a new deployment: MEDIUM fits. Test-key and holding checks pass."
  claims: "1b3a17123e723948a1fc35ed107e838c98e31f104ee09539da3f1ceae60e7e9a"
- who: "CPerezz:census-01a28342-StampF, Claude"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: withdraw (46-47) pays on one listed signer's ecrecover; addSigner onlySigner, renounce removes caller only; owner has only withdrawETH; two signers' handover route is the fix"
  claims: "f8b8143728c480e8842726a849e01b3a95b7225cf27ddf36c8b77dc6586ab5bc"
related:
- tokenbridge-884edd76-rotate-signer-before-migrating
---

## What happens

This bridge pays a withdrawal when one of the two keys on its signer list has signed it with ECDSA. A quantum attacker who derives one of those keys can take the tokens the bridge holds. The code can't change, but both signers together can hand the list to a contract with another check.

## Evidence

- [withdraw](https://etherscan.io/address/0x884edd7637165c24149aeb91aabb71e25d2a1edf#code) recovers the signature with ECDSA and accepts only an address in the signer set it keeps.
- [addSigner](https://etherscan.io/address/0x884edd7637165c24149aeb91aabb71e25d2a1edf#code) lets a signer add another; a signer can only remove itself, and the owner has no say.
- In a [fork run](https://github.com/ethereum/pq-chain-analysis/blob/8ae11e676f178e34766380c8be089b355617ace6/README.md) both [signers](https://etherscan.io/address/0x884edd7637165c24149aeb91aabb71e25d2a1edf#code) handed the list to a contract that needs a hash-based signature for each payout, and it withdrew all the MINTYS. The owner can't start this.

## Reviewer notes

### Mechanism

withdraw (TokenBridge.sol lines 43-50) hashes the bridge, caller, token, amount, chains and source transaction, refuses a hash already paid, and requires isSigner(ecrecover(...)) (line 46), then transfers the token to the caller. No pause guards it. addSigner (SignerRole.sol line 61) is onlySigner; renounceSigner removes only the caller. The owner can only take the contract's ETH (withdrawETH). The signers are the deployer, a key with nonce 1, and a key that has sent no transaction. Rated MEDIUM (exposure rubric, R1; the one-time-signer route, the owner, 2026-12-26; the lead's ruling on #5479). A withdrawal of everything that a signer signs is an ordinary payout and not a fix. Handing over the list is one: one signer adds the new contract, then both remove themselves. The contract then lists a throwaway key, withdraws and drops it in one transaction. Both signers must act, before their own ECDSA keys can be derived.

### Checks

- eth_getCode at block 26,700,000: 7,495 bytes
- EIP-1967, EIP-1822, beacon and ZeppelinOS slots empty; not an EIP-1167 clone
- not a proxy: no DELEGATECALL opcode and no upgradeTo, upgradeToAndCall or upgrade selector
- owner() at block 26,700,000: 0x7e82595806fb2af307452dad0dcb9df4b94f6439
- Sourcify for 0x884edd7637165c24149aeb91aabb71e25d2a1edf: verified, name TokenBridge
- value at block 26,700,000: 0.00 ETH + 0 priced tokens = $0
- Ruled out: a way to pass the check without the key: each path above compares the recovered address.
- Re-checked at block 26,700,000: a test key written into the signer mapping (slot 1) withdraws 1 MINTYS, and the real set refuses it. The bridge holds 1,340 MINTYS and 4.75 CRYB, both unpriced; its last token transfer was at block 14,967,530.
- Run on a fork at block 26,700,000: the owner's and the signers' functions moved no token; a user without a listed signature was refused; with a test key on the list, one withdrawal took all 1,340 MINTYS.
- The handover was run at the same block: two batches took all the MINTYS out, a changed receiver was refused, and no throwaway key stayed on the list. The token charges a transfer fee, so the receiver got less than was withdrawn.

### History

- 2026-12-24: scaffolded by tools/new_finding.py at block 26700000.
- 2026-12-25: confirmed at MEDIUM; corrected who adds signers (the signers, not the owner), rewrote the mechanism and added the test-key, signer and holding checks.
- 2026-12-26: read for #5330: MEDIUM kept, because the signers can hand their list to a contract with another check (the lead, #5479).
