<div align="center">

# 🎓 StudentAI

### AI-Powered Student Performance Analysis & Prediction System

An intelligent academic dashboard designed to analyze student performance, estimate academic outcomes, identify potential risks, and provide data-driven insights for academic improvement.

<br>

<img src="https://img.shields.io/badge/Frontend-React%20%7C%20TypeScript-3178C6?style=for-the-badge&logo=react&logoColor=white" />
<img src="https://img.shields.io/badge/Backend-FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" />
<img src="https://img.shields.io/badge/ML-Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" />
<img src="https://img.shields.io/badge/Database-MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" />

<br><br>

[🌐 Live Application](https://student-ai-bice.vercel.app/) · [⚙️ Backend API](https://studentai-api-u23u.onrender.com/) · [📚 API Documentation](https://studentai-api-u23u.onrender.com/docs) · [💻 Source Code](https://github.com/Naveen25-As/StudentAI)

</div>

---

## 📌 Overview

**StudentAI** is an AI-powered academic performance analysis and prediction application designed for students and faculty.

The application combines an interactive academic dashboard, a machine learning prediction pipeline, backend APIs, and database persistence to provide insights into academic performance.

Students can explore academic indicators based on attendance, internal assessment marks, assignments, previous semester performance, and study habits.

The system is designed to help identify potential academic risks, visualize performance trends, and provide recommendations for improvement.

---

## ✨ Key Features

### 📊 Academic Dashboard

- Predicted academic performance overview.
- Expected grade and academic indicators.
- Attendance and academic risk visualization.
- Semester performance trajectory.
- Subject-level competency indicators.
- Personalized academic improvement recommendations.
- Prediction history and filtering.

### 🤖 Academic Performance Prediction

Analyze academic information through multiple input categories.

**Current Academic Performance**
- Attendance percentage
- Continuous Internal Assessment (CIA) marks
- Assignment scores
- Practical performance
- Viva performance

**Previous Academic Performance**
- Previous semester SGPA
- Cumulative academic percentage
- Active backlogs

**Study Habits**
- Daily study hours
- Sleep duration
- Extracurricular activity hours

The application processes the supplied information to generate academic performance estimates and associated indicators.

### 📄 Prediction Reports

- Predicted academic scores.
- Expected grades and classifications.
- Subject-level performance estimates.
- Strengths and improvement areas.
- Academic recommendations.
- Visual indicators of contributing academic factors.

### 📈 Academic Analytics

- Semester performance progression.
- Attendance and marks comparisons.
- Subject competency visualizations.
- Prediction history.
- Search and filtering functionality.

### 🏫 Faculty & Admin Dashboard

- Academic risk overview.
- Attendance compliance indicators.
- Student support identification.
- Academic advisory notices.

> Demonstration dashboards may contain sample or illustrative student statistics rather than actual institutional records.

---

## 🖥️ Screenshots

<!-- Replace the paths below with your actual screenshots -->

### Academic Dashboard

![StudentAI Dashboard](./screenshots/dashboard.png)

### Performance Prediction

![StudentAI Prediction](./screenshots/prediction.png)

### Prediction Report

![StudentAI Report](./screenshots/report.png)

### Academic Analytics

![StudentAI Analytics](./screenshots/analytics.png)

---

## 🛠️ Technology Stack

| Category | Technology |
|---|---|
| Frontend | React, TypeScript, Vite |
| UI & Styling | Tailwind CSS |
| Data Visualization | Recharts |
| Backend | Python, FastAPI |
| Machine Learning | Scikit-learn |
| Data Processing | Pandas, NumPy |
| Model Persistence | Joblib |
| Database | MongoDB |
| API Documentation | Swagger UI / OpenAPI |
| Frontend Deployment | Vercel |
| Backend Deployment | Render |
| Version Control | Git, GitHub |

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Student / Faculty] --> B[React + TypeScript Frontend]
    B --> C[REST API Communication]
    C --> D[FastAPI Backend]

    D --> E[Prediction Pipeline]
    D --> F[MongoDB Database]

    E --> G[Scikit-learn Model]
    G --> H[Academic Prediction]

    H --> I[Frontend Dashboard]
    F --> J[Prediction History]
    J --> I
```

### Application Workflow

1. The user enters academic and study-habit information.
2. The frontend submits the prediction request when the backend is available and configured.
3. FastAPI validates and processes the request.
4. The prediction pipeline prepares the input features.
5. The trained Scikit-learn model generates the prediction.
6. The backend returns the prediction response.
7. The frontend displays academic indicators and recommendations.

If the backend is unavailable, the application may use its configured illustrative prediction logic. Illustrative estimates are not the same as results generated by the trained ML model.

---

## 🧠 Machine Learning Pipeline

StudentAI uses a Scikit-learn-based machine learning pipeline to estimate academic performance.

### Pipeline

```text
Academic Dataset
       │
       ▼
Data Preparation
       │
       ▼
Feature Processing
       │
       ▼
Candidate Model Training
       │
       ▼
Model Evaluation
       │
       ▼
Model Selection
       │
       ▼
Model Persistence
       │
       ▼
FastAPI Prediction Endpoint
       │
       ▼
Academic Performance Estimate
```

### Candidate Models

The training workflow includes candidate regression models such as:

- Ridge Regression
- Decision Tree Regressor
- Random Forest Regressor
- Gradient Boosting Regressor

The configured training process evaluates candidate models and selects a model according to its evaluation procedure.

> **Model limitations:** Model performance depends on the training dataset, feature quality, evaluation methodology, and implementation. Predictions should be treated as estimates rather than guaranteed academic outcomes. Synthetic datasets and their evaluation results do not establish real-world predictive accuracy.

---

## 🔌 API Documentation

StudentAI's backend is built with FastAPI and provides interactive API documentation.

### Explore the API

[**Open Swagger UI →**](https://studentai-api-u23u.onrender.com/docs)

| Resource | Description |
|---|---|
| Backend API | Backend service |
| Swagger UI | Interactive API documentation |
| Health Check | Service health endpoint, depending on backend configuration |
| Prediction API | Academic prediction endpoint, depending on implementation |

The exact API routes and request/response schemas can be explored through the deployed Swagger documentation.

---

## 🌐 Live Deployment

| Component | Deployment | Link |
|---|---|---|
| Frontend | Vercel | [Launch StudentAI](https://student-ai-bice.vercel.app/) |
| Backend | Render | [StudentAI API](https://studentai-api-u23u.onrender.com/) |
| API Documentation | FastAPI Swagger | [Explore API](https://studentai-api-u23u.onrender.com/docs) |

---

## 🚀 Getting Started

Run StudentAI locally for development.

### Prerequisites

- Python 3.11 or compatible version
- Node.js and npm
- Git
- MongoDB, if using a local database

### 1. Clone the Repository

```bash
git clone https://github.com/Naveen25-As/StudentAI.git
cd StudentAI
```

### 2. Install Frontend Dependencies

```bash
npm install
```

### 3. Start the Frontend

```bash
npm run dev
```

Open the local development URL provided by Vite.

### 4. Create a Python Virtual Environment

**Windows PowerShell**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### 5. Install Backend Dependencies

```bash
pip install -r backend/requirements.txt
```

### 6. Generate Dataset and Train the Model

```bash
python backend/ml/dataset_generator.py
python backend/ml/train.py
```

Ensure the training scripts complete successfully and generate the required model artifacts before starting the backend, if required by your implementation.

### 7. Configure Environment Variables

Create the required environment configuration for your frontend and backend.

Example configuration:

```env
MONGODB_URI=mongodb://localhost:27017
DATABASE_NAME=studentai_db
VITE_API_URL=http://localhost:8000/api/v1
```

Make sure each variable is placed in the appropriate environment configuration and read by the corresponding application component.

**Security:**
- Never commit API keys or credentials.
- Keep `.env` files out of version control.
- Use an `.env.example` file to document required variables.
- Use secure production credentials.

### 8. Start the Backend

```bash
python -m uvicorn backend.main:app --reload --host 127.0.0.1 --port 8000
```

Backend address:

```text
http://127.0.0.1:8000
```

API Documentation:

```text
http://127.0.0.1:8000/docs
```

---

## 🔬 Live vs. Illustrative Predictions

StudentAI may operate using either backend-generated predictions or illustrative frontend estimates, depending on backend availability and application configuration.

### Live ML Prediction

When the backend is available and properly configured:

- The frontend submits prediction requests to the API.
- FastAPI processes the input.
- The trained model generates a prediction.
- The API returns its result to the frontend.

### Illustrative Prediction

If the backend is unavailable, the frontend may use its local illustrative logic to maintain the demonstration experience.

These results should not be interpreted as predictions produced by the trained machine learning model.

**Always verify the active prediction mode before interpreting or demonstrating model results.**

---

## 🎯 Project Objectives

- Build an AI-powered academic analysis application.
- Integrate a frontend dashboard with backend APIs.
- Explore machine learning-based academic performance prediction.
- Process academic data using Python.
- Visualize academic performance indicators.
- Store application records using MongoDB.
- Deploy frontend and backend services.
- Explore the integration of AI, web development, and data analytics.

---

## 🔮 Future Enhancements

- [ ] Implement comprehensive authentication.
- [ ] Add role-based access control.
- [ ] Integrate real faculty and student database records.
- [ ] Improve model evaluation using independent test datasets.
- [ ] Add validated model explainability.
- [ ] Enable downloadable academic reports.
- [ ] Expand academic analytics and historical comparisons.
- [ ] Add comprehensive automated testing.
- [ ] Improve accessibility and responsive design.
- [ ] Implement a fully connected faculty/admin workflow.

---

## 👨‍💻 Developer

<div align="center">

### Naveen Asundi

**BCA – Artificial Intelligence | Software Development**

Interested in software engineering, AI, full-stack development, and building practical applications.

<br>

<a href="https://github.com/Naveen25-As">
<img src="https://img.shields.io/badge/GitHub-Naveen25--As-181717?style=for-the-badge&logo=github" />
</a>

<a href="https://linkedin.com/in/naveen-asundi-0a75b739/">
<img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" />
</a>

</div>

---

<div align="center">

### StudentAI

*Turning academic data into meaningful insights.*

⭐ Explore the live application and repository.

</div>
