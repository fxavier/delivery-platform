# Database Design

**Database**: PostgreSQL 15+ with PostGIS extension  
**Migrations**: Flyway  
**Naming**: snake_case, plural table names

---

## Schema

### users
```sql
CREATE TABLE users (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email       VARCHAR(255) UNIQUE NOT NULL,
    phone       VARCHAR(20),
    name        VARCHAR(255) NOT NULL,
    role        VARCHAR(20) NOT NULL CHECK (role IN ('ADMIN','MERCHANT','COURIER','CLIENT')),
    password_hash VARCHAR(255),          -- null for OAuth-only users
    status      VARCHAR(20) NOT NULL DEFAULT 'ACTIVE',
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

### merchants
```sql
CREATE TABLE merchants (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    business_name   VARCHAR(255) NOT NULL,
    display_name    VARCHAR(255),
    vertical        VARCHAR(50) NOT NULL,
    city            VARCHAR(100) NOT NULL,
    description     TEXT,
    logo_url        VARCHAR(500),
    contact_phone   VARCHAR(20),
    contact_email   VARCHAR(255),
    status          VARCHAR(30) NOT NULL DEFAULT 'PENDING_APPROVAL'
                    CHECK (status IN ('PENDING_APPROVAL','APPROVED','REJECTED','SUSPENDED')),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_merchants_city_vertical ON merchants(city, vertical);
CREATE INDEX idx_merchants_status ON merchants(status);
```

### couriers
```sql
CREATE TABLE couriers (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id     UUID NOT NULL REFERENCES users(id),
    city        VARCHAR(100) NOT NULL,
    vehicle_type VARCHAR(50),
    status      VARCHAR(20) NOT NULL DEFAULT 'PENDING_APPROVAL'
                CHECK (status IN ('PENDING_APPROVAL','APPROVED','SUSPENDED','OFFLINE','ONLINE')),
    current_lat DECIMAL(9,6),
    current_lng DECIMAL(9,6),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

### catalogs
```sql
CREATE TABLE catalogs (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    merchant_id UUID NOT NULL REFERENCES merchants(id),
    name        VARCHAR(255) NOT NULL,
    description TEXT,
    status      VARCHAR(20) NOT NULL DEFAULT 'ACTIVE',
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_catalogs_merchant ON catalogs(merchant_id);
```

### categories
```sql
CREATE TABLE categories (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    catalog_id  UUID NOT NULL REFERENCES catalogs(id),
    merchant_id UUID NOT NULL REFERENCES merchants(id),
    name        VARCHAR(255) NOT NULL,
    sort_order  INT NOT NULL DEFAULT 0,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_categories_catalog ON categories(catalog_id);
```

### products
```sql
CREATE TABLE products (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    category_id UUID NOT NULL REFERENCES categories(id),
    merchant_id UUID NOT NULL REFERENCES merchants(id),
    name        VARCHAR(255) NOT NULL,
    description TEXT,
    price       DECIMAL(10,2) NOT NULL,
    currency    VARCHAR(3) NOT NULL DEFAULT 'MZN',
    image_url   VARCHAR(500),
    available   BOOLEAN NOT NULL DEFAULT TRUE,
    stock_count INT,                          -- null = unlimited
    modifiers   JSONB,                        -- [{"name":"Size","options":["S","M","L"]}]
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_products_category ON products(category_id);
CREATE INDEX idx_products_merchant ON products(merchant_id);
CREATE INDEX idx_products_available ON products(merchant_id, available);
```

### orders
```sql
CREATE TABLE orders (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    merchant_id     UUID NOT NULL REFERENCES merchants(id),
    user_id         UUID REFERENCES users(id),     -- null for guest orders
    -- Guest fields (populated when user_id is null)
    guest_name      VARCHAR(255),
    guest_phone     VARCHAR(20),
    guest_email     VARCHAR(255),
    tracking_token  UUID UNIQUE,                   -- for guest tracking
    -- Order data
    status          VARCHAR(30) NOT NULL DEFAULT 'CREATED',
    delivery_street VARCHAR(500) NOT NULL,
    delivery_city   VARCHAR(100) NOT NULL,
    delivery_lat    DECIMAL(9,6),
    delivery_lng    DECIMAL(9,6),
    total_amount    DECIMAL(10,2) NOT NULL,
    currency        VARCHAR(3) NOT NULL DEFAULT 'MZN',
    notes           TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    CONSTRAINT chk_order_customer CHECK (
        user_id IS NOT NULL OR (guest_phone IS NOT NULL AND tracking_token IS NOT NULL)
    )
);

CREATE INDEX idx_orders_merchant ON orders(merchant_id);
CREATE INDEX idx_orders_user ON orders(user_id);
CREATE INDEX idx_orders_tracking ON orders(tracking_token);
CREATE INDEX idx_orders_status ON orders(merchant_id, status);
```

### order_items
```sql
CREATE TABLE order_items (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id    UUID NOT NULL REFERENCES orders(id),
    product_id  UUID NOT NULL REFERENCES products(id),
    product_name VARCHAR(255) NOT NULL,   -- snapshot at order time
    unit_price  DECIMAL(10,2) NOT NULL,   -- snapshot at order time
    quantity    INT NOT NULL CHECK (quantity > 0),
    modifiers   JSONB,
    subtotal    DECIMAL(10,2) NOT NULL
);

CREATE INDEX idx_order_items_order ON order_items(order_id);
```

### deliveries
```sql
CREATE TABLE deliveries (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id        UUID NOT NULL UNIQUE REFERENCES orders(id),
    courier_id      UUID REFERENCES couriers(id),
    status          VARCHAR(30) NOT NULL DEFAULT 'PENDING_ASSIGNMENT',
    assigned_at     TIMESTAMPTZ,
    picked_up_at    TIMESTAMPTZ,
    delivered_at    TIMESTAMPTZ,
    estimated_arrival TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_deliveries_courier ON deliveries(courier_id);
CREATE INDEX idx_deliveries_status ON deliveries(status);
```

### delivery_confirmation_codes
```sql
CREATE TABLE delivery_confirmation_codes (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id        UUID NOT NULL UNIQUE REFERENCES orders(id),
    code            VARCHAR(4) NOT NULL,
    status          VARCHAR(20) NOT NULL DEFAULT 'ACTIVE'
                    CHECK (status IN ('ACTIVE','USED','EXPIRED','LOCKED')),
    attempt_count   INT NOT NULL DEFAULT 0,
    max_attempts    INT NOT NULL DEFAULT 3,
    expires_at      TIMESTAMPTZ NOT NULL,
    used_at         TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

### dcc_attempts
```sql
CREATE TABLE dcc_attempts (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id    UUID NOT NULL REFERENCES orders(id),
    courier_id  UUID NOT NULL REFERENCES couriers(id),
    entered_code VARCHAR(4) NOT NULL,
    success     BOOLEAN NOT NULL,
    attempted_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_dcc_attempts_order ON dcc_attempts(order_id);
```

### payments
```sql
CREATE TABLE payments (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id            UUID NOT NULL REFERENCES orders(id),
    method              VARCHAR(20) NOT NULL CHECK (method IN ('MPESA','MULTIBANCO','CARD')),
    amount              DECIMAL(10,2) NOT NULL,
    currency            VARCHAR(3) NOT NULL,
    exchange_rate       DECIMAL(10,6),
    status              VARCHAR(20) NOT NULL DEFAULT 'PENDING'
                        CHECK (status IN ('PENDING','PROCESSING','CONFIRMED','FAILED','REFUNDED')),
    idempotency_key     VARCHAR(255) UNIQUE,
    gateway_tx_id       VARCHAR(255),
    gateway_response    JSONB,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_payments_order ON payments(order_id);
```

### audit_logs
```sql
CREATE TABLE audit_logs (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    entity_type VARCHAR(50) NOT NULL,   -- 'ORDER', 'DCC', 'MERCHANT', etc.
    entity_id   UUID NOT NULL,
    action      VARCHAR(100) NOT NULL,
    actor_id    UUID,                   -- user who performed the action
    actor_role  VARCHAR(20),
    details     JSONB,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_audit_entity ON audit_logs(entity_type, entity_id);
CREATE INDEX idx_audit_created ON audit_logs(created_at);
```

### service_areas (PostGIS)
```sql
CREATE TABLE service_areas (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    city        VARCHAR(100) NOT NULL UNIQUE,
    boundary    GEOMETRY(POLYGON, 4326) NOT NULL,
    active      BOOLEAN NOT NULL DEFAULT TRUE
);

CREATE INDEX idx_service_areas_boundary ON service_areas USING GIST(boundary);
```

### exchange_rates
```sql
CREATE TABLE exchange_rates (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    from_currency   VARCHAR(3) NOT NULL,
    to_currency     VARCHAR(3) NOT NULL,
    rate            DECIMAL(10,6) NOT NULL,
    fetched_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (from_currency, to_currency)
);
```

---

## Key Design Decisions

- **No row-level security**: Merchant data isolation is enforced in the service layer by always filtering on `merchant_id`. Simpler to reason about and debug.
- **Product price snapshot**: `order_items` stores `unit_price` and `product_name` at order time so price changes don't affect historical orders.
- **Guest orders**: Stored in the same `orders` table with `user_id = NULL` and a `tracking_token`. No separate guest table.
- **DCC attempts log**: Separate `dcc_attempts` table for full audit trail without modifying the main DCC record.
- **JSONB for modifiers**: Product modifiers and gateway responses use JSONB — flexible without schema migrations for every variation.
- **Idempotency key on payments**: Prevents duplicate charges on retries.

---

## Indexes Summary

| Table | Index | Purpose |
|-------|-------|---------|
| merchants | city, vertical | Merchant discovery |
| products | merchant_id, available | Catalog browsing |
| orders | merchant_id, status | Order queue |
| orders | tracking_token | Guest tracking |
| deliveries | courier_id, status | Courier assignments |
| audit_logs | entity_type, entity_id | Audit lookup |
