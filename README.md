# 🏠 Open-Access, Explainable Property & Climate Risk Scoring Engine

**An AI-powered property risk assessment prototype** built with XGBoost, FastAPI, React, and MongoDB. It provides authenticated property risk predictions, risk categories, illustrative premium estimates, and model feature-importance information through a web application and REST API.

## 🚀 Live Application & Demo
- Link Demo : https://www.youtube.com/watch?v=POcrOvs7dZw
  
| Resource | Link |
|---|---|
| 🌐 Primary Web Application | https://houseinsurancerisk.site |
| ⚛️ Vercel Frontend | https://insurance-risk-ml-react.vercel.app |
| ⚙️ Backend API | https://insurance-risk-ml.onrender.com |
| 📘 Interactive API Documentation | https://insurance-risk-ml.onrender.com/docs |
| 💚 API Health Check | https://insurance-risk-ml.onrender.com/health |
| 💻 GitHub Repository | https://github.com/Ramkmm/insurance-risk-ml-react |

**Reviewer Demo Account**

- Email: `demo@test.com` password : 'Demo@1234'
- Reviewers can also register through the application.

> **Note:** Prediction results and premium values are demonstration estimates. They are not actuarial quotes, insurance offers, or binding underwriting decisions.

---

## 🎯 Problem Statement

Property insurers and insurance technology providers need efficient ways to evaluate property-related risk and support underwriting workflows.

Traditional insurance assessment processes can involve fragmented data, manual evaluation, legacy systems, and complex risk models. These challenges can make it difficult for smaller insurers, MGAs, brokers, and emerging insurance markets to access flexible risk-assessment technology.

This project explores an accessible, API-driven approach to property risk scoring using machine learning.

## 💡 Proposed Solution

The Property & Climate Risk Scoring Engine provides:

- An interactive web application for entering property attributes.
- An authenticated REST API for risk prediction.
- An XGBoost-based machine learning model loaded from a serialized model file.
- Risk scores and Low, Medium, and High risk classifications.
- An illustrative annual premium estimate.
- Model-level feature-importance information.
- JWT-based authentication and MongoDB-backed user accounts.

The architecture is designed as a prototype that can be extended with verified geospatial, climate, claims, and property datasets.

---

## ✨ Key Features

### 1. AI-Powered Property Risk Prediction

Users provide five property attributes:

| Input | Description |
|---|---|
| House Age | Age of the property |
| Location Risk | Location risk input between 0 and 1 |
| Roof Type | Encoded roof-type value |
| Past Claims | Historical claims count |
| Property Value | Estimated property value |

The backend validates the input and passes the feature vector to the trained machine learning model.

### 2. Risk Classification

The prediction API returns a risk score and corresponding risk category.

| Risk Score | Classification |
|---|---|
| Below 0.30 | 🟢 Low Risk |
| 0.30 to below 0.70 | 🟡 Medium Risk |
| 0.70 and above | 🔴 High Risk |

### 3. Illustrative Premium Estimation

The prototype calculates an illustrative annual premium using the predicted risk score and property value.

```python
premium_rate = 0.0025 + risk_score * 0.0050
recommended_premium = property_value * premium_rate
```

This is a demonstration formula, not a validated actuarial pricing model or an actual insurance quotation.

### 4. Model Feature Importance

The API returns feature-importance values from the loaded model when supported through `feature_importances_`.

This provides a model-level indication of which input features are influential overall.

**Important:** This implementation does not currently provide SHAP-based explanations or individual prediction-level attribution.

### 5. Secure User Authentication

- User registration and login.
- Password hashing using Argon2 through `pwdlib`.
- JWT authentication using HS256.
- Protected prediction endpoint.
- MongoDB-backed user account storage.

### 6. REST API Integration

The FastAPI backend exposes endpoints for authentication, health checks, and protected predictions, allowing future integration with external insurance applications and underwriting workflows.

---

## 🏗️ System Architecture

```mermaid
flowchart TB
    USER["User / Reviewer"]
    FRONTEND["React 19 + Vite Frontend"]
    STORAGE["Browser localStorage<br/>JWT Access Token"]
    API["FastAPI Application<br/>src/api/app.py"]

    subgraph AUTH["Authentication"]
        REGISTER["POST /auth/register"]
        LOGIN["POST /auth/login"]
        ME["GET /auth/me"]
        HASH["Password Hashing<br/>pwdlib / Argon2"]
        JWT["JWT Token<br/>HS256"]
    end

    subgraph DB["MongoDB"]
        USERS[("users collection")]
    end

    subgraph PREDICT["Protected Prediction Pipeline"]
        VALIDATE["Pydantic Input Validation"]
        FEATURES["NumPy Feature Vector<br/>5 Property Attributes"]
        MODEL["Loaded ML Model<br/>models/risk_model1.pkl"]
        SCORE["Risk Score & Risk Tier"]
        IMPORTANCE["Model Feature Importance<br/>feature_importances_"]
        PREMIUM["Illustrative Premium Formula"]
        RESPONSE["JSON Prediction Response"]
    end

    USER --> FRONTEND
    FRONTEND <--> STORAGE
    FRONTEND --> API

    API --> REGISTER
    API --> LOGIN
    API --> ME

    REGISTER --> HASH
    HASH --> USERS
    LOGIN --> USERS
    LOGIN --> JWT
    JWT --> STORAGE
    ME --> JWT

    API --> VALIDATE
    VALIDATE --> FEATURES
    FEATURES --> MODEL
    MODEL --> SCORE
    MODEL --> IMPORTANCE
    SCORE --> PREMIUM
    SCORE --> RESPONSE
    IMPORTANCE --> RESPONSE
    PREMIUM --> RESPONSE
    RESPONSE --> API
    API --> FRONTEND
```

## 🧰 Technology Stack

| Layer | Technologies |
|---|---|
| Machine Learning | XGBoost, NumPy, SciPy, Joblib |
| Backend | Python 3.12, FastAPI, Uvicorn, Pydantic |
| Authentication | JWT, PyJWT, Argon2, pwdlib |
| Database | MongoDB, PyMongo |
| Frontend | React 19, React Router DOM 7, Vite 8 |
| Deployment | Docker, Render, Vercel |
| Version Control | Git, GitHub |

---

## 🔌 API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/` | API information |
| GET | `/health` | Health check |
| POST | `/auth/register` | Register a user |
| POST | `/auth/login` | Authenticate a user |
| GET | `/auth/me` | Retrieve authenticated user details |
| POST | `/predict` | Generate property risk prediction |

The `/predict` endpoint requires a valid JWT access token.

### Example Prediction Input

```json
{
  "house_age": 15,
  "location_risk": 0.45,
  "roof_type": 2,
  "past_claims": 1,
  "property_value": 5000000
}
```

**API documentation:** https://insurance-risk-ml.onrender.com/docs

---

## 🖥️ Demo Workflow

1. Open the live web application.
2. Register or log in using the reviewer demo account.
3. Enter the five property attributes.
4. Submit the property risk assessment.
5. Review the predicted risk score and risk classification.
6. Inspect the illustrative annual premium estimate.
7. Review the model feature-importance information.

---

## 🚀 Deployment Architecture

- **Frontend:** React application deployed through Vercel.
- **Backend:** FastAPI application deployed through Render.
- **Database:** MongoDB for user accounts.
- **Model:** Serialized machine learning model loaded by the backend from `models/risk_model1.pkl`.
- **Containerization:** Docker-based backend deployment.

The frontend communicates with the backend using the configured API base URL.

---

## 🔐 Security & Responsible Use

- Passwords are stored as Argon2 password hashes, not plaintext.
- JWT authentication protects prediction access.
- Environment variables are used for sensitive deployment configuration.
- The application does not require users to provide insurance account credentials.
- Prediction outputs are experimental estimates and should not be used as the sole basis for real underwriting or insurance pricing decisions.

---

## 🛣️ Future Roadmap

The following capabilities are planned enhancements, not claims about the current implementation:

**Phase 1 — Advanced Explainability**
- Integrate SHAP for individual prediction explanations.
- Add clearer feature-level explanations and visualizations.
- Evaluate model performance and calibration using suitable benchmark datasets.

**Phase 2 — Geospatial & Climate Intelligence**
- Explore Indian geospatial datasets.
- Integrate verified flood, weather, and climate-risk information.
- Add property-location-based risk indicators.

**Phase 3 — Agentic Underwriting**
- Explore RAG-based insurance knowledge retrieval.
- Introduce LangGraph-powered multi-agent underwriting workflows.
- Generate structured risk assessment reports with traceable evidence.

**Phase 4 — Insurance Ecosystem Integration**
- Develop integration capabilities for insurers, brokers, and MGAs.
- Explore configurable underwriting rules and API-based workflows.
- Evaluate scalability, security, and regulatory requirements.

---

## 🌍 Potential Applications

The project demonstrates a foundation that could be extended for:

- Insurtech startups.
- Property insurance technology providers.
- Insurance brokers and MGAs.
- Digital underwriting platforms.
- Property risk research and analytics.

Commercial deployment would require appropriate data validation, actuarial review, model governance, security testing, and compliance with applicable insurance regulations.

---

## 👨‍💻 Author

**Rambabu Vaddeboina**

GitHub: https://github.com/Ramkmm

---

## 📄 License

See the repository for licensing information.
