# Requirements: Multi-Merchant Delivery Marketplace

## Introduction

A delivery marketplace for Mozambique where merchants (restaurants, grocery stores, pharmacies, convenience stores, electronics, florists, beverages, fuel station convenience) can sell products through mobile apps and a web backoffice. Customers can order with or without an account, and couriers handle deliveries confirmed via a secure code.

## Glossary

| Term | Meaning |
|------|---------|
| Merchant | A business selling on the platform |
| Client | End customer placing orders (registered or guest) |
| Courier | Delivery person fulfilling orders |
| Vertical | Business category (restaurant, grocery, pharmacy, etc.) |
| Guest Checkout | Ordering without an account using address + contact details |
| DCC | Delivery Confirmation Code — a short OTP/PIN the client receives and the courier must enter to complete delivery |

---

## Requirements

### 1. Merchant Management

**As a merchant, I want to register my business and manage my store so customers can find and order from me.**

1. The platform shall support merchant registration with business details and vertical selection.
2. New merchants require approval before becoming publicly visible.
3. Merchants can manage their own catalogs, categories, and products (CRUD).
4. Product listings include name, description, images, price, availability, and optional modifiers (e.g., size, add-ons).
5. Out-of-stock or unavailable products shall be hidden from ordering.
6. Catalog changes shall reflect on web/mobile within a short refresh window (near real-time).

### 2. Customer Browsing and Guest Checkout

**As a customer, I want to browse merchants and place orders without needing an account.**

1. Any visitor (guest or registered) can browse merchants filtered by city and vertical.
2. Any visitor can view catalogs, categories, and product details.
3. A guest can place an order by providing a delivery address and contact info (phone/email).
4. On order confirmation, the platform generates a DCC and sends it to the client via SMS, push, email, or WhatsApp.
5. A guest receives a tracking link with a verification token to follow their order — no account required.
6. After ordering, a guest can optionally convert to a registered account without losing order history.

### 3. Registered User Accounts

**As a user, I want to register as a merchant, courier, or client with appropriate access.**

1. The platform supports three registration flows: Merchant, Courier, and Client.
2. Couriers provide identity, vehicle, availability, and city information; they require approval.
3. Clients register with basic account details.
4. All registered users authenticate via OAuth2/OIDC with JWT tokens.
5. Role-based access control (RBAC) ensures merchants cannot access courier tools and vice versa.

### 4. Order Lifecycle

**As a customer, I want to place an order and track it from creation to delivery.**

1. Orders are created with a unique ID and initial status.
2. Both registered clients and guests can place orders.
3. Order status changes trigger notifications to the relevant parties.
4. When an order is ready, it is dispatched to an available courier.
5. Delivery is completed only when the courier enters the correct DCC.

### 5. Delivery Confirmation Code (DCC)

**As a client, I want a code to confirm delivery so the courier can only complete it when I actually receive the package.**

1. A DCC is generated when an order is confirmed — unique per order, 4-digit PIN.
2. The courier app requires the DCC to mark an order as delivered.
3. A correct DCC marks the order as delivered and logs the event.
4. An incorrect DCC is rejected; retry limits and lockout rules apply.
5. DCC security rules:
   - Time-based expiration
   - Maximum attempts per courier/order
   - Client resend option
   - Admin override with full audit log

### 6. Payment Processing

**As a customer, I want to pay using local methods in my preferred currency.**

1. Supported payment methods: M-Pesa, Multibanco/MB Way, and international cards.
2. Supported currencies: MZN and USD with real-time exchange rates.
3. Payment failures return clear error messages with retry options.
4. Refunds are processed to the original payment method per business rules.
5. Sensitive payment data is encrypted and PCI DSS compliant.

### 7. Real-Time Tracking and Notifications

**As a customer, I want real-time updates on my order and delivery.**

1. Order status changes trigger push notifications and SMS to the customer.
2. Active deliveries provide real-time courier location and estimated arrival time.
3. Delivery completion triggers a confirmation notification with receipt.

### 8. Dispatch and Delivery Management

**As a courier, I want to receive and manage delivery assignments efficiently.**

1. Orders ready for delivery are assigned to available couriers based on location and city.
2. Route optimization considers distance and delivery windows.
3. Delivery issues support reassignment or cancellation with vertical-specific rules.
4. The courier app supports proof-of-delivery (DCC entry, optional photo/signature).

### 9. Analytics and Reporting

**As a merchant, I want analytics on my store's performance.**

1. Merchants see dashboards with key metrics (orders, revenue, top products).
2. Historical data analysis with customizable time periods.
3. Data export in PDF, Excel, and CSV formats.
4. Analytics are scoped to the merchant's own data only.

### 10. Compliance and Security

**As a platform operator, I want the platform to be secure and compliant.**

1. Personal data handling complies with GDPR (consent, data portability).
2. Pharmacy orders enforce prescription validation and age verification.
3. All data is encrypted at rest and in transit.
4. Critical operations are logged with immutable audit trails.
5. Suspicious activity triggers fraud prevention measures.

### 11. Performance and Reliability

**As a user, I want the platform to be fast and available.**

1. 99.9% uptime with automated failover.
2. Core API responses within 300ms for 95% of requests.
3. Auto-scaling under increased load.
4. Circuit breakers and graceful degradation for external service failures.

### 12. Mobile Apps (Client and Courier)

**As a mobile user, I want intuitive apps for browsing, ordering, and delivering.**

1. Client app: browse merchants, place orders, track deliveries, manage account.
2. Courier app: view assignments, navigate routes, complete deliveries with DCC.
3. Both apps support push notifications and real-time status updates.
4. Secure authentication with biometric support where available.
5. Essential data is cached for offline use and synced on reconnect.

### 13. Merchant Web Backoffice

**As a merchant, I want a web interface to manage my store operations.**

1. Catalog, category, and product management with image upload.
2. Order queue with status management and real-time updates.
3. Analytics dashboard with drill-down and export.
4. Role-based access for merchant staff with audit logging.

### 14. API and Integrations

**As a developer, I want well-documented APIs to integrate with the platform.**

1. RESTful APIs with versioning and comprehensive documentation.
2. OAuth2/OIDC authentication with scope-based access.
3. Rate limiting on all endpoints, stricter on guest checkout and DCC validation.
4. Clear error responses with troubleshooting guidance.
5. Backward-compatible API versioning with deprecation notices.
6. Public APIs (no auth): browse merchants, catalogs, products, guest checkout.
7. Authenticated APIs: merchant management, courier operations, client orders.
