# 🎓 ASPD — Internship Planning & Optimization Platform

A full-stack web application built as part of the **Advanced Software Product Development (ASPD)** master’s course.
The system manages students, schools, and practice teachers (PLs) and uses a **two-phase optimization** approach to generate internship plans under real-world constraints.

**Built in a team of 5** (4 teammates + me) and supervised by **University of Passau** and **msg systems ag**.  

---

## 🚀 What it does (high level)

This platform supports an internship planning workflow:

1. **Maintain master data** (Schools, PLs/Teachers, Students, Courses)
2. **Configure semester/year demand** (Student internship requirements & preferences)
3. Run **Phase 1 optimization** → create & assign *planned internship slots* (teachers/schools/capacities)
4. Run **Phase 2 optimization** → assign *students* to the planned internships
5. Validate results (overbooking / forbidden combinations / zone constraints) and export to Excel
6. Optionally **capture a baseline** and run **re-optimization** for a new semester while preserving pinned assignments

---

## 🛠️ Technologies Used

### Frontend
- **React 19 + Vite**
- TypeScript
- React Router
- XLSX (client-side spreadsheet handling)

### Backend
- **Spring Boot** (Java 17+)
- Spring Data JPA (REST APIs)
- Spring Security + **JWT**
- **OptaPlanner** (optimization engine)
- Apache POI (Excel export/import)
- WebClient (Geoapify integration)

### Persistence / DevOps
- **MySQL 8 (Docker Compose)**
- phpMyAdmin
- Basic **CI/CD pipeline** (GitLab CI): backend + frontend tests + builds

---

## ✨ Features

### Core platform
- 🔐 Login with JWT + role/permission authorization (VIEW / EDIT / MANAGE_USERS)
- 👤 Admin user management (create/update/delete users & permissions)
- 🏫 CRUD for schools (incl. active/inactive), zones & school types (GS/MS)
- 👩‍🏫 CRUD for PLs/Teachers, activation/deactivation, part-time flag
- 🎓 CRUD for students + course preferences
- 📚 Courses management

### Excel & exports
- 📥 Import/Export **Schools** and **Teachers** via `.xlsx`
- 📤 Export internship assignments to Excel (complete spreadsheet)

### Optimization (two-phase)
- ⚙️ **Phase 1:** teacher & school assignment to *planned internships* under capacity/budget/zone constraints  
- ⚙️ **Phase 2:** student assignment to planned internships with constraint scoring
- ⏱️ Async optimization jobs + polling endpoint for job status
- 🧷 Baseline capture + pinned assignments
- 🔁 Re-optimization workflow (e.g., WiSe → SoSe) that preserves assignments where possible
- 📊 Dashboard-style checks: overbooked teachers, forbidden combinations, zone violations, unassigned resources

### Geo / distance logic
- 🗺️ Geoapify geocoding to convert addresses into coordinates
- 📍 Distance-aware scoring (used in PDP-related placement preferences)

---

## ⚡ Quick Start

### 1) Clone the repo
```bash
git clone https://github.com/ElSedik-devs/ASPD.git
cd ASPD
````

### 2) Start MySQL (Docker)

```bash
docker-compose up -d
```

**Services**

* MySQL: `localhost:3307`
* phpMyAdmin: `http://localhost:8081`

### 3) Run backend (Spring Boot)

```bash
cd backend
mvn spring-boot:run
```

Backend runs on: `http://localhost:8080`

### 4) Run frontend (React/Vite)

```bash
cd ../frontend
npm install
npm run dev
```

Frontend runs on: `http://localhost:5173`

---

## 🔑 Default Login (local dev)

The backend seeds an admin user on first run:

* **Email:** `admin@school.com`
* **Password:** `admin123`

---

## ⚙️ Configuration Notes

### Frontend API URL

By default the frontend uses:

* `http://localhost:8080`

You can override it via:

* `VITE_API_URL=http://localhost:8080`

### Backend DB config

The backend connects to MySQL on:

* `jdbc:mysql://localhost:3307/aspd_db`

If you change ports/credentials, update `backend/src/main/resources/application.properties`.

### Geoapify API key

Geoapify is used for geocoding addresses → coordinates.
For real usage, **do not commit the API key**; set it via config (env/secret) instead of hardcoding.

---

## 🧪 Tests

### Backend

```bash
cd backend
mvn test
```

### Frontend

```bash
cd frontend
npm test
```

---

## 🔄 CI/CD (basic)

This repo contains a simple pipeline that:

* runs backend tests (`mvn test`)
* runs frontend tests (`npm test`)
* builds the frontend (`npm run build`)
* packages the backend (`mvn package`)

See: `.gitlab-ci.yml`

---

## 🧱 Project Structure

```text
ASPD/
  backend/                # Spring Boot + OptaPlanner + JWT
  frontend/               # React 19 + Vite + TypeScript
  docker-compose.yml      # MySQL + phpMyAdmin
  .gitlab-ci.yml          # basic CI pipeline
```

---

## 🤝 Team & Supervision

Developed as a **master’s course project** in a **Scrum-organized team of 5**
Supervised by **University of Passau** and **msg systems ag**.

---

## 📝 License
MIT
