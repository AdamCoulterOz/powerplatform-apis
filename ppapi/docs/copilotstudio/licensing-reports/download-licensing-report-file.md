---
title: Licensing Reports - Download Licensing Report File - REST API (Power Platform API) | Microsoft Learn
description: Download Licensing Report File. Downloads a generated licensing report as a gzip-compressed CSV file. Use the file name returned by a report operation with a Su
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/copilotstudio/licensing-reports/download-licensing-report-file
platformId: 6a6486b6-b35c-748b-99c3-552efc41a304
---

# Licensing Reports - Download Licensing Report File

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Download Licensing Report File. Downloads a generated licensing report as a gzip-compressed CSV file. Use the file name returned by a report operation with a Succeeded status.

```http
GET https://api.powerplatform.com/copilotstudio/licensing/reports/{ReportName}/files/{FileName}?api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| FileName | path | True | string | The report file name, returned by a report operation with a Succeeded status. |
| ReportName | path | True | string | The name of the generated report. |
| api-version | query | True | string | The API version. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | string | The report file as a gzip-compressed CSV.<br><br>Media Types: "application/gzip"<br><br>Headers<br><br>Content-Disposition: string |
| 401 Unauthorized |  | Unauthorized. A valid access token is required.<br><br>Media Types: "application/gzip" |
| 403 Forbidden |  | Forbidden. The caller must be a Global, Dynamics 365, or Power Platform administrator of the tenant.<br><br>Media Types: "application/gzip" |
| 404 Not Found |  | Not found. The file doesn't exist, doesn't belong to your tenant, or licensing reports aren't available for the tenant.<br><br>Media Types: "application/gzip" |

## Security

### oauth2

Microsoft Entra ID OAuth2

Type:  oauth2Flow:  implicitAuthorization URL:  https://login.microsoftonline.com/common/oauth2/authorize?resource=https://api.powerplatform.com

#### Scopes

| Name | Description |
| --- | --- |
| .default | .default |