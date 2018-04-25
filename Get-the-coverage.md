## prerequisites
Make sure you completed all of the LAVA setup steps prior to attempting to get the coverage

## how to get the coverage
1. go to localhost:5000/dashboard
2. there is a list of coverage sessions, if any created before, if not , the list will be empty for now
3. note that currently you can have only 1 active session at the time
4. start a new test session by creating one and choosing modules. This can also be done directly via rest api from CI tool or directly from automated tests.
5. run your automated tests or test manually
6. coverage is being gathered as interaction with software injected with probes is made
7. after the tests are over go to the coverage session's details by clicking on it
8. stop the session. This can also be done directly via rest api if you want to automate it.
9. enjoy the coverage report.