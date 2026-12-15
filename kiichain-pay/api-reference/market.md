---
description: >-
  KiiChain Pay API reference, Market: DEX quotes, fiat assets, FX instruments
  with limits and quotes, and on-ramp products and providers.
---

# Market

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/dex/quote" method="post" %}
[OpenAPI kiichain-pay-swagger](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/a036085637097c5f09d55b9c9c9d9ccc68a78cc30cbf1868a1e78771af174d14.json?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143449Z&X-Amz-Expires=172800&X-Amz-Signature=c4ff1eb54f9ee611fa3c9fbd9967825611560287d64385336d370e8f47379552&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/fiat-assets" method="get" %}
[OpenAPI kiichain-pay-swagger](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/a036085637097c5f09d55b9c9c9d9ccc68a78cc30cbf1868a1e78771af174d14.json?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143449Z&X-Amz-Expires=172800&X-Amz-Signature=c4ff1eb54f9ee611fa3c9fbd9967825611560287d64385336d370e8f47379552&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/fiat-assets/{code}" method="get" %}
[OpenAPI kiichain-pay-swagger](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/a036085637097c5f09d55b9c9c9d9ccc68a78cc30cbf1868a1e78771af174d14.json?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143449Z&X-Amz-Expires=172800&X-Amz-Signature=c4ff1eb54f9ee611fa3c9fbd9967825611560287d64385336d370e8f47379552&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/instruments" method="get" %}
[OpenAPI kiichain-pay-swagger](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/a036085637097c5f09d55b9c9c9d9ccc68a78cc30cbf1868a1e78771af174d14.json?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143449Z&X-Amz-Expires=172800&X-Amz-Signature=c4ff1eb54f9ee611fa3c9fbd9967825611560287d64385336d370e8f47379552&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/instruments/{id}" method="get" %}
[OpenAPI kiichain-pay-swagger](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/a036085637097c5f09d55b9c9c9d9ccc68a78cc30cbf1868a1e78771af174d14.json?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143449Z&X-Amz-Expires=172800&X-Amz-Signature=c4ff1eb54f9ee611fa3c9fbd9967825611560287d64385336d370e8f47379552&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/instruments/{id}/limits" method="get" %}
[OpenAPI kiichain-pay-swagger](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/a036085637097c5f09d55b9c9c9d9ccc68a78cc30cbf1868a1e78771af174d14.json?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143449Z&X-Amz-Expires=172800&X-Amz-Signature=c4ff1eb54f9ee611fa3c9fbd9967825611560287d64385336d370e8f47379552&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/instruments/{id}/quote" method="get" %}
[OpenAPI kiichain-pay-swagger](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/a036085637097c5f09d55b9c9c9d9ccc68a78cc30cbf1868a1e78771af174d14.json?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143449Z&X-Amz-Expires=172800&X-Amz-Signature=c4ff1eb54f9ee611fa3c9fbd9967825611560287d64385336d370e8f47379552&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/products" method="get" %}
[OpenAPI kiichain-pay-swagger](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/a036085637097c5f09d55b9c9c9d9ccc68a78cc30cbf1868a1e78771af174d14.json?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143449Z&X-Amz-Expires=172800&X-Amz-Signature=c4ff1eb54f9ee611fa3c9fbd9967825611560287d64385336d370e8f47379552&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/products-providers" method="get" %}
[OpenAPI kiichain-pay-swagger](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/a036085637097c5f09d55b9c9c9d9ccc68a78cc30cbf1868a1e78771af174d14.json?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143449Z&X-Amz-Expires=172800&X-Amz-Signature=c4ff1eb54f9ee611fa3c9fbd9967825611560287d64385336d370e8f47379552&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/products-providers/{id}" method="get" %}
[OpenAPI kiichain-pay-swagger](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/a036085637097c5f09d55b9c9c9d9ccc68a78cc30cbf1868a1e78771af174d14.json?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143449Z&X-Amz-Expires=172800&X-Amz-Signature=c4ff1eb54f9ee611fa3c9fbd9967825611560287d64385336d370e8f47379552&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/products-providers/{id}/limits" method="get" %}
[OpenAPI kiichain-pay-swagger](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/a036085637097c5f09d55b9c9c9d9ccc68a78cc30cbf1868a1e78771af174d14.json?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143449Z&X-Amz-Expires=172800&X-Amz-Signature=c4ff1eb54f9ee611fa3c9fbd9967825611560287d64385336d370e8f47379552&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/products-providers/{id}/onramp" method="post" %}
[OpenAPI kiichain-pay-swagger](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/a036085637097c5f09d55b9c9c9d9ccc68a78cc30cbf1868a1e78771af174d14.json?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143449Z&X-Amz-Expires=172800&X-Amz-Signature=c4ff1eb54f9ee611fa3c9fbd9967825611560287d64385336d370e8f47379552&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/products-providers/{id}/quote" method="get" %}
[OpenAPI kiichain-pay-swagger](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/a036085637097c5f09d55b9c9c9d9ccc68a78cc30cbf1868a1e78771af174d14.json?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143449Z&X-Amz-Expires=172800&X-Amz-Signature=c4ff1eb54f9ee611fa3c9fbd9967825611560287d64385336d370e8f47379552&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/products/{productId}" method="get" %}
[OpenAPI kiichain-pay-swagger](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/a036085637097c5f09d55b9c9c9d9ccc68a78cc30cbf1868a1e78771af174d14.json?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143449Z&X-Amz-Expires=172800&X-Amz-Signature=c4ff1eb54f9ee611fa3c9fbd9967825611560287d64385336d370e8f47379552&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/providers" method="get" %}
[OpenAPI kiichain-pay-swagger](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/a036085637097c5f09d55b9c9c9d9ccc68a78cc30cbf1868a1e78771af174d14.json?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143449Z&X-Amz-Expires=172800&X-Amz-Signature=c4ff1eb54f9ee611fa3c9fbd9967825611560287d64385336d370e8f47379552&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/providers/{providerId}" method="get" %}
[OpenAPI kiichain-pay-swagger](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/a036085637097c5f09d55b9c9c9d9ccc68a78cc30cbf1868a1e78771af174d14.json?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143449Z&X-Amz-Expires=172800&X-Amz-Signature=c4ff1eb54f9ee611fa3c9fbd9967825611560287d64385336d370e8f47379552&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/providers/{providerId}/kyc/{accountId}" method="post" %}
[OpenAPI kiichain-pay-swagger](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/a036085637097c5f09d55b9c9c9d9ccc68a78cc30cbf1868a1e78771af174d14.json?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143449Z&X-Amz-Expires=172800&X-Amz-Signature=c4ff1eb54f9ee611fa3c9fbd9967825611560287d64385336d370e8f47379552&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/providers/{providerId}/kyc/{accountId}/start" method="post" %}
[OpenAPI kiichain-pay-swagger](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/a036085637097c5f09d55b9c9c9d9ccc68a78cc30cbf1868a1e78771af174d14.json?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143449Z&X-Amz-Expires=172800&X-Amz-Signature=c4ff1eb54f9ee611fa3c9fbd9967825611560287d64385336d370e8f47379552&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/trade-instruments" method="get" %}
[OpenAPI kiichain-pay-swagger](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/a036085637097c5f09d55b9c9c9d9ccc68a78cc30cbf1868a1e78771af174d14.json?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143449Z&X-Amz-Expires=172800&X-Amz-Signature=c4ff1eb54f9ee611fa3c9fbd9967825611560287d64385336d370e8f47379552&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/trade-instruments/{id}/quote" method="get" %}
[OpenAPI kiichain-pay-swagger](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/a036085637097c5f09d55b9c9c9d9ccc68a78cc30cbf1868a1e78771af174d14.json?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143449Z&X-Amz-Expires=172800&X-Amz-Signature=c4ff1eb54f9ee611fa3c9fbd9967825611560287d64385336d370e8f47379552&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/yields/deposits" method="post" %}
[OpenAPI kiichain-pay-swagger](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/a036085637097c5f09d55b9c9c9d9ccc68a78cc30cbf1868a1e78771af174d14.json?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143449Z&X-Amz-Expires=172800&X-Amz-Signature=c4ff1eb54f9ee611fa3c9fbd9967825611560287d64385336d370e8f47379552&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/yields/deposits/{accountId}" method="get" %}
[OpenAPI kiichain-pay-swagger](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/a036085637097c5f09d55b9c9c9d9ccc68a78cc30cbf1868a1e78771af174d14.json?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143449Z&X-Amz-Expires=172800&X-Amz-Signature=c4ff1eb54f9ee611fa3c9fbd9967825611560287d64385336d370e8f47379552&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/yields/deposits/{depositId}/tx" method="post" %}
[OpenAPI kiichain-pay-swagger](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/a036085637097c5f09d55b9c9c9d9ccc68a78cc30cbf1868a1e78771af174d14.json?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143449Z&X-Amz-Expires=172800&X-Amz-Signature=c4ff1eb54f9ee611fa3c9fbd9967825611560287d64385336d370e8f47379552&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/yields/portfolio/{accountId}" method="get" %}
[OpenAPI kiichain-pay-swagger](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/a036085637097c5f09d55b9c9c9d9ccc68a78cc30cbf1868a1e78771af174d14.json?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143449Z&X-Amz-Expires=172800&X-Amz-Signature=c4ff1eb54f9ee611fa3c9fbd9967825611560287d64385336d370e8f47379552&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/yields/vaults" method="get" %}
[OpenAPI kiichain-pay-swagger](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/a036085637097c5f09d55b9c9c9d9ccc68a78cc30cbf1868a1e78771af174d14.json?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143449Z&X-Amz-Expires=172800&X-Amz-Signature=c4ff1eb54f9ee611fa3c9fbd9967825611560287d64385336d370e8f47379552&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/yields/vaults/{vaultId}/deposit-preview" method="get" %}
[OpenAPI kiichain-pay-swagger](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/a036085637097c5f09d55b9c9c9d9ccc68a78cc30cbf1868a1e78771af174d14.json?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143449Z&X-Amz-Expires=172800&X-Amz-Signature=c4ff1eb54f9ee611fa3c9fbd9967825611560287d64385336d370e8f47379552&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/yields/vaults/{vaultId}/withdrawal-preview" method="get" %}
[OpenAPI kiichain-pay-swagger](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/a036085637097c5f09d55b9c9c9d9ccc68a78cc30cbf1868a1e78771af174d14.json?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143449Z&X-Amz-Expires=172800&X-Amz-Signature=c4ff1eb54f9ee611fa3c9fbd9967825611560287d64385336d370e8f47379552&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/yields/withdrawals" method="post" %}
[OpenAPI kiichain-pay-swagger](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/a036085637097c5f09d55b9c9c9d9ccc68a78cc30cbf1868a1e78771af174d14.json?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143449Z&X-Amz-Expires=172800&X-Amz-Signature=c4ff1eb54f9ee611fa3c9fbd9967825611560287d64385336d370e8f47379552&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/market/v1/yields/withdrawals/{accountId}" method="get" %}
[OpenAPI kiichain-pay-swagger](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/a036085637097c5f09d55b9c9c9d9ccc68a78cc30cbf1868a1e78771af174d14.json?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143449Z&X-Amz-Expires=172800&X-Amz-Signature=c4ff1eb54f9ee611fa3c9fbd9967825611560287d64385336d370e8f47379552&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}
