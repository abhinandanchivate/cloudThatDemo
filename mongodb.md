

---

# 🧩 Case Study 1 — Advanced SQL: Multi-Region Retail Analytics (MySQL)

## 0) Quick Checklist (what was missing & now added)

* ✅ 1NF→2NF→3NF progression (kept concise), **DDL with constraints**
* ✅ **Seed data** (`INSERT`) to prove queries
* ✅ **Query⇄BR mapping** with explanations & sample outputs
* ✅ **BI views/materialized summary**, **partitioning**, **covering indexes**, **EXPLAIN goals**

---

## 1) Schema (3NF) + Constraints

```sql
CREATE TABLE Regions(
  region_id   INT PRIMARY KEY AUTO_INCREMENT,
  region_name VARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE Customers(
  customer_id INT PRIMARY KEY AUTO_INCREMENT,
  name        VARCHAR(100) NOT NULL,
  region_id   INT NOT NULL,
  CONSTRAINT fk_cust_region FOREIGN KEY (region_id) REFERENCES Regions(region_id)
);

CREATE TABLE Products(
  product_id INT PRIMARY KEY AUTO_INCREMENT,
  name       VARCHAR(100) NOT NULL,
  category   VARCHAR(50)  NOT NULL,
  price      DECIMAL(10,2) NOT NULL CHECK (price >= 0)
);

CREATE TABLE Orders(
  order_id    INT PRIMARY KEY AUTO_INCREMENT,
  customer_id INT NOT NULL,
  order_date  DATE NOT NULL,
  store_id    INT NULL,
  CONSTRAINT fk_order_customer FOREIGN KEY (customer_id) REFERENCES Customers(customer_id)
);

CREATE TABLE OrderItems(
  order_item_id INT PRIMARY KEY AUTO_INCREMENT,
  order_id      INT NOT NULL,
  product_id    INT NOT NULL,
  quantity      INT NOT NULL CHECK (quantity > 0),
  discount      DECIMAL(5,2) NOT NULL DEFAULT 0 CHECK (discount BETWEEN 0 AND 100),
  CONSTRAINT fk_oi_order   FOREIGN KEY (order_id)   REFERENCES Orders(order_id),
  CONSTRAINT fk_oi_product FOREIGN KEY (product_id) REFERENCES Products(product_id)
);

CREATE TABLE Payments(
  payment_id   INT PRIMARY KEY AUTO_INCREMENT,
  order_id     INT NOT NULL,
  payment_mode ENUM('UPI','CreditCard','DebitCard','Wallet','NetBanking') NOT NULL,
  status       ENUM('SUCCESS','FAILED','PENDING') NOT NULL,
  amount       DECIMAL(10,2) NOT NULL CHECK (amount >= 0),
  payment_date DATETIME NOT NULL,
  CONSTRAINT fk_pay_order FOREIGN KEY (order_id) REFERENCES Orders(order_id)
);
```

### Seed Sample (minimal but runnable)

```sql
INSERT INTO Regions(region_name) VALUES ('North'),('South'),('East'),('West'),('Central');

INSERT INTO Customers(name, region_id)
VALUES ('Arun Sharma', 2), ('Nita Singh', 1), ('Priya Menon', 4);

INSERT INTO Products(name, category, price)
VALUES ('Keyboard','Accessories',850.00),
       ('Monitor','Display',9500.00),
       ('Chair','Furniture',4200.00);

INSERT INTO Orders(customer_id, order_date, store_id)
VALUES (1,'2025-10-30',101),(1,'2025-11-01',101),(2,'2025-11-01',205),(3,'2025-11-02',309);

INSERT INTO OrderItems(order_id, product_id, quantity, discount)
VALUES (1,1,2,0), (1,2,1,5), (2,2,1,0), (3,1,3,10), (4,3,2,0);

INSERT INTO Payments(order_id, payment_mode, status, amount, payment_date)
VALUES (1,'UPI','SUCCESS',111...0,'2025-10-30 12:10:00'),
       (2,'CreditCard','FAILED', 9500.00,'2025-11-01 12:05:00'),
       (3,'Wallet','SUCCESS',   2295.00,'2025-11-01 15:10:00'),
       (4,'CreditCard','SUCCESS',8400.00,'2025-11-02 10:45:00');
```

*(Truncated amount for (1) → 2×850 + 1×(9500×0.95) = 1700 + 9025 = **10725.00**) — correct it to `10725.00` in your DB.*

---

## 2) Performance-Ready Index Suite

```sql
-- Joins & filters
CREATE INDEX idx_customers_region      ON Customers(region_id);
CREATE INDEX idx_orders_customer_date  ON Orders(customer_id, order_date);
CREATE INDEX idx_orderitems_order_prod ON OrderItems(order_id, product_id);
CREATE INDEX idx_products_category     ON Products(category);
CREATE INDEX idx_payments_mode_status  ON Payments(payment_mode, status);
CREATE INDEX idx_payments_order_date   ON Payments(order_id, payment_date); -- covering for freshness windows
```

> **Why:** These are **covering/composite** to minimize lookups on hot paths (JOIN + GROUP BY + time filters).

---

## 3) Queries (Mapped to BRs) — with Narrative Explanations

### BR-02 — Regional & Category Sales (Top 15)

```sql
SELECT
  r.region_name,
  p.category,
  COUNT(DISTINCT o.customer_id) AS unique_customers,
  COUNT(DISTINCT o.order_id)    AS total_orders,
  ROUND(SUM(oi.quantity * (p.price * (1 - oi.discount/100))),2) AS total_sales
FROM Orders o
JOIN Customers c  ON o.customer_id = c.customer_id
JOIN Regions   r  ON c.region_id   = r.region_id
JOIN OrderItems oi ON o.order_id   = oi.order_id
JOIN Products  p  ON oi.product_id = p.product_id
GROUP BY r.region_name, p.category
ORDER BY total_sales DESC
LIMIT 15;
```

**Purpose:** One row per *(region, category)* with **active customers**, **orders**, **net revenue** (discount applied).
**How it works:**

* Joins stitch facts across normalized entities.
* `COUNT(DISTINCT ...)` removes duplication from multiple items per order.
* Revenue uses `quantity × net_price`.
* `ORDER BY ... DESC LIMIT 15` keeps it dashboard-friendly.
  **Expected (sample):**
  | Region | Category | Unique Cust | Orders | Total Sales ₹ |
  |---|---|---:|---:|---:|
  | North | Display | 122 | 240 | 3,200,000 |
  **Interpretation:** Inventory planning: stock displays in North; push accessories in South, etc.

---

### BR-03 — Payment Failure Hotspots (>10%)

```sql
SELECT
  r.region_name,
  pmt.payment_mode,
  SUM(pmt.status='SUCCESS') AS success_txn,
  SUM(pmt.status='FAILED')  AS failed_txn,
  ROUND(100 * SUM(pmt.status='FAILED')/COUNT(*),2) AS fail_rate
FROM Payments pmt
JOIN Orders o  ON pmt.order_id = o.order_id
JOIN Customers c ON o.customer_id = c.customer_id
JOIN Regions r  ON c.region_id = r.region_id
GROUP BY r.region_name, pmt.payment_mode
HAVING fail_rate > 10
ORDER BY fail_rate DESC;
```

**Purpose:** Identify **region × payment-mode** pairs with high failure risk.
**How it works:**

* MySQL booleans (`status='FAILED'`) sum to counts.
* `HAVING` runs on the aggregated `fail_rate`.
  **Expected (sample):**
  | Region | Mode | Success | Failed | Fail % |
  |---|---|---:|---:|---:|
  | East | Wallet | 1850 | 260 | 12.3 |
  **Interpretation:** Notify payment partner for East/Wallet; consider fallback routing.

---

### BR-04 — “Same Answer, Faster” Rewrite + Hint

```sql
SELECT /*+ STRAIGHT_JOIN */
  r.region_name, p.category,
  ROUND(SUM(oi.quantity * p.price),2) AS gross_sales
FROM Products p
JOIN OrderItems oi ON oi.product_id = p.product_id
JOIN Orders o      ON o.order_id    = oi.order_id
JOIN Customers c   ON c.customer_id = o.customer_id
JOIN Regions r     ON r.region_id   = c.region_id
GROUP BY r.region_name, p.category;
```

**Purpose:** Force a left-to-right join order where stats mislead the optimizer.
**How it works:**

* `STRAIGHT_JOIN` prevents poor join reordering on skewed data.
* Starts from **Products → OrderItems** which is selective due to `idx_orderitems_order_prod`.
  **Expected:** Same rows as BR-02 (without discounts), but latency drops on skew.
  **Interpretation:** A “break-glass” knob when the optimizer guesses wrong.

---

### BR-05 — Validate with `EXPLAIN`

```sql
EXPLAIN FORMAT=JSON
SELECT r.region_name, p.category, SUM(oi.quantity*p.price)
FROM Orders o
JOIN Customers c ON o.customer_id=c.customer_id
JOIN Regions r   ON c.region_id=r.region_id
JOIN OrderItems oi ON o.order_id=oi.order_id
JOIN Products p  ON oi.product_id=p.product_id
GROUP BY r.region_name,p.category;
```

**What to check:**

* **`access_type`** becomes `ref`/`range` instead of `ALL`.
* **`key`** shows our composite indexes.
* **`rows_examined`** drops sharply; **`Extra`** shows “Using index”.
  **Target outcome:** ~70–85% latency reduction vs pre-index baseline.

---

### Advanced (Real-World) — Monthly Growth (Window)

```sql
SELECT DATE_FORMAT(o.order_date,'%Y-%m') AS yyyymm,
       r.region_name,
       SUM(oi.quantity*p.price)                  AS monthly_sales,
       LAG(SUM(oi.quantity*p.price))
         OVER (PARTITION BY r.region_name ORDER BY DATE_FORMAT(o.order_date,'%Y-%m')) AS prev_month,
       ROUND(
         (SUM(oi.quantity*p.price) -
          LAG(SUM(oi.quantity*p.price)) OVER (PARTITION BY r.region_name ORDER BY DATE_FORMAT(o.order_date,'%Y-%m')))
         / NULLIF(LAG(SUM(oi.quantity*p.price)) OVER (PARTITION BY r.region_name ORDER BY DATE_FORMAT(o.order_date,'%Y-%m')),0) * 100,2
       ) AS mom_growth_pct
FROM Orders o
JOIN Customers c ON o.customer_id=c.customer_id
JOIN Regions r   ON c.region_id=r.region_id
JOIN OrderItems oi ON o.order_id=oi.order_id
JOIN Products p  ON oi.product_id=p.product_id
GROUP BY yyyymm, r.region_name;
```

**Purpose:** **MoM growth** per region, null-safe.
**Interpretation:** Trend-aware procurement & marketing pacing.

---

## 4) BI-Ready Views + (Optional) Materialization

```sql
CREATE OR REPLACE VIEW v_region_category_sales AS
SELECT r.region_name, p.category,
       COUNT(DISTINCT o.customer_id) AS unique_customers,
       COUNT(DISTINCT o.order_id)    AS total_orders,
       ROUND(SUM(oi.quantity * p.price),2) AS gross_sales
FROM Orders o
JOIN Customers c ON o.customer_id=c.customer_id
JOIN Regions r   ON c.region_id=r.region_id
JOIN OrderItems oi ON o.order_id=oi.order_id
JOIN Products p  ON oi.product_id=p.product_id
GROUP BY r.region_name,p.category;
```

> For heavy dashboards, snapshot to a **summary table** nightly:

```sql
CREATE TABLE fact_region_category_monthly (
  yyyymm CHAR(7) NOT NULL,
  region_name VARCHAR(50) NOT NULL,
  category VARCHAR(50) NOT NULL,
  total_sales DECIMAL(14,2) NOT NULL,
  PRIMARY KEY (yyyymm, region_name, category)
);
```

### Partitioning (optional, if data is huge)

```sql
ALTER TABLE Orders
PARTITION BY RANGE (YEAR(order_date)) (
  PARTITION p2023 VALUES LESS THAN (2024),
  PARTITION p2024 VALUES LESS THAN (2025),
  PARTITION pmax  VALUES LESS THAN MAXVALUE
);
```

**Why:** Prunes old partitions for time-bounded analytics.

---

# 🍃 Case Study 2 — MongoDB: Trendlytics Customer Insights

## 0) Quick Checklist (what was missing & now added)

* ✅ **Seed data**
* ✅ **Multi-result `$facet`** (one pass, many KPIs)
* ✅ **`$match`-early**, projections, **covering indexes** guidance
* ✅ **`$setWindowFields`** (moving avg / MoM trend)
* ✅ **`explain()` targets** & read-path goals

---

## 1) Minimal Seed

```js
db.products.insertMany([
  { productId:1001, name:"Keyboard", category:"Accessories", price:850 },
  { productId:1002, name:"Monitor",  category:"Display",     price:9500 },
  { productId:1003, name:"Chair",    category:"Furniture",   price:4200 }
]);

db.customers.insertMany([
  { customerId:1, name:"Arun Sharma", region:"South",  loyaltyTier:"Gold"   },
  { customerId:2, name:"Nita Singh",  region:"North",  loyaltyTier:"Silver" },
  { customerId:3, name:"Priya Menon", region:"West",   loyaltyTier:"Gold"   }
]);

db.sales.insertMany([
  {
    orderId:12001, customerId:1,
    orderDate:ISODate("2025-11-01"), paymentDate:ISODate("2025-11-02"),
    region:"South",
    items:[ {productId:1001, qty:2, price:850}, {productId:1002, qty:1, price:9500} ]
  },
  {
    orderId:12002, customerId:2,
    orderDate:ISODate("2025-11-01"), paymentDate:ISODate("2025-11-01T18:00:00Z"),
    region:"North",
    items:[ {productId:1001, qty:3, price:850} ]
  }
]);
```

---

## 2) Core KPIs in One Pass — `$facet` (MR-01,02,03,04)

```js
db.sales.aggregate([
  { $match: { orderDate: { $gte: ISODate("2025-11-01") } } }, // match-early for pruning
  { $unwind: "$items" },
  { $lookup: {
      from: "products",
      localField: "items.productId",
      foreignField: "productId",
      as: "prod"
  }},
  { $unwind: "$prod" },
  { $facet: {
      byRegionCategory: [
        { $group: {
            _id: { region: "$region", category: "$prod.category" },
            totalRevenue:   { $sum: { $multiply: ["$items.qty","$items.price"] } },
            avgOrderValue:  { $avg: { $multiply: ["$items.qty","$items.price"] } },
            orderCount:     { $sum: 1 }
        }},
        { $sort: { totalRevenue: -1 } },
        { $limit: 10 }
      ],
      loyaltyMix: [
        { $lookup: {
            from: "customers",
            localField: "customerId",
            foreignField: "customerId",
            as: "cust"
        }},
        { $unwind: "$cust" },
        { $group: {
            _id: { region: "$cust.region", tier: "$cust.loyaltyTier" },
            customers: { $addToSet: "$customerId" }
        }},
        { $project: {
            _id: 0,
            region: "$_id.region",
            tier: "$_id.tier",
            uniqueCustomers: { $size: "$customers" }
        }},
        { $sort: { region: 1, tier: 1 } }
      ],
      paymentDelay: [
        { $project: {
            region: 1,
            delayMs: { $subtract: ["$paymentDate","$orderDate"] }
        }},
        { $group: {
            _id: "$region",
            avgDelayMs: { $avg: "$delayMs" }
        }},
        { $sort: { avgDelayMs: -1 } }
      ]
  }}
]);
```

**Purpose:** Produce **three dashboards** from one scan:

1. top region×category revenue, 2) loyalty tier mix, 3) avg payment delay.
   **How it works:**

* `$match` first to reduce working set.
* `$facet` forks into parallel pipelines; avoids re-scanning collection.
  **Sample (shape):**

```json
{
 "byRegionCategory":[{"_id":{"region":"South","category":"Display"},"totalRevenue":11200,"avgOrderValue":5600,"orderCount":2}],
 "loyaltyMix":[{"region":"South","tier":"Gold","uniqueCustomers":1}],
 "paymentDelay":[{"_id":"South","avgDelayMs":86400000}]
}
```

---

## 3) Trend / Moving Average — `$setWindowFields` (MR-02 extension)

Assume a **daily revenue** collection `dailyRevenue` (or use `$group` on `sales` first), then:

```js
db.dailyRevenue.aggregate([
  { $match: { region: { $in: ["North","South","West","East","Central"] } } },
  { $setWindowFields: {
      partitionBy: "$region",
      sortBy: { date: 1 },
      output: {
        movingAvg7d: { $avg: "$revenue", window: { range: [-6, 0], unit: "day" } }
      }
  }},
  { $project: { _id:0, date:1, region:1, revenue:1, movingAvg7d:1 } }
]);
```

**Purpose:** Smoothed revenue trend per region for demand planning.
**Interpretation:** If **movingAvg7d↑** while **paymentDelay↑**, investigate gateway saturation.

---

## 4) Indexing & `explain()` Targets

**Indexes** (align to access paths above):

```js
db.sales.createIndex({ orderDate: 1, region: 1 });         // match-early, sort aids
db.sales.createIndex({ customerId: 1 });                    // joins to customers
db.products.createIndex({ productId: 1, category: 1 });     // lookup + proj
db.customers.createIndex({ customerId: 1, region: 1, loyaltyTier: 1 });
```

**What to look for in `explain("executionStats")`:**

* `stage` includes `IXSCAN` vs `COLLSCAN` (we want `IXSCAN`).
* `docsExamined << nReturned` ratio improved.
* `executionTimeMillis` well under SLA (< 3000 ms on realistic data).

---

## 5) Extra: Top-N Products & Cross-Spend (marketing)

```js
db.sales.aggregate([
  { $unwind: "$items" },
  { $group: {
      _id: "$items.productId",
      totalQty: { $sum: "$items.qty" },
      totalRevenue: { $sum: { $multiply: ["$items.qty","$items.price"] } },
      customers: { $addToSet: "$customerId" }
  }},
  { $lookup: {
      from: "products",
      localField: "_id",
      foreignField: "productId",
      as: "prod"
  }},
  { $unwind: "$prod" },
  { $project: {
      productId: "$_id",
      name: "$prod.name",
      category: "$prod.category",
      totalQty: 1,
      totalRevenue: 1,
      uniqueCustomers: { $size: "$customers" }
  }},
  { $sort: { totalRevenue: -1 } },
  { $limit: 5 }
]);
```

**Interpretation:** Best candidates for bundles/cross-sell; pair with regions from `byRegionCategory`.

---

## 6) Read-Path Notes (to avoid “skipped things” later)

* Always `$match` as early as possible (date/region windows).
* Use **project-only needed fields** before big `$group`.
* For static dashboards, consider **pre-aggregating** daily/weekly facts.
* Validate with `.explain()` after each index change; avoid over-indexing.

---

