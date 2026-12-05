---
title: Finance And Operations Operation Errors - Get Fin Ops Operation Errors - REST API (Power Platform API) | Microsoft Learn
description: 'Get Finance and Operations operation errors. Retrieves recent operation errors for a Finance and Operations environment. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/dynamics/finance-and-operations-operation-errors/get-fin-ops-operation-errors
platformId: 5a9559d0-6b78-e763-84e1-7013572dfab0
---

# Finance And Operations Operation Errors - Get Fin Ops Operation Errors

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Get Finance and Operations operation errors. Retrieves recent operation errors for a Finance and Operations environment.

```http
GET https://api.powerplatform.com/dynamics/environments/{environmentId}/operationerrors?api-version=2024-10-01
```

 With optional parameters: 

```http
GET https://api.powerplatform.com/dynamics/environments/{environmentId}/operationerrors?maxResults={maxResults}&api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| environmentId | path | True | string (uuid) | The unique identifier of the environment. |
| api-version | query | True | string | The API version. |
| maxResults | query |  | integer (int32) | The maximum number of operation errors to return. Defaults to 20 and is capped at 1000. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | OperationErrorsResponse | Successfully retrieved Finance and Operations operation errors. |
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
| FinOpsErrorResponse | Standard error response. |
| OperationErrorItem | A single Finance and Operations operation error. |
| OperationErrorsResponse | Response containing operation errors for an environment. |

### Error

Object

| Name | Type | Description |
| --- | --- | --- |
| code | string | Error code. |
| message | string | Error message. |

### FinOpsErrorResponse

Object

Standard error response.

| Name | Type | Description |
| --- | --- | --- |
| error | Error |  |

### OperationErrorItem

Object

A single Finance and Operations operation error.

| Name | Type | Description |
| --- | --- | --- |
| correlationId | string | The correlation ID. |
| errorCode | string | The error code. |
| errorMessage | string | The customer-friendly error message. |
| failedActionName | string | The name of the failed action. |
| failedAt | string (date-time) | The timestamp when the operation failed. |
| operationType | string | The operation type. |

### OperationErrorsResponse

Object

Response containing operation errors for an environment.

| Name | Type | Description |
| --- | --- | --- |
| environmentId | string | The environment ID. |
| errors | OperationErrorItem[] | The list of operation errors. |