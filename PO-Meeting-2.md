# Overview of Requirements discussed in PO Meeting 2

## Issues

### Issue #63
**Q)**  Should an Instructor be able to modify a template's row# and col# past the initial creation?  If so, this could cause a lot of issues in development and will need to discuss further.

**A)**  Instructors will be able to modify all the information fields of a Course.  If rows or cols is modified, students will have to re-select seats.  Also no statistical data should be affected by these changes.

### Issue #60
**Q)**  In template creation, a lower bound has been created that no grid can have row# < 1 and col# < 1.  What should an upper bound be?  If a silly number is used in template creation, i.e. row = 10000, the application breaks.

**A)**  The upper bound of rows and columns will match Dineen Auditorium specs + 5.

**Q)** In template creation, should there be a character limit for Course Name and Section?

**A)** Both the above mentioned fields will have a max length of 10.  A helpful prompt should also be included in course creation either in the input field, or error message.  Something along the lines of expecting - "i.e. SWE4103"  and "i.e. LecA, LecB, LabA, TutC"

### Issue #64
**Q)**  The course creation form has the following fields:
Course Name - String
Section - String
Time Slot - Time i.e. 12:30
Start Date - Date picked from calendar
End Date - Date chosen from calendar
rows - int
cols - int

Could you please let me know which of the above you want to be marked as mandatory in Course creation?

**A)**  Remove Time-slot & End-Date fields.  Section Name is not mandatory.  Course-Name, Start-Date, Rows, and Cols are all required fields.

## Additional Questions

### Question 1 & 2
**Q1)**  Can students view the templates of courses they are not in?

**Q2)**  Do students have to be accepted into courses by faculty in order to modify seating?

**A)**  Students can view courses they are not in, and select seats in courses they are not in.  There will be no process to "accept" students into courses, so it will be up to the Instructor to moderate the seating selections.

## New Functionality
**F1)**  Have an archive of all past courses an instructor can view.

**F2)**  Instructor's course sidebar will only display the most recent courses -this will be determined by most recent start date of two courses with the same Course-Name.

**F3)**  On course sidebar, Course name **and section** are displayed, since there may be two of the same courses with different sections.

**F4)**  Do not need to save the most recent template of a course, for later re-use.

## Focus of Upcoming Sprints
* Generating attendance statistics - as simple as row of names, col of dates, and an 'x' in cells that students were abscent.
* Statistics must be exportable to .csv files.
* Students are able to select a seat in the seating grid.