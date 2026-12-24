# Condo prices in Pattaya, Phuket and Bangkok

[Русская версия](README.ru.md)

Open data on developer asking prices for condominiums, updated quarterly. Edition: Q4 2026. Sample: 8,536 units in 43 projects.

![Median price per sqm by district](charts/2026-Q4-districts-en.png)

## Key findings

- **Pattaya and Phuket cost almost the same:** THB 144,000 and THB 145,000 per sqm. Within Phuket the gap is wide: THB 181,000 on the west coast and THB 131,000 in the south.
- **Bangkok is covered by only 3 projects so far**, at THB 94,000 to 193,000 per sqm. That is too few to describe the whole city.
- **Wongamat is the most expensive district in the sample:** THB 261,000 per sqm. Na Jomtien is the most affordable at THB 101,000. Each has only 3 projects, so treat both figures as indicative.
- **Thai-quota prices are 13.4% lower.** We compared both prices of the same unit: 1,924 units in 11 Pattaya projects. The gap ranges from 5% to 26.4% by project.
- **Each extra floor adds about 0.85% to the price.** This is the median of 38 projects; in some of them higher floors cost no more than lower ones.
- **A studio costs THB 4.1 million in Phuket and THB 3.8 million in Pattaya.**

## Prices by city

Foreign-quota prices.

| City | Projects | Units | Median, THB per sqm | Range across projects |
| --- | --: | --: | --: | --: |
| Pattaya | 31 | 6,847 | 144,000 | 87,000 - 326,000 |
| Phuket | 9 | 1,326 | 145,000 | 113,000 - 203,000 |
| Bangkok | 3 | 363 | 142,000 | 94,000 - 193,000 |

## Prices by district

| District | City | Projects | Units | Median, THB per sqm | Range across projects |
| --- | --- | --: | --: | --: | --: |
| Wongamat | Pattaya | 3 | 313 | 261,000 | 131,000 - 326,000 |
| West coast, Bang Tao to Karon | Phuket | 5 | 575 | 181,000 | 141,000 - 203,000 |
| Jomtien | Pattaya | 13 | 3,324 | 158,000 | 87,000 - 212,000 |
| Central Pattaya | Pattaya | 7 | 2,336 | 138,000 | 113,000 - 202,000 |
| South, Rawai to Chalong | Phuket | 4 | 751 | 131,000 | 113,000 - 185,000 |
| Pratumnak | Pattaya | 3 | 593 | 130,000 | 126,000 - 260,000 |
| Na Jomtien | Pattaya | 3 | 48 | 101,000 | 98,000 - 205,000 |

## Prices by unit type

| Type | City | Projects | Units | Area, sqm | Price, THB million |
| --- | --- | --: | --: | --: | --: |
| Studio | Pattaya | 17 | 1,949 | 26 | 3.8 |
| 1 bedroom | Pattaya | 29 | 3,719 | 38 | 5.5 |
| 2 bedrooms | Pattaya | 29 | 995 | 68 | 10 |
| 3 bedrooms | Pattaya | 11 | 106 | 134 | 21 |
| Studio | Phuket | 4 | 297 | 29 | 4.1 |
| 1 bedroom | Phuket | 9 | 691 | 35 | 6.4 |
| 2 bedrooms | Phuket | 8 | 115 | 59 | 10.7 |
| 3 bedrooms | Phuket | 3 | 53 | 94 | 13.4 |
| 1 bedroom | Bangkok | 3 | 214 | 27 | 3.6 |

## Files

| File | Contents |
| --- | --- |
| [all tables, XLSX](data/2026-Q4/condo-prices-2026-Q4.xlsx) | every table in one workbook |
| [prices_by_district.csv](data/2026-Q4/prices_by_district.csv) | price per sqm by district |
| [prices_by_city.csv](data/2026-Q4/prices_by_city.csv) | price per sqm by city |
| [prices_by_unit_type.csv](data/2026-Q4/prices_by_unit_type.csv) | area and price by number of bedrooms |
| [prices_by_distance_to_sea.csv](data/2026-Q4/prices_by_distance_to_sea.csv) | price per sqm by distance to the sea, Pattaya |
| [market_indicators.csv](data/2026-Q4/market_indicators.csv) | Thai-quota gap, price change per floor |
| [payment_terms.csv](data/2026-Q4/payment_terms.csv) | instalment plans |
| [latest.json](data/latest.json) | the latest edition as JSON, permanent address |

Past editions stay in the `data` folder unchanged.

## What to keep in mind

These are asking prices, not transaction prices. The sample covers projects in the Thai Residence catalogue, not the whole market. See the [methodology](METHODOLOGY.md).

## Use and citation

The data is free to use, including commercially, under [CC BY 4.0](LICENSE). Please credit the source:

> Thai Residence, "Condo prices in Pattaya, Phuket and Bangkok", Q4 2026, https://thai-residence.com/en

Prepared by [Thai Residence](https://thai-residence.com/en), a real estate agency in Pattaya.
