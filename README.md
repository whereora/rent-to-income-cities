# Rent as a share of take-home pay in 109 cities (Q1 2027)

How much of an average salary does a one-bedroom home take? This dataset answers that for 109 cities in 36 countries and territories, using public statistics. Every row links to the source of its rent and its pay.

It is the data behind the [Q1 2027 Global Rent-to-Income Report](https://whereora.com/reports/global-rent-to-income-2027) by [Whereora](https://whereora.com), a free website that compares 300 cities.

## Main findings

Figures as of 26 December 2026. The live report may have changed since then.

- The median city needs **33.9%** of average take-home pay for a one-bedroom home.
- The lowest share is in **Sapporo, Japan: 13.9%**. The highest is in **Lisbon, Portugal: 92.3%**.
- 40 cities are under 30%, 35 are between 30% and 40%, and 34 are over 40%.
- 191 more cities are listed without a share, because an official rent, an official pay figure, or both are missing. We name the gap and don't guess.

## Read this before you compare countries

- **Rent is for the city, but pay is the national average.** Pay in large cities is often higher.
- **Countries measure rent differently.** Some publish asking prices, some publish new contracts, and some include people who have rented for years (for example Japan, Mexico City, the United States and the United Kingdom). The column `rent_covers` says which.
- **31 cities, mostly European capitals, use one Eurostat survey of estate agents.** It covers unfurnished flats of good to very good quality in good residential areas, without utilities. Typical rents there can be lower, so these shares are on the high side. Look for `selected areas` in `rent_covers`.
- **Years differ.** Japanese rents are from 2023. See `rent_year` and `pay_year`.
- **36 of the 109 cities are in the United States**, so the overall median leans towards the US.

## Columns

| Column | Meaning |
|---|---|
| `city`, `country`, `region` | The place |
| `monthly_rent` | Rent for a one-bedroom home per month, in the currency of the source |
| `monthly_take_home_pay` | National average pay after tax per month, for a single person without children |
| `currency` | The currency of both figures, or of each one if they differ |
| `rent_to_income_pct` | Rent divided by pay, times 100 |
| `affordability_tier` | Favorable under 30%, Moderate from 30% to 40%, Burdensome over 40% |
| `rent_source_url`, `pay_source_url` | Where each figure was published |
| `data_status` | Included, or the reason why there is no share |
| `rent_covers` | What the rent measures |
| `rent_year`, `pay_year` | The year of each figure |

Cells without a figure say `No reliable official data`.

## Sources

Rent: Eurostat, US Census Bureau, UK Office for National Statistics, Statistics Canada, Statistics Bureau of Japan, INEGI (Mexico), Statistics Norway, the French open data portal, and the housing authorities of New South Wales, Queensland, Victoria and Tasmania. Pay: OECD and Eurostat.

The full list with licences is at [whereora.com/sources](https://whereora.com/sources).

## Licence and credit

The original figures belong to their sources, and each source has its own licence. Please follow it and credit the source.

You may use the percentages and tiers, which Whereora calculated, for any purpose if you credit Whereora with a link. The averages by number of bedrooms for Mexico City were calculated by Whereora from INEGI survey data. INEGI did not make or check them.

Suggested citation:

> Whereora. (2027). Q1 2027 Global Rent-to-Income Report. https://whereora.com/reports/global-rent-to-income-2027

## Found a mistake?

Open an issue or write to hello@whereora.com. Nobody can pay to change a figure or a place in a ranking.
