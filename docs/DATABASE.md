# HR-SUV Database Schema

## 📊 Database Diagram

```
users (1) -------- (N) employees
         \                  |
          \                 |--- (1) departments
           \                |
            \               +--- (N) salary
             \              |
              +------------ +--- (N) pension
```

---

## 📋 Tables

### 1. users Table

```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  username VARCHAR(255) UNIQUE NOT NULL,
  email VARCHAR(255) UNIQUE NOT NULL,
  password VARCHAR(255) NOT NULL,
  role ENUM('admin', 'manager', 'employee') DEFAULT 'employee',
  is_active BOOLEAN DEFAULT true,
  last_login TIMESTAMP,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

INDEX idx_users_email ON users(email);
INDEX idx_users_username ON users(username);
```

**Maydoni:**
- `id` - Foydalanuvchi ID (Primary Key)
- `username` - Foydalanuvchi nomi (unique)
- `email` - Elektron pochta (unique)
- `password` - Parol (hashed)
- `role` - Rol (admin, manager, employee)
- `is_active` - Faol yoki faol emas
- `last_login` - Oxirgi kirish vaqti
- `created_at` - Yaratilish vaqti
- `updated_at` - Yangilash vaqti

---

### 2. departments Table

```sql
CREATE TABLE departments (
  id SERIAL PRIMARY KEY,
  name VARCHAR(255) NOT NULL UNIQUE,
  description TEXT,
  head_id INTEGER REFERENCES users(id) ON DELETE SET NULL,
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

INDEX idx_departments_name ON departments(name);
```

**Maydoni:**
- `id` - Bo'lim ID (Primary Key)
- `name` - Bo'lim nomi
- `description` - Bo'lim tavsifi
- `head_id` - Bo'lim boshlig'i (Foreign Key)
- `is_active` - Bo'lim faol
- `created_at` - Yaratilish vaqti
- `updated_at` - Yangilash vaqti

---

### 3. employees Table

```sql
CREATE TABLE employees (
  id SERIAL PRIMARY KEY,
  user_id INTEGER REFERENCES users(id) ON DELETE SET NULL,
  first_name VARCHAR(255) NOT NULL,
  last_name VARCHAR(255) NOT NULL,
  middle_name VARCHAR(255),
  email VARCHAR(255) UNIQUE NOT NULL,
  phone VARCHAR(20),
  position VARCHAR(255) NOT NULL,
  department_id INTEGER REFERENCES departments(id) ON DELETE SET NULL,
  hire_date DATE NOT NULL,
  birth_date DATE,
  birth_place VARCHAR(255),
  passport_number VARCHAR(50) UNIQUE,
  passport_issue_date DATE,
  passport_expiry_date DATE,
  address TEXT,
  status ENUM('active', 'inactive', 'retired') DEFAULT 'active',
  is_permanent BOOLEAN DEFAULT true,
  created_by INTEGER REFERENCES users(id),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

INDEX idx_employees_email ON employees(email);
INDEX idx_employees_department ON employees(department_id);
INDEX idx_employees_status ON employees(status);
INDEX idx_employees_passport ON employees(passport_number);
```

**Maydoni:**
- `id` - Xodim ID (Primary Key)
- `user_id` - Foydalanuvchi ID (Foreign Key)
- `first_name` - Ismi
- `last_name` - Familiyasi
- `middle_name` - Otasining ismi
- `email` - Elektron pochta (unique)
- `phone` - Telefon raqami
- `position` - Lavozimi
- `department_id` - Bo'lim (Foreign Key)
- `hire_date` - Ish boshlangan sanasi
- `birth_date` - Tug'ilgan sanasi
- `birth_place` - Tug'ilgan joyi
- `passport_number` - Pasport raqami (unique)
- `passport_issue_date` - Pasport berilgan sanasi
- `passport_expiry_date` - Pasport muddati tugash sanasi
- `address` - Manzili
- `status` - Xodim holati (faol, faol emas, pensioner)
- `is_permanent` - Doimiy ishchi
- `created_by` - Kim yaratgan
- `created_at` - Yaratilish vaqti
- `updated_at` - Yangilash vaqti

---

### 4. salary Table

```sql
CREATE TABLE salary (
  id SERIAL PRIMARY KEY,
  employee_id INTEGER NOT NULL REFERENCES employees(id) ON DELETE CASCADE,
  amount DECIMAL(15, 2) NOT NULL,
  currency VARCHAR(3) DEFAULT 'UZS',
  start_date DATE NOT NULL,
  end_date DATE,
  payment_method VARCHAR(50),
  notes TEXT,
  created_by INTEGER REFERENCES users(id),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

INDEX idx_salary_employee ON salary(employee_id);
INDEX idx_salary_date ON salary(start_date);
```

**Maydoni:**
- `id` - To'lov ID (Primary Key)
- `employee_id` - Xodim ID (Foreign Key)
- `amount` - To'lov miqdori
- `currency` - Valyuta (UZS, USD, EUR)
- `start_date` - Boshlanish sanasi
- `end_date` - Tugash sanasi
- `payment_method` - To'lov usuli (bank transfer, cash)
- `notes` - Izohlar
- `created_by` - Kim yaratgan
- `created_at` - Yaratilish vaqti
- `updated_at` - Yangilash vaqti

---

### 5. pension Table

```sql
CREATE TABLE pension (
  id SERIAL PRIMARY KEY,
  employee_id INTEGER NOT NULL REFERENCES employees(id) ON DELETE CASCADE,
  pension_date DATE NOT NULL,
  pension_amount DECIMAL(15, 2) NOT NULL,
  status ENUM('pending', 'approved', 'rejected') DEFAULT 'pending',
  rejection_reason TEXT,
  approved_by INTEGER REFERENCES users(id),
  approved_date TIMESTAMP,
  notes TEXT,
  created_by INTEGER REFERENCES users(id),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

INDEX idx_pension_employee ON pension(employee_id);
INDEX idx_pension_status ON pension(status);
INDEX idx_pension_date ON pension(pension_date);
```

**Maydoni:**
- `id` - Nafaqa ID (Primary Key)
- `employee_id` - Xodim ID (Foreign Key)
- `pension_date` - Nafaqa boshlanish sanasi
- `pension_amount` - Nafaqa miqdori
- `status` - Status (pending, approved, rejected)
- `rejection_reason` - Rad etish sababi
- `approved_by` - Kim tasdiqlagan
- `approved_date` - Tasdiqlash sanasi
- `notes` - Izohlar
- `created_by` - Kim yaratgan
- `created_at` - Yaratilish vaqti
- `updated_at` - Yangilash vaqti

---

## 🔑 Relationships

### One-to-Many
- `users` (1) ---- (N) `employees`
- `departments` (1) ---- (N) `employees`
- `employees` (1) ---- (N) `salary`
- `employees` (1) ---- (N) `pension`
- `users` (1) ---- (N) `salary` (created_by)
- `users` (1) ---- (N) `pension` (created_by)

### Many-to-One
- `employees` (N) ---- (1) `users`
- `employees` (N) ---- (1) `departments`
- `salary` (N) ---- (1) `employees`
- `pension` (N) ---- (1) `employees`

---

## 📊 Normalizatsiya

Database **3NF** (Third Normal Form) da yaratilgan:
- ✅ Barcha maydoni atomic
- ✅ Primary key mavjud
- ✅ Partial dependencies yo'q
- ✅ Transitive dependencies yo'q

---

## 🔐 Data Integrity

- ✅ **Primary Keys:** Har bir jadvol unique ID ga ega
- ✅ **Foreign Keys:** Jadvollar orasida bog'lanish
- ✅ **Unique Constraints:** Email, passport_number
- ✅ **Check Constraints:** Status, role enums
- ✅ **Cascading Deletes:** O'chirish vaqtida bog'langan ma'lumotlar

---

## 📈 Indexlar

Tezlik uchun quyidagi indexlar yaratildi:

```sql
-- Users
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_username ON users(username);

-- Employees
CREATE INDEX idx_employees_email ON employees(email);
CREATE INDEX idx_employees_department ON employees(department_id);
CREATE INDEX idx_employees_status ON employees(status);
CREATE INDEX idx_employees_passport ON employees(passport_number);

-- Salary
CREATE INDEX idx_salary_employee ON salary(employee_id);
CREATE INDEX idx_salary_date ON salary(start_date);

-- Pension
CREATE INDEX idx_pension_employee ON pension(employee_id);
CREATE INDEX idx_pension_status ON pension(status);
CREATE INDEX idx_pension_date ON pension(pension_date);
```

---

## 🔍 SQL Qo'llami Soruvlar

### 1. Xodim va uning maoshi
```sql
SELECT 
  e.id, 
  e.first_name, 
  e.last_name,
  s.amount,
  s.currency,
  d.name as department
FROM employees e
JOIN salary s ON e.id = s.employee_id
JOIN departments d ON e.department_id = d.id
WHERE e.status = 'active'
ORDER BY e.id;
```

### 2. Nafaqaga tayyor xodimlar
```sql
SELECT 
  e.id,
  e.first_name,
  e.last_name,
  e.hire_date,
  (DATE_PART('year', AGE(e.hire_date)) || ' yil') as ish_tajribasi
FROM employees e
WHERE e.status = 'active'
  AND DATE_PART('year', AGE(e.hire_date)) >= 25
ORDER BY e.hire_date;
```

### 3. Bo'lim bo'yicha xodimlar soni
```sql
SELECT 
  d.name,
  COUNT(e.id) as xodimlar_soni,
  AVG(s.amount) as o'rtacha_maosh
FROM departments d
LEFT JOIN employees e ON d.id = e.department_id
LEFT JOIN salary s ON e.id = s.employee_id
GROUP BY d.id, d.name
ORDER BY xodimlar_soni DESC;
```

### 4. Nafaqa holati bo'yicha hisobot
```sql
SELECT 
  p.status,
  COUNT(*) as soni,
  SUM(p.pension_amount) as jami_summa
FROM pension p
GROUP BY p.status;
```

---

## 🛡️ Backup va Recovery

### Backup yaratish
```bash
pg_dump hr_suv_db > backup.sql
```

### Backup'dan qaytarish
```bash
psql hr_suv_db < backup.sql
```

---

## 📝 Litsenziya
Xususiy foydalanish uchun. © 2026 Namangan suv ta minoti AJ
