---
title: Known Issues - Get Known Issue - REST API (Power Platform API) | Microsoft Learn
description: Get a known issue by ID. Retrieves a known issue by its numeric work item ID. Requires a valid Power Platform API access token.
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/support/known-issues/get-known-issue
platformId: 11adabeb-0fa7-f6db-fea1-6dedaf028350
---

# Known Issues - Get Known Issue

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Get a known issue by ID. Retrieves a known issue by its numeric work item ID. Requires a valid Power Platform API access token. A preferred locale can be supplied for translated content when translation is available. An issue can remain retrievable by ID after it is excluded from search results. The implementation returns 400, not 404, when an issue doesn't exist.

```http
GET https://api.powerplatform.com/support/KnownIssue/{issueId}?api-version=2024-10-01
```

 With optional parameters: 

```http
GET https://api.powerplatform.com/support/KnownIssue/{issueId}?locale={locale}&api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| issueId | path | True | string <br>minLength: 1 | The numeric work item ID of the known issue. |
| api-version | query | True | string | The API version. |
| locale | query |  | string | The preferred locale for translated issue content, when available. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | SupportKnownIssue | The known issue, including its state and resolution guidance. |
| 400 Bad Request |  | The issue ID isn't a valid signed 64-bit integer, the issue doesn't exist, or the lookup failed. |
| 401 Unauthorized |  | A valid Power Platform API access token is required. |
| 403 Forbidden |  | Access to the known-issue endpoint is forbidden. |
| 500 Internal Server Error |  | An unexpected error occurred before the lookup could complete. |

## Security

### oauth2

Microsoft Entra ID OAuth2

Type:  oauth2Flow:  implicitAuthorization URL:  https://login.microsoftonline.com/common/oauth2/authorize?resource=https://api.powerplatform.com

#### Scopes

| Name | Description |
| --- | --- |
| .default | .default |

## Definitions

### SupportKnownIssue

Object

A known issue and its product, status, content, and search metadata.

| Name | Type | Description |
| --- | --- | --- |
| @search.rerankerScore | number (double) | The semantic reranker score returned by the service. |
| @search.score | number (double) | The search relevance score returned by the service. |
| changedDate | string | The latest change timestamp as returned by the service. |
| createdDate | string | The creation timestamp as returned by the service. |
| description | string | The issue description, which can contain HTML. |
| impactedProducts | string[] | The IDs of products impacted by the issue. |
| isSearchable | boolean | Whether the issue is eligible for search results. Retired issues can remain retrievable by ID. |
| parentUrl | string | The parent work item URL provided by the service. |
| product | string | The primary product's display name. |
| productFamilyTags | string[] | The product family tags associated with the issue. |
| productId | string | The primary product ID. |
| solution | string | The resolution or workaround guidance, which can contain HTML. |
| state | string | The issue state returned by the service. |
| title | string | The known issue title. |
| version | string | Version information associated with the issue. |
| workItemId | string | The known issue work item ID. |