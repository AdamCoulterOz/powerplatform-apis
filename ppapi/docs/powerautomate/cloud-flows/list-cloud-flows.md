---
title: Cloud Flows - List Cloud Flows - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Retrieve cloud flows with filters. Returns a list of cloud flows. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/powerautomate/cloud-flows/list-cloud-flows
platformId: 3a4c112a-b808-68f5-9e46-2da65537fa98
---

# Cloud Flows - List Cloud Flows

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Retrieve cloud flows with filters. Returns a list of cloud flows.

```http
GET https://api.powerplatform.com/powerautomate/environments/{environmentId}/cloudFlows?api-version=2024-10-01
```

 With optional parameters: 

```http
GET https://api.powerplatform.com/powerautomate/environments/{environmentId}/cloudFlows?workflowId={workflowId}&resourceId={resourceId}&createdBy={createdBy}&ownerId={ownerId}&createdOnStartDate={createdOnStartDate}&createdOnEndDate={createdOnEndDate}&modifiedOnStartDate={modifiedOnStartDate}&modifiedOnEndDate={modifiedOnEndDate}&api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| environmentId | path | True | string | The environment ID. |
| api-version | query | True | string | The API version. |
| createdBy | query |  | string (uuid) | The creator Dataverse ID. |
| createdOnEndDate | query |  | string (date) | Filter for flows created on or before this date. |
| createdOnStartDate | query |  | string (date) | Filter for flows created on or after this date. |
| modifiedOnEndDate | query |  | string (date) | Filter for flows modified on or before this date. |
| modifiedOnStartDate | query |  | string (date) | Filter for flows modified on or after this date. |
| ownerId | query |  | string (uuid) | The owner Dataverse ID. |
| resourceId | query |  | string (uuid) | The resource ID. |
| workflowId | query |  | string (uuid) | The workflow ID. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK |  | Successful request. One or more cloud flows were returned. |
| 204 No Content |  | No content. No matching cloud flows found. |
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