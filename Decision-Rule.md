_Decision-Rule_ is the event-based engine that trigger _Actions_ following matching _Conditions_. Engine is watching for fact matching conditions on payloads coming from datapoint POST, and handle Action(s) according to rules.

## Conditions matching operators
* isDayTime
* anormalityChange: _TODO_
* diffFromPrevious: _TODO_
* All logical Math operators listed and documented: https://github.com/CacheControl/json-rules-engine/blob/master/docs/rules.md#operators

## Available Actions
* mqttPublish
* mqttCommand
* email
* httpWebhook
* serial
* sms: _TODO_
* Ifttt: _TODO_
* slackMessage: _TODO_
* Please contact us by [openning a new issue](https://github.com/mathcoll/t6/issues/new) if any other Actions would be relevant to you.