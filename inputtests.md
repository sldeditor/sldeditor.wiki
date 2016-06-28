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
