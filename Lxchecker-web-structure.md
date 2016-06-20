### Common
* **/**
 - GET -> redirect to /login
* **/login**
 - GET -> login page html
 - POST -> auth handler, redirect to &continue_url or /login on error
* **/logout**
 - GET -> logs out the user, redirect to /
* **/signup**
 - GET -> sign up page html
 - POST -> signup handler, redirect to &continue_url or /signup or error

### Student view
* **/-/**
 - GET -> list subjects (and assignments inside of them)
* **/-/subject_id/**
 - GET -> subject name + list of assignments (names and links)
* **/-/subject_id/assignment_id/**
 - GET -> assignment name, submission upload form, "my submissions" (+ marked active)
* **/-/subject_id/assignment_id/submission_id/**
 - GET -> submission time, link to uploaded, status, logs, grade & feedback, delete button

### Teacher view = Student view + ...
* **/-/subject_id/**
 - GET -> "create assignment" and "edit teachers" forms
* **/-/subject_id/assignment_id/**
 - GET -> "delete assignment" button, "assignment settings" form, "all submissions"
* **/-/subject_id/assignment_id/submission_id/**
 - GET -> grade & feedback form

### Admin view = Teacher view + ...
* **/configs**
 - GET -> "edit admins" form
* **/-/**
 - GET -> "create subject" form