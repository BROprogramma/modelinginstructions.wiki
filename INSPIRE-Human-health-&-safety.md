INSPIRE [Human health & safety][1] is about statistical health data but also related environmental data. Groundwater quality data is also part of this. 

The relevant part for the BRO is a module to address environmental health determinants. 

Functionality includes: 
- Expressing raw measurement data related to health. INSPIRE Human health & safety uses the ISO 19103 model for measures and units of measure. Environmental health determinant measurements as defined by this INSPIRE theme have a location, type, and measurement time and of course a value and unit of measure. However, for BRO data it is preferred to use O&M which is more extensive than what is available in ISO 19103. 
- There is a specific class to express the concentration of some component in, among other things, ground water. Ground water components can be described using the EIONET codelist at http://dd.eionet.europa.eu/datasets/2916. 
- Health determinant measurement data can be represented as aggregated values reported on statistical units. The statistical aggregation method can be specified.
- Health determinant measurement data can be represented as a coverage resulting from the interpolation of raw measurement data. However, this functionality is not provided by this INSPIRE theme specifically. It refers to "Annex I section 6" for classes for representing coverages but it is unclear which document is actually referenced. [todo Linda find out]

[1]: http://inspire.ec.europa.eu/Themes/119/2892