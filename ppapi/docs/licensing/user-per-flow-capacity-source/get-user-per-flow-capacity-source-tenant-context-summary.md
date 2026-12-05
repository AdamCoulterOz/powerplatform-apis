---
title: User Per Flow Capacity Source - Get User Per Flow Capacity Source Tenant Context Summary - REST API (Power Platform API) | Microsoft Learn
description: "Learn more about Power Platform API service - Get the tenant context summary for a user's per-flow capacity source. "
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/licensing/user-per-flow-capacity-source/get-user-per-flow-capacity-source-tenant-context-summary
platformId: 854e2f3c-e242-ae43-964d-4b473ddee7ab
---

# User Per Flow Capacity Source - Get User Per Flow Capacity Source Tenant Context Summary

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Get the tenant context summary for a user's per-flow capacity source.

```http
GET https://api.powerplatform.com/licensing/UserPerFlowCapacitySource/TenantContextSummary?startDate={startDate}&api-version=2024-10-01
```

 With optional parameters: 

```http
GET https://api.powerplatform.com/licensing/UserPerFlowCapacitySource/TenantContextSummary?startDate={startDate}&endDate={endDate}&environmentId={environmentId}&api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| api-version | query | True | string | The API version. |
| startDate | query | True | string (date-time) | The start date for the query range. |
| endDate | query |  | string (date-time) | The end date for the query range. Defaults to current UTC time if not provided. |
| environmentId | query |  | string (uuid) | Filter by environment identifier. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | UserPerFlowCapacitySourceTenantContextSummaryRecord[] | Success |
| 204 No Content |  | No Content |
| 400 Bad Request |  | Bad Request |
| 401 Unauthorized |  | Unauthorized |
| 403 Forbidden |  | Forbidden |
| 404 Not Found |  | Not Found |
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

### UserPerFlowCapacitySourceTenantContextSummaryRecord

Object

Tenant-level context summary for a per-flow capacity source.

| Name | Type | Description |
| --- | --- | --- |
| countOfUsersExceedingCapacity | integer (int64) | Number of users who have exceeded their capacity limits. |
| countOfUsersInCompliance | integer (int64) | Number of users who are within their capacity limits. |
| countOfUsersWithoutALicense | integer (int64) | Number of users without any license. |
| countOfUsersWithoutPremiumLicenseUsingPremiumFeatures | integer (int64) | Number of users using premium features without a premium license. |
| flowContext | string | The context in which flows were executed. |
| tenantId | string (uuid) | The tenant identifier. |