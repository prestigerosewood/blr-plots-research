# North Bengaluru Plotted Projects: Open RERA Dataset

Land use, plot density and open-space figures for **25 gated plotted developments in North Bengaluru**: the Devanahalli, Bellary Road (NH-44) and IVC Road corridors around Kempegowda International Airport. Most of the figures come from the projects' filings with the Karnataka Real Estate Regulatory Authority (K-RERA).

Plotted layouts are usually compared on price alone. This dataset puts the planning numbers that shape daily life side by side: how much land is sold as plots, how much is parks and roads, how many plots share each acre, and how much park each plot gets.

Compiled and maintained by **[Prestige Olive Oak research](https://prestigeeoliveoak.com/data/)**. Last updated **6 December 2026**.

## Files

| File | What it holds |
|---|---|
| [`data/north-bengaluru-plotted-projects.csv`](data/north-bengaluru-plotted-projects.csv) | 24 RERA-registered layouts plus Prestige Olive Oak (pre-launch): acres, plots, density, land-use split, average plot, park per plot, estimated residents and water demand |
| [`data/north-bengaluru-plotted-projects.json`](data/north-bengaluru-plotted-projects.json) | The same data as JSON |
| [`data/prestige-plotted-projects-rera.csv`](data/prestige-plotted-projects-rera.csv) | Prestige Group plotted layouts in North Bengaluru: RERA numbers, registration and completion dates, plots, land, status |
| [`data/prestige-olive-oak-plot-mix.csv`](data/prestige-olive-oak-plot-mix.csv) | Plot-size mix of Prestige Olive Oak, Chikkajala (454 plots) |
| [`data/prestige-olive-oak-distances.csv`](data/prestige-olive-oak-distances.csv) | Road distances from the Prestige Olive Oak site to 10 destinations |
| [`datapackage.json`](datapackage.json) | Frictionless Data descriptor for all files |

## Headline findings

- **Density varies by more than 2x.** It runs from 7.5 plots per acre (Embassy Paradiso) and 8.0 (Prestige Marigold Phase I) up to 17.7 (Sattva Bhumi) and 17.6 (Assetz City of Palms).
- **Most layouts sell 50 to 55% of their land as plots.** Roads typically take 27 to 33%, parks about 10% and civic-amenity sites 5%, which are close to the Karnataka minimums.
- **Park space per plot ranges from 0 to about 700 sq ft.** Brigade Oasis Phase 3 (699 sq ft) and Prestige Marigold Phase I (695 sq ft) lead. Brigade Oasis Phase 2 and Embassy Paradiso list no separate parks in their filings.
- **Prestige's recent North Bengaluru layouts are low density.** Greenbrook, Crystal Lawns, Autumn Leaves and Gardenia Estate Phase 2 all have 8.8 to 9.8 plots per acre and average plots of 2,350 to 2,720 sq ft.
- **[Prestige Olive Oak](https://prestigeeoliveoak.com/) is more compact.** It is 454 plots on 30 acres (15.1 per acre), built around 1,200 and 1,500 sq ft plots, and has a stated 15% open space.

## Column definitions (`north-bengaluru-plotted-projects.csv`)

| Column | Meaning |
|---|---|
| `land_acres` | Total land area in the RERA filing, in acres (1 acre = 43,560 sq ft) |
| `plots` | Number of plots or sites in the filing |
| `plots_per_acre_gross` | `plots / land_acres` |
| `plots_per_acre_net` | Plots per acre of land actually sold as plots |
| `plotted_area_pct`, `parks_pct`, `civic_amenity_pct`, `roads_pct` | Share of total land in each use, from the RERA land-use table |
| `avg_plot_sqft` | Total plotted area / plots |
| `land_per_plot_sqft` | Total land / plots, including each plot's share of roads and parks |
| `park_area_per_plot_sqft` | Park and open-space area / plots |
| `est_residents` | Plots x 4, assuming one household of four per plot at full occupancy |
| `residents_per_acre` | `est_residents / land_acres` |
| `park_sqm_per_resident` | Park area / estimated residents |
| `est_water_demand_kl_day` | Estimated residents x 135 litres a day (CPHEEO urban norm) |

Values that are blank were not published or do not apply.

## Method and caveats

- Land-use figures are taken from each project's K-RERA "Landuse Analysis" table on [rera.karnataka.gov.in](https://rera.karnataka.gov.in/) as of November and December 2026. Shares may not add to exactly 100% because some filings list utilities separately.
- Resident and water figures are planning estimates, not measurements.
- Prestige Olive Oak is not yet RERA-registered. Its row uses the developer's marketing figures and will be replaced with RERA figures once the filing is published.
- A full explanation of each metric, with worked examples, is in two articles: [Plot density explained](https://prestigeeoliveoak.com/learn/plot-density/) and [Total land area in plotted projects](https://prestigeeoliveoak.com/learn/plotted-development-land-area/).

Corrections are welcome. Please [open an issue](../../issues) with the RERA number and the figure you believe is wrong.

## Related research

- [Prestige Olive Oak data hub](https://prestigeeoliveoak.com/data/): price, EMI, timeline and distance tables
- [Prestige plots in Bangalore: every project compared](https://prestigeeoliveoak.com/prestige-plots/)
- [Prestige Marigold Phase 1 & 2 vs Olive Oak](https://prestigeeoliveoak.com/prestige-plots/olive-oak-vs-marigold/)
- [Prestige Gardenia Estate vs Olive Oak](https://prestigeeoliveoak.com/prestige-plots/gardenia-estate/)
- [Upcoming Prestige plotted developments](https://prestigeeoliveoak.com/prestige-plots/upcoming-plotted-developments/)

## Licence and citation

The data is released under **[CC BY 4.0](LICENSE)**. You may reuse it with attribution:

> North Bengaluru Plotted Projects: Open RERA Dataset. Prestige Olive Oak research, 2026. https://prestigeeoliveoak.com/data/

This is an independent research compilation. It is not an offer to sell, and it is not legal or investment advice. Always verify figures against the K-RERA portal before you buy.
