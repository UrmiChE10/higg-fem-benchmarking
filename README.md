# Textile facility benchmarking (Higg FEM style)

Benchmarking energy, GHG, water and chemical intensity across 14 textile facilities in Bangladesh to find where reduction effort pays back fastest.

**Headline:** one knit composite facility (F06) is 31% more carbon-intensive than similar sites, produces 18.8% of the group's emissions, and could cut about 12,000 t CO₂ a year by reaching the median of its peers.

![GHG intensity by facility](chart_ghg_intensity.png)

> The facility data is a realistic **synthetic dataset** built for this analysis. Emission factors are real and sourced.

## Problem
Brands collect yearly environmental data from supplier factories through the Higg Facility Environmental Module (FEM). Raw totals can't be compared: a large dyeing mill always uses more than a small sewing unit, without being less efficient.

## Data
- `facility_environmental_data_2025.csv`: 14 facilities, 4 types (cut-and-sew, knit composite, dyeing mill, denim washing), 2025: production, grid electricity, natural gas, diesel, freshwater, wastewater, chemicals.
- Data quality fixes: F03 production reported in pieces (converted at 0.25 kg per garment); F13 freshwater missing (estimated from wastewater using the median ratio of other sites, flagged).

## Method
1. Energy converted to MJ; GHG (CO₂, Scope 1 and 2, location-based) with the Bangladesh grid factor 0.7415 kg CO₂/kWh (Ember, 2023) and IPCC 2006 fuel factors.
2. Intensities per kg of product: energy, GHG, freshwater, chemicals.
3. Each facility compared with the median of its own type; hotspot = more than 20% above its type median on GHG.

## Key findings
1. **One clear hotspot:** F06 emits 9.1 kg CO₂/kg, 31% above the knit composite median, and uses 27% more freshwater than peers, pointing to hot water and steam use in wet processing.
2. **Big payoff from one site:** F06 produces 18.8% of the group's 270,438 t CO₂; reaching its peer median saves about 11,980 t CO₂ a year (4.4% of the group total).
3. **Totals mislead:** ranked by totals, the biggest wet-processing sites look worst; compared like for like, every other site is within 20% of its peers.

## Recommendations
- Audit F06 first: boilers, steam traps and insulation, dyeing liquor ratio, effluent heat recovery.
- Share F06's gaps with F08 (same process, above median on water).
- Collect data from more dyeing mills before judging F11: three sites are too few for a reliable benchmark.

## Limitations
Synthetic data, one year; CO₂ only; small groups; assumed garment weight and one estimated water value.

## Files
| File | What it is |
| --- | --- |
| `higg_benchmarking.ipynb` | Full analysis (open in Google Colab or Jupyter) |
| `facility_environmental_data_2025.csv` | Input data (synthetic) |
| `chart_ghg_intensity.png`, `chart_water_intensity.png` | Charts |

## Sources
- [Ember data via The Daily Star](https://www.thedailystar.net/business/news/bangladesh-power-system-gets-dirtier-rapid-coal-use-growth-3582036): Bangladesh grid 741.5 g CO₂/kWh (2023)
- [IPCC 2006 Guidelines, Vol. 2, Ch. 2](https://www.ipcc-nggip.iges.or.jp/public/2006gl/pdf/2_Volume2/V2_2_Ch2_Stationary_Combustion.pdf)
- [Cascale: An Introduction to Higg FEM](https://howtohigg.cascale.org/higg-index-tools/higg-fem/getting-started/an-introduction-to-higg-fem/)

Author: Nusrat Jahan Urmi
