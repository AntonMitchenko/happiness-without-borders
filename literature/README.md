# Literature 📚

Phase 1 of *Happiness Without Borders*: a review of research on migration and subjective well-being (SWB).

> **PDFs are not stored in this repository.** They are excluded via `.gitignore` for copyright reasons. Use the DOI links below to get the papers; all of them are open access or freely available. Put the PDFs in this folder locally under the file names listed.

## Sources

| # | Source | Type | Focus | Notes |
|---|---|---|---|---|
| 1 | Nowok, van Ham, Findlay & Gayle (2013). *Does migration make you happy?* Environment and Planning A, 45(4). [doi:10.1068/a45287](https://doi.org/10.1068/a45287) | Empirical, UK panel (BHPS) | Internal migration, SWB before/after a move | [notes](notes/nowok-2013-internal-migration-swb.md) · [RU, extended](notes/ru/nowok-2013-internal-migration-swb.md) |
| 2 | Hendriks & Bartram (2019). *Bringing Happiness Into the Study of Migration and Its Consequences.* J. of Immigrant & Refugee Studies, 17(3). [doi:10.1080/15562948.2018.1458169](https://doi.org/10.1080/15562948.2018.1458169) | Conceptual review | Why and how to use happiness as a migration outcome | [notes](notes/hendriks-bartram-2019-happiness-migration-framework.md) · [RU, extended](notes/ru/hendriks-bartram-2019-happiness-migration-framework.md) |
| 3 | Rodríguez-Puello, Hernandez, Romero-Espinosa & Rowe (2025). *The Disruptive Long-Term Costs of International Migration on SWB.* J. of Happiness Studies, 26. [doi:10.1007/s10902-025-00916-1](https://doi.org/10.1007/s10902-025-00916-1) | Empirical, SHARE panel + IV | International migrants 50+ in Europe; monetary value of SWB loss | [notes](notes/rodriguez-puello-2025-long-term-costs-migration-swb.md) · [RU, extended](notes/ru/rodriguez-puello-2025-long-term-costs-migration-swb.md) |
| 4 | OECD (2025). *OECD Guidelines on Measuring Subjective Well-being (2025 Update).* [doi:10.1787/9203632a-en](https://doi.org/10.1787/9203632a-en) | Methodological guidelines | How to measure SWB: questions, scales, survey design | [notes](notes/oecd-2025-guidelines-measuring-swb.md) · [RU, extended](notes/ru/oecd-2025-guidelines-measuring-swb.md) |
| 5 | Lovo (2014). *Potential migration and subjective well-being in Europe.* IZA Journal of Migration, 3:24. [doi:10.1186/s40176-014-0024-5](https://doi.org/10.1186/s40176-014-0024-5) | Empirical, Gallup World Poll, conditional logit | Who wants to emigrate and which destinations they prefer | [notes](notes/lovo-2014-potential-migration-destinations.md) · [RU, extended](notes/ru/lovo-2014-potential-migration-destinations.md) |

### Local file names

| # | File |
|---|---|
| 1 | `vanHam_2013_EPA_Migration_AM.pdf` |
| 2 | `Bringing Happiness Into the Study of Migration and Its Consequences  What  Why  and How .pdf` |
| 3 | `s10902-025-00916-1.pdf` |
| 4 | `9203632a-en.pdf` |
| 5 | `s40176-014-0024-5.pdf` |

## Key takeaways so far

1. **Moving does not automatically make people happier.** Internal movers in the UK return to their baseline after a pre-move dip (set-point theory) [1]. International migrants in Europe stay about 0.2 points (0–10) below natives for decades [3].
2. **Origin matters.** Migrants from low- and middle-income countries carry most of the SWB gap. Migrants from high-income countries show almost none [3].
3. **Time since the move is non-linear.** Expect a dip before the move, a short post-move peak, assimilation within a few years [2], and a long U-shape [3].
4. **Income is not enough.** Rising aspirations and new reference groups offset income gains [2]. Discrimination hurts strongly; acculturation helps modestly [2].
5. **Selection bias is everywhere.** Who moves, why, and what happened just before the move all shape the result [1, 2]. People who want to emigrate are less satisfied with life to begin with and more often see corruption at home [5].
6. **People choose happy countries, not rich ones.** Potential migrants prefer destinations with higher average life satisfaction. GDP per capita does not attract them. Common language and diaspora pull hardest [5]. Arriving in a happy country, however, does not make migrants as happy as its natives [3].
7. **Measurement:** use the OECD core life-satisfaction question (0–10), placed early in the survey, before questions on income or discrimination [4].

## Implications for our survey (Phase 2)

- OECD core module verbatim: life satisfaction, worthwhile, and optionally pain [4].
- Life satisfaction **now** and **recalled** for key points: before the decision, just before the move, the first year after [1, 2].
- Reason for moving, years since arrival, origin and destination country [1, 3].
- Life events around the move: breakups, job changes, births [1].
- Discrimination, language, acculturation, reference group, expectations vs. reality [2]. Place these **after** the SWB block [4].
- Domain satisfaction items, to see which areas of life changed [4].
- "Ideal" destination vs. actual destination, and why they differ; family or friends abroad before the move; language skills; perceived corruption at home [5].

## Note structure

Each file in [`notes/`](notes/) has the same sections: full reference, research question, data and method, key findings, limitations, and relevance to this project.

[`notes/ru/`](notes/ru/) holds extended summaries in Russian with the same file names. They add context, plain-language explanations of the methods, a critical assessment, concrete survey ideas and a glossary.

## Adding a new source

1. Put the PDF in `literature/`. It will be ignored by git automatically.
2. Create `notes/<firstauthor>-<year>-<short-topic>.md` following the same structure (and optionally `notes/ru/` with the same name).
3. Add a row to the table above.
