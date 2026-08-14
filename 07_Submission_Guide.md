# Project Submission Guide

## 1. Source Code Checklist

Before submission, verify:

- [ ] Backend source code is present.
- [ ] Frontend source code is present.
- [ ] `package.json` files are present.
- [ ] Required source files are committed.
- [ ] Documentation files are committed.
- [ ] No unnecessary temporary files are committed.

## 2. Security Checklist

Never commit:

- Passwords
- API keys
- Access tokens
- Private SSH keys
- Cloud secret keys
- Docker registry credentials
- Secret `.env` files

Use environment variables for sensitive configuration.

## 3. Backend Verification

Confirm that the backend starts successfully:

```bash
cd backend
npm install
npm start
```

Expected local backend address:

```text
http://localhost:5000
```

## 4. Frontend Verification

Confirm that the frontend starts successfully:

```bash
cd frontend
npm install
npm run dev
```

Open the Vite development URL displayed in the terminal.

## 5. Deployment Test

Perform the following test:

```text
Open frontend
      |
      v
Enter GitHub repository URL
      |
      v
Click Deploy
      |
      v
Backend receives POST /api/deploy
      |
      v
Repository is processed
      |
      v
Docker deployment workflow runs
      |
      v
Deployment result is returned
      |
      v
Open deployment URL
```

## 6. GitHub Repository Checklist

- [ ] Repository is public or otherwise accessible to the deployment environment.
- [ ] README is present.
- [ ] Documentation is present.
- [ ] Source code is organized.
- [ ] No secrets are committed.
- [ ] Project can be explained during demonstration.

## 7. Presentation Points

During a project presentation, explain:

1. The problem being solved.
2. Why GitHub and Docker are used.
3. How React communicates with Express.
4. How the deployment controller and service work.
5. How Git cloning is handled.
6. How Docker operations are handled.
7. How deployment files are served.
8. What challenges were encountered.
9. What future improvements are planned.

## 8. Final Demo

The strongest demonstration is:

```text
GitHub URL
    ↓
One Click
    ↓
Automated Deployment
    ↓
Deployment URL
    ↓
Running Website
```
