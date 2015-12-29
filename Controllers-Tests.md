In this page we describe the tests made on the controllers.

## UrlInfoControllerTest

TODO

## UserControllerTest

### Registration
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

### Delete, update and list
Operation | User rol | Other | Expected result
------------- | ------------- | ------------- | ------------- 
View user details | user | Same user than profile | 200 OK
View user details | user | Different user than profile | 401 Forbidden
Edit user details | user | Same user than profile | 200 OK, only password and real name edited
Edit user details | user | Different user than profile | 401 Forbidden
Edit user details | admin | Administrator | 200 OK, change everything except username
Delete user | user | Same user than the one being deleted | 200 OK
Delete user | user | Different user | 401 Forbidden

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



Is private | URL OK | Web alive | Expiration | User List |  Other | Expected result
------------- | -------------| -------------| ------------- | ------------- |------------- | -------------
NO|NO|-|NO|NO|-|400 Bad Request
NO|YES|NO|NO|NO|-| 400 Bad Request
NO|YES|YES|NO|NO|-| 200 OK and created
YES|YES|YES|NO|NO|-| 200 OK and created
-|YES|YES|NO|NO|Repository fails|400 Bad request
NO|YES|YES|NO|NO|Same link created with two different users | 200 OK, different hashes
BOTH|YES|YES|NO|NO|Same link, public and private | 200 OK, different hashes
YES|YES|YES|YES|NO|-| 200 OK and created
YES|YES|YES|NO|YES|-| 200 OK and created
## RedirectController


### Redirect

Key exists  | Is private | Token supplied | Token correct | Expiration date set | Expired|  Expected result
------------- | -------------| -------------| -------------| -------------| -------------| -------------
NO|-|-|-|NO|NO|Error 404
YES|NO|-|-|NO|NO| Redirects successfully
YES|YES|NO|-|NO|NO| Error 401
YES|YES|YES|NO|NO|NO| Error 401
YES|YES|YES|YES|NO|NO| Redirects successfully
YES|NO|-|-|YES|NO| Redirects successfully
YES|NO|-|-|YES|YES| 410 Gone



