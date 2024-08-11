## Install ArcGIS API for Python using `conda`

[documentation](https://developers.arcgis.com/python/guide/anaconda/)

```bash
conda install -c esri arcgis
```

## Convert table data into a Geopandas dataframe.

```python
import pandas as pd
import geopandas as gpd

df = pd.read_csv('myFile.csv')
df.head()
    BoroName    geometry
0   Brooklyn    MULTIPOLYGON (((-73.97604935657381 40.63127590...
1   Queens      MULTIPOLYGON (((-73.80379022888098 40.77561011...
2   Queens      MULTIPOLYGON (((-73.8610972440186 40.763664477...
3   Queens      MULTIPOLYGON (((-73.75725671509139 40.71813860...
4   Manhattan   MULTIPOLYGON (((-73.94607828674226 40.82126321...

# ---
gs = gpd.GeoSeries.from_wkt(df['geometry'])
gdf = gpd.GeoDataFrame(df, geometry=gs, crs='epsg:4326')
```