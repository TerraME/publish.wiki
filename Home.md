# Visual Tests

This document describes the visual tests for publish package. It uses some applications available within the package, therefore create them before executing the tests.


| Test procedure | Expected results |
| --------|---------|
|Open Brazil application | An initial pop-up with the description of the application will be shown.|
|Press Ok | Brazil application will be shown with three boxes in the left side. From top to bottom, the first one has two Layers, states and biomes. Biomes will be selected, with a blue box around it. There is one checkbox for each Layer, and there is no intersection between the checkbox and the layer name or the box around the selected layer. The description of biomes is shown in the second box. A legend with each of the six biomes is shown in a third box. In the map, the biomes will be shown with the same colors as defined in the legend. The states are also shown.|
| Uncheck Layer Biomes| The biomes will no longer be shown. Only the states now are shown in yellow.|
| Click in States| The Second box will be updated to the description of states and the legend will have only one value: yellow.|
|Uncheck Layer States| No additional map will be shown on top of Google Maps data.|
