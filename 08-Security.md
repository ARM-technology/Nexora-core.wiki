# Security

## Immediate actions before any deployment

- Search for any PostgreSQL password, JWT secret, Gemini key, or Meta token present in the included copy.
- Remove secrets from the Git history, not just the latest commit.
- Move PostgreSQL credentials from constants into environment variables or a secret manager.
- Do not use `fakekms` to manage production keys.
- Restrict CORS instead of using `AllowOrigins: ["*"]`.
- Review permissions for each route and ensure `company_id` comes from claims rather than from JSON that can be forged.
- Use hashing for passwords and conduct a comprehensive review of the authentication flow.
- Add validation, rate limiting, and secure logging for OTP and WhatsApp webhooks.

## Warning about the current code

This copy contains experimental parts and the file `APIWhatsApp.go` contains more than one `main` function and multiple copies of handlers; it may need cleaning before building or deploying.

## Secure example for Authorization

```bash
curl http://localhost:8080/get-qr \
  -H 'Authorization: Bearer <token-from-login>'
```

Do not put the token in a URL or in public logs.