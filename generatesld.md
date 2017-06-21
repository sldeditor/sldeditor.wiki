# Generate SLD
The SLD Editor application is able convert other symbology standards to SLD/YSLD, through the use of separate standalone applications. Each standalone application generates an intermediate file containing the contents of the imported symbology. The SLD Editor application is then able to display the imported symbology as SLD symbols.

The importing is performed by a standalone application so that the SLD Editor application will always build and is not dependent on having all the necessary licenses.

## Esri MXD Import

The Esri ArcGIS Desktop MXD importer requires the `arcobjects-10.5.0.jar` to be in the classpath, it is the user's responsibility to provide this.
An Esri ArcGIS Desktop valid license must be installed, it is the user's responsibility to provide this.

To ensure the importer builds correctly the ArcObjects jar must be placed in your local maven repository:

`cd modules\import\esri-mxd`<br>
`mvn validate`

## Build
To build:<br>
1. Navigate to the root source code folder:<br>
`cd C:\java\sldeditor`<br>

2. Then type:<br>
`cd modules\import`<br>
`mvn clean install`<br>

### Command Line
To run the Esri ArcGIS Desktop MXD importer from the command line:

1. Navigate to the root source code folder:<br>
`cd C:\java\sldeditor`<br>

2. Then type:<br>
`cd modules\import\bin`<br>
`generateSLD <Esri MXD file to import> <output folder> [SLD|YSLD]`
<br>
The import will read the MXD file and write the contents to the output folder in the format specified (SLD (default) or YSLD). **The generated symbols will overwrite any files of the same name with no warning.**

## NOTE
The folder containing the required dll must be on the system PATH and the 32bit Java in the ArcGIS Desktop installation must be used.<p>
Hence the `generateSLD.bat` batch file looks like this:<p>
`"%AGSDESKTOPJAVA%\java\jre\bin\java" -Xss2m -Xmx512m -Djava.library.path="%AGSDESKTOPJAVA%\bin" -classpath "%AGSDESKTOPJAVA%\java\lib\arcobjects.jar";ImportMXD.jar com.sldeditor.importdata.esri.ImportMXD %1 %INTERMEDIATE_FILE%`
<p>
When running Eclipse this approach does not work because it can not expand the environment variables passed to the virtual machine.
<br><p>
The Eclipse run/debug configuration for ImportMXD must hace the following VM arguments:<br>
`-Djava.library.path="C:\Program Files (x86)\ArcGIS\Desktop10.5\bin" -Xss2m -Xmx512m`<br>
<p>
The `%AGSDESKTOPJAVA%` environment variable has been expanded.<br>
<p>
The `-Xss2m -Xmx512m` is necessary so that the VM runs with enough memory.