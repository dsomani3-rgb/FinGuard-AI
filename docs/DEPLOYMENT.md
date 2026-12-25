# ☁️ FinGuard AI — Cloud Deployment Guide

## Overview

FinGuard AI follows a decoupled full-stack architecture,
allowing the frontend and backend to be deployed independently.

## 🏗️ Proposed Deployment Architecture

```mermaid
flowchart TD
    A[User Browser] --> B[Vercel - React Frontend]
    B --> C[Render - FastAPI Backend]
    B --> D[Auth0 Authentication]
    C --> E[Google Gemini API]
    C --> F[Financial Assessment Engine]
    C --> G[Scenario Simulation Engine]
```

## 🛠️ Deployment Stack

| Component | Platform |
|---|---|
| Frontend | Vercel |
| Backend | Render |
| Authentication | Auth0 |
| Generative AI | Google Gemini |
| Source Control | GitHub |

## 1. Backend Deployment — Render

1. Create an account at https://render.com.
2. Create a new Web Service.
3. Connect the FinGuard-AI GitHub repository.
4. Configure the following settings:

| Setting | Value |
|---|---|
| Root Directory | backend |
| Runtime | Python |
| Build Command | pip install -r requirements.txt |
| Start Command | uvicorn main:app --host 0.0.0.0 --port $PORT |

5. Configure the required backend environment variables.
6. Deploy the backend.
7. Copy the generated backend URL.
8. Verify the health endpoint and Swagger documentation.

## 2. Frontend Deployment — Vercel

1. Create an account at https://vercel.com.
2. Import the FinGuard-AI GitHub repository.
3. Configure the following settings:

| Setting | Value |
|---|---|
| Framework Preset | Vite |
| Root Directory | frontend |
| Install Command | npm install |
| Build Command | npm run build |
| Output Directory | dist |

4. Configure the frontend API URL to point to the
   deployed backend.
5. Configure the required Auth0 environment variables.
6. Deploy the frontend.

## 3. Environment Configuration

Configure the environment variables required by the
application source code, including:

- Google Gemini API credentials
- Backend API URL
- Auth0 domain
- Auth0 client ID

Verify the exact variable names against the source code
before deployment.

Never commit private credentials or .env files to GitHub.

## 4. Production Security Checklist

- [ ] Configure restricted CORS origins
- [ ] Enable HTTPS
- [ ] Protect private API credentials
- [ ] Configure Auth0 callback URLs
- [ ] Verify backend authentication
- [ ] Validate API request payloads
- [ ] Implement appropriate rate limiting
- [ ] Avoid logging sensitive financial information

## 5. Post-Deployment Validation

- [ ] Verify backend health endpoint
- [ ] Verify frontend accessibility
- [ ] Test authentication
- [ ] Complete financial assessment
- [ ] Test AI financial assistant
- [ ] Test scenario simulations
- [ ] Verify dashboard visualizations
- [ ] Check error handling

## 🔄 Alternative Deployment Platforms

The application may also be adapted for:

- Railway
- Render Static Sites
- Docker-based hosting
- AWS
- Google Cloud Platform

## 📌 Deployment Status

This document describes the proposed deployment process.
A publicly accessible production deployment has not yet
been verified.
