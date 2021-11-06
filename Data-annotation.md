Data-annotation is the process of classify [Datapoints](Datapoints) on their [Flow](Flow)s. _t6_ is using `categories`to classify data.

## Categories
A classification category is a dataset cotaining a name, a descriptive content and a color.

## Annotations
Data-annotation can be associated to [Datapoints](Datapoints) using the following 2 processes:
1. Adding manually an annotation with the specific annotation Api endpoint.
1. Adding automatically annotations from a [Decision Rule](Decision-Rule) during [Datapoint](Datapoints) creation.

Each annotation is having a start and an end timestamp, as well as the category_id.