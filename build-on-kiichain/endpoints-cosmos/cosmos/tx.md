---
description: >-
  KiiChain Tx REST endpoints: encode and decode transactions (protobuf and
  amino) and search transactions by events on the Cosmos SDK LCD API.
---

# Tx

{% openapi-operation spec="testnet-https" path="/cosmos/tx/v1beta1/decode" method="post" %}
[OpenAPI testnet-https](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/688539b306842c007b0c1501d9c5bc531151db3c0530fbf7bdbbb7c602746900.txt?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143447Z&X-Amz-Expires=172800&X-Amz-Signature=dfbf06a97210e1008cc6739c58f12e4ccc47e3c455d6c8601b7ee1f0d38e4999&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

{% openapi-operation spec="testnet-https" path="/cosmos/tx/v1beta1/encode" method="post" %}
[OpenAPI testnet-https](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/688539b306842c007b0c1501d9c5bc531151db3c0530fbf7bdbbb7c602746900.txt?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143447Z&X-Amz-Expires=172800&X-Amz-Signature=dfbf06a97210e1008cc6739c58f12e4ccc47e3c455d6c8601b7ee1f0d38e4999&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

{% openapi-operation spec="testnet-https" path="/cosmos/tx/v1beta1/decode/amino" method="post" %}
[OpenAPI testnet-https](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/688539b306842c007b0c1501d9c5bc531151db3c0530fbf7bdbbb7c602746900.txt?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143447Z&X-Amz-Expires=172800&X-Amz-Signature=dfbf06a97210e1008cc6739c58f12e4ccc47e3c455d6c8601b7ee1f0d38e4999&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

{% openapi-operation spec="testnet-https" path="/cosmos/tx/v1beta1/encode/amino" method="post" %}
[OpenAPI testnet-https](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/688539b306842c007b0c1501d9c5bc531151db3c0530fbf7bdbbb7c602746900.txt?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143447Z&X-Amz-Expires=172800&X-Amz-Signature=dfbf06a97210e1008cc6739c58f12e4ccc47e3c455d6c8601b7ee1f0d38e4999&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

{% openapi-operation spec="testnet-https" path="/cosmos/tx/v1beta1/txs" method="get" %}
[OpenAPI testnet-https](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/688539b306842c007b0c1501d9c5bc531151db3c0530fbf7bdbbb7c602746900.txt?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143447Z&X-Amz-Expires=172800&X-Amz-Signature=dfbf06a97210e1008cc6739c58f12e4ccc47e3c455d6c8601b7ee1f0d38e4999&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

{% openapi-operation spec="testnet-https" path="/cosmos/tx/v1beta1/txs/{hash}" method="get" %}
[OpenAPI testnet-https](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/688539b306842c007b0c1501d9c5bc531151db3c0530fbf7bdbbb7c602746900.txt?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143447Z&X-Amz-Expires=172800&X-Amz-Signature=dfbf06a97210e1008cc6739c58f12e4ccc47e3c455d6c8601b7ee1f0d38e4999&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

{% openapi-operation spec="testnet-https" path="/cosmos/tx/v1beta1/txs" method="post" %}
[OpenAPI testnet-https](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/688539b306842c007b0c1501d9c5bc531151db3c0530fbf7bdbbb7c602746900.txt?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143447Z&X-Amz-Expires=172800&X-Amz-Signature=dfbf06a97210e1008cc6739c58f12e4ccc47e3c455d6c8601b7ee1f0d38e4999&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

{% openapi-operation spec="testnet-https" path="/cosmos/tx/v1beta1/txs/block/{height}" method="get" %}
[OpenAPI testnet-https](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/688539b306842c007b0c1501d9c5bc531151db3c0530fbf7bdbbb7c602746900.txt?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143447Z&X-Amz-Expires=172800&X-Amz-Signature=dfbf06a97210e1008cc6739c58f12e4ccc47e3c455d6c8601b7ee1f0d38e4999&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

{% openapi-operation spec="testnet-https" path="/cosmos/tx/v1beta1/simulate" method="post" %}
[OpenAPI testnet-https](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/688539b306842c007b0c1501d9c5bc531151db3c0530fbf7bdbbb7c602746900.txt?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143447Z&X-Amz-Expires=172800&X-Amz-Signature=dfbf06a97210e1008cc6739c58f12e4ccc47e3c455d6c8601b7ee1f0d38e4999&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}
