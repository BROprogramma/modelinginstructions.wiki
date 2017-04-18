The INSPIRE theme [Elevation][1] allows the description of the Earth‘s morphology. The Elevation data theme includes digital elevation models for land, ice and ocean surfaces both for terrestrial elevation and bathymetry, as well as shorelines.

Functionality: 
- Providing an elevation property with reference to a specified origin (vertical reference or datum). This property may be height (when the value is measured opposite to the gravity field of the Earth) or depth (when the value is measured in the direction of the gravity field).
- Describing either a digital terrain model (bare surface of land or sea floor) or a digital surface model (including the heights of the objects present on the surface (e.g. vegetation, man-made objects). 
- Three spatial representation methods: grid, vector and triangulated irregular network (TIN).
- The vector model includes functionality for describing spot elevations, contour lines, and break lines, including 2.5D geometry and indicating the type of elevation. 
- Functionality for the Grid model (raster) is provided by [ISO19123][2].
- Homogeneous elevation grid coverages can be combined (by reference) so that they build a new elevation coverage.

[1]: http://inspire.ec.europa.eu/id/document/tg/el
[2]: https://github.com/BROprogramma/modelinginstructions/wiki/Coverages