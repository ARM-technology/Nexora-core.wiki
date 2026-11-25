# API Reference

Base URL (default): `http://localhost:8080`.

## Authentication

Log in at `/login` then send the token with protected routes:

```http
Authorization: Bearer <JWT_TOKEN>
```

## Public routes

| Method | Path | Purpose | Body (brief) |
|---|---|---|---|
| POST | `/login` | Log in and issue JWT | `id`, `passward` |
| POST | `/register-company` | Create a company and admin account | `company_name`, `package_id`, `employee_id`, `password` |
| GET | `/packages` | Fetch packages | — |
| POST | `/add-package` | Add a package | Fields `Package` |
| GET | `/events?company_id=1` | SSE events stream for the company | — |
| POST | `/request-otp` | Request OTP | per `SupInSystemHandlerOTP` |
| POST | `/verify-otp` | Verify OTP | per `VerifyHandler` |
| POST | `/get-qr-admian/:id/:pass/getqr` | QR for admin | — |

## Protected routes

| Method | Path | Purpose |
|---|---|---|
| GET | `/info` | RAM/CPU information |
| GET | `/get-qr` | Retrieve QR to link WhatsApp |
| POST | `/set-ai-config` | Save AI settings for the company |
| POST | `/block-client` | Temporarily stop bot replies for a client |
| POST | `/employee-keys` | Add/update employee keys |
| GET | `/getall-employee-keys` | Fetch employee keys |
| POST | `/add-appointment-slots` | Add appointment slots |
| POST | `/add-bot-responses` | Add bot responses |
| POST | `/add-employee` | Add an employee |
| POST | `/get-info-company` | Company information |
| POST | `/get-client-phones` | Client phone numbers |
| POST | `/get-allclient-chat` | Client chat history |
| POST | `/send-msg` | Send an employee message |
| POST | `/get-all-employees` | All company employees |
| POST | `/get-employee-details` | Employee details |
| POST | `/update-multi-employees` | Update a group of employees |
| POST | `/get-all-bookings` | Company bookings |
| POST | `/admin/master-report` | Comprehensive admin report |
| POST | `/api/v0/botisactive` | Bot active status |

## Example protected request

```bash
curl -X GET http://localhost:8080/info \
  -H 'Authorization: Bearer eyJ...'
```

> Some old routes exist in `Response.go` but they may differ from the routes registered in `RegisterRoutes`. Consider `APIs.go` the final source for the actual routes.