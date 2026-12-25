# 🔌 FinGuard AI — API Documentation

## Overview

FinGuard AI uses a FastAPI backend to provide financial
assessments, AI-powered recommendations, risk analysis,
and insurance information through REST APIs.

## 🌐 Base URL

Local development:

http://localhost:8000

## 📖 Interactive API Documentation

FastAPI provides automatically generated API documentation:

- Swagger UI: http://localhost:8000/docs
- ReDoc: http://localhost:8000/redoc

The backend must be running to access these pages.

## 📡 Core API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Backend health check |
| POST | `/api/analyze` | Financial profile assessment |
| POST | `/api/chat` | AI financial assistant |
| GET | `/api/flood-risk/{zip}` | Preliminary flood risk estimation |
| GET | `/api/insurance-products` | Available insurance products |

## 1. Health Check

**Endpoint:** `GET /`

```bash
curl http://localhost:8000/
```

Used to verify backend availability.

## 2. Financial Profile Assessment

**Endpoint:** `POST /api/analyze`

Analyzes a user's financial profile to generate financial
preparedness insights and personalized recommendations.

### Example Request

```json
{
  "age": 28,
  "annual_income": 72000,
  "monthly_expenses": 3200,
  "dependents": 1,
  "housing_type": "rent",
  "zip_code": "77001",
  "employment": "employed",
  "has_savings": false,
  "savings_months": 0
}
```

### Example API Call

```bash
curl -X POST http://localhost:8000/api/analyze \
  -H "Content-Type: application/json" \
  -d '{
    "age": 28,
    "annual_income": 72000,
    "monthly_expenses": 3200,
    "dependents": 1,
    "housing_type": "rent",
    "zip_code": "77001",
    "employment": "employed",
    "has_savings": false,
    "savings_months": 0
  }'
```

## 3. AI Financial Assistant

**Endpoint:** `POST /api/chat`

Provides financial guidance through the application's
AI assistant.

Consult Swagger UI for the current request and response
schemas.

## 4. Flood Risk Assessment

**Endpoint:** `GET /api/flood-risk/{zip}`

```bash
curl http://localhost:8000/api/flood-risk/77001
```

Provides preliminary location-based risk estimates.

Current estimates are heuristic and should not be
considered authoritative flood-risk assessments.

## 5. Insurance Products

**Endpoint:** `GET /api/insurance-products`

```bash
curl http://localhost:8000/api/insurance-products
```

Retrieves available insurance product information.

## 🔐 Security Considerations

- Store API credentials in environment variables.
- Never expose private API keys in frontend code.
- Configure appropriate production CORS policies.
- Validate incoming request data.
- Avoid exposing sensitive financial information in logs.
- Verify backend authentication before public deployment.

## 🧪 API Testing

The API can be explored and tested using:

- Swagger UI
- Postman
- cURL

## 🚧 Future Improvements

- Automated API testing
- Rate limiting
- Standardized error responses
- API versioning
- Request monitoring
- Enhanced authentication and authorization

## ⚠️ Disclaimer

FinGuard AI is an educational hackathon prototype.
Financial assessments and recommendations are illustrative
and are not professional financial advice.
