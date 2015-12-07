In this page we describe the tests made on the controllers.

## UrlInfoControllerTest

TODO

## UserControllerTest

User | E-mail | Password | RealName* | Expected result
------------- | ------------- | ------------- | ------------- | -------------
CORRECT | CORRECT | CORRECT | CORRECT | 201 Created 
EXISTING | CORRECT | CORRECT | - | 409 Conflict
CORRECT | EXISTING | CORRECT | - | 409 Conflict
EMPTY | CORRECT | CORRECT | - | 400 Bad Request
CORRECT | EMPTY | CORRECT | - | 400 Bad Request
CORRECT | CORRECT | EMPTY | - | 400 Bad Request
NULL | CORRECT | CORRECT | - | 400 Bad Request
CORRECT | NULL | CORRECT | - | 400 Bad Request
CORRECT | CORRECT | NULL | - | 400 Bad Request

*RealName is not a required field for user register.

## LoginControllerTest

User | Password | Expected result
------------- | -------------| -------------
CORRECT | CORRECT | 200 OK, token supplied
CORRECT | NOT CORRECT | 401 unauthorized, "Wrong user or pass" message
NOT CORRECT | - | 401 unauthorized, "Wrong user or pass" message
EMPTY | EMPTY | 401 unauthorized, "Empty fields" message

## WebTokenFilterTest

Token supplied | Well formed | Valid (Not expired) | Well signed | Expected result
------------- | -------------| -------------| -------------| -------------
YES|YES|YES|YES| 200X operation done
YES|YES|YES|NO|401 Unauthorized, bad formed message
YES|YES|NO|-|401 Unautorhized, expired message
YES|NO|-|-|401 Unauthorized, bad formed message
NO|-|-|-|401 Unauthorized, no token message

## UrlShortenerControllerTest



Is private | URL OK | Web alive | Other | Expected result
------------- | -------------| -------------| ------------- | -------------
NO|NO|-|-|400 Bad Request
NO|YES|NO|-| 400 Bad Request
NO|YES|YES| -| 200 OK and created
YES|YES|YES|-| 200 OK and created
-|YES|YES|Repository fails|400 Bad request
NO|YES|YES|Same link created with two different users | 200 OK, different hashes
BOTH|YES|YES|Same link, public and private | 200 OK, different hashes

## RedirectController


### Redirect

Key exists  | Is private | Token supplied | Token correct | Expected result
------------- | -------------| -------------| -------------| -------------
NO|-|-|-| Error 404
YES|NO|-|-| Redirects successfully
YES|YES|NO|-| Error 401
YES|YES|YES|NO| Error 401
YES|YES|YES|YES| Redirects successfully

