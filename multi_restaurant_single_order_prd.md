# Multi-Restaurant Single Order PRD

**Feature:** Multi-Restaurant Single Order

**Owner:** Product Manager, Zomato

**Date:** April 5, 2026

**Version:** 1.0

---

## 1. Summary

Enable customers to select items from multiple restaurants in one unified order and checkout experience. The feature should make cross-restaurant ordering seamless while preserving restaurant-specific fulfillment, pricing, delivery, and tracking.

## 2. Problem Statement

Today, users must place separate orders for each restaurant. This creates friction when groups want different cuisines, causes duplicate checkout effort, and reduces average order value. Customers need a simple way to build one cart from multiple restaurants while Zomato handles restaurant routing, fulfillment, and tracking.

## 3. Goals

- Increase average cart size and order frequency
- Improve user convenience for group and multi-cuisine meals
- Reduce checkout drop-off by unifying order flow
- Maintain clear fulfillment and tracking per restaurant
- Preserve restaurant autonomy and operational constraints

## 4. Success Metrics

- Adoption rate: % of eligible users using multi-restaurant checkout
- Conversion lift: increase in completed orders for multi-restaurant carts
- AOV lift: average order value uplift for multi-restaurant orders
- Time-to-checkout reduction vs separate orders
- Customer satisfaction / NPS lift for group ordering
- Operational reliability: < 1% failure rate for multi-restaurant checkouts

## 5. User Personas

- **Group Organizer:** Orders for friends/family with different food preferences.
- **Office Lunch Buyer:** Needs one checkout for multiple teams/vendors.
- **Family Shopper:** Wants pizza + sushi + dessert from different restaurants in one delivery.
- **Busy User:** Wants fewer checkouts and a single cart experience.

## 6. User Stories

1. As a customer, I want to add items from more than one restaurant into the same cart.
2. As a customer, I want to see separate shipping, delivery time, preparation time, and charges for each restaurant.
3. As a customer, I want to pay once and have Zomato split the order correctly between restaurants.
4. As a customer, I want a single confirmation with restaurant-specific order details.
5. As a customer, I want separate tracking and order status updates for each restaurant.
6. As a customer, I want to know if a multi-restaurant order is unavailable for my address.
7. As a restaurant partner, I want to receive only my portion of the order with clear itemization.
8. As a logistics operator, I want to route delivery to handle multiple pickup locations and a single destination efficiently.

## 7. Scope

### In Scope

- Unified cart across multiple restaurants
- Single checkout/payment with split settlement
- Restaurant-level fulfillment and tracking
- Support for delivery and pickup where logistics allow
- Display of aggregated order summary
- Menu availability checks for each restaurant
- Fee and tax calculation per restaurant
- Customer support flow for multi-restaurant orders

### Out of Scope (Phase 1)

- Cross-restaurant item bundling / combined discounts
- Advanced multi-restaurant delivery optimization beyond basic routing
- Marketplace for shared kitchens or single-restaurant split menu
- Multi-restaurant orders with more than 3+ restaurants if logistics disallow

## 8. Functional Requirements

### 8.1 Cart and Menu Experience

- Allow browsing and adding items from multiple restaurants in one cart.
- Restrict the cart to restaurants that can fulfill the same delivery location.
- Show restaurant-specific badges for items already in cart from another restaurant.
- Display a “multi-restaurant cart” indicator when more than one restaurant is included.

### 8.2 Checkout Flow

- Single checkout flow with one payment authorization.
- Show line-item breakdown by restaurant in order review.
- Display restaurant-specific:
  - itemized charges
  - subtotal
  - delivery fee
  - packaging fee
  - taxes
  - estimated preparation time
  - estimated delivery time
- Include a consolidated total amount.
- Calculate combined promotions or apply only eligible restaurant-level discounts.

### 8.3 Delivery and Fulfillment

- Support:
  - multiple pick-ups with one delivery address
  - pickup from one restaurant and delivery from another if logistics permit
- Clearly show separate delivery estimates if restaurants have different preparation/dispatch windows.
- If restaurants cannot deliver together, show a warning and either:
  - prevent adding that restaurant
  - suggest separate orders
- Allow customers to choose a single delivery address for all restaurants.
- For pickup orders, allow only compatible restaurants within the same pickup station or area.

### 8.4 Order Management

- Create a single order ID at the platform level with nested restaurant order IDs.
- Send restaurant-specific tickets to each restaurant.
- Provide status updates per restaurant: accepted, preparing, out for delivery, delivered.
- Offer a single consolidated order history entry with expandable restaurant-level details.

### 8.5 Payment & Settlement

- Authorize one payment amount at checkout.
- Split payment across restaurants and delivery/logistics.
- Handle refunds and cancellations per restaurant portion.
- Support wallet/offer redemption and ensure discounts are applied correctly.
- Capture full amount and manage settlement with partner restaurants separately.

### 8.6 Notifications

- Send combined confirmation notification with restaurant details.
- Send restaurant-level status updates.
- Notify customers of delays or issues from any restaurant.
- Provide one final delivered/completed notification once all restaurant orders are delivered, plus intermediate updates.

### 8.7 Support & Refunds

- Provide a single support contact for multi-restaurant orders.
- Display restaurant-specific order details in support ticket.
- Handle partial fulfillment and refunds transparently.
- Allow customers to cancel before restaurant acceptance or if the order has not entered preparation.

## 9. UX / UI Requirements

### Homepage / Search

- Add a “Multi-Restaurant Order” entry point or banner as an option.
- Allow users to filter restaurants by multi-order eligibility.

### Restaurant Listing

- Show “Can combine with other restaurants” indicator.
- Use visual cues for restaurants compatible with existing cart contents.

### Cart Screen

- Group items by restaurant.
- Provide a summary section:
  - number of restaurants
  - total estimated cost
  - aggregate delivery time window
- Allow editing items by restaurant block.

### Checkout Screen

- Present itemized sections per restaurant.
- Display combined fees clearly.
- Provide a warning if one restaurant adds delay.
- Keep all checkout fields unified (address, payment, instructions).

### Order Tracking

- Show a summary card with each restaurant’s status.
- Offer expandable sections for per-restaurant ETA and delivery partner info.
- If multiple deliveries occur, show expected sequence.

## 10. Non-Functional Requirements

- Availability: 99.95% uptime for multi-restaurant checkout flow.
- Performance: Cart and checkout pages must load within 2 seconds.
- Scalability: Support simultaneous multi-restaurant order traffic growth.
- Security: PCI-compliant payment handling and authorization.
- Data consistency: Ensure order state is synchronized across restaurants.
- Localization: Support regional languages and currencies.
- Accessibility: WCAG AA compliance for cart and checkout experience.

## 11. System Design Considerations

### Architecture

- Frontend: enhanced cart components, restaurant eligibility checks, aggregated summary.
- Backend: multi-restaurant order service, order-splitting logic, payment orchestration, fulfillment engine.
- Order database: parent order record + child restaurant orders.
- Logistics: route optimization for pickup from multiple locations.
- Notifications: event-driven updates per child order.

### Data Model (High Level)

- ParentOrder
  - user_id
  - delivery_address
  - total_amount
  - payment_status
  - created_at
- ChildOrder
  - parent_order_id
  - restaurant_id
  - restaurant_order_id
  - subtotal
  - delivery_fee
  - tax
  - status
- OrderItem
  - child_order_id
  - menu_item_id
  - quantity
  - price
- PaymentSplit
  - parent_order_id
  - child_order_id
  - amount
  - settlement_status

## 12. Business Rules

- Only restaurants eligible for same delivery address and time window can be combined.
- Offers/promotions may be restaurant-specific and cannot always cross-apply.
- If any restaurant becomes unavailable during checkout, update cart and request customer confirmation.
- Delivery fee aggregation may use the highest applicable fee or a calculated combined fee based on route.
- Packaging fees remain restaurant-specific.
- Cancellation/refund policy should mirror existing restaurant-level policy with a consolidated experience.

## 13. Dependencies

- Restaurant partner systems capable of receiving split order tickets
- Payment gateway support for split settlement and single capture
- Logistics/routing engine updates
- Menu availability and delivery area validation services
- Order tracking infrastructure
- Customer support system integration

## 14. Risks

- Increased operational complexity for restaurants and delivery
- Potential for delayed orders if one restaurant slows the whole multi-restaurant flow
- Payment settlement issues across multiple partners
- Higher failure rate if eligibility checks are not robust
- User confusion if status updates are not clearly separated

## 15. Assumptions

- Zomato can route orders from multiple restaurants within a single city/zone.
- Restaurants support receiving digital order tickets from a shared order system.
- Existing delivery partners can handle multi-pickup routing.
- Customers prefer one checkout over multiple separate orders for convenience.

## 16. Open Questions

- Should we support multi-restaurant pickup plus delivery in Phase 1?
- How many restaurants should be allowed per single order?
- Will shared delivery fees be flat, or dynamically computed?
- Should we offer a “recommended set” of compatible restaurants?
- How should we handle refunds if one restaurant cancels but others continue?

## 17. Launch Plan

### Phase 1

- Internal pilot with limited restaurants in a single city
- Support delivery orders only
- Limit to 2–3 restaurants per order
- Collect metrics and operational feedback

### Phase 2

- Expand availability to more cities
- Add pickup compatibility
- Introduce smarter delivery routing
- Add promotion eligibility and group-order discounts

## 18. Appendix

### Example Flow

- User selects restaurant A, adds dishes
- User browses restaurant B, adds dishes
- App confirms both restaurants deliver to same address
- User proceeds to checkout
- App shows order split, fees, and total
- User pays once
- Platform sends order to restaurant A and B separately
- User sees a single order summary with two restaurant statuses
- Delivery partner picks up both orders and delivers to user

---

This PRD is designed to cover product, operational, technical, and launch aspects for a comprehensive multi-restaurant ordering feature.
