---
title: Bots - Get Bot Quarantine Status - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Get Bot Quarantine Status. Retrieve the quarantine status of a bot. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/copilotstudio/bots/get-bot-quarantine-status
platformId: 8fa602b7-e0b8-604a-63b1-1103c39b7901
---

# Bots - Get Bot Quarantine Status

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Get Bot Quarantine Status. Retrieve the quarantine status of a bot.

```http
GET https://api.powerplatform.com/copilotstudio/environments/{EnvironmentId}/bots/{BotId}/api/botQuarantine?api-version=2024-10-01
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
| 200 OK | BotQuarantineStatus | Successful response |

## Security

### oauth2

Microsoft Entra ID OAuth2

Type:  oauth2Flow:  implicitAuthorization URL:  https://login.microsoftonline.com/common/oauth2/authorize?resource=https://api.powerplatform.com

#### Scopes

| Name | Description |
| --- | --- |
| .default | .default |

## Definitions

### BotQuarantineStatus

Object

| Name | Type | Description |
| --- | --- | --- |
| isBotQuarantined | boolean | Indicates whether the bot is quarantined. |
| lastUpdateTimeUtc | string (date-time) | The last update time in UTC. |