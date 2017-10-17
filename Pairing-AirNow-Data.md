In this tutorial an example of using MONET to compare to AirNow data is shown.  To do this you need to load the package and the glob package.  

```python
import monet
from glob import glob
```
The next step is to pair the data and observations.  MONET will automatically fetch data based on model dates from the [AirNow Amazon S3 Server](https://files.airnowtech.org/?prefix=airnow/today/).  

```python
va = monet.vairnow(concpath=glob('CONC_FILE'), gridcro='GRIDCRO2D', datapath='.')
```
`va` now has a pandas DataFrame with the combined CMAQ and EPA data.  You can use all of the pandas actions on the `va.df` object.  

As an example for a time-series plot lets plot the Ozone concentration.  

```python
va.compare_param(param='OZONE',timeseries=True)
```