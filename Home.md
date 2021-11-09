<img src="https://github.com/mathcoll/t6/blob/master/bin/faviconDescription/apple-touch-icon-120x120.png" alt="t6 logo" title="t6 logo" align="left" height="96" width="96"/>

# t6 - Connect real world Object to Digital Api
_t6_ is a "Data-first" IoT platform to connect physical Objects with time-series DB and perform Data Analysis.

## 6 main Resources
- [Object](Object)s that reprensent your physical devices.
- [Flow](Flow)s that contains a serie of measures and customize signature + encryption.
- [Dashboard](Dashboard)s to visualize your important measures.
- [Snippet](Snippet)s inside Dashboards to visualize and graph your data measures.
- [Decision Rule](Decision-Rule)s to trigger actions based on rules.
- [Sources & Over The Air (OTA)](Source) to control your physical Objects.

The following image indicates how [Datapoints](Datapoints) are going through the IoT platform:

<img src="https://github.com/mathcoll/t6/blob/master/public/img/m/t6.png" alt="t6 Main Process" title="t6 IoT platform" />


## 1 Preprocessor during Data-Acquisition
Preprocessor aims to transform incoming [Datapoints](Datapoints) before any other rules.
Preprocessor is having multiple layers in the following sequence:
* [The transormation layer](Data-Acquisition#transformation-processors) and/or [validation layer](Data-Acquisition#validation-processors) and/or [convertion layer](Data-Acquisition#convertion-processors) are consolidating the value based on combinable rules ;
* This transformation layer is capable of [Automatic identification and data capture (AIDC)](Data-Acquisition#automatic-identification-and-data-capture-AIDC) to detect faces and recognize expressions over images. (beta)
* Then, [Sanitize processors](Data-Acquisition#sanitization-processors) is making sure value is having the correct [Data-Types](Data-Types) ;
* And finally, [Sensor Data Fusion](Data-Acquisition#sensor-data-fusion) is combining multiple tracks into one Primary [Flow](Flow) using algorithms ;

More details on [Data-Acquisition, Preprocessor and Sensor Data Fusion](Data-Acquisition).

## 2 Timeseries Db
This timeserie is the main storage of each Datapoints coming inito _t6_.
Every series in Database is having its own [Data-Types](Data-Types) according to the measurements you needs. And Data storage remain an option on _t6_ in case you are mainly expecting to trigger actions from rules, you just need to explicitly tell _t6_ to `save: false` on the Payload.

## 3 (optional) InfluxData Cloud
An additional Data storage is available (as beta) and allows to store your measurements onto a secondary tsDb. The setting can be set directly on the [Flow](Flow) or from the Payload when adding new Datapoint.
Beta here means it has only been tested on the InfluxData Cloud storage.
More details on [InfluxData Cloud Storage](InfluxData-Cloud-Storage).

## 4 Rule Engine & Outputs
The concept behind Decision Rule is simply to trigger actions based on values measured. Several Rules can be triggered from a single measurement - using an ordered sequence.
Rules can also be used on [Data-annotation](Data-annotation) context to classify datapoints.
More details on [Decision Rule](Decision-Rule).

## 5 Data Analysis
_t6_ is mostly dedicated on Data. This tools provide the User details to summarize main characteristics from [Datapoints](Datapoints).
More details on [Exploratory Data Analysis](Exploratory-Data-Analysis-EDA).
Some additonal analysis might come later using [Data-annotation](Data-annotation) and labelling feature.

