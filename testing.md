# Testing

There are several suites of tests in the project.

## Unit Tests

Unit tests are run automatically by typing the following::

`mvn install`

## Integration Tests
Integration tests are run by typing the following::

`mvn install -P IntegrationTests`

There are two types of tests::
- Loading an SLD file into the editor application and comparing the values in the fields against expected results.
- Loading an SLD file into the editor application, changing values and comparing the generated SLD xml against expected results.
