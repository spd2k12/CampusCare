# System Design (editable text source)

## Architecture
Browser (Student / Staff / Admin)
        |
        v
Flask Web Application (routes, validation, session and role checks)
        |
        v
SQLite Database
  |-- Users
  |-- Complaints
  |-- Feedback

## Complaint workflow
Student submits -> Submitted -> Admin assigns -> Assigned -> Staff updates -> In Progress -> Resolved -> Student feedback

## ER relationship summary
USERS (1) -------- (M) COMPLAINTS as student
USERS (1) -------- (M) COMPLAINTS as assigned staff
COMPLAINTS (1) --- (0..1) FEEDBACK
USERS (1) -------- (M) FEEDBACK
