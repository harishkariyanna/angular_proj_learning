# 🎓 Learning Path Tracker

<div align="center">

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![.NET](https://img.shields.io/badge/.NET-8.0-purple.svg)
![Angular](https://img.shields.io/badge/Angular-20.1-red.svg)
![Status](https://img.shields.io/badge/status-active-success.svg)

**A comprehensive enterprise solution for tracking employee learning paths, courses, and certifications**

[Features](#-features) • [Architecture](#-architecture) • [Getting Started](#-getting-started) • [API Documentation](#-api-documentation) • [Screenshots](#-screenshots)

</div>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Technology Stack](#-technology-stack)
- [Architecture](#-architecture)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Backend Setup](#backend-setup)
  - [Frontend Setup](#frontend-setup)
- [Project Structure](#-project-structure)
- [API Documentation](#-api-documentation)
- [Database Schema](#-database-schema)
- [Authentication & Authorization](#-authentication--authorization)
- [Testing](#-testing)
- [Deployment](#-deployment)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🌟 Overview

**Learning Path Tracker** is a full-stack enterprise application designed to help organizations manage and track employee learning journeys. The system enables managers to create structured learning paths, assign courses, track progress, and generate certificates upon completion.

### Key Highlights

- 🎯 **Role-Based Access Control** - Separate interfaces for Managers and Employees
- 📊 **Real-Time Analytics** - Track progress with interactive dashboards
- 🏆 **Certificate Generation** - Automated PDF certificate creation with QuestPDF
- 🔐 **Secure Authentication** - JWT-based authentication with refresh tokens
- 📱 **Responsive Design** - Modern UI with Angular Material and PrimeNG
- 🧪 **Comprehensive Testing** - Unit tests with xUnit and Moq
- 📝 **Detailed Logging** - Request/response logging with Serilog

---

## ✨ Features

### 👨‍💼 Manager Features

- ✅ Create and manage learning paths with multiple courses
- ✅ Assign learning paths to employees
- ✅ Track employee progress and completion rates
- ✅ View detailed analytics and reports
- ✅ Manage course content and assessments
- ✅ Generate and view certificates
- ✅ Monitor employee performance metrics

### 👨‍💻 Employee Features

- ✅ View assigned learning paths and courses
- ✅ Complete courses and take assessments
- ✅ Track personal progress and achievements
- ✅ Download earned certificates
- ✅ View learning history and statistics
- ✅ Access course materials and resources
- ✅ Receive notifications for new assignments

### 🔧 Technical Features

- ✅ Clean Architecture with separation of concerns
- ✅ Repository pattern for data access
- ✅ Dependency Injection throughout
- ✅ Entity Framework Core with Code-First migrations
- ✅ RESTful API design
- ✅ CORS configuration for cross-origin requests
- ✅ Comprehensive error handling and logging
- ✅ Input validation with Data Annotations

---

## 🛠 Technology Stack

### Backend

| Technology | Version | Purpose |
|------------|---------|---------|
| **.NET** | 8.0 | Core framework |
| **ASP.NET Core** | 8.0 | Web API framework |
| **Entity Framework Core** | 8.0 | ORM for database operations |
| **SQL Server** | 2019+ | Database |
| **QuestPDF** | Latest | PDF certificate generation |
| **Serilog** | Latest | Structured logging |
| **xUnit** | Latest | Unit testing framework |
| **Moq** | Latest | Mocking framework |
| **JWT Bearer** | Latest | Authentication |

### Frontend

| Technology | Version | Purpose |
|------------|---------|---------|
| **Angular** | 20.1 | Frontend framework |
| **TypeScript** | 5.8 | Programming language |
| **Angular Material** | 20.2 | UI component library |
| **PrimeNG** | 20.3 | Additional UI components |
| **Nebular** | 16.0 | UI theme framework |
| **Chart.js** | 4.5 | Data visualization |
| **RxJS** | 7.8 | Reactive programming |
| **jsPDF** | 3.0 | PDF handling |

---

## 🏗 Architecture

The application follows **Clean Architecture** principles with clear separation of concerns:

```
┌─────────────────────────────────────────────────────────────┐
│                        Presentation Layer                    │
│                    (Angular Frontend + API)                  │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│                      Application Layer                       │
│              (Business Logic & Use Cases)                    │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│                        Domain Layer                          │
│                  (Entities & Interfaces)                     │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│                    Infrastructure Layer                      │
│              (Data Access & External Services)               │
└─────────────────────────────────────────────────────────────┘
```

### Backend Projects

- **learning_path_tracker.Api** - Web API controllers and middleware
- **learning_path_tracker.Application** - Business logic and services
- **learning_path_tracker.Domain** - Domain entities and interfaces
- **learning_path_tracker.Database** - EF Core DbContext and migrations
- **learning_path_tracker.Data** - Repository implementations
- **learning_path_tracker.Common** - Shared utilities
- **learning_path_tracker.UnitTests** - Unit tests

---

## 🚀 Getting Started

### Prerequisites

Before you begin, ensure you have the following installed:

- **.NET SDK 8.0+** - [Download](https://dotnet.microsoft.com/download)
- **Node.js 18+** - [Download](https://nodejs.org/)
- **SQL Server 2019+** - [Download](https://www.microsoft.com/sql-server/sql-server-downloads)
- **Visual Studio 2022** or **VS Code** - [Download](https://visualstudio.microsoft.com/)
- **Git** - [Download](https://git-scm.com/)

### Backend Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/harishkariyanna/angular_proj_learning.git
   cd angular_proj_learning
   ```

2. **Navigate to backend directory**
   ```bash
   cd learning_path_tracker_backend
   ```

3. **Configure database connection**
   
   Copy the example settings file:
   ```bash
   cd learning_path_tracker.Api
   copy appsettings.Example.json appsettings.json
   ```
   
   Edit `appsettings.json` and update:
   - Database connection string
   - JWT secret key (minimum 32 characters)
   - Other configuration as needed

4. **Restore NuGet packages**
   ```bash
   dotnet restore
   ```

5. **Apply database migrations**
   ```bash
   dotnet ef database update --project learning_path_tracker.Database --startup-project learning_path_tracker.Api
   ```

6. **Run the backend**
   ```bash
   cd learning_path_tracker.Api
   dotnet run
   ```
   
   The API will be available at `https://localhost:7001` and `http://localhost:5001`

### Frontend Setup

1. **Navigate to frontend directory**
   ```bash
   cd learning_path_tracker_frontend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure API endpoint**
   
   Edit `src/environments/environment.ts`:
   ```typescript
   export const environment = {
     production: false,
     apiUrl: 'https://localhost:7001/api'
   };
   ```

4. **Run the development server**
   ```bash
   npm start
   ```
   
   The application will be available at `http://localhost:4200`

5. **Build for production**
   ```bash
   npm run build
   ```

---

## 📁 Project Structure

### Backend Structure

```
learning_path_tracker_backend/
├── learning_path_tracker.Api/
│   ├── Controllers/          # API endpoints
│   ├── Middleware/           # Custom middleware
│   ├── Services/             # Application services
│   ├── Attributes/           # Custom attributes
│   ├── Logging/              # Logging configuration
│   ├── Migrations/           # Database migrations
│   ├── wwwroot/              # Static files
│   ├── Program.cs            # Application entry point
│   └── appsettings.json      # Configuration (not in repo)
├── learning_path_tracker.Application/
│   ├── DTOs/                 # Data Transfer Objects
│   ├── Interfaces/           # Service interfaces
│   ├── Services/             # Business logic
│   ├── Constants/            # Application constants
│   └── Utilities/            # Helper utilities
├── learning_path_tracker.Domain/
│   └── Entities/             # Domain models
├── learning_path_tracker.Database/
│   ├── Migrations/           # EF Core migrations
│   └── AppDbContext.cs       # Database context
├── learning_path_tracker.Data/
│   └── Repositories/         # Data access layer
├── learning_path_tracker.Common/
│   └── [Shared utilities]
└── learning_path_tracker.UnitTests/
    └── [Test files]
```

### Frontend Structure

```
learning_path_tracker_frontend/
├── src/
│   ├── app/
│   │   ├── components/       # Reusable components
│   │   ├── services/         # Angular services
│   │   ├── guards/           # Route guards
│   │   ├── interceptors/     # HTTP interceptors
│   │   ├── models/           # TypeScript interfaces
│   │   ├── pages/            # Page components
│   │   │   ├── manager/      # Manager dashboard
│   │   │   └── employee/     # Employee dashboard
│   │   └── app.routes.ts     # Route configuration
│   ├── environments/         # Environment configs
│   ├── index.html            # Main HTML file
│   ├── main.ts               # Application bootstrap
│   └── styles.css            # Global styles
├── angular.json              # Angular configuration
├── package.json              # NPM dependencies
└── tsconfig.json             # TypeScript configuration
```

---

## 📚 API Documentation

### Base URL
```
https://localhost:7001/api
```

### Authentication Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/auth/login` | User login |
| POST | `/auth/register` | User registration |
| POST | `/auth/refresh` | Refresh access token |
| POST | `/auth/logout` | User logout |

### Learning Path Endpoints

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| GET | `/learningpaths` | Get all learning paths | ✅ |
| GET | `/learningpaths/{id}` | Get learning path by ID | ✅ |
| POST | `/learningpaths` | Create learning path | 👨‍💼 Manager |
| PUT | `/learningpaths/{id}` | Update learning path | 👨‍💼 Manager |
| DELETE | `/learningpaths/{id}` | Delete learning path | 👨‍💼 Manager |

### Course Endpoints

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| GET | `/courses` | Get all courses | ✅ |
| GET | `/courses/{id}` | Get course by ID | ✅ |
| POST | `/courses` | Create course | 👨‍💼 Manager |
| PUT | `/courses/{id}` | Update course | 👨‍💼 Manager |
| DELETE | `/courses/{id}` | Delete course | 👨‍💼 Manager |

### Employee Progress Endpoints

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| GET | `/progress/employee/{id}` | Get employee progress | ✅ |
| POST | `/progress/complete` | Mark course complete | 👨‍💻 Employee |
| GET | `/progress/statistics` | Get progress statistics | ✅ |

### Certificate Endpoints

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| GET | `/certificates` | Get all certificates | ✅ |
| GET | `/certificates/{id}` | Get certificate by ID | ✅ |
| GET | `/certificates/{id}/download` | Download certificate PDF | ✅ |
| POST | `/certificates/generate` | Generate certificate | 👨‍💼 Manager |

### Request/Response Examples

**Login Request:**
```json
POST /api/auth/login
{
  "email": "user@example.com",
  "password": "SecurePassword123!"
}
```

**Login Response:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refreshToken": "refresh_token_here",
  "user": {
    "id": 1,
    "name": "John Doe",
    "email": "user@example.com",
    "role": "Employee"
  }
}
```

---

## 🗄 Database Schema

### Core Entities

**Users**
- Id (PK)
- Name
- Email (Unique)
- PasswordHash
- Role (Manager/Employee)
- CreatedAt
- UpdatedAt

**LearningPaths**
- Id (PK)
- Name
- Description
- CreatedBy (FK → Users)
- CreatedAt
- UpdatedAt

**Courses**
- Id (PK)
- Name
- Description
- Duration
- LearningPathId (FK → LearningPaths)
- Order
- CreatedAt
- UpdatedAt

**EmployeeProgress**
- Id (PK)
- EmployeeId (FK → Users)
- CourseId (FK → Courses)
- Status (NotStarted/InProgress/Completed)
- Score
- StartedAt
- CompletedAt

**Certificates**
- Id (PK)
- CertificateId (Unique)
- EmployeeId (FK → Users)
- CourseId (FK → Courses)
- LearningPathId (FK → LearningPaths)
- IssuedAt
- CertificateType

---

## 🔐 Authentication & Authorization

The application uses **JWT (JSON Web Tokens)** for authentication:

### Token Structure
- **Access Token**: Short-lived (60 minutes), used for API requests
- **Refresh Token**: Long-lived (7 days), used to obtain new access tokens

### Roles
- **Manager**: Full access to create, update, delete learning paths and courses
- **Employee**: Access to view and complete assigned courses

### Security Features
- Password hashing with BCrypt
- Token-based authentication
- Role-based authorization
- CORS protection
- Request/response logging
- Input validation

---

## 🧪 Testing

### Running Backend Tests

```bash
cd learning_path_tracker_backend
dotnet test
```

### Test Coverage

The project includes unit tests for:
- ✅ Authentication controller
- ✅ Certificates controller
- ✅ Service layer logic
- ✅ Repository operations

### Testing Tools
- **xUnit** - Testing framework
- **Moq** - Mocking framework
- **FluentAssertions** - Assertion library

---

## 🚢 Deployment

### Backend Deployment (Azure App Service)

1. **Publish the application**
   ```bash
   dotnet publish -c Release -o ./publish
   ```

2. **Deploy to Azure**
   - Create an Azure App Service
   - Configure connection strings in Azure Portal
   - Deploy using Visual Studio or Azure CLI

### Frontend Deployment (Azure Static Web Apps)

1. **Build for production**
   ```bash
   npm run build
   ```

2. **Deploy to Azure**
   - Create Azure Static Web App
   - Configure build settings
   - Deploy from GitHub Actions

### Environment Variables

**Backend:**
- `ConnectionStrings__DefaultConnection`
- `JwtSettings__SecretKey`
- `JwtSettings__Issuer`
- `JwtSettings__Audience`

**Frontend:**
- `API_URL` - Backend API endpoint

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Coding Standards
- Follow C# coding conventions for backend
- Follow Angular style guide for frontend
- Write unit tests for new features
- Update documentation as needed

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👥 Authors

**Harish Kariyanna**
- GitHub: [@harishkariyanna](https://github.com/harishkariyanna)

---

## 🙏 Acknowledgments

- Angular team for the amazing framework
- Microsoft for .NET and Entity Framework Core
- QuestPDF for certificate generation
- All open-source contributors

---

## 📞 Support

For support, email support@learningpathtracker.com or open an issue in the repository.

---

<div align="center">

**⭐ Star this repository if you find it helpful!**

Made with ❤️ by Harish Kariyanna

</div>
