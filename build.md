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

## Esri MXD Import

The SLD Editor application is able convert other symbology standards to SLD, through the use of separate standalone applications. Each standalone application generates an intermediate file containing the contents of the imported symbology. The SLD Editor application is then able to display the imported symbology as SLD symbols.

The importing is performed by a standalone application so that the SLD Editor application will always build and is not dependent on having all the necessary licenses.

The Esri ArcGIS Desktop MXD importer requires the `arcobjects-10.3.1.jar` to be in the classpath, it is the user's responsibility to provide this.
An Esri ArcGIS Desktop valid license must be installed, it is the user's responsibility to provide this.

To ensure the importer builds correctly the ArcObjects jar must be placed in your local maven repository:
`mvn validate`

To build:<br>
1. Navigate to the root source code folder:<br>
`cd C:\java\sldeditor\trunk`<br>

2. Then type:<br>
`cd modules\import\esri-mxd`<br>
`mvn clean install'<br>

### Command Line
To run the Esri ArcGIS Desktop MXD importer from the command line:

1. Navigate to the root source code folder:<br>
`cd C:\java\sldeditor\trunk`<br>

2. Then type:<br>
`cd bin`<br>
`importMXD <Esri MXD file to import> <intermediate output file> [-overwrite]`
<br>
The import will read the MXD file and write the contents to the intermediate output file which has a .json file extension. The -overwrite option is required to overwrite the intermediate output file if it already exists. If the intermediate output file already exists and no -overwrite option is specified the importing stops.

### GUI
To run the Esri ArcGIS Desktop MXD importer with a GUI:

1. Navigate to the root source code folder:<br>
`cd C:\java\sldeditor\trunk`<br>
2. Then type:<br>
`cd bin`<br>
`importMXDGUI.bat`<br>

A dialog is displayed allowing the input Esri MXD file and the intermediate output file to be specified.

# NOTE
The folder containing the required dll must be on the system PATH and the 32bit Java in the ArcGIS Desktop installation must be used.<p>
Hence the `importMXDGUI.bat` batch file looks like this:<p>
`"%AGSDESKTOPJAVA%"\java\jre\bin\java -Xss2m -Xmx512m -Djava.library.path="%AGSDESKTOPJAVA%\bin" -classpath "%AGSDESKTOPJAVA%\java\lib\arcobjects.jar";ImportMXD.jar com.sldeditor.importdata.esri.ImportMXD`
<p>
When running Eclipse this approach does not work because it can not expand the environment variables passed to the virtual machine.
<br><p>
The Eclipse run/debug configuration for ImportMXD must hace the following VM arguments:<br>
`-Djava.library.path="C:\Program Files (x86)\ArcGIS\Desktop10.3\bin" -Xss2m -Xmx512m`<br>
<p>
The `%AGSDESKTOPJAVA%` environment variable has been expanded.<br>
<p>
The `-Xss2m -Xmx512m` is necessary so that the VM runs with enough memory.
