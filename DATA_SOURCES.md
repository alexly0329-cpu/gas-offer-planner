# Data and release notes

The repository contains an estimated operating profile and normalized historical reference data, not actual customer statements or meter records.

| File | Source and scope |
| --- | --- |
| `data/weather_history.csv` | NOAA NCEI monthly HDD65 for the selected stations/years; exclusions and reference totals are in `data/provenance.json`. [NOAA service](https://www.ncei.noaa.gov/access/services/data/v1) |
| `data/hh_spot_history.csv` | EIA monthly Henry Hub spot history, paired with the weather cohort. It is not a forward curve. [EIA series](https://www.eia.gov/dnav/ng/hist/rngwhhdm.htm) |
| `data/market_curves.csv` | Example Tulsa 2027 prices: rounded numbers made up for this project. They are not market data and do not come from any published or licensed curve. |
| Estimated demand | The rounded median of 14 positive-gas records in a selected public assessment cohort, with an assumed 60/40 steady/heating split. It is not a representative regional average or a calibrated customer forecast. [Assessment database](https://itac.university/download) |

The bundled Tulsa prices are safe to publish because they are made up. To price a real offer, enter or upload prices you have the right to use, and do not publish those. The sample PDFs use the example prices.

No blanket open-source license is granted over third-party data by this repository. Private source backup and permission to redistribute market data publicly are separate decisions.

`public/data/model.json` mirrors the same normalized case data and contains weighted counts of the exact 100,000 paired-year NumPy draws with seed 20261031. `scripts/export-browser-data.py` regenerates it. No additional market observations or customer records are introduced. The same data-use limitations apply to browser assets and derived PDF examples.
