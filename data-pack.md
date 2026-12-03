# FMCG Brand Intelligence — Data Pack
### India personal care · figures published up to December 2026

This pack does two things: it explains what makes the reference project
(`sankojupradeep/fmcg-brand-intelligence-pipeline`) feel credible, and it gives you the
published numbers your dashboard can stand on. Everything below is a reported figure with a
source; nothing here is invented. The sources are listed at the end with links and dates.

---

## 1. What the reference repo actually does

It does not contain market data. It is a real-time **signal pipeline**: every few hours it
pulls Google Trends search interest, news headlines and share prices for 12 FMCG brands, scores
sentiment, and collapses four signals into one **Brand Health Index** (0–100):

```
Listed brand:   sentiment 30% + search trend 30% + stock movement 30% + share of voice 10%
Private brand:  sentiment 40% + search trend 40% + share of voice 20%
```

Labels: STRONG / HEALTHY / WEAK / AT_RISK, plus anomaly flags when a signal moves more than
two standard deviations.

**What is worth borrowing:** not the AWS stack — the *discipline*. One composite score, weights
written down in public, a reason attached to every flag, and a clear split between what is
measured and what is inferred. Your dashboard already has the visual layer; this is the part
that makes a reviewer trust it.

---

## 2. Market size — India beauty & personal care

| Metric | Figure | Source |
|---|---|---|
| Market size, FY26 | $23 Bn | Redseer; Nykaa FY26 |
| Forecast, FY31 | $42 Bn | Aditya Birla Capital via BusinessLine |
| Growth | ~12% CAGR | Redseer |
| Global rank | 4th largest by 2030–31 | Redseer |
| Online BPC, FY26 | ₹56,000 Cr, +35% YoY | Redseer, May 2026 |
| Online penetration | 25% FY26 → 37–40% FY31 | Redseer, Jul 2026 |
| Active BPC shoppers | 140 Mn FY26 → 200 Mn FY30 | ABC / BusinessLine |
| Share of India's internet users who buy BPC | ~15% | ABC / BusinessLine |

Two things to notice. The category is compounding at roughly 12% a year, and the *mix* is
shifting much faster than the total — online goes from a quarter to nearly two-fifths of it.

---

## 3. Quick commerce is the swing channel

| Metric | Figure | Source |
|---|---|---|
| QC share of online BPC | 18% in FY26 (9% in FY25) | Redseer, May 2026 |
| QC growth | over 120% YoY | Redseer, May 2026 |
| BPC annualised GMV on QC | ~$1 Bn (Jan–Mar 2026) | Redseer Brand Index |
| Monthly BPC shoppers on QC | 30 Mn+ | Redseer Brand Index |
| QC share of total BPC | 5% FY26 → 10–12% FY31 | Redseer, Jul 2026 |
| Rank of BPC on QC platforms | 2nd, after grocery | Redseer, Mar 2026 |
| Quick commerce as share of e-commerce FMCG | 85% in AMJ'26 (76% a year earlier) | NIQ Q2 FY26 |

For repeat-purchase categories — body care, face wash, sun care — quick commerce is where
habits are now formed, not on marketplaces.

---

## 4. What FMCG is actually doing — Q2 FY26 (Apr–Jun 2026)

| Channel / segment | Value growth | Volume growth |
|---|---|---|
| All India, omni-channel | +0.8% | −2.0% |
| Urban | +3.0% | +0.1% |
| Rural | −2.9% | −5.0% |
| HPC (32% of FMCG) | +1.0% | −4.3% |
| Traditional trade | −4.2% | −6.0% |
| Modern trade | +15.5% | +17.5% |
| E-commerce | +57.7% | +34.8% |

Channel mix, all India: **traditional trade 81%, modern trade 12%, e-commerce 7%.**
E-commerce reaches 21% in the top eight metros and 25% in southern metros.
HPC price growth was +5.4% — the category grew on price while people bought less.
GST 2.0 repriced roughly a third of FMCG in this period.

**Why this matters for your model:** you cannot assume category tailwind. Share has to come
from mix, premiumisation and retention.

---

## 5. Brand financial anchors (reported)

| Brand | Revenue | Growth | Profit | Source |
|---|---|---|---|---|
| Himalaya Wellness | ₹5,240 Cr (FY26) | ~+5% | Profitable, strong EBITDA | India Ratings, Oct 2026 |
| HUL — Beauty & Wellbeing | ₹14,990 Cr (FY26) | +6% underlying sales | 28% segment margin | HUL FY26 |
| HUL — Personal Care | ₹9,564 Cr (FY26) | — | — | HUL FY26 |
| Pond's (India) | Not separately disclosed | — | Inside HUL B&W | HUL FY26 |
| Minimalist | ₹690 Cr (FY26) | +36% | ₹26 Cr profit | RoC via Inc42 |
| WOW Skin Science | ₹149 Cr (FY25) | −40% | −₹118 Cr loss | Inc42 Datalabs |
| mCaffeine (Pep Technologies) | ₹238 Cr (FY25) | +23% | −₹18 Cr loss | Audited FY25 |

Himalaya's revenue CAGR over FY22–FY26 is about 8%. Minimalist's growth came on a science-led
D2C model; WOW's decline came despite strong brand recall. **Distribution and unit economics
decided those two outcomes, not brand love** — that is a defensible analytical line for your
project.

---

## 6. Consumer signals

- Gen Z and Gen Alpha move from ~32% of BPC spend (FY24) to ~50% by FY31.
- Only ~15% of India's internet users are active BPC shoppers — the runway is the story.
- Online beauty grows ~2.5× faster than offline (Nykaa FY26 annual report).
- 52% of Indian consumers say they order more online for home delivery than a year ago (NIQ Consumer Outlook 2025).
- E-commerce growth is spreading beyond metros: non-metros are growing ~3× faster than metros online (NIQ Q2 FY26).

---

## 7. What this means for the dashboard

Already built into `index.html`:

- A **Category benchmarks** strip on Market Overview (market size, online growth, quick commerce share, HPC volume) that links into the data page.
- A full **Market Data & Sources** page: market size, channel shift, FMCG reality, brand anchors, consumer signals, and 12 linked sources.
- Panels that were labelled "AI Modelled" now say **Modelled**, and the About page explains the reported-vs-simulated split.

Worth doing next, in order of impact:

1. **Rebase the channel mix.** Your Himalaya e-commerce share is 18%; the all-India FMCG average is 7% and personal care in metros is far higher. State the assumption explicitly ("metro-weighted personal care, not all-India") or add a metro/all-India toggle.
2. **Add a Brand Health Index** *(built — it is now the second page of the dashboard)*, borrowing the pipeline's structure: search interest 30%, review sentiment 25%, digital reach 20%, repeat rate 15%, share of voice 10%, with the weights, each signal score and each contribution visible on screen.
3. **Replace the promo calendar's invented uplift numbers** with a stated method (e.g. "uplift = festival index × category elasticity, calibrated to NIQ seasonal pattern") rather than precise-looking percentages with no basis.
4. **Put the sources in the README**, not only in the dashboard — reviewers read the repo page before they open the site.
5. **Add a "data vintage" line** on every chart: "Model inputs: FY26 reported anchors + simulated brand splits, updated Dec 2026". Freshness is what makes intelligence credible.

---

## 8. Sources

1. Redseer — *India BPC 2030: growth, shifts and opportunities* (Feb 2026) — https://redseer.com/wp-content/uploads/2026/02/India-BPC-2030_Growth-Shifts-and-Opportunities_ExecReport_Redseer-2.pdf
2. Redseer — *Habit or desire: what's driving India's BPC market* (May 2026) — https://redseer.com/articles/habit-or-desire-whats-driving-indias-beauty-personal-care-market
3. Redseer — *The Redseer Brand Index: BPC on quick commerce* (Jul 2026) — https://redseer.com/reports/the-redseer-brand-index
4. Redseer — *Beauty & personal care in quick commerce* (Mar 2026) — https://redseer.com/articles/beauty-personal-care-in-quick-commerce
5. The Hindu BusinessLine (Aditya Birla Capital report) — *BPC to reach $42 Bn by FY31* (30 Aug 2026) — https://www.thehindubusinessline.com/companies/indias-beauty-and-personal-care-market-projected-to-reach-42-billion-by-fy31-fourth-largest-by-2030-report/article71406998.ece
6. NielsenIQ — *India FMCG Quarterly Snapshot Q2 2026 (AMJ'26)* (Aug 2026) — https://nielseniq.com/wp-content/uploads/sites/4/2026/08/NIQ-India-FMCG-Quarterly-Snapshot_Q226-AMJ26.pdf
7. NielsenIQ — *India's Beauty Moment* (May 2026) — https://nielseniq.com/global/en/wp-content/uploads/sites/4/2026/05/Beauty-Council_Master-Deck-20250106-Top-themes.pdf
8. IBEF — *FMCG industry in India* (Jun 2026) — https://www.ibef.org/industry/fmcg
9. Hindustan Unilever — *Beauty & Wellbeing FY25–26 performance* — https://hul-performance-highlights.hul.co.in/performance-highlights-fy-2025-2026/segments/beauty/
10. Hindustan Unilever — *Capital Markets Day 2026* — https://www.hul.co.in/files/india-capital-markets-day-2026.pdf
11. India Ratings — *Himalaya Wellness Company rating rationale* (27 Oct 2026) — https://www.indiaratings.co.in/pressrelease/chy5gp7okccfinsbt41ldm0g/himalayawellnesscompanyformerlyknownasthehimalayadrugcompany
12. Inc42 — *HUL-owned Minimalist turns profitable in FY26* (20 Aug 2026) — https://inc42.com/buzz/hul-owned-minimalist-turns-profitable-in-fy26-revenue-up-36-yoy
13. Inc42 Datalabs — *WOW Skin Science financials (FY25)* — https://inc42.com/company/wow-skin-science/financials
14. Entrackr / Unpopularvoice — *mCaffeine FY25 results* — https://unpopularvoice.com/mcaffeine-fy2025
15. Statista — *Beauty & Personal Care, India* — https://www.statista.com/outlook/cmo/beauty-personal-care/india

Note: estimates from different publishers count different categories, so totals vary
($23 Bn to $27 Bn for the same year). This dashboard uses the Redseer/ABC figure and says so.
