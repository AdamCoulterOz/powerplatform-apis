---
title: Agent Channels - Download Agent Channel Manifest - REST API (Power Platform API) | Microsoft Learn
description: 'Download Agent Channel Manifest. Downloads the channel manifest package for the specified agent and channel as a zip file. Currently only the "M365" channel is '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/copilotstudio/agent-channels/download-agent-channel-manifest
platformId: a044637b-fe05-0847-c4e7-0224f2656741
---

# Agent Channels - Download Agent Channel Manifest

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Download Agent Channel Manifest. Downloads the channel manifest package for the specified agent and channel as a zip file. Currently only the "M365" channel is supported.

```http
GET https://api.powerplatform.com/copilotstudio/environments/{EnvironmentId}/agents/{AgentId}/channels/{ChannelName}/download?api-version=2024-10-01
```

 With optional parameters: 

```http
GET https://api.powerplatform.com/copilotstudio/environments/{EnvironmentId}/agents/{AgentId}/channels/{ChannelName}/download?includeAgentSchema={includeAgentSchema}&api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| AgentId | path | True | string (uuid) | The bot ID. |
| ChannelName | path | True | string | The channel name. Currently only "M365" is supported. |
| EnvironmentId | path | True | string | The environment ID. |
| api-version | query | True | string | The API version. |
| includeAgentSchema | query |  | boolean | Whether to include the agent schema in the downloaded manifest package. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | string | The channel manifest package as a downloadable zip file.<br><br>Media Types: "application/zip" |

## Security

### oauth2

Microsoft Entra ID OAuth2

Type:  oauth2Flow:  implicitAuthorization URL:  https://login.microsoftonline.com/common/oauth2/authorize?resource=https://api.powerplatform.com

#### Scopes

| Name | Description |
| --- | --- |
| .default | .default |