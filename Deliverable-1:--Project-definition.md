# Deliverable 1 — UniHire
 
## Project Definition and Software Requirements Specification
 
| Project Information | Details |
|---|---|
| Project | UniHire — University Student Job Matching Web Platform |
| Team Members | *Johan Peña*  / *Mateo Gomez* / *Andres Giraldo* / *Sebastián Henao*| 
| Course | *Proyecto Integrador 1* |
| Institution | *EAFIT* |
| Version | 1 |
 
---
 
## 1. Introduction
 
## 1.1 Product Perspective
 
UniHire is a standalone web application designed to help university students obtain their first professional experience. It is not a component of a larger pre-existing system.
 
The application addresses the difficulty many students face when trying to find internships or entry-level jobs, since traditional job platforms prioritize prior work experience. UniHire centralizes academic knowledge, technical skills, certifications, and interests into a single platform that matches students with relevant opportunities, and allows companies to publish and manage job offers targeted at early-career candidates.
 
Members of the platform may register as **students** or **companies**. Students build a profile used for matching and applications, while companies create and manage job offers and review candidates.
 

### System Interfaces
 
UniHire operates as an independent web application and does not form part of another institution's information system.
 
### User Interfaces
 
The application is accessed through a web browser on desktop computers, tablets, and mobile devices.
 
The interface provides separate functions according to the authenticated user's role:
 
- **Students** can create and edit their profile, search and filter job offers, apply to opportunities, and track the status of their applications.
- **Companies** can create and manage job offers, and review candidate profiles and resumes.
### Hardware Interfaces
 
Users require a device with:
 
- A modern web browser.
- Internet access.
- A local file system or storage location to upload a resume (PDF) when applicable.
### Software Interfaces
 
UniHire interacts with:
 
- A relational database for persistent storage of user, profile, job offer, and application data.
- A file storage service for resumes uploaded in PDF format.
- A notification service (email and/or in-app) for job recommendations and application status updates.
### Communication Interfaces
 
- Client-server communication occurs through HTTPS.
- Notifications are sent through an email service and/or in-app notification channel.
### Memory and Storage Constraints
 
Uploaded resumes must comply with the file format (PDF) and maximum file size defined by the application to control storage usage.
 
### Operational Constraints
 
- The application is intended to operate continuously, with scheduled maintenance performed outside peak usage hours.
- Only users who complete registration with a valid email address and password may access the platform.
### Site Adaptation Requirements
 
The application must use terminology, job categories, and visual elements appropriate for a university and early-career job-seeking audience.
 
## 1.2 Product Functions
 
UniHire allows registered **students** to:
 
- Register and log in using an email address and password.
- Create and update a profile containing academic information, technical skills, certifications, interests, and resume.
- Upload and update a resume in PDF format.
- Search and filter job offers by location, category, required skills, and work modality.
- Receive job offer recommendations based on their profile.
- Apply directly to job offers through the platform.
- Track the status of submitted applications.
- Receive notifications about matching opportunities and application updates.
UniHire allows registered **companies** to:
 
- Register and log in using an email address and password.
- Create, edit, and manage internship and entry-level job offers.
- Review student profiles and resumes submitted to their job offers.
- Manage candidates for each posted offer.
- Edit their company profile information.

---

## 1.3 User Characteristics
 
UniHire defines two primary user roles: **Student** and **Company**.
 
| User Type | Characteristics |
|---|---|
| Student | A university student seeking their first professional experience, generally with little to no prior work experience. Users are expected to have basic-to-intermediate experience using web applications on desktop or mobile devices. They use the application to build a profile, discover opportunities, and apply to internships or entry-level jobs. |
| Company | An organization representative responsible for posting job opportunities and reviewing candidates. Users are expected to have basic-to-intermediate experience using web administration interfaces. |
 
## 1.4 Limitations
 
### Regulatory Policies
 
Personal information collected by the application must be handled according to applicable personal data protection regulations.
 
### Institutional Access
 
Registration is open to any user (student or company) who provides a valid email address; no institutional email domain restriction is required for the MVP.
 
### Hardware Limitations
 
The quality and completeness of the student profile (e.g., resume formatting) depends on the user's device and available files.
 
### Interfaces with Other Applications
 
UniHire does not integrate with external Applicant Tracking Systems (ATS) or academic information systems in the MVP.
 
### Parallel Operation
 
Not applicable — UniHire is a new, standalone platform with no legacy system to run in parallel.
 
### Audit Functions
 
The system does not maintain a deletion history for job offers in the MVP (see FR26, Won't for now).
 
### Control Functions
 
Access to management functions (creating/editing job offers, reviewing candidates) is restricted to the company role that owns the corresponding job offer.
 
### Quality Requirements
 
See Non-Functional / Usability / Logical Database Requirements below.
 
### Application Criticality
 
The platform is not mission-critical infrastructure; however, authentication and data integrity must be reliably enforced, as described in the Security and Logical Database requirements.
 
### Security Considerations
 
- Passwords must be stored using secure hashing, never in plain text.
- Authentication credentials must be protected against unauthorized access.
- Personal contact information must not be publicly exposed without user consent.
- Functions restricted to companies (job offer management, candidate review) must not be accessible to students, and vice versa.
---
 
# 2. Specific Requirements
 
The specific requirements define the functions, quality characteristics, and data constraints that UniHire must satisfy.
 
Each requirement is identified with a unique code:
 
- **FR:** Functional Requirement
- **UR:** Usability Requirement
- **DR:** Logical Database Requirement
The requirements describe what the web application must provide, without defining a particular implementation technology.
 
## 2.1 Functional Requirements
 
Functional requirements describe the actions and services that UniHire must provide to students and companies.
 
### Requirements Prioritization — MoSCoW
 
The functional requirements were prioritized using the MoSCoW method.
 
| Priority | Description |
|---|---|
| Must | Essential requirements required for the core operation of the application. |
| Should | Important requirements that provide significant value but may be implemented after the essential functionality. |
| Could | Desirable requirements that provide additional value but are not essential for the first operational version. |
| Won't for now | Requirements intentionally deferred to a future release. |
 
### Prioritized Functional Requirements
 
| ID | Functional Requirement | Priority | Sprint |
|---|---|---|---|
| FR01 | User Registration | Must | Sprint 1 |
| FR02 | User Login | Must | Sprint 1 |
| FR03 | Student Profile Creation | Must | Sprint 1 |
| FR04 | Company Profile Creation | Must | Sprint 1 |
| FR05 | Create Job Offer | Must | Sprint 1 |
| FR06 | Edit Job Offer | Must | Sprint 1 |
| FR07 | Job Offer Recommendation | Must | Sprint 1 |
| FR08 | Submit Job Application | Must | Sprint 1 |
| FR09 | Search Job Offers | Should | Sprint 2 |
| FR10 | Filter Job Offers | Should | Sprint 2 |
| FR11 | Upload Resume | Should | Sprint 2 |
| FR12 | Update Resume | Should | Sprint 2 |
| FR13 | Track Application Status | Should | Sprint 2 |
| FR14 | Review Candidate Profile | Should | Sprint 2 |
| FR15 | Review Submitted Resume | Should | Sprint 2 |
| FR16 | Manage Candidates per Offer | Should | Sprint 2 |
| FR17 | Job Match Notifications | Could | Sprint 3 |
| FR18 | Application Status Notifications | Could | Sprint 3 |
| FR19 | Edit Student Profile | Could | Sprint 3 |
| FR20 | Edit Company Profile | Could | Sprint 3 |
| FR21 | Delete Job Offer | Could | Sprint 3 |
| FR22 | Password Recovery | Won't (for now) | — |
| FR23 | Deleted Job Offer History | Won't (for now) | — |
 
### Sprint Distribution
 
**Sprint 1 — Core Functionality**
 
- FR01 — User Registration
- FR02 — User Login
- FR03 — Student Profile Creation
- FR04 — Company Profile Creation
- FR05 — Create Job Offer
- FR06 — Edit Job Offer
- FR07 — Job Offer Recommendation
- FR08 — Submit Job Application
**Sprint 2 — Search, Applications, and Candidate Management**
 
- FR09 — Search Job Offers
- FR10 — Filter Job Offers
- FR11 — Upload Resume
- FR12 — Update Resume
- FR13 — Track Application Status
- FR14 — Review Candidate Profile
- FR15 — Review Submitted Resume
- FR16 — Manage Candidates per Offer
**Sprint 3 — Notifications and Profile Management**
 
- FR17 — Job Match Notifications
- FR18 — Application Status Notifications
- FR19 — Edit Student Profile
- FR20 — Edit Company Profile
- FR21 — Delete Job Offer
### Functional Requirements Specification
 
Each functional requirement includes:
 
- Description
- Priority
- Assigned sprint
- Responsible team member
- Preconditions
- Main flow
- Acceptance criteria
- Postconditions
*(Detail each FR — FR01 through FR23 — following this structure, as done for FR01–FR20 in the BackToYou example.)*
 
---
 
## 2.2 Usability Requirements
 
Usability requirements define measurable criteria related to the effectiveness, efficiency, accessibility, and consistency of the UniHire user experience.
 
| ID | Usability Requirement |
|---|---|
| UR01 | A first-time student user shall be able to complete the registration process in three steps or fewer and within two minutes, without external assistance. |
| UR02 | The system shall return job search results and recommendations within three seconds for at least 95% of requests under normal operating conditions. |
| UR03 | A first-time student user shall be able to create and submit a complete profile, including academic information, skills, and resume upload, within ten minutes and without external guidance. |
| UR04 | The user interface shall remain legible and fully functional on devices with screen widths between 360 pixels and 1920 pixels. |
| UR05 | At least 90% of users participating in a usability test shall correctly identify the current status of a job application (Submitted, Under Review, Accepted, or Rejected) without additional explanation. |
| UR06 | The visual identity of the platform, including colors, typography, terminology, and logo usage, shall remain consistent across all pages of the application, as verified through a design compliance checklist. |
 
---
 
## 2.3 Logical Database Requirements
 
Logical database requirements define the information that UniHire must store, the relationships between its data entities, the integrity constraints that must be enforced, and the required data-retention conditions.
 
| ID | Logical Database Requirement |
|---|---|
| DR01 | The system shall store a record for each user containing the user's email address, password hash, assigned role, account status, and registration date. |
| DR02 | The system shall store a record for each student profile containing the full name, academic information, technical skills, certifications, interests, and a reference to the uploaded resume, associated with a valid registered user. |
| DR03 | The system shall store a record for each company profile containing the company name, industry, description, and location, associated with a valid registered user. |
| DR04 | The system shall store a record for each job offer containing its title, description, location, work modality, category, required skills, status, and creation date, associated with the company that published it. |
| DR05 | The system shall store a record for each job application containing the applicant reference, the job offer reference, the current application status, the application date, and the date of the last status update. |
| DR06 | The system shall enforce referential integrity so that every job application is associated with an existing registered student and an existing job offer, and no application can exist without both valid references. |
 
---
 
## 3. Video

https://www.youtube.com/watch?v=Iu5cuEbgHBs

 
 
# 4. Project Management
 
## 4.1 GitHub Project
 
The UniHire project tasks and requirements are managed through GitHub Projects.
 
The following **Must** requirements were assigned to Sprint 1:
 
- FR01 — User Registration
- FR02 — User Login
- FR03 — Student Profile Creation
- FR04 — Company Profile Creation
- FR05 — Create Job Offer
- FR06 — Edit Job Offer
- FR07 — Job Offer Recommendation
- FR08 — Submit Job Application
**GitHub Project link:** *To be added*
 
## 4.2 Weekly Meetings
 
Weekly meeting records will be added after confirming the required format with the course instructor.
 
## 4.3 Sprint Retrospective
 
The Sprint 1 retrospective will be documented after completing the sprint and confirming the required format with the course instructor.