# API Documentation

## 1. Base URL

During local development, the backend runs on:

```text
http://localhost:5000
```

## 2. Deploy Repository

### Endpoint

```http
POST /api/deploy
```

### Purpose

Starts the deployment workflow for a GitHub repository.

The frontend sends the repository information to the backend through Axios.

## 3. Request Headers

```http
Content-Type: application/json
```

## 4. Request Body

The current project uses the `repositoryUrl` field for the repository URL.

```json
{
  "repositoryUrl": "https://github.com/username/repository.git"
}
```

## 5. Example Request

```http
POST http://localhost:5000/api/deploy
Content-Type: application/json

{
  "repositoryUrl": "https://github.com/username/repository.git"
}
```

## 6. Deployment Workflow

The request is processed through the backend layers:

```text
POST /api/deploy
      |
      v
deployment.routes.js
      |
      v
deployment.controller.js
      |
      v
deployment.service.js
      |
      +----> git.service.js
      |
      +----> docker.service.js
      |
      +----> utils/shell.js
      |
      v
Deployment Result
```

## 7. Deployed Website Route

The Express application serves generated deployment content through the backend's deployment path.

The general form is:

```text
http://localhost:5000/deployments/<deployment-id>/
```

Example:

```text
http://localhost:5000/deployments/firstrepo-<deployment-id>/
```

## 8. Successful Deployment

A successful deployment response contains deployment information used by the frontend to show the result to the user.

The exact response object should be kept synchronized with `deployment.controller.js` if response fields are changed in the source code.

## 9. Error Handling

Deployment errors can occur during:

- Repository validation
- Git clone
- Docker image build
- Docker container startup
- Shell command execution
- File serving

The backend should return an appropriate HTTP error response and message when the deployment workflow fails.

## 10. API Testing

Example PowerShell request:

```powershell
Invoke-RestMethod `
  -Uri "http://localhost:5000/api/deploy" `
  -Method Post `
  -ContentType "application/json" `
  -Body '{"repositoryUrl":"https://github.com/username/repository.git"}'
```
