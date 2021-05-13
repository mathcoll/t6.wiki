_Preprocessor & Sensor-Data-Fusion_ 

T6 implement a preprocessor allowing both _transformation_ and _validation_ modules.

# Sensor Fusion
Sensor Fusion is the process of merging multiple values together.
On t6, the Sensor Fusion module is at an early stage (means beta version) and not really advanced yet.

## Transformation processors
Incoming values posted to _Flows_ can be modified by 1 or multiple preprocessor(s). So before it comes to the _Rule engine_ and before any storage on TimeseriesDb.
The transformers are the following :
* camelCase
* capitalCase
* constantCase
* dotCase
* headerCase
* noCase
* paramCase
* pascalCase
* pathCase
* sentenceCase
* snakeCase
* upperCase
* aes-256-cbc

On the POST /data/${flow_id}/ payload, the _preprocessor_ attribute (optional) is added and contains an array of preprocessors.
Each [Flow](Flow) can have the same _preprocessor_ attribute. Payload _preprocessor_ is overwritting the Flow.

E.g: 
```json
"preprocessor": [
        {
            "name": "transform",
            "mode": "snakeCase"
        },
        {
            "name": "transform",
            "mode": "upperCase"
        }
    ]
```

## Validation processors
Validation on preprocessor aims to validate the value POSTed and reject storage in case the value does not fit the validation _test_.
Validation allows _Rule engine_ to follow up on the value.
The validation are the following :
* isEmail
* _no other yet... to come later_

E.g: 
```json
"preprocessor": [
        {
            "name": "validate",
            "test": "isEmail"
        }
    ]
```
