1. Open src/instrument2.py file and modify self.REGEX_LIST collection. Verified regex for (.ts) typescript files:

```
self.REGEX_LIST=[
            r'[\w]+[\s]*\([\w\s:,]*\)[\s]*{',
            r'[\w]+[\s]*\([\w\s,:?]*\)[\s]*:[\s]*[\w\<\>\[\]]+[\s]*{'
            ]
```

![](https://github.com/msporna/TECO-code-coverage/blob/master/docs/screenshots/angular/angular_demo_gif2.gif)

2. open src/config.json and update fields listed below:
```
"indexPath": [path where compiled index of tested web application is]
"web_app_root": [path to web app root directory]
"SOURCE_TO_INSTRUMENT": [comma separated paths to .ts source files you want to get coverage from; before compilation"]
"SOURCE_ABSOLUTE_PATH": [path to the angular source folder]
"INSTRUMENTER_INSTANTIATE_FILE": [path to the angular main file]
"INJECT_MODE": [set this to 1]
```

All paths must be absolute.

![](https://github.com/msporna/TECO-code-coverage/blob/master/docs/screenshots/angular/paths_must_be_absolute.gif)

**If you are working with example then copy contents of example's config.json into src/config.json.**

![](https://github.com/msporna/TECO-code-coverage/blob/master/docs/screenshots/angular/angular_demo_gif3.gif)

Add all .ts sources to 'source_to_instrument' list for better coverage, her's how:
![](https://github.com/msporna/TECO-code-coverage/blob/master/docs/screenshots/angular/angular_add_source_file.gif)

3. start TECO server from /dashboard by executing the following command manually:
```
python instrument_server.py
```
or if you are on Windows you can simply run:
```
run_api_windows.bat
```

![](https://github.com/msporna/TECO-code-coverage/blob/master/docs/screenshots/angular/angular_demo_gif4.gif)

4.  go to /src and from your terminal run `python instrument2.py` and pass config.json path as command line argument so the command becomes: `python instrument2.py config.json`

![](https://github.com/msporna/TECO-code-coverage/blob/master/docs/screenshots/angular/angular_demo_gif5.gif)

5. you should get couple of '200's in the output console before it finishes
6. check your project's files, should be appended by instrumentation code 
7. your app's source folder should have instrument.js (and index.html should be referencing it) file and teco_code_coverage folder
8. add instrument.js script and teco_code_coverage module's folder into angular package to be sure those files are copied to dist during build process:
* -there should be a file named '.angular-cli.json' in angular app's root 
* -open it and find 'apps/assets' list in that json
* -add 2 entries to the list: "teco_test_coverage","instrument.js"
* -save the file

![](https://github.com/msporna/TECO-code-coverage/blob/master/docs/screenshots/angular/angular_demo_gif6.gif)

9. compile your .ts code by running `npm run build`
10. READ ONLY IF YOU SKIPPED STEP 8:manually copy instrument.js and teco_test_coverage folder to the dist folder created during compilation
11. deploy dist 

![](https://github.com/msporna/TECO-code-coverage/blob/master/docs/screenshots/angular/angular_deploy.gif)

