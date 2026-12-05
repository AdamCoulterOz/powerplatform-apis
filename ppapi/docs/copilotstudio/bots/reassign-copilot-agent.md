---
title: Bots - Reassign Copilot Agent - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Reassign the owner of the bot. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/copilotstudio/bots/reassign-copilot-agent
platformId: 85648774-7157-5eb8-d3ca-e716a3dd3993
---

# Bots - Reassign Copilot Agent

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Reassign the owner of the bot.

```http
POST https://api.powerplatform.com/copilotstudio/environments/{EnvironmentId}/bots/{BotId}/api/botAdminOperations/reassign?api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| BotId | path | True | string | The bot ID. |
| EnvironmentId | path | True | string | The environment ID. |
| api-version | query | True | string | The API version. |

## Request Body

| Name | Required | Type | Description |
| --- | --- | --- | --- |
| NewOwnerAadUserId | True | string | The new owner Entra ID. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 204 No Content |  | Successful response |
| 400 Bad Request |  | Bad Request. |
| 500 Internal Server Error |  | Internal Server Error. |

## Security

### oauth2

Microsoft Entra ID OAuth2

Type:  oauth2Flow:  implicitAuthorization URL:  https://login.microsoftonline.com/common/oauth2/authorize?resource=https://api.powerplatform.com

#### Scopes

| Name | Description |
| --- | --- |
| .default | .default |

## Definitions

### ReassignBotRequestBody

Object

Request body for reassigning bot's owner.

| Name | Type | Description |
| --- | --- | --- |
| NewOwnerAadUserId | string | The new owner Entra ID. |