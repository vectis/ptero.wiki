###Tests for an individual repo/service
Each repo is tested in isolation on [TravisCI](https://travis-ci.org).  To see how the tests are run, examine the yaml file that TravisCI uses for configuration:
>```
.travis.yml
```
 
###Manually running individual repo tests
For the **python based repos** running the tests requires only that **`tox`** is installed.  This will have already been done if you followed [this guide](https://github.com/vectis/ptero/wiki/Getting-Started), otherwise:
>```
pip install tox
``` 
 
Then the tests can be run by invoking tox with no arguments:
>```
tox
```