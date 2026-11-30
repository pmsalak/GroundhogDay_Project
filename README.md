# Groundhog Day Data Scraping Project


## Background

## Forecaster Data

``` python
import requests
from bs4 import BeautifulSoup
import pandas as pd
import io
```

``` python
link  = 'https://countdowntogroundhogday.com/forecasters/'
link_request = requests.get(link)
pd.to_pickle(link_request.text, 'forecasters.pkl')
```

``` python
forecasters_data = pd.read_pickle('forecasters.pkl')

table = pd.read_html(io.StringIO(forecasters_data), header=0)
forecasters = pd.concat(table)

forecasters
```

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }
&#10;    .dataframe tbody tr th {
        vertical-align: top;
    }
&#10;    .dataframe thead th {
        text-align: right;
    }
</style>

|  | Name | Forecaster Type | Location | Year of Last Known Prediction |
|----|----|----|----|----|
| 0 | Punxsutawney Phil | Groundhog | Punxsutawney, PA | 2026 |
| 1 | Octoraro Orphie | Taxidermy mount Groundhog | Quarryville, PA | 2026 |
| 2 | Poor Richard | Taxidermied Groundhog | York, PA | 2026 |
| 3 | Dunkirk Dave | Groundhog | Dunkirk, NY | 2026 |
| 4 | Oscar the Groundhog | Groundhog | Kutztown, PA | 2021 |
| ... | ... | ... | ... | ... |
| 192 | Paulie the Rabbit | Rabbit | Milltown, NJ | 2026 |
| 193 | Tomothy | Eastern box turtle | Sewell, NJ | 2026 |
| 194 | Hudson the Polar Bear | Polar Bear | Toronto, ON | 2026 |
| 195 | Jessup Giuseppe | Ferret | Jessup, PA | 2026 |
| 196 | Duster | Prairie Dog | Prescott, AZ | 2026 |

<p>197 rows × 4 columns</p>
</div>

``` python
#use regex to make a column for deceased/alive and seperate city and state
```

## Prediction Data

``` python
years = []
for year in range(2019, 2027):  
    years.append(str(year))

predictions = []

for year in years:
    link = f'https://countdowntogroundhogday.com/predictions/{year}_predictions'
    link_request = requests.get(link)
    table = pd.read_html(io.StringIO(link_request.text), header=0)
    year_predictions = pd.concat(table)
    year_predictions['Year'] = year
    predictions.append(year_predictions)        

pd.to_pickle(predictions, 'predictions.pkl')
```

``` python
predictions_data = pd.read_pickle('predictions.pkl')
predictions = pd.concat(predictions_data,ignore_index=True)

predictions
```

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }
&#10;    .dataframe tbody tr th {
        vertical-align: top;
    }
&#10;    .dataframe thead th {
        text-align: right;
    }
</style>

|  | Prediction | Name | Type | Year |
|----|----|----|----|----|
| 0 | Early Spring | Arboretum Annie | Groundhog | 2019 |
| 1 | Long Winter | Athene | Burrowing owl mascot | 2019 |
| 2 | Early Spring | Balzac Billy | Gopher mascot | 2019 |
| 3 | Early Spring | Bay Beach Bobbie | Groundhog | 2019 |
| 4 | Long Winter | Beardsley Bart | Stuffed Prairie Dog | 2019 |
| ... | ... | ... | ... | ... |
| 908 | Early Spring | Woodstock Willie | Groundhog | 2026 |
| 909 | Long Winter | Woody | Groundhog | 2026 |
| 910 | Long Winter | Wynonna the Wild Hearts Woodchuck | Groundhog | 2026 |
| 911 | Long Winter | Yahdee | Taxidermied Groundhog | 2026 |
| 912 | Early Spring | Yonah the Groundhog | Groundhog | 2026 |

<p>913 rows × 4 columns</p>
</div>

``` python
older_years = []
for year in range(1887, 2019):  
    older_years.append(str(year))

older_predictions = []

for year in older_years:
    link = f'https://countdowntogroundhogday.com/past-predictions/{year}'
    link_request = requests.get(link)
    table = pd.read_html(io.StringIO(link_request.text), header=0)
    year_predictions = pd.concat(table)
    year_predictions['Year'] = year
    older_predictions.append(year_predictions)        

pd.to_pickle(older_predictions, 'older_predictions.pkl')
```

``` python
older_predictions_data = pd.read_pickle('older_predictions.pkl')
predictions = pd.concat(older_predictions_data,ignore_index=True)

predictions
```

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }
&#10;    .dataframe tbody tr th {
        vertical-align: top;
    }
&#10;    .dataframe thead th {
        text-align: right;
    }
</style>

|      | Prediction   | Name                             | Type          | Year |
|------|--------------|----------------------------------|---------------|------|
| 0    | Long Winter  | Punxsutawney Phil                | Groundhog     | 1887 |
| 1    | Long Winter  | Punxsutawney Phil                | Groundhog     | 1888 |
| 2    | No Record    | Punxsutawney Phil                | Groundhog     | 1889 |
| 3    | Early Spring | Punxsutawney Phil                | Groundhog     | 1890 |
| 4    | No Record    | Punxsutawney Phil                | Groundhog     | 1891 |
| ...  | ...          | ...                              | ...           | ...  |
| 1725 | Early Spring | Will and Wiley                   | Grizzly bears | 2018 |
| 1726 | Long Winter  | Winnipeg Wyn                     | Groundhog     | 2018 |
| 1727 | Early Spring | Woodburn Wild Charles Winchester | Groundhog     | 2018 |
| 1728 | Long Winter  | Woodstock Willie                 | Groundhog     | 2018 |
| 1729 | Long Winter  | Woody                            | Groundhog     | 2018 |

<p>1730 rows × 4 columns</p>
</div>

## Analysis
