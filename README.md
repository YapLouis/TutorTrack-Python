A comprehensive, file-based management system developed in Python to streamline the operations of a tuition center. This system utilizes a Multi-User Role Architecture, providing tailored interfaces and functionalities for Administrators, Receptionists, Tutors, and Students.

Key Features:
🔐 Multi-Level Authentication: Secure login system with a 3-attempt lockout mechanism for different user roles.

🛠️ Administrative Tools: Full CRUD operations for managing tutors and receptionists, along with financial oversight via income reports.

📅 Receptionist Dashboard: Facilitates student registration, subject enrollment updates, and payment processing with automated record-keeping.

📖 Tutor Portal: Enables tutors to manage class information (subjects, schedules, charges) and view real-time student enrollment lists.

🎓 Student Interface: Allows students to view their personalized class schedules, request subject changes, and track their payment history.

💾 Persistent Data Storage: Uses a flat-file database system (.txt) for lightweight and efficient data management without the need for external SQL servers.

Tech Stack:
Language: Python 3.x

Data Storage: File I/O (Text-based databases)

Modules: os
