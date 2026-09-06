**[Home](Home)** › Webhooks

# Webhooks

Receive SMS as `POST` JSON on your URL — for temporary numbers (`receiving_sms`) and rent (`rent_sms`).

**On this page:** [Configure](#configure-url) · [Payload](#incoming-payload) · [Logs](#delivery-logs) · [Mock](#mock)

Related: [User](User) methods · [Mock](Mock) helpers

---

## Configure URL

```rust
use onlinesim_rs_api::Client;

#[tokio::main]
async fn main() -> onlinesim_rs_api::Result<()> {
    let user = Client::new("APIKEY")?.user();

    user.set_webhook_url(Some("https://example.com/hooks/sms")).await?;
    // user.clear_webhook_url().await?;

    let profile = user.profile().await?;
    println!("{:?}", profile.webhook_url);
    Ok(())
}
```

| | |
|:--|:--|
| **Endpoint** | `POST /api/profile.php` |
| **Body** | `{ "profile": { "webhook_url": "..." } }` |
| **Clear** | `None` or empty string |
| **Side effect** | Active receive/rent ops get the new URL too |

---

## Incoming payload

Your server receives `POST` JSON. Respond with **HTTP 200**. There is no HMAC signature.

```rust
use onlinesim_rs_api::{parse_webhook_json, WebhookType};

fn handle(body: &str) -> onlinesim_rs_api::Result<()> {
    let p = parse_webhook_json(body)?;
    // WebhookPayload::parse / from_slice / from_value also work
    assert_eq!(p.webhook_type, WebhookType::ReceivingSms);
    println!("{} → code {}", p.number, p.code);
    Ok(())
}
```

| Field | Meaning |
|:------|:--------|
| `user_id` | Profile id |
| `country_code` | Dial code of the number |
| `number` | Phone number |
| `sender` | SMS sender |
| `message` | Full SMS text |
| `time_start` | Operation start (`Y-m-d H:i:s`) |
| `time_left` | Remaining time |
| `operation_id` | Operation id (`tzid`) |
| `webhook_type` | `receiving_sms` or `rent_sms` |
| `code` | Extracted OTP / code |

Fields may be numbers or strings. Parsers also accept `{ "data": { ... } }`.

```json
{
  "user_id": 204355,
  "country_code": 7,
  "number": "+79918397701",
  "sender": "OKru",
  "message": "your code 612045",
  "time_start": "2023-04-26 12:37:55",
  "time_left": 880,
  "operation_id": 91763432,
  "webhook_type": "receiving_sms",
  "code": "612045"
}
```

---

## Delivery logs

```rust
let page = client.user().webhook_logs(1).await?;
for row in &page.data {
    println!("{} {:?} {:?}", row.id, row.status, row.error);
}
```

`GET /api/webhook-logs?page=N` → paginated rows (`id`, `type`, `webhook_url`, `params`, `status`, `error`, …).

---

## Mock

[MockOnlineSim](Mock) covers `profile` (save URL), `getProfile` (`webhook_url`), and `webhook-logs`.

---

| ← [Free](Free) | [Mock →](Mock) |
|:--|--:|
