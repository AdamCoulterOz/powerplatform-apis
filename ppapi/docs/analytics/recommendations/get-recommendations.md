---
title: Recommendations - Get Recommendations - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Get recommendations. Gets the list of recommendations for the tenant. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/analytics/recommendations/get-recommendations
platformId: 0b182b46-95cd-c732-877b-ec290ebdfff4
---

# Recommendations - Get Recommendations

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Get recommendations. Gets the list of recommendations for the tenant.

```http
GET https://api.powerplatform.com/analytics/advisorRecommendations?api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| api-version | query | True | string | The API version. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | AdvisorRecommendationIEnumerableResponseWithContinuation | Success |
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

| Name | Description |
| --- | --- |
| AdvisorRecommendation | Information for a recommendation |
| AdvisorRecommendationDetails | Details for a recommendation |
| AdvisorRecommendationIEnumerableResponseWithContinuation | Paged list of recommendations |

### AdvisorRecommendation

Object

Information for a recommendation

| Name | Type | Description |
| --- | --- | --- |
| details | AdvisorRecommendationDetails | Details for a recommendation |
| scenario | string | The recommendation name. |

### AdvisorRecommendationDetails

Object

Details for a recommendation

| Name | Type | Description |
| --- | --- | --- |
| expectedNextRefreshTimestamp | string (date-time) | Time when the recommendation will be refreshed again |
| lastRefreshedTimestamp | string (date-time) | Time when the recommendation was refreshed |
| resourceCount | integer (int32) | The number of resources |

### AdvisorRecommendationIEnumerableResponseWithContinuation

Object

Paged list of recommendations

| Name | Type | Description |
| --- | --- | --- |
| nextLink | string | Link to get the next page of recommendations |
| value | AdvisorRecommendation[] | List of recommendations |