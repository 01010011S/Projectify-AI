# Projectify-AI

Projectify-AI is a full-stack web application for submitting software projects, analyzing project details and selected source files with Google Gemini, and reviewing scores, feedback, and improvement suggestions.

## Badges

[![Node.js](https://img.shields.io/badge/Node.js-18%2B-339933?logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-4-000000?logo=express&logoColor=white)](https://expressjs.com/)
[![Firebase](https://img.shields.io/badge/Firebase-Admin%20%2B%20Firestore-FFCA28?logo=firebase&logoColor=black)](https://firebase.google.com/)
[![Google Gemini](https://img.shields.io/badge/Google-Gemini%20API-4285F4?logo=googlegemini&logoColor=white)](https://ai.google.dev/)
[![MIT License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

## Navigation

- [Overview](#overview)
- [Key Features](#key-features)
- [Technology Stack](#technology-stack)
- [How It Works](#how-it-works)
- [Workflow Diagram](#horizontal-application-workflow-diagram)
- [Screenshots](#application-screenshots)
- [Demo GIF](#application-demo-gif)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Installation](#installation-and-setup)
- [Configuration](#environment-configuration)
- [API Reference](#api-reference)
- [Testing](#testing)
- [Contributing](#contributing)
- [License](#license)
- [Contact](#contact)

## Overview

Projectify-AI provides a browser-based dashboard for creating and managing software project records. The backend can send project descriptions and a bounded selection of source text from an optional ZIP archive to Gemini for analysis. Results include a score, summary, strengths, and suggestions.

The application supports two local/backend configurations:

- **Firebase mode:** Firebase Authentication verifies user sessions and Firestore stores user and project records.
- **Local demo mode:** Local demo accounts and projects are kept in process memory. This mode is intended for local evaluation; data is cleared when the backend stops.

## Key Features

- Firebase email/password authentication in Firebase mode.
- Local demo registration and login without Firebase credentials.
- Project creation, listing, retrieval, update, deletion, and re-analysis.
- Optional ZIP upload, limited to 50 MB, for source-file analysis.
- Gemini-powered analysis, with mock analysis when Gemini is not configured or a request fails.
- Dashboard views for project scores, feedback, strengths, and suggestions.

ZIP contents are processed temporarily. The archive is not stored with the project. The parser reads up to 30 supported text files and 50 KB total (up to 10 KB per file), skips common dependency/build directories and common secret/key files, and does not extract files into the project tree.

## Technology Stack

| Area | Technologies |
| --- | --- |
| Runtime | Node.js 18 or later |
| Backend | Express 4 |
| Frontend | HTML, CSS, browser JavaScript |
| Authentication | Firebase Authentication; local demo auth for local evaluation |
| Database | Firebase Firestore; in-memory project store in local demo mode |
| AI | Google Generative AI SDK and Gemini |
| ZIP uploads | Multer and yauzl |
| Tests | Jest and Supertest |

## How It Works

1. The user opens the landing page and accesses the dashboard.
2. The user signs in with Firebase or creates a local demo account, depending on the backend mode.
3. The user enters a project name and description, with an optional GitHub URL and ZIP archive.
4. The frontend submits the project to the Express API. The API verifies the Firebase ID token or local demo token.
5. For an uploaded ZIP, the backend validates the upload and reads a bounded set of supported source files without extracting them.
6. The Gemini service analyzes the project details and included source text. If Gemini is unavailable, the service returns mock analysis.
7. The backend stores the project and analysis in Firestore or, in local demo mode, in memory.
8. The dashboard displays the saved project and its analysis results.

## Horizontal Application Workflow Diagram

```mermaid
flowchart LR
    A["Open Projectify-AI"] --> B["Access the dashboard"]
    B --> C["Sign in or create an account"]
    C --> D["Enter project details"]
    D --> E["Submit project and optional ZIP"]
    E --> F["Express API verifies session"]
    F --> G["Validate fields and ZIP limits"]
    G --> H{"ZIP attached?"}
    H -- "Yes" --> I["Read bounded source text"]
    H -- "No" --> J["Use project details"]
    I --> K["Build analysis prompt"]
    J --> K
    K --> L{"Gemini available?"}
    L -- "Yes" --> M["Request Gemini analysis"]
    L -- "No or request fails" --> N["Return mock analysis"]
    M --> O["Save project and analysis"]
    N --> O
    O --> P["Store in Firestore or local memory"]
    P --> Q["Display scores and feedback"]
```

## Application Screenshots

### Landing Page

![Projectify-AI landing page](docs/screenshots/landing-page.png)

### Dashboard

![Projectify-AI dashboard overview](docs/screenshots/dashboard.png)

### Project Scores and AI Suggestions

![Project scores and AI suggestions](docs/screenshots/ai-analysis.png)

### Project Management and ZIP Submission

![Project management and ZIP submission form](docs/screenshots/project-management.png)

## Application Demo GIF

![Projectify-AI application demo](docs/screenshots/GIF.gif)

## Project Structure

```text
Projectify-AI/
├── backend/
│   ├── src/
│   │   ├── config/
│   │   │   ├── firebase.js
│   │   │   └── localDemo.js
│   │   ├── controllers/
│   │   │   ├── authController.js
│   │   │   └── projectController.js
│   │   ├── middleware/
│   │   │   ├── authMiddleware.js
│   │   │   ├── projectUploadMiddleware.js
│   │   │   └── projectUploadMiddleware.test.js
│   │   ├── models/
│   │   │   └── Project.js
│   │   ├── routes/
│   │   │   ├── authRoutes.js
│   │   │   └── projectRoutes.js
│   │   └── services/
│   │       ├── archiveService.js
│   │       ├── archiveService.test.js
│   │       ├── geminiService.js
│   │       ├── localDemoAuth.js
│   │       └── localDemoAuth.test.js
│   ├── .gitignore
│   ├── package.json
│   ├── package-lock.json
│   └── server.js
├── docs/
│   └── screenshots/
│       ├── ai-analysis.png
│       ├── dashboard.png
│       ├── GIF.gif
│       ├── landing-page.png
│       └── project-management.png
├── frontend/
│   └── public/
│       ├── css/
│       │   ├── auth.css
│       │   ├── dashboard.css
│       │   └── style.css
│       ├── js/
│       │   ├── api.js
│       │   ├── auth.js
│       │   └── dashboard.js
│       ├── dashboard.html
│       └── index.html
├── .gitignore
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

## Prerequisites

- Node.js 18 or later and npm.
- A local static-file server for the frontend, such as the VS Code Live Server extension.
- For Firebase-backed operation: a Firebase project with Authentication and Firestore configured, plus a Firebase Admin service-account credential.
- For real Gemini analysis: a Google AI Studio API key. Without a Gemini key, the backend uses its mock analysis response.

## Installation and Setup

Clone the repository and install backend dependencies:

```bash
git clone https://github.com/sam-naan/Projectify-AI.git
cd Projectify-AI/backend
npm install
```

The frontend is static HTML, CSS, and JavaScript and has no separate build step. Serve `frontend/public` at `http://localhost:5500` (for example, with VS Code Live Server).

## Environment Configuration

Create `backend/.env` for Firebase-backed operation. Supported variables read by the backend include:

| Variable | Purpose |
| --- | --- |
| `PORT` | Backend listen port; defaults to `5000` outside demo mode. The local frontend API client targets port `5001`, so use `PORT=5001` for a Firebase-backed local run. |
| `FRONTEND_URL` | Comma-separated allowed frontend origins for CORS, such as `http://localhost:5500`. |
| `FIREBASE_SERVICE_ACCOUNT` | Firebase Admin service-account JSON content or a path to the JSON file. |
| `GEMINI_API_KEY` | Google Gemini API key. If omitted, mock analysis is used. |
| `GEMINI_MODEL` | Gemini model name; defaults to `gemini-1.5-pro`. |
| `NODE_ENV` | Runtime environment. The Firebase configuration has a development fallback when Firebase Admin initialization fails. |
| `LOCAL_DEMO_MODE` | Enables local demo behavior only when set to `true` with `NODE_ENV=development`. Prefer the `npm run demo` script, which sets this mode for you. |
| `DEMO_PORT` | Optional port override for `npm run demo`; defaults to `5001`. |

Example values (replace placeholders with your own configuration):

```env
PORT=5001
FRONTEND_URL=http://localhost:5500
FIREBASE_SERVICE_ACCOUNT=./firebase-service-account.json
GEMINI_API_KEY=your-own-gemini-api-key
GEMINI_MODEL=gemini-1.5-pro
```

Do not commit `.env` or private credentials. Both root and backend ignore rules exclude `.env` and Firebase service-account JSON files.

## Firebase Configuration

In Firebase-backed mode, the frontend initializes Firebase Authentication and the backend uses Firebase Admin to verify ID tokens and access Firestore. To configure the Admin SDK:

1. Create or select the Firebase project used by the frontend.
2. Enable Email/Password authentication and Firestore.
3. Create a service-account key in Firebase Console.
4. Store the JSON file locally in `backend/` and set `FIREBASE_SERVICE_ACCOUNT=./firebase-service-account.json`, or provide the JSON through that variable.
5. Set `PORT=5001` for local use so the API port matches the frontend's API client.

The frontend Firebase client configuration is in `frontend/public/index.html` and `frontend/public/dashboard.html`. The backend also has Firebase project identifiers in `backend/src/config/firebase.js`. These settings must refer to the same Firebase project. Never publish the service-account JSON or put private credentials in frontend files.

For a no-credential preview, use [Local Demo Mode](#running-the-application). Demo accounts and project records are in memory and disappear when the backend restarts.

## Gemini AI Configuration

Set `GEMINI_API_KEY` in `backend/.env` to enable requests to Google's Generative AI service. `GEMINI_MODEL` selects the model and defaults to `gemini-1.5-pro`. If the key is absent or a Gemini request fails, the service returns mock analysis; this fallback is useful for local interface testing but is not a real evaluation.

When a ZIP is submitted, supported source text is included in the analysis prompt. Remove secrets and confidential data before uploading.

## Running the Application

### Local Demo Mode (No Firebase Credentials)

Start the backend from the repository root:

```bash
npm run demo --prefix backend
```

This starts the API on `127.0.0.1:5001`, enables local demo authentication, and keeps projects in memory. It does not require Firebase credentials. Accounts and project records reset when the backend stops.

In a second terminal, serve `frontend/public` on port `5500` using a local static-file server, then open:

```text
http://localhost:5500
```

### Firebase-Backed Mode

After configuring Firebase credentials and `PORT=5001` in `backend/.env`, run:

```bash
npm run dev --prefix backend
```

Then serve `frontend/public` on port `5500` and open `http://localhost:5500`.

## API Reference

All API routes are under `/api`. Endpoints marked **Demo only** are intended for local demo mode.

### Health and Authentication

| Method | Route | Purpose | Authentication |
| --- | --- | --- | --- |
| `GET` | `/health` | Backend health status. | None |
| `GET` | `/api/auth/mode` | Reports whether the backend is in Firebase or local demo mode. | None |
| `GET` | `/api/auth/health` | Authentication service health status. | None |
| `POST` | `/api/auth/register` | Stores the user record after the frontend creates a Firebase Auth account. | None |
| `POST` | `/api/auth/login` | Looks up the user record by UID or email; Firebase client code handles sign-in. | None |
| `GET` | `/api/auth/verify` | Verifies the bearer token and returns user information. | Bearer token |
| `GET` | `/api/auth/me` | Returns the current user's profile. | Bearer token |
| `PUT` | `/api/auth/me` | Updates the current user's display name or photo URL. | Bearer token |
| `POST` | `/api/auth/logout` | Returns server-side logout instructions; Firebase sign-out is performed by the frontend. | Bearer token |
| `POST` | `/api/auth/custom-token` | Creates a Firebase custom token for a UID. | Bearer token |
| `GET` | `/api/auth/check` | Checks for an optional authenticated user. | Optional bearer token |
| `POST` | `/api/auth/demo/register` | Creates an in-memory local demo account and session. | None; **Demo only** |
| `POST` | `/api/auth/demo/login` | Signs in to a local demo account. | None; **Demo only** |
| `GET` | `/api/auth/demo/session` | Validates and returns the current local demo session. | Demo bearer token; **Demo only** |
| `POST` | `/api/auth/demo/logout` | Revokes the supplied local demo session. | Demo bearer token; **Demo only** |

### Projects

| Method | Route | Purpose | Authentication |
| --- | --- | --- | --- |
| `GET` | `/api/projects` | Lists the current user's projects. | Bearer token |
| `POST` | `/api/projects` | Creates a project and requests AI analysis. Accepts multipart form data, with optional `projectZip`. | Bearer token |
| `GET` | `/api/projects/:id` | Retrieves a project by ID. | Bearer token |
| `PUT` | `/api/projects/:id` | Updates a project by ID. | Bearer token |
| `DELETE` | `/api/projects/:id` | Deletes a project by ID. | Bearer token |
| `POST` | `/api/projects/:id/analyze` | Runs AI analysis again for a project. | Bearer token |
| `GET` | `/api/projects/ai/status` | Returns Gemini service availability and model information. | None |

## Testing

The backend tests use Jest and Supertest. From the repository root, run:

```bash
npm test --prefix backend -- --runInBand
```

The current tests cover local demo authentication, ZIP upload middleware, and ZIP source-file parsing.

## Security Considerations

- Keep Firebase service-account JSON and `.env` files private; do not commit them.
- Use Firebase mode with valid Firebase Admin credentials for persistent, Firebase-backed operation.
- Local demo mode is restricted to the loopback interface and is for development only. Its accounts, tokens, and projects are temporary and stored in memory.
- ZIP files are limited to 50 MB, parsed without extracting paths, and removed from the temporary upload location after processing.
- The ZIP parser omits common secret/key files by name, but cannot detect every secret embedded in source code. Review archives before uploading.
- ZIP source text may be sent to the configured Gemini provider. Do not upload credentials, personal data, or code you are not authorized to share.
- Review Firebase Security Rules and restrict Firebase client API-key usage in the Firebase Console before deployment.

## Contributing

Projectify-AI participates in **Open Source Sprint 2026**. Contributions should follow the repository's [CONTRIBUTING.md](CONTRIBUTING.md).

1. Fork [the repository](https://github.com/sam-naan/Projectify-AI).
2. Clone your fork.
3. Create a feature branch.
4. Make a focused change.
5. Run the backend tests with `npm test --prefix backend -- --runInBand`.
6. Commit and push your branch to your fork.
7. Open a Pull Request against the upstream repository.

## License

Projectify-AI is distributed under the MIT License. See [LICENSE](LICENSE).

## Acknowledgements

- [Google Gemini](https://ai.google.dev/) for the generative AI API.
- [Firebase](https://firebase.google.com/) for Authentication and Firestore.
- [Express](https://expressjs.com/) and [Node.js](https://nodejs.org/) for the backend runtime.
- Open Source Sprint 2026 contributors and the open-source community.

## Contact

Maintainer: **Samnaan Sanadi**

- GitHub: [https://github.com/sam-naan](https://github.com/sam-naan)
- Email: [sanadisamnaan@gmail.com](mailto:sanadisamnaan@gmail.com)
- Repository: [https://github.com/sam-naan/Projectify-AI](https://github.com/sam-naan/Projectify-AI)
