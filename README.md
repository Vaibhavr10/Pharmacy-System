# Pharmacy-System
# 💊 Pharmacy Management System

A simple **Pharmacy Management System** built using **Django** that helps manage drugs, companies, suppliers, and sales in a pharmacy.  
This project demonstrates CRUD operations, relational models, and Django’s **MVT (Model–View–Template)** architecture.

---

## 🚀 Features
- Add and manage **Drugs** with details such as quantity, price, and expiry.
- Maintain **Company** details for drug suppliers.
- Record **Sales** and automatically update inventory.
- View **Sales History** with timestamps.
- Check for **Drugs Nearing Expiry**.
- Django **Admin Panel** integration for easy management.

---

## 🛠️ Tech Stack
- **Backend**: Django (Python)
- **Frontend**: HTML, CSS (Django Templates)
- **Database**: SQLite (default, can be changed to PostgreSQL/MySQL)
- **Other**: Django ORM, CSRF Protection, Bootstrap (optional for UI)

---

## 📂 Project Structure
pharmacy_management/ # Main Django project
│
├── inventory/ # Core app
│ ├── migrations/ # Database migrations
│ ├── templates/ # HTML templates
│ │ └── inventory/
│ │ ├── add_drug.html
│ │ ├── add_company.html
│ │ ├── view_inventory.html
│ │ ├── record_sale.html
│ │ ├── sales_history.html
│ │ ├── expiry_list.html
│ │ └── home.html
│ ├── admin.py # Admin panel configurations
│ ├── forms.py # Django forms
│ ├── models.py # Database models
│ ├── urls.py # App-level URLs
│ └── views.py # Business logic
│
├── pharmacy_management/ # Project-level config
│ ├── settings.py # Project settings
│ ├── urls.py # Root URL routing
│ └── wsgi.py/asgi.py # Deployment files
│
└── manage.py # Django management script


---

## ⚙️ Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/pharmacy-management-system.git
   cd pharmacy-management-system
Create a virtual environment

python -m venv venv
source venv/bin/activate     # On Linux/Mac
venv\Scripts\activate        # On Windows
Install dependencies


pip install -r requirements.txt
Apply migrations

python manage.py migrate
Create superuser (for admin panel)

python manage.py createsuperuser
Run the server

python manage.py runserver
Access the app

Web App: http://127.0.0.1:8000/

Admin Panel: http://127.0.0.1:8000/admin/

🧑‍💻 Models Overview
Company → Stores supplier/company info.

Drugs → Details of medicines (linked to company).

Sales → Records each sale and updates drug quantity.

HistorySales → Tracks sales history.

Expiry → Keeps track of drugs nearing expiry.

