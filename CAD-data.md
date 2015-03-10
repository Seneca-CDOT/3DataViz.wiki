@(CDOT)

#CAD Data

##Different CAD Data file format
- .dwg
- AutoCAD DXF
many more...


## .dwg file format
http://en.wikipedia.org/wiki/.dwg

.dwg is one of the most famous file format for CAD.
This is compatible with following CAD packages :
- AutoCAD
- DraftSight
- IntelliCAD
- Caddie
- Open Design Alliance

.bak .dws .dwt .sv$ files are also DWG files.

### versions
There are so many different revision of .dwg

http://en.wikipedia.org/wiki/.dwg#Version_history

### The way to convert it.
DWG is a binary file format,  thus we need to convert it to readable format to understand what file represents.
Here are two C program library which allows user to convert it to other format that human can understand.

**LibDWG**  http://libdwg.sourceforge.net/en/

C Library to allow reading data from DWG file.
Latest vertion can read file formats of

- DWG R13
- DWG R14
- DWG 2000
- DWG 2004

**LibreDWG (under GNU )** http://www.gnu.org/software/libredwg/

This is a folk of LibDWG and reactivated since 2013.
It would convert DWG to other file format like SVG.

- DWG R13
- DWG R14
- DWG 2000

**RealDWG® SDK from Autodesk**

Autodesk provides a licensed software developer kit called RealDWG. It allows developers to read and write a .dwg or .dxf file format.
http://usa.autodesk.com/adsk/servlet/index?siteID=123112&id=770257

**Teigha from Open Design Alliance®**

[Open Design Alliance](https://www.opendesign.com/) also provides a software called [Teigha®](https://www.opendesign.com/the_oda_platform/teigha).
which allows developers to read and write .dwg/.dxf file format.
