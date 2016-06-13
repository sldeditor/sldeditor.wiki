# Fields

Within each details panel are fields which display the SLD attributes and allow them to be edited.

Classes exist to allows the viewing/editing of particular types of data.  The configuration of these fields is read from XML configuration files.

A panel consists of:

- Groups - can contain

  - Groups
  - Fields
  - Multi option group
    - Option groups
      - Groups
      - Fields

A group is a collection of fields::

![group](https://github.com/robward-scisys/sldeditor/blob/master/doc/img/devguide/group.png)

It is also possible for them to have a check box which enables/disables all the fields in the group.

![groupoptional](https://github.com/robward-scisys/sldeditor/blob/master/doc/img/devguide/groupoptional.png)

The multi option component provides a mutually exclusive option, it is made up of a combo box and card layout panel.  Whatever the option selected, the corresponding panel is displayed below. 

![multioption](https://github.com/robward-scisys/sldeditor/blob/master/doc/img/devguide/multioption.png)

The relationship between the classes is:

![fields](https://github.com/robward-scisys/sldeditor/blob/master/doc/img/devguide/fields.png)

| Class                 | Description                                                                                     | Image |
|-----------------------|-------------------------------------------------------------------------------------------------|-------|
| FieldConfigString     | Allows the entry of strings.                                                                    |  ![fieldstring](https://github.com/robward-scisys/sldeditor/blob/master/doc/img/devguide/fieldstring.png)     |
| FieldConfigColour     | Allows the entry of colour values.                                                              |  ![fieldcolour](https://github.com/robward-scisys/sldeditor/blob/master/doc/img/devguide/fieldcolour.png)     |
| FieldConfigEnum       | Allows the selection from a dropdown list.                                                      |    ![fieldenum](https://github.com/robward-scisys/sldeditor/blob/master/doc/img/devguide/fieldenum.png)   |
| FieldConfigBoolean    | Allows the entry of boolean values.                                                             |  ![fieldbool](https://github.com/robward-scisys/sldeditor/blob/master/doc/img/devguide/fieldbool.png)     |
| FieldConfigSlider     | Allows the entry of values via a slider                                                         |  ![fieldslider](https://github.com/robward-scisys/sldeditor/blob/master/doc/img/devguide/fieldslider.png)     |
| FieldConfigDouble     | Allows the entry of double values.                                                              |   ![fielddouble](https://github.com/robward-scisys/sldeditor/blob/master/doc/img/devguide/fielddouble.png)    |
| FieldConfigInteger    | Allows the entry of integer values.                                                             |    ![fieldinteger](https://github.com/robward-scisys/sldeditor/blob/master/doc/img/devguide/fieldinteger.png)   |
| FieldConfigFilename   | Allows the entry of filenames, click on the button to allow selection from a file dialog.       |    ![fieldfilename](https://github.com/robward-scisys/sldeditor/blob/master/doc/img/devguide/fieldfilename.png)   |
| FieldConfigTTF        | Allows the entry of TTF characters, click on the button to allow selection from dialog.         | ![fieldttf](https://github.com/robward-scisys/sldeditor/blob/master/doc/img/devguide/fieldttf.png)      |
| FieldConfigWKT        | Allows the entry of WKT strings, click on the button to present a dialog to enter a WKT string. |   ![fieldwkt](https://github.com/robward-scisys/sldeditor/blob/master/doc/img/devguide/fieldwkt.png)    |
| FieldConfigSymbolType | Allows the entry of symbol types                                                                |    ![fieldsymboltype](https://github.com/robward-scisys/sldeditor/blob/master/doc/img/devguide/fieldsymboltype.png)   |
| FieldConfigMarker     | Field that displays solid or no colour, just a blank panel.                                     |       |
| FieldConfigDate       | Allows the entry of date values.                                                                |       |
| FieldConfigTimePeriod | Allows the entry of time periods.                                                               |       |
| FieldConfigFunction| Allows the selection of functions.                                                               |       |
| FieldConfigGeometry| Allows the entry of geometries.                                                               |       |
| FieldConfigColourMap| Allows the configuration of a colour map.                                                               |       |
| FieldConfigBoundingBox| Allows the entry of a bounding box.                                                               |       |
| FieldConfigTransformation| Allows the entry of a render transformation.                                                               |       |
 
The FieldConfigSymbolType is special in that it is built up from configuration.  Which options are displayed depends on the vendor options supported by the symbol.
Standard SLD options are displayed in the main drop down list, vendor options appear as sub menus.

| Vendor Option                 | Config File                 |
|-------------------------------|-----------------------------|
| GeoServer ext:// shapes       | GeoServerExtShapeSymbol.xml |
| GeoServer windbarbs:// shapes | GeoServerWindBarbSymbol.xml |

## Vendor Option Panels

Vendor optional panels can be added detail panels and are displayed depending on the vendor options supported by the symbol.

| Type   | Factory                         | Class                                            |
|--------|---------------------------------|--------------------------------------------------|
| Fill   | VendorOptionFillFactory         | VOGeoServerRandomFill                            |
| Marker | VendorOptionMarkerSymbolFactory | VOGeoServerShapeSymbol, VOGeoServerWeatherSymbol |
| Text   | VendorOptionTextFactory         | VOGeoServerLabelling                             |