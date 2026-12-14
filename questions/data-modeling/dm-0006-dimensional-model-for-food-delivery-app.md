---
id: dm-0006
title: Design a dimensional model for a food delivery app
topic: data-modeling/dimensional-modeling
level: [3-5y, 5-8y]
difficulty: hard
roles: [data-engineer, analytics-engineer, lakehouse-platform-engineer]
rounds: [data-modeling, system-design]
platforms: [generic-sql, delta-lake, power-bi]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# Design a dimensional model for a food delivery app

## Question

Design the analytics data model for a food delivery app. It has customers, restaurants, menu items, delivery riders and orders. The business wants to track order volume and revenue, delivery times, restaurant performance and rider productivity by city, zone and time of day. Draw the model and explain your choices.

## 30-second answer

I start from the business processes, not the tables: placing and fulfilling an order, the items on each order, and rider shifts. That gives me three facts: an order fact at one row per order that also tracks its milestones, an order item fact at one row per item, and a daily rider snapshot. They share conformed dimensions: date, time of day, customer, restaurant, menu item, rider, zone and payment method. Restaurant and rider are Type 2 so commission and hub changes keep history. Delivery time is a lag measure on the order fact, and fees and discounts that belong to the whole order stay at order grain or get allocated before they reach the item fact.

## Full answer

### 1. Clarify before drawing

Ask a few questions out loud. Interviewers like this.

- Which questions matter most? (Say: average delivery time by zone and meal slot, revenue by restaurant and cuisine, rider deliveries per hour online.)
- How fresh must it be? Daily, or every few minutes for an ops dashboard?
- Can an order have items from more than one restaurant? (Assume no.)
- Can an order be reassigned to another rider? (Assume yes, and track the final rider on the order.)

### 2. Business processes and grain

| Fact | Type | Grain (one row per...) | Main measures |
|---|---|---|---|
| `fact_order` | Accumulating snapshot | Order | Food value, delivery fee, packaging fee, discount, tip, distance, minutes between milestones, promised minutes |
| `fact_order_item` | Transactional | Menu item on an order | Quantity, item amount, allocated discount |
| `fact_rider_daily` | Periodic snapshot | Rider per day per zone | Online minutes, deliveries completed, distance, earnings |

`fact_order` is an accumulating snapshot because an order moves through fixed stages: placed, accepted by restaurant, food ready, picked up, delivered (or cancelled). The row is inserted when the order is placed and updated by `MERGE` as each event arrives.

### 3. Dimensions

| Dimension | Notes | SCD type |
|---|---|---|
| `dim_date` | Calendar, weekday or weekend, festival flag (Diwali, Pongal), IPL match day | Static |
| `dim_time_of_day` | One row per minute (1,440 rows), with hour and meal slot (breakfast, lunch, snacks, dinner, late night) | Static |
| `dim_customer` | Signup city, membership tier, first order date | Type 1 for contact details, Type 2 for tier if tier-based reports are needed |
| `dim_restaurant` | Name, brand, cuisine, zone, commission rate, cloud kitchen flag | Type 2 (commission and zone changes must not rewrite history) |
| `dim_menu_item` | Dish, category, veg or non-veg, price band | Type 2 if price band changes matter |
| `dim_rider` | Vehicle type (bike, EV, cycle), hub, joining date | Type 2 |
| `dim_zone` | Zone, area, city, state | Type 1 |
| `dim_payment_method` | UPI, card, wallet, cash on delivery | Static |

`order_id` stays on the facts as a degenerate dimension. Date is a role-playing dimension: the same `dim_date` serves order date and delivered date through two keys.

### 4. Model diagram

```mermaid
erDiagram
    DIM_DATE ||--o{ FACT_ORDER : "order date"
    DIM_TIME_OF_DAY ||--o{ FACT_ORDER : "order time"
    DIM_CUSTOMER ||--o{ FACT_ORDER : places
    DIM_RESTAURANT ||--o{ FACT_ORDER : prepares
    DIM_RIDER ||--o{ FACT_ORDER : delivers
    DIM_ZONE ||--o{ FACT_ORDER : "delivered to"
    DIM_PAYMENT_METHOD ||--o{ FACT_ORDER : "paid by"
    DIM_DATE ||--o{ FACT_ORDER_ITEM : "order date"
    DIM_RESTAURANT ||--o{ FACT_ORDER_ITEM : sells
    DIM_MENU_ITEM ||--o{ FACT_ORDER_ITEM : contains
    DIM_CUSTOMER ||--o{ FACT_ORDER_ITEM : buys
    DIM_DATE ||--o{ FACT_RIDER_DAILY : "shift date"
    DIM_RIDER ||--o{ FACT_RIDER_DAILY : works
    DIM_ZONE ||--o{ FACT_RIDER_DAILY : "works in"

    FACT_ORDER {
        string order_id "degenerate dimension"
        int order_date_key FK
        int delivered_date_key FK
        int order_time_key FK
        bigint customer_key FK
        bigint restaurant_key FK
        bigint rider_key FK
        int zone_key FK
        int payment_method_key FK
        string order_status
        timestamp placed_at
        timestamp accepted_at
        timestamp food_ready_at
        timestamp picked_up_at
        timestamp delivered_at
        int placed_to_delivered_min
        int promised_min
        decimal distance_km
        decimal food_value_inr
        decimal delivery_fee_inr
        decimal packaging_fee_inr
        decimal discount_inr
        decimal tip_inr
    }
    FACT_ORDER_ITEM {
        string order_id "degenerate dimension"
        int line_no
        int order_date_key FK
        bigint customer_key FK
        bigint restaurant_key FK
        bigint menu_item_key FK
        int quantity
        decimal item_amount_inr
        decimal allocated_discount_inr
    }
    FACT_RIDER_DAILY {
        int date_key FK
        bigint rider_key FK
        int zone_key FK
        int online_minutes
        int deliveries_completed
        decimal distance_km
        decimal earnings_inr
    }
    DIM_RESTAURANT {
        bigint restaurant_key PK
        string restaurant_id "natural key"
        string cuisine
        decimal commission_pct
        date effective_date
        date end_date
        boolean is_current
    }
    DIM_RIDER {
        bigint rider_key PK
        string rider_id "natural key"
        string vehicle_type
        string hub
        date effective_date
        date end_date
        boolean is_current
    }
    DIM_ZONE {
        int zone_key PK
        string zone_name
        string city
        string state
    }
    DIM_TIME_OF_DAY {
        int time_key PK
        int hour_of_day
        string meal_slot
    }
```

### 5. Sample question: delivery time by zone and meal slot

Tiny sample, Chennai, one day:

| order_id | zone | meal slot | status | placed_to_delivered_min | promised_min |
|---|---|---|---|---|---|
| OD-1 | Velachery | Lunch | DELIVERED | 32 | 35 |
| OD-2 | Velachery | Lunch | DELIVERED | 41 | 35 |
| OD-3 | Sholinganallur | Dinner | DELIVERED | 38 | 40 |
| OD-4 | Sholinganallur | Dinner | DELIVERED | 29 | 30 |
| OD-5 | Sholinganallur | Dinner | CANCELLED | NULL | 30 |

```sql
SELECT z.zone_name,
       t.meal_slot,
       COUNT(*)                                         AS delivered_orders,
       ROUND(AVG(f.placed_to_delivered_min), 1)         AS avg_delivery_min,
       ROUND(100.0 * SUM(CASE WHEN f.placed_to_delivered_min <= f.promised_min THEN 1 ELSE 0 END)
             / COUNT(*), 1)                             AS on_time_pct
FROM fact_order f
JOIN dim_zone z        ON z.zone_key = f.zone_key
JOIN dim_time_of_day t ON t.time_key = f.order_time_key
WHERE f.order_status = 'DELIVERED'
GROUP BY z.zone_name, t.meal_slot
ORDER BY z.zone_name, t.meal_slot;
```

Output (tested in SQLite):

| zone_name | meal_slot | delivered_orders | avg_delivery_min | on_time_pct |
|---|---|---|---|---|
| Sholinganallur | Dinner | 2 | 33.5 | 100.0 |
| Velachery | Lunch | 2 | 36.5 | 50.0 |

Note that the on-time percentage is computed from counts, not stored, because a percentage is non-additive.

### 6. Design decisions worth saying

- **Order-level money stays at order grain.** Delivery fee, packaging fee and tip live on `fact_order`. The discount is also allocated to items in `fact_order_item` so dish-level revenue is net of discount.
- **Cancelled orders stay in the fact** with a status and a cancellation reason. Dropping them hides restaurant and rider problems.
- **Rider on the order is the final rider.** If reassignment matters, add a separate `fact_rider_assignment` with one row per offer to a rider (offered, accepted, rejected, timed out).
- **Late events.** A "delivered" event can arrive before "picked up" in the stream. Merge on `order_id`, fill each milestone column only from its own event, and never overwrite a filled milestone with NULL. Then the arrival order of events does not matter. Derive the status from the latest milestone that is filled.
- **In a lakehouse,** raw app events land in Bronze, cleaned order and event tables are in Silver, and these facts and dimensions form Gold.

## Follow-ups they ask

- **How do you show live delivery times for the ops team?** Stream order events into Bronze and update `fact_order` every few minutes with `MERGE`. Keep the daily batch model as the source for finance numbers.
- **How do you handle a restaurant changing its commission mid-month?** `dim_restaurant` is Type 2, so orders before the change keep the old version's key and commission.
- **Where does rating go?** A separate `fact_rating` at one row per rating, linked to order, restaurant and rider, because ratings arrive later and not for every order.
- **How do you model surge or rain fees?** Add a fee column on `fact_order` and a small `dim_surge_reason` (rain, peak hour, festival), or a weather flag on a date and zone level table.
- **How would you partition these tables?** Partition or cluster `fact_order` by order date, since most queries filter on a date range.

## Common mistakes

- Starting with a single giant "orders" table that mixes order-level and item-level amounts.
- Storing delivery time only as two timestamps and making every report compute the lag differently.
- Making the rider a Type 1 dimension, so moving a rider to a new hub rewrites history.
- Joining `fact_order` to `fact_order_item` and then summing the delivery fee, which counts it once per item.
- Forgetting the time-of-day dimension. In food delivery, meal slot is one of the most used filters.

## Related questions

- [What is the grain of a fact table, and why declare it first?](dm-0004-declaring-the-grain-of-a-fact-table.md)
- [Fact table types and additive, semi-additive and non-additive measures](dm-0003-fact-table-types-and-measure-additivity.md)
- [Surrogate keys vs natural keys](dm-0005-surrogate-keys-vs-natural-keys.md)
- [Explain SCD Type 1, 2 and 3, and load a Type 2 dimension with MERGE](dm-0001-scd-types-and-scd2-merge.md)
- [Medallion architecture: what goes in Bronze, Silver and Gold?](../warehousing-lakehouse/wl-0002-medallion-architecture-bronze-silver-gold.md)

---

**Darunz** · Darun N · Chennai
