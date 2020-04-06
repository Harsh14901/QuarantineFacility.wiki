 ## Access accomodation details of a person
URL : http://127.0.0.1:8000/person-accomodation/<pk\>/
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
