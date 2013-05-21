We use both Travis CI and Jenkins to continuously test the code stability.

[Travis CI](https://travis-ci.org/jubatus/jubatus) Coverage
------------------------------------------------------------------

***Note: Travis CI is currently disabled.***

Travis CI runs against every commits in master/develop branches and pull-requests.

We test the following:

- build succeeds with fully-featured compile time options
- all unit-tests pass
- confirms to coding style guideline (cpplint)

[Jenkins](http://ci.jubat.us/) Coverage
----------------------------------------------

Jenkins runs against every commits in master/develop branches (but not against pull-requests).

In addition to the items in Travis CI Coverage, we test the following:

- build succeeds with EVERY combination of compile time feature options
- jenerator build succeeds
- header dependency (#include directive) is not broken
- generated codes are up-to-date with IDL files
- include guards in header files are well-formatted
- license declaration is well-formatted
- test coverage ratio (gcovr)
- static analysis (cppcheck)
- clients (Python/Ruby/Java) can correctly interact over RPC
