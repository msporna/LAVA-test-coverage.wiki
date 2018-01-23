TECO contains javascript file called instrument.js that has an instrumentation function. This js file is injected into each javascript/typescript/html file of tested web app specified in config. The instrumentation function sits in executable code and once triggered, it sends info to TECO backend about which line was just executed. By design, it is injected into functions but as injection is based on REGEX you can inject it anywhere you want or simply paste the instrumentation function manually into your source.

All of the above happens by running instrument2 python script which also registers few things to backend such as files that you want to instrument, routes that app has, modules that app has etc.

When your web app is bootstrapped, it's time create new test session in TECO dashboard by calling API function or by using 'start new session' button on UI. Test session must be ended manually (via API call or UI button) after all of the tests are executed.

Backend gathers data sent from instrument.js as app code is being triggered by frontend actions performed by the tests. It can be viewed live in the dashboard. InstrumentCode() function sits in executable code lines of your app so everytime you do some action on UI, code underneeth is executed along with the instrumentCode() function of TECO.

When tests are over, test session ends and we have a test coverage report to analyze.

![](https://camo.githubusercontent.com/1f8b32f77d75ce2255cc9380efbdc3bc4213e075/687474703a2f2f6d73706f726e612e6769746875622e696f2f7075626c69632f7465636f5f6469616772616d2e706e67)