In this section, we will describe how to impelemnt a new measure which will be deployed on the measure platform.

A SMM Measure is a small and independent software component which allows retrieving or calculates Measurement. The implementation of a measure is based on a library developed in parallel of the Measure Platform: the “SMMMeasureApi”.

A direct Measure is used to collect data in physical world. This kind of measure can be executed on Platform Side on Client Side. To define a Direct Measure, the IDirectMeasure has to be implemented. This interface will be called by the Measure Platform to retrieve the measurements.

A Derived measure is used to define a combined measure which will calculate new measurements using one or more measurements stored on measure platform. To define a Direct Measure, the IDerivedMeasure has to be implemented. 

