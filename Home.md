# Onlinesim Rust API

Rust client for automatic reception of SMS messages via [onlinesim.io](https://onlinesim.io).

## Where apikey?

Create an account [HERE](https://onlinesim.io/auth/register) and open your [profile](https://onlinesim.io/v2/pages/profile) to get an API key.

## Installation

Add to `Cargo.toml`:

```toml
[dependencies]
onlinesim-rs-api = "0.1"
```

Optional features:

```toml
[dependencies]
onlinesim-rs-api = { version = "0.1", features = ["async", "blocking", "mock"] }
```

| Feature | Default | Description |
|---------|---------|-------------|
| `async` | yes | Async `Client` |
| `blocking` | no | Sync `blocking::Client` |
| `mock` | no | Built-in HTTP mock for tests |

## Basic usage

```rust
use onlinesim_rs_api::Client;

#[tokio::main]
async fn main() -> onlinesim_rs_api::Result<()> {
    let client = Client::new("your-apikey")?;
    // client.{module}().{method}().await?
    let balance = client.user().balance().await?;
    println!("{}", balance.balance);
    Ok(())
}
```

### Client params

| Name | Description |
|------|-------------|
| `apikey` | your API key from onlinesim.io |
| `lang` | locale (`en` / `ru`), optional |
| `dev_id` | developer id, optional |
| `oauth` | OAuth bearer token, optional |
| `base_url` | API base URL override, optional |

```rust
let client = Client::builder()
    .apikey("your-apikey")
    .lang("en")
    .dev_id(123)
    .build()?;
```

## API

- [Numbers](Numbers)
- [Rent](Rent)
- [User](User)
- [Webhooks](Webhooks)
- [Free](Free)
- [Mock](Mock)
