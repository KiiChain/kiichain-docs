---
description: >-
  KiiChain Pay API reference, Notifications: list a user's notifications and
  push notifications and mark push notifications as read.
---

# Notifications

{% openapi-operation spec="kiichain-pay-swagger" path="/notifications/v1/me/notifications/push/read" method="post" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/notifications/v1/me/push-devices" method="post" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/notifications/v1/me/push-devices/unregister" method="post" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/notifications/v1/users/{userId}/notifications" method="get" %}
{% endopenapi-operation %}

{% openapi-operation spec="kiichain-pay-swagger" path="/notifications/v1/users/{userId}/notifications/push" method="get" %}
{% endopenapi-operation %}
