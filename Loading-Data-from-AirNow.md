In this example, an AirNow object will be created to pull [AirNow measurements](https://www.airnow.gov) from the Amazon S3 server from AirNowTech

First, create the monet object:

```python 
from monet import MONET
m = MONET()
```

Now, the dates of interest are needed.  In this example we are looking for dates for 2017/09/25.  You can assign this with pandas datetime series:

```python
import pandas as pd
dates = pd.date_range(start='2017-09-25', end='2017-09-26',freq='H')
```

Now we will load the data with a single command

```python
airnow = m.add_obs(obs='airnow', dates=dates)
```
All data can then be accessed with the pandas dataframe, `a.df`
