# 📦 Sathvik Trac – Product Management System

A full-stack Product Management and Inventory Tracking application built using **React, FastAPI, SQLAlchemy, and PostgreSQL**.

Telusko Trac helps users manage product inventory efficiently with features to add, view, update, delete, and search products through a clean and responsive interface.

## 🚀 Project Overview

Telusko Trac is designed to simplify inventory management by connecting a React frontend with a FastAPI backend and a PostgreSQL relational database.

The application follows a client-server architecture where the frontend communicates with backend REST APIs, while SQLAlchemy handles database operations.

## ✨ Features

- **Add Products:** Create new products with ID, name, description, price, and quantity.
- **View Products:** Display all available products from the database.
- **Update Products:** Modify existing product information.
- **Delete Products:** Remove products from inventory.
- **Search Products:** Search products by ID, name, or description.
- **Inventory Tracking:** Monitor product quantities.
- **Database Integration:** Store and retrieve product information using PostgreSQL.
- **REST API:** Backend APIs developed using FastAPI.
- **Interactive UI:** Responsive React-based user interface.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| JavaScript | Application logic |
| Axios | HTTP requests |
| CSS | UI styling |
| Python | Backend programming |
| FastAPI | REST API development |
| SQLAlchemy | ORM and database operations |
| PostgreSQL | Relational database |
| Uvicorn | ASGI server |
| Git & GitHub | Version control |
| Render | Deployment |

## 🏗️ Project Architecture

```text
                 USER
                   |
                   v
          REACT FRONTEND
                   |
                AXIOS
                   |
                   v
          FASTAPI BACKEND
                   |
              SQLALCHEMY
                   |
                   v
            POSTGRESQL DB
                   |
                   v
             PRODUCT DATA
```

## 📁 Project Structure

```text
fastapi_project/
│
├── backend/
│   ├── main.py
│   ├── database.py
│   ├── db_model.py
│   ├── models.py
│   ├── get.py
│   ├── post.py
│   ├── requirements.txt
│   └── .env
│
├── frontend/
│   ├── src/
│   │   ├── App.js
│   │   └── ...
│   ├── public/
│   ├── package.json
│   └── ...
│
├── .gitignore
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/sathvikakul2411/fastapi_project.git
```

```bash
cd fastapi_project
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate the environment on Windows:

```powershell
.venv\Scripts\activate
```

Install dependencies:

```bash
pip install fastapi uvicorn sqlalchemy psycopg2-binary python-dotenv
```

### 3. PostgreSQL Configuration

Create a PostgreSQL database and configure your database connection using an environment variable.

Example `.env`:

```env
DATABASE_URL=postgresql://postgres:YOUR_PASSWORD@localhost:5432/fastapi_db
```

Never upload your actual database password or `.env` file to GitHub.

### 4. Run FastAPI Backend

```bash
uvicorn main:app --reload
```

Backend URL:

```text
http://127.0.0.1:8000
```

Interactive API documentation:

```text
http://127.0.0.1:8000/docs
```

### 5. Frontend Setup

Open another terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the React development server:

```bash
npm start
```

If your project uses Vite instead, run:

```bash
npm run dev
```

## 🔗 API Endpoints

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Check API status |
| GET | `/products` | Retrieve all products |
| GET | `/products/{id}` | Retrieve a product by ID |
| POST | `/products` | Add a new product |
| PUT | `/products/{id}` | Update a product |
| DELETE | `/products/{id}` | Delete a product |

## 📋 Product Data Model

Each product contains the following attributes:

| Field | Data Type | Description |
|---|---|---|
| id | Integer | Unique product ID |
| name | String | Product name |
| description | String | Product description |
| price | Float | Product price |
| quantity | Integer | Available stock |

## 🗄️ Database Integration

PostgreSQL is used to store product information permanently.

SQLAlchemy ORM provides communication between FastAPI and PostgreSQL.

The database tables are created using SQLAlchemy metadata:

```python
db_model.Base.metadata.create_all(bind=engine)
```

## 🌐 Deployment

The application is intended to be deployed using Render.

- **Frontend:** Render Static Site
- **Backend:** Render Web Service
- **Database:** Render PostgreSQL

Environment variables are configured separately for production.

## 🎯 Learning Outcomes

Through this project, I gained practical experience in:

- Building REST APIs using FastAPI.
- Understanding SQLAlchemy ORM.
- Connecting Python applications with PostgreSQL.
- Implementing CRUD operations.
- Integrating React frontend with FastAPI backend.
- Handling HTTP requests using Axios.
- Understanding full-stack application architecture.
- Preparing applications for cloud deployment.

## 👨‍💻 Developer

**Sathvik Akula**

B.Tech – Computer Science and Engineering

GitHub: [@sathvikakul2411](https://github.com/sathvikakul2411)

---

⭐ If you find this project useful, consider giving it a star!