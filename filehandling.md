# File System

The contents of the file system tree is handled by the `FileSystemExtension` class.

There are two types of items that appear in the file system tree:
- Folders/files
- GeoServer items

![filehandler](https://github.com/robward-scisys/sldeditor/blob/master/doc/img/devguide/filehandler.png)

The controlling class of a type of file types is inherited from `FileSystemInterface`.

![FileSystemInterface](https://github.com/robward-scisys/sldeditor/blob/master/doc/img/devguide/FileSystemInterface.png)

The `FileSystemInput` and `GeoServerInput` classes are responsible for populating the tree structure with the correct tree nodes.  The tree nodes are DefaultMutableTreeNode objects that support the`NodeInterface`.  The tree nodes display their information and by calling their reference back to their creating `FileSystemInterface` object can inform the tool manager on what tools to display and where possible load the SLD symbol.  To do this a `SelectedFiles` object is populated which contains a list of selected files and a flag indicating whether the files are SLD symbols or data sources (e.g. shape files, raster tif files).

## File Handling
The controlling class is `FileSystemInput`, initially it populates any root drive letters/folders.  On expansion of a folder the sub-folders are read and displayed.

The tree nodes created are always `FileTreeNode` objects which can represent a folder or a file.  Classes derived from the `FileHandlerInterface` handle the different file types and file extensions supported.

## GeoServer File Handling

The different GeoServer tree nodes are:
![geoserver_nodes](https://github.com/robward-scisys/sldeditor/blob/master/doc/img/devguide/geoserver_nodes.png)

By clicking on each node the tools react accordingly.