In this example, an aeronet object will be created to pull aeronet measurements from the [NASA Goddard AERONET website](https://aeronet.gsfc.nasa.gov)

First, create the aeronet object:

```python 
from monet import MONET
m = MONET()
```

Now, the dates of interest are needed.  In this example we are looking for dates for 2017/09/25.  You can assign this with pandas datetime series:

```python
import pandas as pd
dates = pd.date_range(start='2017-09-25', end='2017-09-26',freq='H')
```

This will pull the data from all aeronet websites.  If you would like to pull only from a region you can provide the bounding box coordinates ([latmin,lonmin,latmax,lonmax]) like so:

```python
latlonbox = [0,-180,90,0]
```

Now we will load the data with a single command

```python
a = m.add_obs(obs='aeronet',latlonbox=latlonbox,dates=dates)
```
All data can then be accessed with the pandas dataframe, `a.df`

### Utilities

There are also a few things in the aeronet object for utilities.  For one, to better compare to model results we provide a way to calculate the 550 nm AOD by the way of P.B. Russell et al. (2010). Here the AOD at 550nm is AOD550 = AOD500 * (550/500) ^ -alpha where alpha is the 440-870_Angstrom_Exponent.  

```python
a.calc_550nm()
```

A rudimentary dust detection algorithm is also supplied by that of Dubovik et al., 2002.  

```python
a.dust_detect()
```


### References 

Russell, P. B., Bergstrom, R. W., Shinozuka, Y., Clarke, A. D., DeCarlo, P. F., Jimenez, J. L., Livingston, J. M., Redemann, J., Dubovik, O., and Strawa, A.: Absorption Angstrom Exponent in AERONET and related data as an indicator of aerosol composition, Atmos. Chem. Phys., 10, 1155-1169, https://doi.org/10.5194/acp-10-1155-2010, 2010.

Dubovik, O., B.N. Holben, T. Lapyonok, A. Sinyuk, M.I. Mishchenko, P. Yang, and I. Slutsker, 2002: Non-spherical aerosol retrieval method employing light scattering by spheroids. Geophys. Res. Lett., 29, no. 10, 1415, doi:10.1029/2001GL014506.