# Installation

## Requirements

- Go matching the version in `go.mod` or a compatible version.
- PostgreSQL accessible to the server.
- A WhatsApp account to test connection via QR.
- Gemini key — only if you want to try `AI_Employee`.

## Running

```bash
git clone https://github.com/ARM-technology/Nexora-core.git
cd Nexora-core
go mod download
cp System.env.example System.env  # if you created a sample file locally
# Edit System.env and PostgreSQL credentials before running
go run .
```

The server listens by default on `http://localhost:8080`.

## Create the database

Create an empty database and ensure the user has permission to create tables:

```sql
CREATE DATABASE nexora_local;
```

When the application runs, `main` calls the `InitDatabase` method to create the tables and relations automatically.

## Quick test

```bash
curl http://localhost:8080/packages
curl -X POST http://localhost:8080/login \
  -H 'Content-Type: application/json' \
  -d '{"id":"admin001","passward":"change-me"}'
```

> There is no Go compiler in the current documentation build environment; therefore I have not asserted that the project passes `go test`. See [Troubleshooting](09-Troubleshooting.md) if a build error occurs.