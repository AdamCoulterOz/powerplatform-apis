---
title: Applications - Get Application Package Install Status - REST API (Power Platform API) | Microsoft Learn
description: 'Get the polling status for a previously triggered installation. Gets install progress for an operation by its operation ID. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/appmanagement/applications/get-application-package-install-status
platformId: 8867a102-3279-69c6-ea7a-033d2c699f6e
---

# Applications - Get Application Package Install Status

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Get the polling status for a previously triggered installation. Gets install progress for an operation by its operation ID.

```http
GET https://api.powerplatform.com/appmanagement/environments/{environmentId}/operations/{operationId}?api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| environmentId | path | True | string | Environment ID (not to be confused with organization ID). |
| operationId | path | True | string (uuid) | Operation ID. |
| api-version | query | True | string | The API version. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | InstancePackageOperationPollingResponse | Success |
| 400 Bad Request |  | Bad Request |
| 401 Unauthorized |  | Unauthorized |
| 403 Forbidden |  | Forbidden |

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
| ErrorDetails |  |
| InstancePackageOperationPollingResponse |  |
| InstancePackageOperationStatus |  |

### ErrorDetails

Object

| Name | Type | Description |
| --- | --- | --- |
| errorCode | integer (int32) | Error code from Dataverse |
| errorName | string | Error name |
| message | string | Error message |
| source | string | Source of the error |
| statusCode | integer (int32) | Status code for error |
| type | string | Error type |

### InstancePackageOperationPollingResponse

Object

| Name | Type | Description |
| --- | --- | --- |
| createdDateTime | string (date-time) |  |
| error | ErrorDetails |  |
| lastActionDateTime | string (date-time) |  |
| operationId | string (uuid) |  |
| status | InstancePackageOperationStatus |  |
| statusMessage | string |  |

### InstancePackageOperationStatus

Enumeration

| Value | Description |
| --- | --- |
| NotStarted |  |
| Running |  |
| Succeeded |  |
| Failed |  |
| Canceled |  |