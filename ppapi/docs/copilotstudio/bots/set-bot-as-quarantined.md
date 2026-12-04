---
title: Bots - Set Bot As Quarantined - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Set Bot as Quarantined. Set the quarantine status of a bot to true. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/copilotstudio/bots/set-bot-as-quarantined
platformId: dd84829c-7d00-d1e5-5d7f-22c749aa1bb2
---

# Bots - Set Bot As Quarantined

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Set Bot as Quarantined. Set the quarantine status of a bot to true.

```http
POST https://api.powerplatform.com/copilotstudio/environments/{EnvironmentId}/bots/{BotId}/api/botQuarantine/SetAsQuarantined?api-version=2024-10-01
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