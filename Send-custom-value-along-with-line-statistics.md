Custom values can be used to get message directly from code. See the below screenshot:

![](https://github.com/msporna/LAVA-test-coverage/blob/master/docs/screenshots/readme/helloFromCode1.PNG)

Test coverage report has a timeline section with sources listed and sorted in the execution order (ascending). It also shows a custom value set in a specific line of code:

![](https://github.com/msporna/LAVA-test-coverage/blob/master/docs/screenshots/readme/helloFromCode2.PNG)

In the above example, there was a 'Hello from code!' message set at line 23 of App.java file:


**How to pass value from code to the coverage report?**

1. custom value is the last parameter of sendStats function injected by Lava into each source code 
2. to set custom value, open desired source file, find a sendStats statement related to code line you want to set custom value for and specify the value of the last param. The value can be anything as long as it's a string. 
3. when this line is fired and statistics sent to Lava server, custom value rides along and is displayed on the report. 