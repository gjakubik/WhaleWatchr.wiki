	
	• GET
		○ Get for all activity requests /api/updateRequest/
		○ Get all students of a teacher /api/advisors/<id>
		○ Get all students on a bus /api/buses/<id>
		○ Get a specific student /api/students/<id>
	• POST
		○ Create new student /api/students/
		○ Create new parent /api/parents/
		○ Create new advisor /api/advisor/
		○ Create student update request /api/updateRequest/
		○ Create new activity (this isn't a model atm, needs further discussion)
	• DELETE
		○ Delete student /api/students/<id>
		○ Delete parent /api/parents/<id>
	• PUT
		○ Update advisor
		○ Update student(comes from admin view) /api/students/<id>
		○ Update activity
