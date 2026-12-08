# 🇮🇳 NagarDrishti – AI-Powered Citizen Accountability Platform

**Making governance visible. Making public services accessible.**

NagarDrishti is an intelligent civic engagement and governance platform designed to improve government transparency, simplify access to welfare schemes, and help citizens monitor municipal infrastructure development.

It connects citizens with government welfare schemes, infrastructure project information, and AI-powered assistance through a unified web application.

## 🚀 Key Features

### 1. Government Scheme Discovery
- Browse and search government welfare schemes.
- Rule-based eligibility evaluation using age, gender, occupation, income, category, and BPL status.
- Relevance-based multi-keyword scheme search.

### 2. AI Scheme Assistant
- AI-powered conversational assistance for government scheme-related queries.
- Provides structured responses to citizen questions.
- Supports Kannada language interaction.

### 3. AI Project Insights
- Generates AI-powered insights from municipal infrastructure project information.
- Analyzes allocated budgets, awarded values, and completion percentages.
- Highlights observations and suggests questions citizens can raise.

### 4. Infrastructure Project Tracking
- Explore municipal infrastructure projects.
- View project information and development progress.
- Map-based visualization of projects.

### 5. Web Scraping and Data Collection
- Collects relevant government scheme and infrastructure information from web sources.
- Helps organize information for the platform's scheme discovery and project information modules.

### 6. Citizen Engagement
- User registration and login.
- Citizen feedback functionality.
- Notifications for relevant schemes and project updates.
- English and Kannada language support.

## 🛠️ Technology Stack

| Component | Technologies |
|---|---|
| Frontend | React.js, Vite, JavaScript |
| Backend | Java, Spring Boot |
| Database | PostgreSQL |
| ORM | Spring Data JPA, Hibernate |
| AI Integration | Google Gemini API |
| API Communication | REST APIs |
| Data Processing | Web Scraping |
| Build Tool | Maven |
| Version Control | Git, GitHub |

## 🏗️ Project Architecture

```text
NAGARDRISHTI/
│
├── backend/
│   ├── src/main/java/com/nagardrishti/
│   │   ├── config/
│   │   ├── controller/
│   │   ├── dto/
│   │   ├── entity/
│   │   ├── repository/
│   │   └── service/
│   │
│   ├── src/main/resources/
│   │   ├── application.properties
│   │   └── seed_data.json
│   │
│   └── pom.xml
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── context/
│   │   ├── pages/
│   │   └── utils/
│   │
│   ├── package.json
│   └── vite.config.js
│
├── uploads/
├── .gitignore
└── README.md
```

## 📊 Initial Dataset

The backend's initial seed dataset contains:

| Dataset | Records |
|---|---:|
| Government Schemes | 50 |
| Infrastructure Projects | 57 |
| **Total** | **107** |

## ⚙️ Getting Started

### Prerequisites

- Java JDK 17 or above
- Maven
- Node.js and npm
- PostgreSQL
- Google Gemini API key

### 1. Clone the Repository

```bash
git clone https://github.com/paras-gorwade/NAGARDRISHTI.git
cd NAGARDRISHTI
```

### 2. Configure the Backend

Navigate to the backend:

```bash
cd backend
```

Configure PostgreSQL connection details and the following environment variables:

```text
DB_PASSWORD=your_database_password
GEMINI_API_KEY=your_gemini_api_key
```

Ensure the database connection settings in `application.properties` match your PostgreSQL configuration.

### 3. Run the Backend

```bash
mvn clean install
mvn spring-boot:run
```

Backend API:

```text
http://localhost:8080/api
```

### 4. Run the Frontend

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Frontend development server:

```text
http://localhost:5173
```

## 📡 Main Backend API Modules

| Module | Functionality |
|---|---|
| Schemes | Scheme discovery and eligibility |
| Projects | Municipal infrastructure project tracking |
| Project Insights | AI-generated project analysis |
| AI Assistant | AI-powered scheme assistance |
| Notifications | Citizen notifications |
| Users | Citizen profile management |
| Feedback | Citizen feedback management |

## 🔐 Security Configuration

- Keep database passwords and API keys in environment variables.
- Do not commit credentials or secret configuration files.
- Configure production database credentials separately before deployment.

## 🎯 Project Objective

NagarDrishti aims to bridge the gap between citizens and government information by making welfare schemes easier to discover, infrastructure development easier to monitor, and public information easier to understand.

**Making governance visible. Making public services accessible.**