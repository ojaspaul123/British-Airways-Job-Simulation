# 01 — Lounge Eligibility & Capacity Demand Modelling

> **Note:** The original British Airways summer schedule dataset and completed Excel workbook are excluded from this repository to respect Forage simulation terms.

---

## Objective

Estimate departing passenger lounge eligibility across **Tier 1**, **Tier 2**, and **Tier 3** lounges to support future capacity planning at London Heathrow (Terminal 3).

---

## Grouping Logic & Lookup Table

Flights are grouped by **haul** and **destination region** so that eligibility rates can be applied consistently to any future schedule, including new routes:

| Group | Tier 1 | Tier 2 | Tier 3 |
|---|---:|---:|---:|
| **Short-haul: Europe** | 0.3% | 4.4% | 16.8% |
| **Long-haul: North America** | 0.2% | 2.8% | 10.6% |
| **Long-haul: Middle East** | 0.2% | 2.8% | 10.5% |
| **Long-haul: Asia** | 0.2% | 2.7% | 10.3% |
| **Long-haul: other or new region** | 0.2% | 2.8% | 10.5% |

*Each percentage represents the share of all departing seats eligible for that lounge tier.*

---

## Worked Application & Validation

- **Sample Week (8–14 September 2025, 361 flights):**
  - **Tier 1:** ~206 eligible passengers
  - **Tier 2:** ~2,956 eligible passengers
  - **Tier 3:** ~11,243 eligible passengers
  - **Peak demand windows:** Mornings and evenings show the highest concentration of departures and lounge load.
- **Out-of-Sample Check (September–October flights):**
  - **Tier 2 & Tier 3** forecasts landed within **2%** of actual counts for Short-haul, North America, and Asia.
  - **Middle East** forecasts ran **9–12% high**.
  - **Tier 1** forecasts varied by up to **14%** (short-haul came in low due to smaller absolute passenger counts).

---

## Key Assumptions & Limitations

1. **Long-Haul Tier 3 Discrepancy:** Business class accounts for ~16% of long-haul seats (which qualify for lounge access), yet the source file reflects only ~10.5% Tier 3 eligibility. A **20% high-case scenario** was added for capacity planning, raising the sample week's Tier 3 estimate from ~11,243 to **~15,687**.
2. **Terminal 3 Assumption:** The schedule dataset does not include a terminal column, so Heathrow departures in the sample were treated as a Terminal 3 planning proxy.
3. **Static Seat-Share Ratios:** Percentages do not capture seasonal shifts in cabin mix, loyalty tier promotions, or connecting vs. originating passenger ratios.
