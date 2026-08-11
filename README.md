# 💰 Expense Tracker & Budget Alerts System

A **full-stack, microservices-based Expense Tracker** built with **Java, Spring Boot, Spring Security, Angular, MySQL, MongoDB, Apache Kafka, Docker, and AI integration using Groq**.

The application helps users track expenses, manage category-based budgets, monitor spending, receive automatic budget alerts, and get AI-powered financial insights.

> 🎯 **Goal:** Build a production-style microservices application demonstrating secure REST APIs, event-driven communication, asynchronous processing, containerization, database integration, and AI-powered features.

---

## 📌 Project Overview

Managing personal expenses manually makes it difficult to identify overspending early.

This application provides a centralized platform where users can:

* Track daily expenses
* Organize expenses by category
* Create and manage budgets
* Monitor budget utilization
* Receive automatic alerts when spending crosses a configured threshold
* Analyze spending patterns using AI
* Get AI-generated budget suggestions
* Forecast potential budget overruns
* Ask natural-language questions about their spending

The system uses **Kafka for asynchronous budget-alert communication**, **MongoDB for notification storage**, and **Groq AI for intelligent spending analysis**.

---

# 🏗️ Architecture

The application follows a **microservices architecture** consisting of:

* Angular frontend
* Spring Cloud API Gateway
* User Service
* Expense Service
* Notification Service
* MySQL
* MongoDB
* Apache Kafka
* Zookeeper
* Groq AI API

```text
                         ┌──────────────────────┐
                         │      Angular 17      │
                         │      Frontend        │
                         └──────────┬───────────┘
                                    │
                                    │ HTTP
                                    ▼
                         ┌──────────────────────┐
                         │    API Gateway       │
                         │ Spring Cloud Gateway │
                         │       :8081          │
                         └──────────┬───────────┘
                                    │
                 ┌──────────────────┼──────────────────┐
                 │                  │                  │
                 ▼                  ▼                  ▼
        ┌────────────────┐ ┌────────────────┐ ┌────────────────┐
        │  User Service  │ │ Expense Service│ │ Notification   │
        │     :8090      │ │     :8091      │ │ Service :8092  │
        └───────┬────────┘ └───────┬────────┘ └───────┬────────┘
                │                  │                  │
                ▼                  ▼                  ▼
             ┌──────┐           ┌──────┐          ┌─────────┐
             │MySQL │           │MySQL │          │ MongoDB │
             └──────┘           └──────┘          └─────────┘
                                    │
                                    │ Budget Alert Event
                                    ▼
                              ┌───────────┐
                              │   Kafka   │
                              │  Topic:   │
                              │budget-alert│
                              └─────┬─────┘
                                    │
                                    ▼
                           Notification Service
                                    │
                                    ▼
                                 MongoDB

                           ┌────────────────┐
                           │    Groq AI     │
                           │   AI Service   │
                           └───────▲────────┘
                                   │
                                   │ REST API
                                   │
                           Expense Service
```

---

# 🔄 Application Flow

### Authentication Flow

```text
User
 │
 │ Login / Register
 ▼
Angular
 │
 ▼
API Gateway
 │
 ▼
User Service
 │
 └──► JWT Token
        │
        ▼
     Angular
        │
        │ Authorization: Bearer <JWT>
        ▼
   API Gateway
        │
        ▼
Protected Microservices
```

### Expense & Budget Alert Flow

```text
User adds expense
       │
       ▼
Angular
       │
       ▼
API Gateway
       │
       ▼
Expense Service
       │
       ├──► Save expense in MySQL
       │
       ├──► Calculate budget utilization
       │
       └──► Threshold exceeded?
                │
               YES
                │
                ▼
          Publish Kafka Event
                │
                ▼
              Kafka
                │
                ▼
       Notification Service
                │
                ├──► Save notification
                │
                └──► MongoDB
```

---

# 🤖 AI Integration

The application integrates the **Groq API** to provide AI-powered financial assistance.

The AI functionality is implemented inside the **Expense Service**.

### AI Spending Analysis

Users can request an analysis of their recent spending.

```text
User
 │
 │ "Analyze my spending"
 ▼
Angular
 │
 ▼
Expense Service
 │
 ├──► Fetch expense data
 ├──► Fetch budget information
 ├──► Build AI prompt
 │
 ▼
Groq API
 │
 ▼
AI-generated analysis
 │
 ▼
Angular Dashboard
```

### AI Features

#### 📊 Spending Analysis

Analyzes recent expenses and provides insights such as:

* Highest spending categories
* Unusual spending patterns
* Budget utilization
* Areas of potential overspending
* Personalized recommendations

Endpoint:

```http
GET /api/ai/analyze
```

#### 💡 Smart Budget Suggestions

Uses historical spending data to suggest appropriate category-level budgets.

```http
POST /api/ai/suggest-budget
```

#### 🔮 Expense Forecasting

Analyzes current spending velocity and provides a forecast of potential month-end spending.

```http
GET /api/ai/forecast
```

#### 💬 Natural Language Financial Assistant

Users can ask questions about their expenses in natural language.

Example:

```text
"How much did I spend on food last week?"
```

Endpoint:

```http
POST /api/ai/chat
```

---

# 🔐 Security

Security is implemented using **Spring Security and JWT-based authentication**.

### Security Flow

```text
Login
  │
  ▼
User Service
  │
  └──► JWT generated
          │
          ▼
       Frontend
          │
          │ Bearer Token
          ▼
     API Gateway
          │
          ▼
    Protected Services
```

Security features include:

* JWT authentication
* Spring Security
* Password hashing
* Protected REST endpoints
* Role-based authorization
* JWT validation filters
* Authentication propagation between services

---

# ⚡ Event-Driven Communication

The application uses **Apache Kafka** for asynchronous communication between the Expense Service and Notification Service.

### Budget Alert Event

When spending crosses the configured budget threshold:

```text
Expense Service
      │
      │ BudgetAlertEvent
      ▼
    Kafka
      │
      │ budget-alert
      ▼
Notification Service
      │
      ▼
   MongoDB
```

This decouples the notification workflow from the expense operation.

The Expense Service does not need to wait for notification processing to complete before responding to the user.

---

# 🧩 Microservices

## 🔐 User Service — `:8090`

Responsible for:

* User registration
* User login
* JWT generation
* User management
* Role-based authorization

### Main APIs

```http
POST /api/auth/register
POST /api/auth/login
GET  /api/users/profile
GET  /api/users/all
```

**Database:** MySQL

---

## 💰 Expense Service — `:8091`

The core business service.

Responsible for:

* Expense management
* Budget management
* Spending calculations
* Budget threshold monitoring
* Kafka event publishing
* AI integration

### Main APIs

```http
POST /api/expenses
GET  /api/expenses
GET  /api/expenses/summary

POST /api/budgets
GET  /api/budgets

GET  /api/ai/analyze
POST /api/ai/suggest-budget
GET  /api/ai/forecast
POST /api/ai/chat
```

**Database:** MySQL

**Messaging:** Apache Kafka

**AI:** Groq API

---

## 🔔 Notification Service — `:8092`

Responsible for consuming budget-alert events and managing user notifications.

### Responsibilities

* Consume Kafka budget alerts
* Store notifications
* Retrieve notifications
* Track read/unread status
* Email notification processing

### Main APIs

```http
GET    /api/notifications
PUT    /api/notifications/{id}/read
GET    /api/notifications/unread
DELETE /api/notifications/clear
```

**Database:** MongoDB

**Message Consumer:** Apache Kafka

---

## 🔀 API Gateway — `:8080`

The API Gateway acts as the **single entry point** for frontend requests.

All Angular API requests are routed through the gateway.

### Routing

```text
/api/auth/**           → User Service
/api/users/**          → User Service

/api/expenses/**       → Expense Service
/api/budgets/**        → Expense Service
/api/ai/**             → Expense Service

/api/notifications/**  → Notification Service
```

Frontend applications do not need to directly communicate with individual backend services.

---

# 🛠️ Technology Stack

| Category           | Technology                |
| ------------------ | ------------------------- |
| Language           | Java 17                   |
| Backend            | Spring Boot               |
| Security           | Spring Security + JWT     |
| API Gateway        | Spring Cloud Gateway      |
| ORM                | Hibernate / JPA           |
| Frontend           | Angular                   |
| Database           | MySQL                     |
| NoSQL Database     | MongoDB                   |
| Messaging          | Apache Kafka              |
| Kafka Coordination | Zookeeper                 |
| AI                 | Groq API                  |
| Build Tool         | Maven                     |
| Containerization   | Docker                    |
| Orchestration      | Docker Compose            |
| Testing            | JUnit / Spring Boot Tests |
| Version Control    | Git / GitHub              |

---

# 📂 Project Structure

```text
expense-tracker-microservices/
│
├── api-gateway/
│   ├── src/
│   ├── Dockerfile
│   ├── pom.xml
│   └── ...
│
├── expense-service/
│   ├── src/
│   ├── Dockerfile
│   ├── pom.xml
│   └── ...
│
├── expense-tracker-frontend/
│   ├── src/
│   ├── package.json
│   ├── angular.json
│   └── ...
│
├── notification-service/
│   ├── src/
│   ├── Dockerfile
│   ├── pom.xml
│   └── ...
│
├── user-service/
│   ├── src/
│   ├── Dockerfile
│   ├── pom.xml
│   └── ...
│
├── infra/
│   ├── docker-compose.yaml
│   └── mysql-init/
│       └── init.sql
│
├── test-all-endpoints.ps1
├── .gitignore
└── README.md
```

---

# 🐳 Running the Application

## Prerequisites

Install the following:

* Java 17+
* Docker Desktop
* Git
* Node.js
* npm
* Angular CLI (if running the frontend locally)

Verify Docker installation:

```bash
docker --version
docker compose version
```

---

## 1. Clone the Repository

```bash
git clone https://github.com/Anamitra-19/expense-tracker.git

cd expense-tracker
```

---

## 2. Configure Environment Variables

Sensitive values should **never be committed to GitHub**.

The application uses environment variables for secrets such as:

```text
GROQ_API_KEY
MYSQL_USERNAME
MYSQL_PASSWORD
JWT_SECRET
MAIL_USERNAME
MAIL_PASSWORD
```

For example, in PowerShell:

```powershell
$env:GROQ_API_KEY="your-groq-api-key"
```

Application configuration should reference environment variables:

```properties
groq.api.key=${GROQ_API_KEY}
```

> ⚠️ Never commit API keys, database passwords, JWT secrets, or email credentials to the repository.

---

# 🚀 Running with Docker Compose

Navigate to the project root:

```powershell
cd "D:\Expense Tracker Project"
```

Start the complete application:

```powershell
docker compose -f infra/docker-compose.yaml up -d --build
```

Check running containers:

```powershell
docker ps
```

View application logs:

```powershell
docker compose -f infra/docker-compose.yaml logs -f
```

View logs for a specific service:

```powershell
docker compose -f infra/docker-compose.yaml logs -f expense-service
```

---

## Stop the Application

```powershell
docker compose -f infra/docker-compose.yaml down
```

To stop containers and remove volumes:

```powershell
docker compose -f infra/docker-compose.yaml down -v
```

> ⚠️ `-v` removes Docker volumes and may delete persisted database data.

---

# 🧪 API Testing

The repository contains a PowerShell script for testing the application's endpoints:

```text
test-all-endpoints.ps1
```

Run it using:

```powershell
.\test-all-endpoints.ps1
```

The script can be used to verify authentication, expense, budget, AI, and notification functionality.

---

# 📊 Example User Journey

A typical user journey looks like:

```text
1. Register
      ↓
2. Login
      ↓
3. Receive JWT
      ↓
4. Create monthly budgets
      ↓
5. Add expenses
      ↓
6. Monitor spending
      ↓
7. Cross budget threshold
      ↓
8. Kafka publishes BudgetAlertEvent
      ↓
9. Notification Service consumes event
      ↓
10. Notification stored in MongoDB
      ↓
11. User views alert
      ↓
12. User requests AI spending analysis
      ↓
13. Groq generates personalized insights

```

---

# 🧠 Key Technical Concepts Demonstrated

This project demonstrates practical implementation of:

* Microservices architecture
* RESTful API development
* Spring Boot
* Spring Security
* JWT authentication
* Role-based authorization
* Spring Cloud Gateway
* Event-driven architecture
* Kafka producers and consumers
* MongoDB integration
* MySQL integration
* Docker containerization
* Docker Compose
* AI API integration
* Exception handling
* Layered architecture
* DTO-based API design
* JPA / Hibernate
* Automated endpoint testing

---

# 🔮 Future Improvements

Potential future enhancements include:

* Service discovery using Eureka
* Centralized configuration using Spring Cloud Config
* Redis caching
* Distributed tracing
* API rate limiting
* Advanced spending analytics
* Recurring expenses
* Scheduled monthly reports
* Kubernetes deployment
* CI/CD pipeline
* Cloud deployment
* Enhanced AI financial recommendations

---

# 📈 Future Architecture

The system can be extended toward a more production-oriented architecture:

```text
                     Load Balancer
                           │
                           ▼
                     API Gateway
                           │
          ┌────────────────┼────────────────┐
          ▼                ▼                ▼
     User Service    Expense Service   Notification
          │                │                │
          ▼                ▼                ▼
        MySQL            MySQL            MongoDB
                           │
                           ▼
                         Kafka
                           │
                           ▼
                    Event Consumers

                           │
                           ▼
                      Groq AI API
```

---

# 👨‍💻 Author

## Anamitra Pratihar

**Java Full Stack Developer**

GitHub: [Anamitra-19](https://github.com/Anamitra-19)

---

## ⭐ Project Highlights

> **Microservices + Event-Driven Architecture + JWT Security + Kafka + Docker + AI**

This project was designed to demonstrate how a real-world expense management platform can be decomposed into independently deployable services while maintaining secure communication, asynchronous event processing, persistent storage, and AI-powered functionality.
