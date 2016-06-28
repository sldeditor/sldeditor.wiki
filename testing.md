# Testing

There are several suites of tests in the project.

## Unit Tests

Unit tests are run automatically by typing the following:

`mvn install`

The unit tests are JUnit tests and typically test one class in isolation.  Any classes required to support the class under test are typically passed in, by confirming to known interfaces.

The units test are found in the folder : `se-app/src/test/java/com/sldeditor/test/unit`

## Integration Tests
Integration tests are run by typing the following:

`mvn install -P IntegrationTests`

There are two types of tests:
* Input Tests
* Output tests

## Input Tests
Input tests involve loading an SLD file into the editor application and comparing the values in the fields against expected results, stored in an XML file.

[How to write an input test](inputtests)

## Output Tests
Output tests involve loading an SLD file into the editor application, changing values, and comparing the generated SLD xml against expected results, stored in an XML file.

[How to write an output test](outputtests)
