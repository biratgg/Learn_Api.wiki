# RestApi—HTTP 

* Request -> send instructions to a specific URL 

* Processing -> receive req, checks database and perform actions 

* Response -> sends back the data usually in json format 

## 4 main building blocks(CRUD) 

***

HTTP METHOD | ACTION
-- | --
GET | Retrieve data
POST | Create a new data
PUT | Updated existing data
DELETE | Remove data
##  Rules of the rest
-> if api follows then it is RESTful 
### Client –server seperation 

* Client- users app or the website 

* Server- database and codes cloud 

### Statelessness

* Doesn't remember any requests from the past . Only care about the present.
## JSON FORMAT (JSON- Java Script Object Notation) 
* Key/value pairs(objects) 

  {  

    "name": "Alex",  

    "age": 25 

   } 

* List(arrays) 

    ["apple", "banana", "cherry"] 
## Data types in JSON Format 
* String 

* Number 

* Boolean 

* Array 

* Object 

* Null

## HTTP Status Code
* 2xx : "Success"  Eg: 200 OK 

* 4xx : "Client Error". Eg : 404 not found 

* 5xx : "Server Error".  Eg: 500 Internal server error 

> API keys- unique and do not need to verify the users 

> Bearer token- temporary token given to the users for identification 

