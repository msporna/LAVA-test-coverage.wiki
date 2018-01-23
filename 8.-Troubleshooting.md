## If you are getting coverage for angular app

1. I'm getting 'content-security-policy' errors in developer console of my browser and instrumenting is not working

IF the instrumenting is not working and you are getting 'content-security-policy' errors, you've got too restrictive content security policy. It is added to index.html during the build process. For test automation&code coverage measurements you can remove this tag from index.html or update it to something less restrictive. The tag name is: 'meta http-equiv="Content-Security-Policy'


## If you are getting coverage for simple webpage (without framework)

no topics yet