**[Home](Home)** › Mock

# Mock

Local HTTP mock that speaks the OnlineSim JSON protocol — no real numbers, no paid calls. Same module consumers get from crates.io (`features = ["mock"]`).

**On this page:** [Install](#install) · [Example](#example) · [Persist](#persist-state) · [Helpers](#helpers) · [Coverage](#coverage)

---

## Install

```toml
[dev-dependencies]
onlinesim-rs-api = { version = "0.1", features = ["mock"] }
tokio = { version = "1", features = ["rt-multi-thread", "macros"] }
```

```bash
cargo run --example mock_sms_flow --features mock
cargo test --features "mock,blocking"
```

---

## Example

Ephemeral (tests) — state dies with the process:

```rust
use onlinesim_rs_api::mock::{MockOnlineSim, SmsScript};
use onlinesim_rs_api::WaitCodeOptions;

#[tokio::main]
async fn main() -> onlinesim_rs_api::Result<()> {
    let mock = MockOnlineSim::start().await;
    mock.script_sms(SmsScript {
        service: "telegram".into(),
        number: "+19001234567".into(),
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

Crate tests in `tests/api_mock.rs` use this same API.

---

## Persist state

Opt-in JSON file for CLI / multi-run workflows. Keeps `balance` / `zbalance` / `income`, `next_tzid`, `ops` (including `polls`), and `webhook_url`.

**Not** persisted: `script_sms` / `fail_no_number` / `fail_balance` (per-run test setup).

```rust
use onlinesim_rs_api::mock::MockOnlineSim;
use std::path::PathBuf;

#[tokio::main]
async fn main() -> onlinesim_rs_api::Result<()> {
    let mock = MockOnlineSim::builder()
        .state_path(PathBuf::from("/tmp/onlinesim-mock.json"))
        // .state_path_from_env()  // reads ONLINESIM_MOCK_STATE
        .start()
        .await?;

    let _client = mock.client()?;
    // Drop flushes; mutations also save under File::lock.
    Ok(())
}
```

| | |
|:--|:--|
| Env | `ONLINESIM_MOCK_STATE` |
| Reset | `MockOnlineSim::reset_state(path)` or delete the file |
| Locking | `std::fs::File::lock` on load/save (safe for two parallel `cargo run`; Rust **1.89+**) |

---

## Helpers

| Method | Purpose |
|:-------|:--------|
| `builder()` / `state_path` / `state_path_from_env` | Opt-in persisted state |
| `reset_state(path)` | Delete state file |
| `script_sms(SmsScript)` | Queue number + SMS code delivery |
| `fail_no_number(service)` | Force `NO_NUMBER` on `getNum` |
| `fail_balance(code)` | Next `getBalance` returns an API error once |
| `set_balance(...)` | Control `getBalance` (persisted when path set) |
| `client()` | Async `Client` pointed at the mock |
| `client_blocking()` | Blocking client (feature `blocking`) |
| `base_url()` | Base URL for a custom `ClientBuilder` |

---

## Coverage

| Area | Endpoints |
|:-----|:----------|
| User | `getBalance`, `getProfile`, `profile`, `webhook-logs`, payments |
| Numbers | `getNum`, `getState`, close / revise, price, tariffs |
| Free | country / phone / message lists |
| Rent | get / state / close / tariffs |

See also [Webhooks](Webhooks) and [docs.rs · mock](https://docs.rs/onlinesim-rs-api/latest/onlinesim_rs_api/mock/).

---

| ← [Webhooks](Webhooks) | [Home →](Home) |
|:--|--:|
