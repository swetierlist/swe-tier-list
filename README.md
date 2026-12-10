# SWE Tier List dataset

Rankings, pay and company facts for 1,588 tech, AI, trading and finance companies that software engineers apply to, from [SWE Tier List](https://swetierlist.com).

Snapshot: December 10, 2026. The live ranking at [swetierlist.com](https://swetierlist.com) moves daily as votes come in; this repo is refreshed periodically.

Also on [Hugging Face](https://huggingface.co/datasets/swetierlist/swe-tier-list) and [Kaggle](https://www.kaggle.com/datasets/tallyfern/swe-tier-list).

## Files

| File | Rows | Format |
| --- | --- | --- |
| `swe_tier_list.csv` | 1,588 | CSV, one row per company, ordered by rank |
| `swe_tier_list.json` | 1,588 | Same rows as a JSON array |

## Columns

| Column | Description |
| --- | --- |
| `rank` | Overall rank on the snapshot date (1 = highest) |
| `tier` | Letter tier (S, A, B, C, D, F) derived from rank |
| `company` | Company name |
| `domain` | Primary website domain, a stable key for joins |
| `sector` | Sector (AI, Trading, Fintech, Big Tech, ...) |
| `stage` | Early, Growth, Late stage, Public, Private or Subsidiary |
| `hq_city` | Headquarters city |
| `founded` | Founding year |
| `valuation_usd_b` | Market cap or latest private valuation in USD billions; blank when undisclosed |
| `valuation_type` | What `valuation_usd_b` measures (market cap, funding round, ...) |
| `valuation_as_of` | Date of the valuation figure |
| `parent_company` | Owner, for subsidiaries |
| `intern_monthly_pay_usd_k` | Typical software engineering intern pay, USD thousands per month |
| `new_grad_total_comp_usd_k` | Typical new grad software engineer total compensation (base + stock + bonus), USD thousands per year |
| `senior_total_comp_usd_k` | Typical senior software engineer total compensation, USD thousands per year |
| `url` | Company page with sources, pay by level and head-to-head history |

Blank cells mean no reliable figure was available.

## Method

- **Ranking:** head-to-head votes from software engineers and students on [swetierlist.com/vote](https://swetierlist.com/vote), combined into an Elo-style rating.
- **Pay:** official job listings (posted salary ranges), US H-1B wage filings and self-reported employee data. Figures are typical values, not offers.
- **Company facts:** public filings, company websites and funding announcements.

## Quick start

```python
import pandas as pd
df = pd.read_csv("https://raw.githubusercontent.com/swetierlist/swe-tier-list/main/swe_tier_list.csv")
df[df.sector == "Trading"].head(20)
```

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Use it for anything; please credit **SWE Tier List (swetierlist.com)** with a link.

## Citation

```bibtex
@misc{swetierlist2026,
  title  = {SWE Tier List: Software Engineering Company Rankings and Pay},
  year   = {2026},
  url    = {https://swetierlist.com},
  note   = {Dataset snapshot, December 2026}
}
```

Corrections: open an issue or use [swetierlist.com](https://swetierlist.com).

