# Localisation

The application is set up to support multiple languages, currently only English is supported.  Almost all text is localised that appears in the the user interface, whether it is set by the code or from a configuration file.

The `com.sldeditor.common.localisation.Localisation` class should be called to get a localised text string.

Localisation is implemented as resource bundles, the root folder for the localised text is  `se-app/src/main/resources/i18n`.
Underneath is a folder for each of the top level folders in the source tree containing all the package's classes.

Calls are made to`getString()` supplying a class name and a string identifier.  Based on the class name the correspondingly named resource bundle is located within a top level folder based on the top level package the class is in.

For example:

| Class | `src/main/resource/i18n` folder| Resource Bundle |
|--------|-----------------------------------------|------------------------|
| `com.sldeditor.ui.preferences.PrefPanel` | ui     | PrefPanel_en_UK.properties |
| `com.sldeditor.datasource.config.DataSourceAttributeModel` | datasource    |DataSourceAttributeModel_en_UK.properties |
| `com.sldeditor.tool.legend.LegendTool`  | tool     |LegendTool_en_UK.properties |

There is a special case, if the string identifier starts with `common.` it appears in the `se-app/src/main/resources/i18n/sldeditor/SLDEditor_en_UK.properties`resource bundle, the idea being to collect all the common strings in one place.

A couple of resource bundle files exist (e.g. WKTDetails_en_UK.properties) but do not contain any string identifiers, this is needed because the panel configuration file (`se-app/src/main/resources/ui/symboltype/WKT.xml`) specifies the localisation file but does not contain any localised strings.