---
title: Websites - Get Allowed Ip Addresses - REST API (Power Platform API) | Microsoft Learn
description: "Get allowed IP addresses for a Power Pages website. Returns the list of IP addresses in the website's IP restriction allow list. "
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/powerpages/websites/get-allowed-ip-addresses
platformId: 9ea32508-4f8d-5abd-ceaf-671515b65bbc
---

# Websites - Get Allowed Ip Addresses

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Get allowed IP addresses for a Power Pages website. Returns the list of IP addresses in the website's IP restriction allow list.

```http
GET https://api.powerplatform.com/powerpages/environments/{environmentId}/websites/{id}/ipaddressrules?api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| environmentId | path | True | string | The environment ID. |
| id | path | True | string | Website unique identifier (ID). |
| api-version | query | True | string | The API version. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | IpAddressEntity[] | Success |
| 400 Bad Request | ErrorMessage | Bad Request |
| 401 Unauthorized | ErrorMessage | Unauthorized |
| 404 Not Found | ErrorMessage | Not Found |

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
| Details |  |
| Error |  |
| ErrorMessage |  |
| IpAddressEntity | Represents an IP address entry in the allow list |
| IpAddressType | The type of the IP address |

### Details

Object

| Name | Type | Description |
| --- | --- | --- |
| code | string | Error code |
| message | string | Error message |
| target | string | Target parameter |

### Error

Object

| Name | Type | Description |
| --- | --- | --- |
| code | string | Error code |
| details | Details[] |  |
| message | string | Error message |
| target | string | Target parameter |

### ErrorMessage

Object

| Name | Type | Description |
| --- | --- | --- |
| error | Error |  |

### IpAddressEntity

Object

Represents an IP address entry in the allow list

| Name | Type | Description |
| --- | --- | --- |
| IpAddress | string | The IP address or CIDR range (e.g., "208.130.0.0/16") |
| IpAddressType | IpAddressType | The type of the IP address |

### IpAddressType

Enumeration

The type of the IP address

| Value | Description |
| --- | --- |
| IPv4 |  |
| IPv6 |  |