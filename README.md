# 🩺 Dr-Home — Backend API

The REST API behind **Dr-Home**, a healthcare platform that connects patients with doctors. Patients can search for doctors by specialization and location, browse clinics and schedules, book appointments, and review doctors. Doctors manage their clinics, schedules, and patient visits. Admins manage users, doctors, reviews, and support messages. The API is built with **ASP.NET Core (.NET 9)**, **EF Core**, and **SQL Server**, with **Hangfire** for background processing.

> 🖥️ **Frontend repository:** [DrHome-Frontend](https://github.com/DrHome-MU/DrHome-Frontend) (React)

![.NET](https://img.shields.io/badge/.NET-9.0-512BD4?logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white)
![EF Core](https://img.shields.io/badge/EF%20Core-9.0-512BD4)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?logo=microsoftsqlserver&logoColor=white)
![Hangfire](https://img.shields.io/badge/Hangfire-1.8-2C3E50)
![JWT](https://img.shields.io/badge/Auth-JWT-000000?logo=jsonwebtokens&logoColor=white)
![Swagger](https://img.shields.io/badge/Swagger-85EA2D?logo=swagger&logoColor=black)

---

## ✨ Features

**Patients**
- Register with an **email verification code**, log in, reset a forgotten password, and manage a profile
- Search and filter doctors, and view doctor clinics, schedules, and ratings
- Book, update, and cancel appointments, and see appointment history
- Rate and review doctors that they visited

**Doctors**
- Manage clinics (add, update, delete) and working schedules per clinic
- View appointments, mark them as done, and record visit details
- Update their profile and picture
- Report inappropriate reviews

**Admins**
- Add doctors (credentials are emailed automatically), manage specializations
- View, ban (for a number of days), and re-enable users
- Review reported reviews and delete them
- Read and answer user support messages by email

**Platform**
- Role-based authorization (`Patient`, `Doctor`, `Admin`) with **JWT**
- **Background job** that runs daily to remove expired schedules and deactivate their appointments
- **Arabic and English** localization (Arabic is the default)
- HTML email templates (verification code, reset password, doctor credentials, admin response)
- Profile picture upload with validation (JPG, JPEG, PNG; 1 MB max; blocked file signatures)
- Global exception handling with `ProblemDetails`, request logging with **Serilog**
- Swagger UI with XML documentation

## 🧰 Tech Stack

| Area | Technologies |
|---|---|
| Framework | ASP.NET Core 9 Web API, C# |
| Data | Entity Framework Core 9, SQL Server, LINQ |
| Auth | JWT Bearer, BCrypt password hashing |
| Validation & mapping | FluentValidation, Mapster |
| Background jobs | Hangfire (SQL Server storage) |
| Email | MailKit (SMTP) |
| Logging | Serilog |
| Docs | Swagger / Swashbuckle |

## 🏗️ Architecture

A layered architecture with a **Service layer**, a **Unit of Work**, and generic services on top of EF Core.

```text
DrHomeBackend/Dr-Home/
├── Controllers/        # API endpoints (Auth, Doctors, Clinics, Schedules, Appointments, Reviews, ...)
├── Services/           # Business logic (interfaces + implementations)
├── Helpers/            # Feature helpers and app startup configuration
├── UnitOfWork/         # Unit of Work over the DbContext
├── Data/               # AppDbContext, entities, EF configurations, cities and regions JSON
├── DTOs/               # Request/response models and FluentValidation validators
├── Mapping/            # Mapster configurations
├── Authentication/     # JWT provider and options
├── BackgroundJobs/     # Hangfire jobs (expired schedules cleanup)
├── Email Sender/       # MailKit email service
├── Templates/          # HTML email templates
├── File Manager/       # Image upload handling
├── Errors/             # Global exception handler
└── Settings/           # File upload rules
```

## 🔌 API Overview

All routes are under `/api`. 🔒 means a JWT is required.

| Area | Endpoints |
|---|---|
| **Auth** | `POST /Auth/register`, `POST /Auth/login`, `POST /Auth/active-account`, `POST /Auth/resend-verfication-code`, `POST /Auth/forget-password`, `PUT /Auth/reset-password`, 🔒 `PUT /Auth/ChangePassword`, 🔒 `GET/PUT /Auth/Profile` |
| **Users (admin)** | 🔒 `GET /Auth/GetAll`, `PUT /Auth/PanUser/{id}`, `PUT /Auth/EnableUser/{id}` |
| **Doctors** | 🔒 `GET /Doctors`, `POST /Doctors/FilterDoctors`, 🔒 `POST /Doctors` (Admin), 🔒 `PUT /Doctors`, `PUT /Doctors/updatePicture`, 🔒 `DELETE /Doctors` (Admin) |
| **Clinics** | 🔒 `POST /Clinics`, `GET /Clinics/{DoctorId}`, `PUT /Clinics/{ClinicId}`, `DELETE /Clinics/{ClinicId}` |
| **Schedules** | 🔒 `GET/POST /Doctors/{DoctorId}/Clinics/{ClinicId}/Schedules`, `PUT/DELETE .../Schedules/{ScheduleId}` |
| **Appointments** | 🔒 `POST /Schedules/{ScheduleId}/Appointments` (Patient), `GET /Doctors/{DoctorId}/Appointments`, `GET /Patients/{PatientId}/Appointments`, `PUT /Appointments/{id}/toggleActive`, `PUT /Appointments/{id}/toggleDone` |
| **Reviews** | `POST /Reviews` (Patient), `GET /Reviews/{DoctorId}`, `GET /Reviews/AverageRating`, `PUT /Reviews/ReportReview/{id}`, `GET /Reviews/GetReportedReviews` (Admin) |
| **Lookups** | `GET /Cities`, `GET /Regions`, `GET /Regions/{CityId}`, `GET /Specializations` |
| **Support** | `POST /Support/Contact/Messages`, 🔒 `GET /Support/Contact/Messages` (Admin), `POST /Support/Contact/Messages/{id}/response` (Admin) |

The full contract is available in **Swagger UI** at `/swagger`.

## 🚀 Getting Started

### Prerequisites

- [.NET 9 SDK](https://dotnet.microsoft.com/download/dotnet/9.0)
- SQL Server (local or remote)
- An SMTP account (for example, Gmail with an app password)

### 1. Clone

```bash
git clone https://github.com/DrHome-MU/DrHome-Backend.git
cd DrHome-Backend/DrHomeBackend/Dr-Home
```

### 2. Configure

`appsettings.json` is not included in the repository. Create it in the `Dr-Home` folder, or use [user secrets](https://learn.microsoft.com/aspnet/core/security/app-secrets) for the sensitive values. **Never commit real secrets.**

```json
{
  "ConnectionStrings": {
    "host": "Server=localhost;Database=DrHome;Trusted_Connection=True;TrustServerCertificate=True;"
  },
  "Jwt": {
    "Issuer": "DrHomeProvider",
    "Audience": "DrHomeConsumer",
    "DurationTime": 60,
    "Key": "a-long-random-secret-at-least-32-characters"
  },
  "EmailData": {
    "Email": "your-email@example.com",
    "Password": "your-smtp-app-password",
    "Host": "smtp.gmail.com",
    "Port": "587"
  },
  "Serilog": {
    "MinimumLevel": { "Default": "Information" },
    "WriteTo": [{ "Name": "Console" }]
  }
}
```

### 3. Create the database

The repository does not include migrations, so create the first one:

```bash
dotnet tool install --global dotnet-ef
dotnet ef migrations add InitialCreate
dotnet ef database update
```

Hangfire creates its own tables automatically on first run.

### 4. Create the first admin

The API has no seeding. Insert the first `Admin` user directly in the `Users` table (with `role = 'Admin'` and a **BCrypt-hashed** password). After that, the admin can add doctors from the API or the dashboard, and doctors receive their credentials by email.

### 5. Run

```bash
dotnet run
```

| URL | Purpose |
|---|---|
| `http://localhost:3000/swagger` | Swagger UI |
| `http://localhost:3000/jobs` | Hangfire dashboard |

> ⚠️ The Hangfire dashboard is open to everyone and CORS allows any origin. Restrict both before deploying to production.

## 🔗 Related

- **Frontend (React):** https://github.com/DrHome-MU/DrHome-Frontend

## 👤 Author

**Khaled Mohammed** — Backend Developer
[GitHub](https://github.com/KHALEDMO07) · [LinkedIn](https://www.linkedin.com/in/khaled-mohammed07)

Graduation project, Faculty of Science, Minya University.
