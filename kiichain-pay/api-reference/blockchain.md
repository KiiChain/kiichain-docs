---
description: >-
  KiiChain Pay API reference, Blockchain: list supported chains and tokens, look
  up tokens by symbol or chain, and get internal wallets.
---

# Blockchain

{% openapi-operation spec="kiichain-pay-swagger" path="/blockchain/v1/accounts/{accountId}/transactions/execute" method="post" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/blockchain/v1/accounts/{accountId}/wallets/internal" method="get" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/blockchain/v1/accounts/{accountId}/wallets/internal/send" method="post" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/blockchain/v1/accounts/{accountId}/wallets/internal/sign-typed-data" method="post" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/blockchain/v1/chains" method="get" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/blockchain/v1/chains/tokens" method="get" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/blockchain/v1/chains/tokens/all" method="get" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/blockchain/v1/chains/{chainId}" method="get" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/blockchain/v1/chains/{chainId}/tokens/{tokenSymbol}" method="get" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/blockchain/v1/tokens" method="get" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/blockchain/v1/tokens/{symbol}" method="get" %}
{% endopenapi-operation %}
