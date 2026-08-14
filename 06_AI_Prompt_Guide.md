# AI Prompt Guide

## 1. Purpose

AI tools can be used as development assistants during the implementation of the One-Click DevOps Deployment Platform.

The developer remains responsible for understanding, testing, and validating every generated solution.

## 2. Recommended Prompt Structure

A useful technical prompt should include:

```text
Project context
+
Relevant file/code
+
Exact error
+
Expected result
+
Constraints
```

## 3. Backend Debugging Prompt

```text
I am building a Node.js and Express based One-Click DevOps Deployment Platform.

My backend receives a GitHub repository URL and performs deployment operations.

Here is my deployment controller/service code:
[PASTE CODE]

Here is the exact error:
[PASTE ERROR]

Explain the root cause and provide the smallest safe change required to fix it.
Do not change unrelated parts of the project.
```

## 4. Frontend API Prompt

```text
I have a React + Vite frontend.

My Express backend exposes:
POST /api/deploy

The request body contains:
{
  "repositoryUrl": "..."
}

Here is my current api.js and App.jsx:
[PASTE CODE]

Connect the frontend to the backend using Axios and handle loading, success and error states.
```

## 5. Docker Debugging Prompt

```text
My Node.js deployment service is executing Docker commands.

Here is the Docker service:
[PASTE CODE]

Here is the exact Docker error:
[PASTE ERROR]

Explain the cause, check the command syntax, and provide a corrected implementation without changing the rest of the deployment architecture.
```

## 6. Git Debugging Prompt

```text
My deployment platform clones a GitHub repository using Node.js.

Here is git.service.js:
[PASTE CODE]

The clone operation fails with:
[PASTE ERROR]

Identify the problem and provide a safe fix.
```

## 7. Documentation Prompt

```text
Create documentation only from the code and project structure I provide.

Project:
One-Click DevOps Deployment Platform

Technology:
React, Vite, Axios, Node.js, Express, Git/GitHub and Docker.

Do not invent endpoints, files, features, cloud services or database components that are not present in the supplied project.
```

## 8. AI Usage Best Practices

- Provide the exact error message.
- Provide the relevant file rather than the entire project when possible.
- Ask AI to explain the root cause.
- Review generated code before applying it.
- Test changes locally.
- Never expose passwords, tokens, private keys, or other secrets in prompts.
- Keep documentation synchronized with the actual code.

## 9. Important Principle

AI should be treated as a development assistant, not as a replacement for understanding the project's architecture and implementation.
