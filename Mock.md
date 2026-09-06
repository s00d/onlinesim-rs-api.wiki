[[<< go back](https://github.com/s00d/onlinesim-rs-api/wiki)]

# Mock

Built-in HTTP mock server for unit and integration tests. No real numbers and no paid API calls.

Enable feature `mock`:

```toml
[dev-dependencies]
onlinesim-rs-api = { version = "0.1", features = ["mock"] }
tokio = { version = "1", features = ["rt-multi-thread", "macros"] }
```

# Example

```rust
use onlinesim_rs_api::mock::{MockOnlineSim, SmsScript};
use onlinesim_rs_api::WaitCodeOptions;

#[tokio::main]
async fn main() -> onlinesim_rs_api::Result<()> {
    let mock = MockOnlineSim::start().await;
    mock.script_sms(SmsScript {
        service: "telegram".into(),
        number: "+79001234567".into(),
        code: "123456".into(),
        polls_before_code: 1,
        ..SmsScript::default()
    });

    let client = mock.client()?;
    let ordered = client.numbers().get_with_number("telegram").await?;
    let code = client
        .numbers()
        .wait_code(
            ordered.tzid,
            WaitCodeOptions {
                interval_secs: 0, // no sleep in tests
                ..WaitCodeOptions::default()
            },
        )
        .await?;
    assert_eq!(code, "123456");
    Ok(())
}
```

```bash
cargo run --example mock_sms_flow --features mock
```

# Helpers

| Method | Purpose |
|--------|---------|
| `script_sms(SmsScript)` | Queue number + SMS code delivery |
| `fail_no_number(service)` | Force `NO_NUMBER` on `getNum` |
| `fail_balance(code)` | Next `getBalance` returns an API error once |
| `set_balance(...)` | Control `getBalance` |
| `client()` | Preconfigured async `Client` pointed at the mock |
| `client_blocking()` | Preconfigured blocking client (feature `blocking`) |
| `base_url()` | Base URL for a custom `ClientBuilder` |

Crate integration tests (`tests/api_mock.rs`) use this same module — the one consumers get after crates.io publish.

Covered endpoints include balance/profile, `profile` (webhook URL save), `webhook-logs`, numbers (`getNum` / `getState` / close / revise / price / tariffs), free list, and rent get/state/close/tariffs.

See also [Webhooks](Webhooks) and [docs.rs mock module](https://docs.rs/onlinesim-rs-api/latest/onlinesim_rs_api/mock/).
