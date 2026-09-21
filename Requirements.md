# Requirements

The Etown SCAD Scheduling System is a web-based application that allows students and faculty to submit SCAD presentation and poster applications and allows authorized administrators to review applications, generate a schedule, resolve scheduling conflicts, and manage the final agenda.

Each requirement is categorized as **Required**, **Desired**, or **Aspirational**.

- **Required** – Core functionality necessary for the system to function.
- **Desired** – Functionality that improves usability and makes the system more useful.
- **Aspirational** – Additional functionality that would improve the system but is not necessary for the main purpose of the application.

---

## 1. Public Application Submission

### Required
- Users can access a public application page without administrative access.
- Users can submit either a presentation or poster application.
- Applications collect the required title/topic, presenter(s), faculty mentor, department, course, and other SCAD scheduling information.
- Required fields are validated before submission, with clear error messages for missing or invalid information.
- Users receive confirmation after successfully submitting an application.

### Desired
- Field instructions/descriptions are provided.
- The form is responsive on desktop, tablet, and mobile.

### Aspirational
- Users can save incomplete applications and return to them later.

---

## 2. Application Data and Database

### Required
- Submitted applications are stored in a database without losing or altering information.
- The database stores application type, presenters, faculty mentors, departments, courses, and scheduling information.
- Authorized administrators can retrieve application information.

### Aspirational
- The system maintains a history of changes made to applications.

---

## 3. Administrative Access and Application Management

### Required
- Authorized administrators can access the administrative section.
- Unauthorized users cannot access administrative functionality.
- Administrators can view presentation and poster applications.
- Administrators can view complete application information, edit incorrect or incomplete information, and save changes to the database.
- Edited information is validated before being saved.
- Administrators can identify incomplete or invalid applications before scheduling.

### Desired
- Administrators can search by presenter, title, department, course, or faculty mentor.
- Administrators can filter by application type or scheduling status.
- Applications requiring attention are visually identified.

### Aspirational
- The system records which administrator made a change and when.

---

## 4. Presentation Scheduling

### Required
- Administrators can initiate automatic schedule generation.
- Presentations are assigned to an available session, 20-minute time slot, and room.
- The system prevents two presentations from occupying the same room at the same time.
- Presentations from the same class are kept in the same room and session when sufficient capacity exists.
- The system checks presenter and faculty mentor conflicts.
- Presentations cannot be scheduled outside available session times.
- The system identifies and reports presentations that cannot be scheduled while satisfying required constraints.

### Desired
- The system attempts to avoid simultaneous presentations from the same department.
- The system attempts to distribute departments across sessions.
- The system attempts to group related presentation topics.

### Aspirational
- Administrators can configure scheduling priorities or constraints before generation.

---

## 5. Poster Scheduling

### Required
- Poster applications are identified separately from presentations.
- Each poster receives a unique poster number.
- Duplicate poster numbers are prevented.
- Posters are assigned to the designated poster session.

### Desired
- Related posters are placed near one another based on department, course, or topic.
- Administrators can manually change poster assignments.

---

## 6. Schedule Conflict Detection

### Required
- The system checks for room, presenter, faculty mentor, session, and time conflicts.
- The system identifies applications that cannot satisfy required scheduling constraints.
- The system provides enough information for administrators to determine why an assignment failed.
- Required constraints are rechecked after manual schedule changes.

### Desired
- Conflict messages clearly identify the applications and assignments involved.

---

## 7. Manual Schedule Management

### Required
- Administrators can view and manually modify the generated schedule.
- Administrators can change presentation rooms, sessions, and time slots.
- Administrators can change poster assignments.
- Manual changes are checked for required scheduling conflicts.
- Administrators can correct automatically generated assignments that do not meet scheduling requirements.

### Desired
- The system warns administrators before saving a conflicting change.

---

## 8. Schedule and Agenda Display

### Required
- The system displays the generated SCAD agenda.
- The agenda displays the session, presentation time, topic, presenter(s), faculty mentor, assigned room or poster number, and panel moderator when applicable.
- The agenda reflects administrative changes made after automatic generation.

### Desired
- Users can filter the agenda by session, room, department, or other relevant information.
- Separate presentation and poster views are available.
- The agenda is formatted for easy printing.

### Aspirational
- The finalized agenda can be exported as a PDF.

---

## 9. Schedule Finalization

### Required
- Administrators can review the complete schedule before finalization.
- The system identifies unresolved scheduling problems.
- Administrators can correct unresolved assignments.
- Every submitted application has a schedule assignment or administrator-attention status.

### Desired
- The system provides a summary of unresolved conflicts and unscheduled applications.

### Aspirational
- Administrators can lock a finalized schedule to prevent accidental changes.

---

## 10. Validation, Errors, and User Interface

### Required
- User input is validated before being stored.
- Required fields cannot be submitted empty.
- Understandable error messages are displayed.
- Database errors do not silently cause submitted information to be lost.
- Scheduling errors are reported instead of silently producing an invalid schedule.
- The website provides navigation between public and administrative functionality.
- Administrative pages clearly distinguish applications, scheduling, conflicts, and the final agenda.

### Desired
- Error messages suggest how invalid information can be corrected.
- The interface uses consistent formatting, navigation, and terminology.

### Aspirational
- The website is responsive on common desktop and mobile screen sizes.

---

## 11. Database and System Reliability

### Required
- Application data remains available after submission.
- Administrative edits persist after leaving and returning to the application.
- Scheduling assignments are stored in the database.
- Regenerating a schedule does not create duplicate scheduling assignments.

### Aspirational
- The system can support multiple SCAD events without requiring the application to be rebuilt.

---

# Proof of Concept Issues

1. **Public Application Form** – Create and validate a presentation/poster submission form.
2. **Application Database** – Create the database schema and store/retrieve submitted applications, presenters, faculty mentors, departments, courses, and application types.
3. **Administrative Application Management** – Create an authorized application list and allow administrators to edit and save applications.
4. **Schedule Data Model** – Create database structures for sessions, 20-minute time slots, rooms, poster numbers, and assignments.
5. **Presentation Scheduling** – Implement automatic scheduling while preventing required conflicts.
6. **Scheduling Constraints** – Implement required scheduling rules and identify unscheduled applications.
7. **Poster Scheduling** – Automatically assign unique poster numbers.
8. **Agenda Display** – Display sessions, times, topics, presenters, mentors, rooms/poster numbers, and moderators.
9. **Manual Schedule Editing** – Allow administrators to modify assignments while checking for conflicts.
10. **Conflict Reporting** – Clearly identify unscheduled applications and scheduling conflicts for administrator resolution.

---

# Scheduling Constraints

## Required Constraints

The scheduling system must:

1. Prevent two presentations from occupying the same room at the same time.
2. Prevent presenters from having conflicting presentation times.
3. Prevent faculty mentors from having conflicting presentation times.
4. Keep presentations within available sessions and time slots.
5. Assign presentations to available rooms.
6. Assign posters unique poster numbers.
7. Identify applications that cannot be scheduled while satisfying required constraints.
8. Recheck required constraints after manual schedule changes.

## Scheduling Preferences

When possible, the system should:

1. Keep presentations from the same class together in the same room and session.
2. Avoid scheduling presentations from the same department at the same time.
3. Distribute departments across presentation sessions.
4. Group related presentation topics.
5. Place related posters near one another.

If a preference conflicts with a required constraint, the required constraint takes priority.

---

# Design References

Design images will be added as the interface is finalized.

Planned designs include:

1. Public Application Form
2. Application Submission Confirmation
3. Administrative Application List
4. Application Editing Screen
5. Schedule Generation Screen
6. Generated Schedule/Agenda
7. Manual Schedule Editing Screen
8. Scheduling Conflict/Unresolved Application Screen