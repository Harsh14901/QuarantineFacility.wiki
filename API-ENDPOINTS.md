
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
	- **Sorting algo**
		Takes a set of people and sorts them on the following criteria. Sorts them based on the listed preferences sequentially and sorts the remaining on the next preferences
		- Pref 0: Group type (filter families first) {group members of a family together}
		- Pref 1: Risk Level
		- Pref 2: VIP
		- Pref 3: Age (lower the age greater the preference)

		**Alternate**
		- allocate families that have one or more high risk members
		- allocate people with high risk
		- other families
		- adults left
		
At this step the data is completely sorted
	- **Check Allocation possible**
		- If Family then check vacancy for **all** members is available or not
		- Check if ward1 is available for the high risk members of the family and ward2 is available for low risk members
		- If not a family then just check for one vacancy.
	- **Allocation algo**
		Takes input the sorted people. And allocates them room
		- First take members of a family together
		- Check the facility preference for the person's group and check if allocation is possible
		- If yes then allocate, else if not then list the facilities for which the person can be allocated and compare them using proximity  criteria, and then allocate
		- If it is not possible to allocate to a family raise error.
		- Remove from the queue
	- Case1: When users exceed capacity
		- Sort them first
		- Try to allocate, using allocation algo for as many as possible
		- For the rest raise an error

	- Case 2 : When users are sufficient - allocation to quarantine facilities
		- Step 1 : Filter families and adults --> (Expand all groups) .... at this step the identity of a group is lost. ***Now we deal only with people***. *Note: For a person belonging to the family, the family identity is included in the group field of the person.*
		- Step 2: Sort these people based on the sorting algo
		- Step 3: Allocation Algo