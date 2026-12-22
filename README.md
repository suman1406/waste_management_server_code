# Waste Management API

Backend prototype for a waste-collection management project, designed around separate roles, facilities and waste statistics.

## Implementation

- Express routes mounted beneath `/api`, with separate routers for authentication, users, facilities, waste statistics, categories and role-specific operations.
- MySQL persistence and schema/seed SQL, with connection initialization.
- OTP and token middleware, validation, and email modules.
- Node cluster workers and optional tunnel integration in the entry point.

| Path | Purpose |
| --- | --- |
| `server.js` | Application entry point and worker lifecycle |
| `routes/`, `controllers/` | HTTP route definitions and workflow handling |
| `middleware/` | Validation, authentication/token and OTP helpers |
| `schema/dbSchema.sql`, `schema/data/data.sql` | Database schema and seed data |
| `connection.js`, `initializeConnection.js` | MySQL setup |
| `email/` | Notification templates and transport |

Companion UI: [waste_management_frontend](https://github.com/suman1406/waste_management_frontend).

## Development prerequisites

Node.js, npm, a disposable local MySQL database and local environment configuration. Recognized variable names include `DB_HOST`, `DB_NAME`, `DB_USER`, `DB_PASS`, `PORT` and `NGROK_AUTH_TOKEN`. Keep real credentials outside Git.

**Important:** The current entry point calls a database seed/reinitialization function and attempts to expose a tunnel. Inspect and disable these actions as needed before running it. Review the RSA helper dependency and ensure the expected local key-generation module is supplied; it is not present in the tracked tree. Do not connect this prototype to shared or production data.

The package manifest defines `npm start` and `npm run dev` after dependency installation. The `test` script starts the server rather than executing a test suite. Runtime and external integrations were not exercised.
