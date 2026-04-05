# **Project Progress Overview**

At this stage, the Student Course Planner application is nearly complete, with both the frontend and backend fully implemented and successfully integrated. The system now functions as a complete full-stack application, with only minor issues and refinements remaining.

This phase focused on finalizing core features, connecting all components, and ensuring smooth interaction between the user interface and the database.

# **Backend Development (Completed)**

The backend is built using Node.js and follows a structured approach using:

controllers for handling logic
routes for API endpoints
server.js for application setup
supabaseClient.js for database connection

Key backend features now working:

API endpoints for course retrieval and search
Adding courses to a student schedule
Updating course status and tracking progress
Teacher-based functionality (roster filtering and GPA calculation)
Connection to Supabase PostgreSQL database

The backend is now fully functional and supports all required operations for the application.

# **Database Implementation (Supabase)**

The database has been fully implemented using Supabase (PostgreSQL), based on the design from Milestone 2.

Files such as:

schema.sql
testdata.sql

were used to define and populate the database.

The database supports:

Students, courses, terms, and majors
Course enrollment tracking
Teacher-course relationships
GPA calculations and academic progress tracking

All tables are connected using proper relationships (foreign keys), ensuring data consistency and realistic data modeling.

# **Frontend Development (Completed)**

The frontend is now fully developed and includes multiple pages:

home.html – main dashboard
course_search.html – search and browse courses
schedule.html – manage course schedule
progress.html – track degree progress
login.html / signup.html – authentication
admin.html – admin functionality
teacher.html – teacher-specific features

The frontend communicates with the backend through api.js, which handles all API calls.

Key frontend features:

Dynamic course search and filtering
Schedule management (add/remove courses)
Degree progress tracking (core vs elective separation)
Teacher gradebook interface
Basic authentication flow

# **Full Stack Integration**

One of the biggest achievements in this phase was successfully connecting:

Frontend (HTML/CSS/JS)
Backend (Node.js API)
Database (Supabase)

Data now flows properly across all layers:

User interacts with frontend
API request is sent via api.js
Backend processes request through controllers
Supabase database is queried
Results are returned and displayed on the UI

This confirms that the application is functioning as a complete system.

# **Key Features Implemented**

Some of the main completed features include:

Course search and filtering
Adding/removing courses from a schedule
Tracking academic progress
Core vs elective course separation
Teacher roster viewing and GPA calculation
Admin interface for managing data

These features align with the original project goals and user stories defined earlier in the project.

# **Minor Issues / Improvements**

Although the system is mostly complete, a few small areas can still be improved:

Additional error handling on API calls
UI polish and responsiveness
Input validation improvements
Cleanup of unused or placeholder code
Better authentication/security (if extended further)

# **Overall Status**

At this point:

* Backend is complete
* Database is implemented and connected
* Frontend is fully functional
* Full-stack integration is working

The application is now in a near-final state, ready for demonstration and final submission.

# **Next Steps**

Final testing across all features
Fix minor bugs and edge cases
Improve UI/UX where needed
Prepare presentation/demo

# **Reflection**

This phase demonstrated how all components of a full-stack application come together. Moving from separate frontend, backend, and database designs into a fully integrated system helped reinforce concepts such as API communication, database relationships, and application structure.

Using Supabase simplified database management while still allowing full control over queries and schema design. Overall, the project now successfully meets its original goal of helping students plan and track their courses effectively.