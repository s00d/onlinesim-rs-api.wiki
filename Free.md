[[<< go back](https://github.com/s00d/onlinesim-rs-api/wiki)]

# Diagram

![Diagram](https://raw.githubusercontent.com/s00d/onlinesim-php-api/master/Diagrams/GetFree.png "Workflow Diagram")

# Methods

```rust
let free = Client::new("APIKEY")?.free();
// free.{method}().await?
```

# Example

```rust
use onlinesim_rs_api::Client;

#[tokio::main]
async fn main() -> onlinesim_rs_api::Result<()> {
    let client = Client::new("APIKEY")?;
    let free = client.free();

    let countries = free.countries().await?;
    let country = countries[0].country;
    let numbers = free.numbers(country).await?;
    let phone: i64 = numbers[0].number.parse().unwrap_or(0);
    let messages = free.messages(phone).await?;
    println!("{messages:?}");
    Ok(())
}
```

## countries [[docs ru](https://onlinesim.io/docs/api/ru#getfreecountrylist)] [[docs en](https://onlinesim.io/docs/api/en#getfreecountrylist)]

Get free country list.

***

## numbers [[docs ru](https://onlinesim.io/docs/api/ru#getfreephonelist)] [[docs en](https://onlinesim.io/docs/api/en#getfreephonelist)]

Get free numbers for a country.

| Params | Default | Description |
|:------:|:-------:|:-----------:|
| `country` | required | country code |

***

## messages [[docs ru](https://onlinesim.io/docs/api/ru#getfreemessagelist)] [[docs en](https://onlinesim.io/docs/api/en#getfreemessagelist)]

Get messages for a free phone (page defaults to `1`). Use `messages_page` for pagination.

| Params | Default | Description |
|:------:|:-------:|:-----------:|
| `phone` | required | phone number |
| `page` | `1` | page number (`messages_page`) |

***

## free_list

Combined free list response (countries, numbers, messages).
