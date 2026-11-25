# Methods Reference

This file summarizes the methods present in the current version. Each description is brief, and the examples illustrate the call pattern only.

## Entry point and Routes

| Method | Description |
|---|---|
| `main()` | Loads the environment, initializes crypto and the database, and registers Gin routes. Starts the server on port `8080`. |
| `RegisterRoutes(r, db)` | Registers public and protected routes and static Flutter files. Enables CORS and JWT for the protected group. |
| `APIWhatsApp()` | Experimental setup for legacy WhatsApp routes. Not used in the current `main` path. |

```go
r := gin.Default()
RegisterRoutes(r, db)
```

## Authentication

| Method | Description |
|---|---|
| `GenerateToken(idCompany, idEmployee, role, nameEmployee)` | Creates a JWT valid for 24 hours with company and employee data and role. Depends on `JWT_SECRET`. |
| `ValidateToken(tokenString)` | Verifies the JWT signature and validity and returns `AppClaims`. Rejects invalid tokens. |
| `AuthMiddleware()` | Middleware that reads a Bearer token and places claims into the Gin context. Aborts the request on verification failure. |
| `GetSafeCompanyID(c)` | Safely extracts the company ID from the Gin context. Returns an error if the value is missing or has the wrong type. |
| `getSecretKey()` | Reads `JWT_SECRET` from `System.env`. The application fails if the key is missing. |

```go
token, err := GenerateToken(1, "admin001", "ادمن", "Admin")
```

## HTTP handlers

| Method | Description |
|---|---|
| `GetInfo` | Returns system information stored in `infData`. |
| `LogIn` | Validates login credentials and returns a JWT and employee data. |
| `GetQR` | Generates a QR for WhatsApp connection and returns it as text. |
| `GetQR_AdmianSystem` | Verifies admin credentials then generates a QR. |
| `AdminGetAllSystemDataHandler` | Performs company creation from an admin route after verifying admin credentials. |
| `AddPackageHandler` | Reads a `Package` and adds it to the database. |
| `RegisterCompanyHandler` | Creates a company and an admin account, then returns a JWT. |
| `GetAllPackagesHandler` | Returns all subscription packages. |
| `BlockBotHandler` | Adds a client to the temporary bot block list. |
| `AddEmployeeKeywordsHandler` | Saves employee keywords in bulk. |
| `GetAllInfoCompany` | Returns company details associated with the token. |
| `AddNewEmployeeHandler` | Adds one or more employees based on the submitted request. |
| `GetAllEmployeeKeywordsHandler` | Fetches employee keywords for the company. |
| `AddGet_ClientPhones` | Fetches client phone numbers registered for the company. |
| `AddGet_ChatHistoryHandler` | Fetches the chat history of a specific client. |
| `AddEmployeeSendMessageHandler` | Sends and saves an outgoing message from an employee. |
| `GetAllEmployeesHandler` | Returns all employees of the company. |
| `GetSingleEmployeeHandler` | Returns data for a single employee. |
| `UpdateMultiEmployeesHandler` | Updates multiple employees in a single request. |
| `GetAllBookingsHandler` | Returns the company's bookings. |
| `AddAppointmentSlotsHandler` | Adds available appointment slots. |
| `AddAutoBotResponses` | Saves bot auto-responses associated with keywords. |
| `SupInSystemHandlerOTP` | Requests sending an OTP code. |
| `VerifyHandler` | Verifies the submitted OTP code. |
| `SetAIConfigHandler` | Saves AI configuration for the company. |
| `IsBotActive` | Returns the bot activation status for the company. |

```bash
curl -X POST http://localhost:8080/employee-keys \
  -H 'Authorization: Bearer <token>' -H 'Content-Type: application/json' \
  -d '{"employees":[{"id_company":1,"emp_keyword":"1111","employee_name":"Sara","phone":"966500000000","is_active":true}]}'
```

## Database methods

| Method | Description |
|---|---|
| `InitDatabase(conn)` | Creates Nexora tables, constraints, and usage limit triggers. |
| `DropAllTables(conn)` | Drops project tables using `CASCADE`; use only for development. |
| `DeleteOldBookings(pool)` | Deletes bookings older than two hours relative to Riyadh time. |
| `AdmainQueryGetAllInfoInSystem(req)` | Retrieves a multi-detail administrative report for the system. |
| `RegisterNewCompany(...)` | Creates the company, its employees, and associated users. |
| `AddPackage(conn, p)` | Inserts a package record into the `packages` table. |
| `GetAllPackages(conn)` | Retrieves the list of base packages. |
| `SaveMessage(msg)` | Saves a WhatsApp message into `msg_whats`. |
| `GetCompanyIDByPhone(phone)` | Looks up the company ID by its phone number. |
| `BlockClientTemporarily(phone, companyID)` | Blocks the client for 10 minutes or extends the current block. |
| `AddEmployeeKeywords(employees)` | Inserts or updates employee keywords. |
| `InsertBooking(...)` | Calculates the next appointment then creates a booking. |
| `GetSlotDetailByKeyword(...)` | Searches for an active slot by keyword. |
| `IncrementSendMsgCount(idCompany, key)` | Increments the company's message usage counter. |
| `CheckUserLogin(username, password)` | Validates user credentials and returns role and identity. |
| `GetCompanyDetailsByID(id)` | Retrieves company details and its package. |
| `GetClientPhones(idCompany)` | Retrieves the company's client phone numbers. |
| `GetChatHistory(idCompany, clientPhone)` | Retrieves messages for a specific client. |
| `AddMessageByEmployee(...)` | Saves an employee message into the chat log. |
| `GetAllEmployeesByCompany(idCompany)` | Retrieves company employees. |
| `GetEmployeeByID(idCompany, empID)` | Retrieves a single employee. |
| `UpdateMultipleEmployees(req)` | Updates multiple employees in bulk. |
| `GetAllCompanyBookings(idCompany)` | Retrieves bookings associated with the company. |
| `AddMultipleEmployeesBulk(input)` | Adds multiple employees along with their users. |
| `GetAllEmployeeKeywords(companyID)` | Retrieves employee keywords. |
| `AddAppointmentSlots(idCompany, slots)` | Adds appointment slot times. |
| `AddBotResponsesAutoResponses(idCompany, slots)` | Adds automated bot responses. |
| `GetBotResponse(idCompany, keyword)` | Returns an active response for a keyword. |
| `GetBlockedClients(idCompany)` | Returns blocked client phone numbers. |
| `IsClientBlocked(idCompany, clientPhone)` | Checks whether the client is currently blocked. |
| `UnblockClient(idCompany, phone)` | Unblocks a client. |
| `GetEmployeeSlots(idCompany, empKeyword)` | Retrieves an employee's appointment slots by keyword. |
| `GetPhoneByCompanyID(companyID)` | Returns the company's WhatsApp phone number. |
| `SaveOrUpdateAIConfig(config)` | Creates or updates the company's AI configuration. |
| `GetAIConfigByCompanyID(companyID)` | Retrieves the company's AI configuration. |

```go
err := db.SaveMessage(MessageChat{IDCompany: 1, From: "966500000000", To: "966511111111", Msg: "مرحبًا"})
```

## WhatsApp, SSE, and Utilities

| Method | Description |
|---|---|
| `GetWhatsAppQRString()` | Creates a WhatsApp client and returns the first QR received from the channel. |
| `SendWhatsAppOfficial(to, message)` | Sends text via the Meta Graph API using Meta settings present in the code. |
| `HandleMetaIncomingMessages(c)` | Receives Meta webhooks and looks for an auto-reply or appointments, then responds. |
| `SSENetwork(c)` | Opens an event stream for a company via `company_id`. |
| `BroadcastToCompany(companyID, msg)` | Broadcasts a message to registered SSE channels for the company. |
| `systemView()` | Reads RAM and CPU usage and saves it into `infData`. |
| `getCPUPhysical()` | Returns the number of physical CPU cores. |
| `getCPULogicalThreads()` | Returns the number of logical CPU threads. |
| `GetNextAppointmentDate(dayName, slotTime)` | Calculates the nearest upcoming date for Arabic day name and time. |
| `ToEmojiNumbers(input)` | Converts regular digits to emoji digits. |
| `FromEmojiNumbers(input)` | Converts emoji digits back to regular digits. |
| `VerifyOTP(phone, inputCode)` | Verifies an unexpired OTP and deletes it after successful use. |

```go
next, err := GetNextAppointmentDate("الاثنين", "14:30")
```

## AI and Crypto

| Method | Description |
|---|---|
| `AI_Employee(info)` | Sends a message to Gemini with company-specific instructions and returns the text. Experimental integration. |
| `AI_Connect.AI_Handule()` | Prints a message indicating AI module initialization. Does not perform actual generation. |
| `InitCrypto(keyURI)` | Initializes a global AEAD using Tink and a fake KMS. For local testing only. |
| `EncryptText(plainText)` | Encrypts text and returns Base64. `InitCrypto` must be initialized first. |
| `DecryptText(cipherTextBase64)` | Decodes Base64 then decrypts using AEAD. |

```go
enc.InitCrypto("fake-kms://local-test")
ciphertext, _ := enc.EncryptText("demo")
plaintext, _ := enc.DecryptText(ciphertext)
```

## Experimental multi-client WhatsApp

| Method | Description |
|---|---|
| `StartClientForUser(deviceStore)` | Creates a whatsmeow client, stores it in `Manager`, then connects. |
| `MyCustomEventHandler(userID, evt)` | Handles WhatsApp messages, saves them, sends SSE, and processes auto-replies. |
| `InitAllClients(container)` | Initializes clients stored in the WhatsApp database. |
| `SendMesages(cli, idCompany, phone, msg)` | Sends a text message via a whatsmeow client. |
| `PhoneToJID(phone)` | Converts a phone number to a WhatsApp JID. |
| `BuildTextMessage(text)` | Builds a protobuf text message. |
| `HanduleBookingEmployee(idCompany)` | Returns text related to processing an employee booking. |
| `GetEmployeeNameByKeyword(keyword)` | Finds an employee name from the keyword list. |
| `GetAllBooking(idCompany, empKeyword)` | Builds the available appointment text for an employee. |
| `SendMsgFromEmployeeToClient(...)` | Sends an employee message to a client and saves it. |
| `SendOTP(senderPhone, recipientPhone)` | Generates an OTP and sends the verification code via WhatsApp. |

> `APIWhatsApp.go` contains old/experimental copies and multiple `main` functions inside the same file; do not consider it a production path before cleaning and separating the parts.