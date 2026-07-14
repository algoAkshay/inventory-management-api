# 📦 Inventory Management API

A RESTful API for inventory management, built with Django and Django REST Framework. Manage items, categories, suppliers, and stock levels — with authentication, role-based access, and real-time low-stock alerts.

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Django](https://img.shields.io/badge/Django-REST%20Framework-092E20?logo=django)
![License](https://img.shields.io/badge/License-MIT-green)

---

## ✨ Features

- 🔐 **JWT Authentication** — secure token-based login and session handling
- 📋 **Inventory Item Management** — full CRUD for items
- 🗂️ **Category Management** — organize items into customizable categories
- 📊 **Inventory Tracking** — detailed logs of every quantity change
- 🔍 **Filtering & Search** — by category, price range, stock level, and more
- 📄 **Pagination** — efficient handling of large datasets
- 🚦 **Real-Time Stock Status** — "In Stock", "Low Stock", "Out of Stock"
- 👥 **Role-Based Access Control** — staff manage all items; regular users manage their own
- 📧 **Low Stock Alerts** — automatic email notifications below threshold
- 📚 **Interactive API Docs** — Swagger & ReDoc built in

---

## 🛠️ Tech Stack

| Layer          | Technology                          |
|----------------|--------------------------------------|
| Backend        | Django, Django REST Framework       |
| Database       | PostgreSQL                          |
| Auth           | DRF SimpleJWT                       |
| API Docs       | drf-yasg (Swagger / ReDoc)          |

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/algoAkshay/inventory-management-api.git
cd inventory-management-api
```

### 2. Create and activate a virtual environment

```bash
python3 -m venv venv
source venv/bin/activate      # On Windows: venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Apply database migrations

```bash
python manage.py migrate
```

### 5. Create a superuser (optional)

```bash
python manage.py createsuperuser
```

### 6. Run the development server

```bash
python manage.py runserver
```

---

## 📡 API Endpoints

### Authentication
| Action | Endpoint | Method |
|---|---|---|
| Register User | `/api/inventory/users/` | POST |
| Obtain JWT Token | `/api/token/` | POST |
| Refresh JWT Token | `/api/token/refresh/` | POST |
| Login User | `/api/inventory/users/login/` | POST |
| User Profile | `/api/inventory/users/me/` | GET |
| Logout User | `/api/inventory/users/logout/` | POST |

### Inventory Items
| Action | Endpoint | Method |
|---|---|---|
| List Items | `/api/inventory/items/` | GET |
| Create Item | `/api/inventory/items/` | POST |
| Retrieve Item | `/api/inventory/items/{id}/` | GET |
| Update Item | `/api/inventory/items/{id}/` | PUT |
| Delete Item | `/api/inventory/items/{id}/` | DELETE |
| Stock Level (all) | `/api/inventory/items/level/` | GET |
| Stock Level (single item) | `/api/inventory/items/{id}/level/` | GET |
| Adjust Quantity | `/api/inventory/items/{id}/adjust_quantity/` | POST |
| Low Stock Items | `/api/inventory/items/low-stock/` | GET |

### Categories
| Action | Endpoint | Method |
|---|---|---|
| List Categories | `/api/inventory/categories/` | GET |
| Create Category | `/api/inventory/categories/` | POST |
| Retrieve Category | `/api/inventory/categories/{id}/` | GET |
| Update Category | `/api/inventory/categories/{id}/` | PUT |
| Delete Category | `/api/inventory/categories/{id}/` | DELETE |
| Search Categories | `/api/inventory/categories/search={name}/` | GET |

### Inventory Logs
| Action | Endpoint | Method |
|---|---|---|
| List Logs | `/api/inventory/logs/` | GET |
| Item Logs | `/api/inventory/logs/{id}/item/` | GET |

### Suppliers
| Action | Endpoint | Method |
|---|---|---|
| List Suppliers | `/api/inventory/suppliers/` | GET |
| Create Supplier | `/api/inventory/suppliers/` | POST |
| Retrieve Supplier | `/api/inventory/suppliers/{id}/` | GET |
| Update Supplier | `/api/inventory/suppliers/{id}/` | PUT |
| Delete Supplier | `/api/inventory/suppliers/{id}/` | DELETE |

### Inventory Item Suppliers
| Action | Endpoint | Method |
|---|---|---|
| List | `/api/inventory/item-suppliers/` | GET |
| Create | `/api/inventory/item-suppliers/` | POST |
| Retrieve | `/api/inventory/item-suppliers/{id}/` | GET |
| Update | `/api/inventory/item-suppliers/{id}/` | PUT |
| Delete | `/api/inventory/item-suppliers/{id}/` | DELETE |

---

## 📖 Documentation

Interactive API docs are available via **Swagger** (`/swagger/`) and **ReDoc** (`/redoc/`) once the server is running.


