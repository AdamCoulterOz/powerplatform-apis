---
title: Resource Query - Query Resources - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Query Power Platform resources. Executes a KQL query against Azure Resource Graph with ARG paging. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/resourcequery/resource-query/query-resources
platformId: cf20b408-0dc3-6313-13c1-82337b610cc7
---

# Resource Query - Query Resources

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Query Power Platform resources. Executes a KQL query against Azure Resource Graph with ARG paging.

```http
POST https://api.powerplatform.com/resourcequery/resources/query?api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| api-version | query | True | string | The API version. |

## Request Body

| Name | Required | Type | Description |
| --- | --- | --- | --- |
| Clauses | True | Clause[] | Ordered list of query clauses; evaluated in order |
| TableName | True | string | Target table/resource set (e.g., "PowerPlatformResources") |
| Options |  | ResourceQueryRequestOptions |  |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | ResourceQueryResponse | Successful query execution |
| 400 Bad Request |  | Bad Request – invalid query specification |
| 401 Unauthorized |  | Unauthorized – missing/invalid credentials |
| 429 Too Many Requests |  | Too Many Requests – ARG throttling |
| 500 Internal Server Error |  | Internal Server Error |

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
| ResourceItem | ARG row with Power Platform-specific fields. Arbitrary properties may exist under `properties`. |
| ResourceQueryRequest |  |
| ResourceQueryRequestOptions |  |
| ResourceQueryResponse |  |

### ResourceItem

Object

ARG row with Power Platform-specific fields. Arbitrary properties may exist under `properties`.

| Name | Type | Description |
| --- | --- | --- |
| environmentId | string |  |
| environmentId1 | string |  |
| environmentName | string |  |
| environmentRegion | string |  |
| environmentType | string |  |
| extendedLocation | api.powerplatform.com.power-platform.resourcequery.resourcequery.queryresources |  |
| id | string |  |
| identity | api.powerplatform.com.power-platform.resourcequery.resourcequery.queryresources |  |
| isManagedEnvironment | boolean |  |
| kind | string |  |
| location | string |  |
| managedBy | string |  |
| name | string |  |
| plan | api.powerplatform.com.power-platform.resourcequery.resourcequery.queryresources |  |
| properties | object | Free-form ARG properties bag |
| resourceGroup | string |  |
| sku | api.powerplatform.com.power-platform.resourcequery.resourcequery.queryresources |  |
| subscriptionId | string |  |
| tags | api.powerplatform.com.power-platform.resourcequery.resourcequery.queryresources |  |
| tenantId | string |  |
| type | string |  |
| zones | api.powerplatform.com.power-platform.resourcequery.resourcequery.queryresources |  |

### ResourceQueryRequest

Object

| Name | Type | Description |
| --- | --- | --- |
| Clauses | Clause[] | Ordered list of query clauses; evaluated in order |
| Options | ResourceQueryRequestOptions |  |
| TableName | string | Target table/resource set (e.g., "PowerPlatformResources") |

### ResourceQueryRequestOptions

Object

| Name | Type | Description |
| --- | --- | --- |
| Skip | integer <br>minimum: 0 | Offset; don't include when using SkipToken |
| SkipToken | string | Continuation token from previous page |
| Top | integer <br>minimum: 1 | Max rows per page |

### ResourceQueryResponse

Object

| Name | Type | Description |
| --- | --- | --- |
| count | integer (int64) | Rows in this page |
| data | ResourceItem[] | ARG row with Power Platform-specific fields. Arbitrary properties may exist under `properties`. |
| resultTruncated | enum:<br>- 0<br>- 1 | 0 = truncated, 1 = not truncated |
| skipToken | string | Continuation token for next page |
| totalRecords | integer (int64) | Total rows matching the query |