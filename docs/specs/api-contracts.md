# API Contracts

Base URL: `/api`

All authenticated endpoints require `Authorization: Bearer <jwt>`.  
Guest tracking uses `?token=<tracking_token>` query param.

---

## Public Endpoints (No Auth)

### Browse Merchants
```
GET /public/merchants
Query: city, vertical (optional)
Response 200:
[
  {
    "id": "uuid",
    "name": "string",
    "vertical": "RESTAURANT | GROCERY | PHARMACY | ...",
    "city": "string",
    "logoUrl": "string",
    "isOpen": true
  }
]
```

```
GET /public/merchants/{merchantId}
Response 200:
{
  "id": "uuid",
  "name": "string",
  "vertical": "string",
  "city": "string",
  "description": "string",
  "logoUrl": "string",
  "isOpen": true
}
```

### Browse Catalog
```
GET /public/merchants/{merchantId}/catalogs
Response 200: [ { "id": "uuid", "name": "string" } ]

GET /public/catalogs/{catalogId}/categories
Response 200: [ { "id": "uuid", "name": "string" } ]

GET /public/categories/{categoryId}/products
Response 200:
[
  {
    "id": "uuid",
    "name": "string",
    "description": "string",
    "price": 0.00,
    "currency": "MZN | USD",
    "imageUrl": "string",
    "available": true,
    "modifiers": [ { "name": "string", "options": ["string"] } ]
  }
]

GET /public/products/{productId}
Response 200: (same as above, single object)
```

### Guest Checkout
```
POST /public/orders/guest
Body:
{
  "merchantId": "uuid",
  "items": [ { "productId": "uuid", "quantity": 1, "modifiers": {} } ],
  "deliveryAddress": {
    "street": "string",
    "city": "string",
    "coordinates": { "lat": 0.0, "lng": 0.0 }
  },
  "guestName": "string",
  "guestPhone": "string",
  "guestEmail": "string"
}
Response 201:
{
  "orderId": "uuid",
  "trackingToken": "uuid",
  "trackingUrl": "string",
  "status": "CREATED",
  "totalAmount": 0.00,
  "currency": "MZN"
}
```

### Guest Order Tracking
```
GET /public/orders/track?token={trackingToken}
Response 200:
{
  "orderId": "uuid",
  "status": "string",
  "estimatedDelivery": "ISO8601",
  "courierLocation": { "lat": 0.0, "lng": 0.0 },
  "items": [ { "name": "string", "quantity": 1, "price": 0.00 } ]
}
```

```
POST /public/orders/resend-dcc
Body: { "trackingToken": "uuid" }
Response 200: { "message": "DCC resent successfully." }
```

---

## Client Endpoints (Role: CLIENT)

### Orders
```
POST /v1/orders
Body: (same as guest, without guest fields)
Response 201: { "orderId": "uuid", "status": "CREATED", "totalAmount": 0.00 }

GET /v1/orders/{orderId}
Response 200:
{
  "id": "uuid",
  "status": "string",
  "items": [...],
  "totalAmount": 0.00,
  "createdAt": "ISO8601"
}

PUT /v1/orders/{orderId}/cancel
Response 200: { "status": "CANCELLED" }

GET /v1/clients/me/orders
Query: page, size
Response 200: { "content": [...], "totalElements": 0 }
```

---

## Merchant Endpoints (Role: MERCHANT)

### Merchant Profile
```
POST /v1/merchants/register
Body:
{
  "businessName": "string",
  "vertical": "string",
  "city": "string",
  "contactPhone": "string",
  "contactEmail": "string",
  "businessDocumentUrl": "string"
}
Response 201: { "merchantId": "uuid", "status": "PENDING_APPROVAL" }

PUT /v1/merchants/{merchantId}/profile
Body: { "displayName": "string", "description": "string", "logoUrl": "string" }
Response 200: { "merchantId": "uuid" }
```

### Catalog Management
```
POST /v1/catalogs
Body: { "merchantId": "uuid", "name": "string", "description": "string" }
Response 201: { "id": "uuid" }

PUT /v1/catalogs/{catalogId}
DELETE /v1/catalogs/{catalogId}

POST /v1/categories
Body: { "catalogId": "uuid", "name": "string" }
Response 201: { "id": "uuid" }

PUT /v1/categories/{categoryId}
DELETE /v1/categories/{categoryId}

POST /v1/products
Body:
{
  "categoryId": "uuid",
  "name": "string",
  "description": "string",
  "price": 0.00,
  "currency": "MZN",
  "imageUrl": "string",
  "available": true,
  "modifiers": [ { "name": "string", "options": ["string"] } ]
}
Response 201: { "id": "uuid" }

PUT /v1/products/{productId}
PUT /v1/products/{productId}/availability
Body: { "available": true }
DELETE /v1/products/{productId}
```

### Merchant Orders
```
GET /v1/merchants/{merchantId}/orders
Query: status, page, size
Response 200: { "content": [...], "totalElements": 0 }
```

---

## Courier Endpoints (Role: COURIER)

```
GET /v1/couriers/me/assignments
Response 200: [ { "deliveryId": "uuid", "orderId": "uuid", "address": "string", "status": "string" } ]

PUT /v1/deliveries/{deliveryId}/status
Body: { "status": "PICKED_UP | OUT_FOR_DELIVERY | DELIVERY_FAILED" }
Response 200: { "status": "string" }

POST /v1/deliveries/{deliveryId}/complete
Body: { "dcc": "1234", "proofPhotoUrl": "string" }
Response 200: { "status": "DELIVERED" }
Response 422: { "error": "INVALID_DCC", "message": "Incorrect code. 2 attempts remaining." }
Response 423: { "error": "DCC_LOCKED", "message": "Maximum attempts exceeded. Contact support." }

PUT /v1/couriers/me/location
Body: { "lat": 0.0, "lng": 0.0 }
Response 204
```

---

## Admin Endpoints (Role: ADMIN)

```
PUT /v1/admin/merchants/{merchantId}/approve
Body: { "decision": "APPROVED | REJECTED", "reason": "string" }
Response 200: { "status": "string" }

POST /v1/admin/deliveries/{deliveryId}/override-dcc
Body: { "reason": "string" }
Response 200: { "status": "DELIVERED", "auditLogId": "uuid" }

GET /v1/admin/merchants
GET /v1/admin/users
```

---

## Error Response Format

All errors return:
```json
{
  "error": "ERROR_CODE",
  "message": "Human-readable description.",
  "timestamp": "2026-04-28T10:00:00Z"
}
```

| HTTP Status | When |
|-------------|------|
| 400 | Invalid request body or params |
| 401 | Missing or invalid JWT |
| 403 | Insufficient role/permissions |
| 404 | Resource not found |
| 409 | Conflict (e.g., duplicate registration) |
| 422 | Business rule violation (e.g., wrong DCC) |
| 423 | Locked (e.g., DCC max attempts exceeded) |
| 429 | Rate limit exceeded |
| 500 | Unexpected server error |

---

## Rate Limits

| Endpoint group | Limit |
|----------------|-------|
| Public browsing | 100 req/min per IP |
| Guest checkout | 10 req/min per IP |
| DCC validation | 5 req/min per delivery |
| Authenticated | 300 req/min per user |
