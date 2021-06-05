## Various level of security
* __JWT and signed token__ (Token lifetime can be setup in configuration file, but suggested to be short);
* POSTing your [Datapoint](Datapoint)s timeseries allows __signed payloads__ (with a shared secret) to check and verify sender;
* POSTing your [Datapoint](Datapoint)s timeseries allows __encrypted payloads__ (aes-256-cbc only yet; with a shared secret, no public key yet);
* POSTing your [Datapoint](Datapoint)s timeseries allows both __signed + encrypted payloads__;
* Optionally, __signature and/or encryption can be required__ from a [Flow](Flow);
* Rule based events can send data to __Mqtt using encryption__;
* User __passwords are bcrypt-hashed__ in database; at least not in clear;
* User __passwords recovery__ process is secured, but still can be improved when the User set it's own password and Post data;
* t6 is using multiple private certificates to run __DKIM on email sending__,  Firebase __FCM certificate__;

## Data hosting
t6 on Saas is hosting data in Europe. And 2 alternatives are available to bypass this behaviour :
* POSTing your [Datapoint](Datapoint)s using `save: false` in the payload AND customizing the [InfluxData Cloud Storage](InfluxData-Cloud-Storage) so that you can have a different data location external to _t6_
* Installing your own _t6_ wherever you wants using this Github repository