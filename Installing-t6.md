# t6 Installation

t6 comes with a nodejs server t ohandle Rest Api and UI rendering.
```console
Install node (if needed): https://nodejs.org/en/
Install npm (if needed): https://github.com/npm/npm
```

_Do not use sudo/root to install t6, this is not necessary_ and not recommended.
```console
$ git clone https://github.com/mathcoll/t6.git & cd ./t6
$ npm install
$ rename "settings-hostname.js" according to your server _hostname_ and edit the file.
$ rename "rules-hostname.js" according to your server _hostname_.
$ rename "sensors-hostname.js" according to your server _hostname_.
$ rename "db-hostname.json" according to your server _hostname_.
```
:sparkles: On linux, to identify your hostname, you can run the following command:
```console
$ hostname
```
_Note : _ Any more elegant way to manage server enviroment is welcome. :-)

Please have a look at the options in _settings-hostname.js_, there are some secrets to be customized.


## t6 as a startup service (Linux)
You can add the server running as a service, tested with Ubuntu and Debian:
* First: install the server as service:
```console
$ sudo ln -s /var/www/t6/etc/init.d/t6 /etc/init.d/t6
```

* And then, start _t6_ using:
```console
$ sudo /etc/init.d/t6 (re)start|stop|status
```

* Finally, set the service to run at startup: 
```console
$ sudo update-rc.d t6 defaults
```

## t6 timeseries settings
Once the setting are done, you can initialize the influxDb databases:
```console
CREATE DATABASE "t6"
```
Database will contains the following measurements:
* _data_: All timeseries for measures; 
* _events_: events happening in t6 Api; not really used, except for few logs;
* _requests_: Allows to manage quotas and limits;


## t6 Troobleshooting after installation
Q: ```sudo /etc/init.d/t6 start``` does not return any output, what should I do?

A: Try to set chmod +x to file /var/www/t6/bin/www and then, have a look at log files. Please note "logLevel" should be "LOG|DEBUG|INFO|WARNING|ERROR" to turn ALL debug mode.

Q: Do I need to install sqlite3?

A: Well, NO. Sqlite3 is deprecated. You can't use it anymore since b93fb1a449f19427dc82ba815368cb39ab43a429.