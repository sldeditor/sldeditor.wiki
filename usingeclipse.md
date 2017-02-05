# Using Eclipse
The project is developed in Eclipse Neon.2, the set up procedure is:

Create a new workspace.

Select the _File->Import..._ menu option to display the following dialog:

![Import Project](https://github.com/robward-scisys/sldeditor/blob/master/doc/img/eclipse/import.png)

Then select _Maven->Existing Maven Projects_ as above and click _Next_.

This displays the following dialog:

![Empty source](https://github.com/robward-scisys/sldeditor/blob/master/doc/img/eclipse/empty%20source.png)

Click on the _Browse_ button to locate the root source directory.

The dialog should look as follows:

![Source folder](https://github.com/robward-scisys/sldeditor/blob/master/doc/img/eclipse/source.png)

Click on the _Finish_ button to complete the import of the project into Eclipse.

The project uses some code to encrypt GeoServer passwords that are stored in the config.properties file so they don't have to be typed in each time. However with a brand new Eclipse installation this causes errors.

![Build errors](https://github.com/robward-scisys/sldeditor/blob/master/doc/img/eclipse/errors.png)

The fix is found in the Eclipse Preferences dialog, not the project properties dialog.
So on the following OS select the following menu option:
* MacOS select Eclipse->Preferences...
* Linux choose Window->Preferences...
* Windows choose Window->Preferences...

Go to the _Java->Complier->Errors/Warnings_ section.

Scroll down to the _Deprecated and Restricted API_ and if it looks like this:

![Disable errors](https://github.com/robward-scisys/sldeditor/blob/master/doc/img/eclipse/disable%20errors.png)

Set the dropdown to any option other than _Errors_ and recompile the code.

The only other issues to note are:
* If the source code is built using Maven outside of Eclipse then to Debug the application Eclipse do a Project->Clean and recompile the project.
* If any code is changed in an unit/integration tests the project needs to be built outside Eclipse using Maven. Then inside Eclipse clean the project and recompile it and the unit test can be run using JUnit. 