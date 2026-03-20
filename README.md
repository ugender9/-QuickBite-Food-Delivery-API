# QuickBite Food Delivery API

A complete FastAPI-based food delivery application with menu management, ordering, cart, search, filtering, pagination, and CRUD operations.

## 🚀 Quick Start

1. **Setup virtual environment & install dependencies:**
   ```
   python -m venv venv
   venv\Scripts\Activate.ps1  # Windows PowerShell
   pip install -r requirements.txt
   ```

2. **Run the development server:**
   ```
   uvicorn main:app --reload --host 0.0.0.0 --port 8000
   ```

3. **Access the API:**
   - Home: http://127.0.0.1:8000
   - **Interactive Docs:** http://127.0.0.1:8000/docs

## 📋 Features (Day 1-6 Complete)

### Menu Operations
- `GET /menu` - Full menu
- `GET /menu/{item_id}` - Get item details
- **Advanced:** Search (`/menu/search`), Sort (`/sort`), Filter (`/filter`), Paginate (`/page`), Browse (`/browse`)
- **CRUD:** POST/PUT/DELETE `/menu` & `/menu/{item_id}`

### Ordering System
- `POST /orders` - Place single order (with validation)
- `GET /orders` - View all orders
- **Cart:** Add/View/Remove/Checkout (`/cart/*`)

### Example Endpoints
```
GET /menu/filter?category=Pizza&max_price=300&is_available=true
GET /menu/browse?keyword=burger&page=1&limit=5
POST /cart/add?item_id=2&quantity=2
POST /cart/checkout (with customer details)
```

## 🛠️ Data Models
- Menu items: id, name, price, category, availability
- Orders: customer, item, quantity, total, delivery
- Cart checkout with grand total + delivery fee

## 📱 API Documentation
Full OpenAPI/Swagger UI at `/docs` - try endpoints live!

## Tech Stack
- **FastAPI** (async API framework)
- **Pydantic** (data validation)
- **Uvicorn** (ASGI server)

## Project Structure
```
Food Delivery App/
├── main.py          # All API routes & logic
├── requirements.txt # Dependencies
├── README.md        # This file!
└── venv/           # Python virtual env
```

**App is production-ready for learning/full-stack integration!** 🚀
