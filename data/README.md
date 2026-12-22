# Data: arsenic in New Hampshire wells

`nh_arsenic_well_samples.csv` is a saved copy of public records from the Water Quality Portal, frozen so that every student analyzes the same data.

## What it contains

- 1,148 arsenic results from 856 wells in New Hampshire, sampled between August 1975 and April 2022
- Every record was reported to the Portal by the U.S. Geological Survey (USGS)
- 21 columns: 18 from the Portal's result records and 3 from its site records (aquifer, well depth and its unit), joined on the well identifier

Nothing was removed or changed. The file includes laboratory quality-control blanks, treated-water samples and non-detects, because deciding what to do with those is part of the assignment.

## How it was retrieved

Retrieved on December 22, 2026, at 06:41 UTC (late evening on December 21, U.S. Pacific time) from the Portal's WQX 3.0 web services, with no account or key.

Results:

```
https://www.waterqualitydata.us/wqx3/Result/search?statecode=US%3A33&siteType=Well&characteristicName=Arsenic&mimeType=csv&dataProfile=fullPhysChem
```

Sites:

```
https://www.waterqualitydata.us/wqx3/Station/search?statecode=US%3A33&siteType=Well&characteristicName=Arsenic&mimeType=csv
```

The result records come back with 181 columns. This file keeps the 18 that describe the well, the sample and the arsenic result, under their original Portal names. Rows are sorted by well identifier and sampling date.

## Checking your copy

| | |
|---|---|
| Rows (not counting the header) | 1,148 |
| Columns | 21 |
| Size | 299,173 bytes |
| SHA-256 | `319553be90038f4478be28b1e5f27190976e5373ebeef097efdc5f2711b44219` |

The Portal's records are revised over time, so a fresh request may not return exactly the same rows.

## Citation

Water Quality Portal. Washington (DC): National Water Quality Monitoring Council, United States Geological Survey (USGS), Environmental Protection Agency (EPA); 2021. https://doi.org/10.5066/P9QRKUVJ

Data provider for every record in this file: U.S. Geological Survey.
