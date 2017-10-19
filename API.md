## Views & Forms
- GET `/`: The index page
- GET '/signup': The index page
- POST `/signup`: Sign up as a student or instructor
- POST `/`: Log into the application
- POST `/login/success`: Url which redirects you to your dashboard after you successfully login
- GET `/{username}`: The dashboard homepage
- GET `/{username}/{courseName}/{courseSection}`: Course view that has more than one section
- GET `/{username}/{courseName}`: Course view that has one or no sections
- POST `/course`: Location to post to with a course form

## REST
- GET `/courses`: Retrieves all of the courses
- POST `/courses`: Insert or update a course
- POST `/courses/{id}/seats`: Insert or delete a particular course's seats
- GET `/course/{id}`: Retrieve a particular course