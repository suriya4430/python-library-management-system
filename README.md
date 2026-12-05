# Library Management System

A web-based Library Management System built with Python and Django. The application provides functionality for managing student records, book information, and book issue transactions.

## Features

- Add and manage student records
- Add and manage book information
- Issue books to registered students
- View book and student records
- Track book issue transactions

## Technology Stack

- **Backend:** Python, Django
- **Frontend:** HTML, CSS, JavaScript, Bootstrap
- **Database:** SQLite
- **Version Control:** Git and GitHub

## Project Structure

```text
python-library-management-system/
│
├── LMS/
│   ├── LMS/
│   ├── library/
│   └── manage.py
│
├── .gitignore
├── LICENSE
└── README.md
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/suriya4430/python-library-management-system.git
```

### 2. Navigate to the Django project

```bash
cd python-library-management-system/LMS
```

### 3. Create a virtual environment

```bash
python -m venv .venv
```

### 4. Activate the virtual environment (Windows PowerShell)

```powershell
.\.venv\Scripts\Activate.ps1
```

### 5. Install Django

```bash
python -m pip install "Django==5.2.20"
```

### 6. Apply database migrations

```bash
python manage.py migrate
```

### 7. Start the development server

```bash
python manage.py runserver
```

Open your browser and visit:

http://127.0.0.1:8000/

## Learning and Development

This repository is being used as a learning project to explore Django application structure, database operations, templates, and web application development. Further improvements and personal contributions will be documented as they are implemented.

## Original Project and Attribution

This repository is based on the original open-source project by **Agha Muqarib Khan**:

https://github.com/Agha-Muqarib/Library-Management-System

The original MIT License is retained in this repository. Please refer to the `LICENSE` file for licensing terms.

## Author

**Suriya**

- GitHub: https://github.com/suriya4430

---

⭐ If you find this project useful, feel free to explore the repository.
