# Data Notes

`raw/Central-Asian-earthquake-dataset.csv` contains earthquake records for Central Asia from 2019-01-01 through 2023-05-28.

Fields include:

- `Date`
- `Time`
- `Latitude`
- `Longitude`
- `Depth`
- `Magnitude`
- `Country`

The dataset is described in the original project materials as U.S. Geological Survey earthquake data for Central Asia. If publishing or extending this work, verify the exact upstream data license and citation requirements for the dataset version used.

The analysis keeps the raw CSV in `data/raw/` and performs cleaning/aggregation inside the notebook.
