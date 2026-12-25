# 🚀 Local Development Setup

## Prerequisites

- Python 3.9+
- Node.js 18+
- npm
- Git

## 1. Clone the Repository

```bash
git clone https://github.com/dsomani3-rgb/FinGuard-AI.git
cd FinGuard-AI
```

## 2. Backend Setup

```bash
cd backend

python3 -m venv venv

source venv/bin/activate

pip install -r requirements.txt

uvicorn main:app --reload --port 8000
```

For Windows, activate the virtual environment using:

```bash
venv\Scripts\activate
```

- Backend: http://localhost:8000
- Swagger API documentation: http://localhost:8000/docs

## 3. Frontend Setup

Open a new terminal from the repository root.

```bash
cd frontend

npm install

npm run dev
```

Frontend: http://localhost:5173

## 4. Application Testing

1. Open the frontend URL.
2. Click "Get My Free Assessment".
3. Complete the financial assessment quiz.
4. Explore the personalized financial dashboard.
5. Test the AI Coach and available simulation features.

## 5. Environment Configuration

Configure the required Gemini API and Auth0 environment
variables according to the application source code.

Never commit API keys, credentials, or private .env files
to the repository.

## 6. Troubleshooting

### Backend does not start

- Verify that the virtual environment is activated.
- Check the installed Python version.
- Confirm all dependencies are installed.

### Frontend cannot reach the backend

- Verify that the backend is running on port 8000.
- Check the API URL and Vite proxy configuration.

### CORS errors

- Verify the allowed origins in backend/main.py.
- Configure production origins before deployment.

### Port already in use

```bash
lsof -i :8000
lsof -i :5173
```

Identify and stop the conflicting process before
restarting the application.
