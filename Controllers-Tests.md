In this page we describe the tests made on the controllers.


## UserControllerTest

TODO

## LoginControllerTest

TODO

## UrlShortenerControllerTest


### Redirect

Key exists  | Is private | Token supplied | Token correct | Expected result
------------- | -------------| -------------| -------------| -------------
NO|-|-|-| Error 404
YES|NO|-|-| Redirects successfully
YES|YES|NO|-| Error 401
YES|YES|YES|NO| Error 401
YES|YES|YES|YES| Redirects successfully


### Shortener

Is private | URL OK | Web alive | Other | Expected result
------------- | -------------| -------------| ------------- | -------------
NO|NO|-|-|400 Bad Request
NO|YES|NO|-| 400 Bad Request
NO|YES|YES| -| 200 OK and created
YES|YES|YES|-| 200 OK and created
-|YES|YES|Repository fails|400 Bad request
NO|YES|YES|Same link created with two different users | 200 OK, different hashes
BOTH|YES|YES|Same link, public and private | 200 OK, different hashes


