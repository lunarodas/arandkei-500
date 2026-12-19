# Arandkei 500 Index (R&K500)

[![Index Type](https://img.shields.io/badge/Index%20Type-Equal%20Weight-blue)](#3-weighting--rebalancing)
[![Universe](https://img.shields.io/badge/Universe-US%20Non--S%26P-green)](#2-eligibility--exclusions)
[![Governance](https://img.shields.io/badge/Governance-Quarterly%20Rebalance-orange)](#3-weighting--rebalancing)

The **Arandkei 500 Index** measures the performance of 500 major operating corporations listed on U.S. stock exchanges (NYSE, NASDAQ, and NYSE American) that operate outside the official S&P index framework. 

Serving as an independent institutional benchmark, the index family tracks the primary economic layer of non-indexed, non-S&P U.S. equity capital traded in U.S. Dollars (USD).
---

## 1. Key Index Highlights

* **Constituent Count:** Fixed targeted component count of **500 equities**.
  *	Arandkei 500 Equal Weight (R&K500EW): Equal-weighted structure (0.20% per component at rebalance).
  *	Arandkei 500 Market Cap (R&K500MC): Capitalization-based weighting governed by proprietary Arandkei sizing rules.
* **Coverage:** NYSE, NASDAQ, and NYSE American (AMEX).
* **Concept:** Non-S&P core equity layer ("National League" / non-indexed operating corporate space).
* **Rebalance Frequency:** Quarterly (March, June, September, and December).

---

## 2. Eligibility & Exclusions

To maintain index purity, transparency, and replicability, components must strictly pass the following criteria:

### Included
* Operating C-Corporations (or global equivalents) with direct primary or dual listings.
* Direct listings on **NYSE**, **NASDAQ**, or **NYSE American (AMEX)**.
* Securities traded and settled in **USD**.

### Excluded
* **Active S&P Index Constituents:** Any company currently included in the S&P 500, S&P 400, or S&P 600 indices.
* **Non-Operating & Special Structures:**
  * American Depositary Receipts (**ADRs**) and depositary certificates.
  * Master Limited Partnerships (**MLPs**) and Limited Partnerships (**L.Ps**).
  * Business Development Companies (**BDCs**).
  * Special Purpose Acquisition Companies (**SPACs**) and shell corporations.
  * Exchange-Traded Funds (**ETFs**), Closed-End Funds (**CEFs**), and pooled investment vehicles.

---

## 3. Weighting & Rebalancing

* Equal Weight: At the close of each quarterly rebalance date, every constituent is reset to an equal weighting of 0.20% (1/500). Between rebalance dates, weights float dynamically with daily prices.
* Market Cap: Constituent weights are determined by market capitalization rules under the proprietary Arandkei index framework and reset on each quarterly rebalance schedule.


### Post-S&P Synchronized Schedule & Promotion Mechanics
The index family functions as the natural tier directly below the S&P ecosystem:
1. **Promotion (S&P Inclusions):** Following mid-month official S&P index rebalance announcements, any Arandkei constituent selected to join an S&P index is flagged for automatic removal due to promotion.
2. **Replacement Selection:** Replacement constituents are selected from the non-S&P eligible universe via the proprietary Arandkei evaluation framework.


---

## 4. Repository Structure

* Index Levels & Performance: Daily date, index level, and percentage change for both variants.
* Current Constituents: Active 500-company lists for each index.
* Historical Constituents: Point-in-time archive (Index Date - Constituent List).
* Press Releases: Official notices of quarterly rebalances, promotions, and ad-hoc index changes.

* [`METHODOLOGY.md`](METHODOLOGY.md) — Official governing rules and index design framework.
* `data/constituents.csv` — Current portfolio list (Tickers, Names, Sector, Base Weight).


---

## 5. Documentation & Releases

Official additions, deletions, and quarterly weight adjustments are announced prior to execution under the [GitHub Releases](../../releases) section of this repository.

---
*Arandkei Índices. Developed and maintained by Arandkei. Licensed under CC BY-NC-ND 4.0. All rights reserved. Arandkei is an independent index provider and is not affiliated with, endorsed by, or sponsored by S&P Dow Jones Indices LLC.*
