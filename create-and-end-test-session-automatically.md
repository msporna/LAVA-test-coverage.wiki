Test sessions can be created from dashboard or via rest api. Rest api approach is dedicated for people who want to automate the process.

Here are a few notes about that.

1. If you gather coverage by running automated tests, I reccomend you put a sleep statement for 3-4 seconds after each test. It doesn't look good but is required to make sure that all of the requests from probes triggered by the test going to the LAVA backend server are complete before the test ends.

2. If you want to create new LAVA test session before test start or after each build, call rest api url with post request: `[lava_url]/set_test_session_start` 

        *Params:
            **test_session_name 
            **test_session_modules -comma separated list of module ID's (get them from db)
            **test_session_build - string, build number
            **test_session_owner_id - string,id of user owner of the session (get id from the users table from db)
            **test_session_tag_id - string,tag id related to this session (get id from the tags table from db)
    Just remember that params need to be in json format.
*if modules are not specified then all active modules will be assigned to the session


3. The same applies to finishing the session - call `[lava_url]/set_test_session_end` to finish the session. After that the final report is available from the LAVA dashboard. This endpoint does not require any params.

NOTE: there is a 'BUFFER_TIME_BEFORE_CLOSING_SESSION_SECONDS' value in the config table of db. It is by default set to 10 seconds. Test session can be ended only if no statistics came to LAVA server for minimum of this amount of time (10 seconds by default). Otherwise http 400 error code along with a message will be returned. If that happens, wait few seconds and retry - remember to handle this in your code calling this endpoint. You can also disable it or modify to other seconds value directly in db (config table).