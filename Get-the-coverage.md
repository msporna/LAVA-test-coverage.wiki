## prerequisites
Make sure you completed all of the LAVA setup steps prior to attempting to get the coverage

## how to get the coverage
1. go to localhost:5000/dashboard
2. there is a list of coverage sessions, if any created before, if not , the list will be empty for now
3. note that currently you can have only 1 active session at the time
4. start a new test session by creating one and choosing modules. This can also be done directly via rest api from CI tool or directly from automated tests.
5. run your automated tests or test manually
6. coverage is being gathered as interaction with software injected with probes is made
* NOTE: it's been noticed that sometimes, when large amount of stats is stacked up, a quite long queue is created and stats can be coming into backend server even few minutes after the testing is over. Please keep it in mind and if you notice in the server logs that stats are still being processed, wait a while before closing the test session and application that is still broadcasting the stats. It is an issue that needs to be resolved. 
7. after the tests are over and stats are in database go to the coverage session's details by clicking on it
8. stop the session. This can also be done directly via rest api if you want to automate it.
9. enjoy the coverage report.