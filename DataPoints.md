A DataPoint is a fact, a measure coming from a Sensor at a precise moment of time. Once multiple Datapoints are stored, it become a serie Datapoints, hence the timeseries reference. :-)

Posting multiple (up to 3 measurements) from the same payload is also available on _t6_. This feature is compatible with [Sensor Data Fusion, including all Preprocessors](Preprocessor-In-Data-Acquisition).
Unfortunately, mixing both [Signature & Encryption](Security-policy) + Multi measurements is known as a feature restriction and cannot be used.