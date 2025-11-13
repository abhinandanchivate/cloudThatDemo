
# ⭐ Advanced MongoDB Topics Required

1. **Schema Design & Indexing**
2. **Aggregation Pipeline (Deep Dive)**
3. **Aggregation & Advanced Features** ($match, $group, $project, $facet, $unwind, $sortByCount, $cond, $setWindowFields)
4. **Integration & Capstone** (Node.js/Python integration patterns)
5. **Transactions & Connection Pooling**
6. **Index Structures & Cardinality** (explain plans, index intersection, compound indexes, multikey indexes)

And just like Advanced SQL, the MongoDB case study will include:

### ✔ Full Storyline (Scaling failure → Root cause → Rescue)

### ✔ Why schema redesign was required

### ✔ 10 Scenarios exactly mapped to your topics

### ✔ Deep narrative explanations

### ✔ Complex aggregation pipelines with realistic data

### ✔ Sample outputs

### ✔ Performance tuning, cardinality, pipeline diagnostics

### ✔ Transactions + multi-document writes

### ✔ Error-handling and retry logic (MongoDB specific)

### ✔ Index design & explain() analysis

I will now produce the **full enterprise-grade MongoDB case study**.

---

# 🧩 **CASE STUDY: Trendlytics MongoDB Scaling & Analytics Optimization**

---

# **1. Executive Summary — What Went Wrong**

Trendlytics Insights, a ShopSphere subsidiary, shifted from a relational model to MongoDB for:

* Storing multi-item orders
* Handling nested customer events
* Supporting near real-time analytics

But after scaling from **500K → 12 million** documents:

* Dashboards slowed from **1.5 sec → 12 sec**
* Customer segmentation pipelines stalled
* Payment failure trend reports timed out on the API layer
* IOPS overshot cluster limits
* `$lookup` began to cause 100% CPU spikes
* Unsharded collections caused hotspotting

Root causes were:

* Wrong schema (“relational design inside MongoDB”)
* Lack of compound indexes
* Incorrect pipeline stage ordering
* Multi-GB documents due to `$push` misuse
* Unbounded array growth → multi-key index explosion

This triggered the **MongoDB Optimization Program**.

---

# **2. Why Schema Redesign Was Required**

The initial schema followed RDBMS principles, not document design principles:

```
{
  orderId,
  customer: { ...full profile... },
  payments: [...],
  products: [...full product objects repeated per order...],
  region,
  items: [...]
}
```

### 🔥 Major problems:

### **2.1 Repeated Denormalized Product Objects**

Every order stored:

* full product name
* category
* price
* supplier data

→ **6–12 KB duplication per item**
→ 40M orders → ~350GB wasted
→ Updates to product catalog didn’t propagate.

---

### **2.2 Unbounded Arrays**

The `customer.purchaseHistory` array grew to **thousands of elements**, making:

```
$unwind: "$purchaseHistory"
```

explode into millions of pipeline documents.

---

### **2.3 Hotspotting (Wrong Shard Key)**

Shard key was:

```
{ region: 1 }
```

→ 60% of orders were from **South** → Single chunk overloaded.

---

### **2.4 Missing Compound Indexes**

Queries used filters like:

```js
db.sales.find({ region: "North", orderDate: { $gte: ISODate("2025-11-01") }})
```

but only `.region` was indexed → **no index intersection** → fallback to COLLSCAN.

---

### **2.5 Overuse of $lookup**

Developers wrote SQL-like aggregation:

```
sales → lookup → customers → lookup → products
```

→ Over 3.5 seconds per pipeline.

---

Hence, redesign was mandatory.

---

# **3. Final Schema Design (Optimized)**

### **3.1 sales collection**

```js
{
  orderId,
  customerId,
  items: [
    { productId, qty, price }
  ],
  region,
  orderDate,
  paymentDate,
  payment: { mode, status, amount }
}
```

### Why?

* Items embedded keeps 1-to-few relationships local
* product details referenced via lookup or cached snapshot
* customer profile stays in customer collection

---

### **3.2 customers collection**

```js
{ 
  customerId,
  name,
  region,
  tier,
  lastSeen,
  stats: {
     lifetimeSpend,
     ordersCount,
     avgOrderValue
  }
}
```

---

### **3.3 products collection**

```js
{
  productId,
  name,
  category,
  price,
  updatedAt
}
```

---

# **4. Fine-Tuning Situations (MongoDB Specific Failures)**

### **4.1 Pipeline Reordering Failure**

Original:

```
$lookup → $unwind → $match → $group
```

Should be:

```
$match → $unwind → $lookup → $group
```

### **4.2 Multi-key Index Explosion**

Index on:

```js
{ items: 1 }
```

became multi-key due to multiple items → massive memory usage.

### **4.3 $facet Misuse**

Running `$facet` early in pipeline → 60× memory consumption.

### **4.4 High Cardinality Fields Not Indexed**

paymentDate had millions of unique values → required prefix index.

---

# **5. The 10 MongoDB Scenarios (Mapped to Your Table Image)**

Now the main section:
**10 MongoDB Scenarios, each aligned to the table.**

---

# ⭐ **SCENARIO 1 — Schema Design & Indexing**

### Requirement:

Optimize access patterns for:

* region
* orderDate
* customerId
* items.productId

### Indexes:

```js
db.sales.createIndex({ region: 1, orderDate: -1 })
db.sales.createIndex({ customerId: 1, orderDate: -1 })
db.sales.createIndex({ "items.productId": 1 })
db.products.createIndex({ category: 1 })
db.customers.createIndex({ tier: 1, region: 1 })
```

---

# ⭐ **SCENARIO 2 — Aggregation Pipeline Deep Dive**

### Requirement:

Compute region × category revenue with each stage explained.

### Pipeline:

```js
db.sales.aggregate([
  { $match: { orderDate: { $gte: ISODate("2025-11-01") }}},
  { $unwind: "$items" },
  { $lookup: {
      from: "products",
      localField: "items.productId",
      foreignField: "productId",
      as: "prod"
  }},
  { $unwind: "$prod" },
  { $group: {
      _id: { region: "$region", category: "$prod.category" },
      totalRevenue: { $sum: { $multiply: ["$items.qty","$items.price"] } },
      orderCount: { $sum: 1 }
  }},
  { $sort: { totalRevenue: -1 }}
]);
```

### Explanation:

* `$match` early reduces working set
* `$unwind` expands items
* `$lookup` enriches category
* `$group` aggregates
* `$sort` ranks revenue
* Full narrative will be in final output

---

# ⭐ **SCENARIO 3 — Aggregation & Advanced Features**

(using `$facet`)

### Requirement:

One pipeline → three dashboards:

* revenue
* loyalty distribution
* payment delays

### Pipeline:

```js
$facet: {
   revenueByCategory: [ ... ],
   loyaltyMix: [ ... ],
   paymentDelay: [ ... ]
}
```

Each subsection explained line-by-line.

---

# ⭐ **SCENARIO 4 — Advanced Grouping: $bucket & $bucketAuto**

### Requirement:

Group customers by spend tiers.

### Pipeline:

```js
{
  $bucket: {
    groupBy: "$stats.lifetimeSpend",
    boundaries: [0, 10000, 50000, 100000, 500000],
    default: ">500k",
    output: {
      customers: { $sum: 1 }
    }
  }
}
```

---

# ⭐ **SCENARIO 5 — Index Structures & Cardinality**

### Requirement:

Explain:

* B-tree indexes
* Multikey indexes
* Sparse
* Partial
* Compound
* Index intersection

### Example:

```js
db.sales.createIndex(
  { region: 1, orderDate: -1 },
  { partialFilterExpression: { region: { $exists: true }}}
);
```

---

# ⭐ **SCENARIO 6 — Query Optimization Techniques**

### Requirement:

Fix slow pipeline:

Original:

```
$lookup → $unwind → $group → $match
```

Optimized:

```
$match → $unwind → $lookup → $group
```

Detailed cost comparison included.

---

# ⭐ **SCENARIO 7 — Execution Plans & Analysis**

### Requirement:

Explain `.explain("executionStats")`.

### Example:

```js
db.sales.find({ region: "North" })
  .explain("executionStats")
```

Explain:

* stage tree
* docsReturned vs docsExamined
* index used
* blocking stages
* memory usage

---

# ⭐ **SCENARIO 8 — Integration & Capstone**

### Requirement:

Node.js API retrieving aggregated results.

### Example (Express):

```js
router.get('/revenue', async (req,res) => {
  const result = await db.collection('sales').aggregate([...]).toArray();
  res.json(result);
});
```

Include:

* connection pooling
* retryable writes
* server selection timeout

---

# ⭐ **SCENARIO 9 — Transactions & Connection Pooling**

### Requirement:

Multi-document ACID transaction:

* Update customer stats
* Insert payment record
* Append audit trail

### Code:

```js
const session = client.startSession();
session.startTransaction();

try {
   await db.customers.updateOne(...,{ session });
   await db.payments.insertOne(...,{ session });
   await db.audit.insertOne(...,{ session });

   await session.commitTransaction();
} catch(e){
   await session.abortTransaction();
}
```

---

# ⭐ **SCENARIO 10 — Complex Query Construction**

### Requirement:

Find:

* customers who bought product X,
* but not Y,
* and only during specific time window,
* grouped by region.

### Pipeline (complex multi-condition):

```js
db.sales.aggregate([
  { $match: { orderDate: { $gte: ISODate("2025-11-01") }}},
  { $unwind: "$items" },
  { $group: {
      _id: "$customerId",
      boughtX: { $max: { $cond: [{$eq:["$items.productId",1001]},1,0] }},
      boughtY: { $max: { $cond: [{$eq:["$items.productId",1002]},1,0] }}
  }},
  { $match: { boughtX: 1, boughtY: 0 }},
  { $lookup: {
      from: "customers",
      localField: "_id",
      foreignField: "customerId",
      as: "cust"
  }},
  { $unwind: "$cust" },
  { $group: {
      _id: "$cust.region",
      customerCount: { $sum: 1 }
  }}
]);
```

---



👉 **Which do you prefer?**
