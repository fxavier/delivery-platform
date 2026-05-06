# Design: Multi-Merchant Delivery Marketplace

## Overview

A delivery marketplace for Mozambique with three main components:

- **Backend**: Java 21 + Spring Boot + Spring Modulith (modular monolith)
- **Mobile Apps**: Flutter (Android/iOS) — separate apps for clients and couriers
- **Web Backoffice**: Angular 20 + TailwindCSS for merchant management

The backend is a **modular monolith** using Spring Modulith. Each module is a package with clear boundaries — no hexagonal layers, no domain/application/infrastructure splits inside each module. Modules communicate via Spring events or direct service calls.

---

## System Architecture

```
┌─────────────────────────────────────────────────────────┐
│                     Client Layer                        │
│  Flutter Client App │ Flutter Courier App │ Angular Web │
└────────────────────────────┬────────────────────────────┘
                             │ HTTPS / REST
┌────────────────────────────▼────────────────────────────┐
│              Spring Boot Backend (REST API)             │
│                                                         │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌───────────┐  │
│  │Merchants │ │ Catalog  │ │  Orders  │ │ Delivery  │  │
│  │  Module  │ │  Module  │ │  Module  │ │  Module   │  │
│  └──────────┘ └──────────┘ └──────────┘ └───────────┘  │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌───────────┐  │
│  │ Payments │ │  Users   │ │Notifications│ Analytics │  │
│  │  Module  │ │  Module  │ │  Module  │ │  Module   │  │
│  └──────────┘ └──────────┘ └──────────┘ └───────────┘  │
└──────────────────────────────────────────────────────────┘
                             │
        ┌────────────────────┼────────────────────┐
        ▼                    ▼                    ▼
   PostgreSQL             Redis               Firebase
   (+ PostGIS)           (Cache)         (Push Notifications)
```

**External integrations**: M-Pesa, Multibanco, card payment gateways, SMS gateway, WhatsApp API.

---

## Module Breakdown

Each module is a Spring `@Component`-based package. No sub-layering inside modules — just services, repositories, and controllers.

### Merchants Module
Handles merchant registration, approval workflow, and profile management.

**Key classes**:
- `MerchantController` — REST endpoints
- `MerchantService` — business logic
- `MerchantRepository` — JPA repository
- `Merchant` — JPA entity

**Responsibilities**: register, approve/reject, suspend, update profile, list by city/vertical.

---

### Catalog Module
Manages catalogs, categories, and products per merchant.

**Key classes**:
- `CatalogController`, `CategoryController`, `ProductController`
- `CatalogService`, `ProductService`
- `Catalog`, `Category`, `Product` — JPA entities

**Responsibilities**: CRUD for catalogs/categories/products, availability management, product modifiers.

---

### Orders Module
Manages the full order lifecycle for both registered clients and guests.

**Key classes**:
- `OrderController`
- `OrderService`
- `OrderRepository`
- `Order`, `OrderItem` — JPA entities

**Order statuses**:
```
CREATED → PAYMENT_PROCESSING → PAYMENT_CONFIRMED → PREPARING
→ READY_FOR_PICKUP → PICKED_UP → OUT_FOR_DELIVERY → DELIVERED
                                                   → DELIVERY_FAILED
Any state → CANCELLED
```

**Guest orders**: stored with `guest_name`, `guest_phone`, `guest_email`, and a `tracking_token` (UUID). No user account required.

---

### Delivery Module
Handles courier assignment, route management, and DCC (Delivery Confirmation Code) validation.

**Key classes**:
- `DeliveryController`
- `DeliveryService`
- `DeliveryRepository`
- `Delivery`, `DeliveryConfirmationCode` — JPA entities

**DCC rules**:
- 4-digit PIN, generated on order confirmation
- Expires after a configurable time window
- Max 3 attempts per courier; lockout on exceeded attempts
- Client can request resend
- Admin can override with audit log entry

---

### Payments Module
Processes payments via M-Pesa, Multibanco, and cards.

**Key classes**:
- `PaymentController`
- `PaymentService`
- `PaymentGatewayClient` (interface with implementations per provider)
- `Payment` — JPA entity

**Responsibilities**: initiate payment, handle callbacks, process refunds, store transaction records.

---

### Users Module
Manages authentication and user accounts (merchants, couriers, clients).

**Key classes**:
- `UserController`
- `UserService`
- `UserRepository`
- `User` — JPA entity with `role` field (ADMIN, MERCHANT, COURIER, CLIENT)

**Auth**: OAuth2/OIDC with JWT. Guest users get a `tracking_token` only — no user record.

---

### Notifications Module
Sends notifications via push, SMS, email, and WhatsApp.

**Key classes**:
- `NotificationService`
- Provider clients: `SmsClient`, `PushClient`, `WhatsAppClient`, `EmailClient`

Triggered by Spring application events from Orders and Delivery modules.

---

### Analytics Module
Provides merchant-scoped reporting and dashboards.

**Key classes**:
- `AnalyticsController`
- `AnalyticsService`
- Queries run against the main PostgreSQL database using read-optimized views/queries.

---

## Database Design

See [`database-design.md`](database-design.md) for full schema.

**Key tables**: `merchants`, `catalogs`, `categories`, `products`, `orders`, `order_items`, `deliveries`, `delivery_confirmation_codes`, `payments`, `users`

All merchant-owned data includes a `merchant_id` foreign key. No row-level security — access control is enforced in the service layer.

---

## API Design

See [`api-contracts.md`](api-contracts.md) for full endpoint reference.

**Auth model**:
- Public endpoints: no auth (browsing, guest checkout)
- Authenticated endpoints: Bearer JWT token
- Guest tracking: `tracking_token` query param

---

## Angular Web Backoffice

Standard Angular 20 feature-based structure. No NgRx — uses services with RxJS `BehaviorSubject` for local state. TailwindCSS for styling.

```
src/app/
├── core/
│   ├── auth/           # Auth service, guards, interceptors
│   └── api/            # HTTP client wrappers
├── shared/
│   └── components/     # Reusable UI components
└── features/
    ├── dashboard/       # Overview metrics
    ├── catalog/         # Catalog/category/product management
    ├── orders/          # Order queue and detail
    └── settings/        # Merchant profile and config
```

Each feature has: `*.component.ts`, `*.component.html`, `*.component.css`, `*.service.ts`.

---

## Flutter Mobile Apps

Two separate Flutter apps sharing a common API client package.

**Client App** — screens: merchant list, catalog browse, product detail, cart, checkout (guest or logged in), order tracking, DCC display.

**Courier App** — screens: login, assignment list, delivery detail, DCC entry, proof of delivery.

State management: BLoC pattern. Offline caching: `shared_preferences` + `sqflite` for essential data.

---

## Error Handling

All API errors return a consistent JSON shape:

```json
{
  "error": "ORDER_NOT_FOUND",
  "message": "Order with id abc123 was not found.",
  "timestamp": "2026-04-28T10:00:00Z"
}
```

Standard HTTP status codes: 400 (validation), 401 (unauthenticated), 403 (forbidden), 404 (not found), 409 (conflict), 422 (business rule violation), 500 (server error).

---

## Caching

Redis is used for:
- DCC attempt counters and lockout state (TTL-based)
- Merchant catalog data (short TTL, invalidated on update)
- Exchange rates (refreshed periodically)

---

## Correctness Properties

These are the key behavioral properties the system must uphold, validated through property-based tests using **jqwik**.

### P1: Merchant Data Isolation
For any two merchants, data belonging to one merchant is never accessible to the other. All queries scoped by `merchant_id` return only that merchant's data.

### P2: Guest Order Tracking
For any guest order, the tracking token uniquely identifies the order and returns correct status. No other order is accessible via that token.

### P3: DCC Security
For any order, a DCC is only accepted if: it matches the stored code, it has not expired, and the attempt count is within the allowed limit. Any other input is rejected.

### P4: Order Status Transitions
For any order, status transitions follow the defined state machine. No invalid transition is accepted (e.g., DELIVERED → PREPARING).

### P5: Payment Idempotency
For any payment request with the same idempotency key, the system processes it exactly once and returns the same result on retries.

### P6: Catalog Availability Enforcement
For any product marked as unavailable or out of stock, it cannot be added to an order.

### P7: Role-Based Access
For any API request, a user can only access resources permitted by their role. A courier cannot manage catalogs; a merchant cannot complete deliveries.

### P8: DCC Lockout
For any order where the maximum DCC attempts are exceeded, further attempts are rejected until an admin override is applied.
