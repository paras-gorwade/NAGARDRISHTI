# NagarDrishti – Backend

An intelligent civic engagement and governance platform that connects citizens with government welfare schemes and municipal infrastructure information.

## 🚀 Key Features

- **Scheme Eligibility Engine:** Rule-based eligibility evaluation using age, gender, occupation, income, category, and BPL status.
- **Smart Scheme Search:** Multi-keyword search with relevance-based ranking.
- **AI Project Insights:** Generates insights from municipal infrastructure project information.
- **AI Scheme Assistant:** Assists citizens with government scheme-related queries, including Kannada support.
- **Project Management:** REST APIs for retrieving and tracking infrastructure projects.
- **Citizen Notifications:** Notifications for new schemes and project updates.
- **Automated Data Seeding:** Initializes the database with 50 government schemes and 57 infrastructure projects.

## 🛠️ Tech Stack

- Java 17+
- Spring Boot 3.x
- Spring Data JPA & Hibernate
- PostgreSQL
- Maven
- Jackson
- Google Gemini API

## 📁 Project Structure

```text
backend/
├── src/main/java/com/nagardrishti/
│   ├── config/
│   ├── controller/
│   ├── dto/
│   ├── entity/
│   ├── repository/
│   └── service/
├── src/main/resources/
│   ├── application.properties
│   └── seed_data.json
├── src/test/
└── pom.xml
```

## ⚙️ Getting Started

### Prerequisites
- Java JDK 17+
- Maven
- PostgreSQL

### 1. Navigate to backend

```bash
cd backend
```

### 2. Configure Environment Variables

Configure the following variables:

```text
DB_PASSWORD=your_database_password
GEMINI_API_KEY=your_gemini_api_key
```

Configure your PostgreSQL connection in `application.properties`.

### 3. Run the Application

```bash
mvn clean install
mvn spring-boot:run
```

Backend runs locally at:

```text
http://localhost:8080/api
```

## 📡 Main API Modules

| Module | Functionality |
|---|---|
| Schemes | Scheme discovery and eligibility |
| Projects | Municipal project tracking |
| Notifications | Citizen notifications |
| Users | Citizen profile management |
| Project Insights | AI-generated project analysis |
| AI Assistant | Scheme-related assistance |

## 📊 Initial Dataset

| Dataset | Records |
|---|---:|
| Government Schemes | 50 |
| Infrastructure Projects | 57 |
| **Total** | **107** |

## 🎯 Project Objective

NagarDrishti aims to improve government transparency, simplify access to welfare schemes, and help citizens monitor municipal infrastructure development.

**Making governance visible. Making public services accessible.**