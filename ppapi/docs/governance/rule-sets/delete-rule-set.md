---
title: Rule Sets - Delete Rule Set - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Delete Rule Set. Deletes the Rule Set. Only tenant admins can delete. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/governance/rule-sets/delete-rule-set
platformId: 8519b35e-210b-ff86-67b7-b734aec04588
---

# Rule Sets - Delete Rule Set

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Delete Rule Set. Deletes the Rule Set. Only tenant admins can delete.

```http
DELETE https://api.powerplatform.com/governance/ruleSets/{ruleSetId}?api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| ruleSetId | path | True | string (uuid) | The unique identifier of the Rule Set. |
| api-version | query | True | string | The API version. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK |  | Successfully deleted Rule Set. |
| 400 Bad Request | MgGovErrorResponse | Bad Request. |
| 401 Unauthorized | MgGovErrorResponse | Unauthorized. |
| 403 Forbidden | MgGovErrorResponse | Forbidden. |
| 500 Internal Server Error | MgGovErrorResponse | Internal Server Error. |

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
| MgGovErrorResponse | Standard error response. |

### Error

Object

| Name | Type | Description |
| --- | --- | --- |
| code | string | Error code. |
| message | string | Error message. |

### MgGovErrorResponse

Object

Standard error response.

| Name | Type | Description |
| --- | --- | --- |
| error | Error |  |