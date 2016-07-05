# Add a New Field

The following guide shows how a field can be added to a panel to allow the value to be edited.

## Update `FieldIdEnum`
The [`FieldIdEnum`](fieldid) uniquely identifies a field on a panel, if the `FieldIdEnum` does not exist then, it needs to be added to `src/main/resources/xsd/fieldid.xsd`.

After adding it clean the build to force maven to regenerate the `FieldIdEnum.java` file:

`mvn clean install`

## Update Panel Details Configuration File

To make the field appear on a panel the correct [edit panel configuration file] (editpanels) needs to be updated.  These reside in `src/main/resources/ui`

Add the field configuration.

If the application is built the field should be visible on the panel in the application although not connected up.

## Populate Field with Data

The Java panel details class that corresponds to the panel configuration file edited in the section needs to be updated.  All panel details class inherit from the `com.sldeditor.ui.iface.PopulateDetailsInterface` and the code to populate the new field must be added to the following method:
```java
    /* (non-Javadoc)
     * @see com.sldeditor.ui.iface.PopulateDetailsInterface#populate(com.sldeditor.ui.detail.selectedsymbol.SelectedSymbol)
     */
    @Override
    public void populate(SelectedSymbol selectedSymbol)
```
The data should be read from the GeoTools SLD object and then populated using the newly added `FieldIdEnum`:
```java
  Expression expGap = graphicStroke.getGap();

  // fieldConfigVisitor.populateField(<FieldIdEnum value>, expGap);

  fieldConfigVisitor.populateField(FieldIdEnum.STROKE_SYMBOL_GAP, expGap);
```
## Retrieving Data From Field

The same panel details class edited above inherits from `com.sldeditor.ui.iface.UpdateSymbolInterface`, the `dataChanged` method needs to be populated, although often it makes a call to `updateSymbol`.

```java
    /* (non-Javadoc)
     * @see com.sldeditor.ui.iface.UpdateSymbolInterface#dataChanged()
     */
    @Override
    public void dataChanged(FieldId changedField)
```

The data is read from the field in the panel as follows:
```java
   // Expression gap = fieldConfigVisitor.getExpression(<FieldIdEnum value>);
   Expression gap = fieldConfigVisitor.getExpression(FieldIdEnum.STROKE_SYMBOL_GAP);
```
The expression can then be set in the corresponding GeoTools SLD object.
## Testing
The integration tests needs to be updated, either by creating a new test of adding to an existing on.