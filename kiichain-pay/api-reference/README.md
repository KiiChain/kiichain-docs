---
description: >-
  Every KiiChain Pay backend endpoint, plus the official
  Postman collection.
---

# API Reference

This section documents every endpoint of the KiiChain Pay backend API. Endpoints are grouped by module.

{% hint style="info" %}
Both this reference and the Postman collection are regenerated automatically on every KiiChain Pay backend release.
{% endhint %}

{% hint style="info" %}
[Generating API keys](../introduction/generating-api-keys.md) covers authentication and request signing. The [Guides](../guides/README.md) walk through full on-ramp, off-ramp, FX and DEX flows end to end.
{% endhint %}

## Deprecated endpoints

{% hint style="warning" %}
These [Market](market.md) endpoints are **deprecated**. They still work, but move your integration to the instrument endpoints:

- `GET /market/v1/products-providers`
- `GET /market/v1/products-providers/{id}`
- `GET /market/v1/products-providers/{id}/quote`
- `GET /market/v1/products-providers/{id}/limits`

See [Moving from products-providers](../guides/README.md#moving-from-products-providers) for each replacement and what changes.
{% endhint %}

## Withdrawal destinations and recipients

Withdrawal destinations are the bank accounts and crypto wallets an account is paid out to. Their endpoints live in the [Accounts](accounts.md) module. Read [Withdrawal destinations](../introduction/withdrawal-destinations.md) for the concepts and the full flow.

<table><thead><tr><th width="60">#</th><th width="380">Endpoint</th><th>Purpose</th></tr></thead><tbody>
<tr><td>1</td><td><code>GET /accounts/v1/rails/schemas</code></td><td>Lists the rails and the payload fields each one needs. <code>beneficiarySchema</code> is set on rails that accept recipients.</td></tr>
<tr><td>2</td><td><code>POST /accounts/v1/accounts/{accountId}/withdrawal_destinations</code></td><td>Registers a destination. Send <code>X-Mfa-Code</code> if the user has MFA enabled. The response body is empty.</td></tr>
<tr><td>3</td><td><code>GET /accounts/v1/accounts/{accountId}/withdrawal_destinations</code></td><td>Lists the destinations in every status. Use it to get the new destination's <code>id</code> and <code>status</code>.</td></tr>
<tr><td>4</td><td><code>POST /accounts/v1/accounts/{accountId}/withdrawal_destinations/{destinationId}:confirm</code></td><td>Confirms a <code>pending</code> destination with the code emailed to the account owner. Not needed when it's already <code>confirmed</code>.</td></tr>
<tr><td>-</td><td><code>PATCH /accounts/v1/accounts/{accountId}/withdrawal_destinations/{destinationId}</code></td><td>Renames a destination. Only <code>name</code> can change.</td></tr>
<tr><td>-</td><td><code>DELETE /accounts/v1/accounts/{accountId}/withdrawal_destinations/{destinationId}</code></td><td>Deletes a pending or confirmed destination.</td></tr>
</tbody></table>

How a new destination gets confirmed:

- **User with MFA enabled:** send the authenticator code in `X-Mfa-Code` when registering. The destination is created as `confirmed`.
- **User without MFA:** the destination is created as `pending`. Confirm it with the emailed code, which expires after 24 hours and accepts 5 attempts.
- **[Subaccount](../introduction/subaccounts.md#withdrawal-destinations) with an API key:** no MFA code is needed and the destination is created as `confirmed`.

Only `confirmed` destinations can be used, as `withdraw_destination_id` (off-ramp, FX swap) or `destination_id` (on-ramp).

### Recipients

A **recipient** is a withdrawal destination that pays a **third party** instead of the account owner. There's no separate recipients endpoint: you use the same endpoints as above.

- **Create:** register the destination with `"scope": "external"` and add the rail's `beneficiarySchema` fields to `payload`, next to the rail fields.
- **List:** list the destinations and keep the entries whose `scope` is `external`.
- **Confirm, rename and delete** work the same as for any destination.

When you pay a recipient, the off-ramp provider must support third-party payouts, and it may review the recipient before the first payout. See [Recipients](../introduction/withdrawal-destinations.md#recipients-third-party-destinations) and [Provider approval](../introduction/withdrawal-destinations.md#provider-approval).

<!-- NOTA PARA REVISIÓN: los endpoints de recipients de 1Money (/market/v1/providers/{providerId}/virtual-accounts/{customerId}/recipients) son de admin y su servicio está marcado INTERNAL, así que no salen en el swagger público ni se documentan aquí -->

## Try it in Postman

You can explore the API in the **KiiChain Pay Backend** Postman collection. It has every endpoint in this reference, ready to run, with signing already wired up.

{% hint style="success" %}
**[Open the KiiChain Pay Backend collection in Postman →](https://www.postman.com/devs-453829c1-6442516/kiichain-pay-backend-api/collection/yi3rz5t/kiichain-pay-backend?action=share&creator=56716314&active-environment=56716314-01b919a8-c9f7-4f81-86c6-f4a6d9eeb017)**
{% endhint %}

What you get:

- **Requests grouped by RPC server.** Folders follow the service boundaries — one per `<Module>QueryServer` (reads) and `<Module>MsgServer` (writes). Example: `UsersQueryServer`, `TicketsMsgServer` — so each folder maps into a module in this reference.
- **Signing handled for you.** A pre-request script computes the Ed25519 signature for every write request (`POST`/`PATCH`/`PUT`/`DELETE`) from your environment's `api_key` and `priv_key`, following the scheme described in [Sign write requests](../introduction/generating-api-keys.md#4.-sign-write-requests). No manual `x-timestamp` / `x-signature` headers needed.
- **A ready-made environment.** Fork it alongside the collection and fill in:

<table><thead><tr><th width="140">Variable</th><th>Value</th></tr></thead><tbody>
<tr><td><code>base_url</code></td><td><code>https://backend.pay.kiichain.io</code> (production), or the staging base URL.</td></tr>
<tr><td><code>api_key</code></td><td>Your <code>api_key</code> from <a href="../introduction/generating-api-keys.md">Generating API keys</a>.</td></tr>
<tr><td><code>priv_key</code></td><td>Your <code>priv_key</code> — the pre-request script uses this to sign write requests.</td></tr>
</tbody></table>

### Getting started

1. **Fork** the collection and its environment into your own Postman workspace (top-right **Fork** button on each).
2. Open the forked **environment**, select it as active, and fill in `api_key`, and `priv_key`.
3. Send a read request first (You can try `Me` at `UsersQueryServer`) to confirm your API key is valid.
4. Send a write request (Anything with `*MsgServer`). The pre-request script signs it automatically.

{% hint style="warning" %}
Treat `priv_key` like any other private key. Postman environment values are visible to anyone you share the workspace with — don't fork a copy with a production key into a shared team workspace.
{% endhint %}
