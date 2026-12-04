---
title: Cross Tenant Connection Reports - Create Cross Tenant Connection Report - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Generate or fetch a cross-tenant connection report. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/governance/cross-tenant-connection-reports/create-cross-tenant-connection-report
platformId: 1bc57bed-efc9-43d8-dce9-d09ec1de7b8b
---

# Cross Tenant Connection Reports - Create Cross Tenant Connection Report

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Generate or fetch a cross-tenant connection report.

```http
POST https://api.powerplatform.com/governance/crossTenantConnectionReports?api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| api-version | query | True | string | The API version. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | CrossTenantConnectionReport | Success. |
| 202 Accepted | CrossTenantConnectionReport | Accepted. |
| 400 Bad Request |  | Bad Request. |
| 401 Unauthorized |  | Unauthorized. |
| 403 Forbidden |  | Forbidden. |
| 404 Not Found |  | Not Found. |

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
| CrossTenantConnection |  |
| CrossTenantConnectionReport |  |

### CrossTenantConnection

Object

| Name | Type | Description |
| --- | --- | --- |
| connectionType | enum:<br>- Inbound<br>- Outbound | The direction of the cross-tenant connection. |
| tenantId | string (uuid) | The Azure AD tenant ID to or from which the cross-tenant connection occurred. |

### CrossTenantConnectionReport

Object

| Name | Type | Description |
| --- | --- | --- |
| @odata.nextLink | string | Next page URI for additional cross-tenant connections. |
| connections | CrossTenantConnection[] | The page of cross-tenant connections occurring within the report date window. |
| endDate | string (date-time) | The end of the report date window. |
| reportId | string (uuid) | The report ID. |
| requestDate | string (date-time) | The date when the cross-tenant connection report was requested. |
| startDate | string (date-time) | The start of the report date window. |
| status | enum:<br>- Completed<br>- Failed<br>- InProgress<br>- Received |  |
| tenantId | string (uuid) | The Azure AD tenant ID for which the report was generated. |