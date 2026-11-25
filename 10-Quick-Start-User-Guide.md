# Quick Start User Guide

This guide explains a complete usage scenario for the current version of Nexora Core. Execute the steps in order.

## 1. Start PostgreSQL and the application

Create the database, modify `StructerAPIsJson.go` and `System.env` locally, then run:

```bash
go mod download
go run .
```

You should see the server at `http://localhost:8080` and `InitDatabase` should succeed in creating the tables.

## 2. Add a package

```bash
curl -X POST http://localhost:8080/add-package \\
  -H 'Content-Type: application/json' \\
  -d '{"id":"basic","name":"Basic","price":49.0,"max_send_msg":1000,"max_employee":5,"max_bot_send":500,"max_ai_send":100,"max_employee_send":400}'
```

Expected response: `{"status":"success","message":"تمت إضافة باقة الاشتراك بنجاح"}`.

## 3. Create a company and an admin

```bash
curl -X POST http://localhost:8080/register-company \\
  -H 'Content-Type: application/json' \\
  -d '{"company_name":"Demo Clinic","package_id":"basic","company_phone":"966500000000","employee_id":"admin001","employee_name":"Demo Admin","employee_phone":"966511111111","username":"admin","password":"local-password"}'
```

Save the token returned in `token` then log in to verify:

```bash
curl -X POST http://localhost:8080/login \\
  -H 'Content-Type: application/json' \\
  -d '{"id":"admin","passward":"local-password"}'
```

The response returns `token`, `id_company`, and `type_role`.

```bash
export TOKEN='<JWT_FROM_LOGIN>'
export COMPANY_ID=1
```

## 4. Inspect information

```bash
curl http://localhost:8080/info -H "Authorization: Bearer $TOKEN"
curl -X POST http://localhost:8080/get-info-company \\
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \\
  -d '{"id_company":1}'
```

## 5. Add an employee

`employee_id` must be at least 6 characters long. `nameteam` practically accepts values like `ادمن`, `اداري`, or `علاقة عملاء`.

```bash
curl -X POST http://localhost:8080/add-employee \\
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \\
  -d '{"id_company":1,"slots":[{"employee_id":"emp001","employee_name":"Sara","employee_phone":"966522222222","description":"Customer service","nameteam":"علاقة عملاء","password":"employee-password"}]}'
```

## 6. Bind a keyword to an employee

```bash
curl -X POST http://localhost:8080/employee-keys \\
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \\
  -d '{"employees":[{"id_company":1,"emp_keyword":"1111","employee_name":"Sara","phone":"966522222222","is_active":true}]}'
```

## 7. Add appointment times

Time is in `HH:MM` format and the day name is in Arabic.

```bash
curl -X POST http://localhost:8080/add-appointment-slots \\
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \\
  -d '{"id_company":1,"slots":[{"emp_keyword":"1111","keyword":"1","dayname":"الاثنين","solttime":"14:30","is_active":true}]}'
```

## 8. Add an automatic response

```bash
curl -X POST http://localhost:8080/add-bot-responses \\
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \\
  -d '{"id_company":1,"slots":[{"keyword":"السعر","response":"سعر الخدمة 100 ريال.","isactive":true}]}'
```

## 9. Enable or disable the bot

The bot state is kept in memory only and will revert to the initial state after a restart.

```bash
curl -X POST http://localhost:8080/api/v0/botisactive \\
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \\
  -d '{"idcompany":1,"isactive":true}'
```

## 10. Use SSE

```bash
curl -N 'http://localhost:8080/events?company_id=1'
```

```js
const stream = new EventSource('/events?company_id=1');
stream.addEventListener('message', e => console.log(e.data));
```

## 11. Read clients and chats

```bash
curl -X POST http://localhost:8080/get-client-phones \\
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \\
  -d '{"id_company":1}'

curl -X POST http://localhost:8080/get-allclient-chat \\
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \\
  -d '{"id_company":1,"client_phone":"966533333333"}'
```

## 12. Send a message from an employee

```bash
curl -X POST http://localhost:8080/send-msg \\
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \\
  -d '{"id_company":1,"id_employee":"emp001","to_phone":"966533333333","message":"مرحبًا، كيف يمكننا مساعدتك؟"}'
```

## 13. Link WhatsApp via QR

```bash
curl http://localhost:8080/get-qr -H "Authorization: Bearer $TOKEN"
```

Use the `qr_code` value to display the QR in the UI. A WhatsApp session database must be available.

## 14. Block a client for 10 minutes

```bash
curl -X POST http://localhost:8080/block-client \\
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \\
  -d '{"id_company":1,"phoneclient":"966533333333"}'
```

## Startup order

```text
PostgreSQL -> go run . -> add-package -> register-company -> login
-> add-employee -> employee-keys -> appointment-slots / bot-responses
-> get-qr -> events / send-msg / chat APIs
```

## Limitations of the older release

- The Flutter source is not available; only the attached build is provided.
- Meta webhook routes are not included in the current `RegisterRoutes`.
- OTP is stored in memory and expires after 60 seconds.
- The bot state is stored in memory.
- Some authorization checks rely on `id_company` sent in JSON; review them before real use.