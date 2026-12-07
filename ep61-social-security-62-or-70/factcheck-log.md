# Fact-check log — Should I Take Social Security at 62 Before It Runs Out? (ep61, ⚗ experiment)

_Verification pass run 2026-11-26. Rows come from the experiment's claims table (one research agent, 47 rows) and
were re-read at the primary by the main session in the built-in browser where marked **main-checked**. K rows are our
own arithmetic; its inputs are stated where the K rows begin, so anyone can redo it._

- **CONFIRMED** — the source says what the episode says.
- **CORRECTED** — the source says otherwise; the script was changed (listed below).
- **UNRESOLVED** — not established; not used on air.
- **APPROXIMATE** — roughly right; deliberately not cited as a figure on air.

**Verification status:** self-review

⚠ ssa.gov refused the research agent's direct fetches (HTTP 403); it read SSA pages through a third-party text
reader. Every SSA figure that reaches the screen was re-read by the main session on ssa.gov itself (main-checked),
except where marked.

## Claims on air

| id | claim (as said or shown) | figure | source | checked | verdict |
|---|---|---|---|---|---|
| G2 | SSA's own example: $2,000 at full retirement age is $1,400 at 62 and $2,480 at 70; about 77% more at 70 than at 62; the early cut is usually permanent | $2,000 · $1,400 · $2,480 · 77% | https://www.ssa.gov/pubs/EN-05-10147.pdf (via the text reader; the PDF itself not opened by main) — the arithmetic matches A2 and A4 | 2026-11-26 | CONFIRMED |
| A1 | Full retirement age is 67 for anyone born in 1960 or later | 67 | https://www.ssa.gov/benefits/retirement/planner/agereduction.html (main-checked: "1960 and later · 67 · 60 months · 30.00%") | 2026-11-26 | CONFIRMED |
| A2 | Claiming at 62 pays 70% of the full benefit, a 30% cut | 70% · 30% | same page, main-checked | 2026-11-26 | CONFIRMED |
| A3 | Each year past 67 adds 8%, until 70 | 8% | https://www.ssa.gov/oact/quickcalc/early_late.html | 2026-11-26 | CONFIRMED |
| A4 | At 70: 124% of the full benefit (FRA 67) | 124% | arithmetic from A3 (100% + 3 × 8%); SSA history page main-checked: the credit reaches 8% for workers reaching FRA after 2008 | 2026-11-26 | CONFIRMED |
| B1 | 2027 cost-of-living raise: 3.6% | 3.6% | https://www.ssa.gov/news/en/cola/factsheets/2027.html (main-checked) | 2026-11-26 | CONFIRMED |
| B2 | Average retired worker: $2,095 before, $2,170 after the 2027 raise | $2,170 | same fact sheet, main-checked ("All Retired Workers $2,095 $2,170") | 2026-11-26 | CONFIRMED |
| E1 | 2025: 22.3% of men and 23.8% of women starting retirement benefits did so at 62; 7.6% of men and 7.0% of women at 70 or later | 22.3% · 23.8% · 7.6% · 7.0% | SSA Annual Statistical Supplement 2026, Table 6.B5.1 (https://www.ssa.gov/policy/docs/statcomps/supplement/2026/6b.html) — agent-read, not main-checked | 2026-11-26 | CONFIRMED |
| E2 | In 2000 about half claimed at 62 (men 44.8%, women 52.7%) | 44.8% · 52.7% | same table | 2026-11-26 | CONFIRMED |
| C1 | The 2026 Trustees Report, June 9, 2026 | 2026 | https://www.ssa.gov/oact/trsum/ (main-checked: "2026 Annual Report") | 2026-11-26 | CONFIRMED |
| C2 | The retirement (OASI) fund's reserves are projected to run out in the fourth quarter of 2032 | Q4 2032 | https://www.ssa.gov/oact/trsum/ (main-checked, verbatim: "until the fourth quarter of 2032, one quarter earlier than projected last year") | 2026-11-26 | CONFIRMED |
| C3 | Then income covers 78% of scheduled benefits | 78% | same, main-checked ("sufficient to pay 78 percent of total scheduled benefits") | 2026-11-26 | CONFIRMED |
| C4 | Retirement + disability combined: Q3 2034, 83% payable | 2034 · 83% | same, main-checked | 2026-11-26 | CONFIRMED |
| D1 | The Social Security Act does not stipulate what happens to payments when a fund is depleted; options: full benefits late, or on time but reduced | — | CRS R49500, published 11/02/2026, https://www.congress.gov/crs-product/R49500 (main-checked, verbatim) | 2026-11-26 | CONFIRMED |
| D3 | "A depletion cut applies the same share to every check regardless of claiming age" | — | no primary states it as law (CRS R49500; American Academy of Actuaries, Mar. 2026) | 2026-11-26 | CORRECTED — on air only as OUR reading of the 78%, "an assumption, not a rule" (x02.e) |
| D6 | 1983 reached people already retired: the June 1983 raise was delayed to December; from 1984 up to half of benefits taxable above $25,000 single / $32,000 joint | 6 months · half | https://www.ssa.gov/history/1983amend.html (main-checked, verbatim) | 2026-11-26 | CONFIRMED |
| G4 | Life expectancy at 62 (2023 period table, used in the 2026 Trustees Report): men 20.29 more years, women 23.08 | 20.29 · 23.08 | https://www.ssa.gov/oact/STATS/table4c6.html (main-checked: row 62) | 2026-11-26 | CONFIRMED |
| G1/H1 | SSA: no single best age; weigh cash needs, health, family longevity | — | SSA pub EN-05-10147 (agent-read) | 2026-11-26 | CONFIRMED |
| A6 | 2027 earnings test under FRA: $1 withheld for every $2 earned over $25,560 | $25,560 | https://www.ssa.gov/news/en/cola/factsheets/2027.html (main-checked: "One dollar in benefits will be withheld for every $2 in earnings above the limit"; the $25,560 figure agent-read) | 2026-11-26 | CONFIRMED |
| A7 | At full retirement age the withheld months are credited back | — | https://www.ssa.gov/benefits/retirement/planner/whileworking.html (agent-read) | 2026-11-26 | CONFIRMED |
| G5 | If the higher earner delays and dies first, the surviving spouse can step up to the higher benefit | — | SSA EN-05-10147: delaying "may also mean higher survivor benefits" (agent-read) | 2026-11-26 | CONFIRMED |
| F1/F2 | NBER working paper 30675 (Altig, Kotlikoff & Ye, Nov. 2022): more than 90% of workers aged 45–62 should wait till 70; only 10.2% appear to; median loss $182,370 in lifetime spending | 90% · 10.2% · $182,370 | https://www.nber.org/papers/w30675 (main-checked, the abstract verbatim) | 2026-11-26 | CONFIRMED (said as "a model … built before the newest shortfall date"; whether the model assumes full scheduled benefits is not checked) |
| A8 | A claim can be withdrawn within 12 months of approval, once, repaying everything received, on form SSA-521 ("Request for Withdrawal of Application") | 12 months · SSA-521 | https://www.ssa.gov/benefits/retirement/planner/withdrawal.html (agent-read) | 2026-11-26 | CONFIRMED (said as "within a year of being approved") |
| M1 | Medicare generally starts at 65 (premium-free Part A from the month you turn 65) | 65 | https://www.medicare.gov/basics/get-started-with-medicare/sign-up/when-does-medicare-coverage-start (main-checked) | 2026-11-26 | CONFIRMED |
| S1 | The Social Security Statement shows personalized retirement estimates at nine ages (62 to 70) | nine ages | https://www.ssa.gov/myaccount/statement.html (main-checked) | 2026-11-26 | CONFIRMED |
| X1 | Investing the early checks at a return above inflation moves the break-even later | — | our reasoning: discounting future checks at a positive real return favours the earlier stream; the race is in today's dollars with no interest, said on air | 2026-11-26 | CONFIRMED (arithmetic logic; no figure on air) |
| T | The trustees update their projections every year | annual | the Trustees Report is an annual report (C1, main-checked "2026 Annual Report") | 2026-11-26 | CONFIRMED |

## Our arithmetic (K rows)
Inputs: SSA's example, a $2,000 monthly benefit at 67; 70% of it at 62 ($1,400), 124% at 70 ($2,480); today's dollars,
no interest; she turns 62 in January 2027; from Q4 2032 (her age about 67.75) every check is cut to 78% of scheduled.

Assumptions, all said or shown: SSA's $2,000 example (G2); today's dollars (the yearly raises scale every check the
same); no interest; a person turning 62 in January 2027 ("this winter"); scenario "cut" = the 78% (C3) applied to every check from the
fourth quarter of 2032 (C2), age 67.75 for this person — OUR reading (D3), not law.

| id | figure | value | verdict |
|---|---|---|---|
| K1 | the checks after a 78% cut | 62: $1,092 · 67: $1,560 · 70: $1,934 | CONFIRMED (arithmetic) |
| K2 | no cut: the 62 claimer banks before the 70 claimer's first check | $134,400 | CONFIRMED (arithmetic) |
| K3 | no cut: 70 pulls ahead of 62 at | age 80.4 | CONFIRMED (arithmetic) |
| K4 | no cut: by 90, 70 is ahead by | $124,800 ($595,200 vs $470,400) | CONFIRMED (arithmetic) |
| K5 | with the cut: 70 pulls ahead of 62 at | age 82.4 (about 2 years later: "a little past eighty-two") | CONFIRMED (arithmetic) |
| K6 | with the cut: the 62 claimer's full checks before the cut | 5.75 years ("almost six") | CONFIRMED (arithmetic) |
| K7 | with the cut: totals by 85 | 62: $322,644 · 70: $348,192 | CONFIRMED (arithmetic) |
| K8 | with the cut: totals by 90 | 62: $388,164 · 67: $434,520 · 70: $464,256 | CONFIRMED (arithmetic) |
| K10 | the monthly gap, 70 vs 62 | $1,080 ($2,480 − $1,400) | CONFIRMED (arithmetic) |
| K9 | no cut: totals by 80 | 62: $302,400 · 70: $297,600 | CONFIRMED (arithmetic) |

### Main-checks 2026-12-01 (ssa.gov in the built-in browser; the fetch agent got HTTP 403)
| id | claim | value | source | verdict |
|---|---|---|---|---|
| C6 | the Trustees' fix-sizes | "Reduce scheduled benefits by 30.3 percent for only those who become eligible for benefits in 2026 and later, but not for current beneficiaries"; 25.2% all; 28.5% / 17.30% if deferred to 2034 | https://www.ssa.gov/oact/TR/2026/II_A_highlights.html | CONFIRMED (main, verbatim). Fix-sizes, not what happens at depletion |
| C3b | the slide after depletion | "78 percent … declines gradually to 62 percent by 2100" (Table II.A1: OASI 78 / 62) | same | CONFIRMED (main, verbatim) |
| D7 | how priced cuts draw the line | benefit-formula cuts keyed to the year you become newly eligible (e.g. B7.2 "Reduce benefits by 5 percent for those newly eligible for benefits in 2027 and later"); retirement age "for those age 62 in 2027" (C1.1–C1.7); COLA cuts reach everyone collecting (A1–A4). No option on pages A, B, C draws its line by claiming date | https://www.ssa.gov/oact/solvency/provisions/{benefitlevel,cola,retireage}.html | CONFIRMED for categories A–C (main); D–J not read. Was UNRESOLVED |

### Other cut shapes (added 2026-12-01, on his "Yes, run it"; the same benefit model, rerun with each cut shape)
Same inputs as above. The law doesn't say how a cut lands (D1, D3), so each shape is OUR reading, none is law. Not on
air yet; for the pitch's lean question.

| id | shape | figure | value | verdict |
|---|---|---|---|---|
| K11 | A2: as built, but the payable share slides from 78% (2032) to 62% (2100) on a straight line (C3's two points; our interpolation, the Trustees' year-by-year path not read) | 70 passes 62 at | age 82.8 (vs 82.4 held flat); share at her 90 ≈ 72.7% | CONFIRMED (arithmetic) · APPROXIMATE (the path) |
| K12 | B: cut by birth year (C6's "newly eligible" shape): she's newly eligible whatever age she claims, so every check she gets is cut by the same share | 70 passes 62 at | age 80.4, unchanged from no cut, at ANY cut size | CONFIRMED (arithmetic) |
| K13 | B at C6's 30.3% | totals by 85 | 62: $269,321 · 70: $311,141 | CONFIRMED (arithmetic) |
| K14 | C: whoever is already claiming at depletion keeps a full check; later claimers cut 22% (the depletion gap) | 70 passes 62 at | age 90.9 | CONFIRMED (arithmetic) |
| K15 | C with later claimers cut 30.3% (C6's size) | 70 passes 62 at | age 104.1 (never, in practice) | CONFIRMED (arithmetic) |
| K16 | C: claiming at 67 (Jan 2032) is before Q4 2032, so it is protected too | 67 passes 62 at · 70 passes 67 | age 78.7 · never | CONFIRMED (arithmetic) |

What the shapes say together: the cut moves the 62-vs-70 answer by **0 years** (by birth year), **about 2** (same
share on every check), or **flips it** (already-claiming protected), and under that last shape the winner is not 62
but any claim made before late 2032 (at 67 here). What the record says about which shape is likelier: 1983 reached
people already retired (D6); the priced benefit cuts go by the year you turn 62 (D7, main-checked above); the
Academy of Actuaries lists "delayed payments" as a third possibility (D3). Our reasoning, not a source: sparing
everyone already paid at depletion would put the whole 22% gap on new claimers, a far bigger cut than 22% for them.

## Top-ups on his Q2 ruling (2026-12-01): health cover 62–65, taxes on benefits
Main-read 2026-12-01 in the built-in browser. Not on air yet; for the pitch, then the script.

| id | claim | value | source | verdict |
|---|---|---|---|---|
| HC1 | Marketplace savings use MAGI, which adds "non-taxable Social Security benefits" to AGI; "Social Security" is on the count-this list | all of the check counts | https://www.healthcare.gov/glossary/modified-adjusted-gross-income-magi/ · https://www.healthcare.gov/income-and-household-information/income/ | CONFIRMED (main, verbatim) |
| HC2 | The enhanced premium tax credits expired Dec. 31, 2025; subsidized enrollees' premium payments rose 114% on average for the same plan | Dec. 31, 2025 · 114% | KFF, "How Will the Loss of Enhanced Premium Tax Credits Affect Older Adults?" (Feb. 26, 2026) https://www.kff.org/affordable-care-act/how-will-the-loss-of-enhanced-premium-tax-credits-affect-older-adults/ | CONFIRMED (main) |
| HC3 | A 60-year-old's 2026 unsubsidized national-average premium | $15,914/yr benchmark silver (≈ $1,326/mo, our division) · $11,625 lowest bronze · $15,672 lowest gold | same | CONFIRMED (main) |
| HC4 | Above 400% of poverty, no federal help now; older premiums up to three times younger ones; only 27% of large firms offering health benefits gave retiree cover under 65 (2025) | 400% · 3× · 27% | same | CONFIRMED (main) |
| HC5 | A 60-year-old at $65,000 (415% FPL) pays $10,389 more a year ($865/mo) since the credits expired | $10,389 · $865 | same | CONFIRMED (main) |
| HC6 | 2026 poverty guideline, 48 states + DC | 1 person $15,960 · 2 $21,640 | https://aspe.hhs.gov/topics/poverty-economic-mobility/poverty-guidelines | CONFIRMED (main) |
| HC7 | 400% of poverty for 2027 coverage | $63,840 single · $86,560 couple | our arithmetic on HC6; that 2027 coverage uses the 2026 guidelines is from secondary guides (not a primary read) | APPROXIMATE (the year rule) |
| HC8 | No extension of the enhanced credits is law for 2027; open enrollment runs to Jan. 15, 2027 (HealthCare.gov shows "Enroll for 2027 now", Dec. 15 for Jan. 1 cover) | — | secondary guides dated Oct.–Nov. 2026 (no primary says "not extended"); HealthCare.gov banner main-read | APPROXIMATE: re-check the week of air |
| TX1 | Benefits are taxable once half your benefits plus all other income passes the base: $25,000 single, $32,000 joint; up to 50% taxable, up to 85% above $34,000 / $44,000 | $25,000 · $32,000 · 50% · 85% · $34,000 · $44,000 | IRS Pub. 915 (2026) https://www.irs.gov/publications/p915 | CONFIRMED (main, verbatim) |
| TX2 | The thresholds are not indexed: set in 1983, changed by OBRA 93, "not indexed to changes in prices or wages" | — | SSA ORES Issue Paper 2015-02 https://www.ssa.gov/policy/docs/issuepapers/ip2015-02.html | CONFIRMED (main, verbatim) |
| TX3 | The 2025 tax law (P.L. 119-21, signed July 4, 2025) adds a temporary deduction for people 65 and older: $6,000 each, 2025 through 2028, phasing out above $75,000 MAGI ($150,000 joint) | $6,000 · 2025–2028 · $75,000 / $150,000 | https://www.irs.gov/newsroom/working-families-tax-cuts-tax-deductions-for-working-americans-and-seniors (the IRS now calls the law "Working Families Tax Cuts") | CONFIRMED (main) |
| TX4 | The Trustees: the law "effectively reduces taxable income for many Social Security beneficiaries… the OASI and DI Trust Funds will receive lower levels of revenue… from income taxation of Social Security benefits" (the date moved one quarter earlier, to Q4 2032) | — | https://www.ssa.gov/oact/tr/2026/III_B_amdmts.html · II_A_highlights.html | CONFIRMED (main, verbatim) |

Our arithmetic on her example (K rows, same inputs as above):
| id | figure | value | verdict |
|---|---|---|---|
| K17 | claim at 62: what she adds to her marketplace income each year | $16,800 ($1,400 × 12), all of it, taxable or not (HC1) | CONFIRMED (arithmetic) |
| K18 | claim at 62, single: other income at which part of the check becomes taxable | above $16,600 ($25,000 − half of $16,800) | CONFIRMED (arithmetic) |
| K19 | at 70, single: the same line | above $10,120 ($25,000 − half of $29,760): the bigger check crosses sooner | CONFIRMED (arithmetic) |
| K20 | the senior deduction and her | she turns 65 in Jan. 2030; the deduction ends after 2028, so under current law it never reaches her | CONFIRMED (arithmetic on TX3) |

## Main-checks of the rows first read through a reader (2026-12-01, on his "Run the checks first")
| id | what was read | result | source | verdict |
|---|---|---|---|---|
| E1 | Table 6.B5.1, 2025: 62 = men 22.3%, women 23.8%; 70 or older = men 7.6%, women 7.0% | matches | https://www.ssa.gov/policy/docs/statcomps/supplement/2026/6b.html (main) | CONFIRMED (main) |
| E2 | Same table, 2000: 62 = men 44.8%, women 52.7% | matches | same | CONFIRMED (main) |
| G2 | Born 1960+: full retirement age 67; at 62 "$700" per $1,000, a 30.00% reduction; 8.0% a year delayed credit to 70. So $2,000 → $1,400 at 62, $2,480 at 70 (×1.24), 77% more | matches, by arithmetic on SSA's own tables | https://www.ssa.gov/benefits/retirement/planner/agereduction.html · https://www.ssa.gov/benefits/retirement/planner/delayret.html (main). The PDF example itself not opened (it downloads) | CONFIRMED (main + arithmetic) |
| A6 | 2027 earnings test: "$25,560/yr. ($2,130/mo.)"; "One dollar in benefits will be withheld for every $2 in earnings above the limit" | matches | https://www.ssa.gov/news/en/cola/factsheets/2027.html (main, verbatim) | CONFIRMED (main) |
| A7 | At full retirement age: "We will recalculate your benefit amount to give you credit for the months we reduced or withheld benefits" | matches the rule; ⚠ the script's "It's added back" can be heard as a refund: it is a higher check from then on | https://www.ssa.gov/benefits/retirement/planner/whileworking.html (main, verbatim) | CONFIRMED · wording fix proposed |
| A8 | "Cancel or withdraw your application up to 12 months after your benefit approval. You can only cancel your application once"; repay what you and your family received, plus withheld Medicare premiums and taxes | matches | https://www.ssa.gov/manage-benefits/cancel-your-benefits-application (main; the old URL redirects here) | CONFIRMED (main) |
| G5 | "If you are a widow(er) of a worker who had received or was eligible for delayed retirement credits, then you are entitled to the same increase" | matches | SSA Handbook §720 https://www.ssa.gov/OP_Home/handbook/handbook.07/handbook-0720.html (main, verbatim) | CONFIRMED (main) |
| F1/F2 | The economists' study, full working paper read (NBER w30675, Nov. 2022): "More than 90 percent should wait till age 70. Only 10.2 percent appear to do so." ⚠ It values benefits to each person's **maximum age of life, assumed 100**, and says so against life-expectancy valuation ("we can't count on dying years before"); 0.5% real discount rate; 2019 SCF data. **No benefit cut is modelled**: the text discusses the system's unfunded liability but no depletion cut (no mention found in a full-text search) | the result is real; its horizon is "plan as if you live to 100" | https://www.nber.org/papers/w30675 (abstract + disclosures main-read) and the working paper's full text | CONFIRMED as quoted · the on-air line must carry the age-100 horizon |
| F3i | Interests: "The TFA's core computation engine as well as its lifetime benefit and retirement account withdrawal optimization routines are those developed by Economic Security Planning, Inc. in the course of producing its two commercial personal financial planning tools, MaxiFiPlanner.com and Maximize My Social Security"; the firm gave research support | stated in the paper | same | CONFIRMED (main, verbatim). Who owns the firm: not stated in the text read; not claimed |

## Not used on air (UNRESOLVED / APPROXIMATE in the claims table)
A9 (suspension at FRA), D4/D5 (SSA 2004 study; Academy's "past reforms spared the eligible"), D7, D8, E4 (the 2025
claim surge and later fall: press only), F3 (CRR headline experiment, intentions only), F4, F5, G3, H2.

## Corrections applied to source
- RACE DATE (caught by the blind critic, 2026-11-26): our race calculation first assumed she turned 62 in January 2026, while the
  script says "turning sixty-two this winter" (January 2027). Re-run: full checks before the cut 6.75 → 5.75 years;
  break-even with the cut 82.9 → 82.4; the shift "about two and a half years" → "about two years" (s01_cold.d,
  x03_race.e/f, x05_decide.b/e, the board, the thumbnail, the description).
- D3: the planned line "the cut hits every claim age, so nobody escapes it" became "the simplest way to read that
  seventy-eight percent is every check cut by the same share … an assumption, not a rule" (x02.e). The thumbnail
  concept "NOBODY ESCAPES THE CUT" was dropped (packaging.md).
- x01.g: "about seven percent waited until seventy" → "seven to eight percent" (men 7.6%, women 7.0%).
- x01.b: "it's permanent" → "it's usually permanent" (SSA's word; the one-year withdrawal exists, A8).
