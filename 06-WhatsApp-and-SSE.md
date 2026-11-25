# WhatsApp and SSE

## QR connection

The protected path `GET /get-qr` calls `GetWhatsAppQRString` and returns:

```json
{"qr_code":"..."}
```

The client should display the text as a QR code and then complete the device pairing process.

## Incoming messages

The experimental handler extracts the text and the sender's number, saves the message, then attempts:

1. An automated reply from `bot_responses`.
2. Employee appointments from `appointment_slots`.
3. A default reply if no match is found.

## SSE

Connect to the following path:

```javascript
const events = new EventSource('/events?company_id=1');
events.addEventListener('message', (event) => console.log(event.data));
```

The `StreamManager` maintains separate channels for each company and supports multiple connections.

## Meta Webhook

`HandleMetaIncomingMessages` exists to receive the official Webhook, but the Access Token and Phone Number ID in the current source copy should be considered exposed and rotated immediately.