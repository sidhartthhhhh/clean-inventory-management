<div align="center">
  <h1>📦 Inventory Management System</h1>
  <p>A scalable, full-stack Django application for inventory, billing, and business process automation.</p>

  <img src="https://img.shields.io/badge/Python-3.10-blue?logo=python" />
  <img src="https://img.shields.io/badge/Django-5.1-green?logo=django" />
  <img src="https://img.shields.io/badge/License-MIT-lightgrey" />
</div>

---

## 📝 Overview

A full-featured Django inventory and billing system designed for small to medium-sized businesses. This app tracks products, customers, sales, invoices, and inventory in real-time with a modern UI, role-based access control, and built-in admin features.

---

## 🚀 Features

- 🔐 Admin & Staff user roles
- 📦 Manage products, stock, suppliers, and customers
- 🧾 Generate invoices and sales reports
- 📊 Dashboard analytics
- 📥 Image uploads with automatic optimization
- ⚡ Responsive UI with AJAX for dynamic behavior
- ✅ Unit-test ready and modular code

---

## 🛠️ Tech Stack

- **Backend**: Django 5.1, SQLite3
- **Frontend**: HTML5, Bootstrap 5, JavaScript
- **Authentication**: Django’s built-in user system
- **Libraries**: `django-crispy-forms`, `django-imagekit`, `phonenumber-field`

---

## ⚙️ Installation & Setup

> This setup works for both **Windows**, **Linux**, and **macOS**.

```bash
# 1. Clone the repository
git clone https://github.com/sidhartthhhhh/clean-inventory-management.git
cd clean-inventory-management

# 2. Set up virtual environment
# Windows:
python -m venv venv && venv\Scripts\activate

# Linux/macOS:
python3 -m venv venv && source venv/bin/activate

pip install -r requirements.txt
export DEBUG=1                # Windows: set DEBUG=1
python manage.py migrate
#Create a superuser (optional but recommended)
python manage.py createsuperuser
python manage.py runserver
```
