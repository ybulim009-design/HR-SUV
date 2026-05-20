# HR-SUV API Dokumentatsiyasi

## 🔗 Base URL
```
http://localhost:5000/api
```

## 📋 Authentication

Barcha protected endpoints uchun JWT token kerak bo'ladi.

### Header Format
```
Authorization: Bearer <token>
```

---

## 🔐 Authentication Endpoints

### 1. Register (Ro'yxatdan o'tish)
**POST** `/auth/register`

Request:
```json
{
  "username": "user123",
  "email": "user@example.com",
  "password": "password123",
  "role": "employee"
}
```

Response (Success):
```json
{
  "id": 1,
  "username": "user123",
  "email": "user@example.com",
  "role": "employee",
  "token": "eyJhbGc...",
  "refreshToken": "eyJhbGc..."
}
```

---

### 2. Login (Kirish)
**POST** `/auth/login`

Request:
```json
{
  "email": "admin@example.com",
  "password": "password123"
}
```

Response (Success):
```json
{
  "id": 1,
  "username": "admin",
  "email": "admin@example.com",
  "role": "admin",
  "token": "eyJhbGc...",
  "refreshToken": "eyJhbGc..."
}
```

---

## 👥 Employee Endpoints

### 1. Get All Employees (Barcha xodimlarni olish)
**GET** `/employees`

Query Parameters:
- `page`: Sahifa raqami (default: 1)
- `limit`: Bir sahifada qancha (default: 10)
- `department_id`: Bo'lim bo'yicha filtrlash
- `status`: Status bo'yicha filtrlash (active, inactive, retired)

Response:
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "first_name": "Alisher",
      "last_name": "Abdullayev",
      "email": "alisher@example.com",
      "phone": "+998991234567",
      "position": "Muhandis",
      "department_id": 1,
      "hire_date": "2020-01-15",
      "birth_date": "1990-05-20",
      "passport_number": "AA1234567",
      "status": "active",
      "created_at": "2020-01-15T10:00:00Z",
      "updated_at": "2020-01-15T10:00:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 10,
    "total": 5,
    "pages": 1
  }
}
```

---

### 2. Get Single Employee (Bitta xodimni olish)
**GET** `/employees/:id`

Response:
```json
{
  "success": true,
  "data": {
    "id": 1,
    "first_name": "Alisher",
    "last_name": "Abdullayev",
    "email": "alisher@example.com",
    "phone": "+998991234567",
    "position": "Muhandis",
    "department_id": 1,
    "hire_date": "2020-01-15",
    "birth_date": "1990-05-20",
    "passport_number": "AA1234567",
    "status": "active",
    "salary": [
      {
        "id": 1,
        "amount": 5000000,
        "currency": "UZS",
        "start_date": "2023-01-01",
        "end_date": null
      }
    ],
    "created_at": "2020-01-15T10:00:00Z",
    "updated_at": "2020-01-15T10:00:00Z"
  }
}
```

---

### 3. Create Employee (Xodim qo'shish)
**POST** `/employees`

Request:
```json
{
  "first_name": "Alisher",
  "last_name": "Abdullayev",
  "email": "alisher@example.com",
  "phone": "+998991234567",
  "position": "Muhandis",
  "department_id": 1,
  "hire_date": "2020-01-15",
  "birth_date": "1990-05-20",
  "passport_number": "AA1234567",
  "status": "active"
}
```

Response:
```json
{
  "success": true,
  "message": "Xodim muvaffaqiyatli qo'shildi",
  "data": {
    "id": 5,
    "first_name": "Alisher",
    "last_name": "Abdullayev",
    "email": "alisher@example.com",
    "phone": "+998991234567",
    "position": "Muhandis",
    "department_id": 1,
    "hire_date": "2020-01-15",
    "birth_date": "1990-05-20",
    "passport_number": "AA1234567",
    "status": "active",
    "created_at": "2026-05-20T10:00:00Z"
  }
}
```

---

### 4. Update Employee (Xodimni tahrirlash)
**PUT** `/employees/:id`

Request (Barcha field ixtiyoriy):
```json
{
  "first_name": "Alisher",
  "position": "Senior Muhandis",
  "status": "inactive"
}
```

Response:
```json
{
  "success": true,
  "message": "Xodim muvaffaqiyatli yangilandi",
  "data": {
    "id": 5,
    "first_name": "Alisher",
    "last_name": "Abdullayev",
    "position": "Senior Muhandis",
    "status": "inactive",
    "updated_at": "2026-05-20T10:00:00Z"
  }
}
```

---

### 5. Delete Employee (Xodimni o'chirish)
**DELETE** `/employees/:id`

Response:
```json
{
  "success": true,
  "message": "Xodim muvaffaqiyatli o'chirildi"
}
```

---

## 🏢 Department Endpoints

### 1. Get All Departments
**GET** `/departments`

Response:
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "name": "IT Bo'lim",
      "description": "Axborot texnologiyalari bo'lim",
      "created_at": "2020-01-15T10:00:00Z"
    }
  ]
}
```

---

### 2. Create Department
**POST** `/departments`

Request:
```json
{
  "name": "Buxgalteriya",
  "description": "Moliyaviy hisobotlar"
}
```

---

### 3. Update Department
**PUT** `/departments/:id`

---

### 4. Delete Department
**DELETE** `/departments/:id`

---

## 💰 Salary Endpoints

### 1. Get All Salaries
**GET** `/salary`

Response:
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "employee_id": 1,
      "amount": 5000000,
      "currency": "UZS",
      "start_date": "2023-01-01",
      "end_date": null,
      "created_at": "2023-01-01T10:00:00Z"
    }
  ]
}
```

---

### 2. Get Employee Salary
**GET** `/salary/:employee_id`

---

### 3. Add Salary
**POST** `/salary`

Request:
```json
{
  "employee_id": 1,
  "amount": 5000000,
  "currency": "UZS",
  "start_date": "2023-01-01"
}
```

---

### 4. Update Salary
**PUT** `/salary/:id`

---

### 5. Delete Salary
**DELETE** `/salary/:id`

---

## 📅 Pension Endpoints

### 1. Get All Pensions
**GET** `/pension`

Response:
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "employee_id": 1,
      "pension_date": "2025-05-20",
      "pension_amount": 2500000,
      "status": "approved",
      "notes": "30 yil ish tapribasi bilan",
      "created_at": "2025-05-20T10:00:00Z"
    }
  ]
}
```

---

### 2. Create Pension
**POST** `/pension`

Request:
```json
{
  "employee_id": 1,
  "pension_date": "2025-05-20",
  "pension_amount": 2500000,
  "status": "pending",
  "notes": "30 yil ish tapribasi bilan"
}
```

---

### 3. Update Pension
**PUT** `/pension/:id`

---

### 4. Delete Pension
**DELETE** `/pension/:id`

---

## ❌ Error Responses

### 400 - Bad Request
```json
{
  "success": false,
  "message": "Ma'lumotlar noto'g'ri",
  "errors": {
    "email": "Email noto'g'ri formatda"
  }
}
```

### 401 - Unauthorized
```json
{
  "success": false,
  "message": "Autentifikatsiya kerak"
}
```

### 403 - Forbidden
```json
{
  "success": false,
  "message": "Sizda bu amalni bajarish uchun ruxsat yo'q"
}
```

### 404 - Not Found
```json
{
  "success": false,
  "message": "Izlangan resursBilgisi topilmadi"
}
```

### 500 - Server Error
```json
{
  "success": false,
  "message": "Server xatosi yuz berdi"
}
```

---

## 🔑 Status Codes

| Code | Meaning |
|------|----------|
| 200 | OK - Muvaffaqiyatli |
| 201 | Created - Yaratildi |
| 400 | Bad Request - Noto'g'ri so'rov |
| 401 | Unauthorized - Ruxsat yo'q |
| 403 | Forbidden - Taqiqlandi |
| 404 | Not Found - Topilmadi |
| 500 | Server Error - Server xatosi |

---

## 📝 Qo'llami Namunalari

### cURL bilan
```bash
# Login
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email": "admin@example.com", "password": "password123"}'

# Xodimlar ro'yxatini olish
curl -X GET http://localhost:5000/api/employees \
  -H "Authorization: Bearer YOUR_TOKEN"

# Xodim qo'shish
curl -X POST http://localhost:5000/api/employees \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -d '{
    "first_name": "Alisher",
    "last_name": "Abdullayev",
    "email": "alisher@example.com",
    "position": "Muhandis",
    "department_id": 1
  }'
```

### JavaScript/Axios bilan
```javascript
import axios from 'axios';

const API_URL = 'http://localhost:5000/api';

// Login
const login = async (email, password) => {
  const response = await axios.post(`${API_URL}/auth/login`, {
    email,
    password
  });
  return response.data;
};

// Xodimlar ro'yxatini olish
const getEmployees = async (token) => {
  const response = await axios.get(`${API_URL}/employees`, {
    headers: { Authorization: `Bearer ${token}` }
  });
  return response.data;
};
```

---

## 📞 Aloqa
Batafsil ma'lumot uchun GitHub Issues bo'limi bilan bog'laning.
