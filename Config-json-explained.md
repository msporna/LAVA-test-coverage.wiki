Config.json is a file that instrument_client needs in order to insert probes into code of application from which coverage is being obtained.
 
  * "config_ver":3, `read only `
  * "last_revision":1.2019, `read only `
  * "instrument_server_url": "http://localhost:5000", `url to server where instrument_server is running, localhost:5000 is a default`
  * "source_root_absolute_path": "", ` angular=src folder | unity=Scripts folder | other: root`
  * "web_routes_available": [], `applies to angular and javascript apps - routes that can be visited within app`
  * "source_to_exclude":[], `list of all sources that should not be considered when gathering coverage. Wildcards are not supported currently, only list of specific files. Only names,not paths`.
  * "android_lava_helper_namespace": "", ' namespace pointing to Lava Helper's 'lava' folder within your project - used to import LavaHelper into other classes '
  * "INJECT_MODE": ""  `string containing 1 of these: android,web,unity`
