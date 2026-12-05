---
title: Flow Actions - List Flow Actions - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Retrieve flow actions with filters. Returns a list of flow actions. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/powerautomate/flow-actions/list-flow-actions
platformId: 487a5028-4872-b4ec-009b-039f281ab06d
---

# Flow Actions - List Flow Actions

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Retrieve flow actions with filters. Returns a list of flow actions.

```http
GET https://api.powerplatform.com/powerautomate/environments/{environmentId}/flowActions?api-version=2024-10-01
```

 With optional parameters: 

```http
GET https://api.powerplatform.com/powerautomate/environments/{environmentId}/flowActions?workflowId={workflowId}&parentProcessStageId={parentProcessStageId}&connector={connector}&isTrigger={isTrigger}&parameterName={parameterName}&parameterValue={parameterValue}&exact={exact}&api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| environmentId | path | True | string | The environment ID. |
| api-version | query | True | string | The API version. |
| connector | query |  | string | The connector name. |
| exact | query |  | boolean | Use exact matching for parameterName and parameterValue. |
| isTrigger | query |  | boolean | Indicates if the action is a trigger. No filter if unset. |
| parameterName | query |  | string | A keyword to search within the parameter name field. |
| parameterValue | query |  | string | A keyword to search within the parameter value field. |
| parentProcessStageId | query |  | string (uuid) | The parent process stage ID. |
| workflowId | query |  | string (uuid) | The workflow ID. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK |  | A list of flow actions matching the filters. |
| 204 No Content |  | No content. No matching flow actions found. |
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