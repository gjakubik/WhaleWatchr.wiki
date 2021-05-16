	
	• GET
		○ Get for all activity requests /api/updateRequest/
		○ Get all students of a teacher /api/advisors/<id>
		○ Get all students on a bus /api/buses/<id>
		○ Get a specific student /api/students/<id>
		○ Get all information /api/students/
		○ Get all ActivityChanges /api/activityChange/
		○ Get all ActivityDetail /api/activityDetail/
		○ Get all ActivityUpdates /api/activityUpdate/
		○ Get all UpdateRequests /api/updateRequest/
	• POST
		○ Create new student /api/students/
		○ Create new parent /api/parents/
		○ Create new advisor /api/advisor/
		○ Create student update request /api/updateRequest/
		○ Create new ActivityChange /api/activityChange/
		○ Create new ActivityDetail /api/activityDetail/
	• DELETE
		○ Delete student /api/students/<id>
		○ Delete parent /api/parents/<id>
		○ Delete updateRequest /api/updateRequest/<id>
		○ Delete activity /api/activityDetail/<id>
	• PUT
		○ Update advisor /api/advisor/<id>
		○ Update student(comes from admin view) /api/students/<id>
		○ Update activity (not sure how to do this yet)
		○ Update parent /api/parents/<id>
	• PATCH
		○ Update student /api/students/<id>
