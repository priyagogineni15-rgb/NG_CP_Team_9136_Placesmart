# PlaceSmart: AI-Powered Campus Placement Portal

PlaceSmart is a web application that brings colleges, students and recruiters onto one
verified platform. Colleges apply and are approved by the super admin, students sign up only
if their roll number and name exist in their college's list, and resumes are read
automatically to show the jobs that fit.

## Features
- **Verified onboarding:** a college applies, the super admin accepts it, and a temporary
  password is emailed to the college admin. Only one admin per college.
- **Student verification:** sign-up checks roll number and name against the college's list;
  one account per roll number.
- **Student list upload:** colleges add students from CSV or Excel files (Roll No + Name),
  or one by one, and can enable, disable or delete them.
- **Resume skill extraction:** skills are extracted from PDF, DOCX or TXT resumes.
- **Job matching:** each job shows a match score and the skills a student is missing.
- **Eligibility rules:** minimum CGPA, maximum backlogs and branch limits are enforced.
  A placed student can apply only to jobs with a higher package.
- **Job posting:** recruiters and college admins can post jobs, or upload a job description
  file to fill in the description and skills.
- **Recruiter verification** by each college.
- **Accounts:** forgot/change password with strong password rules.

## Roles
| Role | What they can do |
|---|---|
| Super admin | Accept or reject colleges, add or remove colleges and students, manage recruiters and jobs |
| College admin | Upload the student list, manage students, verify recruiters, post jobs, view placed students |
| Student | Sign up, upload resume, see matched jobs, apply, track status |
| Recruiter | Request college verification, post jobs, view ranked applicants |

## Tech stack
Java 17, Spring Boot, Spring MVC, Spring Security, Spring Data JPA / Hibernate,
Thymeleaf, Bootstrap 5, MySQL, Apache PDFBox, Apache POI, Lombok, JavaMail, Maven.

## Getting started
1. Install Java 17+ and MySQL, then create a database named `placesmart`.
2. Set your database credentials in `src/main/resources/application.properties`.
3. (Optional) Configure `spring.mail.*` so account and reset emails are sent.
4. Run `mvn spring-boot:run` and open http://localhost:8080.
5. Sign in as the super admin and change the default password right away.

## Team
NG_CP_Team_9136: G.Krishnapriya, J.Bhavani, J.Lavanya
Geethanjali College of Engineering and Technology
