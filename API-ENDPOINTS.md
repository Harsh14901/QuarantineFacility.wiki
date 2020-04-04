## TO CREATE

# To create

1. Search/Filter functionality
	 - Location based
	 - Name based
	 - Occupancy based
	 - Capacity based
	 - User based (using uid)

2. Analytics
	- Percent occupancy for each {facility,ward} displayed using graphs
3. User management
	-	Transfer User
		- Inter-Ward (Same Facility)
		- Inter-Facility
		- Relieve User from quarantine
	- Checkup Records
	- Health indicator
	- GET,POST issues raised by user

4. Algo to allocate users to quarantine facilities
	- Sorting algo
		Takes a set of people and sorts them on the following criteria. Sorts them based on the listed preferences sequentially and sorts the remaining on the next preferences
		- Pref 0: Group type (filter families first)
		- Pref 1: Risk Level
		- Pref 2: VIP
		- Pref 3: Age (lower the age greater the preference)
At this step the data is completely sorted
	- Case1: When users exceed capacity
	
	- Case 2 : When users are sufficient - allocation to quarantine facilities
		- Step 1 : Filter families and adults --> (Family treat as a single person,Adults treat all as different people) .... at this step the identity of a group is lost. ****Now we deal with only people***. Note: For a person belonging to the family, the family identity is included in the group field of the person.*
		- Step 2: Sort these people based on the sorting algo
		- 