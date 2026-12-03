# 🎬 OTT Content Investment Analytics (Power BI)

An end-to-end Business Intelligence and decision-support project evaluating 55 movie and series acquisition offers against a ₹100 Crore budget ceiling** (with a **₹95 Crore deployable cap after a 5% contingency reserve).

> Disclaimer: This project uses synthetic training data (`OTT_Investment_Analytics_Project.xlsx`) for analytical demonstration purposes. All titles, user records, and financial figures represent a simulated case study rather than actual market performance.

## 📌 Business Problem & Objectives
An OTT streaming platform is entering a new content acquisition cycle and needs a data-backed framework to decide which proposals to **Shortlist (`BUY - Review`), Negotiate, or Reject (`PASS - Review`).

This dashboard answers five core management questions:
Audience & Economics: How large and active is our user base, and what are our baseline subscription revenues and historical ROI?
2. Historical Content Signals: Which genres, languages, and formats (Movies vs. Series) drive watch hours, completion rates, and repeat viewing?
3. Audience Engagement: Which regions, subscription plans, and devices show the strongest engagement?
4. Candidate Evaluation & Budget Allocation: Which proposals offer the strongest market signals (distributor confidence, talent hype, trailer traction) while staying within the **₹95 Cr deployable budget**?
5. **Marketing Efficiency:** How do historical marketing campaigns compare on blended Customer Acquisition Cost (CAC)?


## 🗂️ Data Model & Architecture
The semantic model is built around a clean star/snowflake schema with single-direction relationships (`1:*` and `1:1`) to prevent ambiguous filter paths:

* Fact Tables:
  * `Viewing_Events`: Granular viewing logs (`ViewDate`, `WatchMinutes`, `CompletionFlag`, `RewatchFlag`).
  * `Subscriptions`: Monthly subscription billing and renewal records (`SubscriptionRevenue_INR`, `RenewedFlag`).
  * `Historical_Performance`: Title-level historical metrics (`Views`, `CompletionRate`, `TotalInvestment_Cr`, `EstimatedRevenue_Cr`, `ROI`, `NewSubscribersAttributed`, `RetainedSubscribers30D`).
* Dimension Tables:
  * `Users`: Pseudonymous user profiles, region, plan, and active status (`IsActive`).
  * `Historical_Titles`: Catalogue metadata (`ContentType`, language, director, lead actor).
  * `Date: Custom DAX calendar table (`2024–2027`) marked as a Date Table.
  * `Historical_Genres` & `Candidate_Genres`: Genre bridge tables (`1:*`).
* **Standalone Evaluation & Context Tables:**
  * `Candidates`: The 55 acquisition proposals (`TotalAsk_Cr`, `LicenseCost_Cr`, `MarketingCost_Cr`, `DistributorConfidence`, `TalentHypeScore`, `TrailerViews7D`, `SocialBuzzIndex`). Kept intentionally disconnected from historical viewing facts.
  * `Marketing_Campaigns`: Campaign-level spend and attributed subscriber acquisition.
  * 

## 🧮 Key DAX Measures Implemented (45 Measures)
The report utilizes a structured library of **45 reusable DAX measures** across six domains:
* **Audience & Engagement:** `Total Users`, `Active Users`, `Active User %`, `Total Views`, `Unique Viewers`, `Total Watch Hours`, `Completion Rate (Events)`, `Repeat Viewing Rate`, `Average Watch Minutes`.
* **Subscription & Retention:** `Subscription Revenue (INR)`, `Subscription Revenue (Cr)`, `Record Renewal Rate`, `Non-Renewal Rate`.
* **Historical Content Economics:** `Historical Investment (Cr)`, `Historical Estimated Revenue (Cr)`, `Historical ROI Proxy`, `Weighted Completion Rate (Historical)`, `30D Retention Proxy`.
* **Candidate Screening & Budget Controls:** `Candidate Investment (Cr)`, `Deployable Budget (Cr)` (`₹95 Cr`), `Budget Remaining vs Deployable (Cr)`, `Budget Utilization vs Deployable`, `Candidate Budget Status`, and dynamic row-level screening via `Candidate Recommendation (Screening)`.
* **Marketing Efficiency:** `Marketing Campaign Spend (Cr)`, `Campaign Attributed Subscribers`, `Marketing CAC (INR)`.

 

## 📊 Dashboard Structure (6 Pages)
1. **Executive Overview:** Headline KPI cards (Users, Watch Hours, Subscription Revenue in ₹ Cr, Historical ROI Proxy), monthly trends, and regional breakdowns.
2. **Audience Analysis:** Slicers by region, age, and subscription plan with active-user ratios and device engagement splits.
3. **Content Performance:** Top-performing historical titles, genre watch-hour vs. completion comparisons, and Movie vs. Series scorecards.
4. **Subscription Analysis:** Monthly subscription revenue trends, plan-level comparisons, and record-level renewal vs. non-renewal tracking.
5. **Candidate Investment:** Proposal comparison table, asking cost vs. confidence/hype scatter analysis, automated screening flags (`BUY - Review`, `NEGOTIATE`, `PASS - Review`), and ₹95 Cr budget utilization tracking.
6. **Marketing Analysis:** Channel and campaign performance comparing spend against attributed subscribers and blended CAC (₹).

 
