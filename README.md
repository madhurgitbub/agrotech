# 🌱 AgroTECH — Smart Agricultural Service & Machinery Platform

> **Empowering Farmers with Easy Access to Agricultural Machinery & Services**

AgroTECH is a modern **bilingual (English + Hindi) agricultural platform** designed to connect **Farmers, Agricultural Service Providers, and Administrators** on a single digital platform.

The platform helps farmers discover agricultural machinery and services, submit service requests, track bookings, and receive important alerts. Service providers can manage their machinery and service listings, while administrators can monitor and manage the complete platform.

---

## 🎯 Problem Statement

Many farmers face difficulties in accessing expensive agricultural machinery and finding reliable agricultural service providers.

AgroTECH addresses this problem by providing a centralized platform where:

* 🌾 Farmers can find required agricultural machinery and services.
* 🚜 Service providers can list and manage their equipment.
* 📋 Farmers can send service requests and track their status.
* 🔔 Users can receive notifications and alerts.
* 🛡️ Administrators can manage users, services and platform activities.
* 🌐 Users can interact with the platform in **Hindi or English**.

---

## ✨ Key Features

### 🌾 Farmer Module

* Browse agricultural machinery and services
* Search and filter available services
* Submit machinery/service requests
* Track request and booking status
* View purchase/service history
* Receive notifications and alerts
* Hindi & English language support
* Responsive dashboard

### 🚜 Service Provider Module

* Provider dashboard
* Add new machinery/services
* Edit existing services
* Delete service listings
* Activate/deactivate services
* View incoming farmer requests
* Accept or reject requests
* Mark services as completed
* Manage service information

### 🛡️ Admin Module

* Secure administrator login
* Manage farmers
* Manage service providers
* Monitor agricultural services
* Moderate service listings
* Manage complaints
* Send system-wide alerts
* View platform statistics and analytics

---

## 🌐 Bilingual Support

AgroTECH supports:

* 🇮🇳 **Hindi (हिंदी)**
* 🇬🇧 **English**

Users can switch between languages directly from the interface without reloading the page.

Language preference is stored using browser `localStorage`.

---

## 🔐 Authentication & Security

The platform uses role-based authentication and authorization.

### Supported Roles

```text
Farmer
   ↓
Browse → Request → Track → Complete

Service Provider
   ↓
List Services → Receive Request → Accept/Reject → Complete

Admin
   ↓
Manage Users → Manage Services → Alerts → Analytics
```

Authentication is implemented using:

* JWT Authentication
* Password hashing
* Role-based access control
* Protected API endpoints
* Environment-based configuration

---

## 🏗️ System Architecture

```text
                    ┌─────────────────────┐
                    │      AgroTECH       │
                    │    Web Platform     │
                    └──────────┬──────────┘
                               │
                 ┌─────────────┴─────────────┐
                 │                           │
          ┌──────▼──────┐             ┌──────▼──────┐
          │  Frontend   │             │   Backend   │
          │ HTML/CSS/JS │◄───────────►│   FastAPI   │
          └─────────────┘             └──────┬──────┘
                                             │
                                      ┌──────▼──────┐
                                      │ SQLAlchemy  │
                                      │     ORM     │
                                      └──────┬──────┘
                                             │
                                  ┌──────────▼──────────┐
                                  │ PostgreSQL / SQLite │
                                  └─────────────────────┘
```

---

## 🛠️ Technology Stack

### Frontend

* HTML5
* CSS3
* JavaScript ES6+
* Responsive UI
* Bilingual i18n system
* LocalStorage

### Backend

* Python
* FastAPI
* Uvicorn
* SQLAlchemy
* Alembic
* JWT Authentication

### Database

* PostgreSQL
* SQLite

### Development Tools

* Git
* GitHub
* VS Code
* REST APIs

---

## 📂 Project Structure

```text
Agrotech_Mits/
│
├── assets/
│   └── images/
│       ├── combine_harvester.jpg
│       ├── drone_spraying.jpg
│       ├── farmer_portrait.jpg
│       ├── farmer_provider_handshake.jpg
│       ├── farmer_smart_tech.jpg
│       ├── hero_smart_farming.jpg
│       ├── provider_sahyogi.jpg
│       ├── smart_irrigation.jpg
│       └── tractor_ploughing.jpg
│
├── backend/
│   ├── alembic/
│   ├── database/
│   ├── models/
│   │   ├── alert.py
│   │   ├── complaint.py
│   │   ├── notification.py
│   │   ├── registration_otp.py
│   │   ├── service.py
│   │   ├── service_request.py
│   │   └── user.py
│   │
│   ├── main.py
│   └── run_backend.bat
│
├── pages/
│   ├── home.html
│   ├── search.html
│   ├── my_purchase.html
│   ├── notifications.html
│   ├── provider-dashboard.html
│   ├── provider-services.html
│   ├── provider-requests.html
│   ├── admin-panel.html
│   └── admin-login.html
│
├── README.md
├── RUN_PROJECT.md
├── alembic.ini
└── requirements.txt
```

---

## 🚀 Installation & Setup

### 1. Clone Repository

```bash
git clone https://github.com/madhurgitbub/Agrotech_Mits.git

cd Agrotech_Mits
```

### 2. Create Virtual Environment

```bash
python -m venv venv
```

### 3. Activate Virtual Environment

#### Windows

```bash
venv\Scripts\activate
```

#### Linux / macOS

```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure Environment Variables

Create a `.env` file:

```env
DATABASE_URL=sqlite:///./agrotech.db
SECRET_KEY=your_secret_key
```

For PostgreSQL:

```env
DATABASE_URL=postgresql://username:password@localhost/agrotech
SECRET_KEY=your_secret_key
```

### 6. Run Database Migration

```bash
alembic upgrade head
```

### 7. Start Backend

```bash
cd backend

uvicorn main:app --reload --port 8000
```

Backend will be available at:

```text
http://127.0.0.1:8000
```

### 8. API Documentation

FastAPI automatically provides interactive API documentation:

```text
http://127.0.0.1:8000/docs
```

Alternative documentation:

```text
http://127.0.0.1:8000/redoc
```

---

## 🔑 User Roles

| Role                | Main Capabilities                                        |
| ------------------- | -------------------------------------------------------- |
| 🌾 Farmer           | Search services, request machinery, track bookings       |
| 🚜 Service Provider | Manage machinery, services and farmer requests           |
| 🛡️ Admin           | Manage users, services, complaints, alerts and analytics |

---

## 🔄 Service Request Workflow

```text
Farmer
  │
  ▼
Search Machinery / Service
  │
  ▼
Send Service Request
  │
  ▼
Service Provider Receives Request
  │
  ├── Reject ──► Request Rejected
  │
  └── Accept
         │
         ▼
     Service Started
         │
         ▼
     Service Completed
         │
         ▼
      Farmer History
```

---

## 📊 Database Models

The backend contains models for important platform entities including:

* 👤 Users
* 🚜 Services
* 📋 Service Requests
* 🔔 Notifications
* 📢 Alerts
* ⚠️ Complaints
* 🔐 Registration OTP

Database migrations are managed using **Alembic**.

---

## 📱 Responsive Design

AgroTECH is designed to work across:

* 📱 Mobile
* 📲 Tablet
* 💻 Laptop
* 🖥️ Desktop

The interface adapts to different screen sizes while maintaining a simple farmer-friendly experience.

---

## 🌾 Future Enhancements

The platform can be extended with:

* 🤖 AI-based crop recommendations
* 🌦️ Weather forecasting
* 💰 Live Mandi prices
* 🛰️ Satellite-based crop monitoring
* 🌱 Crop disease detection
* 📍 GPS-based nearby machinery discovery
* 💳 Online payments
* ⭐ Farmer/provider ratings
* 📊 Advanced analytics
* 📲 Progressive Web App
* 🔔 Real-time notifications
* 🗺️ Location-based service matching

---

## 🏆 Project Purpose

AgroTECH aims to create a **digital bridge between farmers and agricultural service providers**, reducing the difficulty of accessing machinery and agricultural services.

The project focuses on:

> **Accessibility • Transparency • Technology • Rural Empowerment**

---

## 👨‍💻 Contributors

Developed as an agricultural technology project for **MITS / Hackathon Project**.

### Team

* **Madhur Pratap Singh**
* **Madhur Sharma**
* **Jyoti Bairagi**
* **Atharva Parsai**

---

## 📜 License

This project is currently provided for educational and project-development purposes.

---

## ⭐ Support

If you find this project useful, consider giving the repository a ⭐ on GitHub.

**AgroTECH — Technology for Better Farming 🌱🚜**

