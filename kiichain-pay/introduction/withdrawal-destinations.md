---
description: >-
  Withdrawal destinations are the saved, owner-confirmed bank accounts and
  crypto wallets that KiiChain Pay is allowed to pay out to. Learn what they
  are, how to register and confirm one, and how third-party recipients work.
---

# Withdrawal destinations

A **withdrawal destination** is a bank account or crypto wallet saved on a KiiChain Pay account. Whenever money leaves KiiChain Pay (an off-ramp to a bank, the crypto delivered by an on-ramp, the output of an FX swap, or a yield withdrawal), it goes to a withdrawal destination, referenced by its `id`.

Destinations are registered **once**, validated against the rules of their payment rail, and **confirmed by the account owner** before they can be used. After that, every activity only needs the destination `id`.

{% hint style="info" %}
**Why destinations exist.** Funds can only be paid out to a destination that was registered in advance and confirmed by the account owner. Even if an API key leaks, it can't send money to a new address or bank account until the owner confirms it.
{% endhint %}

## What a destination is used for

<table><thead><tr><th width="200">Activity</th><th width="200">Field</th><th>Destination it takes</th></tr></thead><tbody>
<tr><td><a href="../guides/quick-start/creating-an-off-ramp.md">Off-ramp</a></td><td><code>withdraw_destination_id</code></td><td><strong>Required.</strong> A <code>bank</code> destination that receives the fiat. Its rail must be one the off-ramp provider supports.</td></tr>
<tr><td><a href="../guides/quick-start/creating-an-on-ramp.md">On-ramp</a></td><td><code>destination_id</code></td><td><strong>Required.</strong> A <code>wallet</code> destination that receives the crypto.</td></tr>
<tr><td><a href="../guides/quick-start/creating-an-fx-swap.md">FX swap</a></td><td><code>withdraw_destination_id</code></td><td><strong>Optional.</strong> Sends the swap output to this destination instead of the wallet that executed the trade.</td></tr>
<tr><td>Yield withdrawal</td><td>destination id</td><td>A <code>wallet</code> destination on an EVM network.</td></tr>
</tbody></table>

In every case the destination must be **`confirmed`** and must belong to the account that runs the activity. Otherwise the request is rejected.

## Key concepts

<table><thead><tr><th width="180">Concept</th><th>Meaning</th></tr></thead><tbody>
<tr><td><strong>Rail</strong></td><td>The payment network the destination uses, identified by <code>rail_code</code> and <code>rail_version</code> (for example <code>MX_SPEI</code> v1, <code>US_ACH</code> v1, <code>BR_PIX</code> v1 or <code>WALLET</code> v1). Each rail defines the fields the destination needs. See <a href="supported-countries-and-rails.md">Supported countries and rails</a> for the full list.</td></tr>
<tr><td><strong>Type</strong></td><td><code>bank</code> for fiat rails, <code>wallet</code> for the crypto rail. It comes from the rail.</td></tr>
<tr><td><strong>Payload</strong></td><td>The rail-specific details: account number, CLABE, PIX key, wallet address, and so on. Its shape is described by the rail schema.</td></tr>
<tr><td><strong>Scope</strong></td><td>Who receives the money. <code>self</code> (the default) is the account owner. <code>external</code> is a third party, also called a <strong>recipient</strong>. See <a href="#recipients-third-party-destinations">Recipients</a>.</td></tr>
<tr><td><strong>Status</strong></td><td><code>pending</code> until the owner confirms it, then <code>confirmed</code>. Only <code>confirmed</code> destinations can be used.</td></tr>
<tr><td><strong>Identifier</strong></td><td>A short, human-readable value that tells destinations apart, such as the account number or wallet address. Returned on every destination.</td></tr>
<tr><td><strong>Name</strong></td><td>Your own label for the destination (3 to 64 characters). It's the only field you can change later.</td></tr>
</tbody></table>

### Default Kii Wallet destinations

When an account's [Kii Wallets](internal-wallets.md) are provisioned, KiiChain Pay automatically registers the EVM and Tron wallets as **confirmed** `wallet` destinations, named `Kii wallet on evm network` and `Kii wallet on tron network`. You can use them right away, for example as the `destination_id` of an on-ramp.

## Lifecycle

```mermaid
flowchart LR
    S[1 · Read the rail schema] --> R[2 · Register the destination]
    R --> M{Caller has MFA<br/>or acts on a subaccount?}
    M -->|Yes| C[confirmed]
    M -->|No| P[pending<br/>code emailed to the owner]
    P --> V[3 · Confirm with the code]
    V --> C
    C --> U[Use its id in activities]
```

## 1. Read the rail schema

Each rail expects a different payload. List the rails available in a country to see their fields:

```bash
curl "https://backend.pay.kiichain.io/accounts/v1/rails/schemas?country=MEX" \
  -H "Authorization: APIKey $KII_API_KEY"
```

`country` is an ISO 3166-1 **alpha-3** code (`BRA`, `COL`, `MEX`, `USA`, and so on). The `WALLET` rail is always included. Leave `country` out to list every rail.

```json
{
  "schemas": [
    {
      "railCode": "MX_SPEI",
      "railVersion": 1,
      "country": "MEX",
      "type": "bank",
      "schema": {
        "title": "SPEI transfer",
        "fields": [
          { "name": "holder_full_name", "type": "string", "optional": false },
          { "name": "holder_document", "type": "string", "optional": false },
          { "name": "identifier", "type": "string", "optional": false },
          { "name": "purpose", "type": "enum", "optional": true, "options": ["FAMILY_SUPPORT", "SALARY_PAYMENT", "…"] }
        ]
      },
      "beneficiarySchema": { "title": "Beneficiary", "fields": [ … ] }
    }
  ]
}
```

{% hint style="info" %}
Responses use **camelCase** field names (`railCode`, `beneficiarySchema`). Request bodies accept both camelCase and snake_case (`rail_code`). The examples on this page send snake_case.
{% endhint %}

Each entry in `schema.fields[]` describes one payload field:

<table><thead><tr><th width="160">Property</th><th>Meaning</th></tr></thead><tbody>
<tr><td><code>name</code></td><td>The key to use in the payload.</td></tr>
<tr><td><code>type</code></td><td>The value type, such as <code>string</code> or <code>enum</code>.</td></tr>
<tr><td><code>optional</code></td><td>Whether the field can be left out.</td></tr>
<tr><td><code>pattern</code></td><td>A regular expression the value must match, when set.</td></tr>
<tr><td><code>options</code></td><td>The accepted values of an <code>enum</code> field.</td></tr>
<tr><td><code>optionLogos</code></td><td>A logo URL per option, useful for bank or network pickers.</td></tr>
<tr><td><code>visibleWhen</code></td><td>Show and send the field only when another field has one of the listed values. Empty means the field always applies.</td></tr>
<tr><td><code>infoType</code></td><td><code>country</code> means the value is an ISO 3166-1 alpha-3 country code.</td></tr>
</tbody></table>

`beneficiarySchema` is only present on rails that can pay a third party. See [Recipients](#recipients-third-party-destinations).

{% hint style="info" %}
Build your forms from this endpoint instead of hard-coding fields. New rails and new rail versions appear here without any change on your side.
{% endhint %}

## 2. Register the destination

Send the rail, the payload and a name. This is a signed **write** request.

```bash
curl -X POST "https://backend.pay.kiichain.io/accounts/v1/accounts/$KII_ACCOUNT_ID/withdrawal_destinations" \
  -H "Authorization: APIKey $KII_API_KEY" \
  -H "x-timestamp: $KII_TIMESTAMP" \
  -H "x-signature: $KII_SIGNATURE" \
  -H "X-Mfa-Code: $KII_MFA_CODE" \
  -H "Content-Type: application/json" \
  -d '{
    "rail_code": "MX_SPEI",
    "rail_version": 1,
    "name": "Main SPEI account",
    "payload": {
      "holder_full_name": "Ana López",
      "holder_document": "LOPA900101XXX",
      "identifier": "012180001234567891"
    }
  }'
```

<table><thead><tr><th width="160">Field</th><th>Description</th></tr></thead><tbody>
<tr><td><code>rail_code</code></td><td>Required. The rail from the schema list.</td></tr>
<tr><td><code>rail_version</code></td><td>Required. The rail version from the schema list.</td></tr>
<tr><td><code>payload</code></td><td>Required. The rail fields, plus the beneficiary fields for an <code>external</code> destination.</td></tr>
<tr><td><code>name</code></td><td>Required. Your label, 3 to 64 characters.</td></tr>
<tr><td><code>scope</code></td><td>Optional. <code>self</code> (default) or <code>external</code>.</td></tr>
</tbody></table>

What happens on registration:

- **The payload is normalized, then validated** against the rail. Formatting is cleaned up first, so a value typed with separators (for example an IBAN with spaces) is accepted.
- **Duplicates are rejected.** Registering the same payload twice on the same account returns `409 Already exists`, whether the first one is pending or confirmed.
- **Bank rails are geofenced.** They can't be registered from restricted jurisdictions.
- **The response is empty** (`{}`). To get the new destination's `id`, list the destinations, optionally filtering by the name you just used.

<!-- CAPTURA NECESARIA: formulario "Agregar destino de retiro" en el dashboard de pay.kiichain.io, con un rail bancario seleccionado y sus campos llenos -->

## 3. Confirm the destination

How a new destination gets confirmed depends on who registers it:

<table><thead><tr><th width="300">Caller</th><th>Result</th></tr></thead><tbody>
<tr><td>A user with <strong>MFA enabled</strong></td><td>The request must carry the current authenticator code in the <code>X-Mfa-Code</code> header. The destination is <strong>confirmed right away</strong>.</td></tr>
<tr><td>A user <strong>without MFA</strong></td><td>The destination is created as <code>pending</code> and a confirmation code is <strong>emailed to the account owner</strong>.</td></tr>
<tr><td>A company acting on a <a href="subaccounts.md#withdrawal-destinations">subaccount</a> with an API key</td><td>No MFA code is needed and the destination is <strong>confirmed right away</strong>. No email is sent.</td></tr>
</tbody></table>

<!-- CAPTURA NECESARIA: ventana del dashboard que pide el código MFA (authenticator) al registrar un destino de retiro -->

For a `pending` destination, send the emailed code back:

```bash
curl -X POST "https://backend.pay.kiichain.io/accounts/v1/accounts/$KII_ACCOUNT_ID/withdrawal_destinations/$KII_DESTINATION_ID:confirm" \
  -H "Authorization: APIKey $KII_API_KEY" \
  -H "x-timestamp: $KII_TIMESTAMP" \
  -H "x-signature: $KII_SIGNATURE" \
  -H "Content-Type: application/json" \
  -d '{ "verify_code": "<code from the email>" }'
```

<!-- CAPTURA NECESARIA: email de confirmación de destino de retiro que recibe el dueño de la cuenta, mostrando dónde está el código -->

The confirmation code has two limits:

- It **expires after 24 hours**.
- It accepts **5 attempts**. After the fifth wrong code it's burned and the destination can no longer be confirmed.

In both cases, **delete the pending destination and register it again** to get a new code. You have to delete it first, because the same payload would be rejected as a duplicate.

<!-- CAPTURA NECESARIA: pantalla del dashboard donde el usuario ingresa el código de confirmación del destino -->

## Recipients (third-party destinations)

A **recipient** is a destination whose money goes to **someone other than the account owner**: a supplier, an employee, a family member. It's registered like any other destination, with two differences:

1. Set `"scope": "external"`.
2. Add the fields of the rail's `beneficiarySchema` to the payload, next to the rail fields.

Only rails that return a `beneficiarySchema` accept recipients. A rail without one only takes the owner's own accounts (`scope: self`).

For bank rails, the beneficiary describes who the third party is:

<table><thead><tr><th width="200">Field</th><th>Description</th></tr></thead><tbody>
<tr><td><code>beneficiary_type</code></td><td>Required. <code>individual</code> or <code>company</code>.</td></tr>
<tr><td><code>first_name</code>, <code>last_name</code></td><td>Required when <code>beneficiary_type</code> is <code>individual</code>.</td></tr>
<tr><td><code>company_name</code></td><td>Required when <code>beneficiary_type</code> is <code>company</code>.</td></tr>
<tr><td><code>relationship</code></td><td>Required. Your relationship with the recipient: <code>employee</code>, <code>contractor</code>, <code>vendor</code>, <code>subsidiary</code>, <code>merchant</code>, <code>customer</code>, <code>landlord</code>, <code>family</code> or <code>other</code>.</td></tr>
<tr><td><code>address_country</code></td><td>Required. ISO 3166-1 alpha-3 code.</td></tr>
<tr><td><code>address_line1</code>, <code>address_city</code>, <code>address_postal_code</code></td><td>Required.</td></tr>
<tr><td><code>address_line2</code>, <code>address_region</code>, <code>email</code>, <code>mobile_code</code>, <code>mobile_num</code></td><td>Optional.</td></tr>
</tbody></table>

For the `WALLET` rail, the beneficiary is just the `holder_full_name` of the wallet's owner.

Always read the exact fields from `beneficiarySchema`, since they can differ between rails. Example of a recipient on SPEI:

```json
{
  "rail_code": "MX_SPEI",
  "rail_version": 1,
  "name": "Supplier - Acme MX",
  "scope": "external",
  "payload": {
    "holder_full_name": "Acme Servicios SA de CV",
    "holder_document": "ASE010101XXX",
    "identifier": "012180009876543210",
    "beneficiary_type": "company",
    "company_name": "Acme Servicios SA de CV",
    "relationship": "vendor",
    "address_country": "MEX",
    "address_line1": "Av. Reforma 100",
    "address_city": "Ciudad de México",
    "address_postal_code": "06600"
  }
}
```

Recipients are confirmed exactly like the owner's own destinations (step 3). On top of that:

- **The payout provider must support third parties.** An off-ramp to a recipient is rejected when the selected off-ramp provider can't pay third parties.
- **The provider may review the recipient.** See [Provider approval](#provider-approval).

<!-- CAPTURA NECESARIA: formulario del dashboard para agregar un destinatario (recipient) de terceros, con la sección de datos del beneficiario. Solo si el dashboard ya lo soporta -->

## Provider approval

Some payout providers must approve a bank destination on their side before they pay out to it, in addition to the owner's confirmation. KiiChain Pay handles this for you:

1. The destination is sent to the provider automatically on the **first off-ramp** that uses it.
2. While the provider reviews it, the off-ramp waits and its `display_status` stays `processing`. KiiChain Pay checks the review status periodically.
3. Once approved, the off-ramp continues as usual. Later off-ramps to the same destination and provider don't wait again.
4. If the provider rejects the destination, the off-ramp is **refunded**.

You don't need to call anything for this step.

## Managing destinations

<table><thead><tr><th width="280">Action</th><th>Endpoint</th><th>Notes</th></tr></thead><tbody>
<tr><td>List</td><td><code>GET /accounts/v1/accounts/{accountId}/withdrawal_destinations</code></td><td>Returns destinations in every status, so filter by <code>status</code> if you only want confirmed ones. <code>name</code> filters by a case-insensitive partial match. Destinations of a rail that's no longer available are left out.</td></tr>
<tr><td>Rename</td><td><code>PATCH /accounts/v1/accounts/{accountId}/withdrawal_destinations/{destinationId}</code></td><td>Only <code>name</code> can change. To change any payload detail, register a new destination and delete the old one.</td></tr>
<tr><td>Delete</td><td><code>DELETE /accounts/v1/accounts/{accountId}/withdrawal_destinations/{destinationId}</code></td><td>Works on pending and confirmed destinations. A deleted destination can't be used by new activities.</td></tr>
</tbody></table>

Each destination in the list looks like this:

```json
{
  "id": "5b1f3c2e-8a4d-4f7e-9c21-6d0e2b7a9f10",
  "accountId": "0a12fb14-…",
  "railCode": "MX_SPEI",
  "railVersion": 1,
  "country": "MEX",
  "type": "bank",
  "scope": "self",
  "status": "confirmed",
  "name": "Main SPEI account",
  "identifier": "012180001234567891",
  "logo": "https://…/banks/bbva.svg",
  "payload": { "holder_full_name": "Ana López", "holder_document": "LOPA900101XXX", "identifier": "012180001234567891" },
  "createdAt": "2026-12-07T18:41:52Z",
  "updatedAt": "2026-12-07T18:45:10Z"
}
```

<!-- CAPTURA NECESARIA: lista de destinos de retiro en el dashboard, mostrando uno pendiente y uno confirmado -->

## Required scopes

<table><thead><tr><th width="320">Scope</th><th>Needed for</th></tr></thead><tbody>
<tr><td><code>accounts.withdrawal_destination.read</code></td><td>Listing destinations and reading rail schemas.</td></tr>
<tr><td><code>accounts.withdrawal_destination.write</code></td><td>Registering, confirming, renaming and deleting destinations.</td></tr>
</tbody></table>

On a [subaccount](subaccounts.md#access), also add `accounts.subaccounts.read` or `accounts.subaccounts.write`.

## Common errors

<table><thead><tr><th width="120">HTTP</th><th width="300">Message</th><th>Cause and fix</th></tr></thead><tbody>
<tr><td><code>404</code></td><td><code>Rail not found</code></td><td>The <code>rail_code</code> and <code>rail_version</code> pair doesn't exist or isn't available. Read the rail schemas again.</td></tr>
<tr><td><code>400</code></td><td><code>Invalid request: rail doesn't support third party destinations</code></td><td><code>scope</code> is <code>external</code> but the rail has no <code>beneficiarySchema</code>.</td></tr>
<tr><td><code>409</code></td><td><code>Resource already exists</code></td><td>The account already has a destination with the same payload.</td></tr>
<tr><td><code>400</code></td><td><code>invalid or expired verification code</code></td><td>The code is wrong or older than 24 hours.</td></tr>
<tr><td><code>429</code></td><td><code>too many verification attempts, register the destination again</code></td><td>Five wrong codes. Delete the destination and register it again.</td></tr>
<tr><td><code>400</code></td><td><code>Withdrawal destination already verified</code></td><td>The destination is already confirmed. Nothing else to do.</td></tr>
<tr><td><code>400</code></td><td><code>Withdrawal destination not owned</code></td><td>The destination belongs to another account.</td></tr>
</tbody></table>

## Related

- [API reference](../api-reference/README.md#withdrawal-destinations-and-recipients): the endpoint map. Full request and response schemas are on the [Accounts](../api-reference/accounts.md) page.
- [Creating an off-ramp](../guides/quick-start/creating-an-off-ramp.md): pays out to a `bank` destination.
- [Creating an on-ramp](../guides/quick-start/creating-an-on-ramp.md): delivers crypto to a `wallet` destination.
- [Subaccounts](subaccounts.md#withdrawal-destinations): destinations on your customers' accounts.
