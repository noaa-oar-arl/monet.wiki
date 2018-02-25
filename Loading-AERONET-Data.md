In this example, an aeronet object will be created to pull aeronet measurements from the [NASA Goddard AERONET website](https://aeronet.gsfc.nasa.gov)

First, create the aeronet object:

```python 
from monet import MONET
m = MONET()
```

Now, the dates of interest are needed.  In this example, we are looking for dates for 2017/09/25.  You can assign this with pandas DatetimeIndex:

```python
import pandas as pd
dates = pd.date_range(start='2017-09-25', end='2017-09-26',freq='H')
```

This will pull the data from all CRN websites.  If you would like to pull only from a region you can provide the bounding box coordinates ([latmin,lonmin,latmax,lonmax]) like so:

```python
latlonbox = [0,-180,90,0]
```

Now we will load the data with a single command

```python
a = m.add_obs(obs='crn',latlonbox=latlonbox,dates=dates)
```

All data can then be accessed with the pandas dataframe, `a.df`
