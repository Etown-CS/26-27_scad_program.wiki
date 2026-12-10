# Project Description

## Description:

An auto scheduler for SCAD Day presentations at Etown College. Users start on a SCAD homepage, which links to the public application form and the public agenda. On the form, users submit students' information, presentation information, group information, mentor information, panel information, etc. Submitted forms are saved to the Supabase database and split into the project's tables.

In the admin site, the SCAD coordinator reviews and approves submissions, then generates a draft schedule with the auto scheduler (OR-Tools). The scheduler follows hard constraints and preferences as well as it can, and reports any conflicts it could not resolve. The coordinator can edit the draft and then publish it. Once published, the schedule appears on the public agenda page, where visitors can also save it as a PDF.

## Technologies: a list of the technologies you plan to use: frameworks, libraries, hosting services, etc.
Supabase
Django
Python packages (Django, psycopg, python-dotenv, OR-Tools)

## Client: your client's name, position, and company/institution
Stakeholder: Carol, Academic Affairs Program Coordinator Elizabethtown College