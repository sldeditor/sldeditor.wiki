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