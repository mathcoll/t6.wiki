_Decision-Rule_ is the event-based engine that trigger _Actions_ following matching _Conditions_. Engine is watching for fact matching conditions on payloads coming from datapoint POST, and handle Action(s) according to rules.

## Fact
The fact is actually the payload POSTed to datapoint endpoint. This contains some attributes that can be used in the matching _Cnoditions_
* user_id
* environment
* dtepoch
* value
* flow
* datetime

## Conditions matching operators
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

## Operators
_Operators_ allows to compare the value of _Facts_ and so determine when the _Rule_ is matching _Conditions_.
* isDayTime
* anormalityChange: _TODO_
* diffFromPrevious: _TODO_
* All logical Math operators listed: https://github.com/CacheControl/json-rules-engine/blob/master/docs/rules.md#operators

## Actions
* mqttPublish
* mqttCommand
* email
* httpWebhook
* serial
* sms: _TODO_
* Ifttt: _TODO_
* slackMessage: _TODO_
* Please contact us by [openning a new issue](https://github.com/mathcoll/t6/issues/new) if any other Actions would be relevant to you.