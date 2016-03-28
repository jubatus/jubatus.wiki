Release 0.8.9 - 2016/03/28
--------------------------

* Improvements
    * Support extracting specific part-of-speech in MeCab plugin ([#1073](https://github.com/jubatus/jubatus/issues/1073), [#1098](https://github.com/jubatus/jubatus/issues/1098))
    * Improved proxy to log timeout errors ([#1048](https://github.com/jubatus/jubatus/issues/1048), [#1095](https://github.com/jubatus/jubatus/issues/1095))

* Bug fixes
    * Fix "jubactl -c save" not working ([#1094](https://github.com/jubatus/jubatus/issues/1094))

Release 0.8.8 - 2016/02/29
--------------------------

* Improvements
    * Support extracting base form in MeCab plugin ([#1074](https://github.com/jubatus/jubatus/issues/1074), [#1085](https://github.com/jubatus/jubatus/issues/1085))
    * Compare configuration string semantically on load ([#1080](https://github.com/jubatus/jubatus/issues/1080), 1087)
    * Add example configuration file for Recommender (inverted_index_euclid with unlearner) ([#1090](https://github.com/jubatus/jubatus/issues/1090))
    * Fix email address of DEB package ([#1082](https://github.com/jubatus/jubatus/issues/1082), [#1088](https://github.com/jubatus/jubatus/issues/1088))

* Bug fixes
    * Fix printing logs multiple times after receiving SIGHUP ([#962](https://github.com/jubatus/jubatus/issues/962), [#1084](https://github.com/jubatus/jubatus/issues/1084), [#1086](https://github.com/jubatus/jubatus/issues/1086))

Release 0.8.7 - 2016/01/25
--------------------------

* Improvements
    * Add example configuration file for Recommender (MinHash with unlearner) ([#1077](https://github.com/jubatus/jubatus/issues/1077))
    * Add example configuration file for Recommender and Anomaly (inverted_index_euclid) ([#1079](https://github.com/jubatus/jubatus/issues/1079))

Release 0.8.6 - 2015/12/25
--------------------------

* Improvements
    * Support morpheme n-gram in mecab plugin ([#1054](https://github.com/jubatus/jubatus/issues/1054), [#1070](https://github.com/jubatus/jubatus/issues/1070))

* Bug fixes
    * Fix typos in exception and log messages ([#1068](https://github.com/jubatus/jubatus/issues/1068), [#1069](https://github.com/jubatus/jubatus/issues/1069))

Release 0.8.5 - 2015/11/30
--------------------------

* Improvements
    * improve client tests to work on Python 3 ([#1043](https://github.com/jubatus/jubatus/issues/1043), [#1063](https://github.com/jubatus/jubatus/issues/1063))
    * improve build script ([#1064](https://github.com/jubatus/jubatus/issues/1064))
    * recommender: fix typo of calc_similarity function name ([#1065](https://github.com/jubatus/jubatus/issues/1065))
    * recommender: add example config for LSH with unlearner ([#1066](https://github.com/jubatus/jubatus/issues/1066))
    * update man pages ([#1067](https://github.com/jubatus/jubatus/issues/1067))

* Bug fixes
    * Fix RPM package errors ([#1059](https://github.com/jubatus/jubatus/issues/1059), [#1060](https://github.com/jubatus/jubatus/issues/1060), [#1061](https://github.com/jubatus/jubatus/issues/1061), [#1062](https://github.com/jubatus/jubatus/issues/1062))

Release 0.8.4 - 2015/10/26
--------------------------

* Improvements
    * nearest_neighbor: improve analysis methods performance by eliminating giant lock ([#1051](https://github.com/jubatus/jubatus/issues/1051))

* Bug fixes
    * Fix loading model files via command line option not working ([#1055](https://github.com/jubatus/jubatus/issues/1055), [#1057](https://github.com/jubatus/jubatus/issues/1057))

Release 0.8.3 - 2015/09/28
--------------------------

* Improvements
    * clustering: add seed option to example configuration files ([#1047](https://github.com/jubatus/jubatus/issues/1047))
    * Fix packaging tools to use new oniguruma URL ([#1045](https://github.com/jubatus/jubatus/issues/1045), [#1046](https://github.com/jubatus/jubatus/issues/1046))

* Bug fixes
    * nearest_neighbor: fix argument type ([#1042](https://github.com/jubatus/jubatus/issues/1042), [#1049](https://github.com/jubatus/jubatus/issues/1049), [#1050](https://github.com/jubatus/jubatus/issues/1050))

Release 0.8.2 - 2015/08/31
--------------------------

* Improvements
    * Add Dockerfile ([#904](https://github.com/jubatus/jubatus/issues/904))
    * Support add aggregator in jenerator ([#1022](https://github.com/jubatus/jubatus/issues/1022), [#1040](https://github.com/jubatus/jubatus/issues/1040))
    * Migrate ux-trie packaging from Google Code to GitHub ([#1037](https://github.com/jubatus/jubatus/issues/1037))

* Bug fixes
    * Fix proxies incorrectly create negative cache ([#1035](https://github.com/jubatus/jubatus/issues/1035), [#1036](https://github.com/jubatus/jubatus/issues/1036))
    * Fix save RPC creating empty file when empty ID is given ([#1038](https://github.com/jubatus/jubatus/issues/1038), [#1039](https://github.com/jubatus/jubatus/issues/1039))
    * clustering: fix ID conflict in distributed mode ([#1041](https://github.com/jubatus/jubatus/issues/1041))
    * Fix C++ client test conditions ([#1019](https://github.com/jubatus/jubatus/issues/1019), [#1034](https://github.com/jubatus/jubatus/issues/1034))

Release 0.8.1 - 2015/07/27
--------------------------

* Improvements
    * Expose status information of linear_mixer ([#1030](https://github.com/jubatus/jubatus/issues/1030))
    * Support building with Python 3.x ([#841](https://github.com/jubatus/jubatus/issues/841), [#1025](https://github.com/jubatus/jubatus/issues/1025))
    * Add example config file for recommender inverted_index with unlearner ([#1031](https://github.com/jubatus/jubatus/issues/1031))
    * Code cleanup ([#1032](https://github.com/jubatus/jubatus/issues/1032))

* Bug fixes
    * classifier: fix MIX not triggered by update count ([#1023](https://github.com/jubatus/jubatus/issues/1023), [#1024](https://github.com/jubatus/jubatus/issues/1024))

Release 0.8.0 - 2015/06/29
--------------------------

* Changes to Supported Systems
    * Red Hat Enterprise Linux (RHEL) 7 is now officially supported ([#940](https://github.com/jubatus/jubatus/issues/940), [#1004](https://github.com/jubatus/jubatus/issues/1004))

* Improvements
    * save RPC now returns the path to the saved model file ([#562](https://github.com/jubatus/jubatus/issues/562), [#971](https://github.com/jubatus/jubatus/issues/971), [#1015](https://github.com/jubatus/jubatus/issues/1015), [#1020](https://github.com/jubatus/jubatus/issues/1020))
    * Support non-commutative functions in combination feature plug-in ([#999](https://github.com/jubatus/jubatus/issues/999))
    * classifier: improve performance by removing giant lock ([#968](https://github.com/jubatus/jubatus/issues/968), [#976](https://github.com/jubatus/jubatus/issues/976))
    * Improve push mixer performance ([#989](https://github.com/jubatus/jubatus/issues/989), [#1008](https://github.com/jubatus/jubatus/issues/1008))
    * Improve error handling of proxies ([#985](https://github.com/jubatus/jubatus/issues/985), [#993](https://github.com/jubatus/jubatus/issues/993))
    * Add man pages for commands ([#1005](https://github.com/jubatus/jubatus/issues/1005), [#1011](https://github.com/jubatus/jubatus/issues/1011))
    * Code cleanup ([#1003](https://github.com/jubatus/jubatus/issues/1003))

* Bug fixes
    * bandit: fix reset API returns false when called before MIX ([#994](https://github.com/jubatus/jubatus/issues/994), [#1007](https://github.com/jubatus/jubatus/issues/1007))
    * bandit: CHT replication level changed to 1 to avoid double counting ([#1017](https://github.com/jubatus/jubatus/issues/1017))
    * classifier: set_label is now merged using all_and in distributed environment ([#1002](https://github.com/jubatus/jubatus/issues/1002), [#1006](https://github.com/jubatus/jubatus/issues/1006))
    * nearest_neighbor: fix to print config on startup ([#984](https://github.com/jubatus/jubatus/issues/984), [#986](https://github.com/jubatus/jubatus/issues/986))
    * bandit: fix bandit client is not included in client.hpp ([#996](https://github.com/jubatus/jubatus/issues/996))
    * Fix push mixer not mixing rows correctly ([#990](https://github.com/jubatus/jubatus/issues/990), [#991](https://github.com/jubatus/jubatus/issues/991))
    * Fix skip mixer not choosing peers correctly ([#915](https://github.com/jubatus/jubatus/issues/915), [#995](https://github.com/jubatus/jubatus/issues/995), [#997](https://github.com/jubatus/jubatus/issues/997))
    * Fix error reporting of failures occured before initializing logger ([#982](https://github.com/jubatus/jubatus/issues/982), [#987](https://github.com/jubatus/jubatus/issues/987))
    * Fix sigwait thread race condition ([#988](https://github.com/jubatus/jubatus/issues/988), [#992](https://github.com/jubatus/jubatus/issues/992))
    * Fix cleanup race condition when ZooKeeper session expiry ([#967](https://github.com/jubatus/jubatus/issues/967), [#998](https://github.com/jubatus/jubatus/issues/998))
    * Fix IDL files missing from installation ([#1009](https://github.com/jubatus/jubatus/issues/1009), [#1010](https://github.com/jubatus/jubatus/issues/1010))
    * Fix C++ client tests not working ([#959](https://github.com/jubatus/jubatus/issues/959), [#1018](https://github.com/jubatus/jubatus/issues/1018))
    * Fix RPM packages does not declare clear version dependency ([#933](https://github.com/jubatus/jubatus/issues/933), [#1001](https://github.com/jubatus/jubatus/issues/1001))
    * Fix RPM packages to correctly generate debuginfo packages ([#970](https://github.com/jubatus/jubatus/issues/970), [#1000](https://github.com/jubatus/jubatus/issues/1000))

Release 0.7.2 - 2015/04/27
--------------------------

* Improvements
    * Improve jubaconv to accept configurations using plug-ins ([#963](https://github.com/jubatus/jubatus/issues/963))
    * Add example configuration files for combination feature ([#953](https://github.com/jubatus/jubatus/issues/953), [#983](https://github.com/jubatus/jubatus/issues/983))
    * bandit: update example configuration files to use assume_unrewarded option ([#972](https://github.com/jubatus/jubatus/issues/972))
    * classifier: fix set_label to use broadcast distribution ([#850](https://github.com/jubatus/jubatus/issues/850), [#979](https://github.com/jubatus/jubatus/issues/979))
    * Improve ZooKeeper connection log on reconnection ([#913](https://github.com/jubatus/jubatus/issues/913), [#977](https://github.com/jubatus/jubatus/issues/977))

* Bug fixes
    * nearest_neighbor: fix uninitialized status values ([#883](https://github.com/jubatus/jubatus/issues/883), [#978](https://github.com/jubatus/jubatus/issues/978))
    * anomaly: fix get_all_rows API returning duplicated rows ([#974](https://github.com/jubatus/jubatus/issues/974), [#975](https://github.com/jubatus/jubatus/issues/975))
    * Fix server does not stop when MIX protocol version mismatch was detected ([#955](https://github.com/jubatus/jubatus/issues/955), [#961](https://github.com/jubatus/jubatus/issues/961))

Release 0.7.1 - 2015/03/30
--------------------------

* Improvements
    * burst: Add clear API ([#919](https://github.com/jubatus/jubatus/issues/919), [#946](https://github.com/jubatus/jubatus/issues/946))
    * ZooKeeper logs can be rotated on SIGHUP ([#876](https://github.com/jubatus/jubatus/issues/876), [#896](https://github.com/jubatus/jubatus/issues/896))
    * get_status and get_diff can work in parallel ([#912](https://github.com/jubatus/jubatus/issues/912), [#941](https://github.com/jubatus/jubatus/issues/941))
    * jenerator refactoring ([#929](https://github.com/jubatus/jubatus/issues/929))
    * Change default ports used for RPC tests ([#934](https://github.com/jubatus/jubatus/issues/934))
    * Codes cleanup ([#917](https://github.com/jubatus/jubatus/issues/917), [#922](https://github.com/jubatus/jubatus/issues/922), [#938](https://github.com/jubatus/jubatus/issues/938), [#942](https://github.com/jubatus/jubatus/issues/942), [#965](https://github.com/jubatus/jubatus/issues/965))
    * Add language declarations to wscript ([#925](https://github.com/jubatus/jubatus/issues/925), [#930](https://github.com/jubatus/jubatus/issues/930))
    * Update to the latest waf-unittest ([#952](https://github.com/jubatus/jubatus/issues/952))

* Bug fixes
    * Fix segmentation fault on MIX failure ([#949](https://github.com/jubatus/jubatus/issues/949))
    * Fix RPC server to shutdown gracefully when ZK session expired ([#954](https://github.com/jubatus/jubatus/issues/954), [#960](https://github.com/jubatus/jubatus/issues/960))
    * Fix signal handling to always accept SIGTERM / SIGINT ([#956](https://github.com/jubatus/jubatus/issues/956), [#966](https://github.com/jubatus/jubatus/issues/966))
    * Fix proxies to exit with correct status ([#928](https://github.com/jubatus/jubatus/issues/928), [#936](https://github.com/jubatus/jubatus/issues/936))
    * Fix "stopping mixer thread" log displayed in standalone mode ([#916](https://github.com/jubatus/jubatus/issues/916), [#935](https://github.com/jubatus/jubatus/issues/935))
    * Fix jenerator test to work ([#937](https://github.com/jubatus/jubatus/issues/937))

Release 0.7.0 - 2015/02/23
--------------------------

* New machine learning service
    * Distributed Multi-Armed Bandit (jubabandit) ([#932](https://github.com/jubatus/jubatus/issues/932))

* Improvements
    * Add golang client (experimental) ([#870](https://github.com/jubatus/jubatus/issues/870), [#907](https://github.com/jubatus/jubatus/issues/907), [#909](https://github.com/jubatus/jubatus/issues/909), [#923](https://github.com/jubatus/jubatus/issues/923), )
    * Add support for combination feature ([#925](https://github.com/jubatus/jubatus/issues/925))
    * nearest_neighbor: Implement get_all_rows API ([#918](https://github.com/jubatus/jubatus/issues/918))
    * classifier: Add example file for NN-based classifier ([#921](https://github.com/jubatus/jubatus/issues/921))
    * Upgrade to MessagePack 0.5.9 ([#926](https://github.com/jubatus/jubatus/issues/926))
    * Update copyright ([#906](https://github.com/jubatus/jubatus/issues/906), [#920](https://github.com/jubatus/jubatus/issues/920), [#927](https://github.com/jubatus/jubatus/issues/927))

* Bug fixes
    * Fix memory leak when doing MIX ([#914](https://github.com/jubatus/jubatus/issues/914))
    * Fix RPC tests occasionally fails ([#905](https://github.com/jubatus/jubatus/issues/905))

Release 0.6.6 - 2014/12/22
--------------------------

* Improvements
    * Detect logger configuration error on startup ([#895](https://github.com/jubatus/jubatus/issues/895), [#902](https://github.com/jubatus/jubatus/issues/902))

Release 0.6.5 - 2014/11/25
--------------------------

* Improvements
    * Enable libstdc++ debug mode when configured using `--enable-debug` ([#887](https://github.com/jubatus/jubatus/issues/887), [#889](https://github.com/jubatus/jubatus/issues/889))

* Buf fixes
    * Fix thread ID in logs not printed properly on OS X ([#874](https://github.com/jubatus/jubatus/issues/874), [#894](https://github.com/jubatus/jubatus/issues/894))
    * Remove unused `--disable-eigen` configure option ([#890](https://github.com/jubatus/jubatus/issues/890), [#893](https://github.com/jubatus/jubatus/issues/893))

Release 0.6.4 - 2014/10/20
--------------------------

* New machine learning service
    * Distributed Burst Detection (jubaburst)

* Improvements
    * Compatibility verification when joining to cluster ([#864](https://github.com/jubatus/jubatus/issues/864), [#882](https://github.com/jubatus/jubatus/issues/882))

Release 0.6.3 - 2014/09/29
--------------------------

* Improvements
    * Add jubadump to RPM / DEB package ([#856](https://github.com/jubatus/jubatus/issues/856))

* Bug fixes
    * Fix jubactl to work without specifying "-X" option ([#872](https://github.com/jubatus/jubatus/issues/872))
    * Fix log4cxx error message displayed on startup ([#873](https://github.com/jubatus/jubatus/issues/873))

Release 0.6.2 - 2014/08/25
--------------------------

* Improvements
    * Reload logging configuration on SIGHUP ([#838](https://github.com/jubatus/jubatus/issues/838), [#861](https://github.com/jubatus/jubatus/issues/861))
    * Display plugin version when loaded ([#740](https://github.com/jubatus/jubatus/issues/740), [#865](https://github.com/jubatus/jubatus/issues/865))
    * Register itself as active after server is started ([#854](https://github.com/jubatus/jubatus/issues/854), [#863](https://github.com/jubatus/jubatus/issues/863))
    * Push mixers now excludes himself from MIX peer candidates ([#842](https://github.com/jubatus/jubatus/issues/842), [#860](https://github.com/jubatus/jubatus/issues/860))
* Bug fixes
    * anomaly: Fix add requets returing error when using light_lof ([#849](https://github.com/jubatus/jubatus/issues/849), [#853](https://github.com/jubatus/jubatus/issues/853))
    * Fix proxies does not work with push_mixer ([#803](https://github.com/jubatus/jubatus/issues/803))
    * Do not block update RPC request while acquiring ZooKeeper lock ([#618](https://github.com/jubatus/jubatus/issues/618), [#862](https://github.com/jubatus/jubatus/issues/862))
    * Fix IDL errors ([#851](https://github.com/jubatus/jubatus/issues/851), [#858](https://github.com/jubatus/jubatus/issues/858), [#859](https://github.com/jubatus/jubatus/issues/859))
    * Remove unused core_headers reference ([#811](https://github.com/jubatus/jubatus/issues/811), [#848](https://github.com/jubatus/jubatus/issues/848))

Release 0.6.1 - 2014/07/22
--------------------------

* Improvements
    * Support for OS X Mavericks ([#833](https://github.com/jubatus/jubatus/issues/833))
    * Add sanity check configure option ([#835](https://github.com/jubatus/jubatus/issues/835))
    * Fix linear_mixer to use interconnect_timeout ([#720](https://github.com/jubatus/jubatus/issues/720))
    * Add ABI version number to object file ([#812](https://github.com/jubatus/jubatus/issues/812))
    * [#825](https://github.com/jubatus/jubatus/issues/825), [#832](https://github.com/jubatus/jubatus/issues/832), [#847](https://github.com/jubatus/jubatus/issues/847)
* Bug fixes
    * Fix timed-out connection instances are left in the pool ([#836](https://github.com/jubatus/jubatus/issues/836), [#837](https://github.com/jubatus/jubatus/issues/837))

Release 0.6.0 - 2014/06/23
--------------------------

* New Features
    * Add unlearning feature with sticky ID handling ([#741](https://github.com/jubatus/jubatus/issues/741), [#756](https://github.com/jubatus/jubatus/issues/756))
    * Extend string_rules plug-in interface to support arbitrary values ([#658](https://github.com/jubatus/jubatus/issues/658), [#703](https://github.com/jubatus/jubatus/issues/703))
    * classifier: Add delete_class RPC method ([#364](https://github.com/jubatus/jubatus/issues/364))
    * recommender: Support clear_row RPC method when using nearest_neighbor_recommender ([#797](https://github.com/jubatus/jubatus/issues/797))
* Improvements
    * Separate algorithm components as jubatus_core repository
    * Change logging library to log4cxx ([#746](https://github.com/jubatus/jubatus/issues/746), [#807](https://github.com/jubatus/jubatus/issues/807), [#821](https://github.com/jubatus/jubatus/issues/821))
    * Improve availability when ZooKeeper failover occurs ([#52](https://github.com/jubatus/jubatus/issues/52), [#776](https://github.com/jubatus/jubatus/issues/776))
    * Strict validation of configuration parameter ([#547](https://github.com/jubatus/jubatus/issues/547), [#627](https://github.com/jubatus/jubatus/issues/627), [#754](https://github.com/jubatus/jubatus/issues/754), [#755](https://github.com/jubatus/jubatus/issues/755))
    * Improve error handling regarding RPC connection errors ([#734](https://github.com/jubatus/jubatus/issues/734), [#782](https://github.com/jubatus/jubatus/issues/782), [#783](https://github.com/jubatus/jubatus/issues/783))
    * Default number of threads for proxies changed to 4 ([#753](https://github.com/jubatus/jubatus/issues/753), [#810](https://github.com/jubatus/jubatus/issues/810))
    * Name of saved model files now contain engine name ([#709](https://github.com/jubatus/jubatus/issues/709), [#765](https://github.com/jubatus/jubatus/issues/765))
    * Log message improvements ([#791](https://github.com/jubatus/jubatus/issues/791), [#822](https://github.com/jubatus/jubatus/issues/822))
    * Log path of loaded plugins ([#713](https://github.com/jubatus/jubatus/issues/713), [#771](https://github.com/jubatus/jubatus/issues/771))
    * More example config files added ([#795](https://github.com/jubatus/jubatus/issues/795), [#818](https://github.com/jubatus/jubatus/issues/818))
    * nearest_neighbor: method name changed from {similar,neighbor}_row_from_data to {similar,neighbor}_row_from_datum to be consistent with recommender ([#564](https://github.com/jubatus/jubatus/issues/564), [#809](https://github.com/jubatus/jubatus/issues/809))
    * anomaly: add RPC method now works with both lof and light_lof ([#737](https://github.com/jubatus/jubatus/issues/737))
    * [#645](https://github.com/jubatus/jubatus/issues/645), [#742](https://github.com/jubatus/jubatus/issues/742), [#767](https://github.com/jubatus/jubatus/issues/767), [#772](https://github.com/jubatus/jubatus/issues/772), [#773](https://github.com/jubatus/jubatus/issues/773), [#774](https://github.com/jubatus/jubatus/issues/774), [#777](https://github.com/jubatus/jubatus/issues/777), [#784](https://github.com/jubatus/jubatus/issues/784), [#789](https://github.com/jubatus/jubatus/issues/789), [#794](https://github.com/jubatus/jubatus/issues/794), [#823](https://github.com/jubatus/jubatus/issues/823), [#830](https://github.com/jubatus/jubatus/issues/830)
* Bug fixes
    * binary_rule now accept ``except`` key ([#792](https://github.com/jubatus/jubatus/issues/792))
    * Calling do_mix RPC method for standalone mode now returns error correctly ([#798](https://github.com/jubatus/jubatus/issues/798), [#808](https://github.com/jubatus/jubatus/issues/808))
    * Jubatus servers now leave cluster before RPC server shutdown ([#593](https://github.com/jubatus/jubatus/issues/593), [#813](https://github.com/jubatus/jubatus/issues/813))

Release 0.5.4 - 2014/04/28
--------------------------

* New Features  
    * clustering: Add clear RPC method ([#579](https://github.com/jubatus/jubatus/issues/579))
* Improvements  
    * server: Fix loading order of plugin ([#743](https://github.com/jubatus/jubatus/issues/743))
    * server: Result of get_status RPC now contains absolute path ([#749](https://github.com/jubatus/jubatus/issues/749))
    * clustering: Remove unneeded debug code([#671](https://github.com/jubatus/jubatus/issues/671))
* Bug fixes  
    * server: Linear mixer did not terminated in correct order ([#732](https://github.com/jubatus/jubatus/issues/732))
    * clustering: Fix forgetting factor's behavior ([#704](https://github.com/jubatus/jubatus/issues/704))

Release 0.5.3 - 2014/03/31
--------------------------

* New Features
    * classifier: Getter/setter methods to labelset of classifier ([#655](https://github.com/jubatus/jubatus/issues/655))
    * client: Add accessors to get/set cluster name in C++ client ([#668](https://github.com/jubatus/jubatus/issues/668))
    * client: Add do_mix RPC method in client ([#700](https://github.com/jubatus/jubatus/issues/700))

* Improvements
    * core: Eliminate cmath ([#677](https://github.com/jubatus/jubatus/issues/677))
    * fv_converter: Avoid using types depends on CPU arch (64-bit/32-bit) for serialized members ([#692](https://github.com/jubatus/jubatus/issues/692))
    * jenerator: Use relative import for python 3 ([#712](https://github.com/jubatus/jubatus/issues/712))
    * server: Disable checking ID when loading models ([#679](https://github.com/jubatus/jubatus/issues/679))
    * server: Detect IO errors in save ([#698](https://github.com/jubatus/jubatus/issues/698))
    * server: Refine mix counting message ([#552](https://github.com/jubatus/jubatus/issues/552))
    * server: MIX runs only updated model ([#181](https://github.com/jubatus/jubatus/issues/181))
    * server: Remove unused annotations in IDL ([#714](https://github.com/jubatus/jubatus/issues/714))
    * proxy: Print log when error occurred during proxy is forwarding requests ([#733](https://github.com/jubatus/jubatus/issues/733))

* Bugfix
    * clustering: Fix clustering test ([#690](https://github.com/jubatus/jubatus/issues/690))
    * clustering: Eliminate random number without seed in clustering tests ([#718](https://github.com/jubatus/jubatus/issues/718))
    * recommender: Fix recommender get_all_rows distribution mode to random ([#683](https://github.com/jubatus/jubatus/issues/683))
    * recommender: Fix bit_index_storage to erase rows with empty vector on MIX ([#684](https://github.com/jubatus/jubatus/issues/684))
    * recommender: Fix bit_index and inverted_index erase rows locally ([#659](https://github.com/jubatus/jubatus/issues/659))
    * recommender: Modify behavior of remove_row of lsh_index_storage before/after MIX ([#681](https://github.com/jubatus/jubatus/issues/681))
    * server: Fix mixer can go to infinite loop ([#711](https://github.com/jubatus/jubatus/issues/711))
    * server: Fix dead-lock caused by re-entrant lock acquisition over put_diff RPC ([#723](https://github.com/jubatus/jubatus/issues/723))
    * server: Fix RPC error handling in linear_mixer ([#729](https://github.com/jubatus/jubatus/issues/729))
    * server: Fix load RPC breaks model  ([#721](https://github.com/jubatus/jubatus/issues/721))


Release 0.5.2 - 2014/02/24
--------------------------

* Improvements
    * Fault-tolerant weight-manager ([#660](https://github.com/jubatus/jubatus/issues/660))
    * Add do_mix RPC to manually trigger MIX in distributed mode ([#653](https://github.com/jubatus/jubatus/issues/653))
    * Allow config file more than 1 KiB in distributed mode ([#617](https://github.com/jubatus/jubatus/issues/617), [#624](https://github.com/jubatus/jubatus/issues/624))
    * Print model version on MIX ([#479](https://github.com/jubatus/jubatus/issues/479), [#649](https://github.com/jubatus/jubatus/issues/649))
    * ``classifier`` does not return results whose scores are zero ([#216](https://github.com/jubatus/jubatus/issues/216))
    * Remove unused fields and functions ([#639](https://github.com/jubatus/jubatus/issues/639), [#643](https://github.com/jubatus/jubatus/issues/643))
    * More test code added for nearest neighbor ([#529](https://github.com/jubatus/jubatus/issues/529), [#652](https://github.com/jubatus/jubatus/issues/652))
    * More test code added for clustering ([#650](https://github.com/jubatus/jubatus/issues/650))
    * Code style and portability fix ([#632](https://github.com/jubatus/jubatus/issues/632), [#647](https://github.com/jubatus/jubatus/issues/647))
    * Automatically test if all the IDL elements exist in API reference ([#175](https://github.com/jubatus/jubatus/issues/175))

* Bug fix
    * IDs are mistakenly reused after save/load in jubaanomaly ([#613](https://github.com/jubatus/jubatus/issues/613), [#661](https://github.com/jubatus/jubatus/issues/661))
    * Fix forgetting parameter in jubaclustering ([#673](https://github.com/jubatus/jubatus/issues/673))
    * Fix misuse of C math functions ([#663](https://github.com/jubatus/jubatus/issues/663), [#664](https://github.com/jubatus/jubatus/issues/664))
    * Some header files are not installed ([#666](https://github.com/jubatus/jubatus/issues/666), [#674](https://github.com/jubatus/jubatus/issues/674), [#678](https://github.com/jubatus/jubatus/issues/678))
    * jubatus_clustering library is missing in pkg-config ([#631](https://github.com/jubatus/jubatus/issues/631), [#665](https://github.com/jubatus/jubatus/issues/665))
    * Fix JSON unit test failure under 32-bit Linux environment ([#636](https://github.com/jubatus/jubatus/issues/636))
    * Jubatus logo is broken ([#635](https://github.com/jubatus/jubatus/issues/635))


Release 0.5.1 - 2014/01/27
--------------------------

* Improvements
    * Add get_status to proxy ([#78](https://github.com/jubatus/jubatus/issues/78), [#612](https://github.com/jubatus/jubatus/issues/612))
    * Daemon option ([#409](https://github.com/jubatus/jubatus/issues/409))
    * Add a build option to disable including Eigen ([#542](https://github.com/jubatus/jubatus/issues/542))
    * Fix compile error in Mac OS X ([#553](https://github.com/jubatus/jubatus/issues/553))
    * online model copy in classifier ([#590](https://github.com/jubatus/jubatus/issues/590))
    * Check permission of directory specified by --datadir ([#599](https://github.com/jubatus/jubatus/issues/599))
    * Raise exception if unsupported mix strategy name is specified ([#611](https://github.com/jubatus/jubatus/issues/611), [#600](https://github.com/jubatus/jubatus/issues/600))
    * Disabling mix if parameter 0 is given ([#623](https://github.com/jubatus/jubatus/issues/623))
    * Validate range of command-line option ([#626](https://github.com/jubatus/jubatus/issues/626))
    * [#270](https://github.com/jubatus/jubatus/issues/270), [#477](https://github.com/jubatus/jubatus/issues/477), [#574](https://github.com/jubatus/jubatus/issues/574), [#622](https://github.com/jubatus/jubatus/issues/622)

* Bugfix
    * Segfault related with ZooKeeper connection ([#483](https://github.com/jubatus/jubatus/issues/483), [#486](https://github.com/jubatus/jubatus/issues/486), [#484](https://github.com/jubatus/jubatus/issues/484))
    * fixed_size_heap may cause access violation ([#573](https://github.com/jubatus/jubatus/issues/573))
    * save/load of nearest_neighbor does not work correctly ([#567](https://github.com/jubatus/jubatus/issues/567))
    * nearest_neighbor_num is set to reverse_nearest_neighbor_num in lof ([#563](https://github.com/jubatus/jubatus/issues/563))
    * Not work correctly when specified --rpc-port=0 ([#605](https://github.com/jubatus/jubatus/issues/605))


Release 0.5.0 - 2013/11/22
--------------------------

* New machine learning service
    * Distributed Nearest Neighbor (jubanearest_neighbor)
    * Distributed Clustering (jubaclustering)

* New Features
    * Load model data on server startup ([#222](https://github.com/jubatus/jubatus/issues/222), [#65](https://github.com/jubatus/jubatus/issues/65))
    * Binary feature in datum ([#137](https://github.com/jubatus/jubatus/issues/137), [#473](https://github.com/jubatus/jubatus/issues/473))
    * Provide jubadump command ([#178](https://github.com/jubatus/jubatus/issues/178))

      * https://github.com/jubatus/jubadump

* Backward Incompatible Changes
    * New model data format ([#400](https://github.com/jubatus/jubatus/issues/400), [#475](https://github.com/jubatus/jubatus/issues/475))
    * Rename jubakeeper to jubaproxy ([#260](https://github.com/jubatus/jubatus/issues/260), [#451](https://github.com/jubatus/jubatus/issues/451))
    * Unify config parameter name to "hash_num", old names were bit_num, bitnum and lsh_num ([#446](https://github.com/jubatus/jubatus/issues/446), [#454](https://github.com/jubatus/jubatus/issues/454))
    * New client interface

* Improvements
    * Replace re2 with oniguruma regular expression library ([#361](https://github.com/jubatus/jubatus/issues/361), [#465](https://github.com/jubatus/jubatus/issues/465), [#471](https://github.com/jubatus/jubatus/issues/471), [#494](https://github.com/jubatus/jubatus/issues/494))
    * Remove pficommon dependency ([#467](https://github.com/jubatus/jubatus/issues/467))
    * Activate options for distributed mode in standalone mode ([#445](https://github.com/jubatus/jubatus/issues/445))
    * Report redundant configuration as error ([#484](https://github.com/jubatus/jubatus/issues/484), [#489](https://github.com/jubatus/jubatus/issues/489))
    * Optional configuration ([#134](https://github.com/jubatus/jubatus/issues/134), [#491](https://github.com/jubatus/jubatus/issues/491))
    * Action that actor node is deleted from zookeeper should means server shutdown ([#492](https://github.com/jubatus/jubatus/issues/492), [#499](https://github.com/jubatus/jubatus/issues/499))
    * Show cause of error when MIX is failed ([#478](https://github.com/jubatus/jubatus/issues/478))
    * Stop loading invalid model file ([#468](https://github.com/jubatus/jubatus/issues/468))
    * Output logs that server was stopped by signal ([#505](https://github.com/jubatus/jubatus/issues/505), [#515](https://github.com/jubatus/jubatus/issues/515))
    * Jubatus servers should be terminated gracefully when ZK session expired ([#504](https://github.com/jubatus/jubatus/issues/504), [#519](https://github.com/jubatus/jubatus/issues/519))
    * Do not install proxy related headers when disabled zookeeper built ([#517](https://github.com/jubatus/jubatus/issues/517), [#526](https://github.com/jubatus/jubatus/issues/526))
    * jenerator ([#174](https://github.com/jubatus/jubatus/issues/174), [#205](https://github.com/jubatus/jubatus/issues/205), [#306](https://github.com/jubatus/jubatus/issues/306), [#357](https://github.com/jubatus/jubatus/issues/357), [#359](https://github.com/jubatus/jubatus/issues/359), [#378](https://github.com/jubatus/jubatus/issues/378), [#399](https://github.com/jubatus/jubatus/issues/399), [#402](https://github.com/jubatus/jubatus/issues/402), [#431](https://github.com/jubatus/jubatus/issues/431), [#432](https://github.com/jubatus/jubatus/issues/432), [#434](https://github.com/jubatus/jubatus/issues/434), [#453](https://github.com/jubatus/jubatus/issues/453), [#456](https://github.com/jubatus/jubatus/issues/456), [#466](https://github.com/jubatus/jubatus/issues/466), [#501](https://github.com/jubatus/jubatus/issues/501))
    * [#412](https://github.com/jubatus/jubatus/issues/412), [#450](https://github.com/jubatus/jubatus/issues/450), [#447](https://github.com/jubatus/jubatus/issues/447), [#438](https://github.com/jubatus/jubatus/issues/438), [#426](https://github.com/jubatus/jubatus/issues/426)

* Bugfix
    * Make complete_row not weight similarities ([#413](https://github.com/jubatus/jubatus/issues/413), [#452](https://github.com/jubatus/jubatus/issues/452))
    * Fix corrupted DLOG output in zk::remove ([#423](https://github.com/jubatus/jubatus/issues/423), [#424](https://github.com/jubatus/jubatus/issues/424))
    * C++ client round down the timeout ([#269](https://github.com/jubatus/jubatus/issues/269))
    * Fix invalid use of iterator in inverted_index_storage ([#498](https://github.com/jubatus/jubatus/issues/498))
    * Check if a plugin dose not return null ([#44](https://github.com/jubatus/jubatus/issues/44)


Release 0.4.5 - 2013/07/22
--------------------------

* Improvements
    * Add options to specify ZooKeeper/Interconnect timeout to server/keeper ([#344](https://github.com/jubatus/jubatus/issues/344))
    * Test failure on 32bit ubuntu ([#349](https://github.com/jubatus/jubatus/issues/349), [#396](https://github.com/jubatus/jubatus/issues/396))
    * Fix jenerate install path ([#355](https://github.com/jubatus/jubatus/issues/355), [#404](https://github.com/jubatus/jubatus/issues/404))
    * Change error message when mecab.h is not found ([#408](https://github.com/jubatus/jubatus/issues/408))
    * Fix include file ([#169](https://github.com/jubatus/jubatus/issues/169), [#410](https://github.com/jubatus/jubatus/issues/410))
    * [#416](https://github.com/jubatus/jubatus/issues/416)

* Bugfix
    * Implement graceful exit  ([#317](https://github.com/jubatus/jubatus/issues/317), [#411](https://github.com/jubatus/jubatus/issues/411), [#419](https://github.com/jubatus/jubatus/issues/419))
    * Fix mix interval_{sec,count} added by 1 ([#340](https://github.com/jubatus/jubatus/issues/340))
    * Fix get_status returns uninitialized values issue ([#377](https://github.com/jubatus/jubatus/issues/377), [#406](https://github.com/jubatus/jubatus/issues/406))
    * Generate random vectors in make_random. fixes ([#398](https://github.com/jubatus/jubatus/issues/398), [#401](https://github.com/jubatus/jubatus/issues/401))
    * Fix insufficient -l flags in jubatus.pc ([#403](https://github.com/jubatus/jubatus/issues/403))
    * Fix linear_mixer.ticktime returns not integer  ([#418](https://github.com/jubatus/jubatus/issues/418))
    * [#394](https://github.com/jubatus/jubatus/issues/394)


Release 0.4.4 - 2013/06/21
--------------------------

* Improvements
    * Refactor ([#323](https://github.com/jubatus/jubatus/issues/323), [#332](https://github.com/jubatus/jubatus/issues/332), [#367](https://github.com/jubatus/jubatus/issues/367))
    * Make juba.*keeper to allow 30 seconds or over as timeout time ([#330](https://github.com/jubatus/jubatus/issues/330))
    * New jenerator ([#373](https://github.com/jubatus/jubatus/issues/373))
    * Add CONTRIBUTING.md ([#376](https://github.com/jubatus/jubatus/issues/376), [#387](https://github.com/jubatus/jubatus/issues/387))
    * [#188](https://github.com/jubatus/jubatus/issues/188), [#322](https://github.com/jubatus/jubatus/issues/322), [#333](https://github.com/jubatus/jubatus/issues/333), [#354](https://github.com/jubatus/jubatus/issues/354), [#390](https://github.com/jubatus/jubatus/issues/390)

* Bugfix
    * Fix jubavisor to detect child process' exec failure ([#215](https://github.com/jubatus/jubatus/issues/215), [#362](https://github.com/jubatus/jubatus/issues/362))
    * Eliminate deadlock ([#329](https://github.com/jubatus/jubatus/issues/329), [#331](https://github.com/jubatus/jubatus/issues/331), [#375](https://github.com/jubatus/jubatus/issues/375))
    * Fix jubactl's save and load ([#342](https://github.com/jubatus/jubatus/issues/342), [#383](https://github.com/jubatus/jubatus/issues/383), [#384](https://github.com/jubatus/jubatus/issues/384))
    * Fix jubactl's segfault when using -N option ([#363](https://github.com/jubatus/jubatus/issues/363), [#388](https://github.com/jubatus/jubatus/issues/388))
    * [#315](https://github.com/jubatus/jubatus/issues/315), [#319](https://github.com/jubatus/jubatus/issues/319), [#320](https://github.com/jubatus/jubatus/issues/320), [#327](https://github.com/jubatus/jubatus/issues/327), [#348](https://github.com/jubatus/jubatus/issues/348), [#358](https://github.com/jubatus/jubatus/issues/358), [#381](https://github.com/jubatus/jubatus/issues/381), [#385](https://github.com/jubatus/jubatus/issues/385), [#386](https://github.com/jubatus/jubatus/issues/386)

Release 0.4.3 - 2013/04/19
--------------------------

* Improvements
    * Support Python 2.4 for building ([#296](https://github.com/jubatus/jubatus/issues/296))
    * Code generator 'jenerator' supports Ruby and Python Client
    * Divide server into ML module and RPC server ([#264](https://github.com/jubatus/jubatus/issues/264), [#311](https://github.com/jubatus/jubatus/issues/311))
    * Fixed Naming rule on some machine learning algorithms ([#257](https://github.com/jubatus/jubatus/issues/257), [#299](https://github.com/jubatus/jubatus/issues/299))
    * [#95](https://github.com/jubatus/jubatus/issues/95), [#249](https://github.com/jubatus/jubatus/issues/249), [#290](https://github.com/jubatus/jubatus/issues/290), [#293](https://github.com/jubatus/jubatus/issues/293), [#303](https://github.com/jubatus/jubatus/issues/303), [#304](https://github.com/jubatus/jubatus/issues/304), [#307](https://github.com/jubatus/jubatus/issues/307), [#312](https://github.com/jubatus/jubatus/issues/312), [#313](https://github.com/jubatus/jubatus/issues/313), [#314](https://github.com/jubatus/jubatus/issues/314), [#318](https://github.com/jubatus/jubatus/issues/318)

* Bugfix
    * anomaly: doesn't use weight_manager in fv_converter ([#309](https://github.com/jubatus/jubatus/issues/309))
    * classifier: PA2 doesn't use config ([#302](https://github.com/jubatus/jubatus/issues/302))
    * [#301](https://github.com/jubatus/jubatus/issues/301)


Release 0.4.2 - 2013/03/15
--------------------------

* Improvements
    * Feature extraction configration supports exception rules ([#253](https://github.com/jubatus/jubatus/issues/253))
    * Add 'clear' method for classifier, regression and stat ([#200](https://github.com/jubatus/jubatus/issues/200), [#279](https://github.com/jubatus/jubatus/issues/279))
    * Keeper supports configuration of session pool ([#266](https://github.com/jubatus/jubatus/issues/266))
    * Add 'get_client' method for each clients (related [#244](https://github.com/jubatus/jubatus/issues/244))
    * Check if thread local variables are enable in configure ([#283](https://github.com/jubatus/jubatus/issues/283))
    * Output logs when server started ([#258](https://github.com/jubatus/jubatus/issues/258))
    * Output logs when server received signal ([#208](https://github.com/jubatus/jubatus/issues/208))

* Bugfix
    * fv_converter may revert wrong feature ([#247](https://github.com/jubatus/jubatus/issues/247))
    * Fix PA update equation ([#254](https://github.com/jubatus/jubatus/issues/254))
    * Fix CW update equation ([#277](https://github.com/jubatus/jubatus/issues/277))
    * Segfaults when point-to-point (tap) interface is installed ([#273](https://github.com/jubatus/jubatus/issues/273))
    * recommender/anomaly: does not call clear() for weight manager ([#282](https://github.com/jubatus/jubatus/issues/282))
    * ux_splitter plug-in does not raise error when directory is specified for dict_path ([#286](https://github.com/jubatus/jubatus/issues/286))
    * [#229](https://github.com/jubatus/jubatus/issues/229), [#263](https://github.com/jubatus/jubatus/issues/263), [#267](https://github.com/jubatus/jubatus/issues/267), [#271](https://github.com/jubatus/jubatus/issues/271), [#278](https://github.com/jubatus/jubatus/issues/278)


Release 0.4.1 - 2013/02/15
--------------------------

* Improvements
    * New code generator 'jenerator' for framework users ([#240](https://github.com/jubatus/jubatus/issues/240))
    * Applied coding rules based on Google C++ Style Guide
    * jubaconv accepts v0.4.x configuration format ([#223](https://github.com/jubatus/jubatus/issues/223), [#241](https://github.com/jubatus/jubatus/issues/241))
    * jubaconfig validates JSON syntax of configuration ([#226](https://github.com/jubatus/jubatus/issues/226), [#245](https://github.com/jubatus/jubatus/issues/245))
    * server/keeper behaves more stably in distributed mode when failed to start listening ([#201](https://github.com/jubatus/jubatus/issues/201))
    * pkg-config manifest for Jubatus clients ([#228](https://github.com/jubatus/jubatus/issues/228))

* Bugfix
    * jubastat returns min/max from values only the current window ([#238](https://github.com/jubatus/jubatus/issues/238), [#242](https://github.com/jubatus/jubatus/issues/242))
    * [#230](https://github.com/jubatus/jubatus/issues/230), [#231](https://github.com/jubatus/jubatus/issues/231), [#233](https://github.com/jubatus/jubatus/issues/233), [#234](https://github.com/jubatus/jubatus/issues/234), [#235](https://github.com/jubatus/jubatus/issues/235), [#237](https://github.com/jubatus/jubatus/issues/237), [#248](https://github.com/jubatus/jubatus/issues/248)


Release 0.4.0 - 2013/01/11
--------------------------

* New machine learning service
    * Distributed Anomaly Detection (jubaanomaly)
        * Calculate anomaly measure value

* Improvements
    * Change RPC implementation to msgpack-rpc based ([#27](https://github.com/jubatus/jubatus/issues/27))
        * [ATTENTION] Requires jubatus-mpio and jubatus-msgpack-rpc to install
        * Add mpidl's output converter 'mpidlconv' ([#210](https://github.com/jubatus/jubatus/issues/210))
    * Remove set_config API
        * Standalone mode: specify config file using command option '-f, --configpath'
        * Multinode mode: store config data to Zookeeper using jubaconfig ([#164](https://github.com/jubatus/jubatus/issues/164))
    * More flexible configration ([#38](https://github.com/jubatus/jubatus/issues/38))
        * Support hyper-parameters ([#197](https://github.com/jubatus/jubatus/issues/197))
    * Commonize name of variables and functions ([#203](https://github.com/jubatus/jubatus/issues/203))
    * Add or Change command options
        * Add bind IP address option '-b, --listen_addr' ([#152](https://github.com/jubatus/jubatus/issues/152))
        * Add bind network interfance option '-B, --listen_if' ([#152](https://github.com/jubatus/jubatus/issues/152), [#214](https://github.com/jubatus/jubatus/issues/214))
        * Check if logging directory specified by '-l, --logdir' is writeable ([#206](https://github.com/jubatus/jubatus/issues/206))
        * Add verbosity of log messages option '-e, --loglevel' ([#207](https://github.com/jubatus/jubatus/issues/207))
        * Add configuration file option '-f, --configpath'
        * Change '-d, --tmpdir' to '-d, --datadir' ([#198](https://github.com/jubatus/jubatus/issues/198))
    * Improve logging
        * Not separate log file for each log level ([#207](https://github.com/jubatus/jubatus/issues/207))
        * Add start save/load logs ([#195](https://github.com/jubatus/jubatus/issues/195))
        * Add many debug logs

* Bugfix
    * Client symbols may conflict because of using same namespace ([#84](https://github.com/jubatus/jubatus/issues/84))
    * Fix shortest_path when target is found before reaching landmark ([#177](https://github.com/jubatus/jubatus/issues/177))
    * Commonize RPC return types and values ([#193](https://github.com/jubatus/jubatus/issues/193))
    * Segfaults when plugin throws JUBATUS_EXCEPTION ([#211](https://github.com/jubatus/jubatus/issues/211))
    * Fix classifier AROW hyper-parameter conversion ([#225](https://github.com/jubatus/jubatus/issues/225))
    * [#86](https://github.com/jubatus/jubatus/issues/86), [#184](https://github.com/jubatus/jubatus/issues/184), [#204](https://github.com/jubatus/jubatus/issues/204), [#213](https://github.com/jubatus/jubatus/issues/213), [#219](https://github.com/jubatus/jubatus/issues/219)

* Refactoring
    * [#186](https://github.com/jubatus/jubatus/issues/186), [#187](https://github.com/jubatus/jubatus/issues/187), [#191](https://github.com/jubatus/jubatus/issues/191), [#192](https://github.com/jubatus/jubatus/issues/192), [#199](https://github.com/jubatus/jubatus/issues/199)


Release 0.3.4 - 2012/11/26
--------------------------

* Improvements
    * Add --logdir option
    * Add --enable-debug option to configure ([#130](https://github.com/jubatus/jubatus/issues/130))
    * Catch bad cast of fv_converter ([#170](https://github.com/jubatus/jubatus/issues/170))

* Bugfix
    * Plugin basename specification does not work correctly ([#57](https://github.com/jubatus/jubatus/issues/57))
    * MIX put_diff/get_diff and update/analyze RPC can be executed on the same time ([#171](https://github.com/jubatus/jubatus/issues/171))
    * [#121](https://github.com/jubatus/jubatus/issues/121), [#131](https://github.com/jubatus/jubatus/issues/131), [#136](https://github.com/jubatus/jubatus/issues/136), [#150](https://github.com/jubatus/jubatus/issues/150), [#155](https://github.com/jubatus/jubatus/issues/155), [#156](https://github.com/jubatus/jubatus/issues/156), [#157](https://github.com/jubatus/jubatus/issues/157), [#160](https://github.com/jubatus/jubatus/issues/160), [#163](https://github.com/jubatus/jubatus/issues/163), [#165](https://github.com/jubatus/jubatus/issues/165), [#167](https://github.com/jubatus/jubatus/issues/167), [#172](https://github.com/jubatus/jubatus/issues/172), [#179](https://github.com/jubatus/jubatus/issues/179), [#180](https://github.com/jubatus/jubatus/issues/180)


Release 0.3.3 - 2012/10/29
--------------------------

* Improvements
    * deb package ([#14](https://github.com/jubatus/jubatus/issues/14))
    * Jubatus loads plugin from default directory ([#57](https://github.com/jubatus/jubatus/issues/57))
    * Add hash_max_size option to learn in fixed-size memory ([#67](https://github.com/jubatus/jubatus/issues/67))
    * OS X Homebrew packaging ([#116](https://github.com/jubatus/jubatus/issues/116))
    * GCC compilation version <= 4.2 when zookeeper enabled ([#60](https://github.com/jubatus/jubatus/issues/60))
    * Experimental support for Clang compilation ([#100](https://github.com/jubatus/jubatus/issues/100))
    * Make the timeout smaller in unittest
    * libmecab_splitter works well in multi-thread environment, and now only support mecab ver. 0.99 or later
    * word_splitter::split method is now constant
    * global_id_generator(standalone-mode) for graph, that supports 32 bit environment ([#135](https://github.com/jubatus/jubatus/issues/135))
    * Use (document_frequency + 1) to calculate IDF weight to avoid inifinity

* Bugfix
    * [#94](https://github.com/jubatus/jubatus/issues/94), [#104](https://github.com/jubatus/jubatus/issues/104), [#106](https://github.com/jubatus/jubatus/issues/106), [#108](https://github.com/jubatus/jubatus/issues/108), [#110](https://github.com/jubatus/jubatus/issues/110), [#111](https://github.com/jubatus/jubatus/issues/111), [#113](https://github.com/jubatus/jubatus/issues/113), [#114](https://github.com/jubatus/jubatus/issues/114), [#117](https://github.com/jubatus/jubatus/issues/117), [#118](https://github.com/jubatus/jubatus/issues/118), [#124](https://github.com/jubatus/jubatus/issues/124), [#126](https://github.com/jubatus/jubatus/issues/126), [#129](https://github.com/jubatus/jubatus/issues/129), [#133](https://github.com/jubatus/jubatus/issues/133), [#138](https://github.com/jubatus/jubatus/issues/138), [#139](https://github.com/jubatus/jubatus/issues/139), [#146](https://github.com/jubatus/jubatus/issues/146), [#148](https://github.com/jubatus/jubatus/issues/148)


Release 0.3.2 - 2012/09/21
--------------------------

* Improvements
    * jubavisor/jubactl support jubatus server options ([#75](https://github.com/jubatus/jubatus/issues/75))
    * jubadoc: document generator (.idl => .rst) ([#88](https://github.com/jubatus/jubatus/issues/88))
    * jenerator: enabled -o option to specify output directory
    * yum (RPM) packaging ([#40](https://github.com/jubatus/jubatus/issues/40))

* Bugfix
    * [#51](https://github.com/jubatus/jubatus/issues/51), [#76](https://github.com/jubatus/jubatus/issues/76), [#77](https://github.com/jubatus/jubatus/issues/77), [#79](https://github.com/jubatus/jubatus/issues/79), [#83](https://github.com/jubatus/jubatus/issues/83), [#90](https://github.com/jubatus/jubatus/issues/90), [#91](https://github.com/jubatus/jubatus/issues/91), [#96](https://github.com/jubatus/jubatus/issues/96), [#98](https://github.com/jubatus/jubatus/issues/98), [#99](https://github.com/jubatus/jubatus/issues/99), [#100](https://github.com/jubatus/jubatus/issues/100), [#101](https://github.com/jubatus/jubatus/issues/101), [#102](https://github.com/jubatus/jubatus/issues/102), [#103](https://github.com/jubatus/jubatus/issues/103)


Release 0.3.1 - 2012/07/20
--------------------------

* Improvements
    * RPC enhances to many exceptions and provide new error handling interface ([#49](https://github.com/jubatus/jubatus/issues/49))
    * JSON interface for set_config APIs ([#44](https://github.com/jubatus/jubatus/issues/44))
    * jubavisor close zk connection correctly ([#74](https://github.com/jubatus/jubatus/issues/74))

* Bugfix
    * [#73](https://github.com/jubatus/jubatus/issues/73), [#69](https://github.com/jubatus/jubatus/issues/69), [#66](https://github.com/jubatus/jubatus/issues/66), [#65](https://github.com/jubatus/jubatus/issues/65)


Release 0.3.0 - 2012/06/29
--------------------------

* Improvements
    * Distributed Graph Processing
        * Centrality computation
        * Shortest path search
    * New neighbor-search algorithm for recommender: minhash
    * installs pkgconfig file ([#42](https://github.com/jubatus/jubatus/issues/42), jubatus.pc)
    * jubavisor handling signal ([#53](https://github.com/jubatus/jubatus/issues/53))
    * Exception handling and error outputs ([#55](https://github.com/jubatus/jubatus/issues/55))

* Bugfix
    * internal API get_storage implemented again ([#21](https://github.com/jubatus/jubatus/issues/21))
    * Forgot ignoring signal in keeper [#47](https://github.com/jubatus/jubatus/issues/47)
    * [#54](https://github.com/jubatus/jubatus/issues/54), [#45](https://github.com/jubatus/jubatus/issues/45), [#15](https://github.com/jubatus/jubatus/issues/15)


Release 0.2.3 - 2012/06/08
--------------------------

* Improvements
    * Asynchronous call to multiple servers at once, both keeper and mix - common/mprpc
    * Refactor generator
    * Error message improve
    * Timeout in unittest expanded

* Bugfix
    * jubactl doesn't work ver 0.2 and later [#13](https://github.com/jubatus/jubatus/issues/13)
    * jubavisor doesn't work on daemon mode [#5](https://github.com/jubatus/jubatus/issues/5)
    * Asynchronous mprpc client critical bug
    * [#47](https://github.com/jubatus/jubatus/issues/47), [#50](https://github.com/jubatus/jubatus/issues/50), [#34](https://github.com/jubatus/jubatus/issues/34), [#36](https://github.com/jubatus/jubatus/issues/36), [#37](https://github.com/jubatus/jubatus/issues/37), [#31](https://github.com/jubatus/jubatus/issues/31), [#19](https://github.com/jubatus/jubatus/issues/19), and other small bugfix


Release 0.2.2 - 2012/04/06
--------------------------

* Improvements
    * Simpler interfaces at classifier, regression and recommender
        * Clients are *NOT COMPATIBLE* with previous releases
    * Now mix works concurrently in multiple threads (except tf-idf counting)
    * Asynchronous RPC to multiple servers at once
    * Add --version option
    * Interface description language changed from C++-like to Annotated MessagePack-IDL
    * Minor error handling
    * A bit more tested than previous releases

* Bugfix
    * [#30](https://github.com/jubatus/jubatus/issues/30), [#29](https://github.com/jubatus/jubatus/issues/29), [#22](https://github.com/jubatus/jubatus/issues/22)


Release 0.2.1 - 2012/03/13
--------------------------

* Bugfix
    * [#28](https://github.com/jubatus/jubatus/issues/28)


Release 0.2.0 - 2012/02/16
--------------------------

* New Features
    * recommender
        * support fast similar item search, real-time update, distributed data management
        * inverted index : exact result, fast search
        * locality sensitive hash : approximate result, fast search, small working space
    * regression
        * online SVR using passive agressive algorithm
        * as fast as current classifier
    * stat
        * a Key(string)-Value(queue<double>)
        * O(1) cost of getting sum, standard deviation, max, min, statistic moments for each queue
    * server framework
        * less-tightly coupled distributed processing framework with each ML implementation
        * idl & code generator - make it easy to write own jubatus system
        * removed public release of client libraries (so easy to generate!)
        * multiple mix - mutiple data objects can be mixed in one jubatus system

* Bugfix
    * duplicate key entry in fv_converter breaks the parameter


Release 0.1.1 - 2011/11/15
--------------------------

Bugfix release


Release 0.1.0 - 2011/10/26
--------------------------

Hello Jubatus!

First release: including classifier, and mix operation
