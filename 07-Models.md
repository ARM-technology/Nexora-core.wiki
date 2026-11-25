# Models

Main JSON types used in the API:

## Login

```json
{"id":"admin001","passward":"change-me"}
```

## Package

```json
{"id":"gold","name":"Gold","price":99.0,"max_send_msg":1000,"max_employee":10,"max_bot_send":500,"max_ai_send":100,"max_employee_send":400}
```

## NewCompany

```json
{"company_name":"Demo Co","package_id":"gold","company_phone":"966500000000","employee_id":"admin001","employee_name":"Admin","employee_phone":"966511111111","username":"admin","password":"change-me"}
```

## EmployeeKeywordInput

```json
{"id_company":1,"emp_keyword":"1111","employee_name":"Sara","phone":"966522222222","is_active":true}
```

## AppointmentSlots

```json
{"id_company":1,"slots":[{"emp_keyword":"1111","keyword":"1","dayname":"الاثنين","solttime":"14:30","is_active":true}]}
```

## BotResponses

```json
{"id_company":1,"slots":[{"keyword":"price","response":"سعر الخدمة 100 ريال","isactive":true}]}
```

## CompanyAIConfig

Includes the company identifier, the AI's name and age, the company name and its details, and the additional instructions used to build the system prompt.