
## City
- [http://127.0.0.1:8000/cities/](http://127.0.0.1:8000/cities/)

## Discharge User
- [http://127.0.0.1:8000/discharge/](http://127.0.0.1:8000/discharge/)

### Methods available
`GET,POST`

### Required data
- Just one field `{"person":pk }`

## POST groups data to the backend for allocation

### URL:
- [http://127.0.0.1:8000/allocate/](http://127.0.0.1:8000/allocate/)

### Method: 
POST only {*ADMIN* access required} in JSON format.

### Response

You will recieve full JSON list of groups and the people therein.
If the "room" field of a person in the JSON data is "null", it means it was not possible to allocate room to the person. Otherwise it will have the room_id of the allocated room.


## Access Groups within the database

### URL : 
- [http://127.0.0.1:8000/groups/](http://127.0.0.1:8000/groups/) [for all groups]
- [http://127.0.0.1:8000/group/<pk\>/](http://127.0.0.1:8000/groups/) [for a group with id=pk]

### Methods:
- GET: returns fields "id", "category", "count" .
- POST: creation of new group. **category= "family"|"adults"** is required. *ADMIN access required*

## Access People within the database

### URL:
- [http://127.0.0.1:8000/people/](http://127.0.0.1:8000/people/) [for all people]
- [http://127.0.0.1:8000/people/<pk\>/](http://127.0.0.1:8000/people/) [for a person with id = pk]

### Methods
- GET : Displays fields "id", "name", "age", "contact_num", "email", "risk", "vip", "luxuries", "group", "checkup_records".
Note: 
	-	**risk = "high" | "low"**
	-	**VIP** is boolean
	-	 **contact_num** is like "1112223330, press 91" **"*{num}, press {ext}*"**
	-	 **Luxuries** is a luxuries json array
	-	 **group** is group id
	-	**checkup_records** is an array
- POST: *ADMIN access required*, Required_fields = name,age,contact_num,group,email,risk
## Facilities

- [http://127.0.0.1:8000/facilities/](http://127.0.0.1:8000/facilities/)
- [http://127.0.0.1:8000/facilities/<pk\>/](http://127.0.0.1:8000/facilities/)

### Methods
- GET -- Use this to get a list of fields
- POST [create]
- PUT [update all fields]
- PATCH [partial update]
- DELETE

## Wards

- [http://127.0.0.1:8000/wards/](http://127.0.0.1:8000/wards/)
- [http://127.0.0.1:8000/wards/<pk\>/](http://127.0.0.1:8000/wards/)

## Rooms
- [http://127.0.0.1:8000/rooms/](http://127.0.0.1:8000/rooms/)
- [http://127.0.0.1:8000/rooms/<pk\>/](http://127.0.0.1:8000/rooms/)

## Luxuries

- [http://127.0.0.1:8000/luxuries/](http://127.0.0.1:8000/luxuries/)
- [http://127.0.0.1:8000/luxuries/<pk\>/](http://127.0.0.1:8000/luxuries/)
## Medicines
- [http://127.0.0.1:8000/medicines/](http://127.0.0.1:8000/medicines/)
- [http://127.0.0.1:8000/medicines/<pk\>](http://127.0.0.1:8000/medicines/)
## Access accomodation details of a person
URL : [http://127.0.0.1:8000/person-accomodation/<pk\>/](http://127.0.0.1:8000/person-accomodation/)
pk is the primary key of the user	
### Methods
- GET : Returns JSON object with fields "room_pk","ward_pk","facility_pk" the primary fields of the room,ward,facility of the person
- PATCH {admin access required}
### Data Format
[room_pk=],[ward_pk=],[facility_pk=]
		Specify only one
### Response
- 200 - OK {Returns GET response of the changed user}
- 400 - Bad Request {Could not allocate}

## Search API
### Patients
URL -   [http://127.0.0.1:8000/person/search/]
method : GET
Fields : &emsp;address, name\
&emsp; either or both of which will return a json string containing list of matching patients

### Facilities
URL -  [http://127.0.0.1:8000/facility/search/]
method : GET
Fields : &emsp;location,  name, capacity_ub, capacity_lb, occupancy_ub, occupancy_lb, uid\
&emsp; some or all of which will return a json string containing list of matching patients

## Checkup Records

- [http://127.0.0.1:8000/checkup-records/](http://127.0.0.1:8000/checkup-records/)
- [http://127.0.0.1:8000/checkup-records/<pk\>](http://127.0.0.1:8000/checkup-records/)
	Note: **pk** is the primary key of the *record* and not *person*.
	The checkup records of a person are included in the JSON object of the person

# Analytics
- [/analytics/avg_discharge_time/](http://127.0.0.1:8000/analytics/avg_discharge_time/) 
- [/analytics/new_cases/](http://127.0.0.1:8000/analytics/new_cases/)  
- [/analytics/total_cases/](http://127.0.0.1:8000/analytics/total_cases/)
- [/analytics/active_cases/](http://127.0.0.1:8000/analytics/active_cases/)
- [/analytics/discharge_count/](http://127.0.0.1:8000/analytics/discharge_count/)  { on a per day basis }
- [/analytics/total_discharges/](http://127.0.0.1:8000/analytics/total_discharges/)  
- [/analytics/cases_vs_age/](http://127.0.0.1:8000/analytics/cases_vs_age/)
- [/analytics/cases_vs_gender/](http://127.0.0.1:8000/analytics/cases_vs_gender/)
- [/analytics/ward_distribution](http://127.0.0.1:8000/analytics/ward_distribution/)

## GEOAPI
### Get list of facilities ordered on basis of distance from coordinates given
URL -   [/get_nearest_facilities/](http://127.0.0.1:8000/get_nearest_facilities)\
method : GET\
Fields : &emsp;latitude,longitude\
Response : (JSON) list of key value pairs in the form -- {facility_id} : {distance_from_coordinate}