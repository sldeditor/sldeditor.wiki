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

![group](/uploads/79f70b4b0dae30634e307157771e5656/group.png)

It is also possible for them to have a check box which enables/disables all the fields in the group.

![groupoptional](/uploads/c497633a0f6c773f4061b916ad0ec627/groupoptional.png)

The multi option component provides a mutually exclusive option, it is made up of a combo box and card layout panel.  Whatever the option selected, the corresponding panel is displayed below. 

![multioption](/uploads/bca1d88ac87d7d5737f0d3bb91187079/multioption.png)

The relationship between the classes is:

![fields](/uploads/404843e8164ef99fedaa63208350c04a/fields.png)

| Class                 | Description                                                                                     | Image |
|-----------------------|-------------------------------------------------------------------------------------------------|-------|
| FieldConfigString     | Allows the entry of strings.                                                                    |  ![fieldstring](/uploads/36b6dfce06d9669454fd51990f881eb8/fieldstring.png)     |
| FieldConfigColour     | Allows the entry of colour values.                                                              |  ![fieldcolour](/uploads/e060b8ca9cad448ea9761e8b72d46628/fieldcolour.png)     |
| FieldConfigEnum       | Allows the selection from a dropdown list.                                                      |    ![fieldenum](/uploads/755febbf4ebc5e90de248c80e2c71217/fieldenum.png)   |
| FieldConfigBoolean    | Allows the entry of boolean values.                                                             |  ![fieldbool](/uploads/101b5d750b4de3a56cd85f6c0e0102d0/fieldbool.png)     |
| FieldConfigSlider     | Allows the entry of values via a slider                                                         |  ![fieldslider](/uploads/3e833ff512a3e5649a3c5959039efc2d/fieldslider.png)     |
| FieldConfigDouble     | Allows the entry of double values.                                                              |   ![fielddouble](/uploads/0102e8a4b71593a04070b28654a679ef/fielddouble.png)    |
| FieldConfigInteger    | Allows the entry of integer values.                                                             |    ![fieldinteger](/uploads/36b31019a53db41167fcc390c5c37134/fieldinteger.png)   |
| FieldConfigFilename   | Allows the entry of filenames, click on the button to allow selection from a file dialog.       |    ![fieldfilename](/uploads/7757d72a337a490488cfbb0e278d9162/fieldfilename.png)   |
| FieldConfigTTF        | Allows the entry of TTF characters, click on the button to allow selection from dialog.         | ![fieldttf](/uploads/54393692892883e065fe81afa42f0edf/fieldttf.png)      |
| FieldConfigWKT        | Allows the entry of WKT strings, click on the button to present a dialog to enter a WKT string. |   ![fieldwkt](/uploads/0b6b5aad41069a9756fd4031dd4b01a5/fieldwkt.png)    |
| FieldConfigSymbolType | Allows the entry of symbol types                                                                |    ![fieldsymboltype](/uploads/9a457a244274d8396663c3f4d54e2801/fieldsymboltype.png)   |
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