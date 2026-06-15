# OPENMRS API 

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
## Person
> Patients, any patient relative or caretaker, Providers, and Users.
### Subresource types
* Names
* Addresses
* Person Attributes
## Patient
> Anyone who receives care in OpenMRS must be a Patient. A Patient is also a Person
## PatientIdentifierSource
### Create a PatientIdentifierSource
> There are 3 types of PatientIdentifierSource you can create via REST API:
* SequentialIdentifierGenerator

* RemoteIdentifierSource

* IdentifierPool

### Create IdentifierPool
> pre-allocated reservoir of medical record numbers

`eg:Imagine a central server generates 10,000 unique, complex patient IDs ahead of time and dumps them into a digital "pool."
When a clinic or a frontend JavaScript application needs an ID, it doesn't calculate a new one. It simply pulls ("claims") an available ID out of this pool.
Once an ID is claimed, it is flagged so no other clerk or system can use it.`

## AutoGenerationOption
> encapsulates the options for Auto-Generating a Patient Identifier.

## Patient Identifier LogEntry

## Relation Type
>  the types of relationships between Persons
## Visits
> a time when a patient is actively interacting with the the healthcare system, typically at a location

<img width="598" height="518" alt="Screenshot 2026-06-10 at 09 58 56" src="https://github.com/user-attachments/assets/4acfd3d9-a2c0-4b8c-beee-35218660fda4" />

## Visit Types
> a name and description of a kind of visit

* Visit types can be added via the OpenMRS admin screen(Administration > Visits > Manage Visit Types) or via SQL scripts.
## Visits Attribute Type
>  record extra information about visits
## Location
### Create a location

<img width="601" height="736" alt="Screenshot 2026-06-10 at 12 50 08" src="https://github.com/user-attachments/assets/88264500-9dbc-4e81-b577-62a3d596726d" />

## Location Tag Type
> Tags are strings attached to an entity (like tagging of blog entries) to form a folksonomy and/or to categorize data

## Location Attribute Type
> To record extra information about locations

## Encounters
> An encounter represents an interaction between a patient and the healthcare system at a single point in time

<img width="593" height="850" alt="Screenshot 2026-06-11 at 13 51 46" src="https://github.com/user-attachments/assets/2739117b-6a1e-40f6-bbcf-f957fecef8ed" />

## Encounter Type

## Encounter Role


## Concepts
> Concepts are the individual data points collected from a population of patients

### Create a concept
<img width="610" height="790" alt="Screenshot 2026-06-11 at 15 51 37" src="https://github.com/user-attachments/assets/c77b5d25-0638-40f1-a9bb-eb6cadf51ef4" />

## Concept Data Type

1. Numeric
Any data represented numerically, also allows you to classify critical values and units, e.g., age, height, and liters consumed per day.

2. Coded
Allows answers to be only those provided, since value determined by term dictionary lookup (i.e., term identifier) e.g., blood type can only be “A,” “B,” "AB," or “O.”.

3. Text
Open-ended responses.

4. N/A
The standard datatype for any non-query-like concepts (answers or things), e.g., symptoms, diagnoses, findings, anatomy, misc.

5. Document
Pointer to a binary or text-based document (e.g., clinical document, RTF, XML, EKG, image, etc.) stored in complex_obs table.

6. Date
Structured day, month, and year.

7. Time
Structured time response.

8. DateTime
Structured response including both the date and the time

9. Boolean
Checkbox response, e.g., yes or no queries

10. Rule
Value derived from other data

11. Structured Numeric
Complex numeric values possible (ie, <5, 1-10, etc.).

12. Complex
Complex value, analogous to HL7 Embedded Datatype.
 
## Concept Stop Word
>  a specific word or phrase that the system's search engine is instructed to ignore

## Program
> belonging to a group for which a particular set of coordinated interventions is to be followed(not used currently in hospitals)

## Task
>piece of code that runs automatically behind the scenes at specific times to keep the system healthy, updated, and efficient.

## Observations

## Order
> represents a request from a provider such as a lab test, procedure, referral, etc.











