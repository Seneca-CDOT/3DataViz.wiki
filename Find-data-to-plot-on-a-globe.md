## Available Population Data

There are many population data, however not many data is directly usable in our porpose because it does not include latitude/longitude data.
I found two data, which includes latitude & longitude information.

1. **GeoNames**
This [site](http://download.geonames.org/) provides population data in csv format. Data format is explained at the bottom of the page. This data includes what we need for starting **CityName**,**Latitude**, **Longitude**, and so on.

	http://download.geonames.org/export/dump/
	We can use **cities15000.zip**.

2. **SEDAC - Socieconomic Data and Applications Center by NASA**

	Google Data Arts Team uses this sedec's [data](http://sedac.ciesin.columbia.edu/data/collection/gpw-v3)
for the examples of [3D data visualization experiment](http://globe.chromeexperiments.com/).

	They provide [GIS file format data](http://en.wikipedia.org/wiki/GIS_file_formats) file, which is a standard file format for GIS application. 



---

### What else available in SEDAC

In the [website](http://sedac.ciesin.columbia.edu/data/sets/browse), there are also many types of data are available. And type of data is GIS data, csv, GeoTIFF and so on. 
We can think about using those data for another 3D visualization example.
Here is available theme

- Agricalture
- Climate
- Conservation
- Framework Data
- Governance
- Hazards
- Health
- Infrastructure
- Land Use
- Marine and Coastal
- Population
- Poverty
- Remote Sensing
- Sustainability
- Urban
- Water

### Format of data we might want to deal with.
I have searched many different websites, I found some data which often used in this field.
- [Esri Grid](http://en.wikipedia.org/wiki/Esri_grid)
  Nasa's population data uses this format. Also this is common data format for GIS.
- [GPX](http://www.topografix.com/gpx_resources.asp)
  ArcGIS, and Google Earth uses this format to import and plot data onto their GIS web app.
- [KML, KMZ](https://developers.google.com/kml/documentation/kmzarchives)
  This is XML format data, developer by Google. They use this format on Google Earth data visualizing.