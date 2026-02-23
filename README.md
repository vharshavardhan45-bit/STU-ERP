# Educational ERP System - React + Spring Boot + MySQL

This is the converted Educational ERP System using React.js for the frontend, Spring Boot for the backend, and MySQL as the database.

## 🔄 Migration Changes

### Backend Changes
- **Removed**: H2 in-memory database
- **Added**: MySQL database configuration
- **Updated**: `application.properties` to use MySQL credentials
- **Database URL**: `jdbc:mysql://localhost:3306/edu_erp_db`
- **CORS**: Updated to allow requests from `http://localhost:3000` (React dev server)

### Frontend Changes
- **Removed**: Angular (v19.2.0)
- **Added**: React 18.2.0 with modern tooling
- **Build Tool**: Changed from Angular CLI to Vite
- **State Management**: Zustand for state management
- **HTTP Client**: Axios for API requests
- **Routing**: React Router v6

## 📋 Prerequisites

### Backend
- Java 21 JDK
- Maven 3.9+
- MySQL Server

### Frontend
- Node.js 18+ and npm

## 🚀 Setup Instructions

### 1. Database Setup

```bash
# Login to MySQL
mysql -u root

# Create database and user
CREATE DATABASE edu_erp_db;
CREATE USER 'erp_user'@'localhost' IDENTIFIED BY 'your_password';
GRANT ALL PRIVILEGES ON edu_erp_db.* TO 'erp_user'@'localhost';
FLUSH PRIVILEGES;
```

Update `application.properties` if you use different credentials:
```properties
spring.datasource.username=erp_user
spring.datasource.password=your_password
```

### 2. Backend Setup

```bash
cd edu-erp-backend

# Set JAVA_HOME
set JAVA_HOME=C:\Program Files\Java\jdk-21

# Clean and build
mvnw clean build

# Run the server
mvnw spring-boot:run
```

The backend will start on `http://localhost:8080`

### 3. Frontend Setup

```bash
cd edu-erp-frontend

# Install dependencies
npm install

# Start development server
npm run dev
```

The frontend will start on `http://localhost:3000`

## 📁 Project Structure

### Backend (Spring Boot)
```
edu-erp-backend/
├── src/main/java/com/eduerp/
│   ├── controller/          # REST API endpoints
│   ├── service/             # Business logic
│   ├── entity/              # JPA entities
│   ├── repository/          # Data access layer
│   ├── dto/                 # Data transfer objects
│   ├── security/            # JWT authentication
│   └── config/              # Spring configuration
└── resources/
    └── application.properties  # Configuration
```

### Frontend (React)
```
edu-erp-frontend/
├── src/
│   ├── core/
│   │   ├── services/        # API service
│   │   ├── stores/          # Zustand state management
│   │   └── guards/          # Route protection
│   ├── features/
│   │   ├── auth/            # Login/Register pages
│   │   ├── student/         # Student dashboard
│   │   ├── teacher/         # Teacher dashboard
│   │   └── admin/           # Admin dashboard
│   ├── App.jsx              # Main app component
│   └── main.jsx             # Entry point
└── vite.config.js           # Vite configuration
```

## 🔐 Security

- JWT token-based authentication
- CORS configured for frontend origin
- Protected routes using React Router
- HttpOnly cookies for token storage (recommended for production)

## 📝 API Endpoints

### Authentication
- `POST /api/auth/login` - User login
- `POST /api/auth/register` - User registration
- `POST /api/auth/refresh` - Refresh JWT token

### User Management
- `GET /api/users/profile` - Get user profile
- `PUT /api/users/profile` - Update profile

### Student
- `GET /api/attendance/student` - Student attendance
- `GET /api/courses/student` - Enrolled courses
- `GET /api/grades/student` - Student grades
- `GET /api/schedules/student` - Class schedule

### Teacher
- `GET /api/courses/teacher` - Teacher's classes
- `GET /api/students/course/{courseId}` - Class students
- `POST /api/grades` - Post grades
- `POST /api/attendance` - Mark attendance

### Admin
- `GET /api/users` - List all users
- `POST /api/users` - Create new user
- `PUT /api/users/{id}` - Update user
- `DELETE /api/users/{id}` - Delete user

## 🛠️ Development

### Hot Reload
Both backend and frontend support hot reload:
- **Backend**: Spring Boot DevTools enabled
- **Frontend**: Vite HMR enabled

### Building for Production

Frontend:
```bash
npm run build
```

Backend:
```bash
mvnw clean package -DskipTests
java -jar target/edu-erp-backend-1.0.0.jar
```

## 📦 Dependencies Updated

### Backend
- Spring Boot 3.4.0
- Spring Security 6.4.1
- MySQL Connector 9.1.0
- Lombok for code generation
- JJWT for JWT handling

### Frontend
- React 18.2.0
- React Router DOM 6.20.0
- Axios 1.6.0
- Zustand 4.4.0
- Vite 5.0.0
- Sass 1.69.0

## 🐛 Troubleshooting

### MySQL Connection Error
- Ensure MySQL server is running
- Check credentials in `application.properties`
- Verify database exists: `create-drop` will auto-create tables on first run

### CORS Error in Frontend
- Backend CORS configuration allows `http://localhost:3000`
- Check that both frontend and backend are running on correct ports

### Node Dependencies Issue
```bash
rm -rf node_modules package-lock.json
npm install
```

## 📚 Additional Resources

- [React Documentation](https://react.dev)
- [Spring Boot Documentation](https://spring.io/projects/spring-boot)
- [MySQL Documentation](https://dev.mysql.com/doc/)
- [Vite Documentation](https://vitejs.dev)

## 📄 License

This project is part of the Educational ERP System.
