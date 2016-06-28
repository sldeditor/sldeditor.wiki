# Build SLD Editor
To build the SLD Editor application the following tools are needed:

* Apache Maven 3.3.3 or later
* Java 8 JDK

https://github.com/robward-scisys/sldeditor.git

Checkout sldeditor using git (a new directory “sldeditor” will be created):

`git clone https://github.com/robward-scisys/sldeditor.git`<br>

This will create a sldeditor directory that contains the source code for this project<br>
`cd sldeditor`<br>
`mvn clean install`

The application is built into a single executable jar file located in:<br>
`bin\SLDEditor.jar`<br>

Double click it or run it from the command line.

It has the following command line options:<br>
`SLDEditor.jar -extension.file.folder=<folder to start up in>`

