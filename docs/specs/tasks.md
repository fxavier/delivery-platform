# Implementation Tasks: Multi-Merchant Delivery Marketplace

## Overview

Tasks are grouped by phase and build incrementally toward a working MVP. The MVP focuses on: merchant onboarding, catalog management, guest checkout, and secure delivery confirmation (DCC).

**Stack**: Java 21 + Spring Boot + Spring Modulith · Flutter · Angular 20 + TailwindCSS · PostgreSQL + PostGIS · Redis

---

## Phase 1: Backend Foundation

- [ ] 1. Project setup and database schema
  - Set up Spring Boot project with Spring Modulith
  - Apply initial Flyway migrations (see `database-design.md`)
  - Configure PostgreSQL, Redis, and basic security (JWT)
  - _Requirements: 11_

- [ ] 2. Merchants module
  - Merchant entity, repository, service, and REST controller
  - Registration, approval workflow, profile update, list by city/vertical
  - _Requirements: 1_

- [ ] 3. Users and authentication module
  - User entity with roles (ADMIN, MERCHANT, COURIER, CLIENT)
  - OAuth2/OIDC + JWT setup, registration flows per role
  - Route guards and permission checks
  - _Requirements: 3_

- [ ] 4. Catalog module
  - Catalog, Category, Product entities and CRUD APIs
  - Availability management, product modifiers
  - Merchant-scoped access control
  - _Requirements: 1.3–1.6_

- [ ]* 5. Property test: merchant data isolation (P1)
  - Verify no cross-merchant data leakage in catalog and order queries
  - _Requirements: 1_

---

## Phase 2: Orders and Guest Checkout

- [ ] 6. Orders module
  - Order and OrderItem entities
  - Order creation for registered clients and guests
  - Guest fields: `guest_name`, `guest_phone`, `guest_email`, `tracking_token`
  - Order status state machine
  - _Requirements: 4_

- [ ] 7. Guest checkout flow
  - Public browsing endpoints (merchants, catalogs, products)
  - Guest order creation endpoint (no auth required)
  - Tracking endpoint using `tracking_token`
  - Guest-to-registered account conversion
  - _Requirements: 2_

- [ ]* 8. Property test: guest order tracking (P2)
  - Verify tracking token uniquely identifies the correct order
  - _Requirements: 2_

- [ ]* 9. Property test: order status transitions (P4)
  - Verify only valid state machine transitions are accepted
  - _Requirements: 4_

---

## Phase 3: Delivery and DCC

- [ ] 10. Delivery module
  - Delivery entity, courier assignment, status updates
  - DCC generation (4-digit PIN) on order confirmation
  - DCC validation: expiry, attempt limits, lockout
  - Admin override with audit log
  - _Requirements: 5, 8_

- [ ] 11. Notifications module
  - Send DCC to client via SMS/push/email/WhatsApp on order confirmation
  - Order status change notifications
  - Resend DCC endpoint
  - _Requirements: 7_

- [ ]* 12. Property test: DCC security (P3)
  - Verify DCC is rejected when expired, mismatched, or attempts exceeded
  - _Requirements: 5_

- [ ]* 13. Property test: DCC lockout (P8)
  - Verify lockout is enforced after max attempts
  - _Requirements: 5_

---

## Phase 4: Payments

- [ ] 14. Payments module
  - Payment entity and service
  - M-Pesa, Multibanco, and card gateway integrations
  - MZN/USD currency handling with exchange rates
  - Refund processing
  - _Requirements: 6_

- [ ]* 15. Property test: payment idempotency (P5)
  - Verify duplicate payment requests with same idempotency key are processed once
  - _Requirements: 6_

---

## Phase 5: Flutter Mobile Apps

- [ ] 16. Flutter Client App
  - Project setup with BLoC, navigation, auth + guest mode
  - Merchant list, catalog browse, product detail screens
  - Guest checkout flow: address form, contact info, order confirmation
  - Order tracking screen with DCC display and resend option
  - _Requirements: 12_

- [ ] 17. Flutter Courier App
  - Project setup with BLoC, courier auth
  - Assignment list and delivery detail screens
  - DCC entry screen with validation feedback
  - Proof of delivery (photo/signature optional)
  - _Requirements: 8, 12_

---

## Phase 6: Angular Web Backoffice

- [ ] 18. Angular project setup
  - Angular 20 + TailwindCSS, feature-based structure
  - Auth service, route guards, HTTP interceptors
  - _Requirements: 13_

- [ ] 19. Catalog management
  - Catalog, category, and product CRUD screens
  - Image upload, availability toggle, modifier management
  - _Requirements: 1.3–1.6, 13_

- [ ] 20. Order management
  - Order queue with status filters and real-time updates
  - Order detail view with status management
  - _Requirements: 13_

- [ ] 21. Analytics dashboard
  - Key metrics overview (orders, revenue, top products)
  - Date range selector, data export (PDF/CSV/Excel)
  - _Requirements: 9, 13_

---

## Phase 7: Integration and Testing

- [ ] 22. End-to-end: guest checkout to delivery
  - Full flow: browse → guest order → DCC sent → courier completes with DCC
  - _Requirements: 2, 5_

- [ ] 23. End-to-end: registered client order
  - Full flow: login → order → payment → dispatch → delivery
  - _Requirements: 4, 6, 8_

- [ ]* 24. Property test: catalog availability enforcement (P6)
  - Verify unavailable products cannot be ordered
  - _Requirements: 1.5_

- [ ]* 25. Property test: role-based access (P7)
  - Verify role permissions are enforced across all endpoints
  - _Requirements: 3_

---

## Phase 8: Deployment

- [ ] 26. Containerization
  - Dockerfiles for backend, web backoffice
  - Docker Compose for local development
  - Flyway migration scripts finalized
  - _Requirements: 11_

- [ ] 27. Monitoring and observability
  - OpenTelemetry tracing and metrics
  - Health check endpoints
  - DCC audit trail monitoring
  - _Requirements: 11_

---

## Notes

- Tasks marked `*` are optional property-based tests — skip for faster MVP delivery
- Property tests use **jqwik** with minimum 100 iterations per test
- All merchant-owned data is scoped by `merchant_id` in the service layer
- Guest checkout requires no user account — only a `tracking_token`
- DCC is the single mechanism for delivery confirmation — no bypass without admin override + audit log
