# Multi-Restaurant Order — PRD

## Overview

**Problem:** Users want to order from multiple restaurants in a single checkout for group orders or variety, but current flows require separate orders.

**Solution (high-level):** Allow users to add items from multiple restaurants to one cart and complete a single unified checkout that creates a parent order and child orders per merchant, handles dispatch routing (single or multiple couriers), and performs split settlements.

**Scope:** Customer web & mobile apps, merchant portal/receipts, payments & settlement, dispatch routing and backend marketplace services. Initial pilot limited to same-geography restaurants and opt-in merchants.

---

## Goals & Success Metrics

- **Primary goal:** Reduce friction for multi-restaurant group orders and increase basket size.
- **KPIs:** Adoption rate of multi-restaurant cart, conversion rate, AOV lift, delivery SLA compliance, merchant acceptance rate, refund rate for combined orders.
- **Example targets:** 10% adoption in 3 months; +15% AOV for multi-restaurant orders; <2% delivery-related complaints.

---

## User Personas

- **Group organizer:** Needs single payment, clear ETAs for multiple items.
- **Family user:** Wants variety; values combined discounts or offers.
- **Multi-merchant shopper:** Chooses specific items across restaurants.
- **Merchant operator:** Needs clear child-order details and settlement info.

---

## User Stories

- As a user, I can add items from multiple restaurants to one cart and checkout once.
- As a user, I can view per-restaurant ETA, fees, and subtotal within the cart.
- As a user, I can choose (or be offered) single-courier coordinated pickup when feasible.
- As a merchant, I receive only my child-order with prep and pickup instructions.
- As an admin, I can view parent and child orders and settlement breakdowns.

---

## UX / Flow (High-level)

1. Adding items: Cart groups items by restaurant; when user adds from another restaurant show a prompt explaining combined checkout.
2. Cart view: Per-restaurant subtotals, prep times, delivery fees, taxes, and a combined total.
3. Delivery options: Single courier (if feasible) OR multi-courier (fallback). Pickup option remains per-restaurant.
4. Checkout: Single payment with final breakdown; user confirms and pays.
5. Order tracking: Unified parent order with child-order status chips and per-restaurant ETA.
6. Post-order: Single receipt for user; per-merchant child-order receipts for settlements.

---

## Functional Requirements

- **Cart model:** Support multi-restaurant cart with grouping metadata and UI grouping.
- **Order model:** Create a parent order and child orders (one per merchant) with unique IDs and linkages.
- **Checkout:** Single payment transaction that maps to split ledger entries for each child-order.
- **Dispatch:** Dispatch engine evaluates single-courier route feasibility; else assign multiple couriers.
- **Pricing calculation:** Compute per-merchant item totals, taxes, delivery fees, platform commission, and combined total.
- **Settlement:** Record payout splits, support partial refunds per child-order and reconciliation tools.
- **APIs:** Extend cart, checkout, order, payments, dispatch, and settlement endpoints.
- **Notifications:** Per-merchant and per-user updates; order status for each child-order.
- **Admin tools:** UI to inspect, debug, and reconcile parent/child orders.

---

## Non-functional Requirements

- **Scalability:** Support expected multi-restaurant volumes with low latency.
- **Reliability:** Idempotent order creation; atomic ledger writes for payments/splits.
- **Latency:** Cart and checkout operations <500ms targets for common paths.
- **Security:** PCI-DSS compliance for payments; merchant data isolation in settlement flows.
- **Observability:** Metrics, logs, and alerts for split failures, dispatch anomalies, and payment errors.

---

## Merchant & Operational Considerations

- **Opt-in:** Only merchants that opt-in and meet SLA/packaging standards participate.
- **Acceptance/rejection:** Merchants receive their child-order to accept or reject; rejection triggers fallback logic (notify user, auto-remove, or suggest alternatives).
- **Preparation windows:** Sync cook times with combined pickup schedule; merchants can configure buffers.
- **Packaging:** Labeling guidelines to prevent mixups; clear packing slip per child-order.
- **Support playbooks:** CS flows for mixed-order refunds, missing items, and partial deliveries.

---

## Dispatching & Delivery Logic

- **Prefer single courier** when: combined route fits ETA constraints, distance thresholds met, and courier capacity allows.
- **Fallback to multiple couriers** when single-route violates freshness or SLA.
- **Constraints:** Max pickup-window, distance threshold between restaurants, courier capacity.
- **ETA computation:** Per-restaurant ETA = prep time + courier travel; present both per-restaurant and overall ETA to user.

---

## Payments, Pricing & Settlements

- **Single charge to user;** create ledger entries mapping to child-orders for payouts.
- **Fee models:** Option A — per-restaurant delivery fees; Option B — single combined delivery fee (experiment in A/B test).
- **Commissions & taxes:** Applied per child-order; tax rules calculated per merchant jurisdiction.
- **Refunds:** Support partial refunds per child-order; adjust merchant payouts and platform fees accordingly.

---

## Metrics & Analytics

- **Events to track:** Cart_multi_restaurant_started, checkout_multi_restaurant_completed, dispatch_mode_assigned, split_settlement_failed, refund_partial_processed.
- **Dashboards:** Adoption rate, AOV lift, delivery SLA, merchant rejection rate, complaints & refunds.
- **A/B tests:** Fee model (combined vs per-merchant), single-courier acceptance incentives.

---

## Acceptance Criteria & QA

- Users can add items from multiple restaurants and successfully complete checkout.
- Parent and child orders are created correctly; merchants receive correct child-orders.
- Payments ledger splits match merchant payouts in reconciliation tests.
- Tracking UI reflects child-order statuses accurately.
- Edge cases validated: merchant rejection, partial fulfillment, courier failure, refunds.

---

## Rollout & Roadmap

- **Phase 0 (Pilot):** Internal merchants, limited geography, separate deliveries only, basic UI.
- **Phase 1:** Enable single-courier routing in pilot zones, settlement automation.
- **Phase 2:** Scale to additional cities, refine fees and UX, run promotions.
- **Phase 3:** Advanced features — split payments, scheduled multi-restaurant orders, bundle offers.

---

## Risks & Mitigations

- **Routing complexity → delays:** Conservative single-courier constraints; monitor and iterate.
- **Merchant ops confusion:** Onboarding docs, clear child-order UI, training.
- **Reconciliation errors:** Robust ledger with automatic checks and daily reconciliation alerts.
- **Customer dissatisfaction from multiple deliveries:** Transparent fee & ETA display; compensation rules.

---

## Legal & Compliance

- Update merchant agreements for combined orders and single-payment settlements.
- Ensure tax compliance per merchant jurisdiction and update T&Cs/privacy if required.

---

## Open Questions

- Should platform subsidize extra delivery cost for combined routes or pass to the user?
- Should merchant opt-in be mandatory? (Recommended: yes for pilot.)
- When should split payments (friends paying separately) be introduced?

---

*Prepared for Zomato product review. Contact product manager for next steps: detailed wireframes, API schema, or pilot merchant list.*
