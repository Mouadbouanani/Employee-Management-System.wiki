# Wiki du Système de Gestion des Employés

## Acceuil
Bienvenue sur le wiki du projet Employee Management System ! Ce référentiel contient toute la documentation relative à notre application de gestion des employés basée sur Spring Boot.

## Table of Contents
- [[Présentation du projet](https://claude.ai/chat/9bc2d2b9-46a1-4440-9ef0-18ae2ac321d1#project-overview)](#Présentation du projet)
- [[Spécifications techniques](https://claude.ai/chat/9bc2d2b9-46a1-4440-9ef0-18ae2ac321d1#technical-specifications)](#technical-specifications)
- [[Exigences fonctionnelles](https://claude.ai/chat/9bc2d2b9-46a1-4440-9ef0-18ae2ac321d1#functional-requirements)](#functional-requirements)
- [[Exigences non fonctionnelles](https://claude.ai/chat/9bc2d2b9-46a1-4440-9ef0-18ae2ac321d1#non-functional-requirements)](#non-functional-requirements)
- [[CI/CD Pipeline](https://claude.ai/chat/9bc2d2b9-46a1-4440-9ef0-18ae2ac321d1#cicd-pipeline)](#cicd-pipeline)
- [[Getting Started](https://claude.ai/chat/9bc2d2b9-46a1-4440-9ef0-18ae2ac321d1#getting-started)](#getting-started)
- [[Contributing Guidelines](https://claude.ai/chat/9bc2d2b9-46a1-4440-9ef0-18ae2ac321d1#contributing-guidelines)](#contributing-guidelines)

## Project Overview

### Introduction
The Employee Management System is a web-based application designed to handle employee data management through complete CRUD operations. The system is built using Spring Boot framework with a three-tier architecture.

### Objectives
- Develop a reliable and secure employee management system
- Implement comprehensive CRUD functionality for employee records
- Create an intuitive user interface using Bootstrap
- Establish a robust CI/CD pipeline using Jenkins, Nexus, and GitHub
- Implement proper authentication and authorization using Spring Security

## Technical Specifications

### Architecture
Three-tier architecture:
- **Presentation Layer**: Controllers + Thymeleaf + Bootstrap
- **Business Layer**: Service components
- **Persistence Layer**: JPA Repositories

### Technology Stack
- **Backend Framework**: Spring Boot 3.1+
- **Security**: Spring Security 6.1+
- **Data Access**: Spring Data JPA
- **Database**: MySQL 8.0+
- **Frontend**: Thymeleaf + Bootstrap 5.3+
- **Build Tool**: Maven 3.8+
- **Version Control**: GitHub
- **CI/CD**: Jenkins
- **Artifact Repository**: Nexus Repository Manager 3.x

### Development Environment
- JDK 17+
- IDE compatible with Spring Boot development
- Git client
- Maven installed locally

## Functional Requirements

### User Authentication & Authorization
- Role-based access control:
  - Admin: Full access to all features
  - Manager: Access to view and edit employee data, cannot delete
  - User: View-only access

### Employee Management
- **Create**: Add new employee with all required information
- **Read**: View list of all employees and individual employee details
- **Update**: Modify existing employee information
- **Delete**: Remove employee records from the system

### Employee Data Structure
Required fields:
- Employee ID (automatically generated)
- First Name
- Last Name
- Email (unique)
- Phone Number
- Hire Date
- Position
- Department
- Salary

### Pages and UI
- **/login**: Authentication page
- **/employees**: List of all employees with search and filter capabilities
- **/employees/add**: Form to add new employee
- **/employees/edit/{id}**: Edit form for existing employee
- **/employees/{id}**: Detailed view of employee information

## Non-functional Requirements

### Performance
- Page load time less than 2 seconds
- Support for concurrent users (minimum 50 simultaneous users)
- Database queries optimized for performance

### Security
- HTTPS encryption
- Password hashing
- Protection against SQL injection, XSS, and CSRF attacks
- Input validation for all forms
- Session management and timeout

### Reliability
- Database backup procedure
- Error logging and monitoring
- Graceful error handling with user-friendly messages

### Scalability
- Designed to handle increasing number of employee records
- Pagination for large datasets

## CI/CD Pipeline

### Source Control
- GitHub repository for version control
- Branch strategy:
  - main: production-ready code
  - develop: integration branch
  - feature branches for development

### Continuous Integration
- Jenkins pipeline configured to:
  - Pull code from GitHub
  - Build with Maven
  - Run unit and integration tests
  - Generate code quality reports
  - Package application

### Artifact Management
- Nexus Repository Manager to store:
  - Maven dependencies
  - Built application artifacts (.jar files)
  - Docker images (if containerized)

### Deployment
- Jenkins pipeline will deploy to:
  - Development environment after each successful build
  - QA/Test environment upon approval
  - Production environment using manual trigger

## Testing Strategy

### Test Types
- Unit tests for service and repository layers
- Integration tests for controller endpoints
- UI tests for critical user flows
- Security tests

### Test Coverage
- Minimum 80% test coverage for business logic
- All REST endpoints covered by integration tests

## Project Timeline and Milestones

### Phase 1: Setup and Foundation (2 weeks)
- Project setup with Spring Boot
- Database schema design
- CI/CD pipeline configuration
- Authentication system implementation

### Phase 2: Core Functionality (3 weeks)
- Employee entity and repository implementation
- Service layer development
- Basic CRUD operations
- UI templates development

### Phase 3: Refinement and Testing (2 weeks)
- UI enhancements
- Validation implementation
- Comprehensive testing
- Performance optimization

### Phase 4: Deployment and Documentation (1 week)
- Final testing
- Production deployment
- User documentation
- Technical documentation

## Getting Started

### Prerequisites
- JDK 17+
- Maven 3.8+
- MySQL 8.0+

### Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/Mouadbouanani/Employee-Management-System.git
   ```

2. Configure MySQL database:
   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/employee_db
   spring.datasource.username=root
   spring.datasource.password=your_password
   ```

3. Build the project:
   ```bash
   mvn clean install
   ```

4. Run the application:
   ```bash
   mvn spring-boot:run
   ```

### Default Users
- Admin: admin@company.com / admin123
- Manager: manager@company.com / manager123
- User: user@company.com / user123

## Contributing Guidelines

### Branching Strategy
- Create feature branches from `develop`
- Name format: `feature/feature-name` or `bugfix/issue-description`
- Create Pull Requests to merge into `develop`

### Code Style
- Follow Google Java Style Guide
- Use meaningful variable and method names
- Add comments for complex logic

### Commit Messages
- Use meaningful commit messages
- Reference issue numbers when applicable
- Format: `[TYPE] Short description (#issue-number)`

### Pull Request Process
1. Ensure code builds successfully and passes all tests
2. Update documentation if necessary
3. Request review from at least one team member
4. Merge only after approval

### Code Review Checklist
- Code follows project style guidelines
- Proper error handling is implemented
- Security considerations are addressed
- Tests are included and pass
- Documentation is updated