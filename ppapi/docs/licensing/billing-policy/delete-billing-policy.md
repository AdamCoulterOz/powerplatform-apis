---
title: Billing Policy - Delete Billing Policy - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Delete billing policy. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/licensing/billing-policy/delete-billing-policy
platformId: af1ddd85-7486-388a-090b-1f726fad0f0c
---

# Billing Policy - Delete Billing Policy

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Delete billing policy.

```http
DELETE https://api.powerplatform.com/licensing/billingPolicies/{billingPolicyId}?api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| billingPolicyId | path | True | string | The billing policy ID. |
| api-version | query | True | string | The API version. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 204 No Content |  | Success |
| 400 Bad Request |  | Bad Request |
| 401 Unauthorized |  | Unauthorized |
| 403 Forbidden |  | Forbidden |
| 404 Not Found |  | Not Found |

## Security

### oauth2

Microsoft Entra ID OAuth2

Type:  oauth2Flow:  implicitAuthorization URL:  https://login.microsoftonline.com/common/oauth2/authorize?resource=https://api.powerplatform.com

#### Scopes

| Name | Description |
| --- | --- |
| .default | .default |