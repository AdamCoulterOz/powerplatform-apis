---
title: Dsr Compliance - Get Conversation Transcripts With Environment - REST API (Power Platform API) | Microsoft Learn
description: 'Get conversation transcripts for DSR export (environment-scoped). Returns conversation transcripts for a given environment. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/workflowsagent/dsr-compliance/get-conversation-transcripts-with-environment
platformId: 4973f78b-a24e-a976-a438-dd1d87f16e84
---

# Dsr Compliance - Get Conversation Transcripts With Environment

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Get conversation transcripts for DSR export (environment-scoped). Returns conversation transcripts for a given environment.

```http
GET https://api.powerplatform.com/workflowsagent/environments/{environmentId}/conversationTranscripts?api-version=2024-10-01
```

 With optional parameters: 

```http
GET https://api.powerplatform.com/workflowsagent/environments/{environmentId}/conversationTranscripts?continuationToken={continuationToken}&api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| environmentId | path | True | string | The environment ID. |
| api-version | query | True | string | The API version. |
| continuationToken | query |  | string | Continuation token for paging. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | DsrConversationTranscriptsResponse | Successful request. Conversation transcripts returned.<br><br>Headers<br><br>Retry-After: string |
| 401 Unauthorized |  | Unauthorized. |
| 403 Forbidden |  | Forbidden. |
| 404 Not Found |  | Not found. Feature is not enabled for this environment. |
| 500 Internal Server Error |  | Internal server error. |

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
| ConversationTranscript | A single conversation transcript record. |
| ConversationTranscriptCompletion | A completion generated in the conversation response. |
| ConversationTranscriptFunction | Function details of a tool call. |
| ConversationTranscriptMessage | A message in the conversation. |
| ConversationTranscriptRequest | The request portion of a conversation transcript. |
| ConversationTranscriptResponse | The response portion of a conversation transcript. |
| ConversationTranscriptScenario | The scenario under which the conversation occurred. |
| ConversationTranscriptSystemMetadata | System metadata for a conversation transcript. |
| ConversationTranscriptTool | A tool available during the conversation. |
| ConversationTranscriptToolCall | A tool call within a conversation. |
| ConversationTranscriptToolFunction | Function definition of a tool. |
| DsrConversationTranscriptsResponse | Response containing conversation transcripts for DSR export. |

### ConversationTranscript

Object

A single conversation transcript record.

| Name | Type | Description |
| --- | --- | --- |
| objectId | string | The user object ID. |
| request | ConversationTranscriptRequest | The request portion of a conversation transcript. |
| requestCorrelationId | string | Request correlation ID for tracing. |
| response | ConversationTranscriptResponse | The response portion of a conversation transcript. |
| serviceRequestCorrelationId | string | Service request correlation ID for tracing. |
| systemMetadata | ConversationTranscriptSystemMetadata | System metadata for a conversation transcript. |
| tenantId | string | The tenant ID. |
| timestamp | string (date-time) | Timestamp of the conversation. |

### ConversationTranscriptCompletion

Object

A completion generated in the conversation response.

| Name | Type | Description |
| --- | --- | --- |
| finishReason | string | Reason the completion finished (e.g., stop, tool\_calls). |
| text | string | Generated text content. |
| toolCalls | ConversationTranscriptToolCall[] | Tool calls requested by the completion. |

### ConversationTranscriptFunction

Object

Function details of a tool call.

| Name | Type | Description |
| --- | --- | --- |
| arguments | string | JSON-encoded arguments passed to the function. |
| name | string | Name of the function called. |

### ConversationTranscriptMessage

Object

A message in the conversation.

| Name | Type | Description |
| --- | --- | --- |
| content | string | Text content of the message. |
| isCustomerContent | boolean | Whether this message contains customer content. |
| name | string | Name of the message sender, if applicable. |
| role | string | Role of the message sender (e.g., user, assistant, system, tool). |
| toolCallId | string | ID of the tool call this message is responding to. |
| toolCalls | ConversationTranscriptToolCall[] | Tool calls made in this message. |

### ConversationTranscriptRequest

Object

The request portion of a conversation transcript.

| Name | Type | Description |
| --- | --- | --- |
| messages | ConversationTranscriptMessage[] | Messages in the conversation request. |
| toolChoice | string | The tool choice strategy. |
| tools | ConversationTranscriptTool[] | Tools available during the conversation. |

### ConversationTranscriptResponse

Object

The response portion of a conversation transcript.

| Name | Type | Description |
| --- | --- | --- |
| completions | ConversationTranscriptCompletion[] | Completions generated by the model. |
| succeeded | boolean | Whether the response was successful. |

### ConversationTranscriptScenario

Enumeration

The scenario under which the conversation occurred.

| Value | Description |
| --- | --- |
| WorkflowsAgentRuntime |  |
| WorkflowsAgentAuthoring |  |

### ConversationTranscriptSystemMetadata

Object

System metadata for a conversation transcript.

| Name | Type | Description |
| --- | --- | --- |
| scenario | ConversationTranscriptScenario | The scenario under which the conversation occurred. |

### ConversationTranscriptTool

Object

A tool available during the conversation.

| Name | Type | Description |
| --- | --- | --- |
| function | ConversationTranscriptToolFunction | Function definition of a tool. |
| type | string | Type of the tool. |

### ConversationTranscriptToolCall

Object

A tool call within a conversation.

| Name | Type | Description |
| --- | --- | --- |
| function | ConversationTranscriptFunction | Function details of a tool call. |
| id | string | Unique identifier of the tool call. |
| type | string | Type of the tool call. |

### ConversationTranscriptToolFunction

Object

Function definition of a tool.

| Name | Type | Description |
| --- | --- | --- |
| description | string | Description of what the function does. |
| name | string | Name of the function. |
| parameters | object | JSON Schema defining the function parameters. |

### DsrConversationTranscriptsResponse

Object

Response containing conversation transcripts for DSR export.

| Name | Type | Description |
| --- | --- | --- |
| nextLink | string | URL to retrieve the next page of results, if available. |
| value | ConversationTranscript[] | List of conversation transcripts. |