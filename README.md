# 🌐 Optical Fiber Mapping - Backend (Django REST)

[![Python](https://img.shields.io/badge/python-3.10+-blue)](https://www.python.org/)
[![Django](https://img.shields.io/badge/django-4.x-brightgreen)](https://www.djangoproject.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Build Status](https://img.shields.io/github/actions/workflow/status/corusinfo-tech/fiberonix-backend/ci.yml?branch=main)](https://github.com/corusinfo-tech/fiberonix-backend/actions)
[![Issues](https://img.shields.io/github/issues/corusinfo-tech/fiberonix-backend)](https://github.com/corusinfo-tech/fiberonix-backend/issues)

> Advanced-level Django REST backend for real-time optical fiber infrastructure visualization and management for ISPs and enterprise networks.

---

## 🧠 Project Overview

The Optical Fiber Mapping Backend provides:

- 🏢 Multi-company (ISP) data management with isolated access  
- 👥 Staff roles: Admin, Engineer, Field, Support  
- 🔌 Network infrastructure objects: Switches, Couplers, Splitters, Junctions  
- 📍 Real-time customer endpoint tracing and fiber path visualization  
- 🧵 Connectivity and route mapping between network devices and endpoints  

This system allows ISPs and enterprise networks to manage, visualize, and trace their fiber network infrastructure efficiently.

---

## 🚀 Features

- 🔐 JWT-based authentication for all users  
- 🏢 Company-wise data isolation  
- 🔄 Fiber network object mapping (Switches, Couplers, Splitters, Junctions)  
- 📍 Trace customer endpoints to final connections  
- ⚙️ Role-based access control  
- 🌍 Multi-language ready  
- 📑 Auto-generated Swagger/OpenAPI docs  
- 🧪 Supports unit testing and Postman API tests  

---

## 💻 Tech Stack

| Layer          | Technology                           |
|----------------|-------------------------------------|
| Backend        | Python, Django, Django REST Framework |
| Database       | PostgreSQL                           |
| Authentication | JWT (`SimpleJWT`)                    |
| API Tools      | DRF Filters, Pagination, Caching     |
| Deployment     | Docker + Gunicorn / Nginx (Optional)|
| Dev Tools      | Postman, Insomnia, pgAdmin           |

---

## 🧱 Project Structure

```
opticalfiber/
│── .env # Environment variables
│── .gitignore
│── manage.py
│── README.md
│── requirements.txt
│── customer_app/ # Customer management APIs
│── junction_app/ # Junction / node management
│── map_app/ # Fiber network visualization & mapping
│── media/ # Uploaded images and files
│── networkdevice_app/ # Switches, couplers, splitters
│── office/ # Company/office management
│── opticalfiber/ # Django project settings, urls, wsgi/asgi
│── opticalfiber_app/ # Core utilities
│── payment_app/ # Payment gateway integration
│── route_app/ # Fiber route management APIs
│── static/ # Static assets
│── staticfiles/ # Collected static assets for deployment
```

---

## 🧪 Installation Guide

### 1️⃣ Clone the repository

```bash
git clone https://github.com/corusinfo-tech/fiberonix-backend.git
cd fiberonix-backend

```
### 2️⃣ Setup virtual environment
```
python -m venv venv
# Windows
venv\Scripts\activate
# Linux / Mac
source venv/bin/activate
```
### 3️⃣ Install dependencies
```
pip install -r requirements.txt
```

### 4️⃣ Configure Environment Variables

Create a .env file in the root:
```
DEBUG=True
SECRET_KEY=your_secret_key
DB_NAME=fiberonix_db
DB_USER=postgres
DB_PASSWORD=postgres_password
DB_HOST=localhost
DB_PORT=5432
```

### 5️⃣ Apply migrations
```
python manage.py migrate
```

### 6️⃣ Create superuser
```
python manage.py createsuperuser
```

### 7️⃣ Run the server
```
python manage.py runserver
```
Access at http://127.0.0.1:8000/.

## ⚡ API Documentation

Swagger UI: http://127.0.0.1:8000/swagger/

Redoc: http://127.0.0.1:8000/redoc/

Note: All endpoints are JWT-protected. Use login endpoint to generate token.



