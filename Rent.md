[[<< go back](https://github.com/s00d/onlinesim-rs-api/wiki)]

# Diagram

![Diagram](https://raw.githubusercontent.com/s00d/onlinesim-php-api/master/Diagrams/GetRent.png "Workflow Diagram")

# Methods

```rust
let rent = Client::new("APIKEY")?.rent();
// rent.{method}().await?
```

# Example

```rust
use onlinesim_rs_api::Client;

#[tokio::main]
async fn main() -> onlinesim_rs_api::Result<()> {
    let client = Client::new("APIKEY")?;
    let rent = client.rent();

    let tariffs = rent.tariffs().await?;
    println!("{tariffs:?}");

    let item = rent.get().await?;
    println!("tzid={} number={:?}", item.tzid, item.number);

    let list = rent.state().await?;
    println!("{list:?}");

    rent.close(item.tzid).await?;
    Ok(())
}
```

## get [[docs ru](https://onlinesim.io/docs/api/ru#getrentnum)] [[docs en](https://onlinesim.io/docs/api/en#getrentnum)]

Rent a new number (defaults: country `1`, days `1`, extension `false`).

| Params | Default | Description |
|--------|:-------:|-------------|
| `country` | `1` | via `get_with` |
| `days` | `1` | rent days |
| `extension` | `false` | auto extension |

***

## state [[docs ru](https://onlinesim.io/docs/api/ru#getrentstate)] [[docs en](https://onlinesim.io/docs/api/en#getrentstate)]

List active rent numbers.

***

## state_one [[docs ru](https://onlinesim.io/docs/api/ru#getrentstate)] [[docs en](https://onlinesim.io/docs/api/en#getrentstate)]

Get one rent by `tzid`.

> **Warning:** Prefer `state()` and filter by `tzid` locally. Fetching all active rents in one request is cheaper and less likely to hit rate limits than polling each number separately.

| Params | Default | Description |
|:------:|:-------:|:-----------:|
| `tzid` | required | operation id |

***

## extend [[docs ru](https://onlinesim.io/docs/api/ru#extendrentstate)] [[docs en](https://onlinesim.io/docs/api/en#extendrentstate)]

Extend a rent (default `1` day). Use `extend_days` for a custom period.

| Params | Default | Description |
|:------:|:-------:|:-----------:|
| `tzid` | required | operation id |
| `days` | `1` | days count |

***

## port_reload [[docs ru](https://onlinesim.io/docs/api/ru#portreload)] [[docs en](https://onlinesim.io/docs/api/en#portreload)]

Reload selected rent port.

| Params | Default | Description |
|:------:|:-------:|:-----------:|
| `tzid` | required | operation id |

***

## tariffs [[docs ru](https://onlinesim.io/docs/api/ru#tariffsrent)] [[docs en](https://onlinesim.io/docs/api/en#tariffsrent)]

Rent tariffs (`tariffs` / `tariffs_one` / `tariffs_one_in`).

***

## close [[docs ru](https://onlinesim.io/docs/api/ru#closerentnum)] [[docs en](https://onlinesim.io/docs/api/en#closerentnum)]

Close selected rent.

| Params | Default | Description |
|:------:|:-------:|:-----------:|
| `tzid` | required | operation id |
