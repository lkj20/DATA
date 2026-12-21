# Uganda Coffee Database

[![](https://zenodo.org/badge/DOI/10.5281/zenodo.25495999.svg)](https://doi.org/10.5281/zenodo.25495999)

Annual data on Uganda's coffee prices, deliveries, production and exports, 1961-2025.

## Files

| File | Years | Variables |
|------------------------|------------------------|------------------------|
| `data/prices_1992_2025.csv` | 1992-2025 | Robusta Kiboko, Robusta FAQ and Arabica Parchment prices (UGX/kg) |
| `data/prices_deliveries_1967_1991.csv` | 1967-1991 | Coffee deliveries (t), producer price (new UGX/kg) |
| `data/production_1961_2024.csv` | 1961-2024 | Production (t) |
| `data/exports_1961_2025.csv` | 1961-2025 | Export quantity (t), export value (1000 USD) |
| `data-dictionary.csv` |  | Description, unit and missing-value coding for every variable |

## Sources

-   Prices 1992-2025: Uganda Coffee Development Authority (UCDA), accessed 2026-12-21
-   Deliveries and producer prices 1967-1991: Coffee Marketing Board, accessed 2026-12-21
-   Production: FAOSTAT, accessed 2026-12-21
-   Exports: BANK OF UGANDA, accessed 2026-12-21

The data holders permit redistribution of these data.

## Notes

-   Producer prices for 1967-1991 are in *new* Uganda shillings, after the 1987 currency reform, so they are **not comparable** with the 1992-2025 prices without adjustment.
-   Export values for 2025 are not available (`NA`).

## Load the data in R

``` r
prices <- read.csv("https://raw.githubusercontent.com/lkj20/DATA/main/data/prices_1992_2025.csv")
```

## How to cite

Luyombya, K. J. (2026). *Uganda Coffee Database: prices, production and exports, 1961-2025* (Version 1.0.0) [Data set]. Zenodo. <https://doi.org/10.5281/zenodo.25496000>

See also `CITATION.cff` or use the **Cite this repository** button on GitHub.

## License

CC-BY 4.0. You may reuse the data with credit to the author and the original sources.
