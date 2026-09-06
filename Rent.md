**[Home](Home)** › Rent

# Rent

Long-term number rental — order, list state, extend, reload port, close.

> Prefer [`state()`](#state) over [`state_one`](#state_one) when checking several rents at once.

**On this page:** [Quick start](#quick-start) · [get](#get) · [state](#state) · [state_one](#state_one) · [extend](#extend) · [port_reload](#port_reload) · [tariffs](#tariffs) · [close](#close)

```rust
let rent = Client::new("APIKEY")?.rent();
```

![Workflow](https://raw.githubusercontent.com/s00d/onlinesim-php-api/master/Diagrams/GetRent.png)

---

## Quick start

```rust
use onlinesim_rs_api::Client;

#[tokio::main]
async fn main() -> onlinesim_rs_api::Result<()> {
    let rent = Client::new("APIKEY")?.rent();

    let item = rent.get().await?;
    println!("tzid={} number={:?}", item.tzid, item.number);

    let list = rent.state().await?;
    println!("{} active rent(s)", list.len());

    rent.close(item.tzid).await?;
    Ok(())
}
```

---

## get

[docs ru](https://onlinesim.io/docs/api/ru#getrentnum) · [docs en](https://onlinesim.io/docs/api/en#getrentnum)

Rent a number. Defaults: country `1`, days `1`, extension `false`. Use `get_with` for custom params.

| Param | Default | Description |
|:------|:-------:|:------------|
| `country` | `1` | Dial code |
| `days` | `1` | Rent period |
| `extension` | `false` | Auto extension |

---

## state

[docs ru](https://onlinesim.io/docs/api/ru#getrentstate) · [docs en](https://onlinesim.io/docs/api/en#getrentstate)

List **all** active rents (batch). Prefer this over `state_one`.

---

## state_one

[docs ru](https://onlinesim.io/docs/api/ru#getrentstate) · [docs en](https://onlinesim.io/docs/api/en#getrentstate)

One rent by `tzid`.

> **Warning:** Prefer `state()` and filter by `tzid` locally.

| Param | Default | Description |
|:------|:-------:|:------------|
| `tzid` | required | Operation id |

---

## extend

[docs ru](https://onlinesim.io/docs/api/ru#extendrentstate) · [docs en](https://onlinesim.io/docs/api/en#extendrentstate)

Extend a rent (`extend` = 1 day, or `extend_days(tzid, days)`).

| Param | Default | Description |
|:------|:-------:|:------------|
| `tzid` | required | Operation id |
| `days` | `1` | Days to add |

---

## port_reload

[docs ru](https://onlinesim.io/docs/api/ru#portreload) · [docs en](https://onlinesim.io/docs/api/en#portreload)

Reload the selected rent port.

| Param | Default | Description |
|:------|:-------:|:------------|
| `tzid` | required | Operation id |

---

## tariffs

[docs ru](https://onlinesim.io/docs/api/ru#tariffsrent) · [docs en](https://onlinesim.io/docs/api/en#tariffsrent)

| Method | Scope |
|:-------|:------|
| `tariffs()` | All countries |
| `tariffs_one()` | Default country |
| `tariffs_one_in(country)` | Explicit country |

---

## close

[docs ru](https://onlinesim.io/docs/api/ru#closerentnum) · [docs en](https://onlinesim.io/docs/api/en#closerentnum)

Close a rent.

| Param | Default | Description |
|:------|:-------:|:------------|
| `tzid` | required | Operation id |

---

| ← [Numbers](Numbers) | [User →](User) |
|:--|--:|
