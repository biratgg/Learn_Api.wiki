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


