---
title: Recommendations - Get Scenario Actions - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Get recommendation actions. Gets allowed actions for a recommendation. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/analytics/recommendations/get-scenario-actions
platformId: 94f09369-117f-5180-feab-d2ca6cd1214c
---

# Recommendations - Get Scenario Actions

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Get recommendation actions. Gets allowed actions for a recommendation.

```http
GET https://api.powerplatform.com/analytics/advisorRecommendations/{scenario}/actions?api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| scenario | path | True | string | The recommendation name. |
| api-version | query | True | string | The API version. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | AdvisorAction[] | Success |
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

## Definitions

### AdvisorAction

Object

The allowed action

| Name | Type | Description |
| --- | --- | --- |
| actionName | string | Action display name |
| actionType | string | The action identifier |