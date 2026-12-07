# Rodríguez-Puello, Hernandez, Romero-Espinosa & Rowe (2025) — The Disruptive Long-Term Costs of International Migration on SWB

**Full reference:** Rodríguez-Puello G., Hernandez L., Romero-Espinosa D. & Rowe F. (2025). *The Disruptive Long-Term Costs of International Migration on Subjective Well-Being.* Journal of Happiness Studies, 26, Article 88. https://doi.org/10.1007/s10902-025-00916-1

**Local file:** `s10902-025-00916-1.pdf`

**Type:** Empirical, panel data + instrumental variables · **License:** Open access, CC BY 4.0

---

## Research question

Is international migration associated with lower subjective well-being in Europe? Does this change with time since arrival and with the income level of the origin country? How much money would offset the well-being loss?

## Data

- **SHARE** (Survey of Health, Ageing and Retirement in Europe), waves 2, 4, 5, 6 (2006/07–2015).
- **Population aged 50+**, 10 countries: AT, BE, DK, IT, FR, DE, NL, ES, SE, CH.
- 76,855 person-year observations, of which about 9% are migrants. The income models use 26,934 observations.
- **Outcome:** life satisfaction 0–10, *"On a scale from 0 to 10 … how satisfied are you with your life?"* Mean 7.91. Non-migrants 7.93 vs. migrants 7.72.
- **Migrant** = not living in country of birth. Additional variables: years since arrival, and World Bank income group of the origin country.

## Method

- Pooled OLS and **random-effects panel** models. Random effects are used because migrant status does not change over time. Controls: gender, household size, couple status, schooling, employment status, country and wave fixed effects.
- Life satisfaction is treated as continuous (linear models).
- **Income is endogenous**, so log household income per member is **instrumented with social-pension income** (IV). Validity checks: first-stage F ≈ 250, Basu–Chan test, Conley "plausibly exogenous" bounds.
- **Monetary valuation** uses the life-satisfaction approach: equivalent variation, i.e. how much extra income keeps a person at the same SWB.

## Key findings

1. **Being an international migrant lowers life satisfaction** by about 0.23 points on a 0–10 scale, after controls.
2. **Origin country matters a lot:**
   - from low-, lower-middle- and upper-middle-income countries: about −0.3 to −0.67,
   - from high-income countries: a small effect, about −0.07, not significant in the IV models.
3. **Years since migration:** a U-shape. SWB declines with time spent in the destination and turns upward only after about **32 years**. The authors read this as long-run adaptation, consistent with set-point theory.
4. **Income matters more than OLS suggests.** The IV estimate is about 5× larger than the RE estimate (0.479 vs 0.097), so naive models underestimate the effect of income.
5. **Monetary compensation (IV-based):**
   - average migrant: about **EUR 1,164 per month** (≈ USD 1,605) of extra household income to offset the SWB loss,
   - each extra year since migration: about EUR 120 per month,
   - largest for migrants from lower-middle-income countries: about EUR 3,183 per month.
   - ⚠️ **Inconsistency in the paper:** the abstract, Fig. 3 and conclusion give EUR 1,164. Two places in the main text give EUR 1,838. Cite 1,164 (the figure value) and note the discrepancy.
   - Values based on random effects are much larger (about EUR 6,021) because income is underestimated there.

## Limitations (as stated by the authors)

- **Older people only (50+)**, so the results may not hold for working-age or younger migrants.
- Migrant status is time-invariant, so this is an *association*, not a causal effect of moving. There is no pre-migration data.
- The sample of recent migrants is small (about 1% of the sample).
- Attrition may be non-random.
- Interactions by gender, age and marital status are left for future work.

## Relevance to Happiness Without Borders

- **Main empirical anchor for international migration in Europe.** It contrasts with Nowok et al. (2013), where internal movers recover to baseline. Here international migrants stay below natives for decades.
- **Origin-country income level** is an essential variable for our survey and models.
- **Years since arrival** must be collected and modelled non-linearly (e.g. a quadratic term or splines).
- **Methods to reuse:**
  - the 0–10 life-satisfaction item, comparable with SHARE, ESS and OECD,
  - income endogeneity: either use an IV-style approach or interpret income coefficients with caution,
  - the "willingness to accept" framing is a strong, easy-to-understand output for a Medium article ("moving costs as much happiness as €X per month").
- **Gap we could fill:** younger and working-age migrants, which SHARE does not cover.
