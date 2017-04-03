[WaterML 2.0][1] is an OGC standard and a profile of O&M. It is meant for the exchange of water monitoring data and contains both a conceptual model and an implementation in XML Schema. It is published in different parts: 
- Part 1: Timeseries
- Part 2: Ratings, Gaugings and Sections
- WaterML-WQ – an O&M and WaterML 2.0 profile for water quality data (1.0)

Functionality: 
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

WaterML could be applicable to registration objects related to ground water.

[1]: http://www.opengeospatial.org/standards/waterml 