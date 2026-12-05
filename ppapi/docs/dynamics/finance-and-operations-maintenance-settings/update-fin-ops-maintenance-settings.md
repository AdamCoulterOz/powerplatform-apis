---
title: Finance And Operations Maintenance Settings - Update Fin Ops Maintenance Settings - REST API (Power Platform API) | Microsoft Learn
description: 'Update Finance and Operations Maintenance Settings. Updates the F&O maintenance settings for an environment managed by Power Platform admin center. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/dynamics/finance-and-operations-maintenance-settings/update-fin-ops-maintenance-settings
platformId: 88c82eb8-d3e5-58b4-4679-d7661e20f91e
---

# Finance And Operations Maintenance Settings - Update Fin Ops Maintenance Settings

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Update Finance and Operations Maintenance Settings. Updates the F&O maintenance settings for an environment managed by Power Platform admin center.

```http
PUT https://api.powerplatform.com/dynamics/environments/{environmentId}/finopsadminsettings?api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| environmentId | path | True | string (uuid) | The unique identifier of the environment. |
| api-version | query | True | string | The API version. |

## Request Body

| Name | Type | Description |
| --- | --- | --- |
| updatedMaintenanceWindowCadence | FinOpsUpdateCadence | Cadence for major version application updates. |
| updatedMaintenanceWindowDaysOfWeek | FinOpsDayOfWeek[] | The updated maintenance window days of the week. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | FinOpsAdminSettingsResponse | Successfully updated Finance and Operations Maintenance. |
| 400 Bad Request | FinOpsErrorResponse | Bad Request. |
| 401 Unauthorized | FinOpsErrorResponse | Unauthorized. |
| 403 Forbidden | FinOpsErrorResponse | Forbidden. |
| 404 Not Found | FinOpsErrorResponse | Not Found. |
| 500 Internal Server Error | FinOpsErrorResponse | Internal Server Error. |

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
| Error |  |
| FinOpsAdminSettingsResponse | Finance and Operations Maintenance response. |
| FinOpsDayOfWeek | Day of the week (aligned with .NET System.DayOfWeek enum). |
| FinOpsErrorResponse | Standard error response. |
| FinOpsUpdateCadence | Cadence for major version application updates. |
| UpdateFinOpsAdminSettingsRequestBody | Request body for updating Finance and Operations Maintenance. |

### Error

Object

| Name | Type | Description |
| --- | --- | --- |
| code | string | Error code. |
| message | string | Error message. |

### FinOpsAdminSettingsResponse

Object

Finance and Operations Maintenance response.

| Name | Type | Description |
| --- | --- | --- |
| maintenanceWindowCadence | FinOpsUpdateCadence | Cadence for major version application updates. |
| maintenanceWindowDaysOfWeek | FinOpsDayOfWeek[] | The preferred days of week for RunOne Updates. |

### FinOpsDayOfWeek

Enumeration

Day of the week (aligned with .NET System.DayOfWeek enum).

| Value | Description |
| --- | --- |
| Sunday |  |
| Monday |  |
| Tuesday |  |
| Wednesday |  |
| Thursday |  |
| Friday |  |
| Saturday |  |

### FinOpsErrorResponse

Object

Standard error response.

| Name | Type | Description |
| --- | --- | --- |
| error | Error |  |

### FinOpsUpdateCadence

Enumeration

Cadence for major version application updates.

| Value | Description |
| --- | --- |
| EveryUpdate |  |
| EveryOtherUpdate |  |
| Regulated |  |

### UpdateFinOpsAdminSettingsRequestBody

Object

Request body for updating Finance and Operations Maintenance.

| Name | Type | Description |
| --- | --- | --- |
| updatedMaintenanceWindowCadence | FinOpsUpdateCadence | Cadence for major version application updates. |
| updatedMaintenanceWindowDaysOfWeek | FinOpsDayOfWeek[] | The updated maintenance window days of the week. |