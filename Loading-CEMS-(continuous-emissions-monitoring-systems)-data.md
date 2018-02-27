In this example, an CEMSEmissions object will be created to pull CEMS (continuos emissions monitoring systems) measurements from the [U.S EPA site](ftp://newftp.epa.gov/DmDnLoad/emissions/)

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
CEMS data is hourly and the files are stored by month and state.  

```python
states = ['md','va']
data = m.add_obs(obs='cems', dates=dates, states=states)
```
The default is to read the data from the ftp site directly. If you wish to download the zipped csv files then
set the download flag to True.

```python
data = m.add_obs(obs='cems', dates=dates, download=True)
```


