---
id: managerproxy-5b1ce829-signature-rechecked
format: 2
title: Orchestrators lose winning tickets whose sender's account takes real code
status: candidate
severity: HIGH
justification: A winning ticket stops paying once its sender's account takes real code; a live owner can upgrade
  the target.
category: voided-by-migration
pattern: PQ-15
study: eip-8151-impact
as_of: 2026-11-18
block: 26438999
contract:
  address: '0x5b1ce829384eebfa30286f12d1e7a695ca45f5d2'
  name: ManagerProxy
  project: livepeer
  code: verified
  code_url: https://etherscan.io/address/0x6f582e2bb19ac31d4b1e6edd0c2efeabd700f808#code
  proxy_of: '0x6f582e2bb19ac31d4b1e6edd0c2efeabd700f808'
  copies: 1
  upgradeable: 'yes'
  admin: '0xfc3cbed6a3476f7616cc70f078397700136eebfd'
value:
  usd: 0
  basis: held
activity: {}
impact: funds-loss
action: Keep it paused, or upgrade its target to ask senders with real code through ERC-1271 before unpausing it.
evidence_level: source
checks:
- id: ecdsa
  source: '0x6f582e2bb19ac31d4b1e6edd0c2efeabd700f808'
  file: TicketBroker.sol
  lines:
  - 1209
  - 1210
  has: address signer = ECDSA.recover(ECDSA.toEthSignedMessageHash(_ticketHash), _sig);
  says: isValidTicketSig recovers the signer with ECDSA and requires it to be the ticket's sender
  for:
  - action
  - evidence-1
  - justification
  - what
- id: sigreq
  source: '0x6f582e2bb19ac31d4b1e6edd0c2efeabd700f808'
  file: TicketBroker.sol
  lines:
  - 1173
  - 1176
  has: isValidTicketSig(_ticket.sender, _sig, _ticketHash),
  says: a winning ticket is accepted only with a valid sender signature
  for:
  - evidence-1
  - justification
  - what
- id: ecrecover
  source: '0x6f582e2bb19ac31d4b1e6edd0c2efeabd700f808'
  file: TicketBroker.sol
  line: 833
  has: return ecrecover(hash, v, r, s);
  says: the recovery ends in the ecrecover precompile
  for:
  - evidence-1
  - what
- id: redeem
  source: '0x6f582e2bb19ac31d4b1e6edd0c2efeabd700f808'
  file: TicketBroker.sol
  lines:
  - 963
  - 975
  has: requireValidWinningTicket(_ticket, ticketHash, _sig, _recipientRand);
  says: redeemWinningTicket checks the ticket and its signature at redemption, when the system is not paused
  for:
  - evidence-3
  - what
- id: payout
  source: '0x6f582e2bb19ac31d4b1e6edd0c2efeabd700f808'
  file: TicketBroker.sol
  lines:
  - 1273
  - 1282
  has: bondingManager().updateTranscoderWithFees(
  says: a redeemed ticket's value is credited to the recipient's fees
  for:
  - what
- id: withdraw
  source: '0x6f582e2bb19ac31d4b1e6edd0c2efeabd700f808'
  file: TicketBroker.sol
  lines:
  - 1062
  - 1084
  has: withdrawTransfer(msg.sender, deposit.add(reserve));
  says: withdraw pays the caller's deposit and reserve after its unlock, with no signature
  for:
  - evidence-2
  - what
- id: locked
  source: '0x6f582e2bb19ac31d4b1e6edd0c2efeabd700f808'
  file: TicketBroker.sol
  lines:
  - 1189
  - 1190
  has: return _sender.withdrawRound == 0 || roundsManager().currentRound() < _sender.withdrawRound;
  says: a sender stays locked, and its tickets redeemable, until its withdraw round
  for:
  - evidence-2
  - what
- id: paused-mod
  source: '0x6f582e2bb19ac31d4b1e6edd0c2efeabd700f808'
  file: TicketBroker.sol
  lines:
  - 146
  - 147
  has: require(!controller.paused(), "system is paused");
  says: whenSystemNotPaused reverts while the Controller is paused
  for:
  - evidence-3
- id: paused
  call: '0xf96d54e490317c557a967abfa5d6e33006be69b3'
  fn: paused()(bool)
  is: true
  says: the Controller is paused at the block
  for:
  - action
  - evidence-3
  - what
- id: revert-fund
  call: '0x5b1ce829384eebfa30286f12d1e7a695ca45f5d2'
  fn: fundDeposit()()
  value: 1
  from: '0xf410be5d9c64d4280091457355c0883324eb79a5'
  reverts_with: system is paused
  says: funding a deposit through the proxy reverts as paused
  for:
  - evidence-3
  - what
- id: revert-withdraw
  call: '0x5b1ce829384eebfa30286f12d1e7a695ca45f5d2'
  fn: withdraw()()
  reverts_with: system is paused
  says: withdraw through the proxy reverts as paused
  for:
  - evidence-3
  - what
- id: unpause
  source: '0xf96d54e490317c557a967abfa5d6e33006be69b3'
  file: Controller.sol
  lines:
  - 82
  - 83
  has: function unpause() onlyOwner whenPaused public {
  says: the Controller's owner can unpause it
  for:
  - action
  - what
- id: setinfo
  source: '0xf96d54e490317c557a967abfa5d6e33006be69b3'
  file: Controller.sol
  lines:
  - 123
  - 124
  has: function setContractInfo(bytes32 _id, address _contractAddress, bytes20 _gitCommitHash) external onlyOwner
    {
  says: the Controller's owner can register a new target address for an id
  for:
  - action
  - admin
  - justification
  - upgradeable
- id: ctl-owner
  call: '0xf96d54e490317c557a967abfa5d6e33006be69b3'
  fn: owner()(address)
  is: '0xfc3cbed6a3476f7616cc70f078397700136eebfd'
  says: the Controller's owner is Livepeer's Governor
  for:
  - admin
  - justification
  - upgradeable
  - what
- id: gov-owner
  call: '0xfc3cbed6a3476f7616cc70f078397700136eebfd'
  fn: owner()(address)
  is: '0x04746b890d090ae3c4c5df0101cfd089a4faca6c'
  says: the Governor's owner is a multisig
  for:
  - justification
- id: gov-stage
  source: '0xfc3cbed6a3476f7616cc70f078397700136eebfd'
  file: Governor.sol
  line: 182
  has: function stage(Update memory _update, uint256 _delay) public onlyOwner {
  says: the Governor's owner stages the updates it executes
  for:
  - justification
- id: ms-required
  call: '0x04746b890d090ae3c4c5df0101cfd089a4faca6c'
  fn: required()(uint256)
  is: 3
  says: the multisig needs three confirmations
  for:
  - justification
- id: ms-owner-nonce
  nonce: '0xf410be5d9c64d4280091457355c0883324eb79a5'
  min: 1
  says: a multisig owner has sent transactions
  for:
  - justification
- id: target
  call: '0xf96d54e490317c557a967abfa5d6e33006be69b3'
  fn: getContract(bytes32)(address)
  args:
  - '0xf16f832ef171c8058cbd4a32de7d27c32a1a1ad90bb091b4b7f376f1d95ee254'
  is: '0x6f582e2bb19ac31d4b1e6edd0c2efeabd700f808'
  says: the Controller names 0x6f582e2b as TicketBrokerTarget
  for:
  - proxy_of
- id: proxy-id
  call: '0x5b1ce829384eebfa30286f12d1e7a695ca45f5d2'
  fn: targetContractId()(bytes32)
  is: '0xf16f832ef171c8058cbd4a32de7d27c32a1a1ad90bb091b4b7f376f1d95ee254'
  says: the proxy's target id is keccak256("TicketBrokerTarget")
  for:
  - proxy_of
- id: proxy-ctl
  call: '0x5b1ce829384eebfa30286f12d1e7a695ca45f5d2'
  fn: controller()(address)
  is: '0xf96d54e490317c557a967abfa5d6e33006be69b3'
  says: the proxy's Controller is 0xf96d54e4
  for:
  - proxy_of
- id: proxy-fallback
  source: '0x5b1ce829384eebfa30286f12d1e7a695ca45f5d2'
  file: ManagerProxy.sol
  line: 227
  has: address target = controller.getContract(targetContractId);
  says: the proxy delegate-calls the target the Controller names
  for:
  - proxy_of
  - upgradeable
- id: team
  ref: https://github.com/livepeer/docs/blob/e874eb665b02ef0f1190239d0775854d1a3d32fd/references/contract-addresses.mdx#L96-L97
  says: Livepeer's own docs name this address its mainnet TicketBroker proxy, paused since the Confluence upgrade
  for:
  - project
  - what
- id: minter
  call: '0xf96d54e490317c557a967abfa5d6e33006be69b3'
  fn: getContract(bytes32)(address)
  args:
  - '0x6e58ad548d72b425ea94c15f453bf26caddb061d82b2551db7fdd3cefe0e9940'
  is: '0x8dddb96cf36ac8860f1de5c7c4698fd499fab405'
  says: the Controller names 0x8dddb96c as Minter
  for:
  - notes
- id: minter-eth
  call: '0xca11bde05977b3631167028862be2a173976ca11'
  fn: getEthBalance(address)(uint256)
  args:
  - '0x8dddb96cf36ac8860f1de5c7c4698fd499fab405'
  is: 0
  says: the Minter holds no ETH at the block
  for:
  - notes
- id: proxy-eth
  call: '0xca11bde05977b3631167028862be2a173976ca11'
  fn: getEthBalance(address)(uint256)
  args:
  - '0x5b1ce829384eebfa30286f12d1e7a695ca45f5d2'
  is: 0
  says: the proxy holds no ETH at the block
  for:
  - notes
sources:
- study: eip-8151-impact
  who: Claude (families read, judged from bytecode or placed by measured rules)
  date: 2026-11-19
  by: ai-assisted
  verdict: reported
  rating: LOW
  pattern: PQ-15
reviews:
- who: r-5b1ce829, the row's refuter
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: agree, no objection
- who: reader-140, the reader who settled the row
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  rating: HIGH
  note: 're-rated: Re-rated LOW to HIGH, PQ-15: Livepeer''s mainnet TicketBroker proxy runs the target the Controller
    names (0x6f582e2b). A payment ticket the orchestrator already holds is checked with ECDSA only when it is redeemed,
    with no ERC-1271 path, so a sender whose account takes real code first voids its unredeemed tickets and still
    withdraws its deposit after the two-round unlock. The orchestrator loses, and the signer decides whether to
    vouch, so the amended text doesn''t cover it. The fix is a new target set by the Controller''s live owner, the
    Governor behind a 3-of-5 multisig: under the 2026-12-25 rule a loss that only an update prevents is HIGH. Dormant:
    the Controller is paused at the block and the proxy and Minter hold no ETH, and the card says so. The refuter
    agreed; no corrections.'
- who: "reader-140, Claude"
  date: 2026-12-26
  by: ai-assisted
  verdict: confirmed
  note: "tools/verify_card.py, another model, from --prepare: ECDSA.recover at redemption only (TicketBroker 1209); withdraw needs no signature; ticket and deposit functions are whenSystemNotPaused, paused at the block; the owner can unpause and set the target"
  claims: "4a887c6a6edf2c5661cb7d2ac793a18421e44a8210929e6d31cdcc9dca6fcd72"
related: []
---

## What happens

Livepeer's mainnet ticket broker pays orchestrators the winning tickets a sender signed, and checks that signature only when they redeem. A sender whose account takes real code first voids its tickets and can still withdraw its deposit. It is paused at the block; its owner can unpause it.

## Evidence

- [isValidTicketSig](https://etherscan.io/address/0x6f582e2bb19ac31d4b1e6edd0c2efeabd700f808#code) accepts a ticket only if ECDSA recovers its sender; it asks the sender no other way.
- [withdraw](https://etherscan.io/address/0x6f582e2bb19ac31d4b1e6edd0c2efeabd700f808#code) pays a sender's deposit and reserve to the caller after its unlock period, with no signature.
- [Every ticket and deposit function](https://etherscan.io/address/0x6f582e2bb19ac31d4b1e6edd0c2efeabd700f808#code) reverts while the Controller is paused, as it is at the block.

## Reviewer notes

### Mechanism

The proxy's fallback reads its target from the Controller 0xf96d54e4 under the id TicketBrokerTarget (0x6f582e2b at the block) and delegate-calls it. A sender funds a deposit and reserve; orchestrators receive signed tickets off chain for work they deliver. redeemWinningTicket (TicketBroker.sol 963-1031) calls requireValidWinningTicket, which requires isValidTicketSig (1200-1211): ECDSA.recover of the eth-signed ticket hash must equal ticket.sender; OpenZeppelin's recover ends in ecrecover (833) with no ERC-1271 branch. On success it credits the recipient's fees through BondingManager.updateTranscoderWithFees (1273-1282). Under EIP-8151 a sender that gives its account real code makes the recovery return nothing, so every unredeemed winning ticket fails; the sender then unlocks and withdraw (1062-1087) pays its deposit and reserve back to msg.sender. The sender cannot take the funds back without migrating before the unlock period ends, since tickets stay redeemable while isLocked (1189-1191). The Controller's owner, the Governor 0xfc3cbed6 (staged by its owner, a 3-of-5 multisig whose owners have sent transactions), can unpause it and set a new target through setContractInfo.

### Checks

- Header facts: this address alone, at block 26,438,999.
- Ruled out: an ERC-1271 or code-size path for senders with code: isValidTicketSig and OpenZeppelin's recover have none (lines 1200-1211, 795-834).
- Ruled out: the sender taking back the deposit without migrating: withdraw needs an unlock and its period to pass, during which tickets stay redeemable (isLocked, 1189-1191).
- Ruled out: a path closed for good: the Controller is paused, but its owner, a Governor run by a live 3-of-5 multisig, can unpause it (Controller.sol 82) and replace the target (123).
- Ruled out: the target 0x6f582e2b as its own card: it was removed as code only this proxy uses; this proxy is the address in use.
- Ruled out: what is at stake today: the proxy holds no ETH at the block, and the Minter the Controller names (0x8dddb96c) holds none either.

### History

- 2026-11-19: reported by study eip-8151-impact.
- 2026-12-26: reviewed again and rewritten from checks that were re-run.
- 2026-12-26: candidate until a reader outside Claude checks the HIGH rating.
