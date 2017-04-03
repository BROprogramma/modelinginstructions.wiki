[Observations & Measurements][1] (OGC and ISO 19156:2011) is a general standard for the modeling and exchange of sensor data i.e. data obtained by observing some property of a feature of interest. This standard is relevant for a lot of BRO registration objects. 

O&M includes functionality for: 
- Describing observations, both in-situ and ex-situ. Observations in O & M are first-class citizens and can be described extensively (i.e. not just the resulting measurement values).
- Describing the subject of observations i.e. a property of the "feature of interest", the thing being observed. The ultimate feature of interest is often a very general thing you cannot observe completely (for example, 'the weather' or 'the ocean'. O&M accounts for this by distinguishing the 'proximate' from the 'ultimate' feature of interest. 
- Describing the thing making the observations ("sampling feature").
- Describing features involved in sampling when making observations. Sampling can be done once or at discrete points in time.
Describing specimens.
- Describing the observation procedure.
- Describing observation metadata.
- Modeling observations that are related to one another, e.g. one is derived from the other.
- Describing the results of observations. Different types of results can be recorded:
  - Results that are constant, i.e. they do not vary in space and time. Different data types are possible. 
  - Results that vary, i.e. the property is dependent on some parameter. For example, the length of a rail varies with temperature. 
  - Results that are coverages. If the results of the observation vary, and the variation is temporal or spatial, then the result value is a coverage.

[1]: http://portal.opengeospatial.org/files/?artifact_id=41579 