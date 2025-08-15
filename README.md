# Personal Expense Tracker

A comprehensive expense tracking application built with modern technologies for personal financial management.

## 🚀 Features
- User registration and authentication
- Add, edit, delete expenses with categories
- Budget management and monitoring
- Real-time expense notifications
- Analytics and reporting dashboard
- Multi-database architecture

## 🛠️ Tech Stack
- **Backend**: Java 17, Spring Boot 3.x, Spring Security, Spring Data JPA
- **Frontend**: React 18+, Material-UI
- **Databases**:
    - PostgreSQL (AWS RDS) - User data, budgets
    - MongoDB - Expense documents, logs
    - InfluxDB - Time-series analytics
- **Messaging**: Apache Kafka
- **Monitoring**: Grafana, Prometheus
- **Build Tool**: Gradle
- **Cloud**: AWS RDS

## 📋 Setup Instructions

### Prerequisites
- Java 17+
- Docker Desktop
- Node.js 18+
- AWS Account (for RDS)

### Backend Setup
1. Configure AWS RDS PostgreSQL database
2. Update `application.properties` with your database credentials
3. Run `./gradlew bootRun`

### Frontend Setup
1. `cd frontend/`
2. `npm install`
3. `npm start`

### Docker Services
1. `docker-compose up -d` (MongoDB, Kafka, InfluxDB, Grafana)

## 🔧 Development Status
- [x] Project setup with Spring Boot and Gradle
- [x] AWS RDS PostgreSQL integration
- [ ] User authentication and registration
- [ ] Expense CRUD operations
- [ ] Budget management
- [ ] Real-time notifications with Kafka
- [ ] React frontend
- [ ] Analytics dashboard

## 📝 License
Open source - free to use for personal projects.
