# Smritim | Backend API

Node.js backend for the Smritim patient medication-adherence and clinical safety platform.

The API supports medication-related workflows, patient–clinician interactions, adverse-drug-reaction (ADR) reporting, PvPI case workflows, chatbot interactions, and audit logging.

## Capabilities

- Medication and patient workflow APIs
- Patient, clinician, and hospital-administrator roles
- Rule-based ADR evaluation and alert generation
- PvPI case creation, review, and submission workflows
- Patient chatbot endpoints for adherence and symptom flows
- Audit records for sensitive actions

## Architecture

```mermaid
flowchart TD
    CLIENT[Smritim Flutter Client] --> ROUTES[Express REST Routes]
    ROUTES --> MW[Authentication / Role Middleware]
    MW --> SERVICES[Services and Rule Evaluation]
    SERVICES --> MODELS[Sequelize Models]
    MODELS --> DB[(MySQL)]
    SERVICES --> AUDIT[Audit Logging]
```

The project README and source tree describe routes, models, services, middleware, chatbot orchestration, and database configuration. Refer to the implementation for the authoritative endpoint and behaviour details.

## Technology

- Node.js
- Express
- Sequelize ORM
- MySQL
- JWT-based authentication
- LLM integration for chatbot functionality

## Project structure

```text
routes/
models/
services/
middleware/
config/
app.js
server.js
```

## Configure the environment

1. Install dependencies.
2. Create a local `.env` using the safe template in `.env.example`.
3. Configure database connectivity and any required integration credentials.
4. Start the server using the scripts defined in `package.json`.

Never commit a populated `.env` file, access tokens, database passwords, or production credentials.

## Run locally

```bash
npm install
npm run dev
```

Check the actual `package.json` scripts and environment template in this repository for the current runtime configuration.

## Related repositories

- [Smritim Flutter App](https://github.com/Angeliaaju/smritim-app)
- [Smritim Privacy](https://github.com/Angeliaaju/smritim-privacy)

## Important

This repository documents software functionality. It does not by itself establish clinical efficacy, regulatory approval, or compliance certification. Validate security, privacy, and clinical workflows before use with real patient data.
