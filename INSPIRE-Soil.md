[INSPIRE Soil][1] concerns the upper part of the earth's crust. Base standards used in the Soil data specification are [O&M][2], [ISO 19123 Coverages][3], and [ISO 28258 Soil Quality][4] (also called SoilML). INSPIRE Soil and ISO 28258 were developed simultaneously. The scope of ISO 28258 is broader, but the standards are similar and can be mapped to each other. 

Functionality: 
- Modeling soil maps with soil bodies (map features i.e. delineated areas on the earth‘s surface determined on the basis of certain soil characteristics). Soil bodies include how much area within them is covered by each of the soils in the area, expressed as a range of percentages.
- Describing soil profiles, horizons and layers. INSPIRE Soil allows the distinction between 'observed soil profiles' i.e. profiles based on actual sampling at a location, and 'derived soil profiles' which are derived from one or more observed profiles. 
- Linking soil bodies and soil profiles.
- Classifying horizons and layers according to wellknown classification systems (e.g. FAO) or own systems.
- Description of any soil properties as parameters (i.e. soft typed: the soil properties are not defined in the information model).
- Describing particle size fraction.
- Describing soil sites and soil plots i.e. the places where soil is surveyed and recording metadata of the survey.
- Recording information on soil conditions and properties (singular or series).
- Recording measurements of the soil at a specific place and time i.e. soil monitoring. Note that this is only basic functionality; there are no explicit constructs foreseen related to soil monitoring. Monitoring, considered as the repeated observation of one or more soil characteristics over time, can be implemented through the use of the various time/date attributes of the objects of the model.
- Combining soil data with other data. 
- The interchange of soil thematic maps as continuous phenomena (i.e. coverages).
- There are no explicit constructs for soil contamination data in the Model. Contamination is implicitly included by the possibility of specifying contamination parameters for sites, profiles and profile elements.

INSPIRE Soil could be relevant for BRO registration objects Booronderzoek, Profielonderzoek, Bodemkaart van Nederland, and GeoTOP (not in tranche 2).

[1]: http://inspire.ec.europa.eu/id/document/tg/so
[2]: https://github.com/BROprogramma/modelinginstructions/wiki/O&M
[3]: https://github.com/BROprogramma/modelinginstructions/wiki/Coverages
[4]: https://github.com/BROprogramma/modelinginstructions/wiki/SoilML