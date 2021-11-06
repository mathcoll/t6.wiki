_Decision-Rule_ is the event-based engine that trigger _Actions_ following matching _Conditions_. Engine is watching for fact matching conditions on payloads coming from [Datapoints](Datapoints) POST, and handle Action(s) according to rules.

# Fact
The fact is actually the payload POSTed to [Datapoints](Datapoints) endpoint. This contains some attributes that can be used in the matching _Conditions_
* **datatype**: This can take one of the following value: "integer", "time", "date", "float", "json", "geo", "string", "boolean" [see Data-Types page](Data-Types)
* **datetime**
* **dtepoch**: The timestamp
* **environment**: Either "production" or "development" depending on your settings
* **flow**: The Flow uuid-v4
* **latitude**: (optional) latitude coming from your payload
* **longitude**: (optional) longitude coming from your payload
* **object_id**: (optional) Object uuid-v4 from the payload
* **text**: (optional) Object text meta from the payload
* **value**: The measurement/value from the payload

# Conditions matching operators
_Conditions_ supports combination by using _all_ and _any_ boolean operators. This give the ability for _Rules_ to match multiple complex _Conditions_.

The following _Condition_ will match when a datapoint is POSTed to flow_id _cb518da8-xxxx-xxxx-xxxx-95b3b2bbfd8f_ and only when the environment is "development".
```json
{
    "all": [
        {
            "fact": "environment",
            "operator": "equal",
            "value": "development"
        },
        {
            "fact": "flow",
            "operator": "equal",
            "value": "cb518da8-xxxx-xxxx-xxxx-95b3b2bbfd8f"
        }
    ]
}
```

# Operators
_Operators_ allows to compare the value of _Facts_ and so determine when the _Rule_ is matching _Conditions_.

* **isDayTime**: will match only when data-timestamp according to geolocalization is during daylight.
```json
{"all":[{"fact":"dtepoch","operator":"isDayTime","value":true}]}
```

* **lastEventGreaterThanInclusive**: will match only when last event occurs more than the threashold value in seconds.
```json
{"all":[{"fact":"value","operator":"lastEventGreaterThanInclusive","value":3600}]}
```

* **lastEventLessThanInclusive**: will match only when last event occurs less than the threashold value in seconds.
```json
{"all":[{"fact":"value","operator":"lastEventLessThanInclusive","value":3600}]}
```

* **anomalyGreaterThanInclusive**: will match only when measured value is greater than predicted value.
```json
{"all":[{"fact":"value","operator":"anomalyGreaterThanInclusive","value":1234}]}
```

* **anomalyLessThanInclusive**: will match only when measured value is less than predicted value.
```json
{"all":[{"fact":"value","operator":"anomalyLessThanInclusive","value":1234}]}
```

* **changeGreaterThanInclusive**: will match only when the difference in time with previous value is greater than threashold value in seconds
```json
{"all":[{"fact":"value","operator":"changeGreaterThanInclusive","value":1234}]}
```

* **changeLessThanInclusive**: will match only when the difference between in time with previous value is less than threashold value in seconds
```json
{"all":[{"fact":"value","operator":"changeLessThanInclusive","value":1234}]}
```

* **sentimentScoreGreaterThanInclusive**: Compare the value (must be set as string) with the sentiment score
```json
{"all":[{"fact":"value","operator":"sentimentScoreGreaterThanInclusive","value":2}]}
```

* **sentimentScoreLessThanInclusive**: Compare the value (must be set as string) with the sentiment score
```json
{"all":[{"fact":"value","operator":"sentimentScoreLessThanInclusive","value":-1}]}
```

* **distanceGreaterThan**: Return true when the distance (in meters) from the object is farest from the lat/lon defined in payload position.
```json
{"all":[{"fact":"value","operator":"distanceGreaterThan","value":100}]}
```

* **distanceLessThan**: Return true when the distance (in meters) from the object is closer from the lat/lon defined in payload position.
```json
{"all":[{"fact":"value","operator":"distanceLessThan","value":100}]}
```

* All logical Math operators listed: https://github.com/CacheControl/json-rules-engine/blob/master/docs/rules.md#operators

# Actions
* mqttPublish
* mqttCommand
* email
* httpWebhook
* serial
* annotate: This trigger action is used on [Data-annotation](Data-annotation) process and require an additional `category_id` on its event parameters.
* sms: _TODO_
* Ifttt: _TODO_
* slackMessage: _TODO_
* Please contact us by [openning a new issue](https://github.com/mathcoll/t6/issues/new) if any other Actions would be relevant to you.