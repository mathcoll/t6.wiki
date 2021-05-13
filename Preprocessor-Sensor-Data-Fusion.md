_Preprocessor & Sensor-Data-Fusion_ 

T6 implement a preprocessor allowing both _transformation_ and _validation_ modules.

# Sensor Fusion
Sensor Fusion is the process of merging multiple values together.
On t6, the Sensor Fusion module is at an early stage (means beta version) and not really advanced yet.

## Transformation processors
Incoming values posted to _Flows_ can be modified by 1 or multiple preprocessor(s). So before it comes to the _Rule engine_ and before any storage on TimeseriesDb.
The transformers are the following :

| DataType        |              Example input            |              Example output                        |
| --------------- | ------------------------------------- | -------------------------------------------------- |
| camelCase       | Consequatur quis veniam natus ut qui. | consequaturQuisVeniamNatusUtQui                    |
| capitalCase     | Consequatur quis veniam natus ut qui. | Consequatur Quis Veniam Natus Ut Qui               |
| constantCase    | Consequatur quis veniam natus ut qui. | CONSEQUATUR_QUIS_VENIAM_NATUS_UT_QUI               |
| dotCase         | Consequatur quis veniam natus ut qui. | consequatur.quis.veniam.natus.ut.qui               |
| headerCase      | Consequatur quis veniam natus ut qui. | Consequatur-Quis-Veniam-Natus-Ut-Qui               |
| noCase          | Consequatur quis veniam natus ut qui. | consequatur quis veniam natus ut qui               |
| paramCase       | Consequatur quis veniam natus ut qui. | consequatur-quis-veniam-natus-ut-qui               |
| pascalCase      | Consequatur quis veniam natus ut qui. | ConsequaturQuisVeniamNatusUtQui                    |
| pathCase        | Consequatur quis veniam natus ut qui. | consequatur/quis/veniam/natus/ut/qui               |
| sentenceCase    | Consequatur quis veniam natus ut qui. | Consequatur quis veniam natus ut qui               |
| snakeCase       | Consequatur quis veniam natus ut qui. | consequatur_quis_veniam_natus_ut_qui               |
| upperCase       | Consequatur quis veniam natus ut qui. | CONSEQUATUR QUIS VENIAM NATUS UT QUI.              |
| aes-256-cbc     | Consequatur quis veniam natus ut qui. | _an encrypted string depending on your secret key_ |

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

## Convert  processors
The convert preprocessor is a very simple unit converter for the main units :
* time
* distance
* mass
* volume
* storage
* things
* temperature

E.g: 
```json
"preprocessor": [
        {
            "name": "convert",
            "type": "distance",
            "from": "km",
            "to": "m"
        }
    ]
```

## Sanitize  processors
The sanitize preprocessor is aiming to make sure the value is using the expected [Datatype](Data-Types).

_Note_ This sanitization is forced from the system according to the [Flow](Flow) but you can add it manually as well if you'd need to sanitize prior any other processor.

E.g: 
```json
"preprocessor": [
        {
            "name": "sanitize",
            "datatype": "float"
        }
    ]
```

An additional attribute can be added when Adding a Datapoint to _t6_ and containing the uuiv-v4 of the corresponding DataType. In this case the (automatically added) Sanitization will use the specified [Datatype](Data-Types).

E.g: 
```json
"data_type": "e7dbdc23-5fa8-4083-b3ec-bb99c08a2a35",