In this example, an crn object will be created to pull data from the Climate Reference Network measurements from the [NOAA NCEI](https://www.ncdc.noaa.gov/crn/)

First, create the crn object:

```python 
from monet import MONET
m = MONET()
```

Now, the dates of interest are needed.  In this example we are looking for dates for 2017/09/25.  You can assign this with pandas datetime series:

```python
import pandas as pd
dates = pd.date_range(start='2017-09-25', end='2017-09-26',freq='H')
```

This will pull the data from all crn websites.  If you would like to pull only from a region you can provide the bounding box coordinates ([latmin,lonmin,latmax,lonmax]) like so:

```python
latlonbox = [0,-180,90,0]
```

Now we will load the data with a single command

```python
crn = m.add_obs(obs='crn',latlonbox=latlonbox,dates=dates)
```
All data can then be accessed with the pandas dataframe, `crn.df`
