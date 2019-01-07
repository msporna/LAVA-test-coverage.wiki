## If you are getting coverage for Android app

no topics yet

## If you are getting coverage for simple webpage (without framework)

no topics yet

## If you are getting coverage for Unity game

no topics yet

## Problems with ending test session

# getting error (400) with message:

![](https://github.com/msporna/LAVA-test-coverage/blob/master/docs/screenshots/readme/cannotCloseSession.PNG)

there is a 'BUFFER_TIME_BEFORE_CLOSING_SESSION_SECONDS' value in the config table of db. It is by default set to 10 seconds. Test session can be ended only if no statistics came to LAVA server for minimum of this amount of time (10 seconds by default). Otherwise http 400 error code along with a message will be returned. If that happens, wait few seconds and retry - remember to handle this in your code calling this endpoint. You can also disable it or modify to other seconds value directly in db (config table).