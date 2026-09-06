[[<< go back](https://github.com/s00d/onlinesim-rs-api/wiki)]

# Methods

```rust
let user = Client::new("APIKEY")?.user();
// user.{method}().await?
```

# Example

```rust
use onlinesim_rs_api::Client;

#[tokio::main]
async fn main() -> onlinesim_rs_api::Result<()> {
    let client = Client::new("APIKEY")?;
    let balance = client.user().balance().await?;
    println!(
        "balance={} zbalance={} income={:?}",
        balance.balance, balance.zbalance, balance.income
    );

    let profile = client.user().profile().await?;
    println!("{profile:?}");
    Ok(())
}
```

## balance [[docs ru](https://onlinesim.io/docs/api/ru#getbalance)] [[docs en](https://onlinesim.io/docs/api/en#getbalance)]

Get user balance (`balance`, `zbalance`, optional `income` / `income_usd`).

***

## profile

Get user profile.

***

## payment_history

Get payment history / paylist payload.

***

## create_empty

Create an empty payment (`pay/createEmpty`, no `.php` suffix). Accepts a JSON object of parameters.

***

## set_webhook_url / clear_webhook_url

Save or clear the profile webhook URL (`POST profile.php`). See [Webhooks](Webhooks).

***

## webhook_logs

Paginated delivery history (`GET webhook-logs`). See [Webhooks](Webhooks).
