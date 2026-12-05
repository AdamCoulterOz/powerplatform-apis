---
title: Bots - Get Connector Consent Bypass - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Get Connector Consent Bypass. Get the admin connector consent bypass setting for a bot. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/copilotstudio/bots/get-connector-consent-bypass
platformId: 0e8a27cf-3358-2004-9a8c-362aa6e67709
---

# Bots - Get Connector Consent Bypass

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Get Connector Consent Bypass. Get the admin connector consent bypass setting for a bot.

```http
GET https://api.powerplatform.com/copilotstudio/environments/{EnvironmentId}/bots/{BotId}/api/connectorConsentBypass?api-version=2024-10-01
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
| 200 OK | ConnectorConsentBypassResponse | Successful response |

## Security

### oauth2

Microsoft Entra ID OAuth2

Type:  oauth2Flow:  implicitAuthorization URL:  https://login.microsoftonline.com/common/oauth2/authorize?resource=https://api.powerplatform.com

#### Scopes

| Name | Description |
| --- | --- |
| .default | .default |

## Definitions

### ConnectorConsentBypassResponse

Object

The admin connector consent bypass setting for a bot.

| Name | Type | Description |
| --- | --- | --- |
| adminConsentBypass | boolean | Indicates whether admin connector consent bypass is enabled for the bot. |