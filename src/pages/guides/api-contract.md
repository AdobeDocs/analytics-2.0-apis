---
title: Analytics 2.0 API contract
description: Learn which Adobe Analytics 2.0 API members and parameters Adobe supports and how Adobe changes the APIs over time.
keywords:
  - Analytics API contract
  - Analytics 2.0 APIs
  - Supported parameters
  - API changes
---

# Analytics 2.0 API contract

The Adobe Analytics 2.0 API contract describes how Adobe supports its Analytics APIs and what to expect when working with them. This includes which object members and parameters are documented and how Adobe changes the APIs over time.

## Supported object members and parameters

Adobe supports only publicly exposed object members and parameters. Publicly exposed members and parameters are documented in the following places:

* The [Analytics 2.0 API Reference](../apis/index.md). This page covers the core Analytics 2.0 APIs. Other Analytics 2.0 APIs, such as Data Feeds, Data Warehouse, and Report Suites, have their own references. To open them, select the **API Reference** drop-down menu at the top of the page.
* The [endpoint guides](endpoints/index.md).

Undocumented object members and parameters are not included in the API contract and therefore are not guaranteed to work as intended.

## How Adobe changes the APIs

Adobe may add optional request and response members (name/value pairs) to existing API objects at any time and without notice or changes in versioning. Adobe recommends that you refer to the API documentation of any third-party tool you integrate with our APIs so that such additions are ignored in processing if not understood. If implemented properly, such additions are non-breaking changes for your implementation. Adobe will not remove parameters or add required parameters without first providing standard notification through release notes.

## Requests copied from the Analysis Workspace debugger

The [Analysis Workspace debugger](endpoints/reports/debugger.md) shows the API requests that Analysis Workspace makes. Some developers copy these request structures to build their own API requests.

Requests from Analysis Workspace can include object members and parameters that are not publicly documented. Those members and parameters are not part of the API contract, and Adobe does not guarantee that they work as intended.

If you use the debugger as a starting point, compare the request with the API Reference and the endpoint guides before you rely on it in your integration.
