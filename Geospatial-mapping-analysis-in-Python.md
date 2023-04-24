In order to visualize geospatial trends in pathogen spread, we'll be doing some basic python coding. This will require a few key packages that help us to properly handle mapping considerations and provide basemaps that we can plot on. 

We can use the same conda environment that we've been using for the other tutorials, since that should already have Python installed, or you can make a separate environment with python specifically for these analyses. We'll then install the additional packages: ```geopandas```, ```matplotlib```, ```shapely```, ```cartopy``` , and ```contextily```. For a brand new environment, this command will look like ```conda create -m geospatial python pandas geopandas matplotlib shapely cartopy contextily```, or if adding an the existing environment, ```conda install geopandas matplotlib shapely cartopy contextily```. 

Once everything the new packages are installed, we can begin with reading in our sampling location data, as well as any additional metadata. For now, let's just read in a list of sampling locations and their corresponding dates. 

```python
# load packages
import pandas as pd
import geopandas as gpd
import matplotlib.pyplot as plt
from matplotlib import pyplot as plt
from shapely.geometry import Point
from cartopy import crs as ccrs
import contextily as cx

#load sampling location metadata using pandas
df = pd.read_csv('RUN_metadata.csv',index_col=0)
```

If we print ```df```, we'll see a table with sampling dates on the left-most column (called the 0-th column in python, which we have set as the table "index"), and assorted metadata in the additional columns.  Note that some of the rows contain "NaN" entries, which in this case means that they have been left empty. Since we can't get any meaningful information from them, let's remove those rows. 

```python
# drops rows that have ANY NaNs.
df = df.dropna(axis=0, how='any')
```

Our next step is to plot the location data for each sample. To do this, we'll first need to build a collection of coordinates called Point objects, that contain the longitude and latitude of each sample collection site. We'll then add these to a new dataframe intended for geospatial data, available via the geopandas package. 

```python
# assemble the coordinates of each point. 
df['coordinates'] = df.apply(lambda x: Point(x['LONGITUDE'],x['LATITUDE']),axis=1)
# build a geodataframe object, specifying coordinate system (EPSG:4326=Long/Lat)
gdf = gpd.GeoDataFrame(df.index, geometry=list(df['coordinates']), crs='epsg:4326')

```
Note that we've used a very python-ic approach here. Rather than write out a for loop, we've used the "apply" function, which allows you to perform an operation on every row of the dataframe. This also leverages something called a "lambda" function, which specifies the function that you want to apply to each row. Details on apply[here](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.apply.html). 

In the second command, we've specified that these Points are (Latitude,Longitude) pairs, which corresponds to the coordinate system called "EPSG:4326". However, for plotting we'll want to project from this coordinate system (which models the earth as an ellipsoid) onto a flat coordinate system. For this we'll use a Mercator projection, which is the same coordinate system used for things like Google maps. 
 
```python 
# convert points to "projected" format (EPSG:3857), commonly used for Google maps, etc. 
gdf = gdf.to_crs(epsg=3857)
```
Now that we've projected our points, we can proceed with plotting. For this we'll take advantage of the ```matplotlib``` package as well as some plotting functionality available via geopandas. These steps look like:

```python
# build a plotting canvas object, which is separated into two pieces, Figure and Axis (fig and ax for short)
fig, ax = plt.subplots()
# plot our coordinate data to the canvas using geopandas
gdf.plot()
# enforce that x and y coordinates are scaled equally
ax.set_aspect('equal')
# save the figure
plt.savefig('test_map.png')
```

You'll also want to close the canvas object at the end of each plotting step, using ```plt.close()```. This will generate a cloud of points, all of which are the same color. However, we want to encode information about whether or not a particular pathogen was detected at each site. We can do this in a few different ways. One possible way is to provide desired colors for each point to the plot function, 

```python
# make even samples red, odd are blue
colors = ['red' if i%2==0 else 'blue' for i in range(0, gdf.shape[0])]
gdf['detected'] = colors
fig, ax = plt.subplots()
gdf.plot(color=colors)
ax.set_aspect('equal')
plt.savefig('test_map_with_color.png')
plt.close()
```

where we've Another way is to use built-in functionality in geopandas, where we specify a "Categorical" input (here that's True or False). We also add a legend to show this data and specify a colormap for the plot. For alternative colormaps, check [here](https://matplotlib.org/stable/tutorials/colors/colormaps.html).

```python
colors = [True if i%2==0 else False for i in range(0,gdf.shape[0])]
gdf['detected'] = colors
#
fig, ax = plt.subplots()
ax = gdf.plot('detected',categorical=True,legend=True,cmap=plt.cm.Set1_r)
ax.set_aspect('equal')
# drop the axis labels
plt.axis('off')
plt.savefig('test_map_with_categorical.png')
plt.close()
```

However we still haven't incorporated any geospatial map along with our data. Fortunately, ```contextily``` makes this pretty straightforward. We use a similar approach, but now add a "basemap" to our plot. 

```python
fig, ax = plt.subplots()
ax = gdf.plot('detected',categorical=True,legend=True,cmap=plt.cm.Set1_r)
cx.add_basemap(ax,source=cx.providers.Esri.WorldImagery,crs=gdf.crs)
ax.set_aspect('equal')
plt.axis('off')
plt.savefig('test_map_with_basemap.png')
plt.close()
```

Here we've used the "WorldImagery" satellite image dataset made available by Esri. There's many different options however. To see a list of all maps provided by Esri, for example, you can ```print cx.providers['Esri'])```. All providers can be found by doing ```print(cx.providers.keys())```. 

