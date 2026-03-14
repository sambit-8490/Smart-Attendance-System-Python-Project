# Smart Attendance System (Flask + QR Code + Docker)

## Overview

The Smart Attendance System is a web application built with Flask that allows faculty to generate QR codes for class sessions and students to scan those QR codes to mark their attendance. The system stores attendance data using SQLite and provides dashboards for both faculty and students.

## Features

* User authentication (Student / Faculty)
* Faculty dashboard to generate QR codes for attendance
* Student dashboard to scan QR codes and mark attendance
* Automatic attendance percentage calculation
* Attendance records view for faculty
* SQLite database for storing users, sessions, and attendance
* Docker support for containerized deployment

## Tech Stack

* Python
* Flask
* SQLite
* HTML / CSS / JavaScript
* QR Code generation library
* Docker

## Project Structure

```
smart_attendance_system/
│
├── app.py
├── Dockerfile
├── requirements.txt
│
├── database/
│   └── attendance.db
│
├── static/
│   └── qr.png
│
├── templates/
│   ├── login.html
│   ├── register.html
│   ├── student_dashboard.html
│   ├── faculty_dashboard.html
│   ├── scan_qr.html
│   ├── attendance_success.html
│   ├── attendance_exists.html
│   ├── attendance_percentage.html
│   └── view_attendance.html
│
└── utils/
    └── qr_generator.py
```

## Installation (Local Setup)

### 1. Clone the repository

```
git clone <repository-url>
cd smart_attendance_system
```

### 2. Create virtual environment

```
python -m venv venv
```

### 3. Activate environment

Linux / Mac:

```
source venv/bin/activate
```

Windows:

```
venv\\Scripts\\activate
```

### 4. Install dependencies

```
pip install -r requirements.txt
```

### 5. Run the application

```
python app.py
```

Open browser:

```
http://localhost:5000
```

## Docker Setup

### Build Docker image

```
docker build -t smart-attendance .
```

### Run container

```
docker run -p 5000:5000 smart-attendance
```

Open browser:

```
http://localhost:5000
```

## How the System Works

### Faculty Flow

1. Login as faculty
2. Open faculty dashboard
3. Click **Generate QR**
4. A session is created in the database
5. A QR code containing the session ID is generated

### Student Flow

1. Login as student
2. Open scan QR page
3. Scan or paste QR data
4. Attendance is recorded in the database

## QR Code Data Format

Example QR content:

```
{"session_id": 1}
```

## Database Tables

### users

| id | name | email | password | role |

### sessions

| id | faculty_id | subject | session_date | created_at |

### attendance

| id | student_id | session_id | status |

## Future Improvements

* Real-time QR scanning using camera
* Secure password hashing
* QR code expiration
* Attendance analytics dashboard
* Deployment using Gunicorn and Nginx

## License

This project is for educational purposes.
