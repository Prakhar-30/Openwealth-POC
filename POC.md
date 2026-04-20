# Openwealth × Reactive Network — POC Architecture

## Overview

A cross-chain automation layer that watches for USDC deposits into Openwealth's Ethereum deposit wallet, hands each observed deposit off to Openwealth for verification against an existing order, and on approval triggers a token mint on the destination chain into the client's wallet. Reactive Smart Contracts do the event detection and callback dispatch across both chains; Openwealth's existing order system stays the source of truth for orders and remains the sole verification authority — no mint happens without their explicit confirmation. The only new on-chain surface is one thin relay contract that bridges events between the RSC and Openwealth's backend, keeping order data off-chain and changes to Openwealth's systems minimal.

---

## 1. Design goals

| Goal | How this architecture addresses it |
|---|---|
| No changes to Openwealth's order system | Orders stay in Openwealth's DB; chain is unaware of order schema |
| Minimal on-chain surface | One relay contract, no order state on-chain, only event bridging |
| Openwealth stays the compliance authority | Every mint requires explicit Openwealth confirmation — RSC cannot mint autonomously |
| Single reconciliation stream | All lifecycle events flow through `VerificationRelay` — Openwealth subscribes to one contract |
| No off-chain relayer to operate | RSC handles cross-chain event detection and callback dispatch autonomously |

---

## 2. System components

**On Ethereum (origin):**
- `USDC` — existing token contract, no changes
- `DepositWallet` — `0xd1B22ea8d899F05B961274f1572d775d0b1D3A17` (provided)

**On destination chain (Besu-on-Reactive):**
- `TokenContract` — `0xb3f79B116b76FF00d240CEF10319fcB593Cc7C40` (provided). RSC callback signer granted `MINTER_ROLE`. `mint(address, uint256)` called via RSC callback.

**## OPEN: `VerificationRelay` contract** — required, but details depend on Openwealth's existing setup. This is a thin (~50 lines) stateless contract whose only job is to bridge events between the RSC and Openwealth's backend. Four functions:
  - `notifyDeposit(sender, amount, ethTxHash)` — called by RSC callback, emits `DepositObserved(depositId, …)`
  - `confirmOrder(depositId, clientWalletBesu, unitQuantity)` — called by Openwealth backend after DB match, emits `OrderVerified(depositId, …)`
  - `rejectDeposit(depositId, reason)` — called by Openwealth backend on match failure, emits `OrderRejected`
  - `notifyMinted(depositId, destTxHash)` — called by RSC callback after mint success, emits `MintReconciled`

  **Questions to confirm:**
  - Does Openwealth already have a contract of this kind (e.g., an order/event relay) we can extend, or is this net-new?
  - **The relay does not need to live on Ethereum.** The Reactive Smart Contract can dispatch callbacks to any RSC-supported destination chain, so the relay can sit on Besu-on-Reactive, Ethereum, or wherever Openwealth prefers. Ethereum is the natural default (same chain as the USDC deposit, same chain Openwealth's backend likely already talks to), but Besu is equally viable if that's simpler for ownership/permissioning. We should align on this before implementation.

**Off-chain (Openwealth-operated):**
- **Order management system** — existing. Source of truth for orders.
- **Backend listener** — watches `DepositObserved` events, matches to DB orders, signs and sends `confirmOrder` / `rejectDeposit` transactions to `VerificationRelay`.

**Reactive Network:**
- `OpenwealthRSC` — subscribes to three event streams and dispatches three callbacks.

---

## 3. Correlation model *(optional — nice to have)*

> **Note:** This section describes a privacy-enhancing pattern. It's **not required** for the POC to work. If Openwealth would rather pass `orderId` directly through events (simpler on their side, one less mapping to maintain), we can skip this entirely. Flagging it here so we can choose explicitly rather than defaulting silently.

Instead of passing `orderId` on-chain, we derive a `depositId`:

```
depositId = keccak256(abi.encodePacked(ethTxHash, logIndex))
```

- **Deterministic** — anyone can compute it from the Ethereum deposit event
- **Unique** — no two transfers share a `(txHash, logIndex)` pair
- **No coordination needed** — RSC and Openwealth independently derive the same ID
- **Privacy-preserving** — reveals nothing about the order, investor, or amounts

Openwealth's backend would maintain the mapping `depositId → orderId` internally. The chain never sees the orderId.

**If Openwealth prefers minimal changes on their side,** the simpler pattern is: RSC passes the raw deposit details to the relay, Openwealth's backend matches against its DB and passes its own `orderId` back in `confirmOrder`. Same flow, one less correlation layer. The remainder of this doc uses `depositId` as a placeholder — it can be replaced with `orderId` end-to-end with no structural change.

---

## 4. Flow — happy path

1. **Order pre-exists.** Openwealth has already created the order in their system — `(orderId, expectedSender, expectedAmount, clientWalletBesu, unitQuantity)` lives in their DB. The investor has been instructed to deposit `expectedAmount` USDC from `expectedSender` to `DepositWallet`.
2. **Client deposits USDC.** Investor sends USDC to `DepositWallet`. Standard ERC-20 `Transfer` event fires on Ethereum.
3. **RSC detects deposit.** `OpenwealthRSC` is subscribed to USDC `Transfer(to = DepositWallet)`. On match, it issues a callback: `VerificationRelay.notifyDeposit(sender, amount, ethTxHash)`.
4. **Relay emits observation.** `VerificationRelay` emits `DepositObserved(depositId, sender, amount, ethTxHash)`.
5. **Openwealth matches off-chain.** Openwealth's backend listener sees `DepositObserved`, looks up the matching order in its DB by `(sender, amount)`, runs any additional compliance checks (KYC, sanctions, order-still-open, etc.), and decides:
   - **Match + approved** → calls `VerificationRelay.confirmOrder(depositId, clientWalletBesu, unitQuantity)`
   - **No match / rejected** → calls `VerificationRelay.rejectDeposit(depositId, reason)` (flow ends here; Openwealth refunds manually from `DepositWallet`)
6. **Relay emits verification.** On `confirmOrder`, `VerificationRelay` emits `OrderVerified(depositId, clientWalletBesu, unitQuantity)`.
7. **RSC triggers mint.** `OpenwealthRSC` is subscribed to `OrderVerified`. On event, it issues a callback to the destination chain: `TokenContract.mint(clientWalletBesu, unitQuantity)`.
8. **Mint confirmation back to relay.** `OpenwealthRSC` is subscribed to `TokenContract.Transfer(from = 0x0, to = clientWalletBesu)` on the destination. On match, it calls back: `VerificationRelay.notifyMinted(depositId, destTxHash)`.
9. **Reconciliation.** `VerificationRelay` emits `MintReconciled(depositId, destTxHash)`. Openwealth's backend picks this up, updates order status to complete in its DB, and has both `ethTxHash` and `destTxHash` for audit.

---

## 5. Sequence diagram

```mermaid
sequenceDiagram
    autonumber
    participant OW as Openwealth Backend
    participant INV as Investor Wallet
    participant USDC as USDC (Ethereum)
    participant VR as VerificationRelay
    participant RSC as OpenwealthRSC (Reactive)
    participant TOK as TokenContract (Besu)

    Note over OW: order pre-exists in DB<br/>(orderId, sender, amount, clientBesu, qty)

    INV->>USDC: transfer(DepositWallet, amount)
    USDC-->>RSC: emit Transfer(to=DepositWallet)

    RSC->>VR: callback: notifyDeposit(sender, amount, ethTxHash)
    VR-->>RSC: emit DepositObserved(depositId, ...)
    VR-->>OW: emit DepositObserved(depositId, ...)

    OW->>OW: match depositId → order in DB<br/>run compliance checks

    alt match + approved
        OW->>VR: confirmOrder(depositId, clientBesu, qty)
        VR-->>RSC: emit OrderVerified(depositId, clientBesu, qty)

        RSC->>TOK: callback: mint(clientBesu, qty)
        TOK-->>RSC: emit Transfer(0x0, clientBesu, qty)

        RSC->>VR: callback: notifyMinted(depositId, destTxHash)
        VR-->>OW: emit MintReconciled(depositId, destTxHash)
        Note over OW: update order status = complete
    else no match or rejected
        OW->>VR: rejectDeposit(depositId, reason)
        VR-->>OW: emit OrderRejected(depositId, reason)
        Note over OW: refund from DepositWallet manually
    end
```

---

## 6. Failure modes and handling

| Failure | Detection | Resolution |
|---|---|---|
| Underfunded deposit (`amount < expectedAmount`) | Openwealth backend's DB match fails | `rejectDeposit(depositId, "UNDERFUNDED")`; manual refund from `DepositWallet` |
| Wrong sender | Openwealth backend's DB match fails | `rejectDeposit(depositId, "UNKNOWN_SENDER")`; manual refund |
| Duplicate deposit for same order | Openwealth backend sees second `DepositObserved` with same `(sender, amount)` for an already-fulfilled order | `rejectDeposit(depositId, "DUPLICATE")`; manual refund |
| Openwealth backend offline / slow | No `confirmOrder` or `rejectDeposit` arrives | Deposit sits unconfirmed. Openwealth's own SLA governs timeout; manual reconciliation when backend recovers |
| Mint tx fails on destination | `Transfer(0x0, …)` event never fires on Besu | RSC has a configurable block-count timeout after `OrderVerified`. On timeout, callback: `VerificationRelay.notifyMintFailed(depositId, reason)`. Openwealth retries or refunds |
| `confirmOrder` sent with wrong `clientBesu` or `qty` | Openwealth notices in reconciliation | Cannot reverse mint; requires burn flow on destination (out of POC scope) |

---

## 7. Questions back to Openwealth (mapping their section 4)

- **Trigger model:** We propose direct ERC-20 `Transfer` event subscription filtered on `to = DepositWallet`. No custom source contract needed. Confirm this matches Openwealth's expectations, or if deposits may arrive via a contract (e.g. Safe) that emits a different event shape.
- **Verification model:** Fully off-chain matching in Openwealth's system, with a thin on-chain relay (`VerificationRelay`) as the only touchpoint. This keeps order data off-chain. Confirm this fits Openwealth's preference vs. a more on-chain gateway model.
- **`VerificationRelay` existing system:** Does Openwealth already have a contract serving this purpose (order/event relay, bridge coordinator, etc.) we can extend? If yes, please share details — contract address, ABI, ownership model. If no, we'll deploy a new one.
- **`VerificationRelay` chain placement:** Ethereum (same chain as deposit) or Besu (same chain as mint)? The RSC can dispatch callbacks to either; we'd like Openwealth's preference based on where the backend is easiest to wire up.
- **Mint function signature:** We assume `mint(address to, uint256 amount)` with the RSC callback signer granted `MINTER_ROLE`. Please confirm ABI and share role-setup steps.
- **Correlation ID preference:** Use `depositId` (hash-derived, privacy-preserving — section 3) or pass Openwealth's `orderId` directly through events (simpler)?
- **Reconciliation format:** We emit `MintReconciled(depositId, destTxHash)` on the relay, with `ethTxHash` recoverable from the original `DepositObserved` event. Confirm this is sufficient for Openwealth's accounting, or specify additional fields.
- **Besu integration status:** Confirm timeline for Besu availability as a Reactive destination chain — this is the gating dependency for the destination-side callback.
