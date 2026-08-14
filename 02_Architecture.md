# System Architecture

## 1. Architecture Overview

The project follows a frontend-backend-service architecture.

```text
+----------------------+
|        User          |
+----------+-----------+
           |
           v
+----------------------+
| React + Vite         |
| Frontend             |
+----------+-----------+
           |
           | Axios
           | POST /api/deploy
           v
+----------------------+
| Node.js + Express    |
| Backend API          |
+----------+-----------+
           |
           v
+----------------------+
| Deployment Controller |
+----------+-----------+
           |
           v
+----------------------+
| Deployment Service   |
+-----+------------+---+
      |            |
      v            v
+-----------+  +-----------+
| Git       |  | Docker    |
| Service   |  | Service   |
+-----+-----+  +-----+-----+
      |              |
      v              v
 GitHub Repo     Docker Engine
                       |
                       v
                Running Container
                       |
                       v
                Deployed Website
```

## 2. Frontend Layer

The frontend is implemented using React and Vite.

Important frontend components visible in the project structure:

```text
frontend/
└── src/
    ├── assets/
    ├── services/
    │   └── api.js
    ├── App.jsx
    ├── App.css
    ├── index.css
    ├── main.css
    └── main.jsx
```

### Responsibilities

- Provide the deployment user interface.
- Accept the GitHub repository URL.
- Send deployment requests to the backend through Axios.
- Display deployment status and the resulting deployment information.

## 3. Backend Layer

The backend is implemented using Node.js and Express.

```text
backend/
└── src/
    ├── controllers/
    │   └── deployment.controller.js
    ├── deployments/
    ├── routes/
    │   └── deployment.routes.js
    ├── services/
    │   ├── deployment.service.js
    │   ├── docker.service.js
    │   └── git.service.js
    ├── utils/
    │   └── shell.js
    ├── app.js
    └── server.js
```

### Responsibilities

- Receive deployment requests.
- Route API requests to the deployment controller.
- Coordinate the deployment service.
- Perform Git operations.
- Perform Docker operations.
- Execute required shell commands.
- Serve deployed application files.

## 4. Deployment Flow

```text
1. User enters GitHub repository URL
                |
                v
2. Frontend sends API request
                |
                v
3. Express route receives request
                |
                v
4. Deployment controller processes request
                |
                v
5. Deployment service starts deployment
                |
                +------> Git service
                |
                +------> Docker service
                |
                v
6. Application is deployed
                |
                v
7. Backend returns deployment information
                |
                v
8. Frontend displays deployment result
```

## 5. Separation of Responsibilities

The project separates Git, Docker, deployment orchestration, and shell execution into different modules. This makes the code easier to understand, test, maintain, and extend.
