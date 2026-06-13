# Distance Learning Activity Manager (DLAM)

A full-stack web application for managing distance learning activities. Instructors can create and manage courses, post announcements, upload resources, create activities, and grade student submissions. Students can enroll in courses, submit work, track grades, and participate in discussions.

## Features

- **Authentication & Profiles**: Login/Register with session management, "remember me" cookie, role-based access (STUDENT / INSTRUCTOR), profile picture upload
- **Course Management**: Create, edit, delete courses; search by title; enroll/unenroll
- **Activity Management**: Create activities with title, description, due date, file attachment, and single-submission toggle
- **Submissions & Grading**: Text and/or file submission; due date enforcement; single-submission limit; instructor grading with feedback; gradebook matrix view
- **Resources**: Instructors upload files (PDF, DOC, etc.) for student download
- **Announcements**: Per-course announcements posted by instructors
- **Discussion**: Activity-level commenting for Q&A between students and instructors
- **Dashboard Widgets**: "Due Soon (Next 7 Days)" for students; "Pending Grading" for instructors
- **Student Progress**: Grade overview across all enrolled courses with status badges (Graded / Submitted / Missing / Pending)

## Technology Stack

| Layer        | Technology                              |
|--------------|-----------------------------------------|
| Backend      | Java 17, Spring Boot 3.1.5              |
| ORM          | Spring Data JPA / Hibernate             |
| Frontend     | Thymeleaf, HTML5, CSS3                  |
| Database     | MySQL 8+ (via `mysql-connector-java`)   |
| Build        | Apache Maven                            |
| Server       | Embedded Apache Tomcat (via Spring Boot)|

## Prerequisites

- JDK 17+
- Apache Maven 3.6+
- MySQL Server 8+

## Quick Start

1. **Create the database:**
   ```sql
   CREATE DATABASE IF NOT EXISTS dlam_db;
   ```

2. **Configure credentials** in `src/main/resources/application.properties`:
   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/dlam_db
   spring.datasource.username=root
   spring.datasource.password=your_password
   ```

3. **Build the project:**
   ```bash
   mvn clean package
   ```

4. **Run the application:**
   ```bash
   java -jar target/dlam.jar
   ```
   Or using the Maven plugin:
   ```bash
   mvn spring-boot:run
   ```

5. **Access the application:**
   Open [http://localhost:8080](http://localhost:8080)

> **Note:** Tables are created automatically by Hibernate (`ddl-auto=update`). A reference schema is available in `src/main/resources/schema.sql`.

## Project Structure

```
src/
├── main/
│   ├── java/com/dlam/
│   │   ├── DlamApplication.java        # Spring Boot entry point
│   │   ├── config/
│   │   │   └── WebConfig.java          # Static resource mapping (/uploads/**)
│   │   ├── controller/
│   │   │   ├── ActivityController.java     # Activity listing, creation, editing
│   │   │   ├── AnnouncementController.java # Announcement creation and deletion
│   │   │   ├── AuthController.java         # Login, register, logout, profile
│   │   │   ├── CommentController.java      # Activity comments
│   │   │   ├── CourseController.java       # Course CRUD, enrollment, dashboard
│   │   │   ├── GradebookController.java    # Instructor gradebook matrix view
│   │   │   ├── ProgressController.java     # Student grade overview
│   │   │   ├── ResourceController.java     # Resource upload, download, delete
│   │   │   └── SubmissionController.java   # Submission, grading, submission views
│   │   ├── dto/
│   │   │   └── StudentGradeDTO.java    # Grade overview data transfer object
│   │   ├── filter/
│   │   │   └── AuthFilter.java         # Authentication filter + remember-me cookie
│   │   ├── model/
│   │   │   ├── Activity.java           # JPA entity: activities table
│   │   │   ├── ActivityComment.java    # JPA entity: activity_comments table
│   │   │   ├── Announcement.java       # JPA entity: announcements table
│   │   │   ├── Course.java             # JPA entity: courses table
│   │   │   ├── Enrollment.java         # JPA entity: enrollments table
│   │   │   ├── Resource.java           # JPA entity: resources table
│   │   │   ├── Submission.java         # JPA entity: submissions table
│   │   │   └── User.java               # JPA entity: users table
│   │   └── repository/
│   │       ├── ActivityCommentRepository.java
│   │       ├── ActivityRepository.java
│   │       ├── AnnouncementRepository.java
│   │       ├── CourseRepository.java
│   │       ├── EnrollmentRepository.java
│   │       ├── ResourceRepository.java
│   │       ├── SubmissionRepository.java
│   │       └── UserRepository.java
│   └── resources/
│       ├── application.properties      # Datasource & JPA configuration
│       ├── schema.sql                  # Reference SQL schema
│       ├── static/css/
│       │   └── style.css               # Application stylesheet
│       └── templates/                  # Thymeleaf templates
│           ├── add-resource.html
│           ├── course-details.html
│           ├── create-activity.html
│           ├── create-announcement.html
│           ├── create-course.html
│           ├── dashboard.html
│           ├── edit-activity.html
│           ├── edit-course.html
│           ├── fragments.html
│           ├── gradebook.html
│           ├── login.html
│           ├── my-grades.html
│           ├── profile.html
│           ├── register.html
│           ├── submit-activity.html
│           ├── view-my-submissions.html
│           └── view-submissions.html
uploads/                               # File uploads (resources, submissions, avatars)
```

## API Routes

### Authentication
| Method | Path              | Role      | Description              |
|--------|-------------------|-----------|--------------------------|
| GET    | `/login`          | Public    | Login page               |
| POST   | `/login`          | Public    | Authenticate user        |
| GET    | `/register`       | Public    | Registration page        |
| POST   | `/register`       | Public    | Create new account       |
| GET    | `/logout`         | Public    | Logout                   |
| GET    | `/profile`        | Any       | Profile page             |
| POST   | `/profile`        | Any       | Update profile/picture   |

### Courses
| Method | Path               | Role       | Description               |
|--------|--------------------|------------|---------------------------|
| GET    | `/courses`         | Any        | Dashboard / course list   |
| POST   | `/enroll`          | STUDENT    | Enroll in a course        |
| POST   | `/unenroll`        | STUDENT    | Unenroll from a course    |
| GET    | `/create-course`   | INSTRUCTOR | Create course form        |
| POST   | `/create-course`   | INSTRUCTOR | Create a course           |
| GET    | `/edit-course`     | INSTRUCTOR | Edit course form          |
| POST   | `/edit-course`     | INSTRUCTOR | Update a course           |
| POST   | `/delete-course`   | INSTRUCTOR | Delete course (cascading) |

### Activities
| Method | Path               | Role       | Description               |
|--------|--------------------|------------|---------------------------|
| GET    | `/activities`      | Any        | Course details (activities, resources, announcements) |
| GET    | `/create-activity` | INSTRUCTOR | Create activity form      |
| POST   | `/create-activity` | INSTRUCTOR | Create an activity        |
| GET    | `/edit-activity`   | INSTRUCTOR | Edit activity form        |
| POST   | `/edit-activity`   | INSTRUCTOR | Update an activity        |

### Submissions & Grading
| Method | Path                 | Role       | Description                         |
|--------|----------------------|------------|-------------------------------------|
| GET    | `/submit-activity`   | STUDENT    | Activity submission form            |
| POST   | `/submit-activity`   | STUDENT    | Submit activity work                |
| GET    | `/view-my-submissions` | STUDENT  | View own submissions for an activity|
| GET    | `/view-submissions`  | INSTRUCTOR | View student submissions for grading|
| POST   | `/grade-submission`  | INSTRUCTOR | Grade a submission                  |
| GET    | `/gradebook`         | INSTRUCTOR | Gradebook matrix view               |
| GET    | `/my-grades`         | STUDENT    | Grade overview across all courses   |

### Resources
| Method | Path                      | Role       | Description              |
|--------|---------------------------|------------|--------------------------|
| GET    | `/add-resource`           | INSTRUCTOR | Upload resource form     |
| POST   | `/add-resource`           | INSTRUCTOR | Upload a resource file   |
| GET    | `/resources/download/{id}`| Any        | Download a resource      |
| POST   | `/resources/delete`       | INSTRUCTOR | Delete a resource        |

### Announcements
| Method | Path                    | Role       | Description              |
|--------|-------------------------|------------|--------------------------|
| GET    | `/create-announcement`  | INSTRUCTOR | Create announcement form |
| POST   | `/create-announcement`  | INSTRUCTOR | Post an announcement     |
| POST   | `/delete-announcement`  | INSTRUCTOR | Delete an announcement   |

### Comments
| Method | Path           | Role | Description                |
|--------|----------------|------|----------------------------|
| POST   | `/add-comment` | Any  | Add comment to an activity |

## Database Schema (8 tables)

- **`users`** — id, username (unique), password, full_name, role (STUDENT/INSTRUCTOR), profile_picture, created_at
- **`courses`** — id, title, description, instructor_id (FK → users), created_at
- **`enrollments`** — id, student_id (FK → users), course_id (FK → courses), enrollment_date
- **`activities`** — id, course_id (FK → courses), title, description, due_date, file_path, original_filename, single_submission, created_at
- **`submissions`** — id, activity_id (FK → activities), student_id (FK → users), submission_date, content, grade, feedback, file_path, original_filename
- **`activity_comments`** — id, activity_id (FK → activities), user_id (FK → users), content, posted_at
- **`resources`** — id, course_id (FK → courses), title, description, file_path, file_name, upload_date
- **`announcements`** — id, course_id (FK → courses), title, content, posted_date

## Known Limitations

- Passwords are stored in plaintext (hashing not yet implemented)
- No CSRF protection
- No automated tests (`src/test/` exists but is empty)
- Hibernate `ddl-auto=update` is enabled — schema changes are applied automatically at runtime
- Database credentials are hardcoded in `application.properties`
