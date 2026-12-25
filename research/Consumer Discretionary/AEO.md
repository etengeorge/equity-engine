# AEO — AMERICAN EAGLE OUTFITTERS
*Consumer Discretionary · Russell 2000*

Append-only research log. Newest entries at the bottom.

## 2026-09-14 — NO_EDGE (conviction: medium)

- **Verdict:** no_edge · price $15.02 · fair value $12.40 · gap -17.5%
- **Growth:** market implies -3.7%, analyst says +0.0% (delta +3.7%)
- **FCFF base overridden** by the analyst to $200.0M

**Scenarios.** Fair value at each growth case, across the discount rate.

| case | growth | 9.3% | 10.3% | 11.3% | 12.3% | 13.3% |
|---|---|---|---|---|---|---|
| bear | -7.0% | $11.56 | $10.29 | $9.30 | $8.50 | $7.83 |
| base | +0.0% | $15.62 | $13.81 | $12.40 | $11.25 | $10.31 |
| bull | +8.0% | $21.74 | $19.11 | $17.05 | $15.38 | $14.02 |

At the point WACC of 11.3%: bear -38.1%, base -17.5%, bull +13.5%
Across the whole grid the gap ranges -47.9% to +44.7% — that spread is the honest precision of this model, not the point estimate.

**The case for the price.** At $15.02 the market is paying ~$2.4B of enterprise value for a retailer that just posted RECORD quarterly revenue of $1.38 billion, up 8%, with total comparable sales up 6% and Aerie plus OFFLINE growing 25% including 19% comparable growth. Full-year operating income is guided to $540-550M. On the reported numbers that is roughly 4x EV/EBITDA with a 3% dividend yield, and the Aerie franchise alone — growing 25% with its own margin rate improving — is arguably worth more than the whole enterprise value. The bull case is that the market is applying a dying-mall-retailer multiple to a portfolio where the growth brand is now a majority of the incremental dollar.

**What changed.** Q2 2026 (quarter ended 2026-08-01, reported 2026-09-09) and the stock fell ~13-16%. The reason is in the company's own release. AEO received $196 MILLION of IEEPA tariff refunds including interest during the quarter. The net benefit to gross profit was $179M — 1300 basis points of the 980bp of gross margin expansion — and the net benefit to OPERATING PROFIT was $161M, or 1170bp of operating margin. Operating profit was $211M against $103M last year. And critically: 'The company has received substantially all of the tariff refunds for which it submitted refund claims.' Interest expense rose to $47M because AEO had SOLD certain tariff refund claims to a third-party buyer in the prior fiscal year, of which $45M is that agreement. American Eagle brand comparable sales were MINUS 1%.

**Base case.** Strip the refund and the quarter inverts. Ex-refund operating profit is $211M - $161M = $50M against $103M a year earlier, DOWN 51%. Gross margin expanded 980bp of which 1300bp was the refund, so ex-refund gross margin FELL about 320bp — consistent with the company's own statement that merchandise margins deleveraged 330 basis points. Full-year guidance of $540-550M is explicitly 'inclusive of net tariff refund benefit', so the underlying number is roughly $380-390M. The cash statement says the same thing louder: H1 operating cash flow was $116.3M against capital expenditure of $127.6M, so FREE CASH FLOW WAS NEGATIVE $11.3M for the half — and that is WITH $196M of refunds collected inside it. I therefore override the base to $200M, roughly the ex-refund normalised level and close to the FY2025 actual of $195.4M, and set growth to zero: one brand compounding 25% against a larger brand at -1% comps, with a mechanical $161M headwind in fiscal 2027 that has no offset because the refunds are done.

**Devil's advocate.**
- Strongest counter: That I am punishing AEO for an accounting windfall while ignoring a genuinely improving business. Total comparable sales were +6% — that is not a company in decline. Aerie at +19% comps and 25% total revenue growth is one of the better franchises in specialty retail. Revenue was a record. And the refund is real cash: $196M actually collected, which funds buybacks and the dividend regardless of how it is labelled.
- What would prove it: Whether ex-refund profitability is growing. That is answerable from the company's own disclosure rather than inference, because AEO quantified the benefit at every line.
- Already visible today: Yes, and it decides the name against the bull. Ex-refund operating profit fell 51%, from $103M to $50M. Ex-refund gross margin fell ~320bp. H1 free cash flow was negative $11.3M with the refund cash already inside it. The +6% comp is being bought with markdowns and 'planned investments in advertising' — SG&A rose 19% against revenue up 8%. A retailer growing comps 6% while operating profit ex-windfall halves is not improving, it is buying traffic.
- Left unresolved: Where the ex-refund base really sits. The refund cash and the $35M of associated incentive compensation accrual straddle the income statement and the cash statement in ways I could not fully separate, and AEO also sold refund claims to a third party in the PRIOR year, so some of the economics were recognised before this window. My $200M base could be $170M or $230M, which moves the implied requirement by several points.

**Key risks.** Fiscal 2027 laps $161M of operating profit with no offset — a dated, mechanical headwind the model cannot see; American Eagle, still the larger brand, is at -1% comparable sales while SG&A grows 19%; H1 free cash flow negative $11.3M despite collecting $196M of refunds; capex guided $250-260M
**Watch for.** Q3 gross margin against the guided 'flat YoY' — the first quarter with no refund in it; American Eagle brand comparable sales turning positive; Fiscal 2027 operating income guidance, which must absorb the $161M

**Data quality.** The extract is A QUARTER STALE (cached to the 2026-05-02 balance sheet) and misses the entire tariff event; I worked from the 2026-09-10 10-Q and the 2026-09-09 release instead. This is the IEEPA screening check firing for the third consecutive session after SIG/JILL/BBW on 2026-09-10 and LOVE on 2026-09-11, and it is the largest instance recorded so far — $196M received, $161M of net operating income benefit, against a company with a $2.5B market capitalisation. As in every prior case the company discloses the ex-refund figure itself. `possible_trough_cycle_base_newest_fcf_0.48x_oldest` — the flag's advisory text is backwards again: the FCF series [$195.4M, $254.3M, $406.3M] is a monotonic DECLINE, not a cyclical trough, so treating the base as understated is wrong in the same way it was on AMR. `operating_leases_60%_of_EV` — not added to EV, because FCFF is computed after cash rent and capitalising one side without the other double-counts; recorded as an operating-leverage risk instead. One new observation worth carrying: AEO SOLD tariff refund claims to a third-party buyer, which pulls the cash forward and books $45M of INTEREST EXPENSE against it — so the refund flatters operating profit while degrading the interest line, and a reader looking only at operating income sees none of the cost.

*Horizon: 24 months — re-evaluate no earlier than that unless something on the watch list fires.*

**Sources.**
- https://www.sec.gov/Archives/edgar/data/919012/000119312526387856/aeo-20260801.htm
- https://www.sec.gov/Archives/edgar/data/919012/000119312526386510/aeo-20260909.htm

## 2026-12-25 — NO_EDGE (conviction: medium)

- **Verdict:** no_edge · price $19.06 · fair value $18.54 · gap -2.7%
- **Growth:** market implies +3.7%, analyst says +3.0% (delta -0.7%)

**Scenarios.** Fair value at each growth case, across the discount rate.

| case | growth | 10.0% | 11.0% | 12.0% | 13.0% | 14.0% |
|---|---|---|---|---|---|---|
| bear | -3.0% | $17.97 | $16.07 | $14.54 | $13.30 | $12.26 |
| base | +3.0% | $23.14 | $20.58 | $18.54 | $16.88 | $15.49 |
| bull | +8.0% | $28.39 | $25.16 | $22.59 | $20.49 | $18.75 |

At the point WACC of 12.0%: bear -23.7%, base -2.7%, bull +18.5%
Across the whole grid the gap ranges -35.7% to +48.9% — that spread is the honest precision of this model, not the point estimate.

**The case for the price.** At $19.06 the price requires +3.7% FCFF growth, rising to +7.8% if stock compensation (15% of the base) is expensed. That is roughly what American Eagle is delivering and no more. Q3 2026 revenue rose 5% on 5% comparable sales, but operating income FELL to $95M from $113M, and the growth is entirely Aerie (comps +18%) against the core American Eagle brand at -1%. Gross margin expanded only 30bp to 40.8% - and that includes IEEPA tariff refunds recognised as a reduction of cost of sales, so ex-refund gross margin fell. SG&A rose 70bp to 29.1% of sales. The market is paying for a business whose top line is being carried by one brand while the larger one shrinks, with capex now $260.8M against $222.2M of depreciation and free cash flow down from $406.3M to $195.4M over three years.

**What changed.** The IEEPA refund cycle completed and its full shape is now disclosed. The Supreme Court struck down the IEEPA tariffs on 2026-02-20; AEO had paid ~$192M and, as of 2026-10-31, had received $196.5M of refunds including interest, recognised PRIMARILY AS A REDUCTION OF COST OF SALES. Separately, during fiscal 2025 AEO sold $68.9M of those claims to a third-party buyer for $18.6M of cash, accounted for as debt under ASC 470; $53.1M of accretion expense ran through interest expense in the thirty-nine weeks and $71.6M was paid out to the buyer. So the refund flatters gross margin and operating income while its cost sits in interest expense and financing outflows - the eighth recorded form of this event. Q3 (ended 2026-10-31): revenue $1.43B +5%, comps +5%, Aerie +18%, American Eagle -1%, gross margin 40.8% (+30bp), operating income $95M vs $113M, adjusted $115M against guidance of $110-115M, adjusted EPS $0.53 flat. Guidance explicitly 'includes the impact of IEEPA tariff refunds'. The 2026-12-18 8-K is an independent director appointment (David Kimbell, ex-Ulta) under items 5.02/7.01 - no cash flow, no book value.

**Base case.** Aerie is a genuine growth asset compounding at high-teens comps and is now large enough to carry consolidated revenue, but the American Eagle brand - still the larger half - is comping negative, and the consolidated result is flat operating profit on +5% revenue. Capex has risen to $260.8M from $174.4M while operating cash flow fell to $456.2M from $580.7M, so the three-year free cash flow series is declining (406.3 -> 254.3 -> 195.4) for structural reasons - store investment and supply chain - rather than cyclical ones. I assume Aerie growth and AE stabilisation roughly offset to low-single-digit FCFF growth, with the capex cycle moderating late in the window. +3% is below the naive +8.1% revenue baseline because that baseline is measured across the post-COVID recovery and does not see the margin compression underneath today's comps.

**Devil's advocate.**
- Strongest counter: The flag says the base is a TROUGH (newest free cash flow 0.48x oldest) and invites the reading that value is understated. If $195.4M is a capex-cycle trough rather than the new normal, normalised FCFF is nearer $300M and the +19% gap understates the case: this is a debt-free balance sheet, $703M of total liquidity, 5% comps and a brand growing 18%.
- What would prove it: Capex guidance for fiscal 2027 against the $222M depreciation line, and whether operating cash flow recovers toward $550M once the investment cycle rolls off.
- Already visible today: No, and this file's standing rule is never to read the trough flag's recommendation. The evidence available points the other way: operating income FELL year over year in Q3 on +5% revenue, so the pressure is in margin, not just capex. And the flag is comparing against a fiscal 2024 that the IEEPA entry in this file shows to have been a very different cost environment. I also cannot treat the current year's cash flow as a guide because it carries $196.5M of refunds in cost of sales against $53.1M of accretion in interest expense.
- Left unresolved: How much of Q3's 30bp gross margin expansion is refund and how much is merchandise margin - the 10-Q quantifies the refund in aggregate for thirty-nine weeks but I could not isolate the quarter. On the prior pass's figures, ex-refund operating profit halved in Q2, which suggests the quarterly distortion is large.

**Key risks.** American Eagle brand comps -1% while all growth comes from Aerie; consolidated operating income fell on +5% revenue; Current-year gross margin and operating cash flow are inflated by $196.5M of IEEPA refunds in cost of sales, with $53.1M of the cost buried in interest expense; The struck-down IEEPA duties are being replaced by Section 122/301/232 actions described in the 10-Q - the refund is one-off, the tariff exposure is not; Capex of $260.8M against $222.2M of depreciation while operating cash flow fell 21% over three years; Operating leases are 49% of enterprise value and are kept as opex; capitalising them would materially raise the required growth
**Watch for.** Fiscal 2027 capex guidance relative to the $222M depreciation line; American Eagle brand comparable sales turning positive; The first clean quarter with no IEEPA refund in cost of sales - the real gross margin; Any new tariff action under Section 232/301 landing in product cost

**Data quality.** Inputs are sound enough to publish a number, which is why this name carries one while six of today's ten do not. Share count 167,672,967 from the 2026-10-31 10-Q cover; `total_debt` of $66.5M reconciles once the ASC 470 Participation Agreement liability - substantially repaid in the thirty-nine weeks - is understood; beta 1.289 at R-squared 0.168 is above the ~0.15 threshold at which this file treats the failed-beta bias as live. The FCFF window (fiscal years ending Jan-26/Jan-25/Jan-24) PREDATES the refunds, so the base is NOT refund-contaminated - I checked this specifically because the prior IEEPA entries would predict otherwise; the contamination is in the CURRENT year and will enter the window next year. I therefore supplied no base override. TWO FLAGS LEFT OPEN: `possible_trough_cycle_base` (newest free cash flow 0.48x oldest) - I argue above that this is margin, not cycle, and per standing rule I do not act on the flag's own recommendation; and operating leases at 49% of EV kept as opex, which is internally consistent with the FCFF construction but understates EV against a capitalised treatment. Stock compensation is 15.2% of the base and the ex-SBC implied growth is +7.8% against +3.7% - I am underwriting the expensed view, which is the more demanding one and reinforces no_edge.

*Horizon: 24 months — re-evaluate no earlier than that unless something on the watch list fires.*

**Sources.**
- https://www.sec.gov/Archives/edgar/data/919012/000119312526488505/aeo-20261031.htm
- https://www.sec.gov/Archives/edgar/data/919012/000119312526485200/aeo-20261202.htm
- https://www.sec.gov/Archives/edgar/data/919012/000119312526503273/aeo-20261214.htm
