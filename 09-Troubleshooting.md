# Troubleshooting

## `JWT_SECRET` missing

Create a local `System.env`, set a long random value, then restart.

## PostgreSQL connection failure

Check host/port/database/user/password and the permission to create tables. Try an independent connection before running Go.

## QR not appearing

Ensure the WhatsApp backend is available, that `GetWhatsAppQRString` has received a QR channel, and that the device is not already linked.

## SSE not returning events

- Use the correct `company_id`.
- Ensure the message is addressed to the same company.
- Do not use a proxy that closes long-lived connections.

## API path returns 404

Check `RegisterRoutes`; some routes commented out in `APIs.go` are not enabled.

## Build errors

Start with:

```bash
gofmt -w .
go vet ./...
go test ./...
```

If the build fails because of `APIWhatsApp.go`, separate experimental copies or move them to separate files/packages before re-testing.