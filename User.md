**[Home](Home)** › User

# User

Account balance, profile, payments, and webhook settings.

**On this page:** [Quick start](#quick-start) · [balance](#balance) · [profile](#profile) · [payment_history](#payment_history) · [create_empty](#create_empty) · [webhooks](#webhooks)

```rust
let user = Client::new("APIKEY")?.user();
```

---

## Quick start

```rust
use onlinesim_rs_api::Client;

#[tokio::main]
async fn main() -> onlinesim_rs_api::Result<()> {
    let user = Client::new("APIKEY")?.user();

    let balance = user.balance().await?;
    println!(
        "balance={} zbalance={} income={:?}",
        balance.balance, balance.zbalance, balance.income
    );

    let profile = user.profile().await?;
    println!("user={} webhook={:?}", profile.username, profile.webhook_url);
    Ok(())
}
```

---

## balance

[docs ru](https://onlinesim.io/docs/api/ru#getbalance) · [docs en](https://onlinesim.io/docs/api/en#getbalance)

Returns `balance`, `zbalance`, and optional `income` / `income_usd`.

---

## profile

Full profile payload, including `webhook_url` when set.

---

## payment_history

Payment history / paylist payload.

---

## create_empty

Create an empty payment (`pay/createEmpty`, no `.php` suffix). Pass a JSON object of parameters.

---

## Webhooks

| Method | Description |
|:-------|:------------|
| `set_webhook_url(Some(url))` | Enable / change URL (`POST profile.php`) |
| `clear_webhook_url()` | Disable |
| `webhook_logs(page)` | Delivery history |

Full guide: **[Webhooks](Webhooks)**.

---

| ← [Rent](Rent) | [Free →](Free) |
|:--|--:|
