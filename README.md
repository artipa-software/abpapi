# Artipa EDI REST API

Direct Integration Without ABPClient

Artipa provides an open REST API that allows direct integration with the EDI system **without installing ABPClient**.
This enables developers to implement EDI file import and export directly within their own applications.
Access requires only an API key and an HTTPS connection to the Artipa EDI server.

---

## API Specification

The full API reference is available here:

🔗 **[https://abpapi.artipa.cz/swagger/index.html](https://abpapi.artipa.cz/swagger/index.html)**

This interactive Swagger interface allows you to browse endpoints, review models, and test requests directly from the browser.

---

## Authentication

The API uses **API key–based authentication**.

* Each customer receives an API key upon request.
* The key must be included in each API request (as described in the Swagger documentation).

---

## Testing the API

You can use the provided test environment to validate your integration.

### Test API Key

* Use the API key **`TEST-xxxx`** to access the **TEST** account inbox.

### Generating Test Files

* Calling the endpoint **`/abp/test`** creates **three test files** in the inbox associated with the authenticated account.

This setup allows you to safely test import and export functionality without affecting production data.

---

## .NET Client Library

### `artipa.BusinessPortal.Api.Client`

Artipa provides an open-source client library that simplifies communication with the EDI REST API.
The library targets **.NET Standard 2.0**, making it compatible with .NET Framework, .NET Core, and modern .NET versions.

#### NuGet Package

📦 [https://www.nuget.org/packages/artipa.BusinessPortal.Api.Client/](https://www.nuget.org/packages/artipa.BusinessPortal.Api.Client/)

#### Source Code & Examples

📁 [https://github.com/artipa-software/artipa.BusinessPortal.Api.Client](https://github.com/artipa-software/artipa.BusinessPortal.Api.Client)
