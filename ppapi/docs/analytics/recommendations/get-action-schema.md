---
title: Recommendations - Get Action Schema - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Get action schema. Gets the schema for an action. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/analytics/recommendations/get-action-schema
platformId: 40630f30-0bab-91a5-2eca-f796f1ed198b
---

# Recommendations - Get Action Schema

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Get action schema. Gets the schema for an action.

```http
GET https://api.powerplatform.com/analytics/advisorRecommendations/{scenario}/actionmetadata/{actionName}?api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| actionName | path | True | string | The name of the action. |
| scenario | path | True | string | The recommendation name. |
| api-version | query | True | string | The API version. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | object | Success |
| 400 Bad Request |  | Bad Request |
| 401 Unauthorized |  | Unauthorized |
| 403 Forbidden |  | Forbidden |
| 404 Not Found |  | Not Found |
| 429 Too Many Requests |  | Too Many Requests |

## Security

### oauth2

Microsoft Entra ID OAuth2

Type:  oauth2Flow:  implicitAuthorization URL:  https://login.microsoftonline.com/common/oauth2/authorize?resource=https://api.powerplatform.com

#### Scopes

| Name | Description |
| --- | --- |
| .default | .default |