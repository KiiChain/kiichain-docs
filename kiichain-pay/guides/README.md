---
description: >-
  The four ways to move value with KiiChain Pay — on-ramp, off-ramp, FX swap
  and DEX swap — the shared quote → create → act → track loop, how they differ,
  and where to find the IDs each one needs.
---

# Guides

KiiChain Pay gives you four ways to move value, split into **two families**:

- **Account-based activities** — **on-ramp**, **off-ramp**, and **FX swap**. Each is recorded as an **activity** (internally a _ticket_), runs through a state machine, is KYC-gated, and is tracked to a terminal status. These are the custodial, reconciled flows.
- **Permissionless DEX swap** — an on-chain token swap routed through a DEX from any wallet. It creates **no activity**, needs **no KYC**, and settles entirely on-chain.

{% hint style="info" %}
New to KiiChain Pay? Start with the [Introduction](../introduction/README.md) to set up an account, complete [KYC](../introduction/kyc.md), provision your [Kii Wallet](../introduction/internal-wallets.md), [delegate it](../introduction/privy-delegated-access.md), and [create an API key](../introduction/generating-api-keys.md). This page assumes you have those in place.
{% endhint %}

## The common loop

Every account-based activity follows the same four beats. Only **step 3 (Act)** differs between them.

```mermaid
flowchart LR
    Q[1 · Quote<br/>lock a price] --> C[2 · Create<br/>open the activity]
    C --> A{3 · Act}
    A -->|on-ramp| Pay[Pay fiat off-platform<br/>URL or deposit instructions]
    A -->|off-ramp / swap| Tx[Execute the on-chain tx<br/>Kii Wallet or external wallet]
    Pay --> T[4 · Track<br/>poll display_status]
    Tx --> T
    T --> Done[fulfilled]
```

1. **Quote** — ask for a signed price for the amount you want to move. The quote is an envelope (`quote_payload` + `signature`) you pass back **verbatim** when you create the activity.
2. **Create** — open the activity. Off-ramp and swap return the on-chain **transactions** you must execute; on-ramp returns **fiat payment instructions**.
3. **Act** — this is where the flows diverge (see the table). On-ramp: pay fiat. Off-ramp/swap: execute the returned transaction.
4. **Track** — poll the activity and watch `display_status` until it reaches a terminal value: `fulfilled`, `canceled`, `failed`, `refunded`, or `expired`. (Non-terminal: `pending`, `processing`.)

**DEX swap** does not follow this loop — it has no activity to create or track. See [Creating a DEX swap](quick-start/creating-a-dex-swap.md).

## How the four compare

|                         | On-ramp                                                        | Off-ramp                              | FX swap                                                           | DEX swap                                  |
| ----------------------- | -------------------------------------------------------------- | ------------------------------------- | ----------------------------------------------------------------- | ----------------------------------------- |
| **Direction**           | Fiat → Crypto                                                  | Crypto → Fiat                         | Crypto → Crypto                                                   | Crypto → Crypto (cross-chain)             |
| **Quote**               | `GET …/instruments/{id}/quote`                                 | `GET …/instruments/{id}/quote`        | `GET …/instruments/{id}/quote`                                    | `POST /market/v1/dex/quote`               |
| **Create**              | `POST …/products-providers/{id}/onramp` <br/>_(market module)_ | `POST /tickets/v1/offramp`            | `POST /tickets/v1/swap`                                           | — _(no activity)_                         |
| **How the user acts**   | Pay fiat off-platform                                          | Execute on-chain tx                   | Execute on-chain tx                                               | Sign & broadcast the returned tx yourself |
| **On-chain signing**    | None                                                           | `execute` (delegated) or self-sign    | `execute` (delegated) or self-sign                                | Self-sign (external wallet)               |
| **Destination needed**  | `destination_id` (receives crypto)                             | `withdraw_destination_id` (bank)      | Optional `withdraw_destination_id` (defaults to executing wallet) | None                                      |
| **Tracking**            | Poll `display_status`                                          | Poll `display_status`                 | Poll `display_status`                                             | On-chain only (watch the tx hash)         |
| **KYC / activity**      | KYC-gated · creates activity                                   | KYC-gated · creates activity          | KYC-gated · creates activity                                      | No KYC · no activity                      |
| **Provider settlement** | Always                                                         | Always                                | Sometimes (auto-fulfill or OTC)                                   | On-chain DEX (routed via LiFi)            |

## Discovering rails and IDs

Each create call needs IDs — an instrument ID, your `account_id`, and sometimes a destination. Here is where they come from. All base URLs are `https://backend.pay.kiichain.io` (production).

### Your user and account IDs

`GET /users/v1/users/me` returns both in one call — `user.id` is your **`userId`** and `account.id` is your active **`accountId`**.

```bash
curl https://backend.pay.kiichain.io/users/v1/users/me \
  -H "Authorization: APIKey $KII_API_KEY"
```

An account can have more than one; `GET /accounts/v1/users/{userId}/accounts` lists them all as full `Account` objects (each with an `id`).

### On-ramp & off-ramp rails — instruments

A rail is an **instrument** of type `onramp` or `offramp`: a product (usually a crypto token, sometimes a fiat asset) and a fiat currency, through one provider, in one direction. Ask for both types, since the list only returns FX pairs by default.

```bash
curl "https://backend.pay.kiichain.io/market/v1/instruments?types=onramp&types=offramp&account_id=$KII_ACCOUNT_ID" \
  -H "Authorization: APIKey $KII_API_KEY"
```

Each entry in `instruments[]` carries:

<table><thead><tr><th width="220">Field</th><th>Meaning</th></tr></thead><tbody>
<tr><td><code>id</code></td><td>The rail's ID, for quotes, limits and creation. The off-ramp create call takes it as <code>products_provider_id</code>.</td></tr>
<tr><td><code>type</code></td><td><strong>Direction</strong> — <code>"onramp"</code> or <code>"offramp"</code>. This is how you tell them apart.</td></tr>
<tr><td><code>productBase</code>, <code>productQuote</code></td><td>The two legs. <code>type</code> is <code>"crypto"</code> or <code>"fiat"</code>. A crypto leg has <code>chainToken</code>, with the token (<code>token.symbol</code>, <code>token.decimals</code>, <code>contractAddress</code>) and chain (<code>chain.chainId</code>). A fiat leg has <code>fiatAsset</code> — <code>{ code, name, symbol }</code> (ISO 4217).</td></tr>
<tr><td><code>provider</code></td><td>The provider — <code>provider.name</code>, etc.</td></tr>
<tr><td><code>enabled</code></td><td>Whether the rail is currently available. The list also returns disabled rails, so keep only those with <code>true</code>.</td></tr>
<tr><td><code>availability</code></td><td>Whether <strong>your account</strong> can use the rail: <code>allowed</code>, and a <code>reason</code> when it can't. See <a href="../introduction/kyc.md#what-your-account-can-use">What your account can use</a>.</td></tr>
</tbody></table>

{% hint style="warning" %}
Either leg can be the fiat one. The base is the asset the rate is given per, not the asset the user pays with, so check each leg's `type` and use the rail's `type` for the direction. When both legs are fiat, the base is the product.
{% endhint %}

Min/max amounts live on a separate call: `GET /market/v1/instruments/{id}/limits?account_id={accountId}` returns `limits` with `minBaseAmount`, `maxBaseAmount`, `minQuoteAmount`, `maxQuoteAmount`. Base amounts are for `productBase` and quote amounts for `productQuote`. A limit is empty when there's no known one. Rails take no `side` on quotes or limits.

#### Moving from products-providers

The `products-providers` read endpoints are **deprecated**. They still work and return the same responses, but new integrations should use the instrument endpoints. IDs don't change: a rail's `products_provider_id` is its instrument `id`.

| Deprecated                                       | Use instead                                                 |
| ------------------------------------------------ | ----------------------------------------------------------- |
| `GET /market/v1/products-providers`              | `GET /market/v1/instruments?types=onramp&types=offramp`     |
| `GET /market/v1/products-providers/{id}`         | `GET /market/v1/instruments/{id}`                           |
| `GET /market/v1/products-providers/{id}/quote`   | `GET /market/v1/instruments/{id}/quote`                     |
| `GET /market/v1/products-providers/{id}/limits`  | `GET /market/v1/instruments/{id}/limits`                    |

Before you switch:

- **Scope:** the instrument endpoints need `market.instruments.read`. A key with only `market.products.read` or `market.products_providers.read` can't call them.
- **Response shape:** `product` and `fiatAsset` become `productBase` and `productQuote`, and the fiat and token limits become base and quote limits.
- **Creating an on-ramp:** `POST /market/v1/products-providers/{id}/onramp` is **not** deprecated. Keep using it, with the instrument `id`.

### FX swap pairs — instruments

An **instrument** of type `fx` is a swap pair (base → quote), and the list returns only these when you don't send `types`. Its `id` is the `instrument_id`.

```bash
curl "https://backend.pay.kiichain.io/market/v1/instruments?account_id=$KII_ACCOUNT_ID" \
  -H "Authorization: APIKey $KII_API_KEY"
```

Each entry in `instruments[]` has `id`, `name`, `description`, `productBase` (input) and `productQuote` (output) — each a full `Product` with its `chainToken`/`fiatAsset` — plus `provider`, `spread`, `enabled`, and `availability` (whether your account can use the pair, see [What your account can use](../introduction/kyc.md#what-your-account-can-use)). Limits come from `GET /market/v1/instruments/{id}/limits?side=buy|sell` (`minBaseAmount`, `maxBaseAmount`, `minQuoteAmount`, `maxQuoteAmount`).

### Fiat assets

`GET /market/v1/fiat-assets` lists supported fiat currencies (`fiat_assets[]` of `{ code, name, symbol }`); `GET /market/v1/fiat-assets/{code}` fetches one by its 3-letter code.

### Withdrawal destinations

Off-ramp needs a **bank** destination (`withdraw_destination_id`); on-ramp needs a **wallet** destination that receives the crypto (`destination_id`). Both come from the same list:

```bash
curl "https://backend.pay.kiichain.io/accounts/v1/accounts/$KII_ACCOUNT_ID/withdrawal_destinations" \
  -H "Authorization: APIKey $KII_API_KEY"
```

Each entry in `destinations[]` has `id`, `type` (`"bank"` or `"wallet"`), `name` (your label), `rail_code` / `rail_version`, `country`, `status` (confirmed or not), `identifier`, and a rail-specific `payload`.

To **create** one, first read the rail schema so you know which fields the `payload` needs, then register and confirm it:

1. `GET /accounts/v1/rails/schemas?country={country}` → `schemas[]` of `{ rail_code, rail_version, country, type, schema }`, where `schema.fields[]` describes each required field (`name`, `type`, `optional`, `pattern`, `options`).
2. `POST /accounts/v1/accounts/{accountId}/withdrawal_destinations` with `{ rail_code, rail_version, payload, name }`.
3. `POST /accounts/v1/accounts/{accountId}/withdrawal_destinations/{destinationId}:confirm` with the `{ verify_code }` emailed to the account owner. Skip this step when the destination is already `confirmed`: that happens when you registered it with an `X-Mfa-Code` (users with MFA enabled) or on a [subaccount](../introduction/subaccounts.md#withdrawal-destinations).

To pay a third party instead of yourself, register the destination as a **recipient** (`"scope": "external"`). [Withdrawal destinations](../introduction/withdrawal-destinations.md) covers the full flow, recipients, and provider approval.

### DEX-enabled tokens

DEX token discovery is **public** (no API key). Filter with `mode=dex` to get only DEX-enabled tokens:

```bash
curl "https://backend.pay.kiichain.io/blockchain/v1/chains/tokens/all?mode=dex"
```

`chains_tokens[]` are `ChainToken` objects: `token` (`symbol`, `decimals`, `name`, `logo`), `chain` (`chain_id`, `type`, `name`), `native`, `contract_address` (absent for native tokens), and `enabled_dex`.

## The guides

- [Creating an on-ramp](quick-start/creating-an-on-ramp.md) — fiat → crypto.
- [Creating an off-ramp](quick-start/creating-an-off-ramp.md) — crypto → fiat.
- [Creating an FX swap](quick-start/creating-an-fx-swap.md) — crypto → crypto, custodial.
- [Creating a DEX swap](quick-start/creating-a-dex-swap.md) — crypto → crypto, permissionless.
