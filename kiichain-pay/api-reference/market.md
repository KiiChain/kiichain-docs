---
description: >-
  KiiChain Pay API reference, Market: DEX quotes, fiat assets, FX instruments
  with limits and quotes, and on-ramp products and providers.
---

# Market

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/dex/quote" method="post" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/fiat-assets" method="get" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/fiat-assets/{code}" method="get" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/instruments" method="get" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/instruments/{id}" method="get" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/instruments/{id}/quote" method="get" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/instruments/{instrumentId}/limits" method="get" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/products" method="get" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/products-providers" method="get" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/products-providers/{id}" method="get" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/products-providers/{id}/onramp" method="post" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/products-providers/{id}/quote" method="get" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/products-providers/{productProviderId}/limits" method="get" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/products/{productId}" method="get" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/providers" method="get" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/providers/{providerId}" method="get" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/providers/{providerId}/destinations/{destinationId}/additional" method="get" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/providers/{providerId}/destinations/{destinationId}/additional" method="put" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/providers/{providerId}/kyc/{accountId}" method="post" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/providers/{providerId}/kyc/{accountId}/start" method="post" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/providers/{providerId}/purpose-codes" method="get" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/trade-instruments" method="get" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/trade-instruments/{id}/quote" method="get" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/yields/deposits" method="post" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/yields/deposits/{accountId}" method="get" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/yields/deposits/{depositId}/tx" method="post" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/yields/portfolio/{accountId}" method="get" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/yields/vaults" method="get" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/yields/vaults/{vaultId}/deposit-preview" method="get" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/yields/vaults/{vaultId}/withdrawal-preview" method="get" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/yields/withdrawals" method="post" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/yields/withdrawals/{accountId}" method="get" %}
{% endopenapi-operation %}
