``# OPENMRS API 

## Terms 

* Uuid- universal unique identifier 

* Concepts 

* Observation 

* Q Imagine a doctor takes a patient's temperature and records that it is 38.5°C. 
  Based on the terms above, what is the Concept in this scenario, and what is the Observation? 
  Concpet--> temperature && Observation-->38.5 

## Authentication: look for the permission 

## Users 

* Those who can log into the system like doctor, nurse, admin, etc... 

* Important to distinguish user from patient, person 

* End point : /openmrs/ws/rest/v1/user  

`GET /openmrs/ws/rest/v1/user `

`POST /openmrs/ws/rest/v1/user `

## Privilege 

> Permissions like add patients or edit observations 
### Create privilege

| Parameter | Type | Description |
| :--- | :--- | :--- |
| **name** | String | Name of the privilege (required) |
| **description** | String | Description of the privilege |

* 401 Unauthorized -> If not authenticated or authenticated user does not have sufficient privileges
* 500 Internal Server Error -> If the name has already been used for some other privilege in use
### Update privilege
* 404 Not Found -> if the privilege does not exists
* 401 Unauthorized -> If not authenticated or authenticated user does not have sufficient privileges
* 400 Bad Request -> Attempting to update a privilege's name will fail
### Delete privilege
* 404 Not Found -> if the privilege not exists
* 500 Internal server error -> if user is trying to delete any currently used privilege







