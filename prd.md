Worders PRD - WhatsApp Ordering SaaS for Small Restaurants
---
Problem Statement
Small restaurants in Mexico (taquerías, fondas, cafés, cloud kitchens, food trucks) struggle with WhatsApp-based ordering:
- Manual WhatsApp conversations cause order errors and missed sales
- No structured menu, leading to back-and-forth clarifications
- No systematic way to manage menus, orders, or delivery zones
- Difficulty tracking order status and managing delivery
- Restaurants need an affordable, simple system to digitize their ordering
Worders solves this by turning WhatsApp into a complete ordering system with an intelligent chatbot for customers and a clean web dashboard for restaurant owners.
---
Solution
Worders is a SaaS platform that integrates with WhatsApp to provide:
- For customers: Browse menu, customize orders with modifiers, select pickup/delivery, pay via cash or transfer, and receive automatic order updates — all without leaving WhatsApp
- For restaurant owners: A web dashboard to manage menus, view live orders, configure delivery zones, handle payment verification, and control operating hours — all in one place
Key differentiators:
- WhatsApp-first experience (no app download required for customers)
- Structured ordering with full modifier support
- Built on Wasp + Open SaaS for fast development
- Uses Baileys for WhatsApp integration
- Designed for Mexico market (Spanish, MXN, Mexican phone/address formats)
---
User Stories
1. Restaurant Onboarding
1. As a restaurant owner, I want to sign up for Worders, so that I can start managing my restaurant's ordering system
2. As a restaurant owner, I want to complete a setup checklist before going live, so that my customers have a complete and functional ordering experience
3. As a restaurant owner, I want to connect my WhatsApp number via QR code from the dashboard, so that customers can start ordering through WhatsApp
4. As a restaurant owner, I want to configure my business hours and operating status (open/paused/closed), so that customers know when they can order
5. As a restaurant owner, I want to configure default pickup and delivery ETA ranges, so that I can confirm orders faster when needed
2. Menu Management
6. As a restaurant owner, I want to create categories for my menu, so that customers can browse logically
7. As a restaurant owner, I want to add menu items with names, descriptions, and prices, so that customers can see what I offer
8. As a restaurant owner, I want to create modifier groups (e.g., "Protein", "Size", "Extras") with options and price adjustments, so that customers can customize their orders
9. As a restaurant owner, I want to mark items and categories as available/unavailable, so that I can control what's orderable
10. As a restaurant owner, I want to enable or disable pickup and delivery fulfillment options, so that I can control how orders are fulfilled
11. As a restaurant owner, I want to create delivery zones with different fees, so that I can charge appropriately based on distance
12. As a restaurant owner, I want to set an optional minimum order amount for delivery, so that small orders are not worth the delivery cost
3. WhatsApp Ordering Flow
13. As a customer, I want to start a conversation with the restaurant's WhatsApp and see a home menu with options, so that I know what I can do
14. As a customer, I want to browse categories and items using numbered replies, so that ordering is fast and clear
15. As a customer, I want to customize my order with modifiers (size, extras, notes), so that the restaurant knows exactly what I want
16. As a customer, I want to review my cart before submitting, so that I can make corrections
17. As a customer, I want to add multiple items to my cart before submitting, so that I can order everything in one go
18. As a customer, I want to edit or remove items from my cart before submitting, so that I can correct mistakes
19. As a customer, I want to choose between pickup and delivery, so that I can specify how I want to receive my order
20. As a customer, I want to select a delivery zone and provide my address, so that the restaurant knows where to deliver
21. As a customer, I want to optionally share a location pin for delivery, so that the address is clearer
22. As a customer, I want to pay via cash or bank transfer, so that I can use my preferred payment method
23. As a customer, I want to receive automatic WhatsApp updates when my order status changes, so that I know what's happening
4. Order Management
24. As a restaurant owner, I want to see a live queue of orders needing action, so that I can process orders quickly
25. As a restaurant owner, I want to view pending orders that require confirmation, so that I can accept or reject them
26. As a restaurant owner, I want to view orders awaiting transfer proof review, so that I can verify payments
27. As a restaurant owner, I want to confirm an order with an ETA, so that the customer knows when their order will be ready
28. As a restaurant owner, I want to reject an order, so that I can decline orders I cannot fulfill
29. As a restaurant owner, I want to mark orders as ready for pickup or out for delivery, so that customers are notified
30. As a restaurant owner, I want to update order status to completed, so that the order lifecycle is closed
31. As a restaurant owner, I want to adjust delivery zone/fee before confirming if the address doesn't match the zone, so that pricing is correct
32. As a restaurant owner, I want to receive WhatsApp notifications for new orders, so that I don't miss them
5. Customer Experience
33. As a returning customer, I want my name and delivery details remembered, so that I don't have to re-enter them
34. As a returning customer, I want to repeat my last order with one command, so that reordering is fast
35. As a customer, I want to check the status of my active order, so that I know when it will be ready
36. As a customer, I want to talk to a human when I have special requests, so that I can get help
6. Payments
37. As a restaurant owner, I want to configure bank transfer instructions with optional QR or SPEI link, so that customers know how to pay
38. As a restaurant owner, I want to review transfer proof screenshots sent by customers, so that I can verify payments
39. As a restaurant owner, I want to mark transfer orders as paid after verifying, so that I can confirm the order
40. As a restaurant owner, I want to track which orders are paid vs pending payment, so that I can manage cash flow
41. As a restaurant owner, I want to manually track refunds for rejected paid orders, so that the system reflects reality
7. Subscription & Billing
42. As a restaurant owner, I want a free 1-month trial when I go live, so that I can try Worders before paying
43. As a restaurant owner, I want to subscribe to a monthly plan via Stripe, so that I can continue using Worders after the trial
44. As a restaurant owner, I want my WhatsApp bot to stop accepting orders when my trial/subscription ends, so that I understand my access has changed
45. As a restaurant owner, I want to keep read-only dashboard access after my subscription ends, so that I can see my history
8. Marketing & Distribution
46. As a restaurant owner, I want a shareable WhatsApp link and QR code for my restaurant, so that I can put it on menus, Instagram, tables, and flyers
47. As a restaurant owner, I want a prefilled message when customers click my link/QR, so that the conversation starts easily
9. Internal Admin (Worders Team)
48. As a Worders admin, I want to see all restaurants, their subscription status, and WhatsApp connection status, so that I can support them
49. As a Worders admin, I want to view basic order activity per restaurant, so that I can monitor usage
50. As a Worders admin, I want to pause or suspend a restaurant's account if needed, so that I can handle issues
---
Implementation Decisions
Architecture
- Platform: Build on top of Wasp + Open SaaS starter
- WhatsApp Integration: Separate Baileys service handles session management and message transport
- Logic Ownership: Wasp owns all business logic (menus, orders, customers, settings); Baileys handles only connectivity
- Language: Spanish-only for MVP
- Market: Mexico only
Core Modules to Build/Modify
1. Restaurant Domain Module - Restaurant entity, settings, business hours, delivery zones
2. Menu Management Module - Categories, items, modifier groups, modifier options, availability
3. Customer & Cart Module - Customer by phone, cart with 25-min expiration, resume behavior
4. Order Module - Order state machine, separate payment status, order numbers, auto-expiration
5. WhatsApp Integration Module - API endpoints for Baileys, inbound/outbound messaging
6. Chatbot State Machine - Deterministic flows with numbered replies
7. Owner Dashboard Module - Live queue, action-required prioritization, order actions
8. Notification Module - WhatsApp templates for order events
9. Subscription & Billing Module - Single Stripe plan, trial logic, access enforcement
10. Internal Admin Module - Restaurant listing, status monitoring
Database Schema (High-Level Entities)
- Restaurant - Links to User, holds settings, hours, subscription state
- DeliveryZone - Per-restaurant zones with fees
- MenuCategory, MenuItem, ModifierGroup, ModifierOption - Menu structure
- Customer - Per-restaurant by phone number
- Cart, CartItem - Shopping cart with expiration
- Order, OrderItem - Order with dual status (operational + payment)
- PaymentProof - Transfer receipt metadata
- OrderTimelineEvent - Status change history
- WhatsAppConnection - Session state per restaurant
API Contracts (Wasp ↔ Baileys)
- Inbound: POST /api/whatsapp/inbound, POST /api/whatsapp/media, POST /api/whatsapp/status
- Outbound: Wasp calls Baileys to send messages to customers
Chatbot Flow States
HOME_MENU → BROWSE_CATEGORIES → BROWSE_ITEMS → CONFIGURE_ITEM → CART_REVIEW → CHECKOUT_FULFILLMENT → CHECKOUT_PAYMENT → ORDER_SUBMITTED → ORDER_LOOKUP → HUMAN_HANDOVER
---
Testing Decisions
- Test external behavior only, not implementation details
- Use existing Wasp operation patterns with mock context
- Focus on domain logic: order status transitions, pricing, cart persistence
- Priority test modules:
  1. Order state machine
  2. Cart module (add items, modifiers, expiration)
  3. Pricing calculator
  4. Chatbot flow state transitions
  5. Customer memory (repeat order, address reuse)
---
Out of Scope
- Multi-location restaurants
- Staff accounts beyond owner
- Scheduled orders (ASAP only)
- Real-time websockets (polling OK)
- Public web menu page
- Dine-in/table ordering
- Inventory counts (on/off only)
- AI/LLM in ordering flow
- Multi-country support
- English language
- Multiple subscription tiers
- Invoicing/facturación
- Driver marketplace
- Live delivery tracking
- Customer login/accounts
- Full chat transcript in dashboard
- Rich WhatsApp UI (text + numbered replies only)
---
Further Notes
- The existing Open SaaS starter provides auth, subscription billing, and admin UI scaffolding. Reuse these patterns.
- Baileys is a pure transport layer; all business logic lives in Wasp.
- MVP prioritizes reliability over novelty. Structured deterministic flows reduce order errors.
- WhatsApp link/QR generation is high-value and low-effort.
- "Action-required first" queue matches how small restaurants actually operate: unblock bottlenecks fast.
