**[Home](Home)** › Free

# Free

Public free numbers and their SMS inbox (no paid order).

**On this page:** [Quick start](#quick-start) · [countries](#countries) · [numbers](#numbers) · [messages](#messages) · [free_list](#free_list)

```rust
let free = Client::new("APIKEY")?.free();
```

![Workflow](https://raw.githubusercontent.com/s00d/onlinesim-php-api/master/Diagrams/GetFree.png)

---

## Quick start

```rust
use onlinesim_rs_api::Client;

#[tokio::main]
async fn main() -> onlinesim_rs_api::Result<()> {
    let free = Client::new("APIKEY")?.free();

    let countries = free.countries().await?;
    let country = countries[0].country;
    let numbers = free.numbers(country).await?;
    let phone: i64 = numbers[0].number.parse().unwrap_or(0);
    let messages = free.messages(phone).await?;
    println!("{messages:?}");
    Ok(())
}
```

---

## countries

[docs ru](https://onlinesim.io/docs/api/ru#getfreecountrylist) · [docs en](https://onlinesim.io/docs/api/en#getfreecountrylist)

List countries available for free numbers.

---

## numbers

[docs ru](https://onlinesim.io/docs/api/ru#getfreephonelist) · [docs en](https://onlinesim.io/docs/api/en#getfreephonelist)

Free numbers for a country.

| Param | Default | Description |
|:------|:-------:|:------------|
| `country` | required | Country dial code |

---

## messages

[docs ru](https://onlinesim.io/docs/api/ru#getfreemessagelist) · [docs en](https://onlinesim.io/docs/api/en#getfreemessagelist)

Messages for a free phone. Page defaults to `1`; use `messages_page` for pagination.

| Param | Default | Description |
|:------|:-------:|:------------|
| `phone` | required | Phone number |
| `page` | `1` | Page (`messages_page`) |

---

## free_list

Combined response: countries, numbers, and messages in one call.

---

| ← [User](User) | [Webhooks →](Webhooks) |
|:--|--:|
