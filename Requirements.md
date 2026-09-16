# Requirements

The Etown SCAD Scheduling System is a web-based application that allows students and faculty to submit SCAD presentation and poster applications and allows authorized administrators to review applications, generate a schedule, resolve scheduling conflicts, and manage the final agenda.

Each requirement is categorized as **Required**, **Desired**, or **Aspirational**.

- **Required** - Core functionality necessary for the system to function.
- **Desired** - Functionality that improves usability and makes the system more useful.
- **Aspirational** - Additional functionality that would improve the system but is not necessary for the main purpose of the application.

---

## 1. Public Application Submission

### 1.1 — Required
Users can access a public SCAD application page without administrative access.

### 1.2 — Required
Users can select whether they are submitting a presentation or poster application.

### 1.3 — Required
Users can enter the title or topic of their presentation or poster.

### 1.4 — Required
Users can enter the name(s) of the student presenter(s).

### 1.5 — Required
Users can enter the faculty mentor associated with the presentation or poster.

### 1.6 — Required
Users can select or enter the appropriate department.

### 1.7 — Required
Users can select or enter the course associated with the presentation or poster.

### 1.8 — Required
Users can provide any other information required by the SCAD scheduling requirements.

### 1.9 — Required
The application form validates required fields before allowing the application to be submitted.

### 1.10 — Required
The system displays clear validation messages when required information is missing or invalid.

### 1.11 — Required
Users receive confirmation that their application was successfully submitted.

### 1.12 — Desired
The application form provides instructions or descriptions explaining what information should be entered in each field.

### 1.13 — Desired
The application form is responsive and usable on desktop, tablet, and mobile devices.

### 1.14 — Aspirational
Users can save an incomplete application and return to finish it later.

---

## 2. Application Data Storage

### 2.1 — Required
The system stores submitted applications in a relational database.

### 2.2 — Required
The database stores all required information from an application without losing or altering the submitted data.

### 2.3 — Required
The system stores whether an application is for a presentation or poster.

### 2.4 — Required
The system stores presenters and their relationship to each application.

### 2.5 — Required
The system stores faculty mentor information.

### 2.6 — Required
The system stores department and course information.

### 2.7 — Required
The system stores scheduling information associated with an application once it has been scheduled.

### 2.8 — Required
Application information can be retrieved from the database by authorized administrative users.

### 2.9 — Desired
The system uses standardized department and course values to reduce inconsistent data entry.

### 2.10 — Aspirational
The system maintains a history of changes made to application information.

---

## 3. Administrative Access

### 3.1 — Required
Authorized administrators can access an administrative section of the website.

### 3.2 — Required
Unauthorized users cannot access administrative functionality.

### 3.3 — Required
Administrators can view submitted SCAD applications.

### 3.4 — Required
Administrators can distinguish between presentation and poster applications.

### 3.5 — Desired
Administrators can search for applications by presenter, title, department, course, or faculty mentor.

### 3.6 — Desired
Administrators can filter applications by application type or scheduling status.

---

## 4. Application Review and Editing

### 4.1 — Required
Administrators can view the complete information submitted for an application.

### 4.2 — Required
Administrators can edit application information when submitted information is incorrect or incomplete.

### 4.3 — Required
Changes made by an administrator are saved to the database.

### 4.4 — Required
The system validates edited application information before saving it.

### 4.5 — Required
Administrators can identify applications with missing or invalid information before generating a schedule.

### 4.6 — Desired
The system visually identifies applications that require administrator attention.

### 4.7 — Desired
Administrators can mark an application as reviewed.

### 4.8 — Aspirational
The system records which administrator made a change and when the change occurred.

---

## 5. Presentation Scheduling

### 5.1 — Required
Administrators can initiate automatic schedule generation.

### 5.2 — Required
The system assigns each presentation to one of the designated presentation sessions.

### 5.3 — Required
The system assigns each presentation to a 20-minute time slot.

### 5.4 — Required
The system assigns each presentation to an available room.

### 5.5 — Required
The system prevents two presentations from being assigned to the same room at the same time.

### 5.6 — Required
Presentations from the same class are assigned to the same room and presentation session when sufficient capacity exists.

### 5.7 — Required
The system identifies presentations that cannot be assigned while satisfying required scheduling constraints.

### 5.8 — Required
The system informs the administrator when applications cannot be scheduled automatically.

### 5.9 — Required
The system checks for scheduling conflicts involving presenters and faculty mentors.

### 5.10 — Required
The system prevents presentations from being scheduled outside the available session times.

### 5.11 — Desired
The scheduling algorithm attempts to avoid scheduling presentations from the same department at the same time.

### 5.12 — Desired
The scheduling algorithm attempts to distribute different departments across sessions.

### 5.13 — Desired
The scheduling algorithm attempts to group related presentation topics when possible.

### 5.14 — Aspirational
The administrator can configure scheduling priorities or constraints before generating the schedule.

---

## 6. Poster Scheduling

### 6.1 — Required
The system identifies poster applications separately from presentation applications.

### 6.2 — Required
The system assigns each poster a unique poster number.

### 6.3 — Required
The system prevents duplicate poster numbers.

### 6.4 — Required
The system assigns posters to the designated poster session.

### 6.5 — Desired
The system attempts to place related posters near one another based on department, course, or topic.

### 6.6 — Desired
The administrator can manually change a poster's assigned poster number.

---

## 7. Schedule Conflict Detection

### 7.1 — Required
The system checks the generated schedule for room conflicts.

### 7.2 — Required
The system checks for presenters assigned to multiple presentations at the same time.

### 7.3 — Required
The system checks for faculty mentors assigned to conflicting presentations.

### 7.4 — Required
The system checks that presentations remain within valid session and time boundaries.

### 7.5 — Required
The system identifies applications that cannot satisfy required scheduling constraints.

### 7.6 — Required
The system provides enough information for an administrator to determine why an assignment could not be made.

### 7.7 — Required
The system rechecks required constraints after an administrator manually changes a schedule assignment.

### 7.8 — Desired
Conflict messages clearly identify the applications and scheduling assignments involved in the conflict.

---

## 8. Manual Schedule Management

### 8.1 — Required
Administrators can view the generated schedule.

### 8.2 — Required
Administrators can manually change the room assigned to a presentation.

### 8.3 — Required
Administrators can manually change the presentation's session.

### 8.4 — Required
Administrators can manually change the presentation's time slot.

### 8.5 — Required
Administrators can manually change poster assignments.

### 8.6 — Required
The system checks manual changes for required scheduling conflicts.

### 8.7 — Required
Administrators can correct automatically generated assignments that do not meet scheduling requirements.

### 8.8 — Desired
The system warns administrators before saving a change that creates a scheduling conflict.

### 8.9 — Aspirational
Administrators can undo recent schedule changes.

---

## 9. Schedule and Agenda Display

### 9.1 — Required
The system displays the generated SCAD agenda.

### 9.2 — Required
The agenda displays the presentation or poster session.

### 9.3 — Required
The agenda displays the presentation time when applicable.

### 9.4 — Required
The agenda displays the presentation or poster topic.

### 9.5 — Required
The agenda displays the presenter(s).

### 9.6 — Required
The agenda displays the faculty mentor.

### 9.7 — Required
The agenda displays the assigned room for presentations.

### 9.8 — Required
The agenda displays the assigned poster number for posters.

### 9.9 — Required
The agenda displays the panel moderator for presentations when applicable.

### 9.10 — Required
The agenda reflects administrative changes made after automatic schedule generation.

### 9.11 — Desired
Users can filter the agenda by session, room, department, or other relevant scheduling information.

### 9.12 — Desired
The agenda provides separate views for presentations and posters.

### 9.13 — Desired
The agenda is formatted for easy printing.

### 9.14 — Aspirational
The system can export the finalized agenda as a PDF.

---

## 10. Schedule Finalization

### 10.1 — Required
Administrators can review the complete schedule before considering it finalized.

### 10.2 — Required
The system identifies unresolved scheduling problems before the schedule is finalized.

### 10.3 — Required
The system allows administrators to make corrections to unresolved assignments.

### 10.4 — Required
The finalized schedule contains an assignment or administrator-attention status for every submitted application.

### 10.5 — Desired
The system provides a summary of unresolved conflicts and unscheduled applications.

### 10.6 — Aspirational
Administrators can lock a finalized schedule to prevent accidental changes.

---

## 11. Data Validation and Error Handling

### 11.1 — Required
The system validates user input before storing an application.

### 11.2 — Required
The system prevents required fields from being submitted empty.

### 11.3 — Required
The system provides understandable error messages when invalid information is entered.

### 11.4 — Required
Database errors do not cause submitted information to be silently lost.

### 11.5 — Required
Scheduling errors are reported to the administrator rather than silently producing an invalid schedule.

### 11.6 — Desired
Error messages provide suggestions for correcting invalid information.

---

## 12. User Interface

### 12.1 — Required
The website provides navigation between the public application functionality and appropriate administrative pages.

### 12.2 — Required
Administrative pages clearly distinguish applications, scheduling, conflicts, and the final agenda.

### 12.3 — Desired
The interface uses consistent formatting, navigation, and terminology throughout the application.

### 12.4 — Desired
The website is responsive on common desktop and mobile screen sizes.

### 12.5 — Desired
The interface uses visual indicators to distinguish required information, conflicts, unresolved applications, and finalized assignments.

### 12.6 — Aspirational
The website follows accessibility practices such as keyboard navigation, appropriate labels, and sufficient contrast.

---

## 13. Database and System Reliability

### 13.1 — Required
Application data remains available after the user submits the application.

### 13.2 — Required
Administrative edits persist after the administrator leaves and returns to the application.

### 13.3 — Required
Scheduling assignments are stored in the database.

### 13.4 — Required
The system does not create duplicate scheduling assignments when a schedule is regenerated.

### 13.5 — Desired
The system provides clear feedback while a schedule is being generated.

### 13.6 — Aspirational
The system supports multiple SCAD events without requiring the application to be rebuilt.

---

# Proof of Concept Issues

The following requirements are planned for implementation during the Proof of Concept milestone. Each item will be created as a GitHub Issue with the `enhancement` label and `Proof Of Concept` milestone.

## PoC Issue 1 — Create Public Application Form

Users can submit a SCAD presentation or poster application through a public web form. The form will collect the information required for scheduling, including application type, topic, presenter(s), faculty mentor, department, and course. Required fields will be validated before submission.

## PoC Issue 2 — Connect Application Form to Database

Store submitted SCAD applications in the relational database and ensure that all required application information can be retrieved after submission.

## PoC Issue 3 — Create Application Database Schema

Create the database tables and relationships required to store SCAD applications, presenters, faculty mentors, departments, courses, and application types.

## PoC Issue 4 — Create Administrative Application List

Create an administrative page that allows an authorized administrator to view submitted SCAD applications and their associated information.

## PoC Issue 5 — Add Administrative Application Editing

Allow administrators to edit application information and save the changes to the database.

## PoC Issue 6 — Create Basic Schedule Data Model

Create the database structures needed to store presentation sessions, 20-minute time slots, rooms, poster numbers, and scheduling assignments.

## PoC Issue 7 — Implement Basic Presentation Scheduling

Implement the initial scheduling algorithm that assigns presentations to available sessions, rooms, and 20-minute time slots while preventing two presentations from occupying the same room at the same time.

## PoC Issue 8 — Implement Required Scheduling Constraints

Add required scheduling checks, including keeping presentations from the same class in the same room and session when possible and identifying assignments that cannot satisfy required constraints.

## PoC Issue 9 — Implement Poster Number Assignment

Automatically assign unique poster numbers to submitted poster applications.

## PoC Issue 10 — Display Generated Agenda

Create an agenda view displaying the session, presentation time, topic, presenter(s), faculty mentor, room or poster number, and panel moderator when applicable.

## PoC Issue 11 — Add Manual Schedule Editing

Allow administrators to manually change presentation and poster assignments after automatic schedule generation while checking changes for required scheduling conflicts.

## PoC Issue 12 — Add Schedule Conflict Reporting

Identify and clearly display applications that could not be scheduled or schedule changes that violate required constraints so administrators can resolve them manually.

---

# Scheduling Constraints

The scheduling system will distinguish between required constraints and preferred scheduling goals.

## Required Constraints

The scheduling system must:

1. Prevent two presentations from being assigned to the same room at the same time.
2. Prevent presenters from being assigned to conflicting presentation times.
3. Prevent faculty mentors from being assigned to conflicting presentation times.
4. Keep presentations within the available sessions and time slots.
5. Assign presentations to available rooms.
6. Assign posters unique poster numbers.
7. Identify applications that cannot be scheduled while satisfying the required constraints.
8. Recheck required constraints after manual schedule changes.

## Scheduling Preferences

When possible, the scheduling system should:

1. Keep presentations from the same class together in the same room and session.
2. Avoid scheduling presentations from the same department at the same time.
3. Distribute departments across presentation sessions.
4. Group related presentation topics.
5. Place related posters near one another.

If a scheduling preference cannot be satisfied without violating a required constraint, the required constraint takes priority and the application will be flagged for administrator review when necessary.

---

# Design References

Design images will be added to the relevant requirements as the interface is finalized.

Planned design references include:

1. Public Application Form
2. Application Submission Confirmation
3. Administrative Application List
4. Application Editing Screen
5. Schedule Generation Screen
6. Generated Schedule/Agenda
7. Manual Schedule Editing Screen
8. Scheduling Conflict/Unresolved Application Screen