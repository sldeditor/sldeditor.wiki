# Expressions / Functions /Filters
The heart of the application and there are subtle differences although they are configured similar ways.

An expression can be:
- Hardcoded value, a literal
- Attribute/property of a data source, the field name within a data source
- Function, e.g math functions, string operations, categorisation, geometry functions etc.

Expressions are represented as objects which are transformed into XML.

A filter is a logical operation, e.g. AND, OR or NOT, with inputs being expressions above and the result being a true/false. Filter objects ultimately end up as a CQL string.

The application tries to restrict the choices in the expression/filter panels where possible to a data type.  If the user decides to set an expression for the stroke line width then any functions available to be selected must return a double, integer value.  Attribute fields will also be restricted to fields of type double, integer.  It does not prevent other types being used if the appropriate conversion function (e.g. stringtoint) is used.

There is not currently no capability for an advanced user to enter the CQL/XML directly into a text field, it is all configured through the user interface.  Currently the parsing of expressions/filters is all or nothing, if an error exists in input expression/filter the application can not display the correctly configured expressions because the GeoTools parser does not support this.