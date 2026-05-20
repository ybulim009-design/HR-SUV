# HR-SUV O'rnatish Ko'rsatmalari

## 📋 Talablar

- **Node.js:** v18.0.0 yoki undan yuqori
- **npm:** v9.0.0 yoki undan yuqori
- **PostgreSQL:** 12.0 yoki undan yuqori
- **Git:** Repositoryni klonlash uchun
- **RAM:** Minimal 2GB
- **Disk:** Minimal 1GB

---

## 🚀 Tezda Boshlash (5 Daqiqada)

### Step 1: Repository klonlash
```bash
git clone https://github.com/ybulim009-design/HR-SUV.git
cd HR-SUV
```

### Step 2: PostgreSQL yaratish
```bash
# PostgreSQL'ga kirish
psql -U postgres

# Database yaratish
CREATE DATABASE hr_suv_db;

# Chiqish
\q
```

### Step 3: Backend o'rnatish
```bash
cd backend
npm install
cp .env.example .env
```

**Tahrirlang `.env` faylni:**
```
NODE_ENV=development
PORT=5000
DATABASE_URL=postgresql://postgres:password@localhost:5432/hr_suv_db
DB_USER=postgres
DB_PASSWORD=password
DB_NAME=hr_suv_db
JWT_SECRET=your_super_secret_key_here_change_it
```

### Step 4: Backend boshlash
```bash
npm run dev
```

**Output:**
```
🚀 Server running on http://localhost:5000
✅ Database connected successfully
```

### Step 5: Frontend o'rnatish (yangi terminal)
```bash
cd frontend
npm install
cp .env.example .env
```

**Tahrirlang `.env` faylni:**
```
REACT_APP_API_URL=http://localhost:5000/api
```

### Step 6: Frontend boshlash
```bash
npm start
```

**Browser da:** http://localhost:3000

---

## 🐳 Docker bilan O'rnatish

### Talablar
- Docker Desktop o'rnatilgan
- 4GB RAM

### Qadamlar

```bash
# Repository klonlash
git clone https://github.com/ybulim009-design/HR-SUV.git
cd HR-SUV

# .env faylni yaratish
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env

# Docker containers boshlash
docker-compose up -d

# Logs ko'rish
docker-compose logs -f

# Services tekshirish
docker-compose ps
```

**Services manzillari:**
- Frontend: http://localhost:3000
- Backend: http://localhost:5000
- PostgreSQL: localhost:5432
- PgAdmin: http://localhost:5050

### Docker commands

```bash
# Services to'xtatlash
docker-compose down

# Qayta boshlash
docker-compose restart

# Database faqat qayta yaratish
docker-compose down -v
docker-compose up -d
```

---

## 🔧 Manual Installation

### PostgreSQL o'rnatish

#### Windows
1. https://www.postgresql.org/download/windows/ dan installer yuklang
2. Installyapti, "postgres" parolini kiriting
3. port 5432 ni tanlang
4. pgAdmin ni o'rnatishni tanlang

#### Mac
```bash
brew install postgresql@15
brew services start postgresql@15
```

#### Linux (Ubuntu)
```bash
sudo apt update
sudo apt install postgresql postgresql-contrib
sudo systemctl start postgresql
```

### Node.js o'rnatish

1. https://nodejs.org/ dan LTS versiyasini yuklang
2. Installyapti
3. Tekshiring:
```bash
node --version
npm --version
```

### Git o'rnatish

1. https://git-scm.com/ dan yuklang
2. Installyapti
3. Tekshiring:
```bash
git --version
```

---

## 📊 Database Setup

### SQL Script bilan

```bash
# Database yaratish va tables o'rnatish
psql -U postgres -d hr_suv_db -f schema.sql
```

### Manual qilish

```bash
# PostgreSQL'ga kirish
psql -U postgres

# Database yaratish
CREATE DATABASE hr_suv_db;

# Database'ga o'tish
\c hr_suv_db

# Tables yaratish (docs/DATABASE.md'dan SQL copy qiling)
```

---

## 🧪 Test Kirish

Backend hama qayta ishlaganda test kirish:

```
Email: admin@example.com
Password: password123
```

yoki

```
Email: manager@example.com
Password: password123
```

---

## ❌ Common Errors va Solutions

### Error 1: "PostgreSQL command not found"
**Solution:**
```bash
# PostgreSQL path'ni add qiling
# Windows: C:\Program Files\PostgreSQL\15\bin
# Mac: /usr/local/opt/postgresql@15/bin
```

### Error 2: "Port 5432 already in use"
**Solution:**
```bash
# PostgreSQL'ni restart qiling
sudo systemctl restart postgresql

# Yoki boshqa port tanlang .env'da
```

### Error 3: "ECONNREFUSED 127.0.0.1:5432"
**Solution:**
1. PostgreSQL server ishlamoqda tekshiring
2. .env'dagi DB credentials to'g'ri
3. Database yaratilgan

### Error 4: "npm ERR! code ENOENT"
**Solution:**
```bash
# node_modules o'chirish va qayta o'rnatish
rm -rf node_modules package-lock.json
npm install
```

### Error 5: "Port 3000 already in use"
**Solution:**
```bash
# Boshqa port bilan boshlash
PORT=3001 npm start
```

---

## 🔐 Production Setup

### Environment Variables

```bash
# .env.production
NODE_ENV=production
PORT=5000

# Secure database connection
DATABASE_URL=postgresql://secure_user:secure_password@prod-db-host:5432/hr_suv_db

# Strong JWT secret
JWT_SECRET=generate_very_long_random_string_here

# Production CORS
CORS_ORIGIN=https://yourdomain.com
```

### SSL Certificate

```bash
# Self-signed certificate yaratish (test uchun)
openssl req -x509 -newkey rsa:4096 -nodes -out cert.pem -keyout key.pem -days 365
```

### PM2 bilan Process Management

```bash
# O'rnatish
npm install -g pm2

# Boshlash
pm2 start npm --name "hr-suv-backend" -- run start

# Logs ko'rish
pm2 logs

# Status
pm2 status
```

---

## 📈 Performance Optimization

### Database
```sql
-- Indexes yaratish
CREATE INDEX idx_employees_status ON employees(status);
CREATE INDEX idx_salary_employee ON salary(employee_id);
CREATE INDEX idx_pension_status ON pension(status);
```

### Backend
```typescript
// Connection pooling
const sequelize = new Sequelize({
  pool: {
    max: 10,
    min: 2,
    idle: 10000
  }
});
```

### Frontend
```bash
# Production build
npm run build

# Serve static files
npm install -g serve
serve -s build
```

---

## 🔐 Security Checklist

- [ ] JWT secret o'zgartirilgan
- [ ] Database credentials secure
- [ ] CORS origin to'g'ri
- [ ] HTTPS enabled (production)
- [ ] Input validation qo'shilgan
- [ ] SQL injection protected
- [ ] XSS protection enabled
- [ ] Rate limiting qo'shilgan
- [ ] Error handling to'g'ri
- [ ] Logs secured

---

## 📞 Support

Muammo bo'lsa:
1. Logs ko'ring: `npm run dev`
2. Database connection tekshiring
3. Ports mavjudligini tekshiring
4. GitHub Issues acha savolni posting

---

**Happy Coding! 🚀**
