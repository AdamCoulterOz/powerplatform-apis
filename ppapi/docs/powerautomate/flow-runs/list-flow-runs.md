---
title: Flow Runs - List Flow Runs - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Retrieve flow runs by workflow ID. Returns a list of flow runs. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/powerautomate/flow-runs/list-flow-runs
platformId: 785521c3-233d-5efd-10bc-57fd2a77b4f2
---

# Flow Runs - List Flow Runs

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Retrieve flow runs by workflow ID. Returns a list of flow runs.

```http
GET https://api.powerplatform.com/powerautomate/environments/{environmentId}/flowRuns?workflowId={workflowId}&api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| environmentId | path | True | string | The environment ID. |
| api-version | query | True | string | The API version. |
| workflowId | query | True | string (uuid) | The workflow ID. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK |  | A list of flow runs matching the workflow ID. |
| 204 No Content |  | No content. No matching flow runs found. |
| 400 Bad Request | ErrorResponse | Bad request. |
| 401 Unauthorized |  | Unauthorized. |
| 403 Forbidden |  | Forbidden. |
| 404 Not Found | ErrorResponse | Not found. Environment does not have a Microsoft Dataverse database. |
| 500 Internal Server Error |  | Internal server error. |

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
| ErrorResponse | The error response object. |

### Error

Object

| Name | Type | Description |
| --- | --- | --- |
| code | string | Error code for the failure type (e.g., BadRequest). |
| message | string | Description of the error. |

### ErrorResponse

Object

The error response object.

| Name | Type | Description |
| --- | --- | --- |
| error | Error |  |