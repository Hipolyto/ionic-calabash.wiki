After you have verified that the environment is properly configured, we can move to generate a basic file structure for your first Calabash test.

### Create a temp directory for both Calabash Android and iOS tests

'''
$ mkdir calabash-test-android
$ cd calabash-test-android
$ calabash-android gen
...
$ cd ..
$ mkdir calabash-test-ios
$ cd calabash-test-ios
$ calabash-ios gen
'''
### Quick Septup

Calabash requires Ruby to be installed on your machine. First, check whether you have Ruby installed on your machine:

```
# On Console:
$ ruby -v
```