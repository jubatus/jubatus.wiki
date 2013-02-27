## Release 0.4.1 - 2013/02/15

#### Improvements:
* New code generator ``jenerator`` for framework users ([#240](https://github.com/jubatus/jubatus/issues/240))
* Applied coding rules based on Google C++ Style Guide
* ``jubaconv`` accepts v0.4.x configuration format ([#223](https://github.com/jubatus/jubatus/issues/223), [#241](https://github.com/jubatus/jubatus/issues/241))
* ``jubaconfig`` validates JSON syntax of configuration ([#226](https://github.com/jubatus/jubatus/issues/226), [#245](https://github.com/jubatus/jubatus/issues/245))
* server/keeper behaves more stably in distributed mode when failed to start listening ([#201](https://github.com/jubatus/jubatus/issues/201))
* pkg-config manifest for Jubatus clients ([#228](https://github.com/jubatus/jubatus/issues/228))

#### Bugfix:
* ``jubastat`` returns min/max from values only the current window ([#238](https://github.com/jubatus/jubatus/issues/238), [#242](https://github.com/jubatus/jubatus/issues/242))
* Remove unused files/classes/methods and includes ([#230](https://github.com/jubatus/jubatus/issues/230), [#231](https://github.com/jubatus/jubatus/issues/231), [#233](https://github.com/jubatus/jubatus/issues/233), [#237](https://github.com/jubatus/jubatus/issues/237))
* Remove unnecessary file from installation ([#248](https://github.com/jubatus/jubatus/issues/248))
* Add testcode to build target ([#234](https://github.com/jubatus/jubatus/issues/234))
* Move third-party code to ``third_party`` directory ([#235](https://github.com/jubatus/jubatus/issues/235))

## Release 0.4.0 - 2013/01/11

### New machine learning service:
* Distributed Anomaly Detection (``jubaanomaly``)
    * Calculate anomaly measure value
    * See [Official Site](http://jubat.us/en/api_anomaly.html) for more details

### Improvements:
* Change RPC implementation to msgpack-rpc based ([#27](https://github.com/jubatus/jubatus/issues/27))
* Add mpidl's output converter ``mpidlconv`` ([#210](https://github.com/jubatus/jubatus/issues/210))
* Remove set_config API
    * Standalone mode: specify config file using command option ``-f, --configpath``
    * Multinode mode: store config data to Zookeeper using jubaconfig ([#164](https://github.com/jubatus/jubatus/issues/164))
* More flexible configration ([#38](https://github.com/jubatus/jubatus/issues/38))
* Support hyper-parameters ([#197](https://github.com/jubatus/jubatus/issues/197))
* Commonize name of variables and functions ([#203](https://github.com/jubatus/jubatus/issues/203))
* Add or Change command options
    * Add bind IP address option ``-b, --listen_addr`` ([#152](https://github.com/jubatus/jubatus/issues/152))
    * Add bind network interfance option ``-B, --listen_if`` ([#152](https://github.com/jubatus/jubatus/issues/152), [#214](https://github.com/jubatus/jubatus/issues/214))
    * Check if logging directory specified by ``-l, --logdir`` is writeable ([#206](https://github.com/jubatus/jubatus/issues/206))
    * Add verbosity of log messages option ``-e, --loglevel`` ([#207](https://github.com/jubatus/jubatus/issues/207))
    * Add configuration file option ``-f, --configpath``
    * Change ``-d, --tmpdir`` to ``-d, --datadir`` ([#198](https://github.com/jubatus/jubatus/issues/198))
* Improve logging
    * Not separate log file for each log level ([#207](https://github.com/jubatus/jubatus/issues/207))
    * Add start save/load logs ([#195](https://github.com/jubatus/jubatus/issues/195))
    * Add many debug logs

## Release 0.3.4 - 2012/11/26

### Improvements:
* Add ``--logdir`` option
* Add ``--enable-debug`` option to configure ([#130](https://github.com/jubatus/jubatus/issues/130))
* Catch bad cast of fv_converter ([#170](https://github.com/jubatus/jubatus/issues/170))

### Bugfix:
* Plugin basename specification does not work correctly ([#57](https://github.com/jubatus/jubatus/issues/57))
* MIX put_diff/get_diff and update/analyze RPC can be executed on the same time ([#171](https://github.com/jubatus/jubatus/issues/171))
* #121, #131, #136, #150, #155, #156, #157, #160, #163, #165, #167, #172, #179, #180
