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
- GET : Displays fields "id", "name", "age", "contact_num", "email", "risk", "vip", "luxuries", "group".
Note: 
	-	**risk = "high" | "low"**
	-	**VIP** is boolean
	-	 **contact_num** is like "1112223330, press 91" **"*{num}, press {ext}*"**
	-	 **Luxuries** is a luxuries json array
	-	 **group** is group id
- POST: *ADMIN access required*, Required_fields = name,age,contact_num,group,email,risk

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
