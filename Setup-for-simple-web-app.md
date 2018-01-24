This page lists steps required to make TECO work with so called simple web app - meaning web application without any framework,consisting only from html and javascript files. 

1. Open src/instrument2.py file and modify self.REGEX_LIST collection. Verified regex for javascript files:

```
self.REGEX_LIST=[
            r'function[\w]*\([\w,\s]*\) \{', 
            r'function [\w]+\([\w,\s]*\) \{', 
            r'function [\w]+ \([\w,\s]*\) \{', 
            r'function [\w]+\([\w,\s]*\)[\n]', 
            r'[\w]+.prototype.[\w]+[\s]*=[\s]*function[\s]*\(\)[\s]*{', 
            r'[\w]+.prototype.[\w]+[\s]*=[\s]*function[\s]*\([\w,\s]*\)[\s]*{',
            r'[\w]+.[\w]+[\s]*=[\s]*function[\s]+\([\w\s,]*\)[\s]*{']
            ]
```
![](https://github.com/msporna/TECO-code-coverage/blob/master/docs/screenshots/python/python_gif2.gif)

2. open src/config.json and update fields listed below:
```
"indexPath": [path where compiled index of tested web application is]
"web_app_root": [path to web app root directory]
"JS_TO_INSTRUMENT": [comma separated paths to all javascript files you want to get coverage from. Those should be javascript files of your web application]
"TEMPLATES_TO_INSTRUMENT": [comma separated paths to html files you want to get coverage from. Those should be templates of your web application]
"INSTRUMENTER_INSTANTIATE_FILE": [path to the angular main file]
"INJECT_MODE": [set this to 0]
```
**If you are working with example then copy contents of example's config.json into src/config.json.**

**All paths must be absolute**

![](https://github.com/msporna/TECO-code-coverage/blob/master/docs/screenshots/python/python_gif3.gif)

3. start TECO server from /dashboard by executing the following command manually:
```
python instrument_server.py
```
or if you are on Windows you can simply run:
```
run_api_windows.bat
```
4. go to /src and from your terminal run `python instrument2.py` and pass config.json path as command line argument so the command becomes: `python instrument2.py config.json`

![](https://github.com/msporna/TECO-code-coverage/blob/master/docs/screenshots/python/python_gif4.gif)

5. you should get couple of '200's in the output console before it finishes
6. check your project's files, should be appended by instrumentation code 
7. your website's root folder should have instrument.js file and index.html should be referencing it
8. serve the website on a web server you like - it's ready for testing 


related example:https://github.com/msporna/TECO-code-coverage/tree/master/examples/python_demo

