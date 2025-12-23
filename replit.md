# العلم نور - Educational Platform

## Overview
**العلم نور** is a comprehensive Arabic educational platform designed for **رائد محمد علي العمري**. It functions as a complete learning management system, adhering to the Saudi Ministry of Education curricula. The platform provides a hierarchical structure of educational content for elementary grades (1st-6th), focusing on Math and Arabic subjects. Its purpose is to offer an interactive and accessible learning environment with features like task management, interactive quizzes, and in-browser PDF viewing, aiming to enhance the educational experience for students.

## User Preferences
I prefer the agent to be concise and to the point. When suggesting changes or new features, please provide a high-level overview first before diving into details. I appreciate clear communication and a focus on delivering functional, well-tested code. I want iterative development and to be asked before major architectural changes are made.

## System Architecture

### UI/UX Decisions
The platform features a modern gradient design with a dark theme preference saved locally and synced to the backend. It boasts a fully Arabic, Right-to-Left (RTL) layout with responsive design across multiple breakpoints (1024px, 768px, 480px). Key UI elements include large semester selection cards, improved breadcrumb navigation, and an intuitive task board with a time picker. Password fields include visibility toggles, and a theme toggle allows users to switch between dark/light modes.

### Technical Implementations
The backend is built with Flask, utilizing SQLAlchemy for ORM with a PostgreSQL database. It exposes RESTful JSON endpoints. Frontend is static HTML with vanilla JavaScript, communicating via Fetch API. User authentication supports email/password, Google OAuth, and account linking, secured with Flask-Login and CSRF protection. Content is organized hierarchically: Semester → Grade → Subject → Unit → Lessons/Tests. Interactive quizzes provide instant feedback. An in-browser PDF viewer is integrated, and a personal task management system ("لوحة المهام") allows users to track tasks with various statuses.

### Feature Specifications
- **Authentication**: Email/password, Google OAuth, Google Account Linking, Password Reset, Guest Mode.
- **Content Structure**: 2 Semesters, 6 Elementary Grades, 2 Subjects (Math, Arabic) per grade per semester, 3 Units per Subject, 2 Lessons per Unit.
- **Lesson Content**: YouTube videos, content summaries, in-browser PDF textbooks (solved/unsolved versions).
- **Quizzes**: Lesson-level multiple-choice quizzes (5-8 questions per lesson) with instant grading and feedback. Grades 1-2 have 260 authentic Saudi curriculum questions.
- **Task Management**: Personal task board with title, description, due date, and statuses (pending, completed, expired).
- **Admin Panel**: Accessible at `/admin.html` for content management (videos, PDFs, summaries, quizzes) and user administration.

### System Design Choices
The system prioritizes a semester-first navigation flow. A PostgreSQL database stores all educational content, user data, and task information with a well-defined schema including `User`, `Task`, `Semester`, `Grade`, `Subject`, `Unit`, `Lesson`, `Video`, `ContentPage`, `Quiz`, `Question`, `QuestionOption`, and `Textbook` models. Role-based access control is implemented for the admin panel.

## External Dependencies
- **Flask**: Web framework for the backend.
- **Flask-SQLAlchemy**: ORM for database interactions.
- **Flask-CORS**: Handles Cross-Origin Resource Sharing.
- **Flask-Login**: Manages user sessions and authentication.
- **Werkzeug**: Used for password hashing.
- **Psycopg2-binary**: PostgreSQL database adapter.
- **PostgreSQL**: The primary database, hosted via Neon (Replit's database).
- **Google OAuth**: For Google account login and linking functionality.
- **Resend**: For sending verification emails for password reset.
- **YouTube**: Integration for embedding educational videos.