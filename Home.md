# onlinesim-rs-api

Typed Rust client for the [OnlineSim](https://onlinesim.io) SMS API — async and blocking clients, serde models, and a built-in mock for tests.

| | |
|:--|:--|
| **Crate** | [`onlinesim-rs-api`](https://crates.io/crates/onlinesim-rs-api) |
| **API docs** | [docs.rs](https://docs.rs/onlinesim-rs-api) |
| **License** | Apache-2.0 |

---

## Get an API key

1. [Create an account](https://onlinesim.io/auth/register)
2. Open [Profile](https://onlinesim.io/v2/pages/profile) → copy your apikey

---

## Installation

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
|:--------|:-------:|:------------|
| `async` | yes | Async `Client` (`reqwest` + `tokio`) |
| `blocking` | no | Sync `blocking::Client` |
| `mock` | no | Built-in HTTP mock for tests |

---

## Quick start

```rust
use onlinesim_rs_api::Client;

#[tokio::main]
async fn main() -> onlinesim_rs_api::Result<()> {
    let client = Client::new("your-apikey")?;
    let balance = client.user().balance().await?;
    println!("balance = {}", balance.balance);
    Ok(())
}
```

### Builder options

| Name | Description |
|:-----|:------------|
| `apikey` | API key from onlinesim.io |
| `lang` | Locale (`en` / `ru`), optional |
| `dev_id` | Developer id, optional |
| `oauth` | OAuth bearer token, optional |
| `base_url` | Override API base URL (also used with [Mock](Mock)) |

```rust
let client = Client::builder()
    .apikey("your-apikey")
    .lang("en")
    .dev_id(123)
    .build()?;
```

---

## Modules

| Module | Access | What it covers |
|:-------|:-------|:---------------|
| [Numbers](Numbers) | `client.numbers()` | Temporary SMS numbers, `wait_code`, tariffs |
| [Rent](Rent) | `client.rent()` | Long-term number rent |
| [User](User) | `client.user()` | Balance, profile, payments, webhook settings |
| [Free](Free) | `client.free()` | Public free numbers & messages |
| [Webhooks](Webhooks) | inbound + `user()` | Push SMS JSON to your URL |
| [Mock](Mock) | feature `mock` | Local server for CI / unit tests |

Default country dial code is **`1`** (`DEFAULT_COUNTRY`).

---

## Official OnlineSim docs

* [OpenAPI · English](https://onlinesim.io/openapi_docs/Onlinesim-API-UN/info)
* [OpenAPI · Russian](https://onlinesim.io/openapi_docs/ru/Onlinesim-API-UN/info)
