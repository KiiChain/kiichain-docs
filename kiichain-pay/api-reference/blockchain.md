---
description: >-
  KiiChain Pay API reference, Blockchain: list supported chains and tokens, look
  up tokens by symbol or chain, and get internal wallets.
---

# Blockchain

{% openapi-operation spec="kiichain-pay-swagger" path="/blockchain/v1/accounts/{accountId}/transactions/execute" method="post" %}
[OpenAPI kiichain-pay-swagger](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/a036085637097c5f09d55b9c9c9d9ccc68a78cc30cbf1868a1e78771af174d14.json?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143449Z&X-Amz-Expires=172800&X-Amz-Signature=c4ff1eb54f9ee611fa3c9fbd9967825611560287d64385336d370e8f47379552&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/blockchain/v1/accounts/{accountId}/wallets/internal" method="get" %}
[OpenAPI kiichain-pay-swagger](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/a036085637097c5f09d55b9c9c9d9ccc68a78cc30cbf1868a1e78771af174d14.json?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143449Z&X-Amz-Expires=172800&X-Amz-Signature=c4ff1eb54f9ee611fa3c9fbd9967825611560287d64385336d370e8f47379552&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/blockchain/v1/accounts/{accountId}/wallets/internal/send" method="post" %}
[OpenAPI kiichain-pay-swagger](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/a036085637097c5f09d55b9c9c9d9ccc68a78cc30cbf1868a1e78771af174d14.json?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143449Z&X-Amz-Expires=172800&X-Amz-Signature=c4ff1eb54f9ee611fa3c9fbd9967825611560287d64385336d370e8f47379552&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/blockchain/v1/chains" method="get" %}
[OpenAPI kiichain-pay-swagger](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/a036085637097c5f09d55b9c9c9d9ccc68a78cc30cbf1868a1e78771af174d14.json?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143449Z&X-Amz-Expires=172800&X-Amz-Signature=c4ff1eb54f9ee611fa3c9fbd9967825611560287d64385336d370e8f47379552&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/blockchain/v1/chains/tokens" method="get" %}
[OpenAPI kiichain-pay-swagger](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/a036085637097c5f09d55b9c9c9d9ccc68a78cc30cbf1868a1e78771af174d14.json?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143449Z&X-Amz-Expires=172800&X-Amz-Signature=c4ff1eb54f9ee611fa3c9fbd9967825611560287d64385336d370e8f47379552&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/blockchain/v1/chains/tokens/all" method="get" %}
[OpenAPI kiichain-pay-swagger](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/a036085637097c5f09d55b9c9c9d9ccc68a78cc30cbf1868a1e78771af174d14.json?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143449Z&X-Amz-Expires=172800&X-Amz-Signature=c4ff1eb54f9ee611fa3c9fbd9967825611560287d64385336d370e8f47379552&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/blockchain/v1/chains/{chainId}" method="get" %}
[OpenAPI kiichain-pay-swagger](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/a036085637097c5f09d55b9c9c9d9ccc68a78cc30cbf1868a1e78771af174d14.json?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143449Z&X-Amz-Expires=172800&X-Amz-Signature=c4ff1eb54f9ee611fa3c9fbd9967825611560287d64385336d370e8f47379552&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/blockchain/v1/chains/{chainId}/tokens/{tokenSymbol}" method="get" %}
[OpenAPI kiichain-pay-swagger](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/a036085637097c5f09d55b9c9c9d9ccc68a78cc30cbf1868a1e78771af174d14.json?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143449Z&X-Amz-Expires=172800&X-Amz-Signature=c4ff1eb54f9ee611fa3c9fbd9967825611560287d64385336d370e8f47379552&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/blockchain/v1/tokens" method="get" %}
[OpenAPI kiichain-pay-swagger](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/a036085637097c5f09d55b9c9c9d9ccc68a78cc30cbf1868a1e78771af174d14.json?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143449Z&X-Amz-Expires=172800&X-Amz-Signature=c4ff1eb54f9ee611fa3c9fbd9967825611560287d64385336d370e8f47379552&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/blockchain/v1/tokens/{symbol}" method="get" %}
[OpenAPI kiichain-pay-swagger](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/a036085637097c5f09d55b9c9c9d9ccc68a78cc30cbf1868a1e78771af174d14.json?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143449Z&X-Amz-Expires=172800&X-Amz-Signature=c4ff1eb54f9ee611fa3c9fbd9967825611560287d64385336d370e8f47379552&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}
