# Selected Symbol

The *SelectedSymbol* class is responsible for:

- Add new items to current symbol, e.g. rule, symbolizer, style, feature type style etc.
- Remove items from current symbol, e.g. rule, symbolizer, style, feature type style etc.
- Replace items in current symbol, e.g. rule, symbolizer, style, feature type style etc.
- Setting the currently selected item, e.g. rule, symbolizer, style, feature type style etc.

The class is populated when a SLD symbol is loaded into the application.

When a user clicks on an item in the SLD symbol tree it is reflected in *SelectedSymbol*.  So for example if it was the 2nd symbolizer of the 3rd rule that is what will be recorded.

This data informs the:
- ui detail panels which rule/symbolizer/style to display in the fields
- renderer which part of the symbol to draw
