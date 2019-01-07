## prerequisites

Make sure you completed all of the LAVA setup steps prior to attempting to get the coverage

## how to get the coverage : flow

1.  setup your project by detecting sources and injecting probes into it. The setup differs slightly for various project types:

- [Unity game](https://github.com/msporna/LAVA-test-coverage/wiki/Setup-for-Unity-game)
- [Android](https://github.com/msporna/LAVA-test-coverage/wiki/Setup-for-Android-app)
- [javascript](https://github.com/msporna/LAVA-test-coverage/wiki/Setup-for-web-app)

2.  go to localhost:5000/dashboard
3.  there is a list of coverage sessions, if any created before, if not , the list will be empty for now
4.  note that currently you can have only 1 active session at the time
5.  [Setup modules (required)](https://github.com/msporna/LAVA-test-coverage/wiki/configure-modules)
6.  start a new test session by creating one and choosing modules. This can also be done directly via rest api from CI tool or directly from automated tests. To start a test session you need at least 1 module.
7.  run your automated tests or test manually
8.  coverage is being gathered as interaction with software injected with probes is made



9.  stop the session. This can also be done directly via rest api if you want to automate it.
10. click on a test session to view [coverage report](https://github.com/msporna/LAVA-test-coverage/wiki/Coverage--report-explained)
9.  enjoy the coverage report.
