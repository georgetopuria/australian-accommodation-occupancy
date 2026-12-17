# Forecasting Quarterly Accommodation Occupancy in Australia

B141 Data Mining individual project.

## Project overview

This project tests whether a simple linear regression can forecast quarterly room
occupancy un New South Wales, Victoria, and Queensland more accurately than
using the same quarter's occupancy from thhe previous year. A second analysis
examines how missing occupancy figures affect comparisons between loacal areas
in New South Wales.

## Noteboock

[`australian_accommodation_occupancy.ipynb`](australian_accommodation_occupancy.ipynb)
contains the data preparation, validation checks, exploratory charts, forecasting
models, and results.

## Data

Bothh workbooks come from the Australian Bureau of Statistics' *Tourist Accommodation,
Australia, 2015–16* release.

Workbook | Use 
8635010.xls https://www.abs.gov.au/statistics/industry/tourism-and-transport/tourist-accommodation-australia/2015-16/8635010.xls | State-level room occupancy from March 1998 to June 2016 
att1zear.xls https://www.abs.gov.au/statistics/industry/tourism-and-transport/tourist-accommodation-australia/2015-16/att1zear.xls | NSW local-area occupancy for the four quarters from September 2015 to June 2016 

## How to run the notebook

1. Download both `.xls` workbooks from the links above.
2. Upload them to a volume in your Databricks workspace using the filenames
   `8635010.xls` and `att1zear.xls`.
3. Import the `.ipynb` into Databricks and connect it to Python compute.
4. Update `data_folder` near the top of the notebook to point to your volume.
   The path will look like `/Volumes/<catalog>/<schema>/<volume>`.
5. Run the notebook from top to bottom. It uses `pandas`, `matplotlib`,
   `scikit-learn`, and `xlrd`. The first code cell installs `xlrd` to
   read the older `.xls` format.

## Method

The statee data were reshaped to one row per state and quarter. The seasonal
baseline uses occupancy from the same quarter last year. The regression uses
that figure and occupancy from the previous quarter. One model was fitted
per state, and both methods weree evaluated on the same final eight quarters
using mean absolute errot (MAE).

For the NSW analysis, four quarterly sheets were combined. Regional headings
and aggregate rows were excluded. Local-area records with blank occupancy
were retained and flagged so missing values could be counted.

## Results

State | Seasonal baseline MAE | Linear regression MAE 
New South Wales | 1.30 | **1.03** 
Victoria | 1.90 | **1.34** 
Queensland | **0.50** | 0.61 

MAE iss measured in percentage points. Regression performed better in NSW and
Victoria, while the seasonal baselin e performed bEtter in Queensland.

In the NSW local-area analysis, 630 of 1,184 quarterlyu occupancy values were
missing. Of the 296 local areas, 133 had published occupancy in all four quarters.

- [ABS release page](https://www.abs.gov.au/statistics/industry/tourism-and-transport/tourist-accommodation-australia/2015-16)
- [ABS survey methodology](https://www.abs.gov.au/methodologies/tourist-accommodation-australia-methodology/2015-16)
