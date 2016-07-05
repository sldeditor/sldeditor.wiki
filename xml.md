# XML Schemas
JAXB has been used to generate Java classes from an xsd schema to read and write data to and from XML files.

On reading the XML file it is validated against it's schema and any messages displayed in the console window.

The xsd files are in the folder `src/main/resources/xsd`.

### Text Labels
All text labels use the localisation keys, explained [here](localisation).

## Attribute Panel Configuration
The panels displayed in the application to allow the configuration of values are made up of the following configuration definitions.

### FieldId
The `FieldIdEnum` uniquely identifies a field and is a simple XML `enumeration` and the schema is defined here:
[fieldid.xsd](https://github.com/robward-scisys/sldeditor/blob/master/modules/application/src/main/resources/xsd/fieldid.xsd)
### GroupId
The `GroupIdEnum` uniquely identifies a group of fields and is a simple XML `enumeration`.  Groups display fields together in a group box and optionally allow the whole group, including fields, to be enabled/disabled and the schema is defined here:
[groupid.xsd](https://github.com/robward-scisys/sldeditor/blob/master/modules/application/src/main/resources/xsd/groupid.xsd)
### Panel Details
Panel details contain all the fields for a particular part of an SLD symbol, e.g. point fill, stroke, feature type style, etc. and the schema is here: [paneldetails.xsd](https://github.com/robward-scisys/sldeditor/blob/master/modules/application/src/main/resources/xsd/paneldetails.xsd)

The full xsd looks like this:
![Panel Details](https://github.com/robward-scisys/sldeditor/blob/master/doc/img/devguide/xsd/paneldetails.png)
Click [here](https://github.com/robward-scisys/sldeditor/blob/master/doc/img/devguide/xsd/paneldetails.png) for original image.

Example configuration files are:
- [Feature Type Styles Panel Details](https://github.com/robward-scisys/sldeditor/blob/master/modules/application/src/main/resources/ui/FeatureTypeStyles.xml)
- [Named Layer Panel Details](https://github.com/robward-scisys/sldeditor/blob/master/modules/application/src/main/resources/ui/NamedLayer.xml)
- [Line Panel Details](https://github.com/robward-scisys/sldeditor/blob/master/modules/application/src/main/resources/ui/Line.xml)
- [Point Panel Details](https://github.com/robward-scisys/sldeditor/blob/master/modules/application/src/main/resources/ui/Point.xml)
- [Point Fill Panel Details](https://github.com/robward-scisys/sldeditor/blob/master/modules/application/src/main/resources/ui/PointFill.xml)
- [Polygon Panel Details](https://github.com/robward-scisys/sldeditor/blob/master/modules/application/src/main/resources/ui/Polygon.xml)
- [Polygon Fill Panel Details](https://github.com/robward-scisys/sldeditor/blob/master/modules/application/src/main/resources/ui/PolygonFill.xml)
- [Raster Panel Details](https://github.com/robward-scisys/sldeditor/blob/master/modules/application/src/main/resources/ui/Raster.xml)
- [Rule Panel Details](https://github.com/robward-scisys/sldeditor/blob/master/modules/application/src/main/resources/ui/Rule.xml)
- [Stroke Panel Details](https://github.com/robward-scisys/sldeditor/blob/master/modules/application/src/main/resources/ui/Stroke.xml)
- [Style Panel Details](https://github.com/robward-scisys/sldeditor/blob/master/modules/application/src/main/resources/ui/StyleDetails.xml)
- [TextPanel Details](https://github.com/robward-scisys/sldeditor/blob/master/modules/application/src/main/resources/ui/Text.xml)

## Symbol Type
Depending on the panel selected from the SLD tree determines which symbols can be selected.  For example a polygon can have a solid fill but a line or polygon stroke can not.  Also depending on which symbol is selected fields can be enabled or disabled.

The schema is defined here : [symboltype.xsd](https://github.com/robward-scisys/sldeditor/blob/master/modules/application/src/main/resources/xsd/symboltype.xsd)

Example configuration files are:
- [Fill Colour Panel](https://github.com/robward-scisys/sldeditor/blob/master/modules/application/src/main/resources/ui/FillColourPanel.xml)

## Tree items
The SLDTreeItem specifies an enumeration uniquely identifying different parts of an SLD symbol, schema is defined here:[SLDTreeItem.xsd](https://github.com/robward-scisys/sldeditor/blob/master/modules/application/src/main/resources/xsd/SLDTreeItem.xsd)

## Environment Variables
The environment variables configuration is here: [envvar.xsd](https://github.com/robward-scisys/sldeditor/blob/master/modules/application/src/main/resources/xsd/envvar.xsd)

The environment variable configuration needs to specify:
- Allowed data types
- Built-in environment variables, e.g. WMS

![Environment variable schema](https://github.com/robward-scisys/sldeditor/blob/master/doc/img/devguide/xsd/envvar.png)

Example configuration files are:
- [Environment Variable Configuration](https://github.com/robward-scisys/sldeditor/blob/master/modules/application/src/main/resources/envvar/EnvVar.xml)

## Testing
The schema to define integration tests is defined here: [testvalue.xsd](https://github.com/robward-scisys/sldeditor/blob/master/modules/application/src/main/resources/xsd/testvalue.xsd)

![Integration test schema](https://github.com/robward-scisys/sldeditor/blob/master/doc/img/devguide/xsd/testvalue.png)

Click [here](https://github.com/robward-scisys/sldeditor/blob/master/doc/img/devguide/xsd/testvalue.png) for original image.

Example configuration files:
- [Line with border test](https://github.com/robward-scisys/sldeditor/blob/master/modules/application/src/test/resources/line/test/line_linewithborder.xml)
- [Point rotated square test](https://github.com/robward-scisys/sldeditor/blob/master/modules/application/src/test/resources/point/test/point_rotatedsquare.xml)
- [Polygon label halo test](https://github.com/robward-scisys/sldeditor/blob/master/modules/application/src/test/resources/polygon/test/polygon_labelhalo.xml)

The schema used to determine whether a value has appeared correctly in the generated SLD file using XPATH and the schema is defined here:
[testoutput.xsd](https://github.com/robward-scisys/sldeditor/blob/master/modules/application/src/main/resources/xsd/testoutput.xsd)

![XPATH schema](https://github.com/robward-scisys/sldeditor/blob/master/doc/img/devguide/xsd/testoutput.png)

Example configuration files are:
- [SLD XPath Configuration](https://github.com/robward-scisys/sldeditor/blob/master/modules/application/src/main/resources/test/SLDXPath.xml)

## SLD Editor project files
These XML files are not based on JAXB.