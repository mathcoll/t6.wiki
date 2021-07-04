<img src="https://github.com/mathcoll/t6/blob/master/bin/faviconDescription/apple-touch-icon-120x120.png" alt="t6 logo" title="t6 logo" align="left" height="96" width="96"/>

# t6 - Connect real world Object to Digital Api
_t6_ is a "Data-first" IoT platform to connect physical Objects with time-series DB and perform Data Analysis.

## 6 main Resources
- [Object](Object)s that reprensent your physical devices.
- [Flow](Flow)s that contains a serie of measures.
- [Dashboard](Dashboard)s to visualize your important measures.
- [Snippet](Snippet)s inside Dashboards to graph your data.
- [Decision Rule](Decision-Rule)s to trigger actions based on rules.
- [Sources & Over The Air (OTA)](Source) to control your Objects.

The following image indicates how [Datapoints](Datapoints)s are going through the IoT platform:

<img src="https://github.com/mathcoll/t6/blob/master/public/img/m/t6.png" alt="t6 Main Process" title="t6 IoT platform" />


## 1 Preprocessor
Preprocessor aims to transform incoming datapoint before any other rule.
Preprocessor is having multiple layers in the following sequence:
* [The transormation layer](Preprocessor-Sensor-Data-Fusion#transformation-processors) and/or [validation layer](Preprocessor-Sensor-Data-Fusion#validation-processors) and/or [convertion layer](Preprocessor-Sensor-Data-Fusion#convert-processors) are consolidating the value based on combinable rules ;
* Then, [Sanitize processors](Preprocessor-Sensor-Data-Fusion#sanitize--processors) is making sure value is having the correct [Data-Types](Data-Types) ;
* And finally, [Sensor Data Fusion](Preprocessor-Sensor-Data-Fusion#sensor-data-fusion) is combining multiple tracks into one Primary [Flow](Flow) using algorithms ;

More details on [Preprocessor & Sensor Data Fusion](Preprocessor-Sensor-Data-Fusion).

## 2 Timeseries Db
This timeserie is the main storage of each Datapoints coming inito _t6_.
Every series in Database is having its own [Data-Types](Data-Types) according to the measurements you needs.

## (3) Optional InfluxData Cloud
An additional Data storage is available (as beta). The setting can be set directly on the [Flow](Flow) or from the Payload when adding new Datapoint.
More details on [InfluxData Cloud Storage](InfluxData-Cloud-Storage).

## 4 Rule Engine & Outputs
The concept behind Decision Rule is simply to trigger actions based on values. Several Rules can be triggered.
More details on [Decision Rule](Decision-Rule).

## 5 Data Analysis
_t6_ is mostly dedicated on Data. This tools provide the User details to summarize main characteristics from [Datapoints](Datapoints)s.
More details on [Exploratory Data Analysis](Exploratory-Data-Analysis-EDA).

