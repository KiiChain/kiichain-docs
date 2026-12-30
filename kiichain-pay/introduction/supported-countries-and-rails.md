---
description: >-
  The countries, currencies and payment rails KiiChain Pay supports for
  withdrawal destinations, and which of them accept third-party recipients.
---

# Supported countries and rails

Every [withdrawal destination](withdrawal-destinations.md) uses a **rail**: the payment network the money travels on, such as PIX in Brazil or SPEI in Mexico. This page lists the rails you can register, the country and currency each one pays out in, and whether it can pay out to [third-party recipients](withdrawal-destinations.md#recipients-third-party-destinations).

{% hint style="info" %}
The rail list is also available from the API: `GET /accounts/v1/rails/schemas` returns every rail you can register, with the fields its payload needs. Add `?country=COL` (ISO 3166 alpha-3) to see a single country. The crypto `WALLET` rail is always included.
{% endhint %}

## Bank rails

<table><thead><tr><th width="150">Country</th><th width="110">Currency</th><th width="230">Rail</th><th width="200"><code>rail_code</code></th><th>Third-party recipients</th></tr></thead><tbody>
<tr><td>🇧🇷 Brazil</td><td>BRL</td><td>PIX</td><td><code>BR_PIX</code></td><td>Own accounts only</td></tr>
<tr><td>🇨🇴 Colombia</td><td>COP</td><td>Bank transfer</td><td><code>CO_BANK</code></td><td>Supported</td></tr>
<tr><td>🇨🇴 Colombia</td><td>COP</td><td>Bre-B</td><td><code>CO_BRE_B</code></td><td>Supported</td></tr>
<tr><td>🇲🇽 Mexico</td><td>MXN</td><td>SPEI</td><td><code>MX_SPEI</code></td><td>Supported</td></tr>
<tr><td>🇺🇸 United States</td><td>USD</td><td>ACH</td><td><code>US_ACH</code></td><td>Supported</td></tr>
<tr><td>🇺🇸 United States</td><td>USD</td><td>Fedwire</td><td><code>US_FEDWIRE</code></td><td>Supported</td></tr>
<tr><td>🇺🇸 United States</td><td>USD</td><td>RTP (Real-Time Payments)</td><td><code>US_RTP</code></td><td>Supported</td></tr>
<tr><td>🌐 International</td><td>USD</td><td>SWIFT wire</td><td><code>SWIFT</code></td><td>Supported</td></tr>
<tr><td>🇬🇧 United Kingdom</td><td>GBP</td><td>Faster Payments</td><td><code>GB_FASTER_PAYMENT</code></td><td>Supported</td></tr>
<tr><td>🇪🇸 Spain</td><td>EUR</td><td>SEPA</td><td><code>ES_SEPA</code></td><td>Supported</td></tr>
<tr><td>🇦🇪 United Arab Emirates</td><td>AED</td><td>UAEFTS</td><td><code>AE_UAEFTS</code></td><td>Supported</td></tr>
<tr><td>🇭🇰 Hong Kong</td><td>HKD</td><td>FPS (Faster Payment System)</td><td><code>HK_FPS</code></td><td>Supported</td></tr>
<tr><td>🇨🇳 China</td><td>CNY</td><td>Local bank transfer</td><td><code>CN_BANK_TRANSFER</code></td><td>Supported</td></tr>
<tr><td>🇮🇳 India</td><td>INR</td><td>Local bank transfer</td><td><code>IN_BANK_TRANSFER</code></td><td>Supported</td></tr>
<tr><td>🇯🇵 Japan</td><td>JPY</td><td>Local bank transfer</td><td><code>JP_BANK_TRANSFER</code></td><td>Supported</td></tr>
<tr><td>🇵🇭 Philippines</td><td>PHP</td><td>Local bank transfer</td><td><code>PH_BANK_TRANSFER</code></td><td>Supported</td></tr>
<tr><td>🇸🇬 Singapore</td><td>SGD</td><td>Local bank transfer</td><td><code>SG_BANK_TRANSFER</code></td><td>Supported</td></tr>
</tbody></table>

All bank rails are version `1` (`"rail_version": 1`).

{% hint style="warning" %}
**SWIFT pays out in USD.** The beneficiary bank can be in any country (set by its BIC and `bank_country`), but the transfer is always sent in US dollars.
{% endhint %}

## Crypto wallet rail

<table><thead><tr><th width="200"><code>rail_code</code></th><th width="250">Networks</th><th>Third-party recipients</th></tr></thead><tbody>
<tr><td><code>WALLET</code></td><td><code>evm</code>, <code>tron</code>, <code>solana</code>, <code>bitcoin</code>, <code>cosmos</code></td><td>Supported</td></tr>
</tbody></table>

The `WALLET` rail isn't tied to a country. Pick the network in the payload's `network` field; the address is validated against that network's format.

## Third-party recipients

The **Third-party recipients** column tells you who a rail can pay out to:

- **Supported:** the rail pays out to the account owner and to third parties. To pay a third party, register the destination with `"scope": "external"` and add the beneficiary fields described in [Recipients](withdrawal-destinations.md#recipients-third-party-destinations).
- **Own accounts only:** the rail only pays out to accounts held by the account owner. Register these destinations with `"scope": "self"` (the default).

{% hint style="warning" %}
**PIX pays out to your own accounts only.** The API accepts a PIX destination registered with `"scope": "external"`, but off-ramps to it are rejected. Register PIX keys that belong to the account owner.
{% endhint %}

{% hint style="info" %}
Before the first payout to a new recipient, the payout partner may review it. The off-ramp stays in `processing` until the review finishes. See [Provider approval](withdrawal-destinations.md#provider-approval).
{% endhint %}

## Availability for your account

A rail listed here is one you can **register**. Whether you can **off-ramp** to it also depends on the products enabled for your account:

- `GET /market/v1/instruments?types=offramp&account_id={accountId}` lists the off-ramp rails. Each one names its fiat currency (`fiatAsset.code`, on whichever of `productBase` and `productQuote` is fiat) and tells you, in `availability`, whether your account is allowed to use it. Skip those with `enabled` set to `false`.
- Bank rails can't be used from some jurisdictions. A request from a blocked country is rejected when you register the destination.

<!-- CAPTURA NECESARIA: selector de país y rail en el formulario "Add destination" del dashboard, mostrando por ejemplo Colombia con "Bank transfer" y "Bre-B" -->

## Related

- [Withdrawal destinations](withdrawal-destinations.md): how to register and confirm a destination.
- [Creating an off-ramp](../guides/quick-start/creating-an-off-ramp.md): pay out to a bank destination.
