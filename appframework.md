## Application Framework

The main application class is SLDEditor, the user interface is structured as follows:

![Application Framework](https://github.com/robward-scisys/sldeditor/blob/master/doc/img/devguide/application.png)

Files are loaded into the application using the FileSystemExtension via tree structure representing the file system.

SLD symbols are viewed/edited in the panels displayed in the SLDEditorUIPanels panel.

The SLDEditor class inherits the following::

  `public class SLDEditor extends JPanel implements SLDEditorInterface, LoadSLDInterface`

The SLDDataInterface objects represent one or more SLD files to be viewed/edited and are passed from the FileSystemExtension to SLDEditorUIPanels.
The LoadSLDInterface contains the method which loads one or more SLDs into SLDEditorUIPanels.