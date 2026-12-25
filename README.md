# 🛡️ FinGuard AI

> Smarter decisions. Stronger finances. A more resilient future.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Google Gemini](https://img.shields.io/badge/Google_Gemini-4285F4?style=for-the-badge&logo=google&logoColor=white)
![Auth0](https://img.shields.io/badge/Auth0-EB5424?style=for-the-badge&logo=auth0&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

## 🚀 Project Overview

What if you could understand the financial impact of an unexpected emergency before it actually happened?

FinGuard AI is an AI-powered financial wellness and emergency preparedness platform designed to help individuals evaluate financial risks, simulate spending decisions, and develop personalized strategies for financial resilience.

By combining generative AI, financial scoring algorithms, scenario simulations, and interactive visualizations, FinGuard AI transforms financial information into actionable insights.

🏆 Developed collaboratively during the State Farm Financial Wellness Hackathon.

## 🎯 Problem Statement

Financial uncertainty affects individuals across different income levels. Common challenges include:

- Limited emergency savings
- Unexpected financial emergencies
- Difficulty understanding financial risks
- Lack of personalized financial guidance
- Uncertainty about major financial decisions
- Inadequate insurance preparedness

FinGuard AI addresses these challenges through an interactive and personalized financial wellness experience.

## ✨ Key Features

| Feature | Description |
|---|---|
| 🤖 AI Financial Assistant | Personalized guidance powered by Google Gemini |
| 📊 Financial Preparedness | Weighted financial assessment and resilience scoring |
| 💰 Emergency Fund Analysis | Personalized emergency savings gap calculation |
| 🔮 Decision Simulator | Safe, balanced, and risky financial scenarios |
| 🚨 Emergency Simulation | Financial impact assessment for unexpected job loss |
| 🏠 Risk Assessment | Preliminary location-based risk estimation |
| 🛡️ Insurance Guidance | Profile-based insurance recommendations |
| 📋 Action Plans | Personalized multi-week financial improvement plans |
| 🔐 Authentication | Auth0 authentication integration |
| 📈 Interactive Dashboard | Financial visualizations powered by Recharts |

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[User] --> B[React Frontend]
    B --> C[Auth0 Authentication]
    B --> D[FastAPI Backend]
    D --> E[Financial Scoring Engine]
    D --> F[Scenario Simulation Engine]
    D --> G[Google Gemini API]
    D --> H[Risk Assessment]
    E --> I[Personalized Insights]
    F --> I
    G --> I
    H --> I
    I --> J[Interactive Dashboard]
```

The architecture combines a React-based frontend with a Python backend, integrating financial assessment algorithms and generative AI services through REST APIs.

## 🔄 Application Workflow

```mermaid
flowchart LR
    A[Financial Profile] --> B[Financial Assessment]
    B --> C[Risk Evaluation]
    C --> D[Scenario Simulation]
    D --> E[AI Recommendations]
    E --> F[Action Plan]
```

## 🤖 AI Integration

FinGuard AI combines generative AI with rule-based financial assessment.

- Google Gemini API integration
- Context-aware financial responses
- Personalized recommendations
- Financial profile-based guidance
- Rule-based fallback mechanism
- AI-assisted financial planning

## 📊 Financial Decision Modeling

The application evaluates financial decisions through multiple dimensions:

- Financial preparedness
- Financial resilience
- Financial stress
- Risk exposure
- Goal alignment
- Emergency savings adequacy

Users can explore different financial scenarios and understand their potential consequences before making decisions.

## 🛠️ Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React, JavaScript, Vite |
| Backend | Python, FastAPI |
| Generative AI | Google Gemini API |
| Authentication | Auth0 |
| Data Validation | Pydantic |
| Data Visualization | Recharts |
| Communication | REST APIs |
| Deployment Configuration | Vercel |
| Version Control | Git and GitHub |

## ⚙️ Engineering Highlights

- Full-stack application development
- RESTful API design and integration
- Large language model integration
- Rule-based financial assessment
- Scenario-based decision modeling
- Authentication integration
- Interactive data visualization
- Modular application architecture
- Rapid prototyping
- Collaborative software engineering

## ⚡ Performance Optimization

Optimized the frontend production build using Vite and Rollup vendor code splitting to improve bundle modularity and caching potential.

| Performance Metric | Before | After |
|---|---:|---:|
| Largest JavaScript chunk | 920.49 kB | 411.28 kB |
| Main application bundle | 920.49 kB | 52.19 kB |
| Total JavaScript size | 920.49 kB | 918.03 kB |
| Gzipped JavaScript size | 265.67 kB | 264.35 kB |
| Local build time | 1.23s | 1.16s |
| Chunk-size warnings | Present | Resolved |

### Key Achievements

- Reduced the largest JavaScript chunk by **55.32%**.
- Separated React, Recharts, Auth0, and Markdown dependencies.
- Eliminated production chunk-size warnings.
- Improved bundle modularity and caching potential.
- Successfully verified the production build.
- Verified local Auth0 sign-in.
- Removed environment files from Git tracking.

> Performance measurements are based on local Vite production builds. Runtime loading performance has not been independently benchmarked.

## 👩‍💻 My Contributions

**Dhanashree Nilesh Somani**

As a collaborative team member, I contributed across multiple stages of the project, supporting its design, development, integration, testing, and refinement.

My involvement included cross-functional collaboration across:

- Frontend and user experience
- Backend development and API integration
- AI-powered application features
- Financial assessment workflows
- Application testing and refinement
- Technical discussions and collaborative problem-solving

This project strengthened my practical experience in full-stack engineering, generative AI integration, and rapid application development within a hackathon environment.

## 📈 Project Outcomes

- Developed an integrated financial wellness prototype.
- Combined generative AI with rule-based financial assessments.
- Implemented interactive financial decision simulations.
- Integrated authentication and personalized recommendations.
- Presented financial insights through interactive dashboards.
  
## 📚 Technical Documentation

| Documentation | Description |
|---|---|
| [🚀 Local Setup](docs/SETUP.md) | Installation and local development instructions |
| [🔌 API Documentation](docs/API.md) | REST API endpoints and example requests |
| [☁️ Deployment Guide](docs/DEPLOYMENT.md) | Cloud deployment architecture and configuration |

## 🚧 Development Roadmap

### ✅ Completed Milestones

- [x] Financial preparedness assessment
- [x] AI financial assistant interface
- [x] Financial decision simulator
- [x] Emergency preparedness analysis
- [x] Interactive financial dashboard
- [x] Auth0 authentication integration
- [x] Technical documentation
- [x] Application screenshots
- [x] GitHub project management board
- [x] Python 3.12 compatibility setup
- [x] Frontend vendor code splitting
- [x] Production build verification
- [x] Environment files removed from Git tracking

### 🔮 Future Enhancements

- [ ] Secure cloud deployment using Vercel and Render
- [ ] Rotation of previously exposed credentials
- [ ] Improved AI conversational memory
- [ ] Deterministic insurance scoring
- [ ] Authoritative FEMA flood-risk data integration
- [ ] Persistent user profiles and financial history
- [ ] Comprehensive automated testing
- [ ] GitHub Actions CI/CD pipeline
- [ ] Docker containerization
- [ ] Enhanced financial data privacy
- [ ] API rate limiting
- [ ] Expanded emergency simulation scenarios
- [ ] Mobile responsiveness improvements
- [ ] Runtime performance benchmarking

## ⚠️ Disclaimer

FinGuard AI is an educational hackathon prototype designed to support financial awareness and preparedness.

Financial scores, insurance recommendations, and location-based risk estimates are illustrative. They are not independently validated and should not be treated as professional financial, investment, or insurance advice.

## 🤝 Team and Project Attribution

This project was developed collaboratively as part of the State Farm Financial Wellness Hackathon.

This repository is a portfolio fork of the original collaborative project, preserving the team's work and contribution history.

🔗 [Original Team Repository](https://github.com/maheshjakaraddi25/Hackathon-2026)

---

**Building financial resilience through intelligent technology.**
