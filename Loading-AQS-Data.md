In this example, an aqs object will be created to pull aqs measurements from the [U.S. EPA Air Data Mart](https://www.epa.gov/outdoor-air-quality-data)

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

AQS has the option to read hourly or daily data.  The default is to read the hourly data but can always.  

```python
aqs = m.add_obs(obs='aqs', dates=dates)
```

To load daily data only an additional flag is needed.

```python
aqs = m.add_obs(obs='aqs', dates=dates, daily=True)
```

The daily data includes data from several networks including the IMPROVE, CSN, CASTNET, and PAMS.  You get all data but if a comparison to a specific network is wanted you can specify one.

```python
csn = m.add_obs(obs='aqs', dates=dates, daily=True, network='csn')
```
