# WBS dictionary

Stable product IDs identify the same work package in all four views.

| ID | Description | Deliverable | Owner | Acceptance criterion |
|---|---|---|---|---|
| 5.1 | Scope and release planning (increment 1) | Scope and acceptance checklist | Project Lead | Each of the four increments has acceptance criteria |
| 1.1 | Data and access design (increment 1) | Schema and role matrix | Backend Developer | Complaint ownership, status and role rules are documented |
| 1.2 | Authentication and administration (increment 1) | Login and admin screens | Backend Developer | Admin manages users, roles and hostel records; unauthorized roles are blocked |
| 1.3 | Complaint submission (increment 1) | Student complaint form | Application Developer | A signed-in student can submit a valid category and description and receive an ID |
| 1.4 | Intake and access verification (increment 1) | Increment 1 test evidence | QA Lead | Valid submissions persist and invalid or unauthorized requests are rejected |
| 2.1 | Assignment and status design (increment 2) | Assignment and transition rules | Backend Developer | Rules specify eligible staff and valid status transitions |
| 2.2 | Warden review and assignment (increment 2) | Warden queue and assignment controls | Backend Developer | A warden can review and assign a complaint to eligible staff |
| 2.3 | Student status tracking (increment 2) | Student complaint history | Application Developer | Students see current status and history for their own complaints |
| 2.4 | Assignment and tracking verification (increment 2) | Increment 2 test evidence | QA Lead | Assignment and visibility tests pass for student, warden and staff roles |
| 3.1 | Staff work updates (increment 3) | Staff work queue and status update service | Backend Developer | Staff can update their assigned complaints only |
| 3.2 | Student resolution view (increment 3) | Resolution details screen | Application Developer | The student sees the final resolution and timestamp |
| 3.3 | Resolution workflow verification (increment 3) | Increment 3 test evidence | QA Lead | A complaint completes the full flow from submission through resolution |
| 4.1 | Time based escalation (increment 4) | Overdue complaint rule | Backend Developer | An overdue unresolved complaint appears in the warden escalation queue |
| 4.2 | Lifecycle notification integration (increment 4) | Notification templates and event integration | Application Developer | Submission, assignment, status, resolution and escalation events each produce a notification |
| 4.3 | Complaint reports (increment 4) | Warden reporting screen | Backend Developer | Counts by category and status match seeded complaint records |
| 4.4 | Escalation and regression verification (increment 4) | Increment 4 test evidence | QA Lead | Overdue escalation, notifications and reports pass with prior workflows intact |
| 5.2 | Deployment and handover (increment 4) | Deployed build and setup guide | Release Engineer | The documented setup starts the app and passes a smoke check |
