# SEI — SOLARIS ENERGY INFRASTRUCTURE INC
*Energy · Russell 2000*

Append-only research log. Newest entries at the bottom.

## 2026-12-25 — NO_MODEL (conviction: low)

- **Verdict:** no_model · price $71.05
- **Not repriced:** not a repriceable fcff name or no growth supplied

**The case for the price.** At $71.05 and roughly 80.2M Class A and Class B shares, Solaris carries a market capitalisation near $5.7B and an enterprise value near $7.3B against $622.2M of trailing revenue and $219.7M of EBITDA - about 33x. The market is not paying for the trailing numbers; it is paying for contracted gas-turbine power generation being delivered to data-centre customers. The spending is the evidence: $646.8M of capital expenditure in the latest year against $209.1M of operating cash flow, plus a $483.2M acquisition of gas turbine generators settled partly in 4,182,772 Class A shares. The stock is up 59.5% over twelve months and 25.9% over twenty-one days. A three-year historical free-cash-flow model cannot see any of what is being bought.

**What changed.** A dense run of 8-Ks through the autumn - 2026-09-08, 09-22 (with both EX-99.1 and EX-99.2), 09-23, 10-01, 10-29 and 11-04 - consistent with contract, capacity and financing announcements during a build-out, and a Q3 10-Q filed 2026-11-06. The 10-Q discloses the Genco acquisition at a total cost of $483.2M, including 4,182,772 Class A shares issued to sellers, with the allocation producing a stepped-up basis in acquired gas turbine generators and a customer-relationship intangible, and no goodwill. Capital expenditure of $646.8M against $209.1M of operating cash flow and $1,715.9M of total debt describes a company mid-construction. I did not attempt to form a view on the contracted megawatt pipeline because no number in this brief or extract would support one.

**Base case.** Not applicable - and this is the honest answer rather than a gap in the work. Solaris is a growth-capital story whose entire value sits in turbines being installed against contracts, and the engine's normalized FCFF is negative only because it charges $646.8M of growth capital expenditure as if it were sustaining. There is no disclosed maintenance-versus-growth split, so there is no defensible base, and at ~33x trailing EBITDA on a corrected enterprise value the answer would be determined entirely by assumptions about future deployments that this model does not reach.

**Devil's advocate.**
- Strongest counter: The brief carries a multiples table offering a value 'at the multiples its own sector actually trades at', and the standing instruction is that 'unmodellable' and 'worthless' are different claims. One could argue a comparables range is better than silence.
- What would prove it: Whether the multiples table's inputs are sound - specifically whether the enterprise value underlying every row is correct.
- Already visible today: Yes, decisively, and it closes the question. Every row of that table divides by an enterprise value built on a market capitalisation of $2,126,029 - two million dollars for a company whose shares are $71.05. The table is arithmetic performed on a number that is wrong by a factor of about 2,700, so it is not a weak signal, it is noise with a decimal point. Beyond that the name also trips the existing multiples refusal conditions: it is flagged `below_min_market_cap` and the cohort rank is absent.
- Left unresolved: The maintenance-versus-growth capital expenditure split, which Solaris does not disclose, and the contracted megawatt pipeline and its pricing, which I did not attempt to reconstruct from press releases.

**Key risks.** $1,715.9M of debt funding a turbine fleet mid-construction against $209.1M of operating cash flow; Counterparty concentration in data-centre power offtake; deferral or default would strand debt-funded capacity; Stepped-up basis in acquired gas turbine generators plus a customer-relationship intangible from the $483.2M Genco deal is impairment exposure; Up-C structure with $317.5M of non-controlling interest; Class B converts one-for-one into Class A; Every figure this engine publishes for SEI is built on a market capitalisation wrong by a factor of ~2,700
**Watch for.** Repair of the share count - until then SEI should be gated out of selection entirely rather than researched; Disclosure of a maintenance-versus-growth capital expenditure split, which is the only thing that would make a DCF possible; Contracted megawatts and commercial-operation dates against the capital deployed; Any further equity issuance under the Up-C structure

**Data quality.** THE LARGEST PROVENANCE FAILURE RECORDED IN THIS PROJECT, AND IT SHOULD BE A SELECTION GATE RATHER THAN AN ANALYST FINDING. `shares` is 29,923 with `shares_source: None`. The 2026-09-30 10-Q cover page states that as of 2026-11-02 there were 69,470,966 shares of Class A common stock and 10,697,246 shares of Class B outstanding - 80,168,212 in total, i.e. the extract is low by a factor of about 2,679 and market capitalisation reads $2,126,029 against roughly $5,696M. The mechanism is visible on the face of the balance sheet, which reports Class A as '69,420 shares and 53,081 shares issued and outstanding' and Class B as '10,735' - figures tagged IN THOUSANDS - so a reader taking those at face value gets 80,155 rather than 80,155,000; the extract's 29,923 matches neither, so with `shares_source` null its provenance is simply unknown. This file has recorded 5.69x on NAVN and a de-SPAC count frozen through billions of issuance; 2,679x is a different order of failure and it defeats every downstream number: enterprise value, the FCFF yield, the multiples table and the cohort percentile. Corrected enterprise value is about $7,330M ($5,696M market capitalisation + $1,715.9M debt + $317.5M non-controlling interest - $399.5M cash). The other three flags are real and independent of the share count: `negative_fcf_year_in_window`, `lumpy_fcff_spread_2.6x_of_mean` and `nonpositive_normalized_fcff` all follow from $646.8M of growth capital expenditure against $209.1M of operating cash flow. Note also `interest_expense` of -$3,307,000 - a parenthesised negative, the same sign defect recorded on CVI and present again here. No fair value is recorded and none should be.

*Horizon: 12 months — re-evaluate no earlier than that unless something on the watch list fires.*

**Sources.**
- https://www.sec.gov/Archives/edgar/data/1697500/000162828026071604/sei-20260930.htm
- https://www.sec.gov/Archives/edgar/data/1697500/000162828026070286/sei-20261104.htm

**Ingestion notes.** no usable final_growth
