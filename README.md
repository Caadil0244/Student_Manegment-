# Student Management System

This is a comprehensive Student Management System built with Python 3.x, Flask, SQLite, and Bootstrap 5.

## Features:

### 1. Roles & Permissions
- **Admin**: Full access to all modules and data, including user management and activity logs.
- **User**: Limited access, primarily to their own created student and payment data.

### 2. Modules
- **Authentication**: Secure login/logout with role-based access and password hashing.
- **User Management (Admin only)**: Add, edit, delete, and list users with different roles (Admin/User) and active/inactive statuses.
- **Student Management**: Add, edit, delete (Admin only), and list students. Includes search, filter, pagination, and student profile pages. Auto-generated Student IDs.
- **Payments Module**: Add, edit, delete (Admin only), and list payments. Includes receipt generation, download, print, and admin reports. Auto-generated Payment IDs.
- **Appointments Module**: Add, edit, delete (Admin only), and list appointments. Auto-generated Appointment IDs.
- **Receipts Module**: Auto-generate, download, and print receipts for payments.
- **Dashboard**: Role-based dashboards with KPIs, recent activities, and quick links.
- **Activity Log (Admin only)**: Tracks all significant actions within the system.

### 3. Database Tables
- `users`
- `students`
- `payments`
- `appointments`
- `receipts`
- `activity_log`

### 4. Business Rules
- Auto-generated unique IDs for students, payments, appointments, and receipts.
- User edit rights are restricted to their own entries.
- Delete rights are Admin-only.
- Receipts are downloadable and printable.
- Timezone: Africa/Mogadishu (UTC+3)

## Setup Instructions

1.  **Clone the repository:**
    ```bash
    git clone <repository_url>
    cd student-management-system
    ```

2.  **Create and activate a virtual environment (recommended):
    ```bash
    python -m venv venv
    # On Windows
    .\venv\Scripts\activate
    # On macOS/Linux
    source venv/bin/activate
    ```

3.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Run the application:**
    ```bash
    flask run
    ```

## Technologies Used
- Python 3.x
- Flask
- SQLite
- Bootstrap 5 (for UI)

## Optional Features (Future Enhancements)
- Export Students/Payments to CSV/Excel
- Attendance tracking
- SMS/Email notifications
- Online Payment integration
