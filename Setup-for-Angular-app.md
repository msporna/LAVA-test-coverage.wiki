This page lists steps required to make LAVA work with Angular project written in typescript.

0. Do the initial setup: https://github.com/msporna/LAVA-test-coverage/wiki/Initial-setup
1. Open src/config.json and update required fields:

```
source_root_absolute_path: [absolute path to /src folder]
web_routes_available: [list routes that can be visited by end user]
angular_main_file_name: [usually main.ts / just a filename not the path]
INJECT_MODE: "angular"
```

All paths must be absolute.
For config details go to config.json-explained page.

2.  start LAVA server from /dashboard by executing the following command manually:

```
python instrument_server.py
```

or if you are on Windows you can simply run:

```
run_api_windows.bat
```

3.  go to /client folder and from your terminal run `python instrument_client.py` and pass config.json path as command line argument so the command becomes: `python instrument_client.py config.json`

4.  the process of injecting probes will start
5.  check your project's files, should be appended by instrumentation code
6.  your app's source folder will have instrument.js file (and index.html will be referencing it-done automatically) and lava_code_coverage folder
7.  add instrument.js script and lava_code_coverage module's folder to angular package to be sure those files are copied to dist during build process - here is how:

* -there should be a file named '.angular-cli.json' in angular app's root
* -open it and find 'apps/assets' list in that json
* -add 2 entries to the list: "lava_test_coverage","instrument.js"
* -save the file

8.  compile .ts code
9.  READ ONLY IF YOU SKIPPED STEP 7: manually copy instrument.js and lava_test_coverage folder to the dist folder created during compilation
10. deploy dist to desired web server

related example: https://github.com/msporna/LAVA-test-coverage/tree/master/examples/angular_demo
