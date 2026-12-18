---
title: Marketing Channels API Reference
description: Open API specification for the Marketing Channels APIs.
keywords:
  - Marketing Channels APIs
  - 2.0 APIs
  - API Documentation
  - Marketing Channels API Reference
  - Marketing Channels API Swagger
layout: none
---
<GetCredential jsonDefinition="../credential/getcredential.json" />

## Use the Try it panel to call API endpoints

To call an endpoint from this page, first check that the **Get credentials** section above shows the organization you want to use. Then select **Try it** for any endpoint below and fill in the request parameters you need, including these required fields:

1. `globalCompanyId`: Copy an ID from the **Find Global Company IDs** section below.
2. `Authorization`: Type `Bearer`, a space, and then paste your access token. To get a token, select **Generate and copy token** in the **Get credentials** section.
3. `x-api-key`: Paste the **Client ID** from **Credential details**.
4. `x-gw-ims-org-id`: Paste the **Organization ID** from **Credential details**. It ends in `@AdobeOrg`.

After your first successful request, **Try it** fills in these values for other endpoints until you close the browser tab.

<Discovery-Interface />

<RedoclyAPIBlock src="/analytics-apis/docs/2.0/marketing-channels.json" scrollYOffset={64}/>
