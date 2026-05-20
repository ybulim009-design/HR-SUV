# HR-SUV | Xodimlar Boshqaruv Tizimi

**"Namangan suv ta minoti" AJ** uchun ishlab chiqilgan zamonaviy HR boshqaruv tizimi.

## 📋 Tizimning Xususiyatlari

- ✅ Xodimlarni to'liq boshqarish
- ✅ Oylik to'lovlar tizimi
- ✅ Nafaqa boshqaruvi
- ✅ Ma'lumotlar bazasi bilan ishlash
- ✅ Excel import/export
- ✅ Dashboard va statistika
- ✅ Responsive dizayn (mobil + desktop)
- ✅ JWT autentifikatsiyasi
- ✅ Role-based access control

## 🛠️ Texnologiyalar

### Backend
- **Runtime:** Node.js (v18+)
- **Framework:** Express.js
- **Database:** PostgreSQL
- **ORM:** Sequelize
- **Language:** TypeScript
- **Authentication:** JWT

### Frontend
- **Framework:** React 18+
- **Language:** TypeScript
- **Styling:** Tailwind CSS
- **State Management:** Redux
- **HTTP Client:** Axios
- **UI Components:** Custom + React Icons

## 📂 Loyiha Struktura

```
HR-SUV/
├── backend/
│   ├── src/
│   │   ├── config/
│   │   │   └── database.ts
│   │   ├── models/
│   │   │   ├── Employee.ts
│   │   │   ├── Department.ts
│   │   │   ├── Salary.ts
│   │   │   ├── Pension.ts
│   │   │   └── User.ts
│   │   ├── routes/
│   │   │   ├── auth.ts
│   │   │   ├── employees.ts
│   │   │   ├── departments.ts
│   │   │   ├── salary.ts
│   │   │   └── pension.ts
│   │   ├── middleware/
│   │   │   └── auth.ts
│   │   └── index.ts
│   ├── package.json
│   ├── tsconfig.json
│   └── .env.example
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── Navbar.tsx
│   │   │   ├── Sidebar.tsx
│   │   │   └── Dashboard.tsx
│   │   ├── pages/
│   │   │   ├── Login.tsx
│   │   │   └── Employees.tsx
│   │   ├── services/
│   │   │   └── api.ts
│   │   ├── store/
│   │   │   └── store.ts
│   │   ├── App.tsx
│   │   └── index.tsx
│   ├── public/
│   │   └── index.html
│   ├── package.json
│   ├── tsconfig.json
│   └── .env.example
├── docs/
│   ├── API.md
│   ├── DATABASE.md
│   └── SETUP.md
├── docker-compose.yml
└── .gitignore
```

## 🚀 Tezda Boshlash

### Talablar
- Node.js v18+
- PostgreSQL 12+
- npm yoki yarn
- Git

### Boshlash Qadamlari

#### 1. Repository klonlash
```bash
git clone https://github.com/ybulim009-design/HR-SUV.git
cd HR-SUV
```

#### 2. PostgreSQL yaratish
```bash
psql -U postgres
CREATE DATABASE hr_suv_db;
\q
```

#### 3. Backend o'rnatish
```bash
cd backend
npm install
cp .env.example .env
# .env faylni tahrirlang (DB credentials)
npm run dev
```

**Backend ishlamoqda:** http://localhost:5000

#### 4. Frontend o'rnatish (yangi terminal)
```bash
cd frontend
npm install
npm start
```

**Frontend ishlamoqda:** http://localhost:3000

### Test Kirish
```
Email: admin@example.com
Password: password123
Role: admin
```

## 📊 Database Schema

### Users Table
```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  username VARCHAR(255) UNIQUE NOT NULL,
  email VARCHAR(255) UNIQUE NOT NULL,
  password VARCHAR(255) NOT NULL,
  role ENUM('admin', 'manager', 'employee'),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Employees Table
```sql
CREATE TABLE employees (
  id SERIAL PRIMARY KEY,
  first_name VARCHAR(255) NOT NULL,
  last_name VARCHAR(255) NOT NULL,
  email VARCHAR(255) UNIQUE NOT NULL,
  phone VARCHAR(20),
  position VARCHAR(255),
  department_id INTEGER REFERENCES departments(id),
  hire_date DATE,
  birth_date DATE,
  passport_number VARCHAR(50),
  status ENUM('active', 'inactive', 'retired'),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Departments Table
```sql
CREATE TABLE departments (
  id SERIAL PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  description TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Salary Table
```sql
CREATE TABLE salary (
  id SERIAL PRIMARY KEY,
  employee_id INTEGER REFERENCES employees(id),
  amount DECIMAL(12, 2) NOT NULL,
  currency VARCHAR(3) DEFAULT 'UZS',
  start_date DATE NOT NULL,
  end_date DATE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Pension Table
```sql
CREATE TABLE pension (
  id SERIAL PRIMARY KEY,
  employee_id INTEGER REFERENCES employees(id),
  pension_date DATE NOT NULL,
  pension_amount DECIMAL(12, 2) NOT NULL,
  status ENUM('pending', 'approved', 'rejected'),
  notes TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## 🔐 API Endpoints

### Authentication
- `POST /api/auth/register` - Ro'yxatdan o'tish
- `POST /api/auth/login` - Kirish
- `POST /api/auth/logout` - Chiqish
- `POST /api/auth/refresh` - Token yangilash

### Employees
- `GET /api/employees` - Barcha xodimlarni olish
- `GET /api/employees/:id` - Bitta xodimni olish
- `POST /api/employees` - Xodim qo'shish
- `PUT /api/employees/:id` - Xodimni tahrirlash
- `DELETE /api/employees/:id` - Xodimni o'chirish

### Departments
- `GET /api/departments` - Barcha bo'limlarni olish
- `POST /api/departments` - Bo'lim qo'shish
- `PUT /api/departments/:id` - Bo'limni tahrirlash
- `DELETE /api/departments/:id` - Bo'limni o'chirish

### Salary
- `GET /api/salary` - Barcha to'lovlarni olish
- `GET /api/salary/:employee_id` - Xodimning to'lovlarini olish
- `POST /api/salary` - To'lov qo'shish
- `PUT /api/salary/:id` - To'lovni tahrirlash
- `DELETE /api/salary/:id` - To'lovni o'chirish

### Pension
- `GET /api/pension` - Barcha nafaqalarni olish
- `POST /api/pension` - Nafaqa qo'shish
- `PUT /api/pension/:id` - Nafaqani tahrirlash
- `DELETE /api/pension/:id` - Nafaqani o'chirish

## 🐳 Docker bilan Ishlashtirish

```bash
# Repository'ni klonlash
git clone https://github.com/ybulim009-design/HR-SUV.git
cd HR-SUV

# Docker containers boshlash
docker-compose up -d

# Logs ko'rish
docker-compose logs -f

# Containers to'xtatlash
docker-compose down
```

**Services:**
- Frontend: http://localhost:3000
- Backend: http://localhost:5000
- PostgreSQL: localhost:5432
- PgAdmin: http://localhost:5050

## 📖 Batafsil Dokumentatsiya

- [API Dokumentatsiyasi](docs/API.md)
- [Database Schema](docs/DATABASE.md)
- [Setup Ko'rsatmalari](docs/SETUP.md)

## 🎯 Asosiy Funktsiyalar

### ✅ Xodim Boshqaruvi
- Xodim qo'shish, o'chirish, tahrirlash
- Shaxsiy profil
- Ish tarixi
- Status boshqaruvi (faol, faol emas, pensioner)

### ✅ Oylik To'lovlar
- To'lov miqdorini belgilash
- To'lov tarixini boshqarish
- Statistika va hisobotlar

### ✅ Nafaqa Tizimi
- Nafaqa sanasini belgilash
- Nafaqa miqdorini hisoblash
- Status boshqaruvi
- Qabul qilish/rad qilish

### ✅ Dashboard
- Umiy statistika
- Xodimlar soni
- To'lovlar miqdori
- Nafaqadagilar soni
- Grafiklar va diagrammalar

### ✅ Import/Export
- Excel dan xodimlar yuklash
- Excel ga ma'lumotlar chiqarish
- CSV support

### ✅ Kelib-ketish Boshqaruvi
- Kelib-ketish ro'yxati
- Chutkun kunlar
- Ish vaqti statistikasi

## 🔒 Xavfsizlik Xususiyatlari

- ✅ JWT Authentication
- ✅ Password Encryption (bcryptjs)
- ✅ Role-Based Access Control (RBAC)
- ✅ CORS Protection
- ✅ Input Validation
- ✅ SQL Injection Protection
- ✅ XSS Protection

## 📝 Litsenziya

Xususiy foydalanish uchun. © 2026 Namangan suv ta minoti AJ

## 📞 Aloqa va Yordam

Savollar yoki xatolar uchun:
- **GitHub Issues:** https://github.com/ybulim009-design/HR-SUV/issues
- **Email:** ybulim009-design@gmail.com

## 🙏 Qo'llagan Texnologiyalar

Bu loyiha quyidagilar yordamida yaratildi:
- [Express.js](https://expressjs.com/)
- [React](https://react.dev/)
- [PostgreSQL](https://www.postgresql.org/)
- [Sequelize](https://sequelize.org/)
- [Tailwind CSS](https://tailwindcss.com/)
- [Redux](https://redux.js.org/)

---

**Loyiha Versiyasi:** 1.0.0  
**Oxirgi Yangilanish:** 2026-05-20  
**Developer:** Ybulim009-Design
