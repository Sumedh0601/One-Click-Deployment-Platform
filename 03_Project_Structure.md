# Project Structure

## 1. Actual Project Structure

The documentation below follows the project structure visible in the current VS Code project.

```text
one-click-devops-platform/
│
├── backend/
│   ├── deployments/
│   │   └── firstrepo-<deployment-id>/
│   │       └── index.html
│   │
│   ├── node_modules/
│   │
│   ├── src/
│   │   ├── controllers/
│   │   │   └── deployment.controller.js
│   │   │
│   │   ├── deployments/
│   │   │   └── firstrepo-<deployment-id>/
│   │   │       └── index.html
│   │   │
│   │   ├── routes/
│   │   │   └── deployment.routes.js
│   │   │
│   │   ├── services/
│   │   │   ├── deployment.service.js
│   │   │   ├── docker.service.js
│   │   │   └── git.service.js
│   │   │
│   │   ├── utils/
│   │   │   └── shell.js
│   │   │
│   │   ├── app.js
│   │   └── server.js
│   │
│   ├── package.json
│   └── package-lock.json
│
├── frontend/
│   ├── dist/
│   ├── node_modules/
│   ├── public/
│   │
│   ├── src/
│   │   ├── assets/
│   │   ├── services/
│   │   │   └── api.js
│   │   ├── App.css
│   │   ├── App.jsx
│   │   ├── index.css
│   │   ├── main.css
│   │   └── main.jsx
│   │
│   ├── .gitignore
│   ├── eslint.config.js
│   ├── index.html
│   ├── package.json
│   ├── package-lock.json
│   └── README.md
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

## 2. Backend Modules

### `controllers/deployment.controller.js`
Handles the deployment API request at the controller level and passes the deployment work to the appropriate service.

### `routes/deployment.routes.js`
Defines the backend deployment API route.

### `services/deployment.service.js`
Coordinates the overall deployment workflow.

### `services/git.service.js`
Contains Git/GitHub-related deployment operations such as repository handling and cloning.

### `services/docker.service.js`
Contains Docker-related deployment operations.

### `utils/shell.js`
Provides a reusable mechanism for executing shell commands from the Node.js backend.

### `app.js`
Creates/configures the Express application and middleware/routes.

### `server.js`
Starts the backend server.

## 3. Frontend Modules

### `App.jsx`
Main React application component and user interface logic.

### `services/api.js`
Central location for frontend API communication using Axios.

### `main.jsx`
React application entry point.

### CSS Files
`App.css`, `index.css`, and `main.css` contain the application's styling.

## 4. Deployment Directory

The backend contains a `deployments` directory where deployment output/workspaces are stored.

A deployment directory uses a generated identifier such as:

```text
firstrepo-1786173078473
```

The exact identifier changes for each deployment.
