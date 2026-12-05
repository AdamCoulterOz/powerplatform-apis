---
title: Recommendations - Get Recommendation Scenarios - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Get recommendation names. Gets the list of recommendation scenario names for the tenant. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/analytics/recommendations/get-recommendation-scenarios
platformId: 2106b471-7fd7-40fe-581d-9b79274ef70a
---

# Recommendations - Get Recommendation Scenarios

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Get recommendation names. Gets the list of recommendation scenario names for the tenant.

```http
GET https://api.powerplatform.com/analytics/advisorRecommendations/scenarios?api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| api-version | query | True | string | The API version. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | AdvisorScenario[] | Success |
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

## Definitions

### AdvisorScenario

Object

The recommendation scenario

| Name | Type | Description |
| --- | --- | --- |
| scenario | string | The scenario identifier |
| scenarioName | string | Scenario display name |