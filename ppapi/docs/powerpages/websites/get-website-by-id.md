---
title: Websites - Get Website By Id - REST API (Power Platform API) | Microsoft Learn
description: 'Get the Power Pages website details by specifying its unique identifier (ID). Get website details using a specified website ID. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/powerpages/websites/get-website-by-id
platformId: cd5dbb66-ce41-c65f-52cc-ddbd5fad80ec
---

# Websites - Get Website By Id

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Get the Power Pages website details by specifying its unique identifier (ID). Get website details using a specified website ID.

```http
GET https://api.powerplatform.com/powerpages/environments/{environmentId}/websites/{id}?api-version=2024-10-01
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
| 200 OK | WebsiteDto | Success |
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
| WebsiteDto |  |
| WebsiteTemplateName | Website template name. Supported templates, their display names, and template type:<br><br><br>| Template | Display Name | Template Type |<br>| --- | --- | --- |<br>| `StarterLayout1` | Starter Layout 1 | Power Pages |<br>| `StarterLayout2` | Starter Layout 2 | Power Pages |<br>| `StarterLayout3` | Starter Layout 3 | Power Pages |<br>| `StarterLayout4` | Starter Layout 4 | Power Pages |<br>| `StarterLayout5` | Starter Layout 5 | Power Pages |<br>| `BlankPage` | Blank Page | Power Pages |<br>| `BookMeetings` | Schedule and Manage Meetings | Power Pages |<br>| `DefaultPortalTemplate` | Starter Layout 1 | Power Pages |<br>| `PowerPortals_ProgramRegistration` | Program Registration | Power Pages |<br>| `PowerPortals_BookMeeting` | Schedule and Manage Meetings | Power Pages |<br>| `FAQ` | Frequently Asked Questions | Power Pages |<br>| `ProgramRegistration` | Program Registration | Power Pages |<br>| `BuildingPermit` | Application Processing | Power Pages |<br>| `Community` | Community | Dynamics 365 |<br>| `EventPortal` | Event Portal | Dynamics 365 |<br>| `CustomerSelfServicePortal` | Customer Self Service Portal | Dynamics 365 |<br>| `EmployeeSelfServicePortal` | Employee Self Service Portal | Dynamics 365 |<br>| `PartnerPortal` | Partner Portal | Dynamics 365 |<br>| `CustomerPortal` | Customer Portal | Dynamics 365 |<br>| `FieldService` | Field Service | Dynamics 365 | |
| --- | --- |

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

### WebsiteDto

Object

| Name | Type | Description |
| --- | --- | --- |
| applicationUserAadAppId | string | Entra ID (formerly Azure Active Directory) object unique identifier (ID) |
| createdOn | string | Website creation time in the ISO 8601 UTC format |
| customHostNames | string[] | Custom hostnames added for the website |
| dataverseInstanceUrl | string | Organization URL of the website |
| dataverseOrganizationId | string | Organization unique identifier (ID) of the website |
| environmentId | string | Environment unique identifier (ID) of the website |
| environmentName | string | Environment name of the website |
| id | string | Website unique identifier (ID) |
| isCustomErrorEnabled | boolean | Custom error enablement for Website |
| isEarlyUpgradeEnabled | boolean | Website eligibility for early upgrade |
| name | string | Website name |
| ownerId | string | User unique identifier (ID) of the website owner |
| packageInstallStatus | enum:<br>- InstallFailed<br>- InstallRequested<br>- InstallRetrying<br>- InstallScheduled<br>- Installed<br>- Installing<br>- None<br>- TemplateInstalled<br>- UninstallFailed<br>- UninstallRequested<br>- Uninstalled<br>- Uninstalling | Package installation status of the website |
| packageVersion | string | Package version of the website |
| selectedBaseLanguage | integer (int32) | Language ID - https://go.microsoft.com/fwlink/?linkid=2208135 |
| siteVisibility | enum:<br>- private<br>- public | Website visibility status |
| status | enum:<br>- OperationComplete<br>- OperationFailed<br>- OperationInProgress<br>- OperationNotStarted | Website status |
| subdomain | string | Subdomain of website |
| suspendedWebsiteDeletingInDays | integer (int32) | Time (in days) to website deletion, if suspended |
| templateName | WebsiteTemplateName | Website template name. Supported templates, their display names, and template type:<br><br><br>| Template | Display Name | Template Type |<br>| --- | --- | --- |<br>| `StarterLayout1` | Starter Layout 1 | Power Pages |<br>| `StarterLayout2` | Starter Layout 2 | Power Pages |<br>| `StarterLayout3` | Starter Layout 3 | Power Pages |<br>| `StarterLayout4` | Starter Layout 4 | Power Pages |<br>| `StarterLayout5` | Starter Layout 5 | Power Pages |<br>| `BlankPage` | Blank Page | Power Pages |<br>| `BookMeetings` | Schedule and Manage Meetings | Power Pages |<br>| `DefaultPortalTemplate` | Starter Layout 1 | Power Pages |<br>| `PowerPortals_ProgramRegistration` | Program Registration | Power Pages |<br>| `PowerPortals_BookMeeting` | Schedule and Manage Meetings | Power Pages |<br>| `FAQ` | Frequently Asked Questions | Power Pages |<br>| `ProgramRegistration` | Program Registration | Power Pages |<br>| `BuildingPermit` | Application Processing | Power Pages |<br>| `Community` | Community | Dynamics 365 |<br>| `EventPortal` | Event Portal | Dynamics 365 |<br>| `CustomerSelfServicePortal` | Customer Self Service Portal | Dynamics 365 |<br>| `EmployeeSelfServicePortal` | Employee Self Service Portal | Dynamics 365 |<br>| `PartnerPortal` | Partner Portal | Dynamics 365 |<br>| `CustomerPortal` | Customer Portal | Dynamics 365 |<br>| `FieldService` | Field Service | Dynamics 365 | |
| --- | --- | --- |
| tenantId | string | Tenant unique identifier (ID) of the website |
| trialExpiringInDays | integer (int32) | Time (in days) to expiration of the website |
| type | enum:<br>- Production<br>- Trial | Application type of the website |
| websiteRecordId | string | Dataverse record unique identifier (ID) of the website |
| websiteUrl | string | Website URL |

### WebsiteTemplateName

Enumeration

Website template name. Supported templates, their display names, and template type:

| Template | Display Name | Template Type |
| --- | --- | --- |
| `StarterLayout1` | Starter Layout 1 | Power Pages |
| `StarterLayout2` | Starter Layout 2 | Power Pages |
| `StarterLayout3` | Starter Layout 3 | Power Pages |
| `StarterLayout4` | Starter Layout 4 | Power Pages |
| `StarterLayout5` | Starter Layout 5 | Power Pages |
| `BlankPage` | Blank Page | Power Pages |
| `BookMeetings` | Schedule and Manage Meetings | Power Pages |
| `DefaultPortalTemplate` | Starter Layout 1 | Power Pages |
| `PowerPortals_ProgramRegistration` | Program Registration | Power Pages |
| `PowerPortals_BookMeeting` | Schedule and Manage Meetings | Power Pages |
| `FAQ` | Frequently Asked Questions | Power Pages |
| `ProgramRegistration` | Program Registration | Power Pages |
| `BuildingPermit` | Application Processing | Power Pages |
| `Community` | Community | Dynamics 365 |
| `EventPortal` | Event Portal | Dynamics 365 |
| `CustomerSelfServicePortal` | Customer Self Service Portal | Dynamics 365 |
| `EmployeeSelfServicePortal` | Employee Self Service Portal | Dynamics 365 |
| `PartnerPortal` | Partner Portal | Dynamics 365 |
| `CustomerPortal` | Customer Portal | Dynamics 365 |
| `FieldService` | Field Service | Dynamics 365 |

| Value | Description |
| --- | --- |
| StarterLayout1 |  |
| StarterLayout2 |  |
| StarterLayout3 |  |
| StarterLayout4 |  |
| StarterLayout5 |  |
| BlankPage |  |
| BookMeetings |  |
| FAQ |  |
| ProgramRegistration |  |
| BuildingPermit |  |
| Community |  |
| EventPortal |  |
| CustomerSelfServicePortal |  |
| EmployeeSelfServicePortal |  |
| PartnerPortal |  |
| CustomerPortal |  |
| FieldService |  |
| DefaultPortalTemplate |  |
| PowerPortals\_ProgramRegistration |  |
| PowerPortals\_BookMeeting |  |