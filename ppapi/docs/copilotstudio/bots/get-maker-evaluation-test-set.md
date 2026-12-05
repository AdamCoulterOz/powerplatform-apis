---
title: Bots - Get Maker Evaluation Test Set - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Get Maker Evaluation Test Set by ID. Get a specific test set for maker evaluation of a bot. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/copilotstudio/bots/get-maker-evaluation-test-set
platformId: c8f84df2-1adc-a539-fda9-e5e954dca7fb
---

# Bots - Get Maker Evaluation Test Set

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Get Maker Evaluation Test Set by ID. Get a specific test set for maker evaluation of a bot.

```http
GET https://api.powerplatform.com/copilotstudio/environments/{EnvironmentId}/bots/{BotId}/api/makerevaluation/testsets/{TestSetId}?api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| BotId | path | True | string | The bot ID. |
| EnvironmentId | path | True | string | The environment ID. |
| TestSetId | path | True | string | The test set ID. |
| api-version | query | True | string | The API version. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | TestSet | Successful response. |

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
| AuditInfo | Audit information for a resource. |
| StateCode | The state of an evaluation run describing the currently active stage. |
| TestSet | The response payload for a get test set request. |

### AuditInfo

Object

Audit information for a resource.

| Name | Type | Description |
| --- | --- | --- |
| createdBy | string (uuid) | The ID of the user who created the record. |
| createdTimeUtc | string (date-time) | The UTC time when the record was created. |
| modifiedBy | string (uuid) | The ID of the user who last modified the record. |
| modifiedTimeUtc | string (date-time) | The UTC time when the record was last modified. |

### StateCode

Enumeration

The state of an evaluation run describing the currently active stage.

| Value | Description |
| --- | --- |
| Active |  |
| Inactive |  |
| Unknown |  |

### TestSet

Object

The response payload for a get test set request.

| Name | Type | Description |
| --- | --- | --- |
| auditInfo | AuditInfo | Audit information for a resource. |
| description | string | Description of the test set. |
| displayName | string | Display name of the test set. |
| id | string | The unique identifier for the test set component. |
| state | StateCode | The state of an evaluation run describing the currently active stage. |
| totalTestCases | integer | The number of test cases in the test set. |