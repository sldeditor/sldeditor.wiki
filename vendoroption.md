# Vendor Option

Vendor options are extensions to the SLD standard.  Vendor options are defined in the SLD Editor application as vendor option types which represent a
software package and minimum and maximum version numbers the vendor option is valid for.

![vendoroption](https://github.com/robward-scisys/sldeditor/blob/master/doc/img/devguide/vendoroption.png)

The SLD Editor application contains a library of vendor options that it supports.  Within the SLD being editor the user selects the 
software package version being targeted and this determines which vendor options are supported.

The user interface panels are configured by defining which version of the software package they are supported in::

`  <PanelConfig vendorOption="com.sldeditor.common.vendoroption.GeoServerVendorOption" start="2.4.2" end="2.8.0" ...`

If no *vendorOption* attribute is present then it is assumed that the ui panel has a vendor option of *NoVendorOption* and there will be displayed at all times.

| Attribute    | Description                                                                                                                           | Optional |
|--------------|---------------------------------------------------------------------------------------------------------------------------------------|----------|
| `vendorOption` | Full Java class name of vendor option class.                                                                                          | No       |
| `start`        | Earliest software version that this vendor option is supported.,If the attribute is missing the version is assumed to be 0.0.0        | Yes      |
| `end`          | Latest software version that this vendor option is supported.,If the attribute is missing the version is assumed to be in the future. | Yes      |

![versions](https://github.com/robward-scisys/sldeditor/blob/master/doc/img/devguide/versions.png)

As can be seen from the diagram above the GeoServerLabel vendor option was first implemented in version 2.4.1,  if the user selects the following
version these are the vendor options that will be displayed:

| Version | Supported Vendor Options            |
|---------|-------------------------------------|
| 2.4.0   | None                                |
| 2.4.1   | GeoServerLabel                      |
| 2.4.2   | GeoServerLabel, GeoServerRandomFill |
| 2.8.0   | GeoServerLabel, GeoServerRandomFill |
| 2.8.1   | GeoServerLabel, GeoServerRandomFill |
| 2.8.2   | GeoServerLabel, GeoServerRandomFill |

A software package must implement the VendorOptionTypeInterface, the SLD Editor supports the following:

| Class                 | Description                       |
|-----------------------|-----------------------------------|
| NoVendorOption        | Strict SLD with no vendor options |
| GeoServerVendorOption | GeoServer vendor options          |