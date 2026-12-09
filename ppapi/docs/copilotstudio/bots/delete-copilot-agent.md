---
title: Bots - Delete Copilot Agent - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Delete a bot in Copilot Studio. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/copilotstudio/bots/delete-copilot-agent
platformId: 49f150a8-ff8d-199a-1202-9305bd9ceafe
---

# Bots - Delete Copilot Agent

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Delete a bot in Copilot Studio.

```http
DELETE https://api.powerplatform.com/copilotstudio/environments/{EnvironmentId}/bots/{BotId}/api/botAdminOperations?api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| BotId | path | True | string | The bot ID. |
| EnvironmentId | path | True | string | The environment ID. |
| api-version | query | True | string | The API version. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK |  | Successful response |

## Security

### oauth2

Microsoft Entra ID OAuth2

Type:  oauth2Flow:  implicitAuthorization URL:  https://login.microsoftonline.com/common/oauth2/authorize?resource=https://api.powerplatform.com

#### Scopes

| Name | Description |
| --- | --- |
| .default | .default |