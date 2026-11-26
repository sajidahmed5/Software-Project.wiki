<html>
<body>
<!--StartFragment--><h1><span>JobBuddy – AI Resume and Cover Letter Builder with Job Finder</span></h1><p><strong><span>Final Project Report | CSE451 – Software Engineering</span></strong></p><div><hr></div><h2><span>Project Information</span></h2>
Field | Details
-- | --
Project Name | JobBuddy
Project Type | AI-Powered Web Application
Course Code | CSE451
Course Title | Software Engineering
Section | 02
Semester | Autumn 2026
Submitted To | Dr. Md. Mushfique Anwar
Department | Computer Science and Engineering
School | School of Engineering, Technology and Sciences
Group | Group 5
Submission Date | November 28, 2026

<div><hr></div><h1><span>13. Conclusion</span></h1><p><span>JobBuddy is an AI-powered web application developed to simplify the process of preparing job application documents and finding suitable employment opportunities.</span></p><p><span>The project combines AI-powered resume generation, personalized cover letter creation, and job-finding functionalities into one platform.</span></p><p><span>By using HTML5, CSS3, Vanilla JavaScript, Supabase, and the Groq API, the team developed a modular application structure that supports maintainability and future improvements.</span></p><p><span>Throughout the project, the team applied software engineering concepts such as requirement elicitation, requirement analysis, UML modeling, architectural design, coding standards, source code documentation, usability principles, and unit testing.</span></p><p><span>Overall, JobBuddy demonstrates how AI and modern web technologies can help students, fresh graduates, and professionals prepare for employment opportunities more efficiently.</span></p><div><hr></div><p><strong><span>Project:</span></strong><span> JobBuddy – AI Resume and Cover Letter Builder with Job Finder</span></p><p><strong><span>Course:</span></strong><span> CSE451 – Software Engineering</span></p><p><strong><span>Group:</span></strong><span> 5</span></p><p><strong><span>Semester:</span></strong><span> Autumn 2026</span></p><p><strong><span>Submission Date:</span></strong><span> November 28, 2026</span></p><!--EndFragment-->
</body>
</html># JobBuddy – AI Resume and Cover Letter Builder with Job Finder

**Final Project Report | CSE451 – Software Engineering**

---

## Project Information

| Field | Details |
|---|---|
| Project Name | JobBuddy |
| Project Type | AI-Powered Web Application |
| Course Code | CSE451 |
| Course Title | Software Engineering |
| Section | 02 |
| Semester | Autumn 2026 |
| Submitted To | Dr. Md. Mushfique Anwar |
| Department | Computer Science and Engineering |
| School | School of Engineering, Technology and Sciences |
| Group | Group 5 |
| Submission Date | November 28, 2026 |

### Submitted By

| Name | Student ID |
|---|---|
| Mostofa Ahmed Sajid | 2330066 |
| Kazi Ismat Nahar Epthi | 2330813 |
| Mithila Akter | 2220690 |
| Sayma Akter | 2320543 |

---

# Table of Contents

1. [[Introduction](https://github.com/sajidahmed5/Software-Project/wiki/Home/_edit#1-introduction)](#1-introduction)
2. [[Software Requirement Specification (SRS)](https://github.com/sajidahmed5/Software-Project/wiki/Home/_edit#2-software-requirement-specification-srs)](#2-software-requirement-specification-srs)
   - [[Purpose](https://github.com/sajidahmed5/Software-Project/wiki/Home/_edit#21-purpose)](#21-purpose)
   - [[Project Scope](https://github.com/sajidahmed5/Software-Project/wiki/Home/_edit#22-project-scope)](#22-project-scope)
   - [[Overall Description](https://github.com/sajidahmed5/Software-Project/wiki/Home/_edit#23-overall-description)](#23-overall-description)
   - [[Product Features](https://github.com/sajidahmed5/Software-Project/wiki/Home/_edit#24-product-features)](#24-product-features)
   - [[User Classes](https://github.com/sajidahmed5/Software-Project/wiki/Home/_edit#25-user-classes-and-characteristics)](#25-user-classes-and-characteristics)
   - [[Operating Environment](https://github.com/sajidahmed5/Software-Project/wiki/Home/_edit#26-operating-environment)](#26-operating-environment)
   - [[Functional Requirements](https://github.com/sajidahmed5/Software-Project/wiki/Home/_edit#27-functional-requirements)](#27-functional-requirements)
   - [[Nonfunctional Requirements](https://github.com/sajidahmed5/Software-Project/wiki/Home/_edit#28-nonfunctional-requirements)](#28-nonfunctional-requirements)
   - [[External Interface Requirements](https://github.com/sajidahmed5/Software-Project/wiki/Home/_edit#29-external-interface-requirements)](#29-external-interface-requirements)
   - [[Requirement Elicitation](https://github.com/sajidahmed5/Software-Project/wiki/Home/_edit#210-requirement-elicitation)](#210-requirement-elicitation)
   - [[Requirement Analysis and Negotiation](https://github.com/sajidahmed5/Software-Project/wiki/Home/_edit#211-requirement-analysis-and-negotiation)](#211-requirement-analysis-and-negotiation)
3. [[Software Design Specification (SDS)](https://github.com/sajidahmed5/Software-Project/wiki/Home/_edit#3-software-design-specification-sds)](#3-software-design-specification-sds)
   - [[UML Use Case Diagram](https://github.com/sajidahmed5/Software-Project/wiki/Home/_edit#31-uml-use-case-diagram)](#31-uml-use-case-diagram)
   - [[State Diagram](https://github.com/sajidahmed5/Software-Project/wiki/Home/_edit#32-state-diagram)](#32-state-diagram)
   - [[Data Flow Diagram](https://github.com/sajidahmed5/Software-Project/wiki/Home/_edit#33-data-flow-diagram)](#33-data-flow-diagram)
   - [[Use Case Narratives](https://github.com/sajidahmed5/Software-Project/wiki/Home/_edit#34-use-case-narratives)](#34-use-case-narratives)
4. [[System Architecture](https://github.com/sajidahmed5/Software-Project/wiki/Home/_edit#4-system-architecture)](#4-system-architecture)
   - [[Architectural Pattern](https://github.com/sajidahmed5/Software-Project/wiki/Home/_edit#41-architectural-pattern)](#41-architectural-pattern)
   - [[Architecture Structure](https://github.com/sajidahmed5/Software-Project/wiki/Home/_edit#42-architecture-structure)](#42-architecture-structure)
   - [[Architectural Diagram](https://github.com/sajidahmed5/Software-Project/wiki/Home/_edit#43-architectural-diagram)](#43-architectural-diagram)
   - [[Implementation](https://github.com/sajidahmed5/Software-Project/wiki/Home/_edit#44-implementation)](#44-implementation)
5. [[Coding Standards and Guidelines](https://github.com/sajidahmed5/Software-Project/wiki/Home/_edit#5-coding-standards-and-guidelines)](#5-coding-standards-and-guidelines)
6. [[Source Code Documentation Tool](https://github.com/sajidahmed5/Software-Project/wiki/Home/_edit#6-source-code-documentation-tool)](#6-source-code-documentation-tool)
7. [[User Interface Design](https://github.com/sajidahmed5/Software-Project/wiki/Home/_edit#7-user-interface-design)](#7-user-interface-design)
8. [[Nielsen's Usability Heuristics](https://github.com/sajidahmed5/Software-Project/wiki/Home/_edit#8-nielsens-usability-heuristics)](#8-nielsens-usability-heuristics)
9. [[Unit Testing](https://github.com/sajidahmed5/Software-Project/wiki/Home/_edit#9-unit-testing)](#9-unit-testing)
10. [[Project Management Tools](https://github.com/sajidahmed5/Software-Project/wiki/Home/_edit#10-project-management-tools)](#10-project-management-tools)
11. [[Version Control – Git and GitHub](https://github.com/sajidahmed5/Software-Project/wiki/Home/_edit#11-version-control-git-and-github)](#11-version-control-git-and-github)
12. [[Individual Team Member Contributions](https://github.com/sajidahmed5/Software-Project/wiki/Home/_edit#12-individual-team-member-contributions)](#12-individual-team-member-contributions)
13. [[Conclusion](https://github.com/sajidahmed5/Software-Project/wiki/Home/_edit#13-conclusion)](#13-conclusion)

---

# 1. Introduction

JobBuddy is an AI-powered web application designed to simplify the job application process. It helps users create professional resumes, generate personalized cover letters, and discover suitable job opportunities through a single platform.

Creating a professional resume and writing a customized cover letter can be challenging and time-consuming, especially for students and fresh graduates. JobBuddy addresses these problems by using Artificial Intelligence to generate and improve professional documents based on users' personal information, education, skills, and experience.

The application also provides a job-finding feature that helps users explore opportunities based on their skills and preferences.

The main objective of JobBuddy is to make job preparation easier, faster, and more accessible.

## 1.1 Project Objectives

The primary objectives of JobBuddy are:

- To provide an AI-powered resume-building system.
- To generate personalized cover letters for different job positions.
- To help users discover relevant job opportunities.
- To allow users to manage their personal and professional information.
- To provide document editing, saving, and downloading facilities.
- To create a simple and user-friendly experience for students, graduates, and professionals.

---

# 2. Software Requirement Specification (SRS)

## 2.1 Purpose

The purpose of the Software Requirement Specification (SRS) is to describe the functional and nonfunctional requirements of JobBuddy.

This document provides a clear understanding of the system for developers, testers, instructors, and future users. It also serves as a reference throughout the software development lifecycle.

The system focuses on three major functionalities:

1. AI Resume Builder
2. AI Cover Letter Generator
3. Job Finder and Recommendation System

## 2.2 Project Scope

JobBuddy is designed to provide a complete platform for users who want to prepare professional job application documents and search for employment opportunities.

The system allows users to:

- Create and manage personal profiles.
- Generate professional resumes using AI.
- Select and customize resume templates.
- Generate personalized cover letters.
- Edit and improve generated content.
- Search for job opportunities.
- Filter jobs based on different criteria.
- Save or bookmark interesting job postings.
- Download resumes and cover letters in supported formats.

The initial version focuses on individual job seekers. Employer dashboards, direct job applications, and mobile applications are outside the current project scope and may be considered for future development.

## 2.3 Overall Description

### Product Perspective

JobBuddy is a standalone web-based application that integrates AI services and cloud database functionality.

The frontend is developed using HTML5, CSS3, and Vanilla JavaScript. Supabase provides authentication and database management, while the Groq API supports AI-powered content generation.

### Product Features

| Feature | Description |
|---|---|
| User Authentication | Registration, login, and account management |
| Profile Management | Manage personal information, education, skills, and experience |
| AI Resume Builder | Generate and customize professional resumes |
| AI Cover Letter Generator | Generate job-specific cover letters |
| Job Finder | Search and explore available job opportunities |
| Job Recommendations | Suggest relevant opportunities based on user information |
| Saved Jobs | Bookmark and manage interesting job postings |
| Document Management | Save, edit, and download generated documents |

## 2.4 User Classes and Characteristics

**1. Students and Fresh Graduates**

- May have limited professional experience.
- Need assistance creating their first professional resume.
- Want to discover entry-level job and internship opportunities.

**2. Job Seekers and Professionals**

- May already have an existing resume.
- Need customized resumes and cover letters.
- Want to explore opportunities that match their experience and skills.

**3. Administrator**

- Manages platform-related information.
- Has access to authorized management functions.
- Helps maintain the platform's overall operation.

## 2.5 Operating Environment

| Component | Requirement |
|---|---|
| Operating Systems | Windows, macOS, Linux, Android, iOS |
| Browsers | Chrome, Firefox, Edge, Safari |
| Frontend | HTML5, CSS3, JavaScript |
| Backend Services | Supabase |
| Database | Supabase PostgreSQL |
| AI Integration | Groq API |
| Internet | Stable internet connection |
| Devices | Desktop, laptop, tablet, and mobile |

## 2.6 Design and Implementation Constraints

- User information must be stored securely.
- AI API usage may be limited by service restrictions.
- Job listings depend on external job-search services.
- HTTPS must be used for secure communication.
- The application requires a modern browser with JavaScript support.
- External service failures may temporarily affect certain functionalities.

## 2.7 User Documentation

The system may provide the following documentation and assistance:

- Online user guide.
- Instructions inside forms.
- Help messages and tooltips.
- Frequently Asked Questions (FAQ).
- Guidance for resume and cover letter creation.

## 2.8 Functional Requirements

### FR-01: User Registration and Login

- The system shall allow users to create accounts.
- The system shall authenticate registered users.
- The system shall provide password recovery.
- The system shall protect user sessions.

### FR-02: User Profile Management

- Users shall be able to enter personal information.
- Users shall be able to update education, skills, and experience.
- The system shall store profile information securely.
- Users shall be able to manage their saved information.

### FR-03: AI Resume Builder

- The system shall generate resumes using AI.
- Users shall be able to select resume templates.
- Users shall be able to edit generated content.
- The system shall support document downloading in PDF or DOCX formats.

### FR-04: AI Cover Letter Generator

- The system shall generate personalized cover letters.
- Users shall be able to provide job titles and job descriptions.
- Users shall be able to edit generated letters.
- The system should provide grammar, tone, and content suggestions.

### FR-05: Job Finder and Recommendation System

- The system shall display available job opportunities.
- Users shall be able to search for jobs.
- Users shall be able to filter jobs by location, experience, and employment type.
- The system should recommend relevant jobs based on user information.
- Users shall be able to bookmark jobs.

### FR-06: Document Download and Sharing

- Users shall be able to download their resumes and cover letters.
- The system shall maintain document formatting during export.
- Document sharing may be provided as an optional feature.

## 2.9 Nonfunctional Requirements

| Category | Description |
|---|---|
| Performance | Resume and cover letter generation should take less than 5 seconds. Job results should load within 3 seconds. |
| Reliability | The application should operate consistently and minimize unexpected failures. |
| Security | User information should be protected through secure authentication and database policies. |
| Usability | The interface should be simple and understandable. |
| Scalability | The system should support future growth in users and features. |
| Availability | The system should remain accessible with minimal downtime. |
| Compatibility | The application should work across modern browsers and devices. |
| Maintainability | The code should be modular and easy to update. |

## 2.10 External Interface Requirements

### User Interface

- Clean and modern design.
- Responsive pages.
- Simple navigation.
- Clearly labeled buttons and forms.
- Consistent layout and visual elements.

### Hardware Interface

The application works on devices that support modern web browsers. A minimum of 2 GB RAM is recommended for smooth usage.

### Software Interface

- HTML5
- CSS3
- Vanilla JavaScript (ES6+)
- Supabase
- Groq API
- Supabase PostgreSQL

### Communication Interface

- HTTPS communication.
- JSON-based API requests.
- Secure communication with external services.

## 2.11 Requirement Elicitation

Requirement elicitation was performed to understand the needs and expectations of potential JobBuddy users.

### 2.11.1 Techniques Used

**Interviews**

Short discussions were conducted with students, fresh graduates, and job seekers to understand their difficulties in creating resumes and searching for jobs.

**Questionnaire / Survey**

A questionnaire was prepared to collect information about:

- Previous experience with resume writing.
- Common job-search difficulties.
- Expected AI-powered features.
- Preferred application design and functionality.

**Observation**

Existing resume-building websites and job portals were examined to understand common features and user interaction patterns.

### 2.11.2 MoSCoW Prioritization

| Priority | Requirements |
|---|---|
| Must Have | Registration, login, AI resume generation, AI cover letter generation, job recommendations, profile management, document download |
| Should Have | Multiple templates, job filters, bookmarking, resume editing |
| Could Have | Multi-language support, dark/light mode, social sharing, resume scoring |
| Won't Have for Now | Employer dashboard, direct job applications, mobile app, AI interview preparation |

### 2.11.3 Conducting the Elicitation

The process included:

1. Identifying the target users.
2. Explaining the main purpose of JobBuddy.
3. Collecting information through discussions and questionnaires.
4. Organizing the collected information.
5. Reviewing and validating the requirements.

### 2.11.4 Analysis of Results

The collected information highlighted several common user needs:

- Difficulty creating professionally formatted resumes.
- Need for quick and personalized cover letters.
- Time-consuming job-search processes.
- Preference for simple and understandable interfaces.

These findings helped establish the main features of JobBuddy.

### 2.11.5 Difficulties Faced

| Difficulty | Description |
|---|---|
| Limited User Availability | Some participants were unavailable for discussions. |
| Unclear Expectations | Some users found it difficult to explain their preferred features. |
| Diverse Preferences | Different users preferred different resume styles and functionalities. |
| Technology Understanding | Some participants had limited knowledge of AI-powered applications. |
| Incomplete Survey Responses | Some questionnaire responses were incomplete. |

## 2.12 Requirement Analysis and Negotiation

Requirement analysis was performed to organize, prioritize, and finalize the collected requirements based on user needs and project feasibility.

### SMART Objectives

| Element | Objective |
|---|---|
| Specific | Generate AI-powered resumes, cover letters, and job recommendations. |
| Measurable | Target resume and cover letter generation within 5 seconds and job results within 3 seconds. |
| Achievable | Use HTML, CSS, JavaScript, Supabase, and available AI services. |
| Relevant | Address common difficulties in resume preparation and job searching. |
| Time-bound | Complete the core functionalities within the project semester. |

### Final MoSCoW Consensus

The team agreed to prioritize the core functionalities first. Optional enhancements and advanced features were kept for future development.

### Requirement Classifications

**Functional Requirements:** Account management, profile editing, resume generation, cover letter generation, job searching, and document downloading.

**Nonfunctional Requirements:** Performance, security, usability, scalability, reliability, and availability.

**Technical Requirements:** Browser compatibility, frontend technologies, Supabase integration, and Groq API integration.

**Business Requirements:** Reduce job preparation time and improve access to professional job application tools.

**Stakeholder Requirements:** Users need a simple and efficient platform, instructors expect a functional software project, and developers require clear and manageable requirements.

---

# 3. Software Design Specification (SDS)

The Software Design Specification explains the structure and design of JobBuddy. It describes the system's interactions, processes, data flow, and internal organization.

## 3.1 UML Use Case Diagram

The UML Use Case Diagram represents the interactions between different actors and the functionalities available in JobBuddy.

**Main Actors:**

- Visitor
- Registered User
- Administrator
- AI Service
- Email Service
- Job Search Service

**Main Use Cases:**

- Register Account
- Log In
- Reset Password
- Manage Profile
- Generate Resume
- Edit Resume
- Select Resume Template
- Generate Cover Letter
- Improve Cover Letter
- Search Jobs
- View Job Recommendations
- Bookmark Jobs
- Download Documents
- Share Documents
- Log Out
- Manage Platform Data

**Figure: UML Use Case Diagram**

![UML Use Case Diagram](images/use-case-diagram.png)

## 3.2 State Diagram

The State Diagram illustrates how an object changes its state in response to different events.

The project uses state diagrams to represent important system processes and their possible transitions.

**Figure: State Diagram**

![State Diagram](images/state-diagram.png)

## 3.3 Data Flow Diagram

The Data Flow Diagram (DFD) represents how information moves between users, the JobBuddy application, and external services.

**Level 0 DFD:**

The main process is JobBuddy, which receives information from users and interacts with external services to generate documents and provide job-related information.

**Figure: Level 0 DFD Diagram**

![Level 0 DFD](images/dfd-level-0.png)

## 3.4 Use Case Narratives

The following use case narratives describe the main interactions between users and the JobBuddy system.

### UC-01: Register Account

| Field | Description |
|---|---|
| Actor | Visitor |
| Supporting Actor | Email Verification Service |
| Precondition | Visitor can access the platform and has an active email address. |
| Trigger | Visitor clicks Register. |

**Main Success Scenario**

1. The platform displays the registration form.
2. The visitor enters their name, email, and password.
3. The platform validates the information.
4. A new account is created.
5. A verification email is sent.
6. The visitor verifies the email and signs in.

**Alternative Flows**

- Invalid information displays an error.
- An existing email redirects the visitor to login.
- Failed verification email delivery allows another attempt.

**Postcondition:** The account becomes available after successful verification.

### UC-02: Log In

| Field | Description |
|---|---|
| Actor | Registered User |
| Supporting Actor | Authentication Service |
| Precondition | The user has an existing account. |
| Trigger | User selects Log In. |

**Main Success Scenario**

1. The login page appears.
2. The user enters their email and password.
3. The system validates the credentials.
4. Authentication is completed.
5. The user dashboard appears.

**Alternative Flows**

- Incorrect credentials display an error.
- Unverified accounts are prompted to verify their email.
- Forgotten passwords can be recovered.

**Postcondition:** The user is authenticated and can access available features.

### UC-03: Reset Password

| Field | Description |
|---|---|
| Actor | Registered User |
| Supporting Actor | Email Service |
| Precondition | User has access to their registered email. |
| Trigger | User selects Forgot Password. |

**Main Success Scenario**

1. The password recovery page appears.
2. The user submits their registered email.
3. A password reset link is sent.
4. The user opens the link.
5. A new password is entered.
6. The system saves the new password.

**Alternative Flows**

- Unknown email addresses display an appropriate message.
- Failed email delivery allows another attempt.
- Expired links require a new reset request.

**Postcondition:** The user can log in with the new password.

### UC-04: Manage User Profile

| Field | Description |
|---|---|
| Actor | Registered User |
| Precondition | User is logged in. |
| Trigger | User opens the profile page. |

**Main Success Scenario**

1. The platform displays existing profile information.
2. The user edits personal details.
3. Education, skills, and employment history are updated.
4. The user saves the changes.
5. The system validates and stores the information.
6. Updated details appear on the profile page.

**Alternative Flows**

- Missing required fields display validation messages.
- Invalid details are rejected.
- Database errors allow the user to retry.

**Postcondition:** Updated profile information is available for other features.

### UC-05: Generate Resume Using AI

| Field | Description |
|---|---|
| Actor | Registered User |
| Supporting Actor | AI Service |
| Precondition | User is logged in and has provided relevant information. |
| Trigger | User selects Generate Resume. |

**Main Success Scenario**

1. The resume builder page opens.
2. Profile information is loaded.
3. The user reviews and updates the information.
4. The user starts generation.
5. The application sends the information to the AI service.
6. The AI service generates a resume draft.
7. The draft is displayed for review.

**Alternative Flows**

- Missing profile details require additional input.
- AI service failures display an error.
- Users can manually correct incomplete generated content.

**Postcondition:** A resume draft is available for editing.

### UC-06: Edit Resume and Select Template

| Field | Description |
|---|---|
| Actor | Registered User |
| Precondition | A resume draft already exists. |
| Trigger | User opens the resume editor. |

**Main Success Scenario**

1. The saved resume is displayed.
2. The user edits the content.
3. A template is selected.
4. The application applies the selected layout.
5. The user reviews the preview.
6. The updated resume is saved.

**Alternative Flows**

- Invalid content requires correction.
- A failed template load keeps the existing design.
- Saving errors display a notification.

**Postcondition:** The updated resume is saved.

### UC-07: Generate Cover Letter Using AI

| Field | Description |
|---|---|
| Actor | Registered User |
| Supporting Actor | AI Service |
| Precondition | User has supplied relevant profile information. |
| Trigger | User selects Generate Cover Letter. |

**Main Success Scenario**

1. The cover letter page opens.
2. The user enters the job title and job details.
3. The application collects relevant profile information.
4. The user requests generation.
5. The information is sent to the AI service.
6. The AI generates a personalized letter.
7. The generated letter appears on screen.

**Alternative Flows**

- Missing job information requires additional input.
- AI service failures display an error.
- Users can modify job details and generate again.

**Postcondition:** A personalized cover letter draft is available.

### UC-08: Edit and Improve Cover Letter

| Field | Description |
|---|---|
| Actor | Registered User |
| Supporting Actor | AI Service |
| Precondition | A cover letter draft exists. |
| Trigger | User opens the cover letter editor. |

**Main Success Scenario**

1. The current letter is displayed.
2. The user edits the content.
3. The user requests grammar, tone, or structure improvements.
4. The application sends the text to the AI service.
5. Improvement suggestions are generated.
6. Suggestions are displayed.
7. The user reviews and saves the final version.

**Alternative Flows**

- Empty text requires user input.
- AI service failure displays an error.
- The original text remains unchanged if suggestions are rejected.

**Postcondition:** The revised cover letter is saved.

### UC-09: Search and Filter Jobs

| Field | Description |
|---|---|
| Actor | Registered User |
| Supporting Actor | Job Search API |
| Precondition | User is logged in and the job service is available. |
| Trigger | User opens Job Finder. |

**Main Success Scenario**

1. The job search page appears.
2. The user enters keywords.
3. Location, experience, and employment filters are selected.
4. The application sends the search request.
5. The job service returns matching vacancies.
6. Results are displayed.

**Alternative Flows**

- Missing search details may display general listings or request keywords.
- Service failures display an error.
- No matching results display an appropriate message.

**Postcondition:** The user can view matching job opportunities.

### UC-10: View Job Recommendations

| Field | Description |
|---|---|
| Actor | Registered User |
| Supporting Actor | Job Search API |
| Precondition | User has entered profile information or skills. |
| Trigger | User opens Recommended Jobs. |

**Main Success Scenario**

1. The recommendation page opens.
2. The system reviews user skills and preferences.
3. Relevant job listings are retrieved.
4. User information is compared with job requirements.
5. Suitable jobs are displayed.
6. The user reviews the recommendations.

**Alternative Flows**

- Incomplete profiles require updates.
- Unavailable job services display an error.
- No suitable vacancies encourage users to adjust their preferences.

**Postcondition:** Relevant job recommendations are displayed.

### UC-11: Bookmark or Remove Saved Job

| Field | Description |
|---|---|
| Actor | Registered User |
| Precondition | User is logged in and job listings are available. |
| Trigger | User clicks the bookmark control. |

**Main Success Scenario**

1. Job listings are displayed.
2. The user selects a job.
3. The system saves it to the user's account.
4. A confirmation message appears.
5. The user can later remove the saved job.

**Alternative Flows**

- Existing bookmarks can be removed.
- Database errors display an appropriate message.

**Postcondition:** The job is added to or removed from the saved list.

### UC-12: Download Resume or Cover Letter

| Field | Description |
|---|---|
| Actor | Registered User |
| Precondition | A saved document exists. |
| Trigger | User clicks Download. |

**Main Success Scenario**

1. The selected document opens.
2. The user chooses PDF or DOCX.
3. The system prepares the document.
4. A file is generated.
5. The file is downloaded.

**Alternative Flows**

- Missing documents require creation first.
- Unsupported formats require another selection.
- Export errors allow another attempt.

**Postcondition:** The document is downloaded successfully.

### UC-13: Share Resume or Cover Letter

| Field | Description |
|---|---|
| Actor | Registered User |
| Supporting Actor | Email or Sharing Service |
| Precondition | A saved document exists. |
| Trigger | User selects Share. |

**Main Success Scenario**

1. Available sharing methods are displayed.
2. The user selects a method.
3. Recipient information is provided.
4. The application prepares the document or link.
5. The document is shared.
6. A confirmation message appears.

**Alternative Flows**

- Incorrect recipient details require correction.
- Document preparation failures display an error.
- Failed sharing allows another attempt.

**Postcondition:** The document is shared if the feature is enabled.

### UC-14: Log Out

| Field | Description |
|---|---|
| Actor | Registered User |
| Precondition | User is authenticated. |
| Trigger | User clicks Log Out. |

**Main Success Scenario**

1. The user selects Log Out.
2. The current session is closed.
3. Authentication data is cleared.
4. The login page appears.

**Alternative Flow:** If logout fails, the user is notified and can retry.

**Postcondition:** The user is signed out.

### UC-15: Manage Platform Data

| Field | Description |
|---|---|
| Actor | Administrator |
| Precondition | Administrator has valid permissions. |
| Trigger | Administrator opens the management area. |

**Main Success Scenario**

1. The system checks administrator permissions.
2. Available management options are displayed.
3. The administrator selects a task.
4. Required information is updated.
5. The system validates and saves the changes.
6. A confirmation message appears.

**Alternative Flows**

- Unauthorized users are denied access.
- Invalid information requires correction.
- Database failures display an error.

**Postcondition:** Authorized platform information is updated.

---

# 4. System Architecture

## 4.1 Architectural Pattern

JobBuddy follows a **Modular Client-Side Architecture with a Service-Based Layered Structure**.

This architecture separates the application into different modules, with each module responsible for a specific functionality. It improves code organization, maintainability, and reusability.

The application uses:

- HTML5 for page structure.
- CSS3 for styling.
- Vanilla JavaScript (ES6+) for application logic.
- Supabase for authentication and database management.
- Groq API for AI-powered content generation.

Instead of keeping all functionality in one large JavaScript file, the application separates authentication, resume building, cover letter generation, and job searching into individual modules.

## 4.2 Architecture Structure

The architecture consists of four main layers.

### 1. Presentation Layer

This layer represents the user interface.

**Main Components:**

| File | Responsibility |
|---|---|
| `index.html` | Home page |
| `login.html` | Login and registration |
| `resume.html` | Resume builder interface |
| `cover.html` | Cover letter interface |
| `jobs.html` | Job search interface |
| `styles.css` | Application styling |

### 2. Application Logic Layer

This layer manages user interactions and application operations.

| Module | Responsibility |
|---|---|
| `auth.js` | Registration and login |
| `auth-guard.js` | Authentication checks |
| `resume-builder.js` | Resume creation, editing, and saving |
| `cover-letter.js` | Cover letter generation and editing |
| `jobs.js` | Job searching, filtering, and bookmarking |

### 3. Service Integration Layer

This layer connects the application with external services.

| Module | Responsibility |
|---|---|
| `supabase-client.js` | Supabase authentication and database operations |
| `groq-client.js` | Groq API communication and AI content generation |

### 4. Data Management Layer

Supabase PostgreSQL is used to store and manage application information.

The main database tables include:

| Table | Stored Information |
|---|---|
| `resumes` | Personal information, education, experience, skills, projects, and certifications |
| `cover_letters` | Generated and edited cover letters |
| `saved_jobs` | Bookmarked job postings and application-related statuses |

## 4.3 Architectural Diagram

The following diagram represents the communication between the main architectural layers.

**Figure: JobBuddy Architecture Flow Diagram**

![JobBuddy Architecture](images/architecture-diagram.png)

## 4.4 Rationale for Selecting This Architecture

The team selected this architecture for the following reasons:

**Modularity:** Each major functionality is maintained separately.

**Maintainability:** Individual modules can be updated without affecting the entire application.

**Reusability:** Shared service modules can be used by different features.

**Scalability:** New functionalities can be added in the future.

**Separation of Responsibilities:** User interface, application logic, external services, and database operations are organized into separate layers.

**Development Simplicity:** Vanilla JavaScript and Supabase reduce the need for a complex backend framework.

## 4.5 Implementation

The architecture is implemented using separate HTML, CSS, and JavaScript files.

The application works through the following process:

1. The presentation layer displays the available features.
2. Users authenticate before accessing protected pages.
3. Application modules manage user interactions.
4. AI-related requests are handled through `groq-client.js`.
5. Groq API generates resume summaries, optimizes content, and creates personalized cover letters.
6. Database operations are handled through `supabase-client.js`.
7. Supabase PostgreSQL stores resumes, cover letters, and saved jobs.
8. Row Level Security (RLS) policies help protect users' personal records.

Local storage is also used as a fallback for certain resume-related operations when a user is not signed in.

---

# 5. Coding Standards and Guidelines

Coding standards help developers write clean, readable, consistent, and maintainable code.

JobBuddy follows a modular coding approach using HTML5, CSS3, and Vanilla JavaScript (ES6+).

## 5.1 Meaningful Naming Conventions

- `camelCase` is used for variables and functions.
- `PascalCase` is used for class names.
- Descriptive names are preferred over unclear abbreviations.

## 5.2 Modular Code Structure

The application is divided into separate JavaScript files.

Examples:

```text
auth.js
auth-guard.js
resume-builder.js
cover-letter.js
jobs.js
supabase-client.js
groq-client.js
```

Each module handles a specific responsibility.

## 5.3 Consistent Code Formatting

- Maintain consistent indentation.
- Use proper spacing.
- Keep related statements together.
- Avoid unnecessary code.
- Follow consistent brace formatting.

## 5.4 Input Validation

User input should be validated before processing.

Required fields must not be empty, and unnecessary spaces should be removed using:

```javascript
input.trim();
```

## 5.5 Error Handling

The application uses `try...catch` blocks to handle errors during asynchronous operations, especially when communicating with Supabase and external APIs.

Example:

```javascript
try {
    // Perform an asynchronous operation
} catch (error) {
    console.error("An error occurred:", error);
}
```

## 5.6 Avoiding Hard-Coded Credentials

- Keep configuration values separate from application logic.
- Never expose private API credentials in publicly accessible frontend code.
- Avoid uploading private configuration files to GitHub.
- Use `.gitignore` to exclude sensitive files.

## 5.7 Proper Use of Comments

Comments should explain important or complex code sections to help team members understand the application's logic.

---

# 6. Source Code Documentation Tool

## 6.1 JSDoc

JSDoc is selected as the source code documentation tool for JobBuddy because the application is developed using JavaScript.

JSDoc generates HTML documentation from specially formatted comments written in JavaScript source files.

It can document:

- Functions
- Classes
- Parameters
- Return values
- Asynchronous methods
- Usage examples

## 6.2 Installation and Setup

**Step 1:** Install Node.js and npm.

**Step 2:** Open the terminal inside the project directory.

**Step 3:** Initialize the project.

```bash
npm init -y
```

**Step 4:** Install JSDoc.

```bash
npm install --save-dev jsdoc
```

**Step 5:** Add JSDoc comments to important JavaScript functions and classes.

**Step 6:** Create a configuration file named `jsdoc.json`.

**Step 7:** Generate documentation.

```bash
npx jsdoc -c jsdoc.json
```

**Step 8:** Open the generated documentation.

```text
docs/index.html
```

## 6.3 Documentation Format

JSDoc comments begin with `/**` and end with `*/`.

Example:

```javascript
/**
 * Generates a resume using user information.
 *
 * @param {Object} userData - User profile information.
 * @returns {Promise<Object>} Generated resume content.
 * @async
 */
```

### Common JSDoc Tags

| Tag | Purpose |
|---|---|
| `@class` | Describes a class |
| `@param` | Describes function parameters |
| `@returns` | Explains return values |
| `@async` | Indicates an asynchronous function |
| `@throws` | Describes possible errors |
| `@example` | Provides usage examples |

---

# 7. User Interface Design

JobBuddy uses a clean and modern interface to make the application easy to navigate.

The interface focuses on simplicity, consistency, and accessibility.

## 7.1 Login and Sign-Up Page

This page allows visitors to create an account or log in using their existing credentials.

![Login and Sign-Up Page](images/login-signup.png)

## 7.2 Home Page

The home page introduces JobBuddy and provides navigation to the main functionalities.

![Home Page](images/home-page.png)

## 7.3 Resume Builder Page

The resume builder allows users to enter their professional information and generate a resume using AI.

![Resume Builder Page](images/resume-builder.png)

## 7.4 Cover Letter Page

The cover letter page allows users to generate personalized cover letters based on job-related information.

![Cover Letter Page](images/cover-letter.png)

## 7.5 Job Finder Page

The Job Finder page allows users to explore available job opportunities and discover relevant vacancies.

![Job Finder Page](images/job-finder.png)

---

# 8. Nielsen's Usability Heuristics

Nielsen's usability heuristics are ten general principles used to evaluate user interface usability.

The following table explains how these principles are applied in JobBuddy.

| No. | Usability Heuristic | Application in JobBuddy |
|---|---|---|
| 1 | Visibility of System Status | Display loading indicators and success or error messages during login, generation, saving, and exporting. |
| 2 | Match Between System and Real World | Use familiar terms such as Resume, Cover Letter, Saved Jobs, and Application Status. |
| 3 | User Control and Freedom | Allow users to edit information, remove saved jobs, and navigate back. |
| 4 | Consistency and Standards | Maintain consistent buttons, colors, navigation, forms, and messages. |
| 5 | Error Prevention | Validate required fields, emails, passwords, and other inputs before submission. |
| 6 | Recognition Rather Than Recall | Provide labels, hints, examples, and visible options. |
| 7 | Flexibility and Efficiency of Use | Make repeated tasks easier through reusable profile information and resume editing. |
| 8 | Aesthetic and Minimalist Design | Maintain a clean layout with proper spacing and visual hierarchy. |
| 9 | Help Users Recognize, Diagnose, and Recover from Errors | Display understandable error messages for invalid login details and network failures. |
| 10 | Help and Documentation | Provide guidance for resume building, cover letter generation, and job searching. |

---

# 9. Unit Testing (Test Coverage and Quality)

Unit testing is performed to verify that individual application modules and functions work as expected.

The following test cases describe the planned and documented testing scenarios for JobBuddy.

| Test ID | Module / Function | Test Type | Input / Condition | Expected Result |
|---|---|---|---|---|
| UT-01 | Registration Validation | Normal | Valid name, email, password, and confirmation | Sign-up request is attempted. |
| UT-02 | Registration Validation | Boundary | Password length exactly 8 characters | Accepted by client-side minimum-length rule. |
| UT-03 | Registration Validation | Invalid | Password shorter than 8 characters | Validation message appears; no sign-up request. |
| UT-04 | Registration Validation | Invalid | Password and confirmation do not match | Validation message appears; no sign-up request. |
| UT-05 | Login Validation | Invalid | Email or password is blank | Validation message appears; no authentication request. |
| UT-06 | `SupabaseClient.signIn` | Exceptional | Supabase returns an authentication error | Method returns `success: false` and an error message. |
| UT-07 | GroqClient Generation | Exceptional | API returns non-2xx response or network failure | Error is caught and a useful message is displayed. |
| UT-08 | Resume Form Collection | Boundary | Optional education and experience lists are empty | Empty arrays are handled without crashing. |
| UT-09 | Saved Jobs | Normal | Authenticated user saves a job | Database operation succeeds and the job is displayed. |
| UT-10 | Saved Jobs | Unauthorized | User is not authenticated | Save operation is rejected with an authentication error. |

---

# 10. Project Management Tools

The development team used project management and communication tools to organize tasks and coordinate development activities.

## 10.1 Trello

Trello was used for task organization and project progress tracking.

It helped the team:

- Divide project activities into manageable tasks.
- Assign responsibilities to team members.
- Monitor ongoing tasks.
- Track completed and pending work.
- Coordinate the development process.

**Figure: Trello Project Management Evidence**

![Trello Evidence](images/trello-evidence.png)

## 10.2 Discord

Discord was used as a communication platform for team discussions and coordination.

It supported:

- Team communication.
- Sharing project updates.
- Discussing technical problems.
- Coordinating development activities.
- Sharing project-related information.

**Figure: Discord Communication Evidence**

![Discord Evidence](images/discord-evidence.png)

---

# 11. Version Control – Git and GitHub

Git was used for source code version control and project collaboration.

It helped the team maintain the source code, track changes, and organize development activities.

### Main Git Operations

| Command | Purpose |
|---|---|
| `git init` | Initialize a Git repository |
| `git clone` | Copy an existing repository |
| `git add .` | Stage modified files |
| `git commit -m "message"` | Save changes |
| `git push` | Upload local commits |
| `git pull` | Retrieve remote changes |
| `git status` | Check repository status |
| `git log` | View commit history |

### Git Evidence

Screenshots of the Git repository, commit history, and collaboration activities can be added below.

**Figure: Git Repository Evidence**

![Git Evidence](images/git-evidence.png)

---

# 12. Individual Team Member Contributions

The following table summarizes the responsibilities assigned to each group member.

| Name | Student ID | Contribution |
|---|---|---|
| Mostofa Ahmed Sajid | 2330066 | Frontend/UI development and application coding. |
| Kazi Ismat Nahar Epthi | 2330813 | Requirements analysis and Software Requirement Specification (SRS). |
| Mithila Akter | 2220690 | Software Design Specification (SDS), diagrams, and use case narratives. |
| Sayma Akter | 2320543 | Backend integration, testing, and documentation. |

---

# 13. Conclusion

JobBuddy is an AI-powered web application developed to simplify the process of preparing job application documents and finding suitable employment opportunities.

The project combines AI-powered resume generation, personalized cover letter creation, and job-finding functionalities into one platform.

By using HTML5, CSS3, Vanilla JavaScript, Supabase, and the Groq API, the team developed a modular application structure that supports maintainability and future improvements.

Throughout the project, the team applied software engineering concepts such as requirement elicitation, requirement analysis, UML modeling, architectural design, coding standards, source code documentation, usability principles, and unit testing.

Overall, JobBuddy demonstrates how AI and modern web technologies can help students, fresh graduates, and professionals prepare for employment opportunities more efficiently.

---

**Project:** JobBuddy – AI Resume and Cover Letter Builder with Job Finder

**Course:** CSE451 – Software Engineering

**Group:** 5

**Semester:** Autumn 2026

**Submission Date:** November 28, 2026