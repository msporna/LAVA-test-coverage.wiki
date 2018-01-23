Config.json is a file that instrument2.py needs in order to insert instrumentation function into web application's javascript or /and typescript files. 

 
* "indexPath": "[path where compiled index of tested web application is]"
* "web_app_root": "[path to web app root directory]"
* "JS_TO_INJECT": ["[comma separated paths to instrument.js file; it sits in repo_root\\inject_js\\instrument.js by default]"]
* "JS_TO_INSTRUMENT": ["[comma separated paths to all javascript files you want to get coverage from. Those should be javascript files of your web application]"]
* "TEMPLATES_TO_INSTRUMENT": ["[comma separated paths to html files you want to get coverage from. Those should be templates of your web application]"]
* "ROUTES_TO_INSTRUMENT": ["[comma separated routs in form of url, leading to various pages of your web application; list pages your tests visit]"]
* "SOURCE_TO_INSTRUMENT": ["[comma separated paths to .ts source files you want to get coverage from; before compilation"],
* "SOURCE_ABSOLUTE_PATH": "[path to the angular source folder]"
* "INSTRUMENTER_INSTANTIATE_FILE": "[path to the angular main file]"
* "INJECT_MODE": 0 (0-simple web application,1-angular application)
* "MODULES": ["[comma separated abstract names of modules web application under test has, like for example: dashboard,settings etc]"]