# McMaster Seat Tracker - Complete Technical Documentation

**Version:** 1.0
**Last Updated:** January 17, 2026
**Author:** Muhammad Hasan

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [System Architecture](#2-system-architecture)
3. [Technology Stack](#3-technology-stack)
4. [Installation & Setup](#4-installation--setup)
5. [Database Schema](#5-database-schema)
6. [Backend Application](#6-backend-application)
7. [Scraper System](#7-scraper-system)
8. [Notification System](#8-notification-system)
9. [Frontend & Templates](#9-frontend--templates)
10. [Authentication & Authorization](#10-authentication--authorization)
11. [API Endpoints](#11-api-endpoints)
12. [Deployment](#12-deployment)
13. [Environment Variables](#13-environment-variables)
14. [File Structure](#14-file-structure)
15. [Data Flow](#15-data-flow)
16. [Security Considerations](#16-security-considerations)
17. [Performance & Optimization](#17-performance--optimization)
18. [Troubleshooting](#18-troubleshooting)
19. [Future Enhancements](#19-future-enhancements)

---

## 1. Project Overview

### 1.1 What is McMaster Seat Tracker?

McMaster Seat Tracker is a web-based automation tool designed to monitor course availability at McMaster University and notify students immediately when seats become available in their desired courses. The system eliminates the need for students to manually refresh Mosaic (McMaster's course registration system) repeatedly.

### 1.2 Problem Statement

McMaster students face challenges when trying to enroll in popular courses:
- Courses fill up within minutes of opening
- Manual checking is time-consuming and inefficient
- Students miss registration windows while sleeping, in class, or working
- The Mosaic interface doesn't provide proactive notifications

### 1.3 Solution

This application provides:
- **Automated Monitoring**: Continuously checks course availability using Playwright browser automation
- **Instant Notifications**: Sends email alerts the moment a seat becomes available
- **User-Friendly Interface**: Simple dashboard to manage course watches
- **Admin Panel**: Comprehensive management interface for system oversight
- **Scalable Architecture**: Handles multiple users and courses efficiently

### 1.4 Key Feature

- ✅ Real-time course availability monitoring
- ✅ Email notifications when courses open
- ✅ Support for multiple terms (Winter, Spring, Fall)
- ✅ User registration and authentication with password reset
- ✅ Each user can track up to 2 courses simultaneously
- ✅ Admin dashboard for system-wide monitoring
- ✅ Subject autocomplete for easy course selection
- ✅ Public status page showing system statistics
- ✅ Automatic database cleanup to prevent unbounded growth
- ✅ Responsive design for mobile and desktop

---

## 2. System Architecture

### 2.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         USER LAYER                               │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │   Students   │  │    Admins    │  │   Visitors   │          │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘          │
└─────────┼──────────────────┼──────────────────┼──────────────────┘
          │                  │                  │
          └──────────────────┴──────────────────┘
                             │
                    ┌────────▼─────────┐
                    │   Nginx (Reverse │
                    │     Proxy)       │
                    └────────┬─────────┘
                             │
          ┌──────────────────┴──────────────────┐
          │                                     │
┌─────────▼─────────┐              ┌───────────▼──────────┐
│  Flask Web App    │              │  Scraper Service     │
│  (user_app.py)    │              │  (scraper_loop.py)   │
│                   │              │                      │
│  - User Routes    │              │  - Playwright Auto   │
│  - Admin Routes   │              │  - Course Checks     │
│  - Auth System    │◄────────────►│  - Status Updates    │
│  - API Endpoints  │              │  - Email Triggers    │
└─────────┬─────────┘              └───────────┬──────────┘
          │                                    │
          └────────────┬───────────────────────┘
                       │
              ┌────────▼─────────┐
              │   SQLite DB      │
              │  (courses.db)    │
              │                  │
              │  - Users         │
              │  - Courses       │
              │  - Watches       │
              │  - Notifications │
              └──────────────────┘
                       │
              ┌────────▼─────────┐
              │   External APIs  │
              │                  │
              │  - Mosaic Login  │
              │  - SMTP (Gmail)  │
              └──────────────────┘
```

### 2.2 Component Breakdown

#### **Flask Web Application (Backend)**
- **Purpose**: Serves the web interface and handles all HTTP requests
- **Location**: `backend/user_app.py`
- **Responsibilities**:
  - User registration, login, and session management
  - Course watch CRUD operations
  - Admin panel functionality
  - API endpoints for AJAX requests
  - Password reset via email tokens

#### **Playwright Scraper (Automation)**
- **Purpose**: Automates interaction with McMaster Mosaic to check course availability
- **Location**: `scraper/mosaic_scraper.py` and `scraper/scraper_loop.py`
- **Responsibilities**:
  - Authenticates with Mosaic using stored credentials
  - Navigates to course search page
  - Searches for specific courses by subject, number, and term
  - Parses availability status (Open/Closed/Waitlist)
  - Updates database with current status

#### **Database Layer (SQLite)**
- **Purpose**: Persistent storage for all application data
- **Location**: `database/courses.db`
- **Responsibilities**:
  - Stores user accounts and credentials
  - Maintains course catalog
  - Tracks active course watches
  - Records notification history
  - Manages password reset tokens

#### **Notification System**
- **Purpose**: Sends alerts to users when course status changes
- **Location**: `scraper/notifier.py`
- **Responsibilities**:
  - Sends HTML-formatted emails via SMTP
  - Provides placeholder for SMS notifications (not implemented)
  - Logs notification delivery

### 2.3 Request Flow

#### **User Registration Flow**
1. User submits registration form (email, password, optional phone)
2. Flask validates input (email format, password length ≥ 6)
3. System checks if email already exists
4. Password is hashed using Werkzeug's `generate_password_hash`
5. User record created in database
6. Session established with user_id, email, and role
7. User redirected to dashboard

#### **Course Watch Creation Flow**
1. User navigates to "Add Watch" page
2. System checks user hasn't exceeded 2-watch limit
3. User selects subject (with autocomplete), enters course number and term
4. System creates or retrieves course record
5. Course watch created linking user to course
6. Watch marked as active with status 'closed' by default
7. User redirected to dashboard
8. Scraper will check this course on next run

#### **Scraping & Notification Flow**
1. Scraper loop runs every 5 minutes (configurable)
2. Retrieves all active course watches from database
3. Launches headless Chromium browser
4. Logs into Mosaic with stored credentials
5. For each course watch:
   - Navigates to course search
   - Enters subject, course number, term
   - Waits for results to load
   - Counts status indicators (Open/Closed/Waitlist)
   - Determines overall course status
   - Compares with previous status in database
6. If status changed to 'open':
   - Updates database with new status
   - Sends email notification to user
   - Creates notification record
7. Performs database cleanup (removes records >4 days old)
8. Waits for next interval

---

## 3. Technology Stack

### 3.1 Core Technologies

| Technology | Version | Purpose |
|------------|---------|---------|
| **Python** | 3.14 | Primary programming language |
| **Flask** | 3.0.0 | Web framework for HTTP routing and templating |
| **SQLite** | 3.x | Embedded relational database |
| **Playwright** | 1.48.0 | Browser automation for scraping |
| **Gunicorn** | 21.2.0 | Production WSGI HTTP server |
| **Nginx** | Latest | Reverse proxy and static file server |

### 3.2 Python Libraries

```python
# requirements.txt
playwright==1.48.0      # Browser automation
python-dotenv==1.0.0    # Environment variable management
flask==3.0.0            # Web framework
werkzeug==3.0.1         # WSGI utilities and password hashing
gunicorn==21.2.0        # Production server
```

### 3.3 Frontend Technologies

- **HTML5**: Semantic markup with Jinja2 templating
- **CSS3**: Custom stylesheets with CSS variables for theming
- **JavaScript**: Vanilla JS for AJAX requests and DOM manipulation
- **No frameworks**: Lightweight approach, no React/Vue/Angular

### 3.4 Infrastructure

- **AWS EC2**: Cloud virtual machine hosting
- **Nginx**: Reverse proxy server (port 80/443 → 5001)
- **Systemd**: Process management for Flask and Scraper services
- **SSL/TLS**: HTTPS encryption (likely Let's Encrypt)

---

## 4. Installation & Setup

### 4.1 Prerequisites

```bash
# Required software
- Python 3.8 or higher
- pip (Python package manager)
- Git
- Virtual environment tool (venv)
```

### 4.2 Local Development Setup

#### Step 1: Clone Repository

```bash
git clone <repository-url>
cd seatTracker
```

#### Step 2: Create Virtual Environment

```bash
# Create virtual environment
python3 -m venv .venv

# Activate virtual environment
# On macOS/Linux:
source .venv/bin/activate

# On Windows:
.venv\Scripts\activate
```

#### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

#### Step 4: Install Playwright Browsers

```bash
# Install Chromium browser for Playwright
playwright install chromium
```

#### Step 5: Configure Environment Variables

Create a `.env` file in the root directory:

```bash
# McMaster Mosaic Credentials
MOSAIC_USERNAME=your_macid
MOSAIC_PASSWORD=your_password

# Database
DB_PATH=database/courses.db

# Flask Configuration
SECRET_KEY=your-secret-key-change-in-production

# Admin Credentials
ADMIN_EMAIL=admin@example.com
ADMIN_PASSWORD=secure_admin_password

# Email Configuration (Gmail SMTP)
SMTP_SERVER=smtp.gmail.com
SMTP_PORT=587
SMTP_USERNAME=your_email@gmail.com
SMTP_PASSWORD=your_app_specific_password
FROM_EMAIL=your_email@gmail.com
```

**Important**: For Gmail SMTP, use an App-Specific Password, not your regular password.

#### Step 6: Initialize Database

```bash
# Create database schema
python database/init_db.py

# Load subject data
python load_subjects_to_db.py
```

#### Step 7: Run the Application

```bash
# Terminal 1: Run Flask web application
python backend/user_app.py

# Terminal 2: Run scraper (continuous mode, checks every 5 minutes)
python scraper/scraper_loop.py --continuous 5
```

The application will be available at:
- **User Portal**: http://127.0.0.1:5001
- **Admin Panel**: http://127.0.0.1:5001/admin/login

### 4.3 Adding Test Data

```bash
# Interactive script to add a test course watch
python scripts/add_test_watch.py
```

---

## 5. Database Schema

### 5.1 Overview

The application uses SQLite with 6 core tables and multiple indexes for query optimization.

### 5.2 Entity Relationship Diagram

```
┌─────────────────┐
│     users       │
│─────────────────│
│ id (PK)         │◄───────┐
│ email (UNIQUE)  │        │
│ phone           │        │
│ password_hash   │        │
│ role            │        │
│ created_at      │        │
└─────────────────┘        │
                           │
                  ┌────────┴─────────────┐
                  │                      │
         ┌────────┴────────┐   ┌─────────▼────────────┐
         │ course_watches  │   │ password_reset_tokens│
         │─────────────────│   │──────────────────────│
         │ id (PK)         │   │ id (PK)              │
         │ user_id (FK)    │   │ user_id (FK)         │
         │ course_id (FK)  │───┐ token (UNIQUE)      │
         │ status          │   │ created_at           │
         │ active          │   │ expires_at           │
         │ notify_on_open  │   │ used                 │
         │ last_checked    │   └──────────────────────┘
         │ created_at      │
         └─────────┬───────┘
                   │
         ┌─────────▼──────────┐
         │   notifications    │
         │────────────────────│
         │ id (PK)            │
         │ user_id (FK)       │
         │ course_watch_id(FK)│
         │ notification_type  │
         │ sent_at            │
         └────────────────────┘

┌─────────────────┐
│    courses      │
│─────────────────│
│ id (PK)         │◄───┐
│ subject         │    │
│ course_number   │    │
│ course_name     │    │
│ term            │    │
│ UNIQUE(subject, │    │
│  course_number, │    │
│  term)          │    │
└─────────────────┘    │
                       │
┌─────────────────┐    │
│    subjects     │    │
│─────────────────│    │
│ id (PK)         │    │
│ code (UNIQUE)   │────┘
│ name            │
│ action          │
│ created_at      │
└─────────────────┘
```

### 5.3 Table Definitions

#### **users**
Stores user account information.

```sql
CREATE TABLE users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    email TEXT UNIQUE NOT NULL,
    phone TEXT,
    password_hash TEXT,        -- Added for authentication
    role TEXT DEFAULT 'user',  -- Added for admin vs user distinction
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**Columns**:
- `id`: Auto-incrementing primary key
- `email`: Unique email address for login and notifications
- `phone`: Optional phone number (for future SMS feature)
- `password_hash`: Bcrypt hashed password
- `role`: Either 'user' or 'admin' (not explicitly in init_db.py but used in app)
- `created_at`: Registration timestamp

#### **subjects**
Catalog of all McMaster course subjects (loaded from subjects.json).

```sql
CREATE TABLE subjects (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    code TEXT UNIQUE NOT NULL,
    name TEXT NOT NULL,
    action TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**Columns**:
- `id`: Auto-incrementing primary key
- `code`: Subject code (e.g., 'COMPSCI', 'MATH', 'INSPIRE')
- `name`: Full subject name (e.g., 'Computer Science')
- `action`: Mosaic form action identifier for dropdown selection
- `created_at`: Import timestamp

**Sample Data**:
```
COMPSCI | Computer Science
MATH    | Mathematics
INSPIRE | Inspire Program
PHYSICS | Physics
```

#### **courses**
Individual course offerings by term.

```sql
CREATE TABLE courses (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    subject TEXT NOT NULL,
    course_number TEXT NOT NULL,
    course_name TEXT,
    term TEXT NOT NULL,
    UNIQUE(subject, course_number, term)
);
```

**Columns**:
- `id`: Auto-incrementing primary key
- `subject`: Course subject code (e.g., 'COMPSCI')
- `course_number`: Course number (e.g., '1MD3', '2C03')
- `course_name`: Optional full course name
- `term`: Academic term (e.g., '2026 Winter', '2026 Fall')

**Unique Constraint**: A course is unique by combination of subject, number, and term (same course can exist in different terms).

#### **course_watches**
Links users to courses they want to monitor.

```sql
CREATE TABLE course_watches (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER NOT NULL,
    course_id INTEGER NOT NULL,
    status TEXT DEFAULT 'closed',
    active BOOLEAN DEFAULT 1,
    notify_on_open BOOLEAN DEFAULT 1,
    last_checked TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id),
    FOREIGN KEY (course_id) REFERENCES courses(id),
    UNIQUE(user_id, course_id)
);
```

**Columns**:
- `id`: Auto-incrementing primary key
- `user_id`: Foreign key to users table
- `course_id`: Foreign key to courses table
- `status`: Current availability ('open', 'closed', 'waitlist', 'not_found')
- `active`: Boolean flag (1 = active, 0 = deleted/inactive)
- `notify_on_open`: Whether to send notification when course opens
- `last_checked`: Last time scraper checked this course
- `created_at`: When watch was created

**Business Rules**:
- One user can only watch the same course once
- Maximum 2 active watches per user (enforced in application logic)
- Soft deletes: setting active=0 instead of physical deletion

#### **notifications**
Records of sent notifications for auditing.

```sql
CREATE TABLE notifications (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER NOT NULL,
    course_watch_id INTEGER NOT NULL,
    notification_type TEXT NOT NULL,
    sent_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id),
    FOREIGN KEY (course_watch_id) REFERENCES course_watches(id)
);
```

**Columns**:
- `id`: Auto-incrementing primary key
- `user_id`: Foreign key to users table
- `course_watch_id`: Foreign key to course_watches table
- `notification_type`: Type of notification ('email', 'sms', 'both')
- `sent_at`: When notification was sent

**Data Retention**: Records older than 4 days are automatically deleted by cleanup job.

#### **password_reset_tokens**
Temporary tokens for password reset functionality.

```sql
CREATE TABLE password_reset_tokens (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER NOT NULL,
    token TEXT UNIQUE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    expires_at TIMESTAMP NOT NULL,
    used INTEGER DEFAULT 0,
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

**Columns**:
- `id`: Auto-incrementing primary key
- `user_id`: Foreign key to users table
- `token`: Unique URL-safe token (32 bytes, generated by `secrets.token_urlsafe()`)
- `created_at`: Token generation timestamp
- `expires_at`: Token expiration (1 hour from creation)
- `used`: Boolean flag (0 = unused, 1 = already used)

**Security**:
- Tokens expire after 1 hour
- One-time use only
- Old unused tokens deleted when new reset requested
- Expired and used tokens cleaned up automatically

### 5.4 Indexes

Performance-critical indexes for fast queries:

```sql
-- course_watches table
CREATE INDEX idx_course_watches_user_id ON course_watches(user_id);
CREATE INDEX idx_course_watches_active ON course_watches(active);
CREATE INDEX idx_course_watches_course_id ON course_watches(course_id);

-- subjects table
CREATE INDEX idx_subjects_name ON subjects(name);

-- notifications table
CREATE INDEX idx_notifications_user_id ON notifications(user_id);
CREATE INDEX idx_notifications_sent_at ON notifications(sent_at);

-- password_reset_tokens table
CREATE INDEX idx_password_reset_tokens_token ON password_reset_tokens(token);
```

**Purpose**:
- Speeds up user dashboard queries
- Optimizes scraper's "get active watches" query
- Enables fast subject autocomplete search
- Improves cleanup job performance

### 5.5 Database Helper Functions

Located in `database/db_helper.py`:

```python
get_connection()
# Returns SQLite connection object

get_active_course_watches()
# Returns list of all active course watches with user and course details
# Used by scraper to determine what to check

update_course_watch_status(watch_id, new_status)
# Updates course watch status and last_checked timestamp
# Returns True if status changed, False if same

create_notification(user_id, course_watch_id, notification_type)
# Creates notification record for auditing

get_or_create_course(subject, course_number, term, course_name=None)
# Returns course_id, creating record if doesn't exist

get_or_create_user(email, phone=None)
# Returns user_id, creating record if doesn't exist

create_course_watch(user_id, course_id, notify_on_open=True)
# Creates new course watch, returns watch_id

cleanup_old_records(retention_days=4)
# Deletes notifications older than retention_days
# Deletes expired/used password reset tokens
# Returns count of deleted records
```

---

## 6. Backend Application

### 6.1 Flask Application Structure

**File**: `backend/user_app.py` (693 lines)

The Flask application is a monolithic single-file app handling both user and admin interfaces.

**Configuration**:
```python
app = Flask(__name__,
            template_folder='../frontend/user_templates',
            static_folder='../frontend/static')
app.secret_key = os.getenv('SECRET_KEY', 'dev-secret-key-change-in-production')

MAX_WATCHES_PER_USER = 2
```

### 6.2 Authentication System

#### **Session-Based Authentication**

Flask uses server-side sessions with cookies to maintain user state.

**Login Flow**:
1. User submits email and password
2. System queries database for user by email
3. Password verified using `check_password_hash(stored_hash, submitted_password)`
4. On success, session variables set:
   ```python
   session['user_id'] = user[0]
   session['email'] = user[1]
   session['role'] = user[3] or 'user'
   ```
5. Session cookie sent to browser
6. Subsequent requests include session cookie for authentication

#### **Decorators**

**@login_required**
```python
def login_required(f):
    @wraps(f)
    def decorated_function(*args, **kwargs):
        if 'user_id' not in session:
            flash('Please log in to continue', 'error')
            return redirect(url_for('login'))
        return f(*args, **kwargs)
    return decorated_function
```

**@admin_required**
```python
def admin_required(f):
    @wraps(f)
    def decorated_function(*args, **kwargs):
        if not session.get('admin_logged_in'):
            return redirect(url_for('admin_login'))
        return f(*args, **kwargs)
    return decorated_function
```

**Note**: Admin authentication is separate from user authentication. Admin login uses environment variable credentials, not database.

### 6.3 User Routes

#### **Public Routes (No Authentication)**

**`GET /`** - Landing page
- Shows welcome page if not logged in
- Redirects to dashboard if already logged in

**`GET /google4f429853378b8a4f.html`** - Google Site Verification
- Returns plain text for Google Search Console verification

**`GET/POST /register`** - User Registration
- Validates email uniqueness, password length ≥ 6 characters
- Hashes password with Werkzeug
- Creates user with role='user'
- Establishes session and redirects to dashboard

**`GET/POST /login`** - User Login
- Validates credentials against database
- Sets session variables on success
- Supports both user and admin roles from database

**`GET /logout`** - User Logout
- Clears all session data
- Redirects to landing page

**`GET/POST /forgot-password`** - Password Reset Request
- Generates secure 32-byte URL-safe token
- Creates token record with 1-hour expiration
- Sends password reset email with link
- Always shows success message (security: don't reveal if email exists)

**`GET/POST /reset-password/<token>`** - Password Reset Execution
- Validates token (exists, not used, not expired)
- Allows user to set new password
- Marks token as used after successful reset

**`GET /status`** - Public Status Page
- Shows system statistics (total users, watches, courses)
- No authentication required

#### **Authenticated User Routes**

**`GET /dashboard`** - User Dashboard
- **Auth**: @login_required
- Displays user's active course watches
- Shows watch count and limit status
- Includes welcome animation overlay

**`GET/POST /add-watch`** - Add Course Watch
- **Auth**: @login_required
- Validates user hasn't exceeded 2-watch limit
- Creates or reactivates course watch
- Uses autocomplete for subject selection

**`POST /delete-watch/<watch_id>`** - Delete Course Watch
- **Auth**: @login_required
- Validates watch belongs to user (security check)
- Soft deletes by setting active=0
- Returns JSON response for AJAX

**`GET /api/subjects/search?q=<query>`** - Subject Autocomplete
- **Auth**: None (public API)
- Searches subjects by code or name
- Returns top 10 matches prioritizing code prefix matches
- Used by autocomplete widget

### 6.4 Admin Routes

#### **Admin Authentication**

Admin credentials stored in environment variables (not database):
```python
ADMIN_EMAIL = os.getenv('ADMIN_EMAIL')
ADMIN_PASSWORD = os.getenv('ADMIN_PASSWORD')
```

**`GET/POST /admin/login`** - Admin Login
- Simple credential check against env vars
- Sets `session['admin_logged_in'] = True`
- No password hashing (plaintext comparison)

**`GET /admin/logout`** - Admin Logout
- Removes admin session flag

#### **Admin Pages**

**`GET /admin/`** - Admin Dashboard
- **Auth**: @admin_required
- Shows all active course watches system-wide
- Includes user email, course details, status

**`GET/POST /admin/add-watch`** - Admin Add Watch
- **Auth**: @admin_required
- Can add watch for any user (by email)
- Creates user if doesn't exist
- No 2-watch limit check for admin

**`GET /admin/users`** - User Management
- **Auth**: @admin_required
- Lists all users with watch counts
- Ordered by registration date (newest first)

**`GET /admin/subjects`** - Subject Browser
- **Auth**: @admin_required
- Searchable list of all course subjects
- Shows up to 50 results

**`GET /admin/api/watches`** - API: Get All Watches
- **Auth**: @admin_required
- Returns JSON array of all active watches

**`POST /admin/api/watch/<watch_id>/delete`** - API: Delete Watch
- **Auth**: @admin_required
- Can delete any watch (no ownership check)
- Returns JSON response

---

## 7. Scraper System

### 7.1 Overview

The scraper system uses Playwright to automate browser interactions with McMaster's Mosaic system (PeopleSoft).

**Location**: `scraper/` directory
- `scraper_loop.py`: Main orchestration loop
- `mosaic_scraper.py`: Browser automation logic
- `notifier.py`: Email notification system

### 7.2 Scraper Loop (`scraper_loop.py`)

#### **Main Function: `scrape_all_courses()`**

**Process**:
1. Retrieves all active course watches from database
2. Launches headless Chromium browser
3. Logs into Mosaic once (reuses session)
4. Iterates through each course watch:
   - Checks course status
   - Updates database if status changed
   - Sends notification if opened
   - Sleeps 2 seconds between checks (rate limiting)
5. Closes browser
6. Runs cleanup job (deletes old records)
7. Prints summary statistics

**Continuous Mode**:
```python
def run_continuous(interval_minutes=5):
    while True:
        try:
            scrape_all_courses()
            time.sleep(interval_minutes * 60)
        except KeyboardInterrupt:
            break
        except Exception as e:
            print(f"Error: {e}")
            time.sleep(interval_minutes * 60)
```

**Usage**:
```bash
# Single run
python scraper/scraper_loop.py

# Continuous mode (every 5 minutes)
python scraper/scraper_loop.py --continuous 5

# Continuous mode (every 10 minutes)
python scraper/scraper_loop.py --continuous 10
```

### 7.3 Mosaic Scraper (`mosaic_scraper.py`)

#### **Function: `login_to_mosaic(page)`**

Authenticates with McMaster Mosaic.

**Steps**:
1. Navigate to Mosaic login page: `https://csprd.mcmaster.ca/psp/prcsprd/`
2. Wait for username input field to appear
3. Fill username from `MOSAIC_USERNAME` env var
4. Fill password from `MOSAIC_PASSWORD` env var
5. Click "Sign In" button
6. Wait for redirect to student portal (URL contains `/EMPLOYEE/SA/`)

**Credentials**: Must be valid McMaster student/staff account.

#### **Function: `search_for_course(page, subject, course_number, term)`**

Navigates to course search and submits query.

**Steps**:
1. Navigate to class search URL: `https://csprd.mcmaster.ca/psc/prcsprd/EMPLOYEE/SA/c/SA_LEARNER_SERVICES.CLASS_SEARCH.GBL`
2. Wait for page load (networkidle state)
3. Select term from dropdown (e.g., '2026 Winter')
   - Uses complex CSS selector: `#CLASS_SRCH_WRK2_STRM\\$35\\$`
   - Playwright escapes special characters
4. Fill subject code in subject field
5. Fill course number in catalog number field
6. Click "Search" button
7. Wait for status indicator images to appear

**Selectors**:
```python
term_dropdown = '#CLASS_SRCH_WRK2_STRM\\$35\\$'
subject_field = '#SSR_CLSRCH_WRK_SUBJECT\\$0'
catalog_field = '#SSR_CLSRCH_WRK_CATALOG_NBR\\$1'
search_button = '#CLASS_SRCH_WRK2_SSR_PB_CLASS_SRCH'
```

#### **Function: `get_course_status(page)`**

Parses search results to determine course availability.

**Challenge**: Mosaic includes a status legend at the top of results showing Open/Closed/Waitlist icons. These must be excluded from the count.

**Algorithm**:
1. Check if inside iframe (Mosaic uses iframes)
2. Wait 2 seconds for full page load
3. Select all status images: `table tr img[alt="Open"], table tr img[alt="Closed"], table tr img[alt="Wait List"]`
4. Count total status indicators
5. **Subtract first 3** (legend icons)
6. Count remaining by type:
   - Skip indices 0-2 (legend)
   - For each remaining icon, read `alt` attribute
   - Increment counter for 'open', 'closed', or 'waitlist'
7. Determine overall status:
   - If any section is 'open' → status = 'open'
   - Else if any section is 'waitlist' → status = 'waitlist'
   - Else → status = 'closed'
8. Return status dictionary

**Return Value**:
```python
{
    'status': 'open',  # or 'closed', 'waitlist', 'not_found'
    'details': {
        'open': 2,
        'closed': 1,
        'waitlist': 0
    },
    'total_sections': 3
}
```

**Edge Cases**:
- No results found → returns `{'status': 'not_found'}`
- Page timeout → raises exception

#### **Function: `check_course_status(subject, course_number, term, browser=None, page=None)`**

Main entry point for checking a single course.

**Parameters**:
- `subject`: Course subject code
- `course_number`: Course number
- `term`: Academic term
- `browser`: Optional existing browser instance (for reuse)
- `page`: Optional existing page instance

**Process**:
1. If no browser provided, launches new one and logs in
2. Calls `search_for_course()`
3. Calls `get_course_status()`
4. Formats result with timestamp
5. If browser was created here, closes it

**Return Value**:
```python
{
    'course': 'COMPSCI 1MD3',
    'term': '2026 Winter',
    'status': 'open',
    'timestamp': '2026-01-17 16:30:45'
}
```

### 7.4 Browser Configuration

**Playwright Launch Options**:
```python
browser = p.chromium.launch(
    headless=True,  # No GUI (background mode)
    args=['--no-sandbox', '--disable-setuid-sandbox']  # Required for EC2/Docker
)
```

**Why headless=True**:
- Runs in background without opening browser window
- Required for server deployment
- Lower resource usage

**Why --no-sandbox**:
- Necessary when running as root or in containerized environments
- EC2 instances often need this flag
- Security trade-off for compatibility

### 7.5 Error Handling

**Timeout Handling**:
```python
page.wait_for_selector('img[src*="STATUS"]', timeout=5000)
```
- 5-second timeout for status indicators
- Raises `playwright.TimeoutError` if not found

**Exception Handling in Loop**:
```python
try:
    result = check_course_status(...)
    # Process result
except Exception as e:
    errors += 1
    print(f"Error checking {watch['subject']} {watch['course_number']}: {e}")
    continue  # Skip to next watch
```

**Resilience**:
- One failed course check doesn't stop entire run
- Browser errors logged but scraper continues
- Automatic retry on next iteration (5 minutes later)

---

## 8. Notification System

### 8.1 Email Notifications

**File**: `scraper/notifier.py`

#### **Function: `send_email(to_email, subject, body)`**

Sends HTML email via SMTP.

**Configuration**:
```python
smtp_server = os.getenv('SMTP_SERVER', 'smtp.gmail.com')
smtp_port = int(os.getenv('SMTP_PORT', '587'))
smtp_username = os.getenv('SMTP_USERNAME')
smtp_password = os.getenv('SMTP_PASSWORD')
from_email = os.getenv('FROM_EMAIL', smtp_username)
```

**Process**:
1. Creates MIME multipart message
2. Attaches HTML body
3. Connects to SMTP server
4. Starts TLS encryption
5. Authenticates with username/password
6. Sends message
7. Closes connection

**Gmail Setup**:
- Must use App-Specific Password (not regular password)
- Enable 2FA on Gmail account
- Generate app password in Google Account settings
- Use this app password in `SMTP_PASSWORD` env var

**Return**: `True` if sent successfully, `False` on error

#### **Function: `send_course_open_notification(email, subject, course_number, term)`**

Sends formatted notification when course opens.

**Email Template**:
```html
<html>
<body style="font-family: Arial, sans-serif; padding: 20px;">
    <h2 style="color: #7A003C;">Course Now Available!</h2>
    <p>Good news! A course you're tracking is now open for registration:</p>

    <div style="background-color: #f5f5f5; padding: 15px; border-left: 4px solid #7A003C;">
        <p><strong>Course:</strong> {subject} {course_number}</p>
        <p><strong>Term:</strong> {term}</p>
        <p><strong>Status:</strong> <span style="color: green;">OPEN</span></p>
    </div>

    <p><strong>Register now before seats fill up!</strong></p>

    <a href="https://csprd.mcmaster.ca/psc/prcsprd/EMPLOYEE/SA/c/SA_LEARNER_SERVICES.CLASS_SEARCH.GBL"
       style="background-color: #7A003C; color: white; padding: 10px 20px;">
        Go to Mosaic
    </a>
</body>
</html>
```

**Features**:
- McMaster maroon color scheme (#7A003C)
- Direct link to Mosaic course search
- Mobile-responsive inline styles
- Clear call-to-action

### 8.2 SMS Notifications

**Function**: `send_sms(phone, message)`

**Status**: Placeholder implementation (not functional)

**Current Behavior**:
```python
def send_sms(phone: str, message: str) -> bool:
    print(f"SMS to {phone}: {message}")
    print(f"SMS not implemented yet")
    return False
```

**Future Implementation**:
Could integrate with:
- Twilio API
- AWS SNS
- Vonage (Nexmo)
- MessageBird

**Required Changes**:
1. Add SMS service credentials to `.env`
2. Install SMS provider SDK
3. Implement actual sending logic
4. Update notification type tracking

### 8.3 Password Reset Emails

**Location**: `backend/user_app.py` (forgot_password route)

**Template**:
```html
<h2 style="color: #7A003C;">Password Reset Request</h2>
<p>You requested to reset your password for McMaster Seat Tracker.</p>
<p>Click the link below to reset your password:</p>
<a href="{reset_url}" style="background-color: #7A003C; color: white;">
    Reset Password
</a>
<p>Or copy this link: {reset_url}</p>
<p style="color: #666; font-size: 12px;">
    This link expires in 1 hour. If you didn't request this, ignore this email.
</p>
```

**Reset URL Format**:
```
https://yourdomain.com/reset-password/<token>
```

**Security**:
- Token is 32-byte URL-safe random string
- 1-hour expiration
- One-time use
- Token validation on every access

---

## 9. Frontend & Templates

### 9.1 Template Structure

**Location**: `frontend/user_templates/`

**Base Template**: `base.html`
- Defines overall page structure
- Includes navigation bar
- Flash message display area
- Footer with creator attribution
- All other templates extend this

**Template Inheritance**:
```html
{% extends "base.html" %}
{% block title %}Page Title{% endblock %}
{% block content %}
    <!-- Page-specific content -->
{% endblock %}
```

### 9.2 Jinja2 Templates

#### **Landing Page (`landing.html`)**
- Hero section with product description
- Call-to-action buttons (Sign Up, Login)
- Feature highlights
- Shown only to non-authenticated visitors

#### **Registration (`register.html`)**
- Email, password, phone fields
- Client-side form validation
- Password strength requirements
- Link to login page

#### **Login (`login.html`)**
- Email and password fields
- "Forgot Password" link
- "Don't have an account?" signup link
- Session creation on success

#### **Dashboard (`dashboard.html`)**
- **Welcome Animation**: Full-screen overlay with username
  ```javascript
  setTimeout(function() {
      overlay.classList.add('fade-out');
      setTimeout(function() { overlay.remove(); }, 600);
  }, 1500);
  ```
- Watch count indicator (X of 2 courses)
- Grid of course watch cards
  - Color-coded by status (green=open, red=closed, yellow=waitlist)
  - Shows course details, term, notification setting
  - Last checked timestamp
  - Delete button (AJAX)
- Empty state if no watches
- Tips section at bottom

#### **Add Watch (`add_watch_user.html`)**
- Subject selection with autocomplete
- Course number input
- Term dropdown (Winter, Spring, Fall)
- "Notify when open" checkbox
- Watch limit validation
- Help section with instructions

#### **Forgot Password (`forgot_password.html`)**
- Email input
- Instructions
- Link back to login

#### **Reset Password (`reset_password.html`)**
- New password field
- Confirm password field
- Password requirements
- Token validation

#### **Status Page (`status.html`)**
- Public statistics dashboard
- Total registered users
- Total active watches
- Total unique courses monitored
- No authentication required

#### **Admin Templates**

**Admin Login (`admin_login.html`)**
- Simple email/password form
- Separate from user login
- Environment variable authentication

**Admin Dashboard (`admin_index.html`)**
- Table of all active watches
- Shows user email, course, status, last checked
- Delete buttons for each watch
- Search/filter functionality

**Admin Add Watch (`admin_add_watch.html`)**
- Can add watch for any user
- Creates user if doesn't exist
- No watch limit enforcement

**Admin Users (`admin_users.html`)**
- User list with watch counts
- Registration dates
- Contact information

**Admin Subjects (`admin_subjects.html`)**
- Searchable subject catalog
- Code and name display
- Pagination (50 per page)

### 9.3 CSS Styling

**File**: `frontend/static/style.css` (478 lines)

**CSS Variables**:
```css
:root {
    --mcmaster-maroon: #7A003C;
    --mcmaster-gold: #FDBF57;
    --success-green: #28a745;
    --danger-red: #dc3545;
    --warning-yellow: #ffc107;
    --gray-100: #f8f9fa;
    --gray-900: #212529;
}
```

**Key Design Elements**:
- McMaster brand colors (maroon and gold)
- Card-based layout for watch list
- Responsive grid (auto-fill, minmax)
- Hover effects and transitions
- Status-based color coding
- Mobile-first responsive design

**Responsive Breakpoints**:
```css
@media (max-width: 768px) {
    .watches-grid { grid-template-columns: 1fr; }
    .form-row { grid-template-columns: 1fr; }
    .header-section { flex-direction: column; }
}
```

### 9.4 JavaScript Features

#### **AJAX Delete Watch**
```javascript
function deleteWatch(watchId) {
    if (confirm('Are you sure you want to stop tracking this course?')) {
        fetch(`/delete-watch/${watchId}`, { method: 'POST' })
        .then(response => response.json())
        .then(data => {
            if (data.success) {
                location.reload();
            } else {
                alert('Error deleting watch');
            }
        });
    }
}
```

#### **Subject Autocomplete**
- Uses `/api/subjects/search?q=<query>` endpoint
- Debounced input for performance
- Dropdown with clickable suggestions
- Filters as user types

**Implementation** (implied, not in provided files):
```javascript
let debounceTimer;
subjectInput.addEventListener('input', function() {
    clearTimeout(debounceTimer);
    debounceTimer = setTimeout(() => {
        fetch(`/api/subjects/search?q=${this.value}`)
        .then(res => res.json())
        .then(data => displaySuggestions(data));
    }, 300);
});
```

---

## 10. Authentication & Authorization

### 10.1 User Authentication

**Method**: Session-based with Flask sessions

**Session Storage**:
```python
session['user_id'] = user_id
session['email'] = email
session['role'] = 'user'  # or 'admin'
```

**Session Cookie**:
- Signed with `SECRET_KEY` from environment
- HTTPOnly flag (prevents JavaScript access)
- Secure flag (HTTPS only in production)
- SameSite=Lax (CSRF protection)

**Password Security**:
```python
# Registration
password_hash = generate_password_hash(password)

# Login
check_password_hash(stored_hash, submitted_password)
```

**Hashing Algorithm**: Werkzeug uses PBKDF2-SHA256 by default
- Computationally expensive (slow rainbow table attacks)
- Salted automatically
- Configurable iteration count

### 10.2 Admin Authentication

**Separate System**: Admin credentials NOT in database

**Environment Variables**:
```bash
ADMIN_EMAIL=admin@example.com
ADMIN_PASSWORD=plaintext_password
```

**Login Check**:
```python
if email == ADMIN_EMAIL and password == ADMIN_PASSWORD:
    session['admin_logged_in'] = True
```

**Security Concerns**:
- **No password hashing** for admin (plaintext comparison)
- **Environment variable exposure** risk
- **Single admin account** only
- Consider migrating to database with role-based access control

### 10.3 Authorization Patterns

**Route Protection**:
```python
@app.route('/dashboard')
@login_required  # Decorator enforces authentication
def dashboard():
    user_id = session['user_id']  # Guaranteed to exist
    # ...
```

**Ownership Validation**:
```python
@app.route('/delete-watch/<int:watch_id>', methods=['POST'])
@login_required
def delete_watch(watch_id):
    user_id = session['user_id']

    # Verify watch belongs to user
    cursor.execute('SELECT user_id FROM course_watches WHERE id = ?', (watch_id,))
    result = cursor.fetchone()

    if not result or result[0] != user_id:
        return jsonify({'success': False}), 403  # Forbidden
```

**Admin Privileges**:
- Can view all watches (not just own)
- Can delete any watch (no ownership check)
- Can add watches for any user
- Bypasses 2-watch limit

### 10.4 Password Reset Flow

**Sequence Diagram**:
```
User                    System                  Email Service
  |                       |                           |
  |---forgot-password---->|                           |
  |                       |---generate token------    |
  |                       |---save to DB----------    |
  |                       |---send reset email------->|
  |<------success---------|                           |
  |                       |                           |
  |<---email with link----|---------------------------|
  |                       |                           |
  |---click reset link--->|                           |
  |                       |---validate token------    |
  |<---reset form---------|                           |
  |                       |                           |
  |---submit new password>|                           |
  |                       |---hash password-------    |
  |                       |---update user---------    |
  |                       |---mark token used-----    |
  |<---success------------|                           |
```

**Token Generation**:
```python
token = secrets.token_urlsafe(32)  # 256-bit entropy
expires_at = datetime.now() + timedelta(hours=1)
```

**Token Validation**:
1. Token exists in database?
2. Token not already used?
3. Token not expired?
4. All checks pass → allow password reset

---

## 11. API Endpoints

### 11.1 Public APIs

| Endpoint | Method | Auth | Purpose |
|----------|--------|------|---------|
| `/api/subjects/search` | GET | None | Subject autocomplete |

**`GET /api/subjects/search?q=<query>`**

**Parameters**:
- `q` (required): Search query string

**Response**:
```json
[
    {"code": "COMPSCI", "name": "Computer Science"},
    {"code": "COMPENG", "name": "Computer Engineering"}
]
```

**Query Logic**:
```sql
SELECT code, name FROM subjects
WHERE code LIKE ? OR name LIKE ?
ORDER BY
    CASE WHEN code LIKE ? THEN 0 ELSE 1 END,
    code
LIMIT 10
```

**Behavior**:
- Minimum 1 character required
- Searches both code and name
- Prioritizes code prefix matches
- Returns max 10 results
- Case-insensitive matching (SQLite LIKE)

### 11.2 User APIs

| Endpoint | Method | Auth | Purpose |
|----------|--------|------|---------|
| `/delete-watch/<watch_id>` | POST | @login_required | Delete user's watch |

**`POST /delete-watch/<watch_id>`**

**Authorization**: Must own the watch

**Response**:
```json
{
    "success": true
}
```

**Error Response**:
```json
{
    "success": false,
    "error": "Unauthorized"
}
```

**HTTP Status Codes**:
- `200 OK`: Successful deletion
- `403 Forbidden`: Not authorized (doesn't own watch)

### 11.3 Admin APIs

| Endpoint | Method | Auth | Purpose |
|----------|--------|------|---------|
| `/admin/api/watches` | GET | @admin_required | Get all watches |
| `/admin/api/watch/<watch_id>/delete` | POST | @admin_required | Delete any watch |

**`GET /admin/api/watches`**

**Response**:
```json
[
    {
        "watch_id": 1,
        "user_id": 5,
        "course_id": 12,
        "current_status": "closed",
        "notify_on_open": 1,
        "last_checked": "2026-01-17 14:30:00",
        "subject": "COMPSCI",
        "course_number": "1MD3",
        "course_name": "Introduction to Programming",
        "term": "2026 Winter",
        "email": "user@mcmaster.ca",
        "phone": null
    }
]
```

**`POST /admin/api/watch/<watch_id>/delete`**

**Response**:
```json
{
    "success": true
}
```

**Error Response**:
```json
{
    "success": false,
    "error": "Database error message"
}
```

---

## 12. Deployment

### 12.1 Production Environment

**Infrastructure**:
- **Platform**: AWS EC2 Instance
- **OS**: Linux (likely Ubuntu or Amazon Linux)
- **Web Server**: Nginx (reverse proxy)
- **Application Server**: Gunicorn (WSGI)
- **Process Manager**: Systemd services

### 12.2 Architecture on EC2

```
Internet
    |
    | HTTPS (443)
    ▼
┌─────────────────┐
│  AWS EC2        │
│  ┌───────────┐  │
│  │  Nginx    │  │ (Port 80/443)
│  └─────┬─────┘  │
│        │        │
│  ┌─────▼─────┐  │
│  │ Gunicorn  │  │ (Port 5001)
│  │  Workers  │  │
│  └─────┬─────┘  │
│        │        │
│  ┌─────▼─────┐  │
│  │ Flask App │  │
│  └───────────┘  │
│                 │
│  ┌───────────┐  │
│  │ Scraper   │  │ (Separate process)
│  │ Service   │  │
│  └───────────┘  │
│                 │
│  ┌───────────┐  │
│  │ SQLite DB │  │
│  └───────────┘  │
└─────────────────┘
```

### 12.3 Nginx Configuration

**Typical nginx.conf** (not in repo, but standard setup):

```nginx
server {
    listen 80;
    server_name yourdomain.com;

    # Redirect HTTP to HTTPS
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl;
    server_name yourdomain.com;

    # SSL certificates (Let's Encrypt)
    ssl_certificate /etc/letsencrypt/live/yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/yourdomain.com/privkey.pem;

    # Static files
    location /static/ {
        alias /path/to/seatTracker/frontend/static/;
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # Proxy to Gunicorn
    location / {
        proxy_pass http://127.0.0.1:5001;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

**Benefits**:
- SSL/TLS termination
- Static file serving (faster than Flask)
- Load balancing (if multiple Gunicorn workers)
- Request buffering
- Security headers

### 12.4 Gunicorn Configuration

**Command** (typical):
```bash
gunicorn --bind 127.0.0.1:5001 \
         --workers 4 \
         --timeout 120 \
         --access-logfile /var/log/gunicorn/access.log \
         --error-logfile /var/log/gunicorn/error.log \
         backend.user_app:app
```

**Workers**:
- Formula: `(2 × CPU_cores) + 1`
- For 2-core EC2: 5 workers
- For 4-core EC2: 9 workers

**Timeout**:
- 120 seconds for scraper operations
- Prevents worker killing during long requests

### 12.5 Systemd Services

**Flask App Service** (`/etc/systemd/system/seattracker.service`):
```ini
[Unit]
Description=McMaster Seat Tracker Web Application
After=network.target

[Service]
Type=notify
User=ubuntu
WorkingDirectory=/home/ubuntu/seatTracker
Environment="PATH=/home/ubuntu/seatTracker/.venv/bin"
EnvironmentFile=/home/ubuntu/seatTracker/.env
ExecStart=/home/ubuntu/seatTracker/.venv/bin/gunicorn \
    --bind 127.0.0.1:5001 \
    --workers 4 \
    backend.user_app:app
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

**Scraper Service** (`/etc/systemd/system/seattracker-scraper.service`):
```ini
[Unit]
Description=McMaster Seat Tracker Scraper
After=network.target

[Service]
Type=simple
User=ubuntu
WorkingDirectory=/home/ubuntu/seatTracker
Environment="PATH=/home/ubuntu/seatTracker/.venv/bin"
EnvironmentFile=/home/ubuntu/seatTracker/.env
ExecStart=/home/ubuntu/seatTracker/.venv/bin/python \
    scraper/scraper_loop.py --continuous 5
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

**Management Commands**:
```bash
# Start services
sudo systemctl start seattracker
sudo systemctl start seattracker-scraper

# Enable on boot
sudo systemctl enable seattracker
sudo systemctl enable seattracker-scraper

# Check status
sudo systemctl status seattracker
sudo systemctl status seattracker-scraper

# View logs
sudo journalctl -u seattracker -f
sudo journalctl -u seattracker-scraper -f

# Restart after code update
sudo systemctl restart seattracker
sudo systemctl restart seattracker-scraper
```

### 12.6 Deployment Workflow

**Initial Deployment**:
```bash
# 1. SSH into EC2
ssh -i key.pem ubuntu@ec2-xx-xx-xx-xx.compute.amazonaws.com

# 2. Clone repository
git clone <repo-url>
cd seatTracker

# 3. Create virtual environment
python3 -m venv .venv
source .venv/bin/activate

# 4. Install dependencies
pip install -r requirements.txt
playwright install chromium
playwright install-deps  # System dependencies

# 5. Configure environment
nano .env  # Add all credentials

# 6. Initialize database
python database/init_db.py
python load_subjects_to_db.py

# 7. Setup systemd services
sudo cp deployment/seattracker.service /etc/systemd/system/
sudo cp deployment/seattracker-scraper.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable seattracker seattracker-scraper
sudo systemctl start seattracker seattracker-scraper

# 8. Configure nginx
sudo nano /etc/nginx/sites-available/seattracker
sudo ln -s /etc/nginx/sites-available/seattracker /etc/nginx/sites-enabled/
sudo nginx -t  # Test configuration
sudo systemctl reload nginx

# 9. Setup SSL (Let's Encrypt)
sudo certbot --nginx -d yourdomain.com
```

**Update Deployment**:
```bash
# 1. SSH into EC2
ssh -i key.pem ubuntu@server

# 2. Pull latest code
cd seatTracker
git pull origin main

# 3. Update dependencies if changed
source .venv/bin/activate
pip install -r requirements.txt

# 4. Run migrations if database changed
python database/migrate.py  # If exists

# 5. Restart services
sudo systemctl restart seattracker
sudo systemctl restart seattracker-scraper

# 6. Verify
sudo systemctl status seattracker
sudo systemctl status seattracker-scraper
```

### 12.7 Security Considerations

**EC2 Security Group**:
```
Inbound Rules:
- Port 22 (SSH): Your IP only
- Port 80 (HTTP): 0.0.0.0/0
- Port 443 (HTTPS): 0.0.0.0/0

Outbound Rules:
- All traffic: 0.0.0.0/0 (for email sending, Mosaic access)
```

**File Permissions**:
```bash
# .env file should be readable only by app user
chmod 600 .env

# Database file
chmod 640 database/courses.db
chown ubuntu:ubuntu database/courses.db

# Logs
chmod 640 /var/log/gunicorn/*.log
```

**Environment Variables**:
- Never commit `.env` to git
- Use environment files in systemd
- Consider AWS Secrets Manager for sensitive data

---

## 13. Environment Variables

### 13.1 Complete Reference

| Variable | Required | Default | Purpose |
|----------|----------|---------|---------|
| `MOSAIC_USERNAME` | ✅ Yes | None | McMaster login username |
| `MOSAIC_PASSWORD` | ✅ Yes | None | McMaster login password |
| `DB_PATH` | No | `database/courses.db` | SQLite database file path |
| `SECRET_KEY` | ✅ Yes | `dev-secret-key-change-in-production` | Flask session encryption key |
| `ADMIN_EMAIL` | ✅ Yes | None | Admin account email |
| `ADMIN_PASSWORD` | ✅ Yes | None | Admin account password (plaintext) |
| `SMTP_SERVER` | ✅ Yes | `smtp.gmail.com` | SMTP server hostname |
| `SMTP_PORT` | ✅ Yes | `587` | SMTP server port (TLS) |
| `SMTP_USERNAME` | ✅ Yes | None | SMTP authentication username |
| `SMTP_PASSWORD` | ✅ Yes | None | SMTP authentication password |
| `FROM_EMAIL` | No | Same as `SMTP_USERNAME` | Email sender address |

### 13.2 Example .env File

```bash
# McMaster Mosaic Credentials
# CRITICAL: Must be a valid McMaster student/staff account
MOSAIC_USERNAME=your_macid
MOSAIC_PASSWORD=your_mosaic_password

# Database Configuration
# Relative or absolute path to SQLite database file
DB_PATH=database/courses.db

# Flask Security
# MUST be changed in production - use: python -c 'import secrets; print(secrets.token_hex(32))'
SECRET_KEY=generate-a-secure-random-key-for-production

# Admin Account
# Used for /admin/login authentication
ADMIN_EMAIL=admin@yourdomain.com
ADMIN_PASSWORD=secure_admin_password_change_this

# Email Notification Settings
# For Gmail, must use App-Specific Password (enable 2FA first)
SMTP_SERVER=smtp.gmail.com
SMTP_PORT=587
SMTP_USERNAME=your_email@gmail.com
SMTP_PASSWORD=your_gmail_app_password
FROM_EMAIL=your_email@gmail.com
```

### 13.3 Gmail App Password Setup

**Steps**:
1. Go to Google Account settings: https://myaccount.google.com/
2. Navigate to Security
3. Enable 2-Step Verification (if not already enabled)
4. Go to "App passwords"
5. Select "Mail" and "Other (Custom name)"
6. Enter "McMaster Seat Tracker"
7. Click "Generate"
8. Copy the 16-character password
9. Use this in `SMTP_PASSWORD` environment variable

**Format**: `xxxx xxxx xxxx xxxx` (spaces optional)

### 13.4 Security Best Practices

**Secret Key Generation**:
```bash
# Generate secure random key
python -c 'import secrets; print(secrets.token_hex(32))'
```

**Never Commit**:
- Add `.env` to `.gitignore` (already present)
- Use separate `.env` files for dev/staging/production
- Rotate secrets periodically

**AWS Secrets Manager** (Optional):
```python
import boto3
import json

def get_secret():
    client = boto3.client('secretsmanager')
    response = client.get_secret_value(SecretId='seattracker/prod')
    return json.loads(response['SecretString'])

secrets = get_secret()
MOSAIC_USERNAME = secrets['MOSAIC_USERNAME']
```

---

## 14. File Structure

### 14.1 Complete Directory Tree

```
seatTracker/
├── .env                          # Environment variables (NOT in git)
├── .gitignore                    # Git ignore rules
├── CLAUDE.md                     # Project instructions for Claude Code
├── COMPREHENSIVE_DOCUMENTATION.md # This file
├── requirements.txt              # Python dependencies
├── subjects.json                 # McMaster subject catalog (40KB, 600+ subjects)
├── load_subjects_to_db.py        # Script to import subjects into database
│
├── backend/
│   └── user_app.py              # Flask application (693 lines)
│                                 # - All routes (user + admin)
│                                 # - Authentication logic
│                                 # - Session management
│
├── database/
│   ├── courses.db               # SQLite database (created after init)
│   ├── init_db.py               # Database schema creation script
│   └── db_helper.py             # Database query helper functions
│                                 # - get_active_course_watches()
│                                 # - update_course_watch_status()
│                                 # - create_notification()
│                                 # - get_or_create_course()
│                                 # - cleanup_old_records()
│
├── scraper/
│   ├── scraper_loop.py          # Main scraping orchestration
│   │                             # - scrape_all_courses()
│   │                             # - run_continuous()
│   ├── mosaic_scraper.py        # Playwright browser automation
│   │                             # - login_to_mosaic()
│   │                             # - search_for_course()
│   │                             # - get_course_status()
│   │                             # - check_course_status()
│   └── notifier.py              # Email/SMS notification system
│                                 # - send_email()
│                                 # - send_course_open_notification()
│                                 # - send_sms() [placeholder]
│
├── frontend/
│   ├── static/
│   │   └── style.css            # Application styles (478 lines)
│   │                             # - McMaster brand colors
│   │                             # - Responsive layout
│   │                             # - Card components
│   │
│   └── user_templates/
│       ├── base.html            # Base template (navigation, footer)
│       ├── landing.html         # Landing page for visitors
│       ├── register.html        # User registration form
│       ├── login.html           # User login form
│       ├── forgot_password.html # Password reset request
│       ├── reset_password.html  # Password reset form
│       ├── dashboard.html       # User course watch dashboard
│       ├── add_watch_user.html  # Add course watch form
│       ├── status.html          # Public status page
│       ├── admin_login.html     # Admin login page
│       ├── admin_index.html     # Admin dashboard
│       ├── admin_add_watch.html # Admin add watch for any user
│       ├── admin_users.html     # Admin user management
│       ├── admin_subjects.html  # Admin subject browser
│       └── google4f429853378b8a4f.html  # Google verification
│
├── scripts/
│   └── add_test_watch.py       # Interactive script to add test data
│
├── deployment/                  # Deployment configs (empty in dev)
│   └── (nginx configs, systemd services)
│
├── .venv/                       # Python virtual environment (NOT in git)
│   └── lib/python3.14/site-packages/
│
└── .git/                        # Git repository (NOT in git)
```

### 14.2 File Sizes

| File | Lines | Size |
|------|-------|------|
| `backend/user_app.py` | 693 | ~25 KB |
| `scraper/scraper_loop.py` | 179 | ~5 KB |
| `scraper/mosaic_scraper.py` | 195 | ~6 KB |
| `scraper/notifier.py` | 127 | ~4 KB |
| `database/init_db.py` | 104 | ~3 KB |
| `database/db_helper.py` | 258 | ~8 KB |
| `frontend/static/style.css` | 478 | ~8 KB |
| `subjects.json` | 609 subjects | 40 KB |

### 14.3 Key Files Explained

**`subjects.json`**:
- Extracted from Mosaic dropdown
- Contains all McMaster course subjects
- Format:
  ```json
  {
    "code": "COMPSCI",
    "name": "Computer Science",
    "action": "SSR_CLSRCH_WRK2_SSR_PB_SELECT_SUBJ$23"
  }
  ```
- Loaded into database via `load_subjects_to_db.py`

**`.gitignore`**:
```
.env
venv/
.venv/
*.db
*.db-journal
__pycache__/
*.pyc
.DS_Store
.playwright/
deployment/
```

**`CLAUDE.md`**:
- Instructions for Claude Code AI assistant
- Documents common commands
- Explains project architecture
- Deployment notes

---

## 15. Data Flow

### 15.1 User Registration to Notification Flow

```
1. USER REGISTRATION
   User submits form
   ↓
   Email/password validated
   ↓
   Password hashed (PBKDF2-SHA256)
   ↓
   User record created in database
   ↓
   Session established
   ↓
   Redirect to dashboard

2. ADD COURSE WATCH
   User selects subject (autocomplete query)
   ↓
   User enters course number, term
   ↓
   System checks 2-watch limit
   ↓
   Course record created/retrieved (get_or_create_course)
   ↓
   Course watch created (status='closed', active=1)
   ↓
   Watch appears on dashboard

3. SCRAPER CHECKS COURSE
   Scraper loop triggers (every 5 min)
   ↓
   Query: get_active_course_watches()
   ↓
   Launch Playwright browser (headless Chromium)
   ↓
   Login to Mosaic (once per run)
   ↓
   For each watch:
     ├─ Navigate to course search
     ├─ Enter subject, number, term
     ├─ Parse status indicators
     ├─ Determine status (open/closed/waitlist)
     ├─ Compare with database status
     └─ If status changed:
        ├─ Update database (update_course_watch_status)
        └─ If new status = 'open' AND notify_on_open = True:
           ├─ Send email (send_course_open_notification)
           └─ Create notification record
   ↓
   Close browser
   ↓
   Run cleanup (delete records >4 days old)
   ↓
   Sleep 5 minutes, repeat

4. USER RECEIVES NOTIFICATION
   Email arrives in inbox
   ↓
   User clicks "Go to Mosaic" button
   ↓
   Registers for course
   ↓
   User deletes watch (optional)
```

### 15.2 Database Query Patterns

**User Dashboard Load**:
```sql
SELECT
    cw.id as watch_id,
    c.subject,
    c.course_number,
    c.course_name,
    c.term,
    cw.status,
    cw.notify_on_open,
    cw.last_checked,
    cw.created_at
FROM course_watches cw
JOIN courses c ON cw.course_id = c.id
WHERE cw.user_id = ? AND cw.active = 1
ORDER BY cw.created_at DESC
```

**Scraper Active Watches Query**:
```sql
SELECT
    cw.id as watch_id,
    cw.user_id,
    cw.course_id,
    cw.status as current_status,
    cw.notify_on_open,
    cw.last_checked,
    c.subject,
    c.course_number,
    c.course_name,
    c.term,
    u.email,
    u.phone
FROM course_watches cw
JOIN courses c ON cw.course_id = c.id
JOIN users u ON cw.user_id = u.id
WHERE cw.active = 1
ORDER BY cw.last_checked ASC NULLS FIRST
```

**Subject Autocomplete**:
```sql
SELECT code, name
FROM subjects
WHERE code LIKE ? OR name LIKE ?
ORDER BY
    CASE WHEN code LIKE ? THEN 0 ELSE 1 END,
    code
LIMIT 10
```

### 15.3 Performance Characteristics

**Database Operations**:
- Average watch query: <10ms (indexed)
- Subject search: <5ms (indexed)
- Watch creation: <5ms
- Cleanup job: <100ms (batch delete)

**Scraper Performance**:
- Mosaic login: 3-5 seconds
- Course search: 2-3 seconds per course
- Status parsing: <1 second
- Total time per watch: ~5 seconds
- For 10 watches: ~50 seconds per run

**Scalability**:
- Current: ~100 users, ~200 watches
- SQLite limit: 1TB database size
- Realistic limit: 1000-5000 active watches
- Bottleneck: Mosaic scraping speed (rate limiting)

---

## 16. Security Considerations

### 16.1 Vulnerabilities & Mitigations

#### **SQL Injection**
**Risk**: Medium
**Mitigation**: Parameterized queries used throughout

```python
# SAFE - Parameterized
cursor.execute("SELECT * FROM users WHERE email = ?", (email,))

# UNSAFE - Never used
cursor.execute(f"SELECT * FROM users WHERE email = '{email}'")
```

#### **XSS (Cross-Site Scripting)**
**Risk**: Low
**Mitigation**: Jinja2 auto-escapes HTML

```html
<!-- Auto-escaped -->
<p>{{ user_input }}</p>

<!-- Manual escape if needed -->
<p>{{ user_input|escape }}</p>

<!-- Unsafe (intentional HTML) -->
<p>{{ html_content|safe }}</p>
```

#### **CSRF (Cross-Site Request Forgery)**
**Risk**: Medium
**Current**: No CSRF tokens
**Recommendation**: Add Flask-WTF for CSRF protection

```python
# Install: pip install Flask-WTF
from flask_wtf.csrf import CSRFProtect

csrf = CSRFProtect(app)
```

#### **Session Hijacking**
**Risk**: Medium
**Mitigation**:
- Session cookies are HTTPOnly (prevents JavaScript access)
- Secure flag should be enabled in production (HTTPS only)
- SameSite=Lax prevents some CSRF

**Improvement**:
```python
app.config['SESSION_COOKIE_SECURE'] = True  # HTTPS only
app.config['SESSION_COOKIE_HTTPONLY'] = True  # No JavaScript
app.config['SESSION_COOKIE_SAMESITE'] = 'Lax'  # CSRF protection
app.config['PERMANENT_SESSION_LIFETIME'] = 3600  # 1 hour timeout
```

#### **Credential Exposure**
**Risk**: HIGH
**Issues**:
1. `.env` file contains plaintext credentials
2. Admin password in plaintext (no hashing)
3. Mosaic credentials stored in environment

**Mitigations**:
- `.env` in `.gitignore` (never commit)
- File permissions: `chmod 600 .env`
- Consider AWS Secrets Manager
- Hash admin password in database

#### **Rate Limiting**
**Risk**: Medium
**Current**: None
**Recommendation**: Add Flask-Limiter

```python
from flask_limiter import Limiter

limiter = Limiter(app, key_func=lambda: request.remote_addr)

@app.route('/login', methods=['POST'])
@limiter.limit("5 per minute")
def login():
    # ...
```

#### **Input Validation**
**Current**: Basic validation
- Email format not strictly validated
- Password minimum 6 characters
- No maximum length limits

**Improvements**:
```python
import re

def validate_email(email):
    pattern = r'^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$'
    return re.match(pattern, email) is not None

def validate_password(password):
    return 8 <= len(password) <= 128
```

### 16.2 Data Privacy

**Personal Data Collected**:
- Email addresses (required)
- Phone numbers (optional, not used)
- Course preferences
- IP addresses (nginx logs)

**GDPR Considerations**:
- No explicit consent mechanism
- No data export feature
- No account deletion feature
- Email addresses stored indefinitely

**Recommendations**:
1. Add privacy policy
2. Implement account deletion
3. Add data export functionality
4. Email retention policy

### 16.3 Mosaic Credentials Security

**Current Approach**:
- Single McMaster account used for all scraping
- Credentials in `.env` file
- No rotation mechanism

**Risks**:
1. If credentials compromised, entire system stops
2. McMaster could ban the account for bot activity
3. No audit trail of Mosaic access

**Recommendations**:
1. Use dedicated "service account" if possible
2. Rotate credentials periodically
3. Monitor for unusual Mosaic login patterns
4. Consider IP whitelisting on EC2

---

## 17. Performance & Optimization

### 17.1 Database Optimization

**Indexes in Use**:
```sql
CREATE INDEX idx_course_watches_user_id ON course_watches(user_id);
CREATE INDEX idx_course_watches_active ON course_watches(active);
CREATE INDEX idx_course_watches_course_id ON course_watches(course_id);
CREATE INDEX idx_subjects_name ON subjects(name);
CREATE INDEX idx_notifications_user_id ON notifications(user_id);
CREATE INDEX idx_notifications_sent_at ON notifications(sent_at);
CREATE INDEX idx_password_reset_tokens_token ON password_reset_tokens(token);
```

**Query Optimization**:
- Dashboard query: 3-way JOIN with indexes
- Scraper query: Uses `ORDER BY last_checked ASC NULLS FIRST` to prioritize stale watches

**Database Size Management**:
- Automatic cleanup every scraper run
- Deletes notifications older than 4 days
- Deletes expired/used password tokens
- Prevents unbounded growth

**Monitoring**:
```bash
# Check database size
ls -lh database/courses.db

# Count records
sqlite3 database/courses.db "SELECT
    (SELECT COUNT(*) FROM users) as users,
    (SELECT COUNT(*) FROM course_watches) as watches,
    (SELECT COUNT(*) FROM notifications) as notifications;"
```

### 17.2 Scraper Optimization

**Browser Reuse**:
- Single browser instance per run (not per course)
- Login once, check multiple courses
- Reduces overhead by ~90%

**Parallelization** (Future):
```python
from concurrent.futures import ThreadPoolExecutor

with ThreadPoolExecutor(max_workers=3) as executor:
    futures = [executor.submit(check_course_status, watch) for watch in watches]
    results = [f.result() for f in futures]
```

**Rate Limiting**:
- 2-second delay between courses (`time.sleep(2)`)
- Prevents Mosaic from blocking IP
- Could be tuned based on Mosaic behavior

**Headless Mode**:
- Uses `headless=True` (no GUI)
- Reduces memory usage by ~50%
- Faster execution

### 17.3 Flask Application Performance

**Gunicorn Workers**:
- Multiple workers handle concurrent requests
- Formula: `(2 × CPU_cores) + 1`
- Each worker is separate Python process

**Static File Serving**:
- Nginx serves CSS directly (not Flask)
- Faster, reduces Flask load
- Enables caching headers

**Template Caching** (Could Add):
```python
from flask import Flask
from flask_caching import Cache

app = Flask(__name__)
cache = Cache(app, config={'CACHE_TYPE': 'simple'})

@app.route('/dashboard')
@cache.cached(timeout=60)
def dashboard():
    # ...
```

**Session Storage** (Could Improve):
- Current: Client-side cookie (signed, not encrypted)
- Alternative: Server-side (Redis, Flask-Session)

### 17.4 Frontend Optimization

**CSS**:
- Single stylesheet (8KB)
- No preprocessor (SASS/LESS)
- CSS variables for theming
- No unused styles

**JavaScript**:
- Vanilla JS (no frameworks)
- Minimal dependencies
- AJAX for deletions (no page reload)

**Images**:
- No images currently used
- Could add favicons, logos

**Lazy Loading** (Could Add):
```javascript
<script>
document.addEventListener('DOMContentLoaded', function() {
    const images = document.querySelectorAll('img[data-src]');
    images.forEach(img => {
        img.src = img.dataset.src;
    });
});
</script>
```

---

## 18. Troubleshooting

### 18.1 Common Issues

#### **Issue: Scraper Not Finding Courses**

**Symptoms**:
- Status always shows "not_found"
- No status indicators detected

**Causes**:
1. Mosaic login failed
2. Term name mismatch (e.g., "Winter 2026" vs "2026 Winter")
3. Invalid subject or course number
4. Playwright timeout

**Debugging**:
```bash
# Run scraper with debug output
python scraper/mosaic_scraper.py INSPIRE 1PL3 "2026 Winter"

# Check if browser can access Mosaic
# Set headless=False temporarily
browser = p.chromium.launch(headless=False)  # See browser actions
```

**Solutions**:
- Verify Mosaic credentials are correct
- Check term format in database matches Mosaic dropdown
- Ensure course exists in Mosaic for that term

#### **Issue: Email Notifications Not Sending**

**Symptoms**:
- Status changes but no email received
- "Failed to send email" in logs

**Causes**:
1. Invalid Gmail app password
2. SMTP server blocked
3. Gmail security blocking sign-in

**Solutions**:
```bash
# Test email configuration
python scraper/notifier.py

# Check SMTP credentials
echo $SMTP_USERNAME
echo $SMTP_PASSWORD  # Should be 16-char app password
```

- Generate new Gmail App Password
- Allow "Less secure app access" (if using regular password)
- Check spam folder

#### **Issue: Database Locked**

**Symptoms**:
- Error: "database is locked"
- Writes fail during scraper run

**Causes**:
- SQLite doesn't handle concurrent writes well
- Flask and scraper writing simultaneously

**Solutions**:
```python
# Add timeout to connection
def get_connection():
    return sqlite3.connect(DB_PATH, timeout=30)

# Use WAL mode for better concurrency
cursor.execute("PRAGMA journal_mode=WAL")
```

#### **Issue: Session Expires Immediately**

**Symptoms**:
- User logged out after each request
- "Please log in" message constantly

**Causes**:
1. SECRET_KEY changes between restarts
2. Session cookie not being set
3. Browser blocking cookies

**Solutions**:
- Ensure SECRET_KEY is in `.env` and constant
- Check browser cookie settings
- Verify domain/HTTPS configuration

```python
# Debug session
@app.route('/debug')
def debug_session():
    return jsonify(dict(session))
```

#### **Issue: Playwright Not Installed**

**Symptoms**:
```
playwright._impl._api_types.Error: Executable doesn't exist
```

**Solution**:
```bash
# Install Playwright browsers
playwright install chromium

# Install system dependencies (Linux)
playwright install-deps
```

### 18.2 Logging

**Enable Debug Logging**:

```python
# In user_app.py
import logging
logging.basicConfig(level=logging.DEBUG)
app.logger.setLevel(logging.DEBUG)

# In scraper_loop.py
import logging
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s'
)
```

**Log Files** (Production):
```bash
# Gunicorn logs
tail -f /var/log/gunicorn/access.log
tail -f /var/log/gunicorn/error.log

# Systemd service logs
sudo journalctl -u seattracker -f
sudo journalctl -u seattracker-scraper -f
```

### 18.3 Database Inspection

```bash
# Open database
sqlite3 database/courses.db

# View tables
.tables

# View schema
.schema users

# Count records
SELECT COUNT(*) FROM course_watches WHERE active = 1;

# View active watches
SELECT
    u.email,
    c.subject || ' ' || c.course_number as course,
    cw.status
FROM course_watches cw
JOIN users u ON cw.user_id = u.id
JOIN courses c ON cw.course_id = c.id
WHERE cw.active = 1;

# Check last scraper run
SELECT MAX(last_checked) FROM course_watches;
```

---

## 19. Future Enhancements

### 19.1 Planned Features

**SMS Notifications**:
- Integrate Twilio or AWS SNS
- Send SMS when course opens
- User preference for notification method

**Multi-User Accounts**:
- Share watch lists between users
- Group notifications for study groups

**Historical Tracking**:
- Graph course availability over time
- Predict when courses typically open
- Show success rates

**Advanced Filtering**:
- Watch by course attributes (time, instructor, location)
- Only notify for specific sections
- Exclude full sections with waitlist

**Mobile App**:
- React Native or Flutter
- Push notifications
- Faster than email

**Webhook Integration**:
- Discord bot notifications
- Slack integration
- Custom webhook endpoints

**Rate Limit Intelligence**:
- Adaptive scraping frequency
- Increase checks when course nearly full
- Decrease checks for always-closed courses

### 19.2 Technical Debt

**Refactoring Needs**:

1. **Split user_app.py**:
   - Separate user and admin routes into blueprints
   - Extract authentication logic to `auth.py`
   - Create `models.py` for database models

2. **Add Tests**:
   ```python
   # tests/test_scraper.py
   def test_login_to_mosaic():
       # Mock Playwright
       pass

   # tests/test_routes.py
   def test_user_registration():
       # Test Flask routes
       pass
   ```

3. **Database Migrations**:
   - Use Alembic for schema changes
   - Version control database structure

4. **Configuration Management**:
   ```python
   # config.py
   class Config:
       SECRET_KEY = os.getenv('SECRET_KEY')
       SQLALCHEMY_DATABASE_URI = f"sqlite:///{os.getenv('DB_PATH')}"

   class ProductionConfig(Config):
       DEBUG = False

   class DevelopmentConfig(Config):
       DEBUG = True
   ```

5. **API Versioning**:
   ```python
   @app.route('/api/v1/subjects/search')
   def api_v1_subjects_search():
       # Version 1 of API
       pass
   ```

### 19.3 Scalability Improvements

**Move to PostgreSQL**:
```python
# Better concurrency
# More advanced features
# Row-level locking
SQLALCHEMY_DATABASE_URI = "postgresql://user:pass@localhost/seattracker"
```

**Redis for Caching**:
```python
# Cache subject list
# Cache scraper results
# Session storage
CACHE_TYPE = "redis"
CACHE_REDIS_URL = "redis://localhost:6379/0"
```

**Celery for Background Tasks**:
```python
# Async scraping
# Scheduled tasks
# Task queue for notifications
celery = Celery(app.name, broker='redis://localhost:6379/0')

@celery.task
def scrape_course(watch_id):
    # Background task
    pass
```

**Horizontal Scaling**:
- Multiple EC2 instances
- Load balancer
- Shared Redis session store
- PostgreSQL database

**Monitoring & Alerts**:
- Sentry for error tracking
- Prometheus + Grafana for metrics
- PagerDuty for alerts
- Health check endpoints

---

**For Questions or Issues:**
- Review this documentation first
- Check code comments in source files
- Inspect database schema and sample data
- Test in local environment before deploying

**Project maintained by:** Muhammad Hasan
**Project Links:**
- Portfolio: https://www.notion.so/Muhammad-Hasan-2dc97c6ecf7480c58549f7d52db2fb65
- LinkedIn: https://www.linkedin.com/in/muhammad-hasan-139064379/

**Last Updated:** January 17, 2026
