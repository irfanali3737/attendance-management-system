# Attendance Management System

## Overview

The Attendance Management System is a web-based application developed using Django that simplifies attendance tracking and academic management for educational institutions. The system provides separate portals for administrators, teachers, and students, ensuring efficient management of courses, attendance records, timetables, and academic sessions.

## Key Features

### Administrator Portal

* Manage departments, semesters, and academic sessions
* Register and manage teachers and students
* Create and manage courses
* Assign courses to teachers
* Manage class timetables
* Monitor attendance records
* Generate attendance reports

### Teacher Portal

* Secure authentication and authorization
* View assigned courses
* Take and manage student attendance
* Access attendance history
* View teaching schedules and timetables

### Student Portal

* Secure login system
* View attendance records and percentages
* Access enrolled courses
* Receive low-attendance notifications
* Monitor academic attendance status

### Attendance Management

* AJAX-powered attendance marking
* Dynamic student loading
* Daily attendance tracking
* Attendance percentage calculation
* Low-attendance monitoring
* Organized attendance records

### Reporting & Analytics

* PDF attendance reports using ReportLab
* Attendance summaries
* Student attendance statistics
* Printable attendance sheets

## Technology Stack

| Technology   | Purpose                   |
| ------------ | ------------------------- |
| Python       | Backend Programming       |
| Django       | Web Framework             |
| HTML5        | Frontend Structure        |
| CSS3         | Styling                   |
| JavaScript   | Client-side Functionality |
| Bootstrap    | Responsive UI             |
| AJAX         | Dynamic Data Loading      |
| SQLite/MySQL | Database                  |
| ReportLab    | PDF Generation            |

## Database Models

* Profile
* Teacher
* Student
* Department
* Semester
* Session
* Course
* SessionCurrentSemesterCourses
* CourseAssignment
* Timetable
* Attendance

## Installation

### Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/attendance-management-system.git
cd attendance-management-system
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Apply Migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

### Create Superuser

```bash
python manage.py createsuperuser
```

### Run the Development Server

```bash
python manage.py runserver
```

Visit:

```text
http://127.0.0.1:8000/
```

## Project Structure

```text
AttendanceManagementSystem/
│
├── Admin/
├── Teacher/
├── Student/
├── templates/
├── static/
├── media/
├── manage.py
├── requirements.txt
└── README.md
```

## Screenshots

Add screenshots of the following pages:

* Admin Dashboard
* Teacher Dashboard
* Student Dashboard
* Attendance Management Page
* Attendance Reports

Example:

```markdown
![Admin Dashboard](screenshots/admin-dashboard.png)
```

## Future Enhancements

* Email notifications for attendance shortages
* Attendance analytics dashboard
* QR Code based attendance
* Face Recognition attendance system
* Mobile application integration
* Advanced reporting and visualization

## Learning Outcomes

This project demonstrates:

* Django Web Development
* Database Design and Relationships
* Role-Based Access Control (RBAC)
* AJAX Integration
* PDF Report Generation
* Authentication and Authorization
* CRUD Operations
* Academic Management System Design

## Author

**Irfan Ali**

Aspiring Software Engineer | Django Developer | AI & Data Science Enthusiast

## License

This project is developed for educational and learning purposes.
