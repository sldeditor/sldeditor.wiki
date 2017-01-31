# Build SLD Editor Locally
To build the SLD Editor application the following tools are needed:

* Apache Maven 3.3.3 or later
* Java 8 JDK

https://github.com/robward-scisys/sldeditor.git

Checkout the application using git (a new directory `sldeditor` will be created):

`git clone https://github.com/robward-scisys/sldeditor.git`<br>

This will create a sldeditor directory that contains the source code for this project<br>
`cd sldeditor`<br>
`mvn clean install`

The application is built into a single executable jar file located in:<br>
`bin\SLDEditor.jar`<br>

Double click it or run it from the command line.

It has the following command line options:<br>
`SLDEditor.jar -extension.file.folder=<folder to start up in>`

# Continuous Integration
On GitHub the build is handled by [Travis CI](https://travis-ci.org/robward-scisys/sldeditor) and is kicked off when files are pushed to the repository.

The build status of the master branch is shown on the README.md file.

## Code Coverage
As part of the maven build Jacoco is used to generate code coverage statistics and at the end of the build they are uploaded to [Coveralls.io](https://coveralls.io/github/robward-scisys/sldeditor).

The code coverage statistics of the master branch is shown on the README.md file.

# Maven Dependencies
To determine whether the project dependencies are upto date, run the following:

`mvn versions:display-dependency-updates`
