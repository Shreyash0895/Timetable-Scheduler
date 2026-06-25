# 📚 Automatic Timetable Scheduler

> An intelligent, full-stack timetable scheduling system for schools and colleges with drag-and-drop interface, real-time synchronization, and advanced conflict resolution.

## 🎯 Features

### Core Functionality
- **Smart Timetable Generation**: Automatic scheduling with conflict detection
- **Drag-and-Drop Interface**: Intuitive UI for faculty and room management
- **Subject Teachers Management**: Display teacher availability and prevent conflicts
- **Role-Based Access Control**: Separate dashboards for Admins, Department Heads, and Teachers
- **Multi-Institution Support**: Manage multiple schools/colleges in one system

### Advanced Features
- **PDF Report Export**: Generate and download timetables as PDF files
- **Google Calendar Integration**: Sync schedules with Google Calendar
- **Offline Access**: Service Worker support for offline functionality
- **Real-Time Notifications**: Alert system for schedule changes and conflicts
- **Substitute Teacher Assignment**: Auto-notify substitutes when teachers are absent
- **Availability Management**: Track teacher availability and room bookings
- **Conflict Resolution**: Automatic detection and prevention of scheduling conflicts
- **Audit Trail**: Track all schedule modifications

---

## 📋 Project Structure

```
AutomaticTimetableScheduler/
├── backend/                          # Java Spring Boot Backend
│   ├── src/
│   │   ├── main/java/
│   │   │   └── com/timetable/
│   │   │       ├── controller/       # REST Controllers
│   │   │       ├── service/          # Business Logic
│   │   │       ├── repository/       # Database Layer
│   │   │       ├── model/            # Entity Classes
│   │   │       ├── dto/              # Data Transfer Objects
│   │   │       ├── config/           # Configuration Classes
│   │   │       ├── security/         # Authentication & Authorization
│   │   │       ├── util/             # Utility Classes
│   │   │       └── TimetableSchedulerApplication.java
│   │   └── resources/
│   │       ├── application.yml       # Configuration
│   │       └── db/migration/         # Database scripts
│   ├── pom.xml                       # Maven Dependencies
│   └── README.md
│
├── frontend/                         # React Frontend
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   │   ├── Auth/
│   │   │   ├── Dashboard/
│   │   │   ├── Timetable/
│   │   │   ├── Faculty/
│   │   │   ├── Rooms/
│   │   │   ├── Notifications/
│   │   │   └── Common/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── utils/
│   │   ├── hooks/
│   │   ├── context/
│   │   ├── styles/
│   │   ├── App.js
│   │   └── index.js
│   ├── public/service-worker.js      # Offline Support
│   ├── package.json
│   └── README.md
│
├── database/
│   ├── schema.sql                    # Database Schema
│   ├── initial-data.sql              # Sample Data
│   └── migration/
│
└── docs/
    ├── API_DOCUMENTATION.md
    ├── DATABASE_DESIGN.md
    └── ARCHITECTURE.md
```

---

## 🛠️ Tech Stack

| Component | Technology | Version |
|-----------|-----------|---------|
| **Backend** | Java Spring Boot | 3.1+ |
| **Frontend** | React + Redux | 18.0+ |
| **Database** | PostgreSQL / MySQL | 13+ / 8.0+ |
| **Authentication** | JWT + Spring Security | Latest |
| **API** | RESTful + WebSocket | HTTP/2 |
| **PDF Export** | iText / PDFBox | Latest |
| **Calendar API** | Google Calendar API | v3 |
| **Offline** | Service Worker | W3C Standard |
| **UI Components** | Material-UI / React-DnD | Latest |
| **Messaging** | WebSocket (Spring) | Latest |

---

## 📊 Database Comparison: PostgreSQL vs MySQL

| Feature | PostgreSQL | MySQL |
|---------|-----------|-------|
| **ACID Compliance** | Full Support | Full Support (InnoDB) |
| **JSON Support** | Native (Advanced) | Basic |
| **Advanced Data Types** | Arrays, Ranges, HStore | Limited |
| **Full-Text Search** | Excellent | Good |
| **Performance** | Excellent (Complex Queries) | Good (Simple Queries) |
| **Scalability** | Excellent | Good |
| **Community** | Strong | Very Large |
| **Learning Curve** | Moderate | Easier |

**Recommendation**: **PostgreSQL** - Better for complex timetable queries and advanced features.

---

## 🚀 Quick Start

### Prerequisites
```bash
# Java
Java 17+

# Node.js & npm
Node.js 16+
npm 8+

# Database
PostgreSQL 13+ OR MySQL 8.0+

# Tools
Maven 3.8+
Git 2.30+
```

### Backend Setup

```bash
cd backend

# Install dependencies
mvn clean install

# Configure database
# Edit src/main/resources/application.yml

# Run migrations
mvn flyway:migrate

# Start the server
mvn spring-boot:run

# API runs on: http://localhost:8080
```

### Frontend Setup

```bash
cd frontend

# Install dependencies
npm install

# Create .env file
cp .env.example .env

# Configure environment variables
# Update API_BASE_URL=http://localhost:8080

# Start development server
npm start

# App runs on: http://localhost:3000
```

---

## 🔐 Authentication & Authorization

### Roles & Permissions

| Role | Permissions |
|------|------------|
| **Admin** | Full system access, user management, institution configuration |
| **Department Head** | Manage department timetables, faculty, rooms |
| **Faculty** | View own schedule, mark availability, submit change requests |
| **Student** | View timetables, sync to calendar |

---

## 📱 Key Modules

### 1. **Authentication Module**
- JWT-based authentication
- Role-based access control
- Secure password management
- Session management

### 2. **Timetable Management**
- Automatic schedule generation
- Drag-and-drop interface
- Conflict detection & resolution
- Schedule versioning

### 3. **Faculty Management**
- Teacher profiles with credentials
- Availability management
- Subject assignments
- Substitute teacher mapping

### 4. **Room Management**
- Room capacity tracking
- Availability calendar
- Resource allocation

### 5. **Notification System**
- Real-time notifications via WebSocket
- Email notifications
- Push notifications
- Notification preferences

### 6. **Google Calendar Integration**
- OAuth2 authentication
- Two-way sync
- Event management

### 7. **Offline Support**
- Service Worker for offline access
- Local data caching
- Sync when online

### 8. **PDF Export**
- Multi-format export
- Custom templates
- Batch generation

---

## 🔌 API Endpoints Overview

### Authentication
```
POST   /api/auth/register       - Register new user
POST   /api/auth/login          - Login
POST   /api/auth/refresh        - Refresh token
POST   /api/auth/logout         - Logout
```

### Timetables
```
GET    /api/timetables          - List all timetables
POST   /api/timetables          - Create timetable
PUT    /api/timetables/{id}     - Update timetable
DELETE /api/timetables/{id}     - Delete timetable
GET    /api/timetables/{id}/conflicts - Get conflicts
POST   /api/timetables/{id}/generate  - Auto-generate schedule
```

### Faculty
```
GET    /api/faculty             - List faculty
POST   /api/faculty             - Add faculty
PUT    /api/faculty/{id}        - Update faculty
DELETE /api/faculty/{id}        - Delete faculty
PUT    /api/faculty/{id}/availability - Update availability
GET    /api/faculty/{id}/schedule - Get faculty schedule
```

### Rooms
```
GET    /api/rooms               - List rooms
POST   /api/rooms               - Add room
PUT    /api/rooms/{id}          - Update room
GET    /api/rooms/{id}/availability - Room availability
```

### Notifications
```
GET    /api/notifications       - Get notifications
POST   /api/notifications/{id}/read - Mark as read
PUT    /api/notifications/{id}/subscribe - Subscribe to type
```

### Export
```
POST   /api/export/pdf          - Generate PDF
POST   /api/export/excel        - Generate Excel
GET    /api/export/status/{id}  - Check export status
```

---

## 🔄 WebSocket Events

### Real-Time Updates
```javascript
// Client connects
socket.emit('subscribe', { timetableId: '123' })

// Server broadcasts
socket.emit('schedule-updated', { data })
socket.emit('teacher-unavailable', { data })
socket.emit('conflict-detected', { data })
socket.emit('schedule-exported', { data })
```

---

## 📦 Installation & Deployment

### Development Deployment
```bash
# Terminal 1: Backend
cd backend && mvn spring-boot:run

# Terminal 2: Frontend
cd frontend && npm start
```

### Production Deployment

**Backend**
```bash
# Build JAR
mvn clean package -DskipTests

# Deploy to server
java -jar target/timetable-scheduler-1.0.0.jar
```

**Frontend**
```bash
# Build
npm run build

# Deploy to CDN/Static host
# Or use Docker
docker build -t timetable-frontend .
docker run -p 3000:3000 timetable-frontend
```

**Docker Compose**
```bash
docker-compose up -d
```

---

## 🔒 Security Features

- **JWT Authentication**: Stateless, secure token-based auth
- **HTTPS/TLS**: All communications encrypted
- **CORS Configuration**: Restricted cross-origin requests
- **Input Validation**: Server-side validation for all inputs
- **SQL Injection Prevention**: Parameterized queries
- **XSS Protection**: React's built-in protection + CSP headers
- **Rate Limiting**: API rate limiting per user
- **Audit Logging**: Track all system changes

---

## 📊 Database Schema Highlights

### Key Tables
- **Users**: User accounts and profiles
- **Institutions**: School/College information
- **Departments**: Department details
- **Subjects**: Course/Subject information
- **Faculty**: Teacher information and qualifications
- **Rooms**: Classroom/Lab details
- **TimeSlots**: Available time slots
- **Schedules**: Generated timetable entries
- **Availability**: Faculty and room availability
- **Notifications**: User notifications
- **AuditLog**: System audit trail
- **SubstituteTeachers**: Substitute mapping

---

## 🧪 Testing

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

## 📖 Documentation

- **[API Documentation](./docs/API_DOCUMENTATION.md)** - Complete API reference
- **[Database Design](./docs/DATABASE_DESIGN.md)** - ER diagrams and schema details
- **[Architecture Guide](./docs/ARCHITECTURE.md)** - System architecture and design patterns

---

## 🤝 Contributing

1. Fork the repository
2. Create feature branch: `git checkout -b feature/amazing-feature`
3. Commit changes: `git commit -m 'Add amazing feature'`
4. Push to branch: `git push origin feature/amazing-feature`
5. Open Pull Request

---


## 👥 Support

- **Issues**: [GitHub Issues](https://github.com/yourusername/timetable-scheduler/issues)

- **Documentation**: [Wiki](https://github.com/yourusername/timetable-scheduler/wiki)

---

## 🎓 About

Developed for educational institutions to streamline timetable management with intelligent automation and user-friendly interface.

**Version**: 1.0.0  
**Last Updated**: 2026  
**Author**: Shreyash Jokare

---

## 🔮 Roadmap

- [ ] Mobile App (React Native)
- [ ] AI-powered schedule optimization
- [ ] Multi-language support
- [ ] Advanced analytics & reporting
- [ ] Video conferencing integration
- [ ] Parent portal
- [ ] Attendance integration
- [ ] Grade integration