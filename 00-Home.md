# Nexora Core Wiki

Nexora Core is a Go system for managing company communication with customers via WhatsApp, with an API built on Gin, PostgreSQL, JWT, Server-Sent Events (SSE), and experimental auto-reply and AI features.

> These documents are based on the current version of the repository. The project is experimental/educational, and some parts of WhatsApp and AI are incomplete or experimental.

## Wiki sections

- [Installation and Running](01-Installation.md)
- [Full User Guide](10-Quick-Start-User-Guide.md)
- [Configuration and Environment](02-Configuration.md)
- [API Reference](03-API-Reference.md)
- [Project Methods](04-Methods.md)
- [Database](05-Database.md)
- [WhatsApp and SSE](06-WhatsApp-and-SSE.md)
- [Models and Types](07-Models.md)
- [Security and Project Status](08-Security.md)
- [Troubleshooting](09-Troubleshooting.md)

## Runtime Architecture (brief)

```text
Client / Flutter Web
        |
        v
Gin HTTP API --> JWT Middleware --> PostgreSQL
        |
        +--> WhatsApp (whatsmeow / Meta API)
        +--> SSE events
        +--> Bot replies / experimental Gemini
```

## Important notes

- The existing frontend is a prebuilt Flutter Web app; the Dart source is not included in this repository/version.
- The database is initialized when the server starts via `InitDatabase`.
- Do not use the credentials/settings included in this project copy; replace them immediately with secure local values.