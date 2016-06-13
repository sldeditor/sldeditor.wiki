# Edit Panels

The SymbolizerDetailsPanel displays the panel for the selected item in the SLDTree.

![details](https://github.com/robward-scisys/sldeditor/blob/master/doc/img/devguide/details.png)

Which panel to display is determined by the contents of the following::

    /** The panel map. */
    private Map<String, List<PopulateDetailsInterface>> panelMap = new HashMap<String, List<PopulateDetailsInterface>>();

The data structure is populated::

    public SymbolizerDetailsPanel(List<RenderSymbolInterface> rendererList, SLDTreeUpdatedInterface sldTree)
    {
	    populateMap(EMPTY_PANEL_KEY, new EmptyPanel(functionManager));
	    populateMap(PointSymbolizerImpl.class.toString(), new PointSymbolizerDetails(functionManager));
	    populateMap(LineSymbolizerImpl.class.toString(), new LineSymbolizerDetails(functionManager));
	    populateMap(TextSymbolizerImpl.class.toString(), new TextSymbolizerDetails(functionManager));
	    populateMap(PolygonSymbolizerImpl.class.toString(), new PolygonSymbolizerDetails(functionManager));
	    populateMap(RasterSymbolizerImpl.class.toString(), new RasterSymbolizerDetails(functionManager));
	    populateMap(RuleImpl.class.toString(), new RuleDetails(functionManager));
	    populateMap(FeatureTypeStyleImpl.class.toString(), new FeatureTypeStyleDetails(functionManager));
	    populateMap(StyleImpl.class.toString(), new StyleDetails(functionManager));
	    populateMap(NamedLayerImpl.class.toString(), new NamedLayerDetails(functionManager));
	    populateMap(StyledLayerDescriptorImpl.class.toString(), new EmptyPanel(functionManager));
	    populateMap(StrokeImpl.class.toString(), new StrokeDetails(functionManager));
	    populateMap(FillImpl.class.toString(), new PointFillDetails(functionManager));
	    populateMap(FillImpl.class.toString(), new PolygonFillDetails(functionManager));
        ...
	

When an item is selected in the SLDTree it calls:

    /**
     * Gets the panel.
     *
     * @param parentClass the parent class
     * @param key the key
     * @return the panel
     */
    @Override
    public PopulateDetailsInterface getPanel(Class<?> parentClass, String key)

The correct panel can be determined using the following line:

    List<PopulateDetailsInterface> panelList = panelMap.get(key);

For example if an SLD rule was selected in the SLDTree then the RuleDetails panel will be displayed.

Whilst the mechanism works fine there is some additional work that needs to be done for Polygon and Point Fill classes.  To differentiate
between the 2 the parentClass parameter is used to determine the correct panel to display.

All the panels inherit from StandPanel which contains common data, e.g. name, description, unit of measurement.  Not all the panels use it.

The ui components displayed in these panels are read from XML configuration files in `se-app/src/main/resources/ui`

![panelconfig](https://github.com/robward-scisys/sldeditor/blob/master/doc/img/devguide/panelconfig.png)

The configuration files are:

| Class                    | Config File                 |
|--------------------------|-----------------------------|
| PointSymbolizerDetails   | Point.xml                   |
| LineSymbolizerDetails    | Line.xml                    |
| TextSymbolizerDetails    | Text.xml                    |
| PolygonSymbolizerDetails | Polygon.xml                 |
| RuleDetails              | Rule.xml                    |
| FeatureTypeStyleDetails  | FeatureTypeStyleDetails.xml |
| StyleDetails             | Style.xml                   |
| NamedLayerDetails        | Namedlayer.xml              |
| StrokeDetails            | Stroke.xml                  |
| PointFillDetails         | PointFill.xml               |
| PolygonFillDetails       | PolygonFill.xml             |
| RasterSymbolizerDetails  | Raster.xml                  |