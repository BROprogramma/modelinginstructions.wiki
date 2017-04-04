[WaterML 2.0][1] is an OGC standard and a profile of O&M. It is meant for the exchange of water monitoring data and contains both a conceptual model and an implementation in XML Schema. It is published in different parts: 
- [Part 1: Timeseries[[2]
- [Part 2: Ratings, Gaugings and Sections][3]
- [Part 3: Surface hydrology features][4] (candidate standard)
- Part 4: GroundwaterML (in development)
- [WaterML-WQ – an O&M and WaterML 2.0 profile for water quality data (1.0)][5] (best practice)

# Functionality Part 1 Timeseries: 
- The representation of hydrological observations data with a specific focus on time series structures i.e. arrays of measurements taken over time.
- Communicating the semantics of hydrological time series data; 
- Description of time series resulting from direct observations i.e. raw data.
- Description of processed data, such as forecasts and derived results.
- Ability to capture information relating to the provenance of a time series (i.e. how the
time series was created). 
- Current version only supports in-situ fixed (regularly repeated) or manual observations. `
- Support for synthesis e.g. cumulative time series (i.e. each value is added to the last so the value represents the total of a value since accumulation began), average values, total values.
- Metadata of time series and individual values can be recorded.
- Grouping of observations and/or sampling features with metadata into collections.

WaterML part 1 Timeseries could be applicable to registration objects related to ground water.

= Functionality Part 2 Ratings, Gaugings and Sections
- Modeling of conversion tables, or conversion curves, that are used for the conversion of
related hydrological phenomenon.
- Describing gauging observations – the observations performed to develop conversion table
relationships.
- Describing cross sections - survey observations made of the geometric structure of features,
such as river channels, storages etc.


[1]: http://www.opengeospatial.org/standards/waterml 
[2]: https://portal.opengeospatial.org/files/?artifact_id=57222
[3]: http://docs.opengeospatial.org/is/15-018r2/15-018r2.html
[4]: https://portal.opengeospatial.org/files/?artifact_id=72353&version=3
[5]: http://docs.opengeospatial.org/bp/14-003/14-003.html