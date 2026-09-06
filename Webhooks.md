[[<< go back](https://github.com/s00d/onlinesim-rs-api/wiki)]

# Webhooks

OnlineSim can notify your HTTP endpoint when an SMS arrives for temporary reception (`receiving_sms`) or rent (`rent_sms`).

## Configure URL

```rust
use onlinesim_rs_api::Client;

#[tokio::main]
async fn main() -> onlinesim_rs_api::Result<()> {
    let client = Client::new("APIKEY")?;
    let user = client.user();

    user.set_webhook_url(Some("https://example.com/hooks/sms")).await?;
    // user.clear_webhook_url().await?;

    let profile = user.profile().await?;
    println!("{:?}", profile.webhook_url);
    Ok(())
}
```

Uses `POST /api/profile.php` with `{ "profile": { "webhook_url": "..." } }`.  
Pass `None` / empty string to disable. When the URL changes, the backend also updates active receive and rent operations.

## Incoming payload

Your server receives `POST` JSON. Respond with **HTTP 200**. There is no HMAC signature on the body.

```rust
use onlinesim_rs_api::{parse_webhook_json, WebhookPayload, WebhookType};

fn handle(body: &str) -> onlinesim_rs_api::Result<()> {
    let p = parse_webhook_json(body)?;
    // or: WebhookPayload::parse(body)? / from_slice / from_value
    assert_eq!(p.webhook_type, WebhookType::ReceivingSms);
    println!("{} → code {}", p.number, p.code);
    Ok(())
}
```

| Field | Meaning |
|-------|---------|
| `user_id` | Profile id |
| `country_code` | Dial code of the number |
| `number` | Phone number |
| `sender` | SMS sender |
| `message` | Full SMS text |
| `time_start` | Operation start (`Y-m-d H:i:s`) |
| `time_left` | Remaining time |
| `operation_id` | Operation id (`tzid`) |
| `webhook_type` | `receiving_sms` or `rent_sms` |
| `code` | Extracted OTP / code from the message |

Fields may be numbers or strings. Parsers also accept a `{ "data": { ... } }` wrap.

Example body:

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

## Delivery logs

```rust
let page = client.user().webhook_logs(1).await?;
for row in &page.data {
    println!("{} {:?} {:?}", row.id, row.status, row.error);
}
```

`GET /api/webhook-logs?page=N` → paginated rows (`id`, `type`, `webhook_url`, `params`, `status`, `error`, …).

## Mock

[`MockOnlineSim`](Mock) supports `profile` (save webhook URL), `getProfile` (`webhook_url`), and `webhook-logs`.
