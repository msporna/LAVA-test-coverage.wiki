Config.json is a file that instrument_client needs in order to insert probes into code of application from which coverage is being obtained.
 
  * "config_ver":2, `read only `
  * "last_revision":4.2018, `read only `
  * "instrument_server_url": "http://localhost:5000", `url to server where instrument_server is running, localhost:5000 is a default`
  * "source_root_absolute_path": "", ` angular=src folder | unity=Scripts folder | other: root`
  * "web_routes_available": [], `applies to angular and javascript apps - routes that can be visited within app`
  * "source_to_exclude":[], `list of all sources that should not be considered when gathering coverage. Wildcards are not supported currently, only list of specific files`. Only names,not paths.
  * "angular_main_file_name":"", `angular only. Main file of the Angular app`- just a filename not a path
  * "INJECT_MODE": ""  `string containing 1 of these: angular|web|unity`
