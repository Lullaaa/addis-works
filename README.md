# Addis Works

**A personal opportunity and application management platform.**

## Overview

Addis Works is a web application designed to help individuals organize and manage their job applications, internships, scholarships, fellowships, research opportunities, and other career-related opportunities.

The goal is to provide a centralized workspace where users can track opportunities, manage application progress, organize career documents, and eventually use AI assistance to prepare stronger, tailored applications.

## Planned Features

The project is being developed incrementally. The broader vision includes:

- **Opportunity Tracking:** Create, organize, update, and track opportunities throughout the application process.
- **Dashboard:** View application statistics, upcoming deadlines, active applications, and recent updates.
- **Search and Filtering:** Find opportunities using keywords, categories, statuses, and deadlines.
- **Application History:** Keep track of status changes and important application activities.
- **Career Profile:** Maintain reusable information about education, skills, experience, projects, and achievements.
- **Document Management:** Store and organize CVs, cover letters, certificates, and other application documents.
- **AI Application Assistant:** Help analyze opportunities and prepare tailored application materials using verified information from the user's career profile.

These are planned capabilities, not all currently implemented.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming language |
| Django | Web framework |
| SQLite | Development database |
| HTML, CSS, JavaScript | Frontend |
| Git and GitHub | Version control and source code management |

## Project Structure

```text
addis-works/
├── accounts/
│   ├── migrations/
│   ├── models.py
│   ├── managers.py
│   ├── apps.py
│   └── ...
├── opportunities/
│   ├── migrations/
│   ├── models.py
│   ├── apps.py
│   └── ...
├── config/
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
├── .venv/
├── .gitignore
├── manage.py
└── requirements.txt
```

### Django Apps

- `accounts`: Handles the custom user model and will contain account-related functionality.
- `opportunities`: Will contain opportunity management functionality.

## Getting Started

### Prerequisites

- Python 3.14 or compatible version
- Git

### 1. Clone the repository

```bash
git clone https://github.com/Lullaaa/addis-works.git
cd addis-works
```

### 2. Create a virtual environment

```bash
python3 -m venv .venv
```

### 3. Activate the virtual environment

**Linux/macOS:**

```bash
source .venv/bin/activate
```

### 4. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 5. Apply database migrations

```bash
python manage.py migrate
```

### 6. Run the development server

```bash
python manage.py runserver
```

Open `http://127.0.0.1:8000/` in your browser.

To access the Django admin interface, visit `http://127.0.0.1:8000/admin/`.

Create your own superuser if needed:

```bash
python manage.py createsuperuser
```

## Development Status

**Current Phase: Project Foundation and Environment Setup**

Completed:
- Django project initialized.
- Project structure established.
- Custom user model created using Django's `AbstractUser`.
- Email configured as the authentication identifier.
- Full name configured as a user field.
- Database migrations applied.
- Django admin configured and tested.
- Git repository initialized and connected to GitHub.
- Python dependencies documented in `requirements.txt`.

Upcoming:
- Finalize project configuration.
- Implement secure user registration and authentication.
- Build the core opportunity management functionality.

## Project Philosophy

Addis Works is being developed with the following principles:

- **Privacy first:** Users should only be able to access their own private information and records.
- **User control:** Users should remain in control of their applications and documents.
- **Accuracy:** AI-generated content must be grounded in verified user information and must not fabricate qualifications or experience.
- **Maintainability:** Build a clear, modular architecture without unnecessary complexity.
- **Incremental development:** Prioritize understanding, testing, and building reliable foundations before expanding functionality.

---

*Addis Works is currently under active development.*