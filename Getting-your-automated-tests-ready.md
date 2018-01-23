Your automated tests require small update in order to gather the code coverage. 

1. Each of your tests should start with calling `[teco url]/set_current_test` endpoint. Parameters for this endpoint are:
"test_id" - unique test id [can be any string]
"name" - descriptive name of the test
"touched_module" - module name that the test touches. It must match one of the modules specified in config.json

2. Sleep for 3-4 seconds after each test (it's best to put this code in the test teardown). It doesn't look good but is required to make sure that all of the requests from website opened by the test to TECO backend server are complete before the test ends.

3. Call `[teco_url]/set_test_session_start` in the suite setup (or any other place that is executed only once before all tests start). There is only 1 parameter:
"test_session_name" - this will appear in teco's dashboard

you can also start the session manually,directly from dashboard if don't feel like starting it automatically.

4. Call `[teco_url]/set_test_session_end` in your suite teardown method (after the test execution is complete). This will finish the coverage session. You can skip this if you want and stop the session manually from the dashboard/session details.