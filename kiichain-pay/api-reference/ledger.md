---
description: >-
  KiiChain Pay API reference, Ledger: available balances, ledger entries with
  filters, and user trade history, grouped or detailed.
---

# Ledger

{% openapi-operation spec="kiichain-pay-swagger" path="/ledger/v1/balances/{accountId}" method="get" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/ledger/v1/trades/{accountId}" method="get" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/ledger/v1/trades/{accountId}/grouped" method="get" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/ledger/v1/{accountId}" method="get" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/ledger/v1/{accountId}/entries" method="get" %}
{% endopenapi-operation %}
