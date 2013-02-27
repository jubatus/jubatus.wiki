## Release 0.4.1 - 2013/02/15

#### Improvements:
* New code generator ``jenerator`` for framework users ([#240](https://github.com/jubatus/jubatus/issues/240))
* Applied coding rules based on Google C++ Style Guide
* ``jubaconv`` accepts v0.4.x configuration format ([#223](https://github.com/jubatus/jubatus/issues/223), [#241](https://github.com/jubatus/jubatus/issues/241))
* ``jubaconfig`` validates JSON syntax of configuration ([#226](https://github.com/jubatus/jubatus/issues/226), [#245](https://github.com/jubatus/jubatus/issues/245))
* server/keeper behaves more stably in distributed mode when failed to start listening ([#201](https://github.com/jubatus/jubatus/issues/201))
* pkg-config manifest for Jubatus clients ([#228](https://github.com/jubatus/jubatus/issues/228))

#### Bugfix
* ``jubastat`` returns min/max from values only the current window ([#238](https://github.com/jubatus/jubatus/issues/238), [#242](https://github.com/jubatus/jubatus/issues/242))
* Remove unused files/classes/methods and includes ([#230](https://github.com/jubatus/jubatus/issues/230), [#231](https://github.com/jubatus/jubatus/issues/231), [#233](https://github.com/jubatus/jubatus/issues/233), [#237](https://github.com/jubatus/jubatus/issues/237))
* Remove unnecessary file from installation ([#248](https://github.com/jubatus/jubatus/issues/248))
* Add testcode to build target ([#234](https://github.com/jubatus/jubatus/issues/234))
* Move third-party code to ``third_party`` directory ([#235](https://github.com/jubatus/jubatus/issues/235))
