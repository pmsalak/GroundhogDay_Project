# Groundhog Day Data Scraping Project


## Background

On February 2nd on each year, weather predictor extraordinaire
Punxsutawney Phil emerges from his borrow to forecast an early spring or
six more weeks of winter based on whether or not he sees his shadow.
This Pennsylvania Dutch tradition is my favorite holiday - Groundhog
Day. In addition to Phil’s yearly predicitions since 1887, several other
prognosticators have joined in on the holiday celebration. I’ve wanted
to complete a project on this topic in the past, but was never able to
find data containing a complete history of Groundhog Day predictions. So
for this project, I am going to be scraping data from
https://countdowntogroundhogday.com/ to create my own Groundhog Day
dataframe.

## Forecaster Data

To begin, I am going to scrape the information of each Groundhog day
forecaster. Although Punxsutawney Phil is the original, and in my
opinion the best forecastor, several others have joined in on the
tradition and attempted weather predictions of their own.

First, I need to load the neccessary packages.

``` python
import requests
from bs4 import BeautifulSoup
import pandas as pd
import io
```

Now, I am going to scrape the forecastors table from the website and
store this data as a pickle so that I do not have to repeat this step
again.

``` python
link  = 'https://countdowntogroundhogday.com/forecasters/'
link_request = requests.get(link)
pd.to_pickle(link_request.text, 'forecasters.pkl')
```

All of the forecasters and their information is contained in this table,
so it will become my forecasters data frame.

``` python
forecasters_data = pd.read_pickle('forecasters.pkl')

table = pd.read_html(io.StringIO(forecasters_data), header=0)
forecasters = pd.concat(table)

forecasters.head(10)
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
| 5 | Jimmy the Groundhog | Groundhog | Sun Prairie, WI | 2026 |
| 6 | French Creek Freddie | Groundhog | French Creek, WV | 2026 |
| 7 | Concord Charlie | Unseen Groundhog | Athens, WV | 2026 |
| 8 | Buckeye Chuck | Groundhog | Marion, OH | 2026 |
| 9 | Chuckles | Groundhog | Manchester, CT | 2026 |

</div>

There are a few things I want to do in order to clean up this data
frame. Some of the names contain a note that the forecastor is deceased
or retired, but I want this to be included as it’s own column rather
than part of the name. I also want to split the location into city and
state variables.

``` python
forecasters['Status'] = forecasters['Name'].str.extract(r'\(([A-Z][a-z]+)\)').fillna('Active')
forecasters['Name'] = forecasters['Name'].str.replace(r'\(([A-Z][a-z]+)\)', '', regex=True)
```

``` python
forecasters[['City', 'State']] = forecasters['Location'].str.split(', ', expand=True)
```

Additionally, I would like to create another variable that describes
whether or the the forecaster is a groundhog. While woodchuck and
whistlepig are other names for groundhogs, there are also forecasters
that are other types of animals such as prairie dogs.

``` python
forecasters['Is Groundhog'] = forecasters['Forecaster Type'].str.contains(r'[Gg]roundhog|[Ww]oodchuck|[Ww]histle [Pp]ig', na=False)
```

Now, I have my completed data frame of prognosticators.

``` python
forecasters.head(10)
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

|  | Name | Forecaster Type | Location | Year of Last Known Prediction | Status | City | State | Is Groundhog |
|----|----|----|----|----|----|----|----|----|
| 0 | Punxsutawney Phil | Groundhog | Punxsutawney, PA | 2026 | Active | Punxsutawney | PA | True |
| 1 | Octoraro Orphie | Taxidermy mount Groundhog | Quarryville, PA | 2026 | Active | Quarryville | PA | True |
| 2 | Poor Richard | Taxidermied Groundhog | York, PA | 2026 | Active | York | PA | True |
| 3 | Dunkirk Dave | Groundhog | Dunkirk, NY | 2026 | Active | Dunkirk | NY | True |
| 4 | Oscar the Groundhog | Groundhog | Kutztown, PA | 2021 | Active | Kutztown | PA | True |
| 5 | Jimmy the Groundhog | Groundhog | Sun Prairie, WI | 2026 | Active | Sun Prairie | WI | True |
| 6 | French Creek Freddie | Groundhog | French Creek, WV | 2026 | Active | French Creek | WV | True |
| 7 | Concord Charlie | Unseen Groundhog | Athens, WV | 2026 | Active | Athens | WV | True |
| 8 | Buckeye Chuck | Groundhog | Marion, OH | 2026 | Active | Marion | OH | True |
| 9 | Chuckles | Groundhog | Manchester, CT | 2026 | Active | Manchester | CT | True |

</div>

## Prediction Data

Now that I have the forecasters data, I also want to scrape their
predictions from each year. The website has predictions from recent
years stored on their own pages. For each year in this range, I will get
the table and then add them to a list. Again, store this data as a
pickle.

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

Next, I can concat the tables for each year into one data frame.

``` python
predictions_data = pd.read_pickle('predictions.pkl')
predictions = pd.concat(predictions_data,ignore_index=True)

predictions.head(10)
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

|     | Prediction   | Name             | Type                 | Year |
|-----|--------------|------------------|----------------------|------|
| 0   | Early Spring | Arboretum Annie  | Groundhog            | 2019 |
| 1   | Long Winter  | Athene           | Burrowing owl mascot | 2019 |
| 2   | Early Spring | Balzac Billy     | Gopher mascot        | 2019 |
| 3   | Early Spring | Bay Beach Bobbie | Groundhog            | 2019 |
| 4   | Long Winter  | Beardsley Bart   | Stuffed Prairie Dog  | 2019 |
| 5   | Early Spring | Bee Cave Bob     | Armadillo            | 2019 |
| 6   | Early Spring | Benny the Bass   | Bass                 | 2019 |
| 7   | Long Winter  | Big Al           | Alligator            | 2019 |
| 8   | Long Winter  | Birmingham Jill  | Opossum              | 2019 |
| 9   | Long Winter  | Bowman Bill      | Groundhog Puppet     | 2019 |

</div>

Although this contains recent year predictions, it is still missing past
predictions from older years. The website stores these past-predictions
on a seperate page for older predictions. I will scrape these tables and
store them as a pickle as well.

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

Now, I want to combine the more recent and older predictions into one
large predictions data frame, containing all of the Groundhog Day
forecasts from 1887-2026.

``` python
older_predictions_data = pd.read_pickle('older_predictions.pkl')
older_predictions = pd.concat(older_predictions_data,ignore_index=True)

predictions = pd.concat([predictions, older_predictions])
predictions = predictions.sort_values(by='Year', ascending=False)

predictions.head(10)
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

|     | Prediction   | Name              | Type                 | Year |
|-----|--------------|-------------------|----------------------|------|
| 788 | Long Winter  | Athene            | Burrowing owl mascot | 2026 |
| 789 | Long Winter  | Bagley Beaver     | Beaver Mascot        | 2026 |
| 790 | Long Winter  | Balzac Billy      | Gopher mascot        | 2026 |
| 791 | Early Spring | Bay Beach Bernard | Groundhog            | 2026 |
| 792 | Early Spring | Beans             | Dachshund            | 2026 |
| 793 | Early Spring | Beardsley Bart    | Stuffed Prairie Dog  | 2026 |
| 794 | Early Spring | Bee Cave Bob      | Armadillo            | 2026 |
| 795 | Early Spring | Benny the Bass    | Bass                 | 2026 |
| 796 | Early Spring | Big Al            | Alligator            | 2026 |
| 797 | Long Winter  | Birmingham Jill   | Opossum              | 2026 |

</div>

Additionally, I want to create a variable that is 1 (True) if an early
spring was predicted, and 0 (False) if they forecasted six more weeks of
winter. If no prediction was recorded, this variable should be left as
null. (I am using the .map() function that we learned in machine
learning to do this.)

``` python
predictions['Early Spring Predicted'] = predictions['Prediction'].map({
    'Early Spring': 1,
    'Long Winter': 0
})
```

Now, my predictions data frame is complete.

``` python
predictions.head(10)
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

|  | Prediction | Name | Type | Year | Early Spring Predicted |
|----|----|----|----|----|----|
| 788 | Long Winter | Athene | Burrowing owl mascot | 2026 | 0.0 |
| 789 | Long Winter | Bagley Beaver | Beaver Mascot | 2026 | 0.0 |
| 790 | Long Winter | Balzac Billy | Gopher mascot | 2026 | 0.0 |
| 791 | Early Spring | Bay Beach Bernard | Groundhog | 2026 | 1.0 |
| 792 | Early Spring | Beans | Dachshund | 2026 | 1.0 |
| 793 | Early Spring | Beardsley Bart | Stuffed Prairie Dog | 2026 | 1.0 |
| 794 | Early Spring | Bee Cave Bob | Armadillo | 2026 | 1.0 |
| 795 | Early Spring | Benny the Bass | Bass | 2026 | 1.0 |
| 796 | Early Spring | Big Al | Alligator | 2026 | 1.0 |
| 797 | Long Winter | Birmingham Jill | Opossum | 2026 | 0.0 |

</div>

## Analysis

Now that I have data containing all past Groundhog Day predictions, I
want to breifly explore and analyze it. To start, I want to see which
State has the most forecasters.

``` python
forecasters['State'].value_counts().nlargest(1)
```

    State
    PA    25
    Name: count, dtype: int64

As I suspected, PA (the fist state to celebrate the holiday) has had the
most forecasters at a count of 25 unique progosticators.
