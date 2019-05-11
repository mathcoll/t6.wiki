### Mqtt rules to handle Actions
#### Rules
"Decision-Rule" engine is an event based trigger. The engine is watching for fact matching conditions on payloads coming from datapoint POST, and handle action  according to rules.
_Actions_ are triggered when something is happening on the t6 platform.

Conditions matching operators:
* isDayTime
* anormalityChange: _TODO_
* diffFromPrevious: _TODO_
* All logical Math operators listed and documented: https://github.com/CacheControl/json-rules-engine/blob/master/docs/rules.md#operators

Available Actions:
* mqttPublish
* mqttCommand
* email
* httpWebhook
* serial
* sms: _TODO_
* Ifttt: _TODO_
* slackMessage: _TODO_
* .../...