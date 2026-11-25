# Configuration

## File `System.env`

The application reads the following variables:

```dotenv
JWT_SECRET=replace-with-a-long-random-secret
GEMINI_API_KEY=replace-with-your-gemini-key
NAMEADMIAN=local-admin
PASSADMIAN=change-this-password
MY_KMS_KEY_URI=fake-kms://local-testing-key
```

- The names `NAMEADMIAN` and `PASSADMIAN` are written in this exact form in the code; do not change them without modifying the source.
- `MY_KMS_KEY_URI` is used with `fakekms` for local testing, not for production key management.
- Do not commit your real `System.env` to GitHub.

## PostgreSQL

The current connection settings are defined as constants inside `StructerAPIsJson.go` via `GetConnStr`, and are not all sourced from the environment. Modify them locally or move them to environment variables before deployment.

```go
// Example for local use only; do not put a real password in Git
conn := "postgres://user:password@localhost:5432/nexora_local"
```

## CORS

`RegisterRoutes` currently allows all Origins (`*`) for development purposes. In production, restrict it to the actual frontend origin only.