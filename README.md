# IntelliResumeAI

<div align="center">

### AI-Assisted Resume Analysis & Career Guidance

A resume analysis application combining an Angular client, ASP.NET Core Web API, SQL Server and LLM-powered analysis services.

![Angular](https://img.shields.io/badge/Angular-11-DD0031?logo=angular&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-.NET_7-512BD4?logo=dotnet&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?logo=microsoftsqlserver&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT-000000?logo=jsonwebtokens&logoColor=white)
![AI](https://img.shields.io/badge/AI-Groq_%7C_Gemini-6D5DFB)

</div>

---

## Project Overview

**IntelliResumeAI** is an AI-assisted resume analysis project. A user can register and sign in, upload a PDF resume, extract its text and request an AI-generated analysis. The analysis prompt is designed to return structured career feedback such as an ATS-style score, profile summary, skills, missing skills, strengths, weaknesses, suggestions, a learning roadmap and interview questions.

The checked-in backend uses ASP.NET Core on **.NET 7**, SQL Server through Entity Framework Core, JWT bearer authentication and PDF text extraction with PdfPig. The Angular frontend package manifest identifies **Angular 11** and TypeScript.

> **Implementation note:** The repository contains both Groq and Gemini service classes. The currently registered AIController calls GroqService. Do not assume Gemini is the active provider in the current request flow.

## Key Capabilities in the Source

- User registration and login.
- Password hashing using BCrypt.
- JWT token generation and bearer-token validation.
- Authenticated resume upload endpoint.
- PDF text extraction using PdfPig.
- AI analysis endpoint using the Groq chat-completions API.
- Prompt schema for ATS-style scoring, skill extraction, recommendations, learning roadmap and interview questions.
- SQL Server persistence through Entity Framework Core.
- Swagger documentation with Bearer authentication support.

The AI output is an automated assessment aid, not a guaranteed ATS score or a hiring decision. Users should review suggestions for accuracy and relevance.

## Application Workflow

```mermaid
flowchart TD
    A[User] --> B[Angular Application]
    B --> C[Register / Login]
    C --> D[ASP.NET Core Auth API]
    D --> E[JWT Bearer Token]
    E --> F[Authenticated Resume Upload]
    F --> G[PDF stored by API]
    G --> H[PdfPig text extraction]
    H --> I[Resume text]
    I --> J[AI Analyze endpoint]
    J --> K[Groq LLM service]
    K --> L[Structured analysis response]
    L --> B
    D --> DB[(SQL Server)]
    F --> DB
```

## Technology Stack

| Layer | Technology | Role |
|---|---|---|
| Frontend | Angular 11, TypeScript, SCSS | Resume application UI |
| Backend | ASP.NET Core Web API, .NET 7 | Authentication, upload and AI endpoints |
| Authentication | JWT Bearer, BCrypt.Net | Token-based authentication and password hashing |
| ORM | Entity Framework Core 7 | SQL Server persistence |
| Database | Microsoft SQL Server | User and resume-related records |
| PDF processing | PdfPig | Extract text from PDF pages |
| AI integration | Groq API | Resume analysis via LLM |
| Additional service code | Gemini API client | Alternative AI integration class present in repository |
| API documentation | Swagger / Swashbuckle | Development-time API exploration |

## Architecture & Main Components

### Backend

- `AuthController`: registration, login and JWT creation.
- `ResumeController`: authenticated PDF upload, user association, file persistence and PDF text extraction.
- `AIController`: authenticated resume-analysis endpoint.
- `GroqService`: builds the analysis prompt, calls Groq and extracts the model response.
- `GeminiService`: contains a separate Gemini API integration.
- `AppDbContext`: Entity Framework Core database context.
- `Models` and `DTOs`: represent user, resume, analysis and request/response data.

### Frontend

The Angular application contains routing, authentication guard and feature pages, including dashboard and landing-page components. The root package manifest lists Angular 11 dependencies and the Angular CLI scripts.

## Repository Structure

```text
IntelliResumeAI/
├── IntelliResumeAI.API/
│   ├── Controllers/
│   │   ├── AuthController.cs
│   │   ├── ResumeController.cs
│   │   └── AIController.cs
│   ├── Services/
│   │   ├── GroqService.cs
│   │   └── GeminiService.cs
│   ├── Data/
│   ├── DTOs/
│   ├── Models/
│   ├── Migrations/
│   ├── Program.cs
│   └── IntelliResumeAI.API.csproj
├── src/
│   └── app/
│       ├── guards/
│       ├── pages/
│       └── app-routing.module.ts
├── angular.json
├── package.json
└── README.md
```

## API Overview

The routes below are based on the controller attributes and actions in the checked-in source.

| Method | Endpoint | Purpose | Authentication |
|---|---|---|---|
| GET | `/api/Auth/test` | API connectivity test | Not marked as protected |
| POST | `/api/Auth/register` | Register a user | Not marked as protected |
| POST | `/api/Auth/login` | Authenticate and issue JWT | Not marked as protected |
| POST | `/api/Resume/upload` | Upload a PDF and extract text | JWT required |
| POST | `/api/AI/analyze` | Analyze supplied resume text | JWT required |

The login response includes a token and basic user information. Send the token to protected endpoints using the HTTP header:

```http
Authorization: Bearer <your-jwt-token>
```

## Prerequisites

- .NET 7 SDK compatible with the project target.
- Node.js and npm compatible with the Angular 11 toolchain.
- SQL Server instance.
- Angular CLI (can be invoked through the local npm scripts).
- Groq API key for the active AI analysis flow.

## Configuration

Configure the SQL Server connection string and JWT settings using local development configuration or environment variables:

- `ConnectionStrings:DefaultConnection`
- `Jwt:Issuer`
- `Jwt:Audience`
- `Jwt:Key`
- `Groq:ApiKey`

The Gemini service reads `Gemini:ApiKey` if that service is wired into a request flow.

**Never commit API keys, JWT signing keys, passwords, connection strings containing credentials or real user resumes.** Prefer user secrets or environment variables for local development.

## Run Locally

### 1. Configure the backend

Set the required SQL Server connection string and JWT settings outside source control. Restore and run the API:

```powershell
cd IntelliResumeAI.API
dotnet restore
dotnet run
```

Swagger is configured for the Development environment. Use the URL printed by the .NET host.

### 2. Configure the frontend

From the repository root:

```powershell
npm install
npm start
```

The Angular CLI serves the application locally. Use the address printed in the terminal.

### 3. Build the frontend

```powershell
npm run build
```

## Security, Privacy & Deployment Readiness

This repository handles highly sensitive resume documents and personal information. Before using it with real users or deploying it publicly, address the following:

- **Committed upload files:** The repository currently contains many PDF files under `IntelliResumeAI.API/Uploads`. Review ownership and consent, remove any personal documents from the public repository, and consider cleaning Git history so removed files are not retained in earlier commits.
- **Upload validation:** The visible upload action checks for a non-null file but should be strengthened with extension/content validation, size limits, safe storage permissions and robust error handling.
- **File handling:** Ensure the upload directory exists, avoid exposing physical paths, and implement retention/deletion controls.
- **CORS:** The current backend policy allows any origin. Restrict it to trusted frontend origins before deployment.
- **Secrets:** Keep Groq/Gemini keys and JWT signing keys outside committed configuration. Rotate any credentials that may have been exposed.
- **AI output:** Validate and safely parse model output; do not trust generated scores or recommendations as authoritative.
- **Operational readiness:** Add automated tests, structured logging, rate limiting and production error handling.

## Current Scope & Limitations

This documentation reflects the implementation visible in the repository. The AI controller currently routes to GroqService. The GeminiService class exists separately, but is not registered as the active analysis provider in the shown Program.cs / AIController flow. The README does not claim that unimplemented roadmap or UI behavior is production-ready.

## Future Enhancements

- Add robust PDF upload validation and secure document lifecycle management.
- Add provider selection and a common abstraction for Groq and Gemini.
- Persist analysis history and expose a dedicated analysis retrieval API.
- Add structured response validation and retry/error handling.
- Add unit and integration tests.
- Upgrade the legacy Angular 11 and .NET 7 stack after compatibility review.

## License

No explicit license terms are stated in this README. Review the repository's license status before reuse or redistribution.
