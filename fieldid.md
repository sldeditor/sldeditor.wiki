# Field Identification

A field is uniquely identified by::

- Name of details panel class
- Field identifier - FieldIdEnum

FieldIdEnum is defined in `se-common/src/main/resources/xsd/fieldid.xsd` which in turn using the JAXB xjc generator creates FieldIdEnum.java.

As detail panels are read from configuration the GraphicPanelFieldManager class is populated with details of:
- Panel class names
- Field id

When running integration tests that read/set the values of fields the GraphicPanelFieldManager class is used to retrieve the field object.
