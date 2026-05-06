# Test Plan

## Testing Strategy

Three levels of testing, in order of priority:

1. **Unit tests** — fast, isolated, cover business logic in services
2. **Integration tests** — test the full stack (controller → service → DB) using Testcontainers
3. **Property-based tests** — verify correctness properties hold across randomized inputs (jqwik)

End-to-end tests are manual for now, documented as test scenarios below.

---

## Tools

| Tool | Purpose |
|------|---------|
| JUnit 5 | Test runner |
| jqwik | Property-based testing |
| Testcontainers | Real PostgreSQL + Redis in integration tests |
| WireMock | Mock external APIs (M-Pesa, SMS, etc.) |
| Spring Boot Test | `@SpringBootTest`, `@WebMvcTest`, `@DataJpaTest` |
| AssertJ | Fluent assertions |
| Mockito | Mocking in unit tests |
| Flutter test | Unit + widget tests for mobile apps |
| Angular TestBed | Component and service tests for backoffice |

---

## Backend Unit Tests

Focus on service-layer business logic. Mock repositories and external clients.

### MerchantService
- `registerMerchant` creates merchant with PENDING_APPROVAL status
- `approveMerchant` transitions status to APPROVED and publishes event
- `rejectMerchant` transitions status to REJECTED with reason
- `getMerchantsByCity` returns only APPROVED merchants in the given city

### OrderService
- `createOrder` with registered client sets `user_id`, no guest fields
- `createOrder` as guest sets `tracking_token`, `guest_phone`, `guest_email`, `user_id = null`
- `cancelOrder` only allowed in CREATED or PAYMENT_PROCESSING status
- `cancelOrder` in PREPARING or later throws business rule exception
- Invalid status transition throws exception

### DeliveryService (DCC)
- `generateDCC` creates a 4-digit code with correct expiry
- `validateDCC` returns success when code matches and is not expired
- `validateDCC` increments attempt count on failure
- `validateDCC` returns LOCKED when attempt count exceeds max
- `validateDCC` returns EXPIRED when past expiry time
- `resendDCC` sends notification and resets expiry

### PaymentService
- `processPayment` with same idempotency key returns existing payment (idempotent)
- `processPayment` failure updates status to FAILED
- `processRefund` only allowed on CONFIRMED payments

---

## Backend Integration Tests

Use `@SpringBootTest` + Testcontainers (PostgreSQL, Redis). WireMock for external APIs.

### Merchant Registration Flow
1. POST `/v1/merchants/register` → status 201, merchant in DB with PENDING_APPROVAL
2. Admin approves → merchant status APPROVED
3. GET `/public/merchants?city=Maputo` → approved merchant appears in results
4. Rejected merchant does NOT appear in public results

### Guest Checkout Flow
1. POST `/public/orders/guest` → status 201, order in DB, `tracking_token` set
2. DCC generated and stored in `delivery_confirmation_codes`
3. Notification sent (WireMock verifies SMS call)
4. GET `/public/orders/track?token={token}` → returns correct order status
5. Invalid token → 404

### DCC Validation Flow
1. POST `/v1/deliveries/{id}/complete` with correct DCC → 200, order DELIVERED
2. POST with wrong DCC → 422, attempt count incremented
3. POST with wrong DCC 3 times → 423 LOCKED
4. POST after expiry → 422 EXPIRED

### Payment Flow
1. POST order → payment initiated with M-Pesa (WireMock)
2. M-Pesa callback → payment CONFIRMED, order moves to PAYMENT_CONFIRMED
3. Same idempotency key → same payment returned, no duplicate charge

### Role-Based Access
1. Courier JWT → GET `/v1/merchants/register` → 403
2. Merchant JWT → POST `/v1/deliveries/{id}/complete` → 403
3. Guest (no token) → GET `/v1/orders/{id}` → 401

---

## Property-Based Tests (jqwik)

Minimum 100 iterations per test. See `design.md` for property definitions.

### P1: Merchant Data Isolation
```java
@Property(tries = 100)
void merchantDataIsolation(@ForAll UUID merchantId1, @ForAll UUID merchantId2) {
    // Given two different merchants
    // When querying orders/products for merchantId1
    // Then no results belong to merchantId2
}
```

### P2: Guest Order Tracking
```java
@Property(tries = 100)
void guestTrackingTokenUniqueness(@ForAll("guestOrders") GuestOrder order) {
    // Given a guest order with a tracking token
    // When fetching by that token
    // Then exactly that order is returned
}
```

### P3: DCC Security
```java
@Property(tries = 200)
void dccRejectedWhenInvalid(@ForAll("dccScenarios") DCCScenario scenario) {
    // Given a DCC scenario (wrong code / expired / locked)
    // When validating
    // Then the result is always REJECTED
}
```

### P4: Order Status Transitions
```java
@Property(tries = 100)
void invalidTransitionsRejected(@ForAll("invalidTransitions") StatusTransition t) {
    // Given an invalid status transition
    // When attempting the transition
    // Then an exception is thrown
}
```

### P5: Payment Idempotency
```java
@Property(tries = 50)
void paymentIdempotency(@ForAll("paymentRequests") PaymentRequest req) {
    // Given a payment request with idempotency key
    // When submitted twice
    // Then only one payment record exists and both calls return the same result
}
```

### P6: Catalog Availability
```java
@Property(tries = 100)
void unavailableProductCannotBeOrdered(@ForAll("unavailableProducts") Product p) {
    // Given a product with available=false
    // When attempting to add to an order
    // Then the order creation fails with a business rule error
}
```

### P7: Role-Based Access
```java
@Property(tries = 100)
void rolePermissionsEnforced(@ForAll("forbiddenRoleEndpointPairs") RoleEndpointPair pair) {
    // Given a user with role X attempting endpoint Y (which they're not allowed)
    // When the request is made
    // Then 403 is returned
}
```

### P8: DCC Lockout
```java
@Property(tries = 50)
void dccLockedAfterMaxAttempts(@ForAll("orderIds") UUID orderId) {
    // Given max attempts exceeded
    // When any further attempt is made
    // Then LOCKED is returned regardless of code correctness
}
```

---

## Flutter Mobile App Tests

### Unit Tests (BLoC)
- `OrderBloc`: emits correct states for order creation, cancellation, tracking
- `DeliveryBloc`: emits correct states for DCC entry (success, wrong code, locked)
- `AuthBloc`: handles login, logout, guest mode transitions

### Widget Tests
- Guest checkout form: validates required fields, shows errors
- DCC entry screen: shows attempt count, disables input when locked
- Order tracking screen: displays correct status and courier location

---

## Angular Backoffice Tests

### Service Tests
- `OrderService.getOrders()` calls correct endpoint with merchant context
- `CatalogService.createProduct()` sends correct payload
- `AuthService` stores/clears JWT correctly

### Component Tests
- Order list renders correct status badges
- Product form validates price > 0 and name required
- Dashboard shows correct metric values from mock data

---

## Manual E2E Test Scenarios

### Scenario 1: Full Guest Order to Delivery
1. Open app as guest, browse merchants in Maputo
2. Select a restaurant, add 2 items to cart
3. Enter delivery address and phone number, place order
4. Receive SMS with DCC
5. Courier app: accept assignment, navigate to address, enter DCC
6. Verify order status is DELIVERED in tracking screen

### Scenario 2: DCC Security
1. Place guest order, receive DCC
2. Courier enters wrong DCC 3 times
3. Verify courier app shows "locked" message
4. Admin overrides via backoffice with reason
5. Verify order is marked DELIVERED and audit log entry exists

### Scenario 3: Merchant Catalog Management
1. Login as merchant, go to catalog management
2. Create a new catalog, add a category, add 3 products
3. Mark one product as unavailable
4. Open client app, browse that merchant
5. Verify unavailable product is not shown / cannot be ordered

### Scenario 4: Payment Failure and Retry
1. Place order, initiate M-Pesa payment
2. Simulate payment failure (WireMock returns error)
3. Verify order stays in PAYMENT_PROCESSING, error shown to user
4. Retry payment successfully
5. Verify order moves to PAYMENT_CONFIRMED

---

## Test Coverage Targets

| Layer | Target |
|-------|--------|
| Service unit tests | 80% line coverage |
| Integration tests | All happy paths + key error paths |
| Property tests | All 8 correctness properties |
| Flutter unit tests | BLoC logic 70%+ |
| Angular service tests | 70%+ |
