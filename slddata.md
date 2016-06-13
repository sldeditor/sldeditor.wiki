# SLDData Data Structure

SLD symbols are passed around the application using classes that implement the SLDDataInterface::

  `public class SLDData implements SLDDataInterface`

and has the following relationships:

![slddata](https://github.com/robward-scisys/sldeditor/blob/master/doc/img/devguide/slddata.png)

The SLDData class defines the following:

| Class                         | Description                                                                                                      |
|-------------------------------|------------------------------------------------------------------------------------------------------------------|
| GeoServerConnection           | Connection details for GeoServer if style resides in a GeoServer instance.                                       |
| StyleWrapper                  | For a GeoServer style, contains the workspace and style name.,For file based styles contains the style filename. |
| VersionData                   | The vendor options the style supports.                                                                           |
| DataSourceFieldInterface      | List of fields in the connected data source.                                                                     |
| DataSourcePropertiesInterface | Connection properties of the connected data source.                                                              |
| EnvVar                        | .List of environment variables used by the style                                                                 |

All these details are read and written to/from SLD Editor workspace files.  If the SLD file is read directly then some of the data can be populated and the rest can be updated within the application later.
For example if a file is read from GeoServer then the GeoServerConnection and StyleWrapper can be populated, the data source fields connection properties will not be known.
