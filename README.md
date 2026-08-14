# 🚀 One-Click DevOps Deployment Platform

A web-based DevOps automation project that simplifies application deployment from a GitHub repository.

## 📌 What This Project Does

The user provides a GitHub repository URL through the React frontend and starts the deployment process with one action.

The backend then coordinates Git and Docker operations and provides deployment information back to the frontend.

```text
GitHub Repository URL
          ↓
       Deploy
          ↓
   Express Backend
          ↓
     Git Service
          ↓
   Docker Service
          ↓
  Running Application
          ↓
   Deployment URL
```

## 🛠️ Technology Stack

- **Frontend:** React, Vite, Axios, CSS
- **Backend:** Node.js, Express.js
- **Source Control:** Git, GitHub
- **Containerization:** Docker
- **API:** REST

## 📂 Project Structure

```text
one-click-devops-platform/
│
├── backend/
│   ├── deployments/
│   ├── src/
│   │   ├── controllers/
│   │   │   └── deployment.controller.js
│   │   ├── deployments/
│   │   ├── routes/
│   │   │   └── deployment.routes.js
│   │   ├── services/
│   │   │   ├── deployment.service.js
│   │   │   ├── docker.service.js
│   │   │   └── git.service.js
│   │   ├── utils/
│   │   │   └── shell.js
│   │   ├── app.js
│   │   └── server.js
│   ├── package.json
│   └── package-lock.json
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── services/
│   │   │   └── api.js
│   │   ├── App.jsx
│   │   ├── App.css
│   │   ├── index.css
│   │   ├── main.css
│   │   └── main.jsx
│   ├── package.json
│   └── package-lock.json
│
└── documentation/
    ├── 01_Project_Overview.md
    ├── 02_Architecture.md
    ├── 03_Project_Structure.md
    ├── 04_API_Documentation.md
    ├── 05_Milestones.md
    ├── 06_AI_Prompt_Guide.md
    ├── 07_Submission_Guide.md
    ├── 08_Future_Enhancements.md
    └── README.md
```

## 🔌 API

### Deploy Repository

```http
POST /api/deploy
```

Request:

```json
{
  "repositoryUrl": "https://github.com/username/repository.git"
}
```

Local backend:

```text
http://localhost:5000
```

Deployment content is served under:

```text
http://localhost:5000/deployments/<deployment-id>/
```

## ⚙️ Local Setup

### Backend

```bash
cd backend
npm install
npm start
```

### Frontend

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Then open the Vite URL shown in the terminal.

## 🐳 DevOps Workflow

The project demonstrates the following concepts:

- GitHub repository integration
- Git cloning
- REST API communication
- Docker-based deployment
- Node.js backend automation
- React frontend
- Deployment workspace management

## 🎯 Project Objective

The core idea is to make application deployment easier by combining software development and DevOps automation into a single workflow.

## 🔮 Future Scope

- Deployment history
- Container management
- Stable deployment URLs
- Authentication
- GitHub webhooks
- CI/CD
- Cloud deployment
- Kubernetes
- Monitoring
- Custom domains
- Rollback

## 📚 Documentation

Detailed documentation is available in the following files:

1. `01_Project_Overview.md`
2. `02_Architecture.md`
3. `03_Project_Structure.md`
4. `04_API_Documentation.md`
5. `05_Milestones.md`
6. `06_AI_Prompt_Guide.md`
7. `07_Submission_Guide.md`
8. `08_Future_Enhancements.md`

## 👨‍💻 Project

**One-Click DevOps Deployment Platform**

A practical project demonstrating the integration of React, Node.js, Express, GitHub and Docker for automated application deployment.
