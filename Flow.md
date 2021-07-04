Flows are datastore/containers to save and _store_ time/values (called [DataPoints](DataPoint)). Each Object can send [Datapoints](Datapoints)s to multiple Flows. Flows are defined for each [Users](Users) and are having permissions.
Communication becomes easy in the platform with Timestamp-ed values. Flows allows to retrieve and classify data.
[Objects](Object) are sending their [Datapoints](Datapoints)s to Flow-containers using the API.

## Flow and Data Fusion
Data Fusion on _t6_ allows to combine multiple measures from several Flows (Tracks) on another Flow (Primary).
Specificities of the Flow related to Data Fusion
* Primary Flow
  * Algorithm: to set the Fusion compute mode
* Track
  * TTL: the buffer time for each Track-measure