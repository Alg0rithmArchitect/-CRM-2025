# 🎓 Student Management Web Application

A **Django-based web application** designed to manage multiple user roles and core academic operations.  
The project focuses on backend structure, authentication, modular routing, and a planned deployment workflow.

---

## 🚀 Features
- 🔐 Role-based access for different user types *(e.g., students, trainers, administrators, sales — in progress)*  
- 🧭 Modular URL routing for better structure  
- 🧩 Template inheritance for reusable UI components  
- 🧾 CRUD operations for core modules *(planned)*  
- ☁️ Git-based version control with planned deployment

---

## 🛠️ Tech Stack
- **Backend:** Django (Python)  
- **Frontend:** HTML, CSS  
- **Database:** SQLite  
- **Tools:** Git, GitHub

---

## 🧰 Getting Started

```bash
# Clone the repository
git clone https://github.com/Alg0rithmArchitect/-CRM-2025.git
cd -CRM-2025

# (Optional) Create and activate a virtual environment
python -m venv venv
venv\Scripts\activate  # Windows
# source venv/bin/activate  # Mac/Linux

# Run migrations
python manage.py makemigrations
python manage.py migrate

# Start the server
python manage.py runserver
