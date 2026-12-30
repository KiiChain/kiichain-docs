---
description: >-
  Move fiat into crypto with KiiChain Pay. Quote a rail, open the on-ramp, have
  the user pay off-platform, and track the activity to completion.
---

# Creating an on-ramp

An **on-ramp** converts **fiat into crypto**. You quote a rail, open the on-ramp, and the user pays fiat off-platform — through a provider checkout URL or by depositing to a set of instructions (a PIX key, a CLABE, a wallet address). There is **no on-chain transaction for you to sign**: once the fiat lands, the provider settles the crypto and the activity moves to `fulfilled`.

## At a glance

<table><thead><tr><th width="200">Property</th><th>Value</th></tr></thead><tbody>
<tr><td><strong>Direction</strong></td><td>Fiat → Crypto</td></tr>
<tr><td><strong>Create endpoint</strong></td><td><code>POST /market/v1/products-providers/{id}/onramp</code> (market module)</td></tr>
<tr><td><strong>User acts</strong></td><td>Off-chain — pays fiat via a URL or deposit instructions</td></tr>
<tr><td><strong>On-chain signing</strong></td><td>None</td></tr>
<tr><td><strong>You need</strong></td><td>A KYC-verified account, an on-ramp instrument ID, a <code>destination_id</code> (wallet that receives the crypto), and a write-enabled API key</td></tr>
<tr><td><strong>Tracks via</strong></td><td><code>displayStatus</code> on the activity</td></tr>
</tbody></table>

## Prerequisites

- A KiiChain Pay account that has completed [KYC](../../introduction/kyc.md).
- An [API key](../../introduction/generating-api-keys.md); write calls must be signed (see [Sign write requests](../../introduction/generating-api-keys.md#4.-sign-write-requests)).
- Your `account_id` and a **wallet destination** that will receive the crypto — see [Discovering rails & IDs](../README.md#discovering-rails-and-ids). The examples assume `KII_API_KEY`, `KII_ACCOUNT_ID`, `KII_DESTINATION_ID`, and `KII_INSTRUMENT_ID` (the rail's ID) are set.

{% hint style="info" %}
Check the rail's `availability.allowed` before quoting. When it's `false`, its `reason` tells you what's missing, such as KYC or a country the fiat requires — see [What your account can use](../../introduction/kyc.md#what-your-account-can-use). Some providers also require their own KYC in certain countries. If so, the create call will tell you — see [Provider KYC / KYB](../../introduction/kyc.md#provider-kyc-kyb).
{% endhint %}

## Step 1 — Get a quote

Find an **on-ramp** rail (an [instrument](../README.md#on-ramp-and-off-ramp-rails-instruments) whose `type` is `"onramp"`) and quote it for the **fiat amount** the user wants to spend. For an on-ramp the `amount` is fiat in decimal units, and there is no `side` to send.

```bash
curl "https://backend.pay.kiichain.io/market/v1/instruments/$KII_INSTRUMENT_ID/quote?amount=100&account_id=$KII_ACCOUNT_ID" \
  -H "Authorization: APIKey $KII_API_KEY"
```

The response is a signed `quote` envelope. You pass it back **unchanged** in the next step.

```json
{
  "quote": {
    "quotePayload": {
      "id": "9b2c1d0e-3f4a-5b6c-7d8e-9f0a1b2c3d4e",
      "accountId": "a1b2c3d4-e5f6-7a8b-9c0d-1e2f3a4b5c6d",
      "targetId": "7f6e5d4c-3b2a-1c0d-9e8f-7a6b5c4d3e2f",
      "targetType": "onramp",
      "assetIn": { "code": "BRL", "type": "fiat", "amount": "100" },
      "assetOut": { "code": "USDC", "type": "crypto", "amount": "19500000" },
      "productFee": { "code": "BRL", "type": "fiat", "amount": "1.5" },
      "rate": {
        "base": { "code": "USDC", "type": "crypto" },
        "quote": { "code": "BRL", "type": "fiat" },
        "price": "5.0513"
      },
      "expirationDate": "2026-07-15T18:45:00Z",
      "exp": "1784138700"
    },
    "signature": "MEUCIQD…"
  }
}
```

`rate.price` is how many units of `rate.quote` one unit of `rate.base` is worth, before fees: here 5.0513 BRL per USDC. Read the rate from `rate`. The payload also has a `price` field with the same value, but it's deprecated and will be removed on 2027-01-21.

{% hint style="warning" %}
Quotes expire (`expirationDate` / `exp`). Create the on-ramp promptly, and request a fresh quote if it lapses.
{% endhint %}

{% hint style="warning" %}
If you list or quote rails with `GET /market/v1/products-providers`, those endpoints are deprecated. See [Moving from products-providers](../README.md#moving-from-products-providers).
{% endhint %}

## Step 2 — Create the on-ramp

Send the quote, your `account_id`, and the `destination_id` (the wallet that receives the crypto) to the on-ramp endpoint, with the instrument ID in the path. This is a **write** request, so it must be signed.

```bash
curl -X POST "https://backend.pay.kiichain.io/market/v1/products-providers/$KII_INSTRUMENT_ID/onramp" \
  -H "Authorization: APIKey $KII_API_KEY" \
  -H "x-timestamp: $KII_TIMESTAMP" \
  -H "x-signature: $KII_SIGNATURE" \
  -H "Content-Type: application/json" \
  -d '{
    "account_id": "'"$KII_ACCOUNT_ID"'",
    "destination_id": "'"$KII_DESTINATION_ID"'",
    "quote": { … the quote object from step 1 … }
  }'
```

The response gives you the new activity's `ticketId` and **one** of two payment payloads:

**A checkout URL** (`urlPayload`) — send the user to a hosted provider flow (e.g. a card checkout):

```json
{
  "ticketId": "c0ffee00-1234-5678-9abc-def012345678",
  "urlPayload": {
    "url": "https://buy.provider.example/session/abc123",
    "expiresAt": "1784138700"
  }
}
```

**Deposit instructions** (`depositPayload`) — show the user where to send the fiat:

```json
{
  "ticketId": "c0ffee00-1234-5678-9abc-def012345678",
  "depositPayload": {
    "depositKey": "710969000000431628",
    "depositCode": "00020126580014br.gov.bcb.pix…"
  }
}
```

`depositKey` is the rail-agnostic destination (a PIX key, a CLABE, a bank reference); `depositCode` is an optional copy-and-paste / QR value (for example, a PIX BR Code). Render whichever fields are present.

## Step 3 — The user pays

The user completes payment off-platform — on the checkout URL, or by sending fiat to the deposit instructions. **Nothing to sign on your side.** KiiChain Pay detects the incoming payment and advances the activity through provider processing.

## Step 4 — Track to completion

Poll the activity by its `ticketId` and watch `displayStatus`.

```bash
curl "https://backend.pay.kiichain.io/tickets/v1/$KII_TICKET_ID" \
  -H "Authorization: APIKey $KII_API_KEY"
```

```json
{
  "ticket": {
    "id": "c0ffee00-1234-5678-9abc-def012345678",
    "type": "onramp",
    "instrumentId": "7f6e5d4c-3b2a-1c0d-9e8f-7a6b5c4d3e2f",
    "amountUsd": "19.5",
    "displayStatus": "processing"
  }
}
```

{% hint style="warning" %}
Read the rail from `instrumentId`. The ticket still returns `productProviderId` with the same ID, but it's deprecated and will be removed on 2027-01-21.
{% endhint %}

`displayStatus` moves `pending` → `processing` → **`fulfilled`** once the provider settles the crypto to the destination wallet. Terminal values are `fulfilled`, `failed`, `canceled`, `refunded`, and `expired`. If you need to re-show the payment instructions while the activity is still open, call `GET /tickets/v1/{ticketId}/pending_user_actions` — for an on-ramp it returns the `urlPayload` again.

## Full example

An end-to-end on-ramp with deposit instructions, using the signing helper from [Generating API keys](../../introduction/generating-api-keys.md#reference-implementation) (`kiiFetch` handles the `Authorization`, `x-timestamp` and `x-signature` headers).

```typescript
import { kiiFetch } from "./kii-pay"; // the signed-fetch helper

const ACCOUNT_ID = process.env.KII_ACCOUNT_ID!;
const DESTINATION_ID = process.env.KII_DESTINATION_ID!; // wallet that receives the crypto

// 1 · Find an on-ramp rail (BRL → USDC in this example).
const { instruments } = await kiiFetch(
  "GET",
  `/market/v1/instruments?types=onramp&account_id=${ACCOUNT_ID}`,
).then((r) => r.json());

// Either leg can be the fiat one, so look at both.
const rail = instruments.find((instrument: any) => {
  const legs = [instrument.productBase, instrument.productQuote];
  return (
    instrument.enabled &&
    instrument.availability.allowed &&
    legs.some((leg) => leg.fiatAsset?.code === "BRL") &&
    legs.some((leg) => leg.chainToken?.token.symbol === "USDC")
  );
});
if (!rail) throw new Error("no matching on-ramp rail");

// 2 · Quote it for the fiat amount the user will pay (decimals).
const { quote } = await kiiFetch(
  "GET",
  `/market/v1/instruments/${rail.id}/quote?amount=100&account_id=${ACCOUNT_ID}`,
).then((r) => r.json());

// 3 · Open the on-ramp.
const created = await kiiFetch(
  "POST",
  `/market/v1/products-providers/${rail.id}/onramp`,
  { account_id: ACCOUNT_ID, destination_id: DESTINATION_ID, quote },
).then((r) => r.json());

const ticketId = created.ticketId;
if (created.depositPayload) {
  console.log("Pay to:", created.depositPayload.depositKey);
  console.log("Copy-paste / QR:", created.depositPayload.depositCode);
} else {
  console.log("Complete payment at:", created.urlPayload.url);
}

// 4 · Poll until the activity is terminal.
const TERMINAL = new Set(["fulfilled", "failed", "canceled", "refunded", "expired"]);
let status = "pending";
while (!TERMINAL.has(status)) {
  await new Promise((r) => setTimeout(r, 5000));
  const { ticket } = await kiiFetch("GET", `/tickets/v1/${ticketId}`).then((r) =>
    r.json(),
  );
  status = ticket.displayStatus;
  console.log("status:", status);
}
console.log(status === "fulfilled" ? "On-ramp complete 🎉" : `Ended as ${status}`);
```

## Related

- [Creating an off-ramp](creating-an-off-ramp.md) — the reverse: crypto → fiat.
- [Guides overview](../README.md#discovering-rails-and-ids) — discovering rails, destinations, and IDs.
- [KYC](../../introduction/kyc.md) — account levels, limits, and provider verification.
