<div align="center">

<img src="https://img.shields.io/badge/MediCare-HMS-0a6e6e?style=for-the-badge&logo=hospital&logoColor=white" alt="MediCare HMS"/>

# 🏥 MediCare — Healthcare Management System

**A full-stack, role-based Healthcare Management System built with Angular 19 and Spring Boot 3**

[![Angular](https://img.shields.io/badge/Angular-19-DD0031?style=flat-square&logo=angular&logoColor=white)](https://angular.dev)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.x-6DB33F?style=flat-square&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?style=flat-square&logo=postgresql&logoColor=white)](https://www.postgresql.org)
[![JWT](https://img.shields.io/badge/JWT-Auth-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)](https://jwt.io)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.6-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Java](https://img.shields.io/badge/Java-17-ED8B00?style=flat-square&logo=openjdk&logoColor=white)](https://adoptium.net)
[![Twilio](https://img.shields.io/badge/Twilio-SMS%20%26%20WhatsApp-F22F46?style=flat-square&logo=twilio&logoColor=white)](https://www.twilio.com)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

[Features](#-features) • [Tech Stack](#-tech-stack) • [Getting Started](#-getting-started) • [API Docs](#-api-endpoints) • [Screenshots](#-screenshots) • [Contributing](#-contributing)

</div>

---

## 📋 Table of Contents

- [About the Project](#-about-the-project)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [System Architecture](#-system-architecture)
- [Database Design](#-database-design)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Backend Setup](#backend-setup-spring-boot)
  - [Frontend Setup](#frontend-setup-angular)
  - [SMS & WhatsApp Setup](#sms--whatsapp-setup-twilio)
- [API Endpoints](#-api-endpoints)
- [Notification System](#-notification-system)
- [Project Structure](#-project-structure)
- [Environment Variables](#-environment-variables)
- [Screenshots](#-screenshots)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🌟 About the Project

MediCare is a **production-ready, full-stack Healthcare Management System** that digitizes and streamlines hospital and clinic operations. It provides three dedicated role-based portals for **Administrators**, **Doctors**, and **Patients**, covering the complete lifecycle of a healthcare interaction.

### What it solves

| Problem | Solution |
|---------|----------|
| Manual appointment booking causing queues | Online slot booking with real-time capacity management |
| Paper prescriptions getting lost | Digital prescriptions with PDF print support |
| No admin visibility over operations | Real-time dashboard with live stats |
| Slow doctor credential verification | Structured approval workflow with status tracking |
| No patient health records | Complete appointment & prescription history |
| Patients unaware of appointment status | Instant SMS + WhatsApp notifications via Twilio |

---

## ✨ Features

### 👑 Admin Portal
- 📊 **Live Dashboard** — real-time stats for users, doctors, slots, appointments, prescriptions
- ✅ **Doctor Approval Workflow** — review registrations, approve or reject with reason
- 👥 **User Management** — CRUD operations, toggle active/inactive status
- 🏥 **Doctor Management** — full control over all doctor accounts
- 📅 **Slot & Appointment Overview** — system-wide visibility with delete capability

### 👨‍⚕️ Doctor Portal
- 📋 **Personal Dashboard** — today's schedule, personal stats, quick actions
- 🕐 **Slot Management** — create time slots with date, time, and max patient capacity
- 📝 **Appointment Workflow** — approve, reject, or mark appointments as completed
- 💊 **Digital Prescriptions** — dynamic multi-medicine prescription creation
- 👤 **Profile Management** — edit professional details, specialization, consultation fee

### 🙋 Patient Portal
- 🔍 **Browse Doctors** — search by name, filter by specialization
- 📅 **Book Appointments** — pick date → choose available slot → enter reason → confirm
- 📜 **Appointment History** — track status with live badges, cancel when needed
- 🖨️ **Prescription Print** — view formatted ℞ prescription and print as PDF
- 👤 **Profile Management** — update personal info, blood group, DOB, change password

### 🔔 Notification System  (NOT implemented)
- 📱 **SMS Notifications** via Twilio — booking confirmed, approved, rejected, completed
- 💬 **WhatsApp Notifications** via Twilio WhatsApp API — rich formatted messages with emojis
- 🔁 **Both channels** triggered automatically on every appointment status change
- 🩺 **Doctor Alerts** — notified via WhatsApp when a patient books their slot

---

## 🛠 Tech Stack

### Frontend
| Technology | Version | Purpose |
|-----------|---------|---------|
| Angular | 19.x | SPA framework — Standalone Components, Signals, Lazy Loading |
| TypeScript | 5.6 | Static typing across all frontend code |
| SCSS | Custom | Zero external UI library — fully custom design system |
| Angular CLI | 19.x | Project scaffolding, build, serve |

### Backend
| Technology | Version | Purpose |
|-----------|---------|---------|
| Spring Boot | 3.x | REST API server — embedded Tomcat |
| Spring Security | 6.x | JWT auth, CORS, route-level RBAC |
| Spring Data JPA | 3.x | Repository pattern, method-name query derivation |
| Hibernate ORM | 6.x | JPA implementation, auto schema generation |
| JJWT | 0.11.5 | JWT token generation, signing (HS256), validation |
| Lombok | 1.18.30 | `@Builder`, `@Getter`, `@Setter`, `@Slf4j` |
| Twilio SDK | 10.1.0 | SMS and WhatsApp notification delivery |
| Java | 17 LTS | Language runtime |
| Maven | 3.8+ | Dependency management, build |

### Database
| Technology | Version | Purpose |
|-----------|---------|---------|
| PostgreSQL | 16 | Relational database — 6 tables, FK relationships |

---

## 🏗 System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    PRESENTATION TIER                        │
│              Angular 19 SPA  (Port 4200)                   │
│    Components · Signals · Guards · HTTP Interceptors        │
└────────────────────────┬────────────────────────────────────┘
                         │  HTTP/JSON REST
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                   APPLICATION TIER                          │
│            Spring Boot 3  (Port 8080)                      │
│   Controllers → Services → Repositories → JPA Entities     │
│         Spring Security 6 · JWT · BCrypt · CORS            │
│                      │ Twilio SDK                          │
│                      ▼                                      │
│          📱 SMS + 💬 WhatsApp Notifications                │
└────────────────────────┬────────────────────────────────────┘
                         │  JDBC via Hibernate
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                      DATA TIER                              │
│              PostgreSQL 16  (Port 5432)                    │
│      6 Tables · FK Relationships · Auto-schema by Hibernate │
└─────────────────────────────────────────────────────────────┘
```

### Security Architecture

```
Request → JwtFilter (validates Bearer token)
        → SecurityConfig (checks role: ADMIN/DOCTOR/USER)
        → Controller (principal.getName() returns email)
        → Service (getDoctorByEmail() — ownership validation)
        → Repository (findByEmail — never by URL id)
```

---

## 🗄 Database Design

### Tables & Relationships

```
users ──────────────────────────────────┐
  id, name, email, password             │
  role (ADMIN/USER), active             │
                                        │ FK: user_id
doctors ────────────────────────────┐   │
  id, name, email, password         │   ▼
  specialization, qualification     │  appointments
  status (PENDING/APPROVED/REJECTED) │   id, user_id, doctor_id
  active, consultationFee           │   slot_id, reason
                │                   │   status, createdAt
                │ FK: doctor_id      │        │
                ▼                   │        │ FK: appointment_id
              slots ◄───────────────┘        ▼
                id, doctor_id              prescriptions
                date, startTime              id, user_id
                endTime, maxPatients         doctor_id, diagnosis
                bookedCount, available       instructions
                                             followUpDate
                                                  │ FK: prescription_id
                                                  ▼
                                            medicines
                                              id, name
                                              dosage, frequency
                                              duration
```

### Enum Types
| Enum | Values |
|------|--------|
| `DoctorStatus` | `PENDING`, `APPROVED`, `REJECTED` |
| `AppointmentStatus` | `PENDING`, `APPROVED`, `REJECTED`, `COMPLETED`, `CANCELLED` |
| `Role` | `ADMIN`, `USER` |

---

## 🚀 Getting Started

### Prerequisites

| Requirement | Version | Download |
|------------|---------|----------|
| Node.js | 18.0+ | [nodejs.org](https://nodejs.org) |
| Angular CLI | 19.x | `npm install -g @angular/cli@19` |
| Java JDK | 17+ | [adoptium.net](https://adoptium.net) |
| Maven | 3.8+ | [maven.apache.org](https://maven.apache.org) |
| PostgreSQL | 16 | [postgresql.org](https://www.postgresql.org/download) |

---

### Backend Setup (Spring Boot)

**1. Clone the repository**
```bash
git clone https://github.com/your-username/medicare-hms.git
cd medicare-hms/backend
```

**2. Create PostgreSQL database**
```sql
CREATE DATABASE hms_db;
```

**3. Configure `application.properties`**
```properties
# Database
spring.datasource.url=jdbc:postgresql://localhost:5432/hms_db
spring.datasource.username=postgres
spring.datasource.password=your_password
spring.datasource.driver-class-name=org.postgresql.Driver

# JPA / Hibernate
spring.jpa.hibernate.ddl-auto=update
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect
spring.jpa.show-sql=false

# JWT
jwt.secret=YourSuperSecretKeyAtLeast32CharactersLong
jwt.expiration=86400000


# Server
server.port=8080
```

**4. Run the application**
```bash
mvn clean spring-boot:run
```

> **First run:** `DataSeeder` automatically creates an Admin account:
> ```
> Email    : admin@medicare.com
> Password : admin123
> ```

---

### Frontend Setup (Angular)

**1. Navigate to frontend directory**
```bash
cd ../frontend
```

**2. Install dependencies**
```bash
npm install
```

**3. Generate environment files**
```bash
ng generate environments
```

**4. Configure `src/environments/environment.development.ts`**
```typescript
export const environment = {
  production: false,
  apiUrl: 'http://localhost:8080/api'
};
```

**5. Start the development server**
```bash
ng serve --open
# Opens at http://localhost:4200
```

**6. Build for production**
```bash
ng build --configuration production
# Output: dist/medicare-frontend/
```



---

## 📡 API Endpoints

### Authentication (Public)
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/auth/login` | Login — returns JWT token + user info |
| `POST` | `/api/auth/register` | Register as patient |
| `POST` | `/api/auth/register/doctor` | Register as doctor (pending approval) |
| `PUT` | `/api/auth/change-password` | Change password (all roles) |

### Admin — `ROLE_ADMIN` Required
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/admin/dashboard` | Live system stats |
| `GET` | `/api/admin/doctors` | All doctors |
| `GET` | `/api/admin/doctors/pending` | Pending approval list |
| `PATCH` | `/api/admin/doctors/{id}/approve` | Approve a doctor |
| `PATCH` | `/api/admin/doctors/{id}/reject` | Reject with reason |
| `PATCH` | `/api/admin/doctors/{id}/toggle-status` | Toggle active |
| `DELETE` | `/api/admin/doctors/{id}` | Delete doctor |
| `GET` | `/api/admin/users` | All patients |
| `PATCH` | `/api/admin/users/{id}/toggle-status` | Toggle active |
| `DELETE` | `/api/admin/users/{id}` | Delete user |
| `GET` | `/api/admin/slots` | All slots system-wide |
| `DELETE` | `/api/admin/slots/{id}` | Delete any slot |
| `GET` | `/api/admin/appointments` | All appointments |
| `PATCH` | `/api/admin/appointments/{id}/status` | Update status |

### Doctor — `ROLE_DOCTOR` Required
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/doctor/dashboard` | Doctor stats |
| `GET` | `/api/doctor/profile` | Own profile (from JWT email) |
| `PUT` | `/api/doctor/profile` | Update profile |
| `GET` | `/api/doctor/slots` | Own slots only |
| `POST` | `/api/doctor/slots` | Add new slot |
| `DELETE` | `/api/doctor/slots/{id}` | Delete own slot |
| `GET` | `/api/doctor/appointments` | Own appointments |
| `GET` | `/api/doctor/appointments/today` | Today's schedule |
| `PATCH` | `/api/doctor/appointments/{id}/status` | Approve / Reject / Complete |
| `GET` | `/api/doctor/patients` | Unique patient list |
| `GET` | `/api/doctor/prescriptions` | Own prescriptions |
| `POST` | `/api/doctor/prescriptions` | Create prescription |

### Patient — `ROLE_USER` Required
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/user/dashboard` | Patient stats |
| `GET` | `/api/user/profile` | Own profile |
| `PUT` | `/api/user/profile` | Update profile |
| `GET` | `/api/user/doctors` | All approved doctors |
| `GET` | `/api/user/doctors/{id}/slots?date=` | Available slots by date |
| `POST` | `/api/user/appointments` | Book appointment |
| `GET` | `/api/user/appointments` | Own appointment history |
| `PATCH` | `/api/user/appointments/{id}/cancel` | Cancel appointment |
| `GET` | `/api/user/prescriptions` | Own prescriptions |
| `GET` | `/api/user/prescriptions/{id}` | Single prescription |

### Request / Response Format
```json
// Every endpoint returns this wrapper
{
  "success": true,
  "message": "Appointment approved successfully",
  "data": { },
  "totalRecords": null
}
```

- MediCare HMS 🏥
```

---

## 📁 Project Structure

```
medicare-hms/
│
├── backend/                              # Spring Boot 3
│   └── src/main/java/com/HMS/shivhospital/
│       ├── controller/
│       │   ├── AuthController.java       # /api/auth/**
│       │   ├── AdminController.java      # /api/admin/**
│       │   ├── DoctorController.java     # /api/doctor/**
│       │   └── UserController.java       # /api/user/**
│       ├── service/
│       │   ├── AuthService.java
│       │   ├── AdminService.java
│       │   ├── DoctorService.java
│       │   ├── UserService.java
│       │   └── SmsService.java           # Twilio SMS + WhatsApp
│       ├── repository/
│       │   ├── UserRepository.java
│       │   ├── DoctorRepository.java
│       │   ├── SlotRepository.java
│       │   ├── AppointmentRepository.java
│       │   └── PrescriptionRepository.java
│       ├── entity/
│       │   ├── EOUser.java
│       │   ├── EODoctor.java
│       │   ├── EOSlot.java
│       │   ├── EOAppointment.java
│       │   ├── EOPrescription.java
│       │   └── EOMedicine.java
│       ├── enums/
│       │   ├── DoctorStatus.java
│       │   ├── AppointmentStatus.java
│       │   └── Role.java
│       ├── security/
│       │   ├── SecurityConfig.java
│       │   ├── JwtFilter.java
│       │   └── JwtUtil.java
│       ├── dto/
│       │   ├── RegisterRequest.java
│       │   ├── LoginRequest.java
│       │   ├── AuthResponse.java
│       │   ├── ApiResponse.java
│       │   ├── BookAppointmentRequest.java
│       │   ├── SmsRequest.java
│       │   └── DashboardStatsDTO.java
│       └── config/
│           └── DataSeeder.java           # Auto-creates admin on startup
│
├── frontend/                             # Angular 19
│   └── src/
│       ├── app/
│       │   ├── core/
│       │   │   ├── models/index.ts
│       │   │   ├── services/
│       │   │   │   ├── auth.service.ts
│       │   │   │   ├── api.service.ts
│       │   │   │   ├── admin.service.ts
│       │   │   │   ├── doctor.service.ts
│       │   │   │   ├── user.service.ts
│       │   │   │   └── toast.service.ts
│       │   │   ├── guards/auth.guard.ts
│       │   │   └── interceptors/auth.interceptor.ts
│       │   ├── shared/
│       │   │   └── components/
│       │   │       ├── sidebar/
│       │   │       ├── stat-card/
│       │   │       ├── toast/
│       │   │       └── loader/
│       │   └── features/
│       │       ├── auth/
│       │       ├── admin/
│       │       ├── doctor/
│       │       └── user/
│       ├── environments/
│       └── styles.scss
│
└── README.md
```

---

## 🔐 Environment Variables

### Backend — `application.properties`

| Variable | Description | Example |
|----------|-------------|---------|
| `spring.datasource.url` | PostgreSQL connection URL | `jdbc:postgresql://localhost:5432/hms_db` |
| `spring.datasource.username` | DB username | `postgres` |
| `spring.datasource.password` | DB password | `your_password` |
| `jwt.secret` | HS256 signing key (min 32 chars) | `MySuperSecretKey32CharsMinimum` |
| `jwt.expiration` | Token TTL in milliseconds | `86400000` (24 hours) |
| `twilio.account.sid` | Twilio Account SID | `ACxxxxxxxxxxxxxxx` |
| `twilio.auth.token` | Twilio Auth Token | `your_token` |
| `twilio.phone.number` | Twilio SMS number | `+1XXXXXXXXXX` |
| `twilio.whatsapp.number` | Twilio WhatsApp sender | `whatsapp:+14155238886` |
| `notification.sms.enabled` | Toggle SMS on/off | `true` |
| `notification.whatsapp.enabled` | Toggle WhatsApp on/off | `true` |

### Frontend — `environment.development.ts`

| Variable | Description | Example |
|----------|-------------|---------|
| `apiUrl` | Backend base URL | `http://localhost:8080/api` |

---

## 🧪 Test Credentials

> Created automatically by `DataSeeder.java` on first startup

| Role | Email | Password |
|------|-------|----------|
| Admin | `admin@medicare.com` | `admin123` |
| Doctor | Register → Admin approves | — |
| Patient | Register → Login immediately | — |

---

## 📸 Screenshots

> Add your screenshots here

| Login Page | Admin Dashboard |
|-----------|----------------|
| ![Login](screenshots/login.png) | ![Admin](screenshots/admin-dashboard.png) |

| Book Appointment | Prescription Print |
|-----------------|-------------------|
| ![Book](screenshots/book-appointment.png) | ![Print](screenshots/prescription.png) |

---

## 🔄 How the Flow Works

```
1. Doctor registers
        ↓
2. Admin reviews & approves
        ↓
3. Doctor logs in → adds slots
        ↓
4. Patient registers & logs in
        ↓
5. Patient books a slot
        ↓  📱 SMS + WhatsApp to patient (booking confirmed)
           💬 WhatsApp to doctor (new request)
        ↓
6. Doctor approves appointment
        ↓  📱 SMS + WhatsApp to patient (approved!)
        ↓
7. Appointment takes place
        ↓
8. Doctor creates prescription
        ↓  📱 SMS + WhatsApp to patient (completed + prescription ready)
        ↓
9. Patient views & prints prescription (PDF)
```

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

```bash
# 1. Fork the repository
# 2. Create a feature branch
git checkout -b feature/your-feature-name

# 3. Commit your changes
git commit -m "feat: add your feature description"

# 4. Push to your branch
git push origin feature/your-feature-name

# 5. Open a Pull Request
```

### Commit Convention
```
feat:     New feature
fix:      Bug fix
docs:     Documentation changes
style:    Formatting, no logic change
refactor: Code restructure, no new feature
test:     Adding tests
chore:    Build process or tool changes
```

---

## 🐛 Known Issues & Common Fixes

| Issue | Fix |
|-------|-----|
| `Cannot find module environments` | Run `ng generate environments` |
| `401 on all requests` | Check `authInterceptor` is in `provideHttpClient(withInterceptors([...]))` |
| `Doctor login says pending` | Admin must approve from Doctor Approvals page |
| `setIsActive() not found` | Rename field from `isActive` to `active` in entity |
| `CORS error` | Ensure `corsConfigurationSource()` allows `localhost:4200` |
| `Twilio SMS not sending` | Check phone format — must be `+CountryCodeNumber` e.g. `+919876543210` |
| `WhatsApp not received` | Patient number must join Twilio sandbox first (test mode) |

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

## 👨‍💻 Author

**Shivkumar Verma**
- GitHub: [KurmiShiv](https://github.com/KurmiShiv)
- Email: shivkumarverma408@gmail.com

---

<div align="center">

Made with ❤️ using Angular 19, Spring Boot 3, PostgreSQL & Twilio

⭐ **Star this repo if it helped you!** ⭐

</div>
