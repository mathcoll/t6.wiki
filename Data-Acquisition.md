[![#Data Integration](https://img.shields.io/badge/%23-Data%20Integration-brightgreen)](https://github.com/topics/Data%20Integration)
[![#Data Acquisition](https://img.shields.io/badge/%23-Data%20Acquisition-brightgreen)](https://github.com/topics/Data%20Acquisition)
[![#Preprocessor](https://img.shields.io/badge/%23-preprocessor-brightgreen)](https://github.com/topics/preprocessor)
[![#AIDC](https://img.shields.io/badge/%23-aidc-brightgreen)](https://github.com/search?q=%22Automatic+identification+and+data+capture%22&type=wikis)

_t6_ Data Integration is a process done in 8 distinct phases - and the nineth phase refers to the data analysis itself.
![t6 Data integration process](https://user-images.githubusercontent.com/209785/131905389-ad49a29a-a7e6-4885-82a9-454f93688597.png)

## Phase 1-3 : Filter and securize
* _Signature validation_ aims to make sure the payload originated from the expected source and has not been tampered.
* _Encryption_ aims to make sure only _t6_ api is able to read the content of the payload.

The two first steps (sigature & encryption) can be combined together. On the third step, any payload that does not fit either signature validation or encryption read will be rejected and not performed in the Data Integration process.


## Phase 4 : Processors Modules

Each [Flow](Flow) can contain the `preprocessor` attribute (optional) as an array of preprocessor(s).
Or, by adding a [Datapoints](Datapoints), the payload can have this _preprocessor_ attribute as well.
Payload `preprocessor` is overwritting the Flow when both are having the attribute.

During phase _4_, preprocessor can do several modifications and controls on measures: _[transformation](#transformation-processors)_, _[convertion](#convertion-processors)_, _[sanitization](#sanitization-processors)_, _[validation](#validation-processors)_ and _[Automatic identification and data capture (AIDC)](#automatic-identification-and-data-capture-AIDC)_.

### Transformation processors
Incoming values posted to [Flow](Flow)s can be modified by 1 or multiple preprocessor(s). So before it comes to the _Rule engine_ and before any storage on TimeseriesDb.
The available transformers are the following:

| Mode            |              Example input            |              Example output                        |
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
| aes-256-cbc     | Consequatur quis veniam natus ut qui. | e.g.: `f5596c8aa3bfaf03882554760518e4b7:f30aaa6f54e175d2a4579eb228[... ...]9469810ba0a495d1643`. The string before _:_ refers to vector iv |

In the case of mode="aes-256-cbc", the payload must contains an extra attribute: `object_id` with the value of the [Object](Object) which knows the secret.

E.g: 
```json
"preprocessor": [
    {
        "name": "transform",
        "mode": "snakeCase"
    }
]
```

### Convertion processors
The convert preprocessor is a very simple unit converter for the main following units:
* time
* distance
* mass
* volume
* storage
* things
* temperature :collision: not implemented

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

### Sanitization processors
The sanitize preprocessor is aiming to make sure the value is using the expected [Datatype](Data-Types).

_Note_: This sanitization is forced from _t6_ according to the [Flow](Flow), but it can also be added manually if you'd manually need to sanitize prior any other processor.

E.g: 
```json
"preprocessor": [
        {
            "name": "sanitize",
            "datatype": "float"
        }
    ]
```

An additional attribute can be added when Adding a [Datapoint](Datapoints) to _t6_ and containing the uuiv-v4 of the corresponding [Datatype](Data-Types). In this case the (automatically added) Sanitization will use the specified [Datatype](Data-Types).

E.g: 
```json
"data_type": "e7dbdc23-5fa8-4083-b3ec-bb99c08a2a35",
```

### Validation processors
Validation on preprocessor aims to validate the value sent to _t6_ and/or reject from any storage in case the value does not pass validation _test_.
Validation allows [Decision Rule](Decision-Rule) to follow up on the value.

The validation are the following :
| Test          |              Example input            |              Result                 |
| ------------- | ------------------------------------- | ----------------------------------- |
| isEmail       | rejectedEmail@______domain.com        | ❌ due to invalid domain name        |
| isEmail       | AcCePtEdEmail@domain.com              | ✅                                   |
| isAscii       | Rejected char 😀                       | ❌ due to invalid character          |
| isBase32      | aBCDE23=                              | ❌                                   |
| isBase32      | 89gq6t9k68==                          | ✅                                   |
| isBase58      | aBCDE23=                              | ❌                                   |
| isBase58      | a4E9kYnK==                            | ✅                                   |
| isBase64      | aBCDE23==                             | ❌                                   |
| isBase64      | QmFzZTY0==                            | ✅                                   |
| isBIC         | ABC-FR23GHI                           | ❌                                   |
| isBIC         | ABCFRPP                               | ✅                                   |
| isBoolean     | Truezz                                | ❌                                   |
| isBoolean     | True                                  | ✅                                   |

E.g: 
```json
"preprocessor": [
    {
        "name": "validate",
        "test": "isEmail"
    }
]
```

### Automatic Identification and Data Capture (AIDC)
AIDC preprocessor expect to deals with images preprocessing to identify objects, faces and facial expressions.

AIDC modes are the following :
| Mode                         |                 Purpose               |
| ---------------------------- | ------------------------------------- |
| faceExpressionRecognition    | Identify the best match expression (neutral, happy, sad, angry, fearful, disgusted, surprised) from the 1st face detected in the image |
| genderRecognition    | Identify the gender (male, female) from the 1st face detected in the image |
| ageRecognition    | Identify the age from the 1st face detected in the image  |

E.g: 
```json
"preprocessor": [
        {
            "name": "aidc",
            "mode": "faceExpressionRecognition",
        }
    ]
```

## Phase 5 : Sensor Data Fusion
Sensor Fusion is the process of merging multiple values together.
Data Fusion on _t6_ allows to combine multiple measures from several [Flow](Flow)s (Tracks) onto another [Flow](Flow) (Primary). This "Fusion" will be made according to an algorithm defined directly on the Primary [Flow](Flow).
Data Fusion is working after the preprocessor engine is [transforming the value](#transformation-processors). And after the Fusion, the value can optionaly be saved to the Primary [Flow](Flow) before it goes to the [Decision Rule](Decision-Rule) engine.

Data Fusion preprocessor is at an early stage (means beta version). Please contact us for more details.

The current Data Fusion implementation is working on the following: a timed buffer is storing the measurements values from each tracks until TTL it expired. And TTL is customizable for each Flows/Tracks distinctively.
When a [Datapoints](Datapoints) is sent to _t6_, the Data Fusion compute the fusion from all values in buffer. Smaller the Buffer is, accurate the time-based-fusion will be. :-)
A TTL of 60 (seconds) should be good enough ; but it may vary according to your measurements needs.

__Note :__ A Fusion is processed only when at least one measurement is available (and not expired) in Buffer.

![t6 Data Fusion](https://user-images.githubusercontent.com/209785/129477725-4cb200d0-b8ff-4c4d-8421-b9b783dca9de.png)

### Data Fusion requirements
Data Fusion require few settings on your resources :
* First, each [Flow](Flow) needs to set their "track_id" attribute refering to their Primary [Flow](Flow).
* Then, each [Flow](Flow) needs to set their own Time To Live (TTL) that will be used in the preprocessor and Fusion-Buffer before expiration - default buffer duration: 1 hour.
* Finaly, by adding [Datapoints](Datapoints), Buffer is populated.
* Once all Tracks have one or more value in Buffer, preprocessor will automatically compute Data-Fusion.

__Note :__ When the Track is having multiple [Datapoints](Datapoints) on Buffer, a simple average is calculated prior to the Fusion.

### Extra attributes in Data Fusion payload
When fusion is processed during the add [Datapoints](Datapoints) Api call, the following extra node is outputed to json payload:

E.g: 
```json
"fusion": {
    "algorithm": "average",
    "messages": [
        "Fusion is elligible.",
        "Fusion processed."
    ],
    "measurements": [
        {
            "id": "aea1a21a-97f0-467d-b062-180ae7154b86",
            "count": 4
        },
        {
            "id": "c25d3f9f-37eb-4d9a-a168-259af480b111",
            "count": 6
        }
    ],
    "initialValue": 939.346,
    "primary_flow": "ea8a2d07-3318-4eb0-a63c-7a66aa10a1c9",
    "correction": 203.7756875
}
```
In this example, we can see the `algorithm` being used in the Data Fusion as well as an Array of messages (to debug and clarify).
Then, the initial Value is the injected value coming from the preprocessor before it enter the Fusion (so this value does incude the sanitization ; and the `primary_flow` correspond to the [Flow](Flow) where data are saved (provided the generic attribute `save = true`).
The node `measurements` contains a list of Tracks with their relative number of available values. The latest attributes `correction` is the difference between the initialValue and the Fused value.

__Note :__ The attribute `value` from the output payload after a Fusion is modified according to the computed Fusion value.

__Note :__ The attribute `time` from the output payload after a Fusion is modified according to the computed Fusion time (a date exatcly in the middle of the buffer range).

### Fusion algorithms
Sending Datapoint with the attribute `fusion` is allowing to set the algorithm to be used in the Fusion.

E.g: 
```json
"fusion": {
    "algorithm": "weighted_average"
}
```

The available algorithms list is the following:

| Algorithms Name            |     Expected [Data-Type](Data-Types)  | Fusion processing                                       |
| -------------------------- | ------------------------------------- | ------------------------------------------------------- |
| average                    | Float                                 | This will use a uniform `1` weight on each measure      |
| average_weighted           | Float                                 | This will use a custom weight from the _Flow_           |
| mht                        |                                       |                                                         |
| mmse                       |                                       |                                                         |
| nn                         |                                       |                                                         |
| nearest_neighbors          |                                       |                                                         |
| pda                        |                                       |                                                         |
| jpda                       |                                       |                                                         |

## Phase 6 : Automate
Described into dedicated [Decision-Rule section](Decision-Rule) as well as in [Data-annotation](Data-annotation) section.

## Phase 7,8 : Saving measures
There are 2 options to store measures on _t6_:
* on t6 server directly;
* on [InfluxData Cloud](InfluxData-Cloud-Storage);

## Phase 9 : Analyse
Analysing measures is not actually part of _Preprocessor_. It is described into [dedicated EDA section](Exploratory-Data-Analysis-EDA)
