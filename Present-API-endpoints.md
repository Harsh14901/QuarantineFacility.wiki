 1. Access accomodation details of a person
	URL : [[http://127.0.0.1:8000/person-accomodation/<pk\>/](http://127.0.0.1:8000/wards/)](http://127.0.0.1:8000/person-accomodation/%3Cpk%3E/)
**Methods**
	 - GET
	 - PATCH {admin access required}
	**Data Format**
		[room_pk=],[ward_pk=],[facility_pk=]
		Specify only one
	**Response**
		- 200 - OK
		- 400 - Bad Request {Could not allocate}
