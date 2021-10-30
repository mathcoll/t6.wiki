## Various level of security
* __JWT and signed token__ (Token lifetime can be setup in configuration file, but suggested to be short);
* POSTing your [Datapoints](Datapoints) timeseries allows __signed payloads__ (with a shared secret) to check and verify sender;
* POSTing your [Datapoints](Datapoints) timeseries allows __encrypted payloads__ (aes-256-cbc only yet; with a shared secret, no public key yet);
* POSTing your [Datapoints](Datapoints) timeseries allows both __signed + encrypted payloads__;
* Optionally, __signature and/or encryption can be required__ from a [Flow](Flow);
* Using [aes-256-cbc Preprocessor](Data-Acquisition#transformation-processors) will allows to store encrypted data in timeseries; but prevent you from [Exploratory Data Analysis](Exploratory-Data-Analysis-EDA) as _t6_ wouldn't be able to read your data :-)
* Rule based events can send data to __Mqtt using encryption__;
* User __passwords are bcrypt-hashed__ in database; at least not in clear;
* User __passwords recovery__ process is secured, but still can be improved when the User set it's own password and Post data;
* t6 is using multiple private certificates to run __DKIM on email sending__,  Firebase __FCM certificate__;

## Authentification process
* Authentification process is not allowing wrong password and is sending an email message to registered users when `4` invalid credentials are used within a `1 hour` window.
* Please note that during authentication process, the user IP address (v4 and/or v6) can be logged on the user account for sattistic purpose.
* Authentication in t6 is available in 3 modes:
    * a matching username+passwords for credentials;
    * a valid Key+Secret temporary and revokable token;
    * or a refresh token process.

All of these modes generates a signed JWT from the server and can be used fo a limited time.

## Session duration
Sessions on _t6_ is using JWT short life Bearer tokens. Session last 5 minutes before token expires itself. Additionally, during authentication process a _refreshToken_ is provided by _t6_ (this token last 24hours) giving the ability to refresh the token.

## Data hosting
[t6 on Saas](https://api.internetcollaboratif.info/) is hosting data in Europe. And 2 alternatives are available to bypass this behaviour :
* POSTing your [Datapoints](Datapoints) using `save: false` in the payload AND customizing the [InfluxData Cloud Storage](InfluxData-Cloud-Storage) so that you can have a different data location external to _t6_
* Installing your own _t6_ wherever you wants using this Github repository

## CWE - Common Weakness Enumeration
t6 tend to follow [Common Weakness Enumeration](http://cwe.mitre.org/) list.
Here are the specific declarative list of mitigation efforts completed on t6:

* The HTTP header "x-powered-by" is disabled in the responses
* [CWE-223](https://cwe.mitre.org/data/definitions/223.html) [CWE-778](https://cwe.mitre.org/data/definitions/778.html) All authentication activities (successful or not) are being logged, at any level of debugging
* [CWE-223](https://cwe.mitre.org/data/definitions/223.html) [CWE-778](https://cwe.mitre.org/data/definitions/778.html) All administrative activities (successful or not) are being logged, at any level of debugging
* [CWE-272](https://cwe.mitre.org/data/definitions/272.html) [CWE-284](https://cwe.mitre.org/data/definitions/284.html) All new requests (not login users) have the least privilege possible.
* [CWE-312](https://cwe.mitre.org/data/definitions/312.html) [CWE-319](https://cwe.mitre.org/data/definitions/319.html) The passwords, keys or certificates are not stored in clear files.
* [CWE-521](https://cwe.mitre.org/data/definitions/521.html) The users are forced to enter a strong password. :warn: partially completed, only frontend.
* [CWE-523](https://cwe.mitre.org/data/definitions/523.html) [CWE-311](https://cwe.mitre.org/data/definitions/311.html) [WE-319](https://cwe.mitre.org/data/definitions/319.html) All routes which transmit sensitive info use SSL.
* [CWE-778](https://cwe.mitre.org/data/definitions/778.html) All critical errors being logged, at any level of debugging.
* [CWE-778](https://cwe.mitre.org/data/definitions/778.html) Different levels of debugging are supported.
