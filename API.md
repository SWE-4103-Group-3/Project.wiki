## Views
- GET `/`: The index page
- GET `/student`: The student home page
- GET `/instructor`: The instructor home page
- GET `/instructor/{courseName}/{courseSection}`: Course view that has a section
- GET `/instructor/{courseName}`: Course view that has no section

## REST
- GET `/courses`: Retrieves all of the courses
- POST `/courses`: Insert or update a course
- POST `/courses/{id}/seats`: Insert or delete a particular course's seats
- GET `/course/{id}`: Retrieve a particular course