In our project, we are looking for some information that can be plotted on a 3D globe. To do that, we will need geolocation data ( latitude, longitude ) and values.

I was looking for simple world population data ( expected .csv or excel format ), however, there are not much population data including geolocation. 
The data with geolocation which I found was a GIS file format used for GIS.

##GIS (Geographic Information System)
To work on data visualization using geolocation data, knowing about [**GIS**](http://en.wikipedia.org/wiki/Geographic_information_system) is very important. 

**GIS** stands for **Geographic Information System**, which is a system or an application designed to visualize many types of information on a map, and analyse it. 
For example, [**Google Earth**](https://www.google.com/earth/) is one of the popular GIS, Google Earth allows users to plot many kinds of data on a globe and visualize it nicely.

In GIS, information is represented as a layer, and overlapped each layers over a map. This diagram explains very well how GIS plotted some different information on a map.

![enter image description here](https://kojimiyauchi.files.wordpress.com/2015/02/http-lib-stanford-edu-files-u2966-gis_layers.jpg?w=349&h=511)

[ Source: Geographic Information System Basics v1.0, Stanford University Library http://lib.stanford.edu/gis/ ]


## GIS file formats
GIS file formats are standard of encoding geographical information into a file and used for GIS .
Because the information for GIS is diverse, there are many types of file format in GIS file formats. Data is sometimes complicated and not human readable.
http://en.wikipedia.org/wiki/GIS_file_formats


## GIS file formats for web. 

There are three GIS file formats which are web friendly among those formats. If data is for a web application, these might be a good choice.

- **GeoJSON** – a lightweight format based on JSON, used by many open source GIS packages
- **Geography Markup Language (GML)** – XML based open standard (by OpenGIS) for GIS data exchange
- **Keyhole Markup Language (KML)** – XML based open standard (by OpenGIS) for GIS data exchange

**GeoJSON** is the only JSON format among GIS file formats. Beucase it's JSON, it is much easier to parse in a web application. Only disadvantage is that it is not maintained by a formal standard organization.

**GML** is the XML grammer file format which is defined by the OGC (Open Geospatial Consortium).

**KML** is also the XML grammer file format ( shares some grammer with GML) developed by Google, Inc and used for their Google Earth or Google Map. KML is now an international standard maintained by the OGC.