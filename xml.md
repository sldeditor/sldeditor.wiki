# XML
JAXB has been used to generate Java classes from an xsd schema to read and write data to and from XML files.

On reading the XML file it is validated against it's schema and any messages displayed in the console window.

The xsd files are in the folder `src/main/resources/xsd'.

## Attribute Panel Configuration
The panels displayed in the application to allow the configuration of values are made up of the following configuration definitions.

### FieldId
The `FieldIdEnum` uniquely identifies a field and is a simple XML `enumeration` and is defined here:
[fieldid.xsd](https://github.com/robward-scisys/sldeditor/blob/master/modules/application/src/main/resources/xsd/fieldid.xsd)
### GroupId
The `GroupIdEnum` uniquely identifies a group of fields and is a simple XML `enumeration`.  Groups display fields together in a group box and optionally allow the whole group, including fields, to be enabled/disabled and is defined here:
[groupid.xsd](https://github.com/robward-scisys/sldeditor/blob/master/modules/application/src/main/resources/xsd/groupid.xsd)
### Panel Details
[paneldetails.xsd](https://github.com/robward-scisys/sldeditor/blob/master/modules/application/src/main/resources/xsd/paneldetails.xsd)

## Symbol Type
- [symboltype.xsd](https://github.com/robward-scisys/sldeditor/blob/master/modules/application/src/main/resources/xsd/symboltype.xsd)

## Tree items
- [SLDTreeItem.xsd](https://github.com/robward-scisys/sldeditor/blob/master/modules/application/src/main/resources/xsd/SLDTreeItem.xsd)

Specifies an enumeration uniquely identifying different parts of an SLD symbol.

## Environment Variables
- [envvar.xsd](https://github.com/robward-scisys/sldeditor/blob/master/modules/application/src/main/resources/xsd/envvar.xsd)

## Testing
- [testvalue.xsd](https://github.com/robward-scisys/sldeditor/blob/master/modules/application/src/main/resources/xsd/testvalue.xsd)

- [testoutput.xsd](https://github.com/robward-scisys/sldeditor/blob/master/modules/application/src/main/resources/xsd/testoutput.xsd)

## SLD Editor project files
These XML files are not based on JAXB.