---
title: Connections - List Connections - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - List connections in environment. Retrieves a list of connections in the specified environment. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/connectivity/connections/list-connections
platformId: a17cb9bf-a066-a4b1-0d16-408e2973f174
---

# Connections - List Connections

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

List connections in environment. Retrieves a list of connections in the specified environment.

```http
GET https://api.powerplatform.com/connectivity/environments/{environmentId}/connections?api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| environmentId | path | True | string | ID of the environment. |
| api-version | query | True | string | The API version. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | ListConnectionsResponse | A list of connections in the specified environment. |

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
| Connection |  |
| Interfaces |  |
| ListConnectionsResponse |  |
| Metadata |  |
| Properties |  |
| Version |  |

### Connection

Object

| Name | Type | Description |
| --- | --- | --- |
| id | string |  |
| name | string |  |
| properties | Properties |  |
| type | string |  |

### Interfaces

Object

| Name | Type | Description |
| --- | --- | --- |
|  |  |  |

### ListConnectionsResponse

Object

| Name | Type | Description |
| --- | --- | --- |
| value | Connection[] |  |

### Metadata

Object

| Name | Type | Description |
| --- | --- | --- |
| allowSharing | boolean |  |
| brandColor | string |  |
| source | string |  |
| useNewApimVersion | string |  |
| version | Version |  |

### Properties

Object

| Name | Type | Description |
| --- | --- | --- |
| apiEnvironment | string |  |
| apiVersion | string |  |
| blobUrisAreProxied | boolean |  |
| capabilities | string[] |  |
| changedTime | string (date-time) |  |
| createdTime | string (date-time) |  |
| description | string |  |
| displayName | string |  |
| doNotUseApiHubNetRuntimeUrl | string (uri) |  |
| iconBrandColor | string |  |
| iconUri | string (uri) |  |
| interfaces | Interfaces |  |
| isCustomApi | boolean |  |
| metadata | Metadata |  |
| primaryRuntimeUrl | string (uri) |  |
| publisher | string |  |
| rateLimit | integer |  |
| releaseTag | string |  |
| runtimeUrls | string[] (uri) |  |
| tier | string |  |

### Version

Object

| Name | Type | Description |
| --- | --- | --- |
| current | string |  |
| previous | string |  |