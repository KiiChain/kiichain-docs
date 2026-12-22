---
description: >-
  KiiChain Pay API reference, Tickets: create DEX, swap, trade, off-ramp and
  subscription payment tickets and list tickets by account.
---

# Tickets

{% openapi-operation spec="kiichain-pay-swagger" path="/tickets/v1/accounts/{accountId}" method="get" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/tickets/v1/accounts/{accountId}/summary" method="get" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/tickets/v1/dex" method="post" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/tickets/v1/offramp" method="post" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/tickets/v1/subscription_payment" method="post" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/tickets/v1/swap" method="post" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/tickets/v1/trade" method="post" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/tickets/v1/{ticketId}" method="get" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/tickets/v1/{ticketId}/dex/step" method="post" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/tickets/v1/{ticketId}/pending_user_actions" method="get" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/tickets/v1/{ticketId}/signature" method="post" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/tickets/v1/{ticketId}/subscription_payment/cancel" method="post" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/tickets/v1/{ticketId}/swap/deposit" method="post" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/tickets/v1/{ticketId}/user_txs" method="get" %}
{% endopenapi-operation %}
