## Model
![](https://i.imgur.com/9RixWqz.png)

## Descriptions
#### `user`
Determines view for the user, contains login information and an instructor flag.

#### `user_course`
List of `course` the student is enrolled in and the instructor is teaching.

#### `absence`
List of absences that happened.

#### `seat_reserve`
Made for a student or teacher to reserve a seat for themselves or for any student respectively.

#### `seat`
A seat can be in one of the three states.
- Closed: cannot have a seat reservation
- Open: can have a seat reservation
- Reserved: is reserved already

A seat must correspond to a seating plan.

#### `seat_plan`
Stores the size of the grid, row_size*col_size `seats` are created upon `seat_plan` creation.

#### `course`
When made, 2 `course_sections` should be made; one being the last one used, the other being the current in-use one.
Assumption: Professors can be different per section.

#### `course_sections`
Relates `courses` to multiple `sections` of that `course`.