Objects are virtual items dedicated to push data to flows. Objects are defined for each [Users](Users).
Objects in t6 are the virtual nodes of your physical devices. They are sending measured values from their embedded sensors to the [Flows](Flow). Common cardinality is 1:1 (Object:Flow) ; but you can setup multiple [Flows](Flow) for the same Object (a DHT11 sensor handle 'temperature' and 'humidity' for instance). Additionally, you can set a [Flows](Flow) to be feed from multiple Objects.

## Objects specifics attributes
The main purpose of Objects is to store symmetric keys for both signature and cryptography.

Additionally [Sources & Over The Air (OTA)](Source#preparing-the-objects) are also some of the attributes for an Object. And for advanced Objects usage, the [UIs](UIs) is allowing each physical Objects to have its own User Interface and defined in _t6_ Api.