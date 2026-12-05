---
title: Dsr Compliance - Delete Connection - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Delete a connection for DSR compliance. Deletes a connection for DSR compliance. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/workflowsagent/dsr-compliance/delete-connection
platformId: e6f0b22e-05ee-4931-ce59-d006064e472f
---

# Dsr Compliance - Delete Connection

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Delete a connection for DSR compliance. Deletes a connection for DSR compliance.

```http
DELETE https://api.powerplatform.com/workflowsagent/connections/{connectionIdentifier}?api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| connectionIdentifier | path | True | string | The connection identifier in apiName/connectionName format. |
| api-version | query | True | string | The API version. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 204 No Content |  | Successfully deleted. |
| 400 Bad Request |  | Bad request. Connection ID is not in expected format. |
| 401 Unauthorized |  | Unauthorized. |
| 404 Not Found |  | Not found. M365 Copilot workflows environment could not be resolved. |
| 500 Internal Server Error |  | Internal server error. |

## Security

### oauth2

Microsoft Entra ID OAuth2

Type:  oauth2Flow:  implicitAuthorization URL:  https://login.microsoftonline.com/common/oauth2/authorize?resource=https://api.powerplatform.com

#### Scopes

| Name | Description |
| --- | --- |
| .default | .default |