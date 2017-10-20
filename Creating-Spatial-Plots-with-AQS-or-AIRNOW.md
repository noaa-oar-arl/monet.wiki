In this tutorial an example of generating a spatial contour map to compare to AQS or AIRNOW data is shown. In this example we will use AQS but the functionality is ubiquitous. To do this you need to load the package...  

```python
import monet
```
The next step is to pair the data and observations.  MONET will automatically fetch data based on model dates from the [EPA AQS website](http://aqsdr1.epa.gov/aqsweb/aqstmp/airdata/download_files.html).  

```python
va = monet.vaqs(concpath='concfile', gridcro='GRIDCRO2D', metcro2d='METCRO2D', datapath='.')
```

Now that we have a verification object we can proceed with a spatial plot. You need to supply a dataframe here (We left this here as you may want to overlay another object onto the map), which parameter to compare, and the date of interest ('YYYY-MM-DD HH').  

```python
va.spatial(va.df,param='OZONE',date='YYYY-MM-DD HH')
```

You can also create a map with wind vector arrows overplayed easily if the metcro2d file was included in the pairing.  

```python
va.spatial(va.df,param='OZONE',date='YYYY-MM-DD HH',barbs=True)
```
