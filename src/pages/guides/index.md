---
title: Getting started with the Analytics API
description: Learn the first steps that you can take to start using the Analytics API.
---
# Getting started with the Analytics API

There are several steps to take before using the Analytics APIs.

* **Permissions**: Configure permissions for the developer in the Adobe Admin Console.
* **API Client**: Create a client configuration in the Adobe Developer Console.
* **Authentication**: Obtain the necessary credentials to send data to Adobe.
* **Organization ID**: Find the Organization ID to include in your requests.

## Permissions

Before starting to use the Analytics API, you must make sure that your account has the correct permissions to send requests. Even if you successfully authenticate with an Adobe ID, you cannot make requests to Adobe unless your account contains the correct organization permissions.

Give a developer correct API permissions as a product profile admin:

1. Navigate to [adminconsole.adobe.com](https://adminconsole.adobe.com).
2. Check the organization name in the top right to make sure that you are logged in to the correct company.
3. Click **Products**, then click **Adobe Analytics**.
4. Select the desired product profile, or create a new product profile.
5. Under the Permissions tab, assign the desired permissions to the product profile.
6. Once the desired permissions are set, click the Developers tab.
7. Click **Add Developer**, and enter the user name or email address that you want to assign the permissions to.
8. Click **Save**.

See [Managing developers](https://helpx.adobe.com/enterprise/using/manage-developers.html) in the Enterprise Admin user guide for more information.

## API Client

Once you are a developer for an Analytics product profile, you can create an API client in the Adobe Developer Console.

1. Navigate to [console.adobe.io](https://console.adobe.io).
2. Check the organization name in the top right to make sure that you are logged in to the correct company.
3. Click **Create new project**.
4. Click **Add API**.
5. Click **Adobe Analytics**, then click **Next**.

At this point, you decide how you want to authenticate with the API.

## Authentication

Adobe offers two primary methods to authenticate:

* **OAuth User**: Use your own account to authenticate with the API. See [OAuth User Authentication](https://developer.adobe.com/developer-console/docs/guides/authentication/UserAuthentication/) in the Adobe Developer Authentication user guide.
* **OAuth Server to Server**: Use a server to server account to authenticate with the API. See [OAuth Server to Server Authentication](https://developer.adobe.com/developer-console/docs/guides/authentication/ServerToServerAuthentication/) in the Adobe Developer Authentication user guide.

JWT authentication is deprecated and will only be supported until January 1, 2025. Current integrations using JWT will need to [migrate](https://developer.adobe.com/developer-console/docs/guides/authentication/ServerToServerAuthentication/migration/) to OAuth Server to Server prior to January 1, 2025.

Choose your desired authentication method, and complete the remaining steps to finish the API client wizard.

To refresh authentication tokens, see the [Authentication Guide](https://developer.adobe.com/developer-console/docs/guides/authentication/).

## Organization ID

Include your Organization ID in the `x-gw-ims-org-id` header of every request to the Analytics 2.0 APIs. The Organization ID identifies the Adobe organization that owns your Analytics company, and it ends in `@AdobeOrg`.

You can find your Organization ID in these places:

* **Get credentials**: On any Analytics 2.0 API Reference page, sign in and create or select a credential in the **Get credentials** section. **Credential details** shows the **Organization ID (x-gw-ims-org-id)**.
* **Adobe Developer Console**: In [Adobe Developer Console](https://developer.adobe.com/console), open your project and select its OAuth Server-to-Server credential. The credential details include the **Organization ID**.
* **Discovery API**: The [Discovery API](endpoints/discovery.md) returns the Organization ID of each organization that you belong to.

### If you belong to more than one organization

Each Analytics company belongs to one organization. To find the Organization ID for a company, call the Discovery API. The response groups your companies by organization. Find the `globalCompanyId` of the company, and use the `imsOrgId` that it is listed under.

<CodeBlock slots="heading, code" repeat="2" languages="CURL,JSON"/>

#### Request

```sh
curl -X GET "https://analytics.adobe.io/discovery/me" \
  -H "accept: application/json" \
  -H "x-api-key: {CLIENT_ID}" \
  -H "Authorization: Bearer {ACCESS_TOKEN}"
```

#### Response

```json
{
  "imsUserId": "ExampleUser@AdobeID",
  "imsOrgs": [
    {
      "imsOrgId": "ExampleOrg1@AdobeOrg",
      "companies": [
        {
          "globalCompanyId": "ExampleCompanyID1",
          "companyName": "ExampleCompany1",
          "apiRateLimitPolicy": "aa_api_tier10_tp"
        }
      ]
    },
    {
      "imsOrgId": "ExampleOrg2@AdobeOrg",
      "companies": [
        {
          "globalCompanyId": "ExampleCompanyID2",
          "companyName": "ExampleCompany2",
          "apiRateLimitPolicy": "aa_api_tier10_tp"
        }
      ]
    }
  ]
}
```

In this example, the two companies belong to different organizations. Use the Organization ID that matches the company in your request:

| Company (`globalCompanyId`) | Organization ID (`x-gw-ims-org-id`) |
| --- | --- |
| `ExampleCompanyID1` | `ExampleOrg1@AdobeOrg` |
| `ExampleCompanyID2` | `ExampleOrg2@AdobeOrg` |

The **Find Global Company IDs** section on the API Reference pages lists the companies from all of your organizations, but it does not show which organization owns each company.
