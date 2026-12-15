---
description: >-
  KiiChain Slashing module REST endpoints: query slashing parameters and
  validator signing info (missed blocks, jailing) on the LCD API.
---

# Slashing

{% openapi-operation spec="testnet-https" path="/cosmos/slashing/v1beta1/params" method="get" %}
[OpenAPI testnet-https](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/688539b306842c007b0c1501d9c5bc531151db3c0530fbf7bdbbb7c602746900.txt?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143448Z&X-Amz-Expires=172800&X-Amz-Signature=16ec58a394bb219a75176dce39a58dfa921c2f635c5b0f47eac2c2602e537d53&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

{% openapi-operation spec="testnet-https" path="/cosmos/slashing/v1beta1/signing_infos" method="get" %}
[OpenAPI testnet-https](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/688539b306842c007b0c1501d9c5bc531151db3c0530fbf7bdbbb7c602746900.txt?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143448Z&X-Amz-Expires=172800&X-Amz-Signature=16ec58a394bb219a75176dce39a58dfa921c2f635c5b0f47eac2c2602e537d53&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

{% openapi-operation spec="testnet-https" path="/cosmos/slashing/v1beta1/signing_infos/{cons_address}" method="get" %}
[OpenAPI testnet-https](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/688539b306842c007b0c1501d9c5bc531151db3c0530fbf7bdbbb7c602746900.txt?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261215%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261215T143448Z&X-Amz-Expires=172800&X-Amz-Signature=16ec58a394bb219a75176dce39a58dfa921c2f635c5b0f47eac2c2602e537d53&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}
