# Smart Recruitment Management System

A full-stack web application that streamlines the recruitment process by enabling candidates to apply for jobs online and recruiters to manage applications efficiently.

## Project Overview

This system automates the hiring workflow with role-based authentication and database integration.
It includes:
- Candidate Module
- Recruiter Module
- Admin Module
- Secure Authentication
- CRUD Operations
- Session Management

## Technology Stack

Frontend:
- HTML5
- CSS3
- JavaScript

Backend:
- Java (Servlet & JSP)

Database:
- MySQL

Server:
- Apache Tomcat 9


## Key Features

### Candidate Module
- User Registration & Login
- Profile Creation
- Browse Jobs
- Apply for Jobs
- Track Application Status

### Recruiter Module
- Recruiter Registration/Login
- Post New Jobs
- Edit/Delete Job Postings
- View Applicants
- Shortlist/Reject Candidates

### Admin Module
- Manage Users
- Manage Job Listings
- Monitor Applications
- 

##  Database Schema

### users
(id, name, email, password, role)

### jobs
(job_id, title, company, location, salary, description)

### applications
(app_id, user_id, job_id, status, applied_date)

### recruiters
(id, name, company, email, password)


##  Advanced Features

- Password Hashing
- Input Validation
- Role-Based Access Control
- Pagination
- Search & Filter Jobs
- Session Management
- Responsive UI


## Setup Instructions

1. Install MySQL.
2. Create database:
sql
CREATE DATABASE recruitment_db;
3. Import `database.sql`.
4. Place project folder inside:
Tomcat9/webapps/
5. Start Tomcat server.
6. Open:
http://localhost:8080/Smart-Recruitment-Management-System


