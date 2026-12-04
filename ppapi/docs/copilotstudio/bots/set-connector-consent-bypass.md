---
title: Bots - Set Connector Consent Bypass - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Set Connector Consent Bypass. Set the admin connector consent bypass setting for a bot. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/copilotstudio/bots/set-connector-consent-bypass
platformId: 5de95d4c-b01d-6106-f75c-784a603c6def
---

# Bots - Set Connector Consent Bypass

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Set Connector Consent Bypass. Set the admin connector consent bypass setting for a bot.

```http
PUT https://api.powerplatform.com/copilotstudio/environments/{EnvironmentId}/bots/{BotId}/api/connectorConsentBypass?api-version=2024-10-01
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
| adminConsentBypass | True | boolean | Indicates whether to enable admin connector consent bypass for the bot. |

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

| Name | Description |
| --- | --- |
| ConnectorConsentBypassResponse | The admin connector consent bypass setting for a bot. |
| SetAdminConsentBypassRequest | Request body for setting the admin connector consent bypass setting for a bot. |

### ConnectorConsentBypassResponse

Object

The admin connector consent bypass setting for a bot.

| Name | Type | Description |
| --- | --- | --- |
| adminConsentBypass | boolean | Indicates whether admin connector consent bypass is enabled for the bot. |

### SetAdminConsentBypassRequest

Object

Request body for setting the admin connector consent bypass setting for a bot.

| Name | Type | Description |
| --- | --- | --- |
| adminConsentBypass | boolean | Indicates whether to enable admin connector consent bypass for the bot. |