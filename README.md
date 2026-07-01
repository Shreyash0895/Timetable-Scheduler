# Automatic Timetable Scheduler

A comprehensive, intelligent timetable scheduling system for schools and colleges with automated conflict resolution, real-time notifications, and multi-platform support.

## 📋 Project Overview

The Automatic Timetable Scheduler is an enterprise-grade application designed to streamline the complex process of creating and managing academic timetables. It eliminates scheduling conflicts, manages resource allocation, and provides real-time notifications to all stakeholders.

### Key Features

- **Intelligent Scheduling**: Automatic conflict detection and resolution
- **Drag-and-Drop Interface**: Intuitive faculty and room management
- **Teacher Availability Tracking**: Real-time availability status with emergency substitutions
- **Multi-Role Access Control**: Role-based authentication (Admin, Department Head, Faculty, Student)
- **Google Calendar Integration**: Seamless sync with Google Calendar
- **Notification System**: Real-time alerts for schedule changes
- **PDF Export**: Generate comprehensive reports and schedules
- **Offline Support**: Service worker for offline access and sync
- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile
- **Emergency Management**: Automatic substitute teacher notification for absences

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────────────┐
│                   Frontend Layer                     │
│  React.js + TypeScript + Tailwind CSS              │
│  Drag-Drop (React-DnD)  Service Worker  Redux      │
└─────────────────────────────────────────────────────┘
                          ↕
                    REST API Layer
                 (Spring Boot - Port 8080)
                          ↕
┌─────────────────────────────────────────────────────┐
│                   Backend Layer                      │
│  Spring Boot + Spring Security + JPA/Hibernate     │
│  JWT Authentication  RESTful APIs  WebSocket        │
└─────────────────────────────────────────────────────┘
                          ↕
┌─────────────────────────────────────────────────────┐
│                  Database Layer                      │
│  PostgreSQL (or MySQL) with optimized schema       │
│  Indexes for O(1) lookups  Constraints              │
└─────────────────────────────────────────────────────┘
```

## 📁 Project Structure

```
timetable-scheduler/
├── README.md (this file)
├── ARCHITECTURE.md
├── SETUP.md
│
├── backend/                          # Java/Spring Boot
│   ├── pom.xml
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/scheduler/
│   │   │   │   ├── config/              # Spring Config, Security, WebSocket
│   │   │   │   ├── controller/          # REST API Controllers
│   │   │   │   ├── service/             # Business Logic
│   │   │   │   ├── repository/          # Database Access (JPA)
│   │   │   │   ├── model/               # JPA Entities
│   │   │   │   ├── dto/                 # Data Transfer Objects
│   │   │   │   ├── exception/           # Custom Exceptions
│   │   │   │   ├── util/                # Utility Classes
│   │   │   │   ├── scheduler/           # Scheduling Algorithms
│   │   │   │   └── SchedulerApplication.java
│   │   │   └── resources/
│   │   │       ├── application.yml      # Main Config
│   │   │       ├── application-dev.yml  # Dev Config
│   │   │       ├── application-prod.yml # Prod Config
│   │   │       └── db/migration/        # Liquibase/Flyway Scripts
│   │   └── test/                        # Unit & Integration Tests
│   └── Dockerfile
│
├── frontend/                         # React/TypeScript
│   ├── package.json
│   ├── tsconfig.json
│   ├── vite.config.ts               # Vite Configuration
│   ├── public/
│   │   ├── index.html
│   │   ├── manifest.json            # PWA Manifest
│   │   └── service-worker.js        # Offline Support
│   ├── src/
│   │   ├── pages/                   # Page Components
│   │   │   ├── Login.tsx
│   │   │   ├── Dashboard.tsx
│   │   │   ├── TimetableBuilder.tsx # Main Scheduler
│   │   │   ├── TeacherManagement.tsx
│   │   │   ├── RoomManagement.tsx
│   │   │   ├── Reports.tsx
│   │   │   └── Settings.tsx
│   │   ├── components/              # Reusable Components
│   │   │   ├── Scheduler/
│   │   │   │   ├── SchedulerGrid.tsx
│   │   │   │   ├── DragDropScheduler.tsx
│   │   │   │   ├── TeacherAvailability.tsx
│   │   │   │   └── ConflictResolver.tsx
│   │   │   ├── Notifications/
│   │   │   │   ├── NotificationPanel.tsx
│   │   │   │   ├── NotificationBell.tsx
│   │   │   │   └── NotificationCenter.tsx
│   │   │   ├── Auth/
│   │   │   │   ├── ProtectedRoute.tsx
│   │   │   │   ├── RoleBasedAccess.tsx
│   │   │   │   └── LoginForm.tsx
│   │   │   └── Common/
│   │   │       ├── Header.tsx
│   │   │       ├── Sidebar.tsx
│   │   │       ├── Modal.tsx
│   │   │       └── LoadingSpinner.tsx
│   │   ├── hooks/                   # Custom React Hooks
│   │   │   ├── useAuth.ts
│   │   │   ├── useTimetable.ts
│   │   │   ├── useNotifications.ts
│   │   │   └── useGoogleCalendar.ts
│   │   ├── services/                # API Services
│   │   │   ├── api.ts               # Axios Instance
│   │   │   ├── authService.ts
│   │   │   ├── schedulerService.ts
│   │   │   ├── notificationService.ts
│   │   │   └── googleCalendarService.ts
│   │   ├── store/                   # Redux Store
│   │   │   ├── store.ts
│   │   │   ├── slices/
│   │   │   │   ├── authSlice.ts
│   │   │   │   ├── schedulerSlice.ts
│   │   │   │   ├── notificationSlice.ts
│   │   │   │   └── uiSlice.ts
│   │   │   └── middleware/
│   │   ├── types/                   # TypeScript Type Definitions
│   │   │   └── index.ts
│   │   ├── styles/                  # Global Styles
│   │   │   ├── globals.css
│   │   │   ├── variables.css
│   │   │   └── animations.css
│   │   ├── utils/                   # Utility Functions
│   │   │   ├── dateUtils.ts
│   │   │   ├── validation.ts
│   │   │   └── exportUtils.ts
│   │   ├── App.tsx
│   │   └── main.tsx
│   ├── Dockerfile
│   └── .dockerignore
│
├── docker-compose.yml
├── .gitignore
└── docs/
    ├── API_DOCUMENTATION.md
    ├── DATABASE_SCHEMA.md
    ├── SETUP_INSTRUCTIONS.md
    └── DEPLOYMENT.md
```

## 🛠️ Technology Stack

### Backend
- **Framework**: Spring Boot 3.x
- **Language**: Java 17+
- **ORM**: Spring Data JPA + Hibernate
- **Database**: PostgreSQL 14+ (or MySQL 8.0+)
- **Authentication**: Spring Security + JWT
- **Real-time**: WebSocket (Spring WebSocket)
- **Email**: Spring Mail
- **Task Scheduling**: Spring Scheduler
- **PDF Generation**: iText / Apache PDFBox
- **Testing**: JUnit 5, Mockito, TestContainers
- **Build Tool**: Maven

### Frontend
- **Framework**: React 18.x
- **Language**: TypeScript 5.x
- **Styling**: Tailwind CSS + Shadcn/ui
- **State Management**: Redux Toolkit
- **Drag-Drop**: React-DnD
- **HTTP Client**: Axios
- **Form Handling**: React Hook Form
- **Validation**: Zod
- **PWA**: Service Workers
- **Build Tool**: Vite
- **Package Manager**: npm/yarn

### Infrastructure
- **Containerization**: Docker + Docker Compose
- **API Documentation**: Swagger/OpenAPI 3.0

## 📋 Database Schema (PostgreSQL/MySQL)

### Core Tables
- **users** - User accounts with roles
- **roles** - Permission definitions
- **departments** - Academic departments
- **subjects** - Course subjects
- **teachers** - Faculty members with availability
- **rooms** - Classroom/lab information
- **timetables** - Master schedule records
- **schedule_slots** - Individual time slots
- **attendance** - Teacher presence tracking
- **notifications** - System notifications
- **google_calendar_sync** - Calendar integration
- **audit_logs** - Activity tracking

## 🚀 Quick Start

### Prerequisites
- Java 17+
- Node.js 16+
- PostgreSQL 14+ (or MySQL 8.0+)
- Docker & Docker Compose (optional)
- Git

### Backend Setup

```bash
# Navigate to backend directory
cd backend

# Configure application.yml
cp src/main/resources/application.yml.example src/main/resources/application.yml
# Edit application.yml with your database credentials

# Build the project
mvn clean build

# Run the application
mvn spring-boot:run

# Access API documentation
# http://localhost:8080/swagger-ui.html
```

### Frontend Setup

```bash
# Navigate to frontend directory
cd frontend

# Install dependencies
npm install

# Create .env file
cp .env.example .env
# Configure API_BASE_URL and other variables

# Start development server
npm run dev

# Build for production
npm run build
```

### Using Docker Compose

```bash
# Navigate to root directory
cd timetable-scheduler

# Start all services
docker-compose up -d

# Access the application
# Frontend: http://localhost:3000
# Backend API: http://localhost:8080
# PostgreSQL: localhost:5432

# View logs
docker-compose logs -f

# Stop services
docker-compose down
```

## 📚 Key Features Documentation

### 1. **Role-Based Access Control**
- Admin: Full system access
- Department Head: Department management
- Faculty: Personal schedule view, availability updates
- Student: View timetables, calendar integration

### 2. **Automatic Conflict Detection**
- Teacher double-booking prevention
- Room availability checking
- Student class overlap detection
- Automatic resolution suggestions

### 3. **Drag-and-Drop Scheduling**
- Visual grid-based timetable
- Drag slots to reassign
- Real-time validation
- Undo/Redo functionality

### 4. **Teacher Availability Management**
- Weekly availability templates
- Emergency status indicators
- Substitute teacher pool
- Auto-notification on absence

### 5. **Notification System**
- Real-time WebSocket updates
- Email notifications
- In-app notifications
- Google Calendar sync notifications

### 6. **PDF Export**
- Individual timetables
- Department schedules
- Class schedules
- Custom reports with filters

### 7. **Offline Support**
- Service Worker caching
- Offline schedule viewing
- Queue for offline submissions
- Auto-sync when online

### 8. **Google Calendar Integration**
- OAuth 2.0 authentication
- Two-way sync
- Automatic event updates
- Duplicate event prevention

## 🔐 Security Features

- JWT-based authentication
- Role-based authorization
- CORS configuration
- CSRF protection
- Input validation and sanitization
- SQL injection prevention (JPA)
- Rate limiting
- Secure password hashing (BCrypt)
- Audit logging

## 📊 API Endpoints Summary

- **Authentication**: `/api/auth/*`
- **Timetable Management**: `/api/timetables/*`
- **Teacher Management**: `/api/teachers/*`
- **Room Management**: `/api/rooms/*`
- **Notifications**: `/api/notifications/*`
- **Reports & Export**: `/api/reports/*`

*Complete API documentation available in API_DOCUMENTATION.md*

## 🧪 Testing

```bash
# Backend Tests
cd backend
mvn test

# Frontend Tests
cd frontend
npm test
npm run test:coverage
```

## 📦 Deployment

See DEPLOYMENT.md for comprehensive deployment instructions for:
- Docker Deployment
- Kubernetes
- AWS/GCP/Azure
- Traditional Server Setup

## 🤝 Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open Pull Request

