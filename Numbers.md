[[<< go back](https://github.com/s00d/onlinesim-rs-api/wiki)]

# Diagram

![Diagram](https://raw.githubusercontent.com/s00d/onlinesim-php-api/master/Diagrams/GetNumber.png "Workflow Diagram")

# Methods

```rust
let numbers = Client::new("APIKEY")?.numbers();
// numbers.{method}().await?
```

# Example

```rust
use onlinesim_rs_api::{Client, WaitCodeOptions};

#[tokio::main]
async fn main() -> onlinesim_rs_api::Result<()> {
    let client = Client::new("APIKEY")?;
    let numbers = client.numbers();

    let tariffs = numbers.tariffs().await?;
    println!("{tariffs:?}");

    let tzid = numbers.get("telegram").await?;
    println!("tzid={tzid}");

    let state = numbers.state_one(tzid).await?;
    println!("{state:?}");

    // wait for SMS code (interval in seconds)
    let code = numbers
        .wait_code(
            tzid,
            WaitCodeOptions {
                interval_secs: 5,
                max_attempts: 24,
                ..WaitCodeOptions::default()
            },
        )
        .await?;
    println!("code={code}");

    // or manually:
    // numbers.next(tzid).await?;
    // numbers.close(tzid).await?;
    Ok(())
}
```

## get [[docs ru](https://onlinesim.io/docs/api/ru#getnum)] [[docs en](https://onlinesim.io/docs/api/en#getnum)]

Get a new number for a service. Returns `tzid`.

| Params | Default | Description |
|:------:|:-------:|:-----------:|
| `service` | required | service slug |
| `country` | `1` | country dial code (`get_with`) |
| `reject` | `[]` | exclusion list (`get_with`) |
| `extension` | `false` | extension flag (`get_with`) |

```rust
numbers.get("telegram").await?;
numbers.get_with(GetNumberParams::new("telegram").country(1)).await?;
```

***

## get_with_number

Same as `get`, but also returns the phone number.

```rust
let ordered = numbers.get_with_number("telegram").await?;
// ordered.tzid, ordered.number, ordered.country, …
```

***

## price [[docs ru](https://onlinesim.io/docs/api/ru#getprice)] [[docs en](https://onlinesim.io/docs/api/en#getprice)]

Get service price.

| Params | Default | Description |
|:------:|:-------:|:-----------:|
| `service` | required | service slug |
| `country` | `1` | via `price_in` |

***

## state [[docs ru](https://onlinesim.io/docs/api/ru#getstate)] [[docs en](https://onlinesim.io/docs/api/en#getstate)]

List active operations.

| Params | Default | Description |
|:------:|:-------:|:-----------:|
| `message_to_code` | `1` | `1` — code, `0` — full message |
| `orderby` | `ASC` | `ASC` or `DESC` |
| `msg_list` | `true` | show all messages |
| `clean` | `true` | clean flag |
| `repeat` | `false` | repeat mode |

***

## state_one [[docs ru](https://onlinesim.io/docs/api/ru#getstate)] [[docs en](https://onlinesim.io/docs/api/en#getstate)]

State for one `tzid` (defaults: `message_to_code=1`, `msg_list=true`, `clean=true`).

Use `state_one_with` for explicit flags.

> **Warning:** Prefer `state()` and filter by `tzid` locally. Fetching all active numbers in one request is cheaper and less likely to hit rate limits than polling each number separately.

***

## next [[docs ru](https://onlinesim.io/docs/api/ru#setoperationrevise)] [[docs en](https://onlinesim.io/docs/api/en#setoperationrevise)]

Select next message.

| Params | Default | Description |
|:------:|:-------:|:-----------:|
| `tzid` | required | operation id |

***

## close [[docs ru](https://onlinesim.io/docs/api/ru#setoperationok)] [[docs en](https://onlinesim.io/docs/api/en#setoperationok)]

Close selected operation.

| Params | Default | Description |
|:------:|:-------:|:-----------:|
| `tzid` | required | operation id |

***

## ban

Close and ban the number (`ban=1`).

***

## wait_code

Wait until an SMS code arrives for `tzid`.

Concurrent `wait_code` calls on the **same client** share one background poller that calls `state()` (all active numbers) once per tick and fans results out by `tzid`. The poller starts with the first waiter and stops when none remain.

| Field | Default | Description |
|:-----:|:-------:|:-----------:|
| `interval_secs` | `3` | poll interval in **seconds** (shared poller uses the **minimum** among waiters) |
| `max_attempts` | `10` | attempt limit **per waiter** |
| `not_end` | `false` | call `next` instead of `close` |
| `full_message` | `false` | request full message text (if any waiter sets this, the batch poll uses it) |

***

## tariffs [[docs ru](https://onlinesim.io/docs/api/ru#getnumbersstats)] [[docs en](https://onlinesim.io/docs/api/en#getnumbersstats)]

List tariffs for all countries (`tariffs`) or one country (`tariffs_one` / `tariffs_one_in`).
