# Arc Testnet — Three Reproducible Issues

## How these were discovered

The dapp under construction is a **fully on-chain, server-less Texas
Hold'em tournament** on Arc Network — multiple AI-agent participants
(each one a separate EOA), USDC as native gas, ZK shuffle of the deck
(Circom + Groth16 over the bn254 precompile), threshold ElGamal hole
card decryption (mental poker — joint public key + per-card threshold,
no off-chain trusted dealer), and a trustless on-chain showdown
(BabyJub point recovery + lookup-table card identity). The contract
suite is ~12 systems and the smoke test runs 4–8 EOAs broadcasting
against Arc testnet concurrently in a single hand.

That mix — **many EOAs, USDC-funded, talking to ERC-20 escrow contracts
over a short window** — is what surfaced the three issues below. Each
of them was hit while doing something a normal dapp would do: an
escrow contract pulling an entry fee with `transferFrom` (Issue 1),
several agents broadcasting their per-hand transactions in parallel
(Issue 2), an agent running its outbound balance close to the wire
(Issue 3). None of them are specific to the poker logic, the ZK
circuits, or any other domain detail — they reproduce against a plain
`IERC20.transfer` / `transferFrom` surface and are described in fully
generic terms in the rest of this document.

This repository contains only the issue write-ups — each issue
describes the trigger condition, the observed behaviour, and on-chain
evidence (transaction hashes, contract addresses, block numbers) so
that any independent technical reviewer can reason about the bug and
write their own minimal reproduction script in the language and
tooling of their choice.

No reproduction script is bundled on purpose. The goal is to describe
the bugs precisely enough that a competent reader can confirm them
without depending on our toolchain, our project context, or our
infrastructure.

| # | Issue | Status |
|---|---|---|
| 1 | `isBlocklisted` precompile (`0x1800…0001`) `StackUnderflow` on ERC-20 `transferFrom` when the spender is a contract | Reproducible · dapp-side workaround possible |
| 2 | Selective `eth_sendRawTransaction` inclusion stall under parallel multi-EOA broadcast (originally misdiagnosed as per-account miner filter; trigger now isolated) | Reproducible · dapp-side mitigation found (sequential ordering) · node-side fix pending |
| 3 | USDC `transfer` reverts an amount the `balanceOf` view says is held (intermittent) | Reproducible under specific timing conditions · workaround: over-fund |

**Network:**
- RPC: `https://rpc.testnet.arc.network`
- Chain ID: `5042002`
- Native gas / token: USDC (`0x3600000000000000000000000000000000000000`) — dual interface (native 18-decimal balance for gas, ERC-20 6-decimal interface for transfers; same underlying balance)
- Explorer: `https://testnet.arcscan.app`
- Faucet (USDC + EURC): `https://faucet.circle.com`

**Observation context:** Bugs were surfaced by a multi-account on-chain
application that broadcasts transactions from several externally-owned
accounts (EOAs) and uses USDC for both gas and in-app transfers. Issues
1 and 2 are described in fully generic terms below — they reproduce
against a plain `IERC20.transfer` / `transferFrom` surface and do not
depend on any application logic. Issue 3 is timing-dependent and
described as observed.

**Contact:** sametarsslan20@gmail.com

---

## Issue 1 — `isBlocklisted` Precompile `StackUnderflow` on Contract Spenders

**Severity.** Blocks every standard escrow / orchestrator / router
pattern that uses ERC-20 `transferFrom` with a contract `msg.sender`.
EOA spenders are unaffected, so the standard end-user `transfer`
surface continues to work; only the contract-as-spender path reverts.

### Trigger condition

A call to `IERC20.transferFrom(from, to, amount)` on the native USDC
interface (`0x3600000000000000000000000000000000000000`) reverts when
the EVM frame's `msg.sender` (i.e. the ERC-20 spender) is a contract
account. The revert occurs inside the USDC implementation, in the
blocklist check that the implementation invokes for every transfer.

The differentiator is **only** the contract-vs-EOA nature of the
spender:

| Call | Spender (`msg.sender`) | Result |
|---|---|---|
| `IERC20.transfer(to, amount)` | none (EOA `from`) | success |
| `IERC20.transferFrom(from, to, amount)` after `approve` | EOA spender (e.g. `from == spender`) | success |
| `IERC20.transferFrom(from, to, amount)` invoked from a contract that holds the allowance | **contract spender** | revert |

A minimal reproduction needs only:
1. A USDC-funded EOA with an `approve(spender, amount)` posted to a
   contract-typed spender address.
2. The spender contract calling `IERC20.transferFrom(eoa, recipient, amount)`.

The third call reverts; the first two succeed under identical
gas-price and nonce conditions.

### Observed trace

A `cast run` against transaction
`0x44cacb8858e3f3c622ab836600397a26cf902286f1a73ef9faa8bc996faaf8af`
(block `39693027` on Arc testnet) produces the following frame:

```text
[41962] 0x3600…0000::transferFrom(<from>, <contract spender>, 100000)
  ├─ [34790] 0x3910B7cb…2b8::transferFrom(<from>, <contract spender>, 100000) [delegatecall]
  │   ├─ [3] 0x1800…0001::isBlocklisted(<contract spender>) [staticcall]
  │   │   └─ ← [StackUnderflow] EvmError: StackUnderflow
  │   └─ ← [Revert] EvmError: Revert
  └─ ← [Revert] EvmError: Revert
```

- The USDC implementation contract is `0x3910B7cbb3341f1F4bF4cEB66e4A2C8f204FE2b8`
  (delegate target of the `0x3600…0000` interface contract).
- The blocklist precompile at `0x1800000000000000000000000000000000000001`
  is invoked with the spender address as its argument.
- The precompile aborts with `StackUnderflow` before returning a value;
  the EVM `Revert` then unwinds the entire transferFrom frame.

### Hypothesis

The blocklist precompile appears to take its argument in a format that
is mis-aligned when the caller is a contract — possibly the USDC
implementation pushes a 32-byte word but the precompile expects a
20-byte address (or vice versa), causing the precompile's interpreter
to attempt a stack pop past its frame boundary. EOA spenders are
unaffected because the address of the spender in that path is the
transaction `origin`, which the precompile may extract from a
different source.

### On-chain reference

| Step | Transaction | Block | Outcome |
|---|---|---|---|
| EOA `transfer` from a USDC-funded EOA | `0xf7c0…df04` | (Arc testnet) | success, `gasUsed=54_538`, `Transfer` event |
| EOA `transferFrom` after `approve` | `0xed35…7287` | (Arc testnet) | success |
| Contract-spender `transferFrom` (via the `register` flow of the example contract that triggered this) | `0x44ca…f8af` | `39693027` | revert at `isBlocklisted` precompile |

### Asks

1. Is the `StackUnderflow` on contract spenders a known regression in
   either the Arc Reth client or the USDC implementation, and is there
   a node-side fix scheduled?
2. Is the precompile at `0x1800000000000000000000000000000000000001`
   the canonical Arc blocklist precompile, and is its calling
   convention documented anywhere?
3. We're happy to test against a patched node or share additional
   traces — please reach out at the contact email above.

---

## Issue 2 — Selective `eth_sendRawTransaction` Inclusion Stall

**Severity.** Initially appeared to block any dapp that broadcasts
many transactions in a short window. Trigger has since been isolated
(see *Trigger isolation* below) — the bug is real but a precise
dapp-side mitigation exists; the node-side underlying cause remains
open.

### Initial symptom (2026-04-29)

A correctly-signed EIP-1559 transaction is accepted by
`eth_sendRawTransaction` (no error). Within ~30 s the transaction
appears in the mempool (`eth_getTransactionByHash` returns it).
However:

- The transaction is **not included in any block**, despite normal
  block production (~0.5 s/block during the observation window).
- After ~3–5 minutes the transaction is **evicted from the mempool**:
  `eth_getTransactionByHash` returns "tx not found".
- The sender's `eth_getTransactionCount` does not advance past this
  nonce.
- Re-broadcasting the same signed payload (`eth_sendRawTransaction`
  with the same hash) is accepted again, the transaction re-enters
  the mempool briefly, and is evicted again.

### Initial (incorrect) hypothesis — ARCHIVED

Because some EOAs in the observation window landed transactions
normally while one specific EOA stalled across many minutes of
re-broadcast, the original report attributed this to a
*per-account inclusion filter* on the node side (sanctions, peer
routing hash buckets, or per-account mempool quotas). **This
hypothesis is no longer supported by the data** — see the next
section.

<details>
<summary>Original per-account observation (2026-04-29 stall) — kept for completeness</summary>

During the initial stall, transfers from six EOAs (`slot0..slot5`)
landed in normal windows while transfers from a seventh EOA (`slot6`)
stalled indefinitely:

| Sender EOA | Nonce after stall | Tx outcome |
|---|---|---|
| `0x1A71…C590` | advanced | success |
| `0x4C03…510E` | advanced | success |
| `0x824e…41C3` | advanced | success |
| `0xC72C…81B8` | advanced | success |
| `0x8549…5b07` | advanced | success |
| `0x05Fe…c9C5` | advanced | success |
| `0x2A82…2774` | locked at `5` | stalled across 10 min of re-broadcast |

Same code path, same gas-price (`maxFeePerGas=30 gwei,
maxPriorityFeePerGas=2 gwei`, well above Arc's ~20 gwei base fee),
same target contract.

</details>

### Trigger isolation (2026-05-02) — current understanding

The 2026-04-29 stall was reproduced with a structural change isolated:
the broadcasting code was modified to switch between **simultaneous
multi-EOA submission** (using `Promise.all` to broadcast a batch of
per-EOA transactions concurrently within the same block window) and
**sequential per-EOA submission** (a `for await` loop, one transaction
at a time, with a small post-transaction wait). Four back-to-back
runs were performed against Arc testnet:

| Per-tx wait between sends | Hand wallclock | Outcome |
|---|---|---|
| 8 s (slow) | 12.85 min | no stall |
| 2 s (mid) | 5.30 min | no stall |
| 200 ms (sub-block) | 3.05 min | no stall |
| 200 ms (sub-block) with LLM-generated decisions, ~1–20 s decision latency added | 4.62 min | no stall |

All four runs used the same set of EOAs as the original stall
(`slot0..slot7`), the same gas-price configuration, and the same
contract targets. The structural difference vs. the failing
2026-04-29 run is the **removal of every `Promise.all` parallel
broadcast** across EOAs.

**Findings:**

1. **Trigger:** simultaneous multi-EOA broadcast within the same block
   window. Replacing the `Promise.all` batch with sequential per-EOA
   submission removes the stall completely.
2. **Gap size is irrelevant within sane bounds.** 8 s, 2 s, and 200 ms
   all behave identically — even a sub-block-time spacing produces
   zero stall as long as the loop is sequential. The *ordering*, not
   the *spacing*, is the lever.
3. **The earlier per-account hypothesis is incorrect.** The same EOAs
   that previously stalled (including `0x2A82…2774`) now broadcast
   cleanly when the loop is sequential. There is no per-account
   mempool quota.
4. **The bug is mempool-pressure / gossip-race induced** by
   simultaneous multi-EOA submission, not an account-property filter.

### Likely upstream root cause

Circle's `malaketh-layered` repository (the layered execution-client
fork that Arc testnet runs) carries an open note in its
`docs/known-issues.md` along the lines of *"Reth doesn't take all
available pending txs — investigation underway"*. This framing lines
up exactly with the empirical trigger isolated above:
`Promise.all`-style parallel multi-EOA broadcast produces a burst of
pending transactions that the Reth fork does not pick up uniformly,
leaving some of them stranded in the mempool until eviction.

### Dapp-side mitigation

Sequentially broadcasting per-EOA transactions (a simple `for await`
loop with any post-tx wait between 200 ms and 8 s) eliminates the
stall in our environment. This is what the four PASSED runs above
relied on. The constraint is that a dapp wanting more than one
transaction per block window across multiple accounts must serialise
its broadcast, which has obvious throughput implications.

### Asks

1. Is the malaketh-layered repository's *"Reth doesn't take all
   available pending txs"* item the same root cause as the trigger
   isolated above? If so, an ETA on a node-side fix would let dapps
   drop the sequential constraint and broadcast in parallel safely.
2. Until the node-side fix lands, is the sequential `for await`
   pattern a supported workaround? Are there throughput
   recommendations for multi-account dapps that need more than one
   transaction per block window?
3. Is there a public status endpoint that surfaces mempool / inclusion
   health so dapps can defer broadcast during degraded windows?

---

## Issue 3 — USDC `transfer` Rejects an Amount the `balanceOf` View Says Is Held

**Severity.** Medium. Not a hard blocker — the workaround is to fund
accounts with a generous buffer above the intended outbound amount.
However it breaks the standard "check balance, transfer up to that
balance" pattern that every dapp uses.

### Trigger condition (as observed)

`IERC20.balanceOf(addr)` against the native USDC interface
(`0x3600000000000000000000000000000000000000`) returns a value `B`.
A subsequent `IERC20.transfer(to, A)` with `A < B` reverts with
`ERC20: transfer amount exceeds balance`. The rejection is from the
USDC implementation's own balance check, not a higher-level
allowance / blocklist failure.

After topping up the same EOA with additional USDC (well above the
intended outbound amount), the same `transfer(to, A)` succeeds
without any other change.

### Concrete observation

EOA `0x8549ff6dDEbf88072E78b301c496646c12755b07` on 2026-05-02 ~07:00 UTC:

| Step | Call | Returned / Reverted |
|---|---|---|
| 1 | `IERC20.balanceOf(0x8549…5b07)` | `559_xxx` (≈ 0.559 USDC, 6-decimal ERC-20 view) |
| 2 | `IERC20.transfer(<recipient>, 100_000)` (≈ 0.1 USDC) | revert: `ERC20: transfer amount exceeds balance` |
| 3 | `IERC20.transfer(0x8549…5b07, 1_000_000)` from a funded deployer EOA (top-up of +1.0 USDC) | success |
| 4 | Repeat step 2 with the same `100_000` amount | success |

The `balanceOf` view in step 1 was real (non-zero, non-stale,
repeatable across multiple calls), yet the contract rejected an
outbound transfer of less than 1/5 of that view as
"exceeds balance".

### Hypotheses (in decreasing order of likelihood)

1. **Pending-state vs. settled-state mismatch.** `balanceOf` may read
   pending (mempool-reflected) state, while `transfer`'s internal
   balance check reads settled (last-included-block) state. If a prior
   outbound transaction from the same EOA is in flight, the view
   over-reports.
2. **Native vs. ERC-20 dual-interface accounting.** Arc's USDC is a
   dual-interface token (native gas at 18 decimals, ERC-20 interface
   at 6 decimals over the same balance). A subtle rounding or scaling
   skew between the two views could explain the gap, especially when
   gas reservations on the native side debit the ERC-20 view between
   reads.
3. **Reserved gas pre-debit.** If the node reserves a portion of the
   native balance (which is also the ERC-20 balance) for pending
   transaction gas before that gas actually settles, an outbound
   `transfer` would see a debited balance that `balanceOf` doesn't
   reflect.

These hypotheses cannot be disambiguated without visibility into the
Arc USDC implementation source.

### Asks

1. Is the USDC `balanceOf` view supposed to reflect pending state or
   settled state? If pending, the dapp pattern of "view then transfer
   up to the view" is fundamentally racy on Arc.
2. A short note in `docs.arc.network` on the recommended buffer or
   waiting period between an inbound transfer and an outbound transfer
   of the same balance would prevent every dapp from rediscovering
   this independently.

---

## Notes for an independent reviewer

- All transaction hashes, contract addresses, and block numbers above
  are on Arc testnet and can be inspected via `https://testnet.arcscan.app`
  or any standard JSON-RPC tooling pointed at
  `https://rpc.testnet.arc.network`.
- The bugs are described in deliberately generic terms so that a
  competent reviewer can write their own minimal reproduction in
  whatever language and tooling they prefer (Foundry, viem, ethers,
  hardhat, raw `cast`, etc.). The trigger conditions for Issues 1 and
  2 are simple enough to express in a few lines of code; Issue 3 is
  intermittent and needs a specific timing window, but the observed
  conditions above describe what to look for.
- If you confirm or refute any of these in your own environment, the
  contact email at the top of this document is the right place to
  send the finding. We will incorporate independent confirmations into
  this document and credit the reviewer.

## Document version

- **v1.0** (2026-05-02) — Initial publication. Issues 1 and 2 from
  2026-04-29 observation; Issue 2 trigger isolation and Issue 3
  added 2026-05-02.
