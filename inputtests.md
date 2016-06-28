# How to write an input test
Input tests check to see if a SLD file is loaded into the SLD Editor application and the correct values are displayed in the fields.

Add a JUnit test to a file in `se-app/src/test/java/com.sleditor.test/sldcookbook`, e.g. `SLDCookbookPoint.java`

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
The `Setup` element configures which panel is displayed, as if the user has clicked on part of the SLD structure tree in the application.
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

### Named Layer

![Named Layer](https://github.com/robward-scisys/sldeditor/blob/master/doc/img/devguide/testing/namedlayer.png)

```xml
        <Setup expectedPanel="com.sldeditor.ui.detail.NamedLayerDetails">
            <Layer index="0"/>
        </Setup>
```

### Style
![Style](https://github.com/robward-scisys/sldeditor/blob/master/doc/img/devguide/testing/style.png)

```xml
        <Setup expectedPanel="com.sldeditor.ui.detail.StyleDetails">
            <Layer index="0"/>
            <Style index="0"/>
        </Setup>
```

### Feature Type Styles
![Feature Type Style](https://github.com/robward-scisys/sldeditor/blob/master/doc/img/devguide/testing/featuretypestyle.png)

```xml
        <Setup expectedPanel="com.sldeditor.ui.detail.FeatureTypeStyleDetails">
            <Layer index="0"/>
            <Style index="0"/>
            <FeatureTypeStyle index="0"/>
        </Setup>
```

### Rule
![Rule 1](https://github.com/robward-scisys/sldeditor/blob/master/doc/img/devguide/testing/rule1.png)

```xml
        <Setup expectedPanel="com.sldeditor.ui.detail.RuleDetails">
            <Layer index="0"/>
            <Style index="0"/>
            <FeatureTypeStyle index="0"/>
            <Rule index="0"/>
        </Setup>
```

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
