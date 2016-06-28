# How to write an input test
Input tests check to see if a SLD file is loaded into the SLD Editor application and the correct values are displayed in the fields.

To add a new input test, add a JUnit test to a file in `se-app/src/test/java/com/sleditor/test/sldcookbook`, e.g. `SLDCookbookPoint.java`

Add the following:
```java
    @Test
    public void test_name()
    {
        test.runTest( <resource folder> , <config file> );
    }
```

Where:
* `<resource folder>` is a folder in `se-app/src/test/resources`, e.g. `point`
* `<config file>` is a XML configuration file in the `test` folder of the above `<resource folder>`

The format of the `<config file>` is as follows:
```xml
<SldEditor_test testsldfile="line/sld/line_attributebasedline.sld">
    <PanelTests>
       ...
    </PanelTests>
    <PanelTests>
       ...
    </PanelTests>
</SldEditor_test>
```
The test is made up of one of more `<PanelTests>` elements.

### SLD File under test
The SLD file under test is specified by `<SldEditor_test testsldfile="">` and should appear in the `se-app/src/test/resources/` folder.

### Panel Tests
A panel test checks the values in the fields on a panel within the SLD Editor application against expected values.  Panels are displayed by clicking on the SLD structure tree in the application, these can be automated for testing purposes.

The format of the `<PanelTests>` element is as follows:
```xml
    <PanelTests>
       <Setup expectedPanel="">
           ...
       </Setup>
       <FieldTests>
           ...
       </FieldTests>
    </PanelTests>
</SldEditor_test>
```
#### Panel Tests - Setup
The `Setup` element configures which panel is displayed, as if the user has clicked on part of the SLD structure tree in the application, e.g.
```xml
        <Setup expectedPanel="<Panel Java class name>">
            <FeatureTypeStyle index="2"/>
            <Layer index="0"/>
            <Rule index="0"/>
            <Style index="0"/>
            <Symbolizer index="0"/>
            <SymbolizerDetail index="0"/>
        </Setup>
```
The child elements specify which branch of the tree structure to select by specifying the index number of each branch.  The following sections show how to configure setting up a panel.
The `expectedPanel` contains the Java class name of the panel class that is expected to be displayed if the configured panel is selected.

### Named Layer
To select the named layer use the following configuration:

![Named Layer](https://github.com/robward-scisys/sldeditor/blob/master/doc/img/devguide/testing/namedlayer.png)

```xml
        <Setup expectedPanel="com.sldeditor.ui.detail.NamedLayerDetails">
            <Layer index="0"/>
        </Setup>
```

### Style
To select the style use the following configuration:

![Style](https://github.com/robward-scisys/sldeditor/blob/master/doc/img/devguide/testing/style.png)

```xml
        <Setup expectedPanel="com.sldeditor.ui.detail.StyleDetails">
            <Layer index="0"/>
            <Style index="0"/>
        </Setup>
```

### Feature Type Style
To select the feature type style use the following configuration:

![Feature Type Style](https://github.com/robward-scisys/sldeditor/blob/master/doc/img/devguide/testing/featuretypestyle.png)

```xml
        <Setup expectedPanel="com.sldeditor.ui.detail.FeatureTypeStyleDetails">
            <Layer index="0"/>
            <Style index="0"/>
            <FeatureTypeStyle index="0"/>
        </Setup>
```

### Rule

Up to this point in the SLD structure there are usually only ever one named layer, style, etc.  To select the first rule in a SLD use:

![Rule 1](https://github.com/robward-scisys/sldeditor/blob/master/doc/img/devguide/testing/rule1.png)

```xml
        <Setup expectedPanel="com.sldeditor.ui.detail.RuleDetails">
            <Layer index="0"/>
            <Style index="0"/>
            <FeatureTypeStyle index="0"/>
            <Rule index="0"/>
        </Setup>
```

To select the second rule use the following configuration:<p>
![Rule 2](https://github.com/robward-scisys/sldeditor/blob/master/doc/img/devguide/testing/rule2.png)

```xml
        <Setup expectedPanel="com.sldeditor.ui.detail.RuleDetails">
            <Layer index="0"/>
            <Style index="0"/>
            <FeatureTypeStyle index="0"/>
            <Rule index="1"/>
        </Setup>
```

### Symbolizer
To select the symbolizer use the following configuration:

![Symbolizer](https://github.com/robward-scisys/sldeditor/blob/master/doc/img/devguide/testing/symbolizer.png)

```xml
        <Setup expectedPanel="com.sldeditor.ui.detail.SymbolizerDetails">
            <Layer index="0"/>
            <Style index="0"/>
            <FeatureTypeStyle index="0"/>
            <Rule index="1"/>
            <Symbolizer index="0"/>
        </Setup>
```

### Point Symbolizer Details
To check the point symbolizer details use the following configuration:

![Point Symbolizer Details](https://github.com/robward-scisys/sldeditor/blob/master/doc/img/devguide/testing/pointfill.png)

```xml
        <Setup expectedPanel="com.sldeditor.ui.detail.PointFillDetails">
            <Layer index="0"/>
            <Style index="0"/>
            <FeatureTypeStyle index="0"/>
            <Rule index="0"/>
            <Symbolizer index="0"/>
            <SymbolizerDetail index="0"/>
        </Setup>
```

### Line Symbolizer Details
To check the line symbolizer details use the following configuration:

![LineSymbolizer Details](https://github.com/robward-scisys/sldeditor/blob/master/doc/img/devguide/testing/linestroke.png)

```xml
        <Setup expectedPanel="com.sldeditor.ui.detail.StrokeDetails">
            <Layer index="0"/>
            <Style index="0"/>
            <FeatureTypeStyle index="0"/>
            <Rule index="0"/>
            <Symbolizer index="0"/>
            <SymbolizerDetail index="1"/>
        </Setup>
```
### Polygon Symbolizer Details

To check the polygon symbolizer fill details use the following configuration:

![Polygon Symbolizer Fill Details](https://github.com/robward-scisys/sldeditor/blob/master/doc/img/devguide/testing/polygonfill.png)
```xml
        <Setup expectedPanel="com.sldeditor.ui.detail.PolygonFillDetails">
            <Layer index="0"/>
            <Style index="0"/>
            <FeatureTypeStyle index="0"/>
            <Rule index="0"/>
            <Symbolizer index="0"/>
            <SymbolizerDetail index="0"/>
        </Setup>
```

To check the polygon symbolizer stroke details use the following configuration:

![Polygon Symbolizer Stroke Details](https://github.com/robward-scisys/sldeditor/blob/master/doc/img/devguide/testing/polygonstroke.png)

```xml
        <Setup expectedPanel="com.sldeditor.ui.detail.StrokeDetails">
            <Layer index="0"/>
            <Style index="0"/>
            <FeatureTypeStyle index="0"/>
            <Rule index="0"/>
            <Symbolizer index="0"/>
            <SymbolizerDetail index="1"/>
        </Setup>
```

## Test Values
The `FieldTests` element contains all the instructions to compare actual values against expected values, for example:

```xml
        <FieldTests>
            <LiteralString value="circle" field="SYMBOL_TYPE"/>
            <LiteralString value="#0033CC" field="FILL_COLOUR"/>
            <LiteralDouble value="16.0" field="SIZE"/>
            <LiteralDouble value="0.0" field="ANGLE"/>
            <Disabled field="GAP"/>
            <Disabled field="INITIAL_GAP"/>
            <LiteralDouble value="1.0" field="OPACITY"/>
        </FieldTests>
```

For XML elements the `field` attribute corresponds to the `FieldIdEnum` the values of which are [here](https://github.com/robward-scisys/sldeditor/blob/master/modules/application/src/main/java/com/sldeditor/common/xml/ui/FieldIdEnum.java).
### Field Values
The following values can be tested:
* String
`<LiteralString value="<expected value>" field="<field id>"/>`
* Double
`<LiteralDouble value="<expected value>" field="<field id>"/>`
* Integer
`<LiteralInt value="<expected value>" field="<field id>"/>`
* Boolean
`<LiteralBoolean value="<expected value>" field="<field id>"/>`
* Expressions
`<Expression expression="<expected expression>" field="<field id>"/>`
* Attribute
`<Attribute attribute="<expected attribute>" field="<field id>"/>`

### Field State
All fields are assumed to be enabled, so when checking for a value with `LiteralString` or `LiteralDouble` the field is check to see if it is enabled as well as comparing the value. To test whether a field is disabled use the following:<p>`<Disabled field="<fieldid>"/>`