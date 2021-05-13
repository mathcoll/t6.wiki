<img src="https://github.com/mathcoll/t6/blob/master/bin/faviconDescription/apple-touch-icon-120x120.png" alt="t6 logo" title="t6 logo" align="left" height="96" width="96"/>

## t6 - Connect real world Object to Digital Api
t6 is an "oriented-Data" platform to connect physical Objects with time series DB.
Datapoints on _t6_ are following the graph bellow :

<img src="https://github.com/mathcoll/t6/blob/master/public/img/m/t6.png" alt="t6 Main Process" title="t6 Main Process" />


## 1 Preprocessor
Preprocessor aims to transform incoming datapoint before any other rule.
More details on [Preprocessor & Sensor Data Fusion](Preprocessor-Sensor-Data-Fusion).

## 2 Timeseries Db
This timeserie is the main storage of each Datapoints coming inito _t6_.
Every series in Database is having its own [Data-Types](Data-Types) according to the measurements you needs.

## (3) Optional InfluxData Cloud
An additional Data storage is available (as beta). The setting can be set directly on the [Flow](Flow) or from the Payload when adding new Datapoint.
More details on [InfluxData Cloud Storage](InfluxData-Cloud-Storage).

## 4 Rule Engine & Outputs
More details on [Decision Rule](Decision-Rule).

## 5 Data Analysis
More details on [Exploratory Data Analysis](Exploratory-Data-Analysis-EDA).

