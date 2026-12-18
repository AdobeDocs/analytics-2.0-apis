---
title: Component Migration API Reference
description: Open API specification for the Component Migration 2.0 APIs.
keywords:
  - Component Migration APIs
  - 2.0 APIs
  - API Documentation
  - Component Migration API Reference
  - Component Migration API Swagger
  - CJA Migration API
layout: none
---
<GetCredential jsonDefinition="../credential/getcredential.json" />

## Use the Try it panel to call API endpoints

**Important:** **Try it** sends real requests, not test requests. If you use **Try it** with the **Create project migration** endpoint, it starts an actual migration of Analytics projects to Customer Journey Analytics. Likewise, the mapping endpoints that create, update, or delete mappings change your actual mappings. For a migration, consider using an API client, such as Postman or cURL, or your own application, where you can review and save each request before you send it.

To call an endpoint from this page, first check that the **Get credentials** section above shows the organization you want to use. Then select **Try it** for any endpoint below and fill in the request parameters you need, including these required fields:

1. `globalCompanyId`: Copy an ID from the **Find Global Company IDs** section below.
2. `Authorization`: Type `Bearer`, a space, and then paste your access token. To get a token, select **Generate and copy token** in the **Get credentials** section.
3. `x-api-key`: Paste the **Client ID** from **Credential details**.
4. `x-gw-ims-org-id`: Paste the **Organization ID** from **Credential details**. It ends in `@AdobeOrg`.

After your first successful request, **Try it** fills in these values for other endpoints until you close the browser tab.

<Discovery-Interface />

<RedoclyAPIBlock src="/analytics-apis/docs/2.0/cja-migration.json" scrollYOffset={64}/>
