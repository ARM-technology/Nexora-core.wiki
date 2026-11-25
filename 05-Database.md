# Database

## Tables

- `packages`: packages and limits for messages and employees.
- `companies`: companies, the package, WhatsApp number, and usage counters.
- `employees` and `users`: employees and login accounts.
- `employee_keywords`: keywords for employees.
- `msg_whats`: message log.
- `bot_blocks`: temporary blocks for customers.
- `bot_responses`: automated responses.
- `bookings`: bookings.
- `appointment_slots`: appointment slots.
- `company_ai_info`: AI settings per company.

## Initialization

```go
if err := InitDatabase(pool); err != nil {
    log.Fatal(err)
}
```

## Usage limits

There is a PostgreSQL trigger named `trg_limit_company_usage` that checks the message counters before updating the company and prevents exceeding the package limits.

## Dropping tables

```go
// Development only: deletes project data and dependent relations
err := DropAllTables(pool)
```

Do not call `DropAllTables` in an environment that contains real data.