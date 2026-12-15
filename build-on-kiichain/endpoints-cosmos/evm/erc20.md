---
description: >-
  KiiChain ERC20 module REST endpoints: query module params and the token pairs
  that map Cosmos coins to ERC20 tokens on KiiChain.
---

# ERC20

{% openapi-operation spec="testnet-https" path="/cosmos/evm/erc20/v1/params" method="get" %}
[OpenAPI testnet-https](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/688539b306842c007b0c1501d9c5bc531151db3c0530fbf7bdbbb7c602746900.txt?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143447Z&X-Amz-Expires=172800&X-Amz-Signature=dfbf06a97210e1008cc6739c58f12e4ccc47e3c455d6c8601b7ee1f0d38e4999&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

{% openapi-operation spec="testnet-https" path="/cosmos/evm/erc20/v1/token_pairs" method="get" %}
[OpenAPI testnet-https](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/688539b306842c007b0c1501d9c5bc531151db3c0530fbf7bdbbb7c602746900.txt?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143447Z&X-Amz-Expires=172800&X-Amz-Signature=dfbf06a97210e1008cc6739c58f12e4ccc47e3c455d6c8601b7ee1f0d38e4999&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

{% openapi-operation spec="testnet-https" path="/cosmos/evm/erc20/v1/token_pairs/{token}" method="get" %}
[OpenAPI testnet-https](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/688539b306842c007b0c1501d9c5bc531151db3c0530fbf7bdbbb7c602746900.txt?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143447Z&X-Amz-Expires=172800&X-Amz-Signature=dfbf06a97210e1008cc6739c58f12e4ccc47e3c455d6c8601b7ee1f0d38e4999&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}
