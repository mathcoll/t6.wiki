# InfluxData Cloud Storage

Default Datapoint storage on t6 is to processed on the influxDb  (via telegraf optionaly).
Additionally, each [Flow](Flow) can have its own custom secondary storage using the optional following attributes :

```json
"influx_db_cloud": {
        "token": "",
        "org": "",
        "url": "",
        "bucket": ""
    }
```

You will find relevant details and explanation on your [InfluxData](https://www.influxdata.com/) account in "Tokens" section.

e.g. :
<img src="https://www.influxdata.com/wp-content/uploads/image-2.png" alt="InfluxData UI" title="InfluxData UI" />
