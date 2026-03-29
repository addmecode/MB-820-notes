# MB-820 Study Notes

These notes are meant for learning, not only for last-minute revision. Each topic explains:
- what the concept is
- how it works in Business Central / AL
- when to use it
- what to avoid
- what is likely to appear on the exam

---
## 1. HttpClient
### 1. What is HttpClient
`HttpClient` in AL is the standard way to send **outbound HTTP/HTTPS requests** from Business Central to another system.
To expose Business Central, you usually use:
* API pages
* OData
* web services

What they are:

* `API pages` are the modern, structured way to expose Business Central data as REST APIs. You create dedicated API objects in AL with fields, relationships, versioning, and predictable endpoints. They are designed for integrations between applications, not for direct UI-style data access.
* `OData` exposes Business Central data through OData endpoints. In practice, it is often used to read pages or query objects from outside Business Central. It is useful when another tool already understands OData, especially for reporting, Excel, Power BI, or simple integrations.
* `web services` is the broader category. In Business Central, this usually means published endpoints such as SOAP or OData-based services. So `OData` is one kind of web service, while SOAP is another older style.

Main differences:

* `API pages` are best for stable application-to-application integrations.
* `OData` is best when the consumer expects OData semantics such as filtering, paging, and querying.
* `SOAP web services` are legacy-oriented and usually kept for older integrations that already depend on them.

How to choose:

* Use `API pages` when you build a new external integration and want a clean contract, better long-term maintainability, and standard REST behavior.
* Use `OData` when you mainly need to expose data for queries, analysis, or tools that already support OData well.
* Use `SOAP/web services` only when required by an existing system or older implementation.

Practical interpretation for the exam:

* `HttpClient` is used by Business Central to call external endpoints.
* If an external system needs to call Business Central, `API pages` are usually the preferred modern option.
* `OData` is still common, but it is less purpose-built than API pages for robust application integrations.
* `SOAP` is the old approach and is usually not the first choice for new solutions.

---

### 2. Main AL types used with HttpClient

In practice, you almost never use only `HttpClient`. A normal call uses several AL types together:

* `HttpClient` → sends the request
* `HttpRequestMessage` → represents the full request
* `HttpResponseMessage` → represents the server response
* `HttpContent` → represents the request or response body
* `HttpHeaders` → used to set or inspect headers

How to understand them:

* `HttpClient` = the sender
* `HttpRequestMessage` = envelope
* `HttpContent` = body inside the envelope
* `HttpResponseMessage` = what comes back

---

### 3. Two common ways to send a request

You can use:

#### Option 1: shortcut methods on HttpClient

Examples:

* `Client.Get(...)`
* `Client.Post(...)`
* `Client.Put(...)`
* `Client.Delete(...)`

This is fine for simple calls.

#### Option 2: HttpRequestMessage + Client.Send(...)

This is the more flexible pattern and the one you should know best for the exam.

Use it when you need:

* custom headers
* custom HTTP methods
* full control over body and content headers
* better readability for complex integration logic

Example:

```al
procedure GetCustomer_Shortcut()
var
    Client: HttpClient;
    Response: HttpResponseMessage;
    ResponseText: Text;
begin
    Client.Get('https://api.example.com/customers/10000', Response);

    if not Response.IsSuccessStatusCode() then
        Error('Request failed. Status code: %1', Response.HttpStatusCode());

    Response.Content().ReadAs(ResponseText);
end;
```

Why this is Option 1:

* you call `Client.Get(...)` directly
* less code
* good for simple requests
* limited control over request details

Example:

```al
procedure GetCustomer_Send()
var
    Client: HttpClient;
    Request: HttpRequestMessage;
    Response: HttpResponseMessage;
    Headers: HttpHeaders;
    ResponseText: Text;
begin
    Request.Method := 'GET';
    Request.SetRequestUri('https://api.example.com/customers/10000');

    Request.GetHeaders(Headers);
    Headers.Add('Authorization', 'Bearer <token>');
    Headers.Add('Accept', 'application/json');

    Client.Send(Request, Response);

    if not Response.IsSuccessStatusCode() then
        Error('Request failed. Status code: %1', Response.HttpStatusCode());

    Response.Content().ReadAs(ResponseText);
end;
```

Why this is Option 2:

* you build the request first using `HttpRequestMessage`
* more code, but much more flexible
* easier to add custom headers
* better when you need full control over method, headers, and content

In short:

* Option 1 = faster to write for basic calls
* Option 2 = preferred for real integrations and exam questions because it gives you full control

---

### 4. Typical flow of an outbound HTTP call

Typical developer flow:

1. build the target URL
2. create the body if needed
3. create request headers
4. send the request
5. check whether the request was actually sent
6. check the returned HTTP status code
7. read and parse the response body

Very important distinction:

* **transport success** = the request could be sent
* **HTTP success** = the remote service returned a success status code such as `200` or `201`

These are not the same.

You can have:

* successful send + failed response (`400`, `401`, `500`)
* failed send + no response at all

That is one of the most common integration misunderstandings.

---

### 5. Authentication

Common authentication models:

* Bearer token / OAuth2
  OAuth2 is an authorization framework. The client first authenticates against an identity provider and receives an access token. That token is then sent in the HTTP header `Authorization: Bearer <token>`. The API validates the token, its expiry time, scopes, and permissions.
  Use this for modern cloud-to-cloud integrations, delegated user access, and service-to-service scenarios where security, expiration, and centralized identity management matter. In Business Central this is the standard and preferred option for SaaS integrations, Microsoft APIs, and enterprise systems.
  Example:
  ```al
  Request.GetHeaders(Headers);
  Headers.Add('Authorization', StrSubstNo('Bearer %1', AccessToken));
  Client.Send(Request, Response);
  ```

* Basic authentication
  Basic authentication sends a username and password encoded with Base64 in the header `Authorization: Basic <base64(username:password)>`. Base64 is not encryption, so this method must only be used over HTTPS.
  Use this only for older systems, legacy APIs, or sandbox/demo environments when nothing stronger is available. It is simple to implement, but weak from a security and governance perspective because credentials are long-lived and usually shared directly with the target system.
  Example:
  ```al
  BasicAuth := Username + ':' + Password;
  BasicAuthBase64 := Base64Convert.ToBase64(BasicAuth);
  Request.GetHeaders(Headers);
  Headers.Add('Authorization', StrSubstNo('Basic %1', BasicAuthBase64));
  Client.Send(Request, Response);
  ```

* API key in a custom header
  The client sends a pre-generated secret key in a request header such as `X-API-Key: <key>` or in a vendor-specific header. The server checks whether the key is valid and whether it is allowed to access the endpoint.
  Use this for simple server-to-server integrations, internal APIs, or third-party services that expose a lightweight authentication model. It is easier than OAuth2, but usually less flexible because it does not natively provide delegated access, scopes, token refresh, or user context.
  Example:
  ```al
  Request.GetHeaders(Headers);
  Headers.Add('X-API-Key', ApiKey);
  Headers.Add('Accept', 'application/json');
  Client.Send(Request, Response);
  ```

Main differences:

* OAuth2/Bearer is the most secure and modern option. It supports short-lived tokens, scopes, delegated permissions, and centralized identity providers.
* Basic authentication uses fixed user credentials on every request. It is the simplest legacy option, but also the riskiest for production use.
* API key authentication identifies the calling application with a shared secret. It is simpler than OAuth2, but usually less powerful and less controlled.

Typical exam guidance:

* Choose OAuth2/Bearer for Business Central SaaS and modern enterprise integrations.
* Expect Basic authentication mainly in legacy scenarios.
* Expect API keys in simpler custom APIs or third-party services.

For modern Business Central integrations, the safest exam answer is usually:

* OAuth2 + `Authorization: Bearer <token>`

You should also know:

* Business Central often obtains a token first, then uses `HttpClient`
* the token is usually inserted into the `Authorization` header
* secrets/tokens should not be hardcoded in AL source

---

### 6. Request headers vs content headers

This is a classic exam trap.

Headers are not all set in the same place.

#### Request headers

These belong to the request itself:

* `Authorization`
* `Accept`
* custom API key headers

#### Content headers

These belong to the body:

* `Content-Type`
* content-specific headers

Example for JSON:

```al
Content.WriteFrom(JsonText);
Content.GetHeaders(Headers);
Headers.Clear();
Headers.Add('Content-Type', 'application/json');
Request.Content := Content;
```

If you put `Content-Type` in the wrong header collection, some APIs reject the request or interpret it incorrectly.

---

### 7. Building the request body

For JSON integrations, the normal flow is:

1. build JSON as `Text`
2. write the text into `HttpContent`
3. set `Content-Type = application/json`
4. assign content to the request

Example:

```al
Content.WriteFrom(JsonText);
Request.Content := Content;
```
---

### 8. SaaS-specific behavior

In Business Central online, outbound HTTP calls are subject to security rules.

This means:

* even correct AL code can fail if outbound HTTP is not allowed for the extension
* the issue may be configuration/security-related, not code-related

So on the exam, if the code looks correct but the call still cannot leave Business Central online, think about:

* environment restrictions
* extension settings for outbound HTTP

---

### 9. Error handling and response handling

A robust integration should handle at least three layers of failure:

#### Layer 1: send/transport failure

The request could not be sent at all.

#### Layer 2: HTTP failure

The request reached the server, but the response is a failure:

* `400`
* `401`
* `403`
* `404`
* `500`

#### Layer 3: payload failure

The server returned a response, but:

* the body is malformed
* JSON parsing fails
* expected values are missing

Typical pattern:

```al
if not Client.Send(Request, Response) then
    Error('The HTTP request could not be sent.');

if not Response.IsSuccessStatusCode() then
    Error('The service returned status code %1.', Response.HttpStatusCode());

Response.Content().ReadAs(ResponseText);
```

You should not parse the response before checking the status code.

---

### 10. Typical developer scenario

Suppose Business Central must send a customer to an external CRM.

You usually need:

1. JSON payload creation
2. access token retrieval
3. request construction
4. request headers
5. response handling
6. logging if the call fails

Example:

```al
procedure SendCustomer(JsonText: Text; Url: Text; AccessToken: Text)
var
  Client: HttpClient;
  Request: HttpRequestMessage;
  Response: HttpResponseMessage;
  Content: HttpContent;
  Headers: HttpHeaders;
  ResponseText: Text;
begin
  Request.Method := 'POST';
  Request.SetRequestUri(Url);

  Content.WriteFrom(JsonText);
  Content.GetHeaders(Headers);
  Headers.Clear();
  Headers.Add('Content-Type', 'application/json');
  Request.Content := Content;

  Request.GetHeaders(Headers);
  Headers.Add('Authorization', StrSubstNo('Bearer %1', AccessToken));
  Headers.Add('Accept', 'application/json');

  if not Client.Send(Request, Response) then
    Error('The request could not be sent.');

  if not Response.IsSuccessStatusCode() then
    Error('HTTP error: %1', Response.HttpStatusCode());

  Response.Content().ReadAs(ResponseText);
end;
```
---

### 11. Most important rules and practices

* Keep HTTP transport logic in dedicated codeunits.
* Separate request sending from JSON mapping and business logic.
* Use `HttpRequestMessage` when you need full control.
* Put request headers and content headers in the correct place.
* Validate `IsSuccessStatusCode()` before parsing the response.
* Never hardcode secrets or tokens in source code.
* Add telemetry for failed calls and important integration milestones.

---

### 12. Common pitfalls

#### Pitfall 1

Treating “request sent” as the same thing as “request succeeded”

* `Client.Send(...)` can return `true`
* but the remote API can still respond with `401`, `404`, or `500`

#### Pitfall 2

Putting `Content-Type` in the wrong header collection

* `Content-Type` normally belongs to `HttpContent`

#### Pitfall 3

Parsing the response body without checking the HTTP status code

* the body may be error text, not the JSON structure you expect

#### Pitfall 4

Assuming the environment allows outbound HTTP in SaaS

* correct code can still fail because of configuration/security rules

---

## Exam summary

Remember:

* `HttpClient` is used for outbound integration calls from Business Central to external services.
* `HttpRequestMessage`, `HttpResponseMessage`, `HttpContent`, and `HttpHeaders` are the normal companion types.
* `Authorization` belongs on the request, while `Content-Type` usually belongs on `HttpContent`.
* A request can be sent successfully and still fail at the HTTP level.
* In Business Central online, outbound HTTP use must be allowed for the extension.
---

## 2. REST API
### 1. What is a REST API

REST is an architectural style for exposing resources over HTTP.

For exam purposes, the most important ideas are:

* resources are identified by URLs
* operations are mapped to HTTP methods
* the server does not keep conversational state between requests
* payloads are usually JSON

Typical examples of resources:

* `/customers`
* `/items`
* `/salesOrders`

So a REST API is not “just a web service”. It is a **resource-oriented HTTP contract**.

---

### 2. HTTP methods you should know

The standard methods:

* `GET` = read data
* `POST` = create data
* `PATCH` = partial update
* `PUT` = full replace/update
* `DELETE` = remove data

In Business Central APIs, the most common methods you should recognize are:

* `GET`
* `POST`
* `PATCH`
* `DELETE`

Exam questions often test whether you can match the correct method to the business action.

---

### 3. REST in Business Central

In Business Central, when you want to expose data or business entities for integration, the preferred option is usually:

* **API pages**

Why:

* they are built for integration, not UI
* they support versioning
* they produce a cleaner external contract
* they are safer for long-term external consumption

This is the most important practical answer for MB-820.

If the question is:

> “How should I expose Business Central data for an external REST integration?”

the safest answer is usually:

* build an API page

---

### 4. What an API page looks like in AL

Typical API page properties:

* `PageType = API`
* `APIPublisher`
* `APIGroup`
* `APIVersion`
* `EntityName`
* `EntitySetName`
* `SourceTable`

Example:

```al
page 50100 CustomerApi
{
    PageType = API;
    APIPublisher = 'mycompany';
    APIGroup = 'sales';
    APIVersion = 'v1.0';
    EntityName = 'customer';
    EntitySetName = 'customers';
    SourceTable = Customer;
}
```

Interpretation:

* `APIPublisher`, `APIGroup`, `APIVersion` shape the endpoint namespace
* `EntityName` is the singular name
* `EntitySetName` is the plural collection name

What each property is used for:

* `PageType = API` tells Business Central to expose the page as a REST API page instead of a normal UI page. You set this once when the object is meant to be consumed programmatically. Changing it changes the page category completely, so the object stops behaving like an API page.
* `APIPublisher` is the top-level namespace segment in the URL, for example `.../api/mycompany/...`. Change it only when you want a different publisher namespace, usually at product or company branding level. Changing it breaks the endpoint path for existing integrations.
* `APIGroup` is the functional namespace under the publisher, for example `.../api/mycompany/sales/...`. You change it when you want to reorganize APIs by domain such as `sales`, `warehouse`, or `projects`. Changing it also changes the endpoint path and therefore affects all callers.
* `APIVersion` defines the version segment in the URL, for example `.../api/mycompany/sales/v1.0/...`. You change it when the contract changes in a way that should be versioned, especially when field names, behavior, or payload shape are no longer fully backward compatible. Adding a new version is preferred over replacing the old one, because clients can stay on the older endpoint.
* `EntityName` is the singular logical name of the resource, for example `customer`. It is mainly used in metadata and in some navigation/property naming scenarios. You change it rarely, because it is part of the public API model and can affect discoverability and client code generated from metadata.
* `EntitySetName` is the plural collection name exposed in the URL, for example `.../customers`. This is the part integration code usually calls directly. You change it only if you intentionally want a different public resource name; otherwise it should stay stable because changing it changes the endpoint path.
* `SourceTable` defines which Business Central table the API page reads from and writes to, for example `Customer`. You change it only if the API should represent a different underlying entity. Changing it does not just rename the endpoint, it changes what data the API exposes and how create, read, update, and delete operations behave.

In practice, `APIPublisher`, `APIGroup`, `APIVersion`, and `EntitySetName` directly affect the URL clients call, `EntityName` affects the public resource model and metadata, and `SourceTable` affects the actual data and CRUD behavior behind the endpoint.

---

### 5. Why versioning matters so much

External systems depend on:

* endpoint names
* field names
* request body shape
* response body shape
* filtering and behavior

If you change those without care, clients break.

That is why versioning is not just a nice property. It is part of making the integration **stable and supportable**.

In practice:

* avoid breaking changes in an existing version
* add a new version when the contract must change

Examples:

* If you change `EntitySetName` from `customers` to `clients`, the endpoint changes from `.../customers` to `.../clients`. Existing integrations calling `GET /customers` or `POST /customers` stop working until they switch to the new path.
* If you add `v2.0` next to `v1.0`, the new URL becomes `.../api/mycompany/sales/v2.0/customers` while existing clients can stay on `.../api/mycompany/sales/v1.0/customers`. If you simply replace `v1.0` with `v2.0` on the same object, the old endpoint disappears.
* If you rename a field exposed by the API, for example from `displayName` to `customerName`, the JSON contract changes. A client expecting `{ "displayName": "Adatum" }` may fail when the response becomes `{ "customerName": "Adatum" }`.
* If you remove a field or make it mandatory, request validation changes. For example, a `POST` request that previously worked without `phoneNumber` may start failing if the new version requires that property.
* If you change `SourceTable` or the mapping logic behind a field, the endpoint may keep the same URL but return different data or behave differently on create and update operations. That is also a contract change, even if the path itself stays unchanged.

How a new API version is usually introduced:

* If the contract is still the same and you only want to expose the same endpoint under another version label, one API page can expose multiple versions, for example `APIVersion = 'v2.0', 'v1.0';`.
* If the contract changes, the usual approach is to create a new API page object in AL for `v2.0` and keep the old API page object for `v1.0` unchanged.
* The old version remains active as long as that old object, or that old version entry, is still included in the installed extension. Business Central does not automatically disable `v1.0` just because `v2.0` exists.
* So versioning is usually additive first: keep `v1.0`, add `v2.0`, let consumers migrate, and only later deprecate and remove the older version in a planned breaking release.

How API pages are exposed in Business Central:

* For an endpoint based on an AL object, creating a page with `PageType = API` is the main step. After the extension is published and installed, Business Central exposes that page automatically under the standard API route, for example `/api/<publisher>/<group>/<version>/<entitySetName>`.
* In contrast to SOAP or OData pages and queries, an API page is not usually published from the **Web Services** page. You do not need an extra web service registration for a custom API page.
* So the practical flow is: create the API page in AL, set properties such as `APIPublisher`, `APIGroup`, `APIVersion`, `EntityName`, and `EntitySetName`, publish the extension, and then call the endpoint through the API URL.
* Access still depends on the environment URL, authentication, permissions, and whether the extension containing that API page is installed in the target tenant.

How to check which API pages are available in a given Business Central environment:

* For standard Microsoft APIs, the fastest check is to call the metadata endpoint, for example `/api/v2.0/$metadata`. The EDMX document shows the entity sets exposed in that API version.
* For a custom API namespace, call `/api/<publisher>/<group>/<version>/$metadata`. After an API page is deployed, Business Central exposes its `$metadata`, so you can see which entity sets are available under that publisher, group, and version.
* For custom APIs you can also call `/api/<publisher>/<group>/<version>/entityDefinitions`. This is useful for discovery because it returns entity definitions generated from properties such as `EntityCaption` and `EntitySetCaption`.
* There is usually no single Business Central client page that lists all custom API pages across all installed extensions the same way the **Web Services** page lists SOAP and OData objects. In practice, discovery is done through `$metadata`, `entityDefinitions`, or the AL source and extension documentation.
* If an endpoint is missing, check whether the extension is installed in that environment and whether the caller has valid authentication and permissions.
---

### 6. Idempotency

Idempotency is a standard API concept and a common integration topic.

Meaning:

* repeating the same request should not create additional unintended side effects

Typical understanding:

* `GET` should be idempotent
* `DELETE` is usually idempotent
* `POST` is usually not idempotent

Why it matters:

* clients retry requests
* networks fail
* middleware may resend after timeouts

If the operation is not designed carefully, retries can create duplicates.

---

### 7. API page vs regular page exposed as service

This comparison is very important.

#### API page

* integration-oriented
* versioned
* clearer external contract
* preferred for external consumers

#### Regular page exposed as service

* UI-oriented
* shape may reflect user interface design
* usually less stable as an integration contract

So for long-term integrations:

* API page is usually the correct answer

---

### 8. Typical developer scenario

Suppose an external webshop must create and update customers in Business Central.

A good BC-side design usually looks like this:

1. create an API page for the customer entity
2. expose only fields needed externally
3. use a stable version such as `v1.0`
4. avoid tying the contract to UI-only page behavior

This is better than exposing a random list page and hoping it behaves like a proper API.

---

### 9. Most important rules and practices

* Prefer API pages for external integrations.
* Treat API design as a contract, not just data exposure.
* Keep names stable and predictable.
* Use versioning deliberately.
* Avoid exposing internal or UI-only design details.
* Think about filtering, paging, and retry behavior.

---

### 10. Common pitfalls

#### Pitfall 1

Using a regular page as if it were a well-designed REST API

* it may work technically
* but it is often the wrong long-term contract

#### Pitfall 2

Changing field names or behavior in an existing API version

* this can break external consumers

#### Pitfall 3

Ignoring idempotency

* retried calls can create duplicates or inconsistent state

#### Pitfall 4

Thinking REST in BC means “any page exposed over HTTP”

* the integration-safe answer is usually an API page

---

## Exam summary

Remember:

* REST is a resource-oriented HTTP architecture.
* `GET`, `POST`, `PATCH`, `PUT`, and `DELETE` have distinct meanings.
* In Business Central, API pages are the preferred way to expose a REST-style contract.
* Versioning matters because external consumers depend on stable endpoint behavior.
* API pages are usually a better integration choice than exposing regular UI pages.
---

## 3. OData
### 1. What is OData

OData is a standard protocol for querying and manipulating data over HTTP.

In Business Central, it is used to let external clients:

* read data
* filter data
* select only required fields
* page through result sets
* sometimes expand related entities

So OData is not just “HTTP with JSON”. It is a **standardized query protocol**.

OData is not limited to one direction.

If Business Central exposes an OData endpoint, external systems can read or write data in BC through that endpoint.

If Business Central calls another system's OData endpoint, then BC is the client and sends OData requests outward.
---

### 2. OData in Business Central

Business Central supports OData V4.

In practice, OData can be used with:

* pages
* queries
* APIs

Here, `APIs` means Business Central API endpoints, especially standard APIs and custom APIs built with `API pages`.

So yes: in this context, `APIs` mainly means `API pages`, not regular pages exposed as OData web services.

`Standard APIs` are the API endpoints Microsoft provides out of the box in Business Central for common entities such as customers, vendors, items, and sales documents.

`Custom APIs` are API endpoints created in an extension for project-specific integration needs. In practice, this usually means objects with `PageType = API` implemented in that extension.


But these options should not be treated as equivalent.

Architecturally:

* page-based OData is more UI-oriented
* query-based OData is strong for read-only data sets
* API pages are usually better for stable integration contracts

---

### 3. Most important OData query options

You should recognize these:

* `$filter`
* `$select`
* `$orderby`
* `$top`
* `$skip`
* `$expand`

Meaning:

* `$filter` = restrict rows
* `$select` = choose returned fields
* `$orderby` = sort result
* `$top` = take first N rows
* `$skip` = skip first N rows
* `$expand` = include related data

These are common exam items because they define what makes OData different from a basic custom endpoint.

Examples:

* `$filter` -> `.../customers?$filter=city eq 'Warsaw'`
* `$select` -> `.../customers?$select=id,displayName,city`
* `$orderby` -> `.../customers?$orderby=displayName asc`
* `$top` -> `.../customers?$top=10`
* `$skip` -> `.../customers?$skip=10`
* `$expand` -> `.../salesOrders?$expand=salesOrderLines`

You can also combine them, for example:

`.../customers?$filter=blocked eq false&$select=id,displayName&$orderby=displayName&$top=20`

---

### 4. Page-based OData

You can expose a page via OData.

This is technically useful, but there is an important limitation:

* a page is a UI object first

That means:

* the shape of the exposed data can reflect UI design
* the contract is not always ideal for long-term integration
* changes to the page can affect the exposed service surface

So page-based OData can work, but it is not always the best integration design.

Historically, a page could be exposed as:

* `OData`
* `SOAP`

But for modern integrations, `SOAP` is deprecated and `OData` or `API pages` are the preferred options.
---

### 5. Query-based OData

A query object is often better when you need:

* read-only data
* joined data from multiple tables
* aggregated data
* reporting/integration output

This is a more data-oriented design than exposing a UI page.

So if an external system needs:

* a flat reporting feed
* combined data from several tables
* optimized reads

then a query object is often a strong choice.

---

### 6. API pages and OData

Business Central APIs also use OData conventions.

This is why people sometimes confuse:

* “OData”
* “REST API”

The safe understanding is:

* API pages in BC are built on OData conventions
* but API pages are a more deliberate integration contract than simply exposing a random page

So for external application integrations:

* API pages are usually the preferred answer

---

### 7. Typical developer scenario

Suppose an external reporting tool needs:

* customer number
* customer name
* salesperson code
* balance summary

If the data must be read-only and optimized, a good approach is often:

* query object + OData exposure

If the requirement is a long-term external entity API with stable versioning:

* API page is usually better

What you do in practice:

For `query object + OData exposure`:

1. Create a `query` object that returns exactly the fields the consumer needs.
2. Deploy/publish the extension that contains the query.
3. Open the `Web Services` page in Business Central.
4. Add a new web service line for the query.
5. Set the object type to `Query`, choose the object ID, and mark it as published.
6. Use the generated `OData V4 URL` from the `Web Services` page.
7. Call that endpoint from the external system, optionally with OData query options such as `$filter`, `$select`, or `$top`.

For `API page`:

1. Create a page object with `PageType = API`.
2. Define the API metadata, especially `APIPublisher`, `APIGroup`, `APIVersion`, `EntityName`, and `EntitySetName`.
3. Define the fields and structure that make up the integration contract.
4. Deploy/publish the extension that contains the API page.
5. Use the API endpoint URL that is based on the publisher, group, version, and entity set.
6. Consume that endpoint from the external system as the stable API surface.

Important difference:

* a `query` must be exposed through the `Web Services` page
* an `API page` is designed as an API object in AL and is consumed through the API endpoint pattern rather than by publishing it as a normal page/query web service

---

### 8. Most important rules and practices

* Know that Business Central supports OData V4.
* Use page OData carefully because pages are UI-oriented.
* Use query objects for read-only joined/aggregated datasets.
* Use API pages when you need a stable integration contract.
* Treat OData as a protocol with query semantics, not just “generic REST”.

---

### 9. Common pitfalls

#### Pitfall 1

Treating OData as exactly the same thing as a custom REST API

* OData has its own standard query language and behavior

#### Pitfall 2

Using a page as the integration model without considering that it is designed for UI first

#### Pitfall 3

Using the wrong object type for the scenario

* query object is better for read-only joined data
* API page is better for stable entity contract

#### Pitfall 4

Thinking OData is only about “exposing data”

* in practice, the object choice behind the OData endpoint matters a lot

---

## Exam summary

Remember:

* OData is a standard protocol for querying/manipulating data over HTTP.
* Business Central supports OData V4.
* Important query options include `$filter`, `$select`, `$orderby`, `$top`, `$skip`, and `$expand`.
* Page-based OData is often more UI-oriented.
* Query objects are strong for read-only joined datasets.
* API pages are usually preferred for stable external integrations.

### REST API vs OData vs SOAP

These terms are related, but they are not the same.

`REST` means `Representational State Transfer`. It is an architectural style for designing web APIs around resources, standard HTTP methods, stateless communication, and predictable URLs.

`OData` is a protocol standard built on top of HTTP. It adds defined query semantics such as `$filter`, `$select`, `$orderby`, and `$expand`.

`SOAP` is a different web service protocol based on XML messages and WSDL contracts.

So the categories are not perfectly parallel:

* `REST` = architectural style
* `OData` = concrete protocol
* `SOAP` = concrete protocol

In practice, OData endpoints are often REST-like because they use HTTP resources and verbs, but `OData` is more specific than plain `REST`.

Practical difference:

* `REST` focuses on resource-oriented API design
* `OData` focuses on standardized data access and query capabilities
* `SOAP` focuses on formal XML-based service contracts

In Business Central:

* `API pages` and `API queries` are the main way to build modern resource-oriented APIs
* published `pages` and `queries` exposed through `OData V4` are useful when query semantics matter
* `SOAP` is legacy and should generally be avoided for new integrations

Object mapping in Business Central:

* modern BC API surface -> standard Microsoft APIs, `API pages`, `API queries`
* `OData` -> published `Page`, `Query`, and in some cases `Codeunit` actions
* `SOAP` -> published `Page` or `Codeunit`

If you want to expose a `codeunit` as a web service, the answer depends on how you expose it:

* traditionally, a published `codeunit` uses `SOAP`
* in newer Business Central versions, a `codeunit` can also be exposed through `OData V4` as an `unbound action`

Important distinction:

* `codeunit` is not the normal way to build a resource-oriented API
* for modern entity-style APIs, use `API pages` or `API queries`
* use `codeunit` mainly when you need to expose an operation/action rather than an entity resource

How to expose a `codeunit` function through `OData V4`:

1. Create a `codeunit` with the procedure you want to expose.
2. Publish the extension.
3. Open the `Web Services` page in Business Central.
4. Add a new line with `Object Type = Codeunit`, choose the object ID, and set `Published = true`.
5. Use the service name from that page.
6. Call the procedure with `HTTP POST` using the pattern:

`/ODataV4/<ServiceName>_<ProcedureName>?company=<CompanyName>`

7. Send the input parameters in the JSON body. The JSON property names must match the AL parameter names.

Example AL code:

```al
codeunit 50100 "Math Operations"
{
    procedure DoubleNumber(InputValue: Integer): Integer
    begin
        exit(InputValue * 2);
    end;
}
```

If this codeunit is published with service name `MathOps`, the OData call looks like this:

```http
POST /ODataV4/MathOps_DoubleNumber?company=CRONUS%20USA%20Inc.
Content-Type: application/json

{
  "InputValue": 21
}
```

Example response:

```json
{
  "@odata.context": ".../$metadata#Edm.Int32",
  "value": 42
}
```

This is an `unbound action`, because the call is not tied to a specific entity instance such as one customer or one sales order.
---

## 4. Permission Set
### 1. What is a Permission Set

A `permissionset` in AL is an object used to define a **set of permissions** for data and application objects. That set can then be assigned to a user or group. In AL, you can also extend an existing set by using `permissionsetextension`.

Key distinction:

* **Permission Set** = full permission set definition
* **Permission Set Extension** = extends an existing set; changes are **additive** (they only add permissions)

---

### 2. What a Permission Set looks like in AL

Example:

```al
permissionset 50100 MyPermSet
{
    Assignable = true;
    Caption = 'My Permission Set';

    Permissions =
        tabledata Customer = R,
        tabledata "Sales Header" = RIMD,
        page "Customer Card" = X,
        codeunit "My Mgt." = X;
}
```

Meaning:

* `tabledata` → permissions to **table data**
* `page`, `report`, `codeunit`, `query`, `xmlport`, `table` → usually `X` (execute / access to the object)

---

### 3. Table permissions — the most important part

For `tabledata`, you can set:

* `R` = Read
* `I` = Insert
* `M` = Modify
* `D` = Delete

Example:

```al
Permissions =
    tabledata Item = R,
    tabledata "Sales Line" = RIM,
    tabledata "Purchase Header" = RIMD;
```

This applies to **records in the table**, not to the table object itself.

#### Important: table vs tabledata

This is a very common exam trap:

* `table Customer = X` → permission to the table object
* `tabledata Customer = RIMD` → permission to the data in the table

In real business scenarios, what you usually care about is `tabledata`. Data operations on tables are set on `tabledata`, while for other object types you usually use only `X`.

---

### 4. Permissions inside an AL object (Permissions property)

You can also grant required permissions **at object level**, for example in a `codeunit`, `report`, `page`, or `query`. This is done with the `Permissions` property.

Example:

```al
codeunit 50100 MyPostCodeunit
{
    Permissions = tabledata "Sales Header" = RM,
                  tabledata "Sales Line" = RM;

    procedure RunSomething()
    var
        SalesHeader: Record "Sales Header";
    begin
        SalesHeader.FindFirst();
        SalesHeader.Modify();
    end;
}
```

### What does this do?

When the user runs this object, the code can execute with the additional permissions defined on the object. This is a typical way to allow an operation even if the user does not directly have all required table permissions.

This is exactly the topic of “**permission to specific tables inside an object**”.

---

### 5. Combining permission sets

In modern AL, you can compose one permission set from other permission sets by using:

* `IncludedPermissionSets`
* `ExcludedPermissionSets`

Example:

```al
permissionset 50101 SalesRead
{
    Assignable = true;
    Permissions = tabledata Customer = R;
}

permissionset 50102 SalesPost
{
    Assignable = true;
    IncludedPermissionSets = SalesRead;

    Permissions =
        codeunit "Sales-Post" = X,
        tabledata "Sales Header" = RM,
        tabledata "Sales Line" = RM;
}
```

### How to understand this

* `IncludedPermissionSets` = include other sets
* `ExcludedPermissionSets` = subtract selected sets from the composition

This is useful when you want to:

* build small reusable roles
* avoid duplicating definitions
* separate base read-only access from posting / setup / admin access

---

### 6. Permission Set Extension

You can extend an existing permission set:

```al
permissionsetextension 50100 MyPermExt extends "D365 BASIC"
{
    Permissions =
        tabledata "My Custom Table" = RIMD,
        page "My Custom Page" = X;
}
```

Important:

* the extension **adds** permissions
* it is not meant for simply removing permissions
* so extending standard permission sets must be done carefully, because it is easy to unintentionally increase user privileges

---

### 7. Typical developer scenario

You have a custom page + custom codeunit + custom table.

You usually need:

1. a `permissionset` for the end user
2. the `Permissions` property in an object, if the code must perform operations on tables the user should not access directly
3. `page = X`, `codeunit = X`
4. `tabledata My Table = RIMD` wherever data access is required

Example layout:

```al
table 50100 "My Buffer"
{
    DataClassification = CustomerContent;
}

page 50100 "My Buffer List"
{
    PageType = List;
    SourceTable = "My Buffer";
}

codeunit 50100 "My Buffer Mgt."
{
    Permissions = tabledata "My Buffer" = RIMD;

    procedure CreateEntry()
    var
        Buf: Record "My Buffer";
    begin
        Buf.Init();
        Buf.Insert();
    end;
}

permissionset 50100 MyBufferUser
{
    Assignable = true;

    Permissions =
        tabledata "My Buffer" = R,
        page "My Buffer List" = X,
        codeunit "My Buffer Mgt." = X;
}
```

Interpretation:

* the user can read the table
* the user can run the page and codeunit
* the actual insert is done by the codeunit, because it has elevated rights through the `Permissions` property

---

### 8. Most important rules and practices

* For table records, use `tabledata`, not `table`.
* For page/report/codeunit/query/xmlport, you usually grant `X`.
* `permissionsetextension` only adds permissions.
* Composition with `IncludedPermissionSets` simplifies role maintenance.
* Permission set definitions can also be exported from the client into an extension instead of being written manually.
* Grant the minimum permissions required — especially for posting and setup objects.

---

### 9. Common pitfalls

#### Pitfall 1

`table Customer = RIMD`
This is wrong thinking. Data operations are defined on `tabledata`.

#### Pitfall 2

Adding `page = X` without `tabledata` permissions

* the page may open, but the user can still get an error when reading or writing data if table permissions are missing

#### Pitfall 3

Overusing the `Permissions` property in codeunits

* it is easy to create “hidden privilege elevation”
* for the exam and in practice, you must understand that an object may perform actions with broader rights than the user has directly

#### Pitfall 4

Extending a standard permission set

* it works additively
* it may grant too much access to all users who already have that permission set

---

## Exam summary

Remember:

* `permissionset` = defines a set of permissions
* `permissionsetextension` = extends an existing set, **additive**
* `tabledata` = permissions to table records: `RIMD`
* `page/report/codeunit/query/xmlport/table` = usually `X`
* `Permissions` property in an object = the object can run with additional rights to specified tables/objects
* `IncludedPermissionSets` = combine permission sets
* most common trap: confusing `table` with `tabledata`
---

## 5. Single-tenant vs Multi-tenant Architecture
### 1. What single-tenant and multi-tenant mean

Tenant architecture describes how:

* application code is deployed
* infrastructure is shared or isolated
* tenant/customer data is separated

This matters in Business Central because the hosting model affects how you design extensions, upgrades, integrations, and support processes.

---

### 2. Single-tenant architecture

In a single-tenant model:

* one customer/tenant is associated with the deployed application environment
* the environment is dedicated to that tenant
* customization can be more customer-specific
* infrastructure assumptions can be more tailored

This is more typical in:

* on-prem deployments
* highly customer-specific hosting scenarios

How to think about it:

* one tenant gets its own environment
* there is less pressure to design everything around large-scale shared service constraints

---

### 3. Multi-tenant architecture

In a multi-tenant model:

* multiple tenants share the same application/runtime infrastructure
* tenant data is isolated
* the service/platform layer is shared

This is the standard model for:

* Business Central online

So the safest exam answer is:

* Business Central online is multi-tenant

More concrete explanation:

`Tenant` means one customer data boundary.

In Business Central terms, one tenant holds the business data for one customer, and that tenant can contain one or more companies.

The real difference is this:

* `single-tenant` = one customer gets its own application environment and its own data storage
* `multi-tenant` = many customers use the same application environment, but each customer has separate data

What is shared in `multi-tenant`:

* application code
* service/runtime layer
* platform operations such as deployment and updates

What is not shared:

* business data of each tenant
* company records inside a tenant
* tenant-specific configuration and extension installation state

Simple cloud example:

* Microsoft runs one Business Central online service cluster
* the same BC application/runtime is used for many customers
* Customer A has Tenant A with its own companies and data
* Customer B has Tenant B with its own companies and data
* both customers use the same platform, but they do not see each other's data

So you can think about it like this:

* `single-tenant` = one app environment for one customer
* `multi-tenant` = one shared app platform serving many isolated customers

In classic on-prem multitenant architecture, the shared part is typically:

* one Business Central Server instance
* one application database

And each tenant has:

* its own tenant database with business data

This is why multitenancy makes centralized maintenance easier: update the shared application once, while keeping customer data isolated per tenant.

---

### 4. Why this matters for a developer

In a multi-tenant SaaS model, you should not assume:

* direct server customization
* direct database access patterns outside supported APIs
* customer-specific infrastructure hacks
* unsupported changes to the base application

Instead, you should think in terms of:

* extensions
* events
* APIs
* upgrade-safe design
* telemetry

That is the real practical meaning of the topic.

---

### 5. Practical consequences in Business Central

Multi-tenant architecture pushes you toward:

* **extension-safe customization**
  because the same service must support many tenants consistently

* **repeatable upgrades**
  because version transitions happen in a managed cloud service

* **strong isolation**
  because one tenant must not affect another

* **supported integration patterns**
  such as API pages, `HttpClient`, OData, and Entra-based authentication

* **supportability via telemetry**
  because low-level infrastructure access is more limited

---

### 6. Typical developer scenario

Suppose you build an app for Business Central online.

The correct architectural mindset is:

1. the app should install in many different tenants
2. it should not rely on one customer's infrastructure
3. it should upgrade cleanly across versions
4. it should use supported extension patterns only

This is what multi-tenant-safe design means in practice.

---

### 7. Most important rules and practices

* Business Central online is multi-tenant.
* Prefer extensions over direct modification thinking.
* Build upgrade-safe and supportable solutions.
* Do not rely on direct database/server assumptions in SaaS.
* Use APIs, events, and telemetry as standard extension patterns.

---

### 8. Common pitfalls

#### Pitfall 1

Thinking SaaS is just on-prem hosted somewhere else

* the service model and extension constraints are different

#### Pitfall 2

Assuming direct infrastructure control in Business Central online

* multi-tenant SaaS does not work like that

#### Pitfall 3

Ignoring upgrade and isolation concerns

* these are central requirements of a managed service platform

---

## Exam summary

Remember:

* Single-tenant means one tenant/customer per dedicated environment.
* Multi-tenant means shared platform/runtime with isolated tenant data.
* Business Central online uses a multi-tenant model.
* Multi-tenant architecture pushes developers toward extensions, APIs, events, telemetry, and upgrade-safe design.

---

## 6. Telemetry
### 1. What telemetry is

Telemetry is structured runtime information emitted by the platform or by your extension so that you can understand what is happening in real environments.

Telemetry helps answer questions such as:

* which feature is used most
* where integrations fail
* which operations are slow
* what sequence of actions led to an error
* how often a specific business process runs

So telemetry is not just “write a message somewhere”. It is **queryable operational data**.

---

### 2. Why telemetry matters in Business Central

In Business Central online, you often do not troubleshoot production problems the same way as in classic on-prem systems.

That makes telemetry very important for:

* production support
* troubleshooting
* performance analysis
* usage analysis
* proactive monitoring

For a Business Central developer, telemetry is part of building a supportable extension, not an optional add-on.

---

### 3. Main telemetry layers in BC

There are several telemetry layers:

* platform telemetry from Business Central itself
* extension/publisher telemetry
* custom telemetry emitted from AL code

What they mean:

* `platform telemetry` = signals emitted by the Business Central platform/environment itself
* `extension/publisher telemetry` = signals automatically emitted for a specific app/extension when that extension is involved
* `custom telemetry` = signals that you explicitly log from AL code

More detail:

`Platform telemetry`

This is environment-level telemetry. It describes what is happening in the BC service as a whole, for example:

* incoming web service calls
* performance issues
* errors
* job queue execution
* report usage
* authentication and environment events

This layer helps admins and operators monitor the health and behavior of the environment.

`Extension/publisher telemetry`

This is app-level telemetry for one specific extension publisher. The platform emits it automatically when the activity is related to that extension, for example:

* users opening pages from the extension
* errors raised from extension code
* performance/resource usage caused by the extension
* API calls or report execution related to the extension

This layer helps the extension publisher understand how their app behaves across installed environments.

`Custom telemetry`

This is developer-defined telemetry that you emit yourself from AL, for example by using `Session.LogMessage(...)` or the feature telemetry module.

You use it to log business-specific events such as:

* integration started
* validation failed
* document posted
* external API returned an error

This layer helps you track exactly the business events that the standard platform does not log automatically.

Main difference:

* `platform telemetry` = broad environment/service monitoring
* `extension telemetry` = automatic monitoring of one specific app/extension
* `custom telemetry` = fully intentional messages that you design yourself

So the difference is both in `who emits it` and `what it describes`:

* platform emits platform telemetry about the environment
* platform emits extension telemetry in the context of one extension
* your AL code emits custom telemetry about your own business logic

Where you check telemetry:

Business Central telemetry is typically viewed in `Azure Application Insights`.

So you do not usually inspect it inside the normal BC UI. Instead, you open the Azure resource that receives the telemetry and analyze it there, for example with:

* Logs
* queries
* dashboards
* alerts

Who can see it depends on where the telemetry is sent:

* `environment/platform telemetry` is visible to whoever has access to the `Application Insights` resource configured for that BC environment
* `extension telemetry` is visible to whoever has access to the `Application Insights` resource configured in that extension's `app.json`
* `custom telemetry` follows the same rule as its telemetry scope and destination

Typical ownership model:

* customer/tenant admin or partner can see environment telemetry if they configured the environment to send telemetry to their own Application Insights resource
* extension publisher can see extension telemetry if the extension sends data to the publisher's own Application Insights resource

So the important point is:

* visibility is not determined only by "tenant ownership"
* visibility is determined by `which Application Insights resource receives the data` and `who has Azure access to that resource`

For custom telemetry from AL, the scope matters:

* `TelemetryScope::ExtensionPublisher` -> sent to the extension publisher's telemetry account
* `TelemetryScope::All` -> can be sent to both the extension publisher's and the partner/environment telemetry account

If the extension owner/publisher puts their own `Application Insights` connection string in `app.json`, then extension telemetry is sent to that publisher-owned Azure resource.

That means:

* the publisher can see the telemetry if they have access to that Azure resource
* the customer using the extension does not automatically see that telemetry

The customer would only see it if:

* they are also granted access to that same `Application Insights` resource, or
* the telemetry is also emitted to the customer's/partner's environment telemetry destination, for example by using `TelemetryScope::All` for custom telemetry

So by default, `app.json` extension telemetry is mainly for the extension publisher, not automatically for the end customer.

Example log types:

`Platform telemetry` examples:

* a long-running report execution
* a failed web service call
* a job queue entry that ended with an error
* an authentication failure

`Extension telemetry` examples:

* a page from your extension was opened
* an error was raised inside your extension code
* a slow operation was caused by objects from your extension
* users are actively using a report, page, or API from your extension

`Custom telemetry` examples:

* `"ImportCustomersStarted"`
* `"ImportCustomersFinished"`
* `"PaymentSyncFailed"`
* `"SalesOrderPostedFromMobileApp"`

The key difference is:

* platform and extension telemetry are mostly emitted automatically by the platform
* custom telemetry is named and triggered explicitly by your AL code
---

### 4. app.json setting

For extension telemetry, the manifest can include:

* `applicationInsightsConnectionString`

This is the modern `app.json` property to remember.

How to set it:

1. Create or choose an `Azure Application Insights` resource.
2. Copy its full connection string from Azure.
3. Add it to `app.json`.
4. Build and publish the extension.

Example:

```json
{
  "id": "11111111-1111-1111-1111-111111111111",
  "name": "My Extension",
  "publisher": "My Company",
  "version": "1.0.0.0",
  "runtime": "12.0",
  "applicationInsightsConnectionString": "InstrumentationKey=...;IngestionEndpoint=https://...;LiveEndpoint=https://..."
}
```

What it does:

* it tells Business Central where to send telemetry related to this extension
* after the extension is installed and used, telemetry events connected to that extension are written to that `Application Insights` resource
* this can include usage, errors, performance signals, and custom telemetry emitted from AL with the appropriate scope

Important:

* this setting is for `extension/app telemetry`, not the whole environment telemetry
* the modern property is `applicationInsightsConnectionString`
* older `applicationInsightsKey` is legacy and should only matter for older runtime scenarios

---

### 5. Session.LogMessage

`Session.LogMessage(...)` is the main AL API for custom telemetry.

You use it to log:

* business milestones
* integration steps
* technical diagnostics
* feature usage signals

This is the method you should think of first when the exam asks how to emit custom telemetry from AL.

---

### 6. Main parameters of Session.LogMessage

Important parameters:

* `EventId` = stable technical identifier
* `Message` = readable text
* `Verbosity` = noise/severity level
* `DataClassification` = sensitivity classification
* `TelemetryScope` = where the event is emitted
* dimensions = extra filtering/grouping values for KQL

Typical values and usage:

`EventId`

* type: `Text`
* example values: `CUS-IMPORT-001`, `PAYMENTSYNC-ERROR-001`, `MYAPP0001`
* use it as a stable identifier for one event type
* do not generate random IDs per call, because then filtering and trend analysis become useless

`Message`

* type: `Text`
* should be human-readable
* use it to explain what happened, for example: `"Customer import started"` or `"Payment synchronization failed"`
* keep it readable, but avoid putting sensitive business data directly into the message

`Verbosity`

Possible values:

* `Critical` -> severe failure or abnormal termination
* `Error` -> important technical/business failure
* `Warning` -> suspicious or degraded situation, but processing may continue
* `Normal` -> important informational business event
* `Verbose` -> detailed troubleshooting/diagnostic traces

`DataClassification`

Common values:

* `SystemMetadata` -> safest default for technical telemetry such as status, process step, duration, counters
* `OrganizationIdentifiableInformation` -> when the message/dimensions identify a company or organization
* `AccountData` -> when data relates to an account or commercial relationship
* `CustomerContent` -> when the log includes business document or transactional content
* `EndUserIdentifiableInformation` -> when the log includes directly identifiable user/person data
* `EndUserPseudonymousIdentifiers` -> when the value identifies a user indirectly, for example a technical user ID
* `ToBeClassified` -> avoid in finished production code; it means classification is still unresolved

`TelemetryScope`

* `ExtensionPublisher` -> send only to the extension publisher telemetry destination
* `All` -> send to both the extension publisher and the environment/partner telemetry destination

`dimensions`

* type: usually `Dictionary of [Text, Text]` or named dimension pairs in overloads
* examples: `DocumentType=SalesOrder`, `IntegrationName=Shopify`, `Result=Failed`
* use dimensions for filtering, grouping, and KQL analysis
* keep dimensions short, structured, and consistent across events
---

### 7. TelemetryScope

Important values:

* `ExtensionPublisher`
* `All`

The practical point is:

* scope affects where the telemetry is emitted and who can analyze it in the relevant telemetry scope

What this means in practice:

`TelemetryScope::ExtensionPublisher`

Use this when the event is mainly for the app owner/publisher, for example:

* extension diagnostics
* extension usage analytics
* extension-specific failures that the publisher should investigate

Result:

* telemetry goes to the publisher's `Application Insights` resource configured in `app.json`
* this is the usual default choice for extension-owned telemetry

`TelemetryScope::All`

Use this when both the publisher and the customer/partner operating the environment should be able to analyze the event, for example:

* important integration failures
* operational warnings that affect tenant support
* events that are useful both for product improvement and for environment operations

Result:

* telemetry goes to both destinations:
* the extension publisher telemetry destination
* the partner/environment telemetry destination

Simple rule:

* choose `ExtensionPublisher` when the event is mainly about understanding your app
* choose `All` when the event is also operationally important for the environment owner or support team

---

### 8. Why EventId matters so much

Poor telemetry design often means:

* random event IDs
* changing IDs between versions
* free-text messages with no stable structure

That makes KQL queries hard to maintain and compare over time.

A good `EventId` should:

* remain stable
* identify an event type
* not be a one-off free-form message

Example strategy:

* `MYEXT-0001` = sync started
* `MYEXT-0002` = sync succeeded
* `MYEXT-0003` = sync failed

---

### 9. Data classification and privacy

Telemetry can become a security or privacy problem if designed badly.

Bad practice:

* logging secrets
* logging access tokens
* logging full payloads unnecessarily
* logging personal/customer data carelessly

---

### 10. Typical developer scenario

Suppose your extension synchronizes customers to an external CRM.

Useful telemetry can log:

1. sync started
2. sync completed
3. sync failed
4. target system
5. customer number or business key if appropriate
6. status code in failure cases

Example:

```al
Session.LogMessage(
  'MYEXT-0001',
  'Customer sync completed',
  Verbosity::Normal,
  DataClassification::SystemMetadata,
  TelemetryScope::ExtensionPublisher,
  'CustomerNo', Customer."No.");
```

Interpretation:

* the event has a stable ID
* it contains readable text
* it also contains a filterable dimension

---

### 11. Most important rules and practices

* Use `Session.LogMessage` for custom telemetry.
* Keep event IDs stable across versions.
* Log at meaningful business or technical boundaries.
* Add dimensions that help in KQL.
* Do not log secrets or tokens.
* Use telemetry to improve supportability, not to replace business logic.

---

### 12. Common pitfalls

#### Pitfall 1

Using inconsistent or random event IDs

* telemetry becomes hard to query and compare

#### Pitfall 2

Logging sensitive information carelessly

* this creates privacy and security risk

#### Pitfall 3

Emitting only free-text messages without useful dimensions

* KQL analysis becomes weaker

#### Pitfall 4

Treating telemetry as optional in integration-heavy extensions

* in real support scenarios, telemetry is often one of the main diagnostic tools

---

## Exam summary

Remember:

* Telemetry is structured runtime information for diagnostics, usage analysis, and support.
* `Session.LogMessage` is the key AL API for custom telemetry.
* `applicationInsightsConnectionString` in `app.json` enables publisher telemetry scenarios.
* `EventId`, `Verbosity`, `DataClassification`, `TelemetryScope`, and dimensions all matter.
* Stable event IDs and privacy-aware logging are essential.
---

## 7. Upgrade Codeunit
### 1. What an upgrade codeunit is

An upgrade codeunit is a codeunit with:

```al
Subtype = Upgrade;
```

It is used when a new version of an extension changes schema or data and tenant data must be migrated safely to the new model.

In other words:

* publishing a new app version is not enough if the data itself must also change

---

### 2. Why upgrade codeunits exist

You need upgrade logic when:

* fields are replaced or moved
* tables are restructured
* old values must be transformed
* setup data changes shape
* a new version expects different data semantics

Without upgrade logic, the extension might publish, but the tenant data may still not match what the new version expects.

---

### 3. Important triggers

You should know these trigger families:

* `OnCheckPreconditionsPerCompany`
* `OnUpgradePerCompany`
* `OnValidateUpgradePerCompany`
* database-level variants such as `OnUpgradePerDatabase`
---

### 4. Meaning of the triggers

#### OnCheckPreconditions...

Verify whether the upgrade is allowed to proceed.

Examples:

* required source data exists
* the current data state is compatible with the upgrade path

#### OnUpgrade...

Perform the actual migration.

Examples:

* copy values
* create replacement records
* transform old formats into new ones

#### OnValidateUpgrade...

Check whether the migration result is correct.

Examples:

* required new records exist
* migrated values are valid
* counts and relationships match expectations

---

### 5. Per-company vs per-database

#### Per-company

Use for data that exists in company context.

Examples:

* setup per company
* customer/vendor/document data

#### Per-database

Use for logic that should run once for the whole database.

Examples:

* app-wide checks
* one-time migration coordination
* cross-company assumptions

So not all upgrade code belongs in company scope.

Practical examples:

`Per-company` example:

You added a new field to a company-specific setup table and want to populate it for each company separately.

```al
codeunit 50110 "My App Upgrade"
{
  Subtype = Upgrade;

  trigger OnUpgradePerCompany()
  begin
    UpgradeCompanySetup();
  end;

  local procedure UpgradeCompanySetup()
  var
    SalesSetup: Record "Sales & Receivables Setup";
  begin
    if SalesSetup.Get() then begin
      if SalesSetup."My New Code" = '' then begin
        SalesSetup."My New Code" := 'DEFAULT';
        SalesSetup.Modify();
      end;
    end;
  end;
}
```

Why `Per-company` here:

* `Sales & Receivables Setup` is company data
* each company can need its own migrated value

`Per-database` example:

You want to perform one global check or initialize one shared upgrade step only once for the whole tenant/database.

```al
codeunit 50111 "My App Upgrade Global"
{
  Subtype = Upgrade;

  trigger OnUpgradePerDatabase()
  begin
    EnsureUpgradePrerequisites();
  end;

  local procedure EnsureUpgradePrerequisites()
  var
    AllObjWithCaption: Record AllObjWithCaption;
  begin
    if not AllObjWithCaption.Get(AllObjWithCaption."Object Type"::Table, Database::Customer) then
      Error('Required table Customer was not found before upgrade.');
  end;
}
```

Why `Per-database` here:

* the check is global
* it should run once, not once per company

Simple rule:

* if the data lives inside each company, use `OnUpgradePerCompany()`
* if the logic is global for the whole tenant/database, use `OnUpgradePerDatabase()`
---

### 6. ModuleInfo

`ModuleInfo` provides runtime metadata about the app/module in the tenant context.

Important values:

* `AppVersion`
* `DataVersion`

This is one of the most exam-relevant parts of the upgrade topic.

What it is for:

`ModuleInfo` lets your AL code inspect metadata about the current extension/app at runtime.

In upgrade scenarios, this is especially useful because you often need to know:

* which app version is being installed/upgraded to
* which data version the tenant currently has
* whether a migration should run
* whether an upgrade path is supported

Typical uses:

* compare `AppVersion` and `DataVersion`
* run migration logic only for specific old versions
* block unsupported upgrade paths
* log diagnostic information during install/upgrade

Example 1: read current module info

```al
var
  MyModuleInfo: ModuleInfo;
begin
  NavApp.GetCurrentModuleInfo(MyModuleInfo);
end;
```

Example 2: allow upgrade only from a supported old version

```al
trigger OnCheckPreconditionsPerDatabase()
var
  MyModuleInfo: ModuleInfo;
begin
  NavApp.GetCurrentModuleInfo(MyModuleInfo);

  if MyModuleInfo.DataVersion() < Version.Create(2, 0, 0, 0) then
    Error('Direct upgrade from versions lower than 2.0.0.0 is not supported.');
end;
```

Example 3: run migration only when data really comes from an older version

```al
trigger OnUpgradePerDatabase()
var
  MyModuleInfo: ModuleInfo;
begin
  NavApp.GetCurrentModuleInfo(MyModuleInfo);

  if MyModuleInfo.DataVersion() < Version.Create(3, 0, 0, 0) then
    MigrateLegacyData();
end;
```

Simple intuition:

* `AppVersion` tells you what version of the app package is now in play
* `DataVersion` tells you what version the tenant data currently reflects

That is why `ModuleInfo` is so important in upgrades: it helps you decide what must still be migrated.

---

### 7. DataVersion vs AppVersion

#### AppVersion

* the package version currently being installed or upgraded to

#### DataVersion

* the version of the app data that was last successfully installed or upgraded to

Important consequence:

* `DataVersion` does **not** come from `app.json`
* it is read from `ModuleInfo`

What values can they have:

Both `AppVersion` and `DataVersion` are version values, for example:

* `1.0.0.0`
* `2.3.0.0`
* `5.1.12.0`

So they are not free text labels. They represent application version numbers.

How to think about `AppVersion`:

* it is the version of the extension package currently being installed or upgraded to
* in practice, this usually matches the version from the new `app.json`

Example usage of `AppVersion`:

* log which package version is currently being deployed
* branch logic depending on the new target version
* verify that the expected package version is now active

Example situation:

* old installed data is `2.0.0.0`
* you deploy extension package `3.0.0.0`
* `AppVersion = 3.0.0.0`

How to think about `DataVersion`:

* it is the version that the tenant data was last successfully upgraded to
* it tells you the starting point of the current upgrade

Example usage of `DataVersion`:

* decide whether a migration step must run
* detect upgrades from very old versions
* block unsupported upgrade jumps

Example situation:

* tenant data still reflects version `2.0.0.0`
* new package being installed is `3.0.0.0`
* `DataVersion = 2.0.0.0`
* `AppVersion = 3.0.0.0`

That is the classic upgrade case:

* `AppVersion` = where the app is going
* `DataVersion` = where the tenant data is coming from

So in real upgrade logic:

* use `AppVersion` when you care about the new target package version
* use `DataVersion` when you care about what migrations are still required

---

### 8. ModuleDependencyInfo

`ModuleDependencyInfo` is useful when the upgrade path depends on installed dependencies.

Typical scenarios:

* checking whether another app is installed
* checking dependency versions
* choosing a migration path based on dependency state

So it is app/module metadata, not business data.

Example:

Suppose your extension depends on another app that changed its data model in version `3.0.0.0`.

During upgrade, you want to choose the correct migration logic:

* if dependency version is lower than `3.0.0.0`, use the old mapping
* if dependency version is `3.0.0.0` or higher, use the new mapping

Example AL idea:

```al
local procedure CheckDependencyVersion()
var
  MyModuleInfo: ModuleInfo;
  DependencyInfo: ModuleDependencyInfo;
begin
  NavApp.GetCurrentModuleInfo(MyModuleInfo);

  foreach DependencyInfo in MyModuleInfo.Dependencies() do
    if DependencyInfo.Name() = 'Base Integration App' then
      if DependencyInfo.AppVersion() < Version.Create(3, 0, 0, 0) then
        MigrateUsingOldDependencyModel()
      else
        MigrateUsingNewDependencyModel();
end;
```

What this example shows:

* you inspect dependencies of the current module
* you find the relevant dependency
* you choose the upgrade path based on the dependency version

---

### 9. SessionInformation

`SessionInformation` is useful for runtime/session diagnostics during upgrade execution.

It can support:

* diagnostics
* performance observation
* troubleshooting

It is supportive metadata, not the actual migration mechanism.

Main methods and returned values:

* `SessionInformation.SqlRowsRead()` -> returns `BigInteger`
* `SessionInformation.SqlStatementsExecuted()` -> returns `BigInteger`
* `SessionInformation.Callstack()` -> returns `Text`
* `SessionInformation.AITokensUsed()` -> returns `BigInteger`

How it is used:

* compare SQL counters before and after a routine
* detect whether a change caused too many SQL statements
* log the current call stack for diagnostics
* observe AI token usage in sessions that use AI capabilities

Typical upgrade/performance usage:

* take a baseline before migration logic
* run the migration
* measure how many SQL statements or rows were consumed
* use the result for troubleshooting or regression checks

Example AL code:

```al
local procedure RunMigrationWithDiagnostics()
var
  StartSqlStatements: BigInteger;
  EndSqlStatements: BigInteger;
  StartSqlRows: BigInteger;
  EndSqlRows: BigInteger;
begin
  StartSqlStatements := SessionInformation.SqlStatementsExecuted();
  StartSqlRows := SessionInformation.SqlRowsRead();

  MigrateLegacyData();

  EndSqlStatements := SessionInformation.SqlStatementsExecuted();
  EndSqlRows := SessionInformation.SqlRowsRead();

  Session.LogMessage(
    'MYAPP-UPG-SESSIONINFO',
    StrSubstNo(
      'Migration diagnostics. SQL statements: %1, SQL rows read: %2',
      EndSqlStatements - StartSqlStatements,
      EndSqlRows - StartSqlRows),
    Verbosity::Normal,
    DataClassification::SystemMetadata,
    TelemetryScope::ExtensionPublisher);
end;
```

Example diagnostic use of call stack:

```al
local procedure LogCurrentCallstack()
begin
  Session.LogMessage(
    'MYAPP-CALLSTACK',
    SessionInformation.Callstack(),
    Verbosity::Verbose,
    DataClassification::SystemMetadata,
    TelemetryScope::ExtensionPublisher);
end;
```

Simple rule:

* use `SessionInformation` to observe what the session is doing
* do not use it as the decision source for business migration rules

---

### 10. Typical developer scenario

Suppose version 1 stores setup in one field, and version 2 replaces it with:

* a new setup table
* a new enum
* new validation logic

A proper upgrade path can be:

1. check whether the old field has valid data
2. create the new setup record
3. transform and copy the old value
4. validate the migrated result

That is exactly what an upgrade codeunit is for.

Example AL code:

```al
codeunit 50120 "My App Upgrade"
{
  Subtype = Upgrade;

  trigger OnCheckPreconditionsPerCompany()
  begin
    CheckLegacySetupData();
  end;

  trigger OnUpgradePerCompany()
  begin
    MigrateLegacySetup();
  end;

  trigger OnValidateUpgradePerCompany()
  begin
    ValidateMigratedSetup();
  end;

  local procedure CheckLegacySetupData()
  var
    LegacySetup: Record "Sales & Receivables Setup";
  begin
    if LegacySetup.Get() then
      if LegacySetup."Legacy Posting Mode" = '' then
        Error('Legacy Posting Mode must contain a value before upgrade.');
  end;

  local procedure MigrateLegacySetup()
  var
    LegacySetup: Record "Sales & Receivables Setup";
    NewSetup: Record "My App Setup";
  begin
    if not LegacySetup.Get() then
      exit;

    if not NewSetup.Get() then begin
      NewSetup.Init();
      NewSetup.Insert();
    end;

    case LegacySetup."Legacy Posting Mode" of
      'AUTO':
        NewSetup."Posting Mode" := NewSetup."Posting Mode"::Automatic;
      'MANUAL':
        NewSetup."Posting Mode" := NewSetup."Posting Mode"::Manual;
      else
        Error('Unsupported legacy posting mode: %1', LegacySetup."Legacy Posting Mode");
    end;

    NewSetup."Validation Enabled" := true;
    NewSetup.Modify();
  end;

  local procedure ValidateMigratedSetup()
  var
    NewSetup: Record "My App Setup";
  begin
    if not NewSetup.Get() then
      Error('My App Setup was not created during upgrade.');

    if NewSetup."Posting Mode" = NewSetup."Posting Mode"::" " then
      Error('Posting Mode was not migrated correctly.');
  end;
}
```

What this example shows:

* `OnCheckPreconditionsPerCompany()` verifies that old data is usable
* `OnUpgradePerCompany()` creates the new setup record and maps the old field to the new enum
* `OnValidateUpgradePerCompany()` confirms that migration produced a valid result

---

### 11. Most important rules and practices

* Use `Subtype = Upgrade` for migration code.
* Separate precondition, migration, and validation logic.
* Keep trigger bodies thin and call helper procedures.
* Guard `Get` and `Find` calls carefully.
* Avoid risky external dependencies during upgrade.
* Use `ModuleInfo` and dependency metadata deliberately.

---

### 12. Common pitfalls

#### Pitfall 1

Thinking a normal publish is enough after a schema/data change

* the app can publish while tenant data still needs migration

#### Pitfall 2

Confusing `AppVersion` with `DataVersion`

* they are related but not identical

#### Pitfall 3

Putting too much logic directly in upgrade triggers

* that makes upgrades harder to test and maintain

#### Pitfall 4

Skipping validation after migration

* data may move, but still end up incorrect logically

---

## Exam summary

Remember:

* Upgrade codeunits handle schema/data transitions between app versions.
* `Subtype = Upgrade` is required.
* `OnCheckPreconditions`, `OnUpgrade`, and `OnValidateUpgrade` have distinct roles.
* Some upgrade logic runs per company and some per database.
* `DataVersion` comes from `ModuleInfo`, not `app.json`.
* `ModuleDependencyInfo` helps with dependency-aware upgrade logic.
---

## 8. DataTransfer Object
### 1. What DataTransfer is

`DataTransfer` is an AL data type used for high-performance bulk data movement between tables.

The key idea is:

* instead of iterating through records one by one in AL
* you define a transfer between source and destination tables

That makes it especially useful in migration scenarios.

---

### 2. Why it matters

A normal migration loop often uses:

* `FindSet`
* `repeat ... until`
* `Insert`
* `Modify`

That works, but for larger data sets it can be slower and more verbose than a bulk-oriented transfer.

`DataTransfer` exists when:

* the mapping is simple
* the operation is structural
* performance matters

---

### 3. Typical scenarios

Typical use cases:

* moving rows from an old table to a new table
* copying obsolete field values into replacement fields
* setting constant values during migration
* install/upgrade data reshaping

So the main association is:

* migration and upgrade work

---

### 4. Main methods

Important methods:

* `SetTables`
* `AddFieldValue`
* `AddConstantValue`
* `AddSourceFilter`
* `AddJoin`
* `CopyRows`
* `CopyFields`

You should know both the method names and their role.

What each method does:

* `SetTables` -> defines the source table and the destination table for the transfer
* `AddFieldValue` -> maps one source field to one destination field
* `AddConstantValue` -> writes a fixed value into a destination field for every transferred row
* `AddSourceFilter` -> limits which source rows are included in the transfer
* `AddJoin` -> joins source and destination-related tables so data can be transferred based on related records
* `CopyRows` -> inserts new destination rows based on the mapping
* `CopyFields` -> updates fields in existing destination rows instead of inserting new rows

Example AL code:

```al
codeunit 50130 "My App Upgrade"
{
  Subtype = Upgrade;

  trigger OnUpgradePerCompany()
  begin
    TransferLegacyCustomerData();
  end;

  local procedure TransferLegacyCustomerData()
  var
    Dt: DataTransfer;
    LegacyCustomer: Record "Legacy Customer Buffer";
    CustomerExtra: Record "Customer Extension Buffer";
  begin
    Dt.SetTables(Database::"Legacy Customer Buffer", Database::"Customer Extension Buffer");
    Dt.AddFieldValue(LegacyCustomer.FieldNo("Customer No."), CustomerExtra.FieldNo("Customer No."));
    Dt.AddFieldValue(LegacyCustomer.FieldNo("Legacy Group Code"), CustomerExtra.FieldNo("Customer Group Code"));
    Dt.AddConstantValue(true, CustomerExtra.FieldNo("Migrated From Legacy"));
    Dt.AddSourceFilter(LegacyCustomer.FieldNo(Blocked), '=%1', false);
    Dt.CopyRows();
  end;
}
```

What this example means:

* `SetTables` says data moves from `Legacy Customer Buffer` to `Customer Extension Buffer`
* `AddFieldValue` copies matching field values
* `AddConstantValue` sets the same flag on all inserted rows
* `AddSourceFilter` transfers only non-blocked source records
* `CopyRows` inserts the new rows into the destination table

Example idea for `CopyFields`:

* use `CopyFields` when destination rows already exist and you only want to update selected fields in them

Example idea for `AddJoin`:

* use `AddJoin` when the transfer depends on related tables, for example when a legacy line table must be matched through a header or key relation before copying values

---

### 7. When to use it

Use `DataTransfer` when:

* mapping is straightforward
* performance matters
* business validation per row is limited

Avoid it when:

* each row requires complex procedural logic
* standard validations must run in a very specific way
* the migration is not mostly a structural transfer problem

In that case, a classic AL loop may still be better.

---

### 8. Typical developer scenario

Suppose version 1 uses an old staging table, and version 2 introduces a new destination table.

You need to:

1. move key and name values
2. set a `Migrated = true` flag
3. transfer only rows that are not blocked

That is a strong `DataTransfer` scenario.

Example:

```al
local procedure CopyRows()
var
  DT: DataTransfer;
  Src: Record Source;
  Dest: Record Destination;
begin
  DT.SetTables(Database::Source, Database::Destination);
  DT.AddFieldValue(Src.FieldNo("PK"), Dest.FieldNo("PK"));
  DT.AddFieldValue(Src.FieldNo("Name"), Dest.FieldNo("Name"));
  DT.AddConstantValue(true, Dest.FieldNo("Migrated"));
  DT.AddSourceFilter(Src.FieldNo(Blocked), '=%1', false);
  DT.CopyRows();
end;
```

Interpretation:

* fields are mapped structurally
* a constant value is assigned during the transfer
* the source set is filtered first

---

### 9. Most important rules and practices

* Use `DataTransfer` mainly in install/upgrade/migration logic.
* Prefer it when mapping is simple and data volume may be large.
* Use `CopyRows` when destination rows must be inserted.
* Use `CopyFields` when destination rows already exist.
* Do not assume it replaces all procedural migration patterns.

---

## Exam summary

Remember:

* `DataTransfer` is for high-performance bulk migration logic.
* It is mainly associated with install/upgrade/migration scenarios.
* Important methods include `SetTables`, `AddFieldValue`, `AddConstantValue`, `AddSourceFilter`, `AddJoin`, `CopyRows`, and `CopyFields`.
* `CopyRows` inserts/copies rows; `CopyFields` copies values into existing matched rows.
* It is much faster than record-by-record loops when the mapping is simple.
---

## 9. Debugging Types
### 1. Main debugging modes

Business Central debugging includes several distinct workflows:

* standard debugging
* attach debugging
* snapshot debugging

---

### 2. Standard debugging

This is the most common workflow in VS Code:

1. publish the extension
2. start a debug session
3. trigger the code path
4. hit breakpoints

This is best for:

* normal development
* sandbox troubleshooting
* direct developer testing

---

### 3. Attach debugging

Attach debugging means:

* you connect to a session that is already running

This is useful when:

* the business scenario starts in the BC client
* a user performs the steps manually
* the exact path is easier to debug by joining the live session

So attach debugging is about joining the process, not starting it yourself.

What you need:

* Visual Studio Code with the AL extension
* a valid `launch.json` attach configuration
* the extension already published, because `attach` does not publish it for you
* breakpoints set in the AL code
* access to the target Business Central environment

If you want to attach to another user's session, you can also need:

* `userId` or `sessionId` in the launch configuration
* permission to attach debug on behalf of another user

Debugging another user's session means that the debugger in your VS Code does not wait for your own session, but for a session started by a different user.

This is useful when:

* the issue happens only for a specific end user
* the user reproduces the problem in the BC client
* you want to debug an already running session instead of waiting for the next one

Important launch settings:

* `userId` -> identifies which user's session you want to target
* `sessionId` -> identifies the exact running session

How it works:

* if you provide only `userId`, the debugger attaches to the next matching session type for that user
* if you provide both `userId` and `sessionId`, the debugger targets that exact existing session
* if you provide neither, the debugger waits for the next matching session for your own user/context

Important restrictions:

* if `userId` is a different user than the one signed in to VS Code, your user must have the `D365 ATTACH DEBUG` permission set
* on cloud sandbox, attach is limited to the next `WebServiceClient` session
* background sessions can be attached, but background tasks cannot
* with Windows authentication, `userId` is not supported in the same way, so `sessionId` is the safer option

Example idea:

```json
{
  "name": "Attach to another user's session",
  "type": "al",
  "request": "attach",
  "environmentType": "OnPrem",
  "server": "https://bcserver:7049/BC",
  "serverInstance": "BC",
  "authentication": "UserPassword",
  "breakOnNext": "WebClient",
  "userId": "8f3d0baf-1111-2222-3333-444444444444"
}
```

If you already know the session ID, you can add:

```json
"sessionId": 12345
```

Simple rule:

* `userId` = attach to that user's next matching session
* `sessionId` = attach to that exact running session

How to start it:

1. In VS Code, add an `attach` configuration in `launch.json`.
2. Point it to the correct environment or server.
3. Set `breakOnNext` to the session type you want to catch, for example `WebClient`, `WebServiceClient`, or `Background`.
4. Publish the current extension first with `Ctrl+F5` if needed.
5. Put breakpoints in the code.
6. Start debugging with `F5`.
7. Trigger the business process in Business Central so that the matching session starts or reaches the breakpoint.
8. When the breakpoint is hit, VS Code attaches to that running session and debugging begins.

Example `launch.json` idea:

```json
{
  "name": "Attach: Sandbox",
  "type": "al",
  "request": "attach",
  "environmentType": "Sandbox",
  "environmentName": "sandbox",
  "breakOnNext": "WebClient"
}
```

---

### 4. Snapshot debugging

Snapshot debugging is different from interactive debugging.

The main idea:

* execution is recorded on the server
* the snapshot is analyzed later
* it is useful when live breakpoints are not practical

Typical use cases:

* production-like troubleshooting
* hard-to-reproduce issues
* scenarios where interactive debugging is not appropriate

So snapshot debugging is more of a **record-and-inspect** workflow.

What you need:

* Visual Studio Code with the AL extension
* a `launch.json` configuration with `request = "snapshotInitialize"`
* the extension and symbols matching what is deployed on the target environment
* access to the target environment
* for another user's session, the `D365 Snapshot Debug` permission set

Useful idea:

* normal breakpoints become `snappoints` in snapshot debugging
* they do not stop execution live
* they record state for later inspection

How to start it:

1. Add a snapshot configuration in `launch.json`.
2. Put breakpoints in the AL code where you want state to be recorded.
3. Start snapshot initialization with `F7` or the AL snapshot command.
4. Trigger the business scenario in Business Central.
5. Let the server record execution.
6. Finish the snapshot session with `Alt+F7`.
7. VS Code downloads the snapshot file.

Example `launch.json` for cloud:

```json
{
  "name": "snapshotInitialize: Sandbox",
  "type": "al",
  "request": "snapshotInitialize",
  "environmentType": "Sandbox",
  "environmentName": "sandbox",
  "breakOnNext": "WebClient",
  "executionContext": "DebugAndProfile"
}
```

How to use the recording afterwards:

1. Open the finished snapshot from the snapshot list with `Shift+F7`, or use a debug configuration with `snapshotFileName`.
2. VS Code opens the recorded execution.
3. Navigate through the recorded call stack and snappoints.
4. Inspect variables that were captured at snappoints and exceptions.
5. Replay the execution path for analysis without affecting the live user session.

Important practical notes:

* variable values are mainly available at `snappoints` and exceptions
* the snapshot file is stored locally, usually under `.snapshots`
* snapshot files can contain customer data, so they must be handled carefully and deleted when no longer needed
* if symbols do not match the server version, line mapping can be wrong

Simple memory aid:

* initialize snapshot
* trigger scenario
* finish and download
* inspect offline in VS Code
---

### 5. launch.json vs app.json

This distinction is one of the easiest exam traps.

#### .vscode/launch.json

Controls:

* debug session startup
* environment/server/tenant
* authentication
* attach/snapshot settings

#### app.json

Controls:

* extension manifest metadata
* source/debug exposure policy

So:

* `launch.json` = how the debug session starts
* `app.json` = what the extension allows in terms of exposure/debug policy

---

### 6. resourceExposurePolicy

Modern source/debug exposure is controlled through:

* `resourceExposurePolicy`

Important flags:

* `allowDebugging`
* `allowDownloadingSource`
* `includeSourceInSymbolFile`
* `applyToDevExtension`

This is the modern concept you should know instead of relying only on old `ShowMyCode` references.

What these flags mean:

* `allowDebugging` -> allows debugging into the extension and viewing source while debugging
* `allowDownloadingSource` -> allows the source code and media files of the extension to be downloaded, for example from Extension Management
* `includeSourceInSymbolFile` -> includes source code and resources inside downloaded symbol packages, so source can be viewed through symbols
* `applyToDevExtension` -> makes the same exposure policy also apply to DEV extensions, not only packaged/published app scenarios

Practical meaning:

`allowDebugging`

* if `true`, dependent developers can step into your extension during debugging
* if `false`, debugging into the source is blocked

`allowDownloadingSource`

* if `true`, the source can be downloaded from the deployed extension
* if `false`, users cannot simply download the full source from the environment

`includeSourceInSymbolFile`

* if `true`, source is included in symbol files downloaded by VS Code
* this enables source viewing through symbol navigation such as Go to Definition
* if `false`, symbols still expose signatures, but not the source code itself

`applyToDevExtension`

* if `true`, the same restrictions or permissions also affect DEV extensions published from VS Code
* if `false`, DEV extensions can still expose more than the packaged app policy would suggest
---

### 9. Typical developer scenario

Suppose an issue only occurs when a user launches a process from the Business Central client.

A practical choice may be:

* attach debugging

If the issue happens in a production-like scenario where interactive breakpoints are not suitable:

* snapshot debugging may be the better option
---

### 10. Most important rules and practices

* Use standard debugging for normal development work.
* Use attach debugging when the session already exists.
* Use snapshot debugging for difficult or production-like scenarios.
* Keep `launch.json` and `app.json` conceptually separate.
* Use `resourceExposurePolicy` as the current source/debug exposure model.
---
## Exam summary

Remember:

* Main debugging modes include standard debugging, attach debugging, and snapshot debugging.
* `launch.json` controls how a debug session starts.
* `app.json` controls extension-level source/debug exposure policy.
* `resourceExposurePolicy` is the modern source/debug exposure model.
* `allowDebugging` belongs to `resourceExposurePolicy`.
* `ShowMyCode` is legacy terminology.
---

## 10. Removing Fields and Global Procedures
### 1. Why this topic matters

Published extensions expose contracts. Removing fields or public procedures too quickly can break:

* tenant data
* upgrade paths
* dependent extensions
* compilation
* runtime behavior

So this is not just a code cleanup problem. It is a compatibility and versioning problem.

---

### 2. Safe lifecycle

The normal safe lifecycle is:

1. mark as obsolete
2. introduce a replacement if needed
3. migrate data or callers
4. move to removed state
5. physically delete later

This is the same idea as deprecating an API in other platforms:

* warn first
* move consumers
* remove later

---

### 3. Obsolete properties

Important properties:

* `ObsoleteState`
* `ObsoleteReason`
* `ObsoleteTag`

What they mean:

* `ObsoleteState` -> defines whether the element is only marked for future removal or already treated as removed
* `ObsoleteReason` -> explains why the element became obsolete and what should be used instead
* `ObsoleteTag` -> stores the version or milestone that marks the obsolescence decision

These properties are used on AL elements such as:

* procedures
* fields
* variables
* enum values
* objects and members

Example AL code:

```al
codeunit 50140 "My Helper"
{
  procedure NewCalculateAmount(): Decimal
  begin
    exit(100);
  end;

  [Obsolete('Use NewCalculateAmount() instead.', '2.0')]
  // Parameters:
  // 1. ObsoleteReason -> why it is obsolete / what to use instead
  // 2. ObsoleteTag -> version or milestone, for example '2.0'
  // There is no ObsoleteState parameter here.
  // For methods/symbols, the [Obsolete(...)] attribute is used instead of
  // ObsoleteState/ObsoleteReason/ObsoleteTag properties.
  procedure OldCalculateAmount(): Decimal
  begin
    exit(NewCalculateAmount());
  end;
}
```

Equivalent explicit property style:

```al
field(10; "Legacy Code"; Code[20])
{
  ObsoleteState = Pending;
  ObsoleteReason = 'Replaced by New Code.';
  ObsoleteTag = '2.0';
}
```

Simple interpretation:

* `ObsoleteState` = current deprecation status
* `ObsoleteReason` = migration guidance for developers
* `ObsoleteTag` = when it became obsolete
---

### 4. Meaning of states

#### Pending

* the member is still usable
* the compiler raises a warning
* consumers are told to move away from it

#### Removed

* usage is blocked
* the member is treated as unavailable

Why `Removed` exists:

`Removed` is the transition stage between "still available but deprecated" and "physically deleted from the code".

Typical lifecycle is:

1. mark the element as `Pending`
2. give consumers time to stop using it
3. change it to `Removed`
4. physically delete it only later, when it is safe

So no, you do not usually delete the field immediately in the next version after `Pending`.

Why not:

* dependent extensions may still reference it
* customer code may still compile against it
* data migration may still need one more release step

Practical meaning:

* `Pending` = "start moving away from this"
* `Removed` = "you are no longer allowed to use this"
* physical deletion = "the obsolete element is fully gone from the codebase"

This staged approach gives you a safer upgrade path and avoids breaking consumers too abruptly.

---

### 5. Removing a field

Removing a field means more than deleting AL code.

You must think about:

* existing tenant data
* upgrade migration
* page/report bindings
* code references
* dependent extensions
* integrations

Safe pattern:

1. mark the field obsolete
2. create a replacement field/table if needed
3. migrate the old data
4. let consumers move
5. remove later

If you skip the migration part, the new version may compile while the tenant data becomes inconsistent.

---

### 6. Removing a global procedure

A global procedure may be used by:

* your own app
* tests
* dependent extensions

That means it can effectively be part of your public API surface.

Deleting it too early can:

* break dependent apps at compile time
* break behavior at runtime

So global procedures must be treated as versioned contract surface.

---

### 7. Why internal matters

If a procedure is not intended for external use, prefer:

* `internal`

from the start.

Why:

* fewer external dependencies form
* future refactoring is safer
* public surface stays smaller
---

### 8. Typical developer scenario

Suppose you published:

* a field `Legacy Status`
* a global procedure `CreateLegacyBuffer()`

Later, you redesign the feature.

Safe approach:

1. mark both obsolete
2. introduce the replacement field/procedure
3. migrate old data
4. move callers to the new procedure
5. remove only in a later version

Example code for each step:

`1. Mark both obsolete`

```al
field(10; "Legacy Status"; Code[20])
{
  ObsoleteState = Pending;
  ObsoleteReason = 'Use Status Code instead.';
  ObsoleteTag = '2.0';
}

[Obsolete('Use CreateStatusBuffer() instead.', '2.0')]
procedure CreateLegacyBuffer()
begin
end;
```

`2. Introduce the replacement field/procedure`

```al
field(20; "Status Code"; Enum "My Status Enum")
{
}

procedure CreateStatusBuffer()
begin
end;
```

`3. Migrate old data`

```al
trigger OnUpgradePerCompany()
begin
  MigrateLegacyStatus();
end;

local procedure MigrateLegacyStatus()
var
  MyTable: Record "My Table";
begin
  if MyTable.FindSet() then
    repeat
      case MyTable."Legacy Status" of
        'OPEN':
          MyTable."Status Code" := MyTable."Status Code"::Open;
        'CLOSED':
          MyTable."Status Code" := MyTable."Status Code"::Closed;
      end;
      MyTable.Modify();
    until MyTable.Next() = 0;
end;
```

`4. Move callers to the new procedure`

Old call:

```al
CreateLegacyBuffer();
```

New call:

```al
CreateStatusBuffer();
```

`5. Remove only in a later version`

Intermediate stage:

```al
field(10; "Legacy Status"; Code[20])
{
  ObsoleteState = Removed;
  ObsoleteReason = 'Use Status Code instead.';
  ObsoleteTag = '3.0';
}
```

Later, when migration and dependencies are no longer needed:

* delete the old field/procedure from AL
* keep upgrade logic if tenant data still requires migration support
---

### 9. Most important rules and practices

* Deprecate before deleting.
* Use `Pending` before `Removed`.
* Migrate data before deleting fields physically.
* Treat global procedures as possible public contract surface.
* Use `internal` where external use is not intended.
---

## Exam summary

Remember:

* Published fields and global procedures can become part of your extension contract.
* Use `ObsoleteState`, `ObsoleteReason`, and `ObsoleteTag`.
* `Pending` warns; `Removed` blocks use.
* Deprecation should happen before physical deletion.
* Data should be migrated before old fields are removed.
* `internal` reduces future breaking-change risk.
---

## 11. When Can an Extension Be Uninstalled in Production Cloud After Upgrade

### 1. Core idea
Upgrade and uninstall are different lifecycle actions.

Upgrade:
- replaces one version with another
- preserves app identity
- is the normal way to deploy a new version

Uninstall:
- removes the extension from the environment
- is a separate admin action
- may have data implications

### 2. Practical production answer
In normal production-cloud scenarios, you do not uninstall the old version first just to apply a newer version. You upgrade the extension.

### 3. When uninstall becomes relevant
- the extension is no longer needed
- functionality is being replaced by another app
- you are decommissioning a solution
- you are preparing a migration away from the app

### 4. Constraints
Uninstall is blocked or risky when:
- another installed extension depends on the app
- data migration away from the app is incomplete
- business processes still rely on it

### 5. Why the topic is tricky
The real issue is usually not whether uninstall is technically possible, but:
- what happens to the data
- what happens to dependencies
- whether reinstall/upgrade paths remain valid

### 6. Practical rule
Validate uninstall behavior in a sandbox or copied environment before doing it in production.

### 7. Clarify
If this topic was intended to mean “after moving tables/fields from one extension to another, when can the old app be removed”, that requires a more specific migration-sequencing answer.

---

### 8. What uninstall means in practice

From a developer perspective, uninstall is not just “remove the app package”.

You must think about:

* app dependencies
* data owned by the extension
* replacement/migration path
* effect on other extensions and integrations

So the real question is often:

* “Can the business safely live without this app now?”

not just:

* “Can the admin technically click Uninstall?”

---

### 9. Typical developer scenario

Suppose app A is replaced by app B after a data migration.

A safe sequence is usually:

1. install/upgrade app B
2. migrate data away from app A if needed
3. validate that no dependent extension still requires app A
4. test uninstall in sandbox
5. uninstall app A in production only after validation

This is why uninstall questions are often really migration-sequencing questions.

---

### 10. Most important rules and practices

* Upgrade and uninstall are different lifecycle actions.
* In a normal version change, you upgrade the app instead of uninstalling the old version first.
* Check dependencies before uninstall.
* Treat data impact as the main risk.
* Validate uninstall behavior in sandbox first.
---

## 12. Platform and Runtime in app.json

### 1. Why these values matter
Three manifest values are easy to confuse:
* `platform` = the minimum Business Central platform/system version that the extension needs
* `application` = the minimum base application version that the extension depends on
* `runtime` = the AL runtime version that defines which language/runtime capabilities the extension uses

Example values:

* `platform`: `"25.0.0.0"`
* `application`: `"25.0.0.0"`
* `runtime`: `"14.0"`

How to think about them:

`platform`

* relates to the technical platform layer
* matters when your app depends on capabilities provided by a certain BC platform version
* example scenario: you use a platform capability introduced in a newer release, so the app cannot run on older platform versions

`application`

* relates to the base application your extension builds on
* matters when you reference objects, fields, enums, or behaviors from a specific Base Application version
* example scenario: your app depends on a table field added in BC application version `25.0.0.0`, so older application versions are not enough

`runtime`

* relates to AL compiler/runtime features
* controls which AL language features and metadata behavior your extension can use
* example scenario: you want to use a newer AL/runtime feature, so you increase `runtime`

Typical usage scenarios:

* increase `runtime` when you need newer AL features
* increase `application` when you depend on newer base app objects or changes
* increase `platform` when you depend on newer platform/system behavior

Practical vendor scenario:

Assume you deliver one extension to three customers on BC `23`, `24`, and `25`.

Can you keep one extension version built for BC `23`?

Yes, but only if:

* the extension uses a `runtime`, `platform`, and `application` level that is compatible with BC `23`
* the code does not depend on objects or features introduced only in BC `24` or `25`

In that case, one package targeting BC `23` can often also run on BC `24` and `25`, because newer versions are usually backward compatible with apps built for older supported versions.

But you cannot do this if:

* you use a newer AL feature that requires a higher `runtime`
* you reference a field, enum, event, or API that exists only in BC `24` or `25`
* you rely on a platform behavior that was introduced after BC `23`

Then you typically need:

* separate app versions/builds for BC `23`, `24`, and `25`, or
* at least a separate build for the older line and another for newer lines

Simple rule:

* one extension package for the lowest version is possible only if you intentionally develop to the lowest common denominator
* if you want to use newer features from BC `24` or `25`, one BC `23` package is no longer enough

### 2. Typical developer scenario

Suppose your extension uses a newer AL feature introduced in a newer runtime.

Then:

* you may need to raise `runtime`

But if you raise `runtime`, then:

* older Business Central versions may no longer support the app

That is why runtime choice is both a feature decision and a compatibility decision.

---

### 3. Most important rules and practices

* Do not confuse `application` with `runtime`.
* Use `runtime` to think about AL feature compatibility.
* Use `application` to think about dependency on the Base Application.
* Use `platform` to think about platform/system compatibility.
* Raising compatibility requirements can reduce the range of target environments.

---

## 13. Connect App vs Add-on App

### 1. Why this topic exists
This topic is usually about AppSource/app classification, not AL syntax.

### 2. Add-on app
An add-on app primarily extends Business Central itself.

Typical signs:
- significant functionality inside BC
- pages, tables, setup, posting, logic
- BC is a main working application for the user

### 3. Connect app
A connect app usually centers on an external service and connects BC to it.

Typical signs:
- most business value lives outside BC
- BC acts mainly as an integration point
- the app depends heavily on an external platform/service

### 4. Why it matters
This classification affects:
- AppSource expectations
- positioning of the solution
- support/readiness assumptions

### 5. Practical rule of thumb
If the solution mainly adds BC business functionality, it is probably an add-on app.

If the solution mainly connects BC with an external platform, it may be a connect app.

### 6. Clarify
If by this topic you meant Microsoft Entra application registration, then that is a different topic and should be separated.

---

### 9. Typical developer scenario

Example 1:

* a warehouse extension that adds pages, setup, posting logic, and BC workflows

This is typically:

* add-on app

Example 2:

* an app that mainly connects BC to an external e-commerce or payroll platform

This is typically:

* connect app
---

## 14. Test Codeunit

### 1. What it is
A test codeunit is a codeunit with:
```al
Subtype = Test;
```

Test procedures are marked with:
```al
[Test]
```

### 2. Why BC tests are special
BC tests often validate more than pure “unit” logic. They can cover:
- posting logic
- setup and validation behavior
- page interactions
- errors and confirmations
- integration-related behavior

### 3. TestIsolation
`TestIsolation` controls rollback behavior between tests.

Values:
- `Disabled`: no automatic rollback
- `Codeunit`: rollback after the codeunit scope
- `Function`: rollback after each test function

Where it is set:

`TestIsolation` is set as a **property on a test runner codeunit**, not on a normal test method.

Example:

```al
codeunit 50150 "My Test Runner"
{
  Subtype = TestRunner;
  TestIsolation = Function;

  trigger OnRun()
  begin
    Codeunit.Run(Codeunit::"My Feature Tests");
  end;
}
```

So the practical rule is:

* `TestIsolation` belongs to the `TestRunner`
* it controls rollback behavior for the tests that the runner executes

What `TestRunner` is:

* a special codeunit with `Subtype = TestRunner`
* it is responsible for starting one or more `Subtype = Test` codeunits
* it acts as the execution wrapper around the tests
* this is where settings such as `TestIsolation` are applied

How it works:

* the runner starts from its `OnRun` trigger
* inside `OnRun`, it typically calls one or more test codeunits by using `Codeunit.Run(...)`
* the called codeunit contains the actual test methods marked with `[Test]`
* Business Central then executes those test methods within the runner context

So the roles are:

* `Subtype = TestRunner` -> orchestration / grouping / isolation boundary
* `Subtype = Test` -> actual test procedures and assertions

Simple mental model:

* `TestRunner` = test session controller
* `Test codeunit` = where the real tests live

Important nuance:

* you do not normally put the actual test logic in the runner
* the runner usually only decides **which tests run** and **under what isolation behavior**
* this is why `TestIsolation` is defined on the runner, not on each `[Test]` method

### 4. Transaction model
You should also know:
- `TransactionModel::AutoRollback`
- `TransactionModel::AutoCommit`
- `TransactionModel::None`

These affect how the test runs in transaction terms.

Where it is set:

`TransactionModel` is set as an **attribute on a test method** inside a `Subtype = Test` codeunit.

Example:

```al
codeunit 50151 "My Feature Tests"
{
  Subtype = Test;

  [Test]
  [TransactionModel(TransactionModel::AutoRollback)]
  procedure CreateCustomer_ShouldNotPersistData()
  begin
  end;
}
```

What the values mean:

* `AutoRollback` -> changes from that test method are rolled back automatically at the end of the method
* `AutoCommit` -> changes are committed at the end of the method; this is also the transaction model to use when the tested code path contains `COMMIT`
* `None` -> no write transaction is opened for the test method; writes fail, and the behavior is closer to real client interactions

How it differs from `TestIsolation`:

* `TransactionModel` works at the **individual test method** level
* `TestIsolation` works at the **test runner / group of tests** level

So:

* `TransactionModel` controls how one test method uses transactions
* `TestIsolation` controls when database changes are rolled back between tests

Simple comparison:

* `TransactionModel` = transaction behavior of one test
* `TestIsolation` = rollback boundary between many tests

What if you use `TestIsolation = Function` and `TransactionModel = AutoCommit`?

They do **not** actually contradict each other.

Why:

* `TransactionModel::AutoCommit` says that the test method itself commits its transaction when it finishes
* `TestIsolation = Function` says that after each test function, the test runner rolls back all database changes made by that function

So the practical result is:

* `AutoCommit` does not mean "Business Central injects only one commit at the end and nothing else"
* it means the test runs in the commit-capable transaction model, so code paths that contain explicit `COMMIT` can be tested
* and, in addition, the method scope is committed at the end
* after the test function ends, `TestIsolation = Function` can still restore database state for isolation

Yes. With `TestIsolation = Function`, the data can still be rolled back even if `AutoCommit` or an explicit `COMMIT` was used inside the test flow.

That is the key point of `TestIsolation`:

* it isolates tests at the runner level
* and it can roll back database changes made by the test function, including changes that were explicitly committed during that function

So in practice:

* `AutoCommit` lets the code path behave like real commit-based logic
* `TestIsolation = Function` still cleans up the database after that test finishes

Example use case:

Suppose the production code posts a document and contains an explicit `COMMIT`, because later logic depends on the committed state.

In the test:

* you want to execute the real posting flow
* so you choose `TransactionModel::AutoCommit`
* but you do not want posted test data to remain in the database after the test
* so the test runner uses `TestIsolation = Function`

Example:

```al
codeunit 50152 "Sales Posting Tests"
{
  Subtype = Test;

  [Test]
  [TransactionModel(TransactionModel::AutoCommit)]
  procedure PostSalesOrder_ShouldCreatePostedInvoice()
  var
    SalesHeader: Record "Sales Header";
  begin
    CreateSalesOrder(SalesHeader);
    PostSalesOrder(SalesHeader); // posting flow may require COMMIT
    AssertPostedInvoiceExists(SalesHeader."No.");
  end;
}

codeunit 50153 "Sales Test Runner"
{
  Subtype = TestRunner;
  TestIsolation = Function;

  trigger OnRun()
  begin
    Codeunit.Run(Codeunit::"Sales Posting Tests");
  end;
}
```

Meaning:

* the tested code path can contain explicit `COMMIT`
* the method scope is committed at the end because of `AutoCommit`
* after that one test finishes, isolation removes the created test data before the next test starts

This is exactly why Microsoft documents `TestIsolation` as a way to clean up tests that use `AutoCommit`.

Simple rule:

* use `AutoRollback` when the tested code does not need `COMMIT`
* use `AutoCommit` when the tested code does need `COMMIT`
* add `TestIsolation = Function` when you still want clean rollback between tests

### 5. CommitBehavior
`CommitBehavior` controls explicit `COMMIT` usage inside scope. It helps keep tests deterministic.

Important nuance:
- it affects explicit `COMMIT`
- it does not affect implicit commits done by `Codeunit.Run`

Where it is set:

`CommitBehavior` is set as a **method attribute**.

Example:

```al
[CommitBehavior(CommitBehavior::Ignore)]
local procedure RunTestLogic()
begin
end;
```

Important values:

* `CommitBehavior::Ignore` -> explicit `COMMIT` calls inside the method scope are ignored
* `CommitBehavior::Error` -> explicit `COMMIT` calls inside the method scope raise an error

Practical use:

* use `Ignore` when you want to protect a test flow from explicit commits without failing immediately
* use `Error` when you want the test to fail as soon as code tries to commit

Remember:

* this applies to the current method scope
* nested methods can only become more restrictive, not less restrictive
* implicit commit behavior from `Codeunit.Run` is not blocked by this attribute


### 6. ErrorBehavior
`ErrorBehavior::Collect` allows collectible errors to be gathered instead of stopping at the first error.

What it means:

Normally, AL stops on the first error.

With `[ErrorBehavior(ErrorBehavior::Collect)]` on a method:

* collectible errors are gathered during the method scope
* execution continues instead of stopping on the first collectible error
* at the end, you should inspect and handle the collected errors yourself

Important nuance:

* only `collectible` errors are gathered
* if you leave collected errors unhandled, the system ends with an aggregated error message

Typical use case:

* validate many fields or business rules
* gather all problems
* show the user one combined result instead of failing one-by-one

Example AL code:

```al
[ErrorBehavior(ErrorBehavior::Collect)]
local procedure ValidateCustomerData(Customer: Record Customer)
var
  CollectedErrors: List of [ErrorInfo];
  Err: ErrorInfo;
begin
  if Customer.Name = '' then
    Error(ErrorInfo.Create('Customer name is required.', true, Customer, Customer.FieldNo(Name)));

  if Customer."Post Code" = '' then
    Error(ErrorInfo.Create('Post Code is required.', true, Customer, Customer.FieldNo("Post Code")));

  if Customer.City = '' then
    Error(ErrorInfo.Create('City is required.', true, Customer, Customer.FieldNo(City)));

  if HasCollectedErrors() then begin
    CollectedErrors := GetCollectedErrors(true);
    foreach Err in CollectedErrors do
      Session.LogMessage(
        'MYAPP-VALIDATION',
        Err.Message(),
        Verbosity::Warning,
        DataClassification::SystemMetadata,
        TelemetryScope::ExtensionPublisher);

    Error('Customer validation failed. Multiple errors were collected.');
  end;
end;
```

What this example shows:

* each validation error is created as collectible
* the procedure keeps running and gathers all validation issues
* at the end, the code reads the collected errors and handles them in one place

### 7. Page testing
Common page test operations:
- `Enabled()`: is a control/action enabled
- `Visible()`: is it visible
- `Invoke()`: trigger action/control behavior
- `Trap()`: capture the next page opening in a controlled UI test flow

Example AL code:

```al
codeunit 50154 "Customer Page Tests"
{
  Subtype = Test;

  [Test]
  procedure CustomerCard_ActionAndVisibility_Test()
  var
    CustomerCard: TestPage "Customer Card";
    CustomerList: TestPage "Customer List";
  begin
    CustomerList.OpenView();

    CustomerList.First();
    CustomerList."No.".DrillDown();

    CustomerCard.OpenView();

    Assert.IsTrue(CustomerCard.Name.Visible(), 'Name field should be visible.');
    Assert.IsTrue(CustomerCard."Phone No.".Enabled(), 'Phone No. should be editable.');

    CustomerCard."Statistics".Invoke();
    CustomerCard.Close();
  end;

  [Test]
  procedure CustomerStatistics_PageCanBeTrapped()
  var
    CustomerCard: TestPage "Customer Card";
    CustomerStatistics: TestPage "Customer Statistics";
  begin
    CustomerStatistics.Trap();

    CustomerCard.OpenView();
    CustomerCard.First();
    CustomerCard."Statistics".Invoke();

    Assert.IsTrue(CustomerStatistics.Balance.Visible(), 'Balance should be visible on statistics page.');
  end;
}
```

What this example shows:

* `Visible()` checks whether a control is shown
* `Enabled()` checks whether the user can interact with the control
* `Invoke()` triggers an action
* `Trap()` captures the next page that is opened by the UI flow

### 8. Handler methods
Common handlers:
- `MessageHandler`
- `ConfirmHandler`
- `PageHandler`
- `ModalPageHandler`
- `ReportHandler`

What they are:

Handler methods are special test methods that simulate UI interaction during automated tests.

You use them when the code under test would normally open UI or require user input, for example:

* showing a `Message`
* asking a `Confirm`
* opening a page
* opening a modal page
* running a report request page

Why they matter:

* automated tests should not wait for real user interaction
* handlers let the test intercept that interaction and respond programmatically

What each one is for:

* `MessageHandler` -> handles `Message(...)`
* `ConfirmHandler` -> handles `Confirm(...)`
* `PageHandler` -> handles normal page interaction
* `ModalPageHandler` -> handles modal page interaction
* `ReportHandler` -> handles report execution/request page interaction

Example AL code:

```al
codeunit 50155 "Sales Confirmation Tests"
{
  Subtype = Test;

  [Test]
  [HandlerFunctions('MyConfirmHandler,MyMessageHandler')]
  procedure Posting_ShouldAskConfirmation_AndShowMessage()
  var
    SalesHeader: Record "Sales Header";
  begin
    CreateSalesOrder(SalesHeader);
    RunPostingThatShowsConfirmAndMessage(SalesHeader);
  end;

  [ConfirmHandler]
  procedure MyConfirmHandler(Question: Text[1024]; var Reply: Boolean)
  begin
    Reply := true;
  end;

  [MessageHandler]
  procedure MyMessageHandler(Message: Text[1024])
  begin
  end;
}
```

Example idea for page handlers:

* use `PageHandler` when the code opens a normal page and you want to inspect or interact with it
* use `ModalPageHandler` when the code opens a lookup/setup/dialog page that behaves modally

Simple rule:

* handler methods replace user interaction during the test
* the `[HandlerFunctions(...)]` attribute tells the test which handlers are active

### 9. Good practices
- make tests independent
- set up data explicitly
- avoid hidden cross-test dependencies
- prefer deterministic test data

---

### 10. Why BC test code is different from basic unit tests

In many languages, unit tests mainly target isolated classes/functions.

In Business Central, tests often validate:

* posting logic
* page behavior
* setup rules
* document lifecycle behavior
* confirmations/messages/errors

So AL testing is often a mix of:

* unit-like logic testing
* application behavior testing
* workflow and UI-assisted testing
---

### 14. Typical developer scenario

Suppose you test a posting process that:

* opens a confirmation
* writes to several tables
* opens a page after completion

A realistic test may need:

1. a test codeunit with `[Test]`
2. deterministic setup data
3. `ConfirmHandler` for the confirmation
4. page test operations such as `Trap()` or `Invoke()`
5. isolation so the data is rolled back afterward

This is much closer to real BC testing than a tiny “assert one method result” example.

---

### 15. Most important rules and practices

* Make tests independent from each other.
* Control rollback and transaction behavior deliberately.
* Use handlers for any UI interaction that would block automation.
* Prefer deterministic setup and assertions.
* Test business behavior, not only isolated helper methods.

## Exam summary

Remember:

* `Subtype = Test` and `[Test]` define AL tests.
* `TestIsolation` controls rollback scope.
* `CommitBehavior` controls explicit commits.
* Page testing and handler methods are core parts of BC test automation.
* `TestIsolation` and `TransactionModel` are related, but not the same concept.
---

## 15. Query Object

### 1. What it is
A query object is a read-only AL object for efficient data retrieval, especially when joins or aggregations are needed.

Example AL code:

```al
query 50100 "Customer Sales Summary"
{
  QueryType = Normal;

  elements
  {
    dataitem(Customer; Customer)
    {
      column(CustomerNo; "No.")
      {
      }
      column(CustomerName; Name)
      {
      }

      dataitem("Sales Header"; "Sales Header")
      {
        DataItemLink = "Sell-to Customer No." = Customer."No.";
        SqlJoinType = LeftOuterJoin;

        column(DocumentType; "Document Type")
        {
        }
        column(OrderCount; "No.")
        {
          Method = Count;
        }
      }
    }
  }
}
```

What this example shows:

* `Customer` is the parent dataitem
* `Sales Header` is joined to it
* columns define what the query returns
* `Method = Count` shows simple aggregation

### 2. Why use it
Query objects are useful for:
- reporting datasets
- integration exports
- joined reads
- aggregated views over data

### 3. Main structure
A query typically contains:
- dataitems
- columns
- optional filters
- join definitions

### 4. Join types
- `InnerJoin`: only matched rows on both sides
- `LeftOuterJoin`: all rows from left, matches from right if available
- `RightOuterJoin`: opposite of left join
- `FullOuterJoin`: rows from both sides, matched where possible
- `CrossJoin`: cartesian product

### 6. Using a query in code
Typical pattern:
```al
// Yes: apply filters such as SetRange/SetFilter before Open(),
// because Open() starts the query with the current filter state.
MyQuery.SetRange(Customer_No, '10000', '20000');
MyQuery.Open();
while MyQuery.Read() do begin
  // process result row
end;
MyQuery.Close();
```

### 7. Important limitation
Queries are read-only. They are not used to insert or modify data.

---

### 8. Why a query object is often better than a page

A page is primarily a UI object.

A query object is a data retrieval object.

That means a query is often a better fit when:

* you do not need UI behavior
* you need joins
* you need aggregated data
* you need a reporting/export dataset

This is one of the core conceptual differences the exam may test.

---

### 9. Query objects in integrations and reporting

Query objects are often a strong choice when you need:

* read-only integration exports
* reporting feeds
* combined data from multiple tables
* more efficient retrieval than a page-oriented design

They are especially useful when the consumer needs a data set, not an interactive page contract.

---

## Exam summary

Remember:

* Query objects are for efficient read-only access.
* They support joins and are often better than pages for integration/report datasets.
* Join behavior is controlled by `SqlJoinType`.
* Query objects are data-retrieval objects, not UI objects.
---

## 16. XmlPort for Data Export

### 1. What it is
`XmlPort` is an AL object for structured data import/export. Despite the name, it is not only about XML in the narrow sense; it can also support text-based structured scenarios.

Example AL code:

```al
xmlport 50100 "Export Customers"
{
  Direction = Export;
  Format = Xml;

  schema
  {
    textelement(Customers)
    {
      tableelement(Customer; Customer)
      {
        fieldelement(No; Customer."No.")
        {
        }
        fieldelement(Name; Customer.Name)
        {
        }
        fieldelement(City; Customer.City)
        {
        }
        fieldelement(BalanceLCY; Customer."Balance (LCY)")
        {
        }
      }
    }
  }
}
```

What this example shows:

* `Direction = Export` means the XmlPort is used to send data out
* `textelement` defines the XML structure/container
* `tableelement` loops through records
* `fieldelement` outputs specific fields from each record

### 2. Typical use cases
- export structured data to a file
- import structured data from another system
- legacy/system integration
- controlled file-based contracts

### 3. Main elements
* `tableelement` -> binds part of the XmlPort structure to a table and iterates through its records
* `fieldelement` -> maps one field from the current table record into the exported/imported structure
* `fieldattribute` -> maps one field from the current table record to an XML attribute instead of a nested XML element
* `textelement` -> defines a plain structural text/XML node that is not directly bound to a table field
* request page/filter options -> let the user choose filters or parameters before import/export runs

How to think about them:

* `tableelement` = record loop
* `fieldelement` = field mapping
* `fieldattribute` = field mapped as an XML attribute on an element
* `textelement` = structural/container node
* request page/filter options = runtime selection input

Important nuance about `fieldattribute`:

* it is used only in `Format = Xml`, because attributes are an XML concept
* it must be defined inside the element it belongs to
* attributes describe an element, while child elements carry nested content
* in practice, use `fieldattribute` when the external XML contract expects metadata like `code="..."` or `type="..."`

Simple difference:

* `fieldelement(Name; Customer.Name)` -> `<Name>School of Fine Art</Name>`
* `fieldattribute(City; Customer.City)` inside another element -> `<Address City="Warsaw">...</Address>`

Example using all of them:

```al
xmlport 50101 "Export Filtered Customers"
{
  Direction = Export;
  Format = Xml;

  schema
  {
    textelement(Customers)
    {
      textelement(ExportInfo)
      {
        trigger OnBeforePassVariable()
        begin
          ExportInfo := 'Customer export generated from Business Central';
        end;
      }

      tableelement(Customer; Customer)
      {
        RequestFilterFields = "No.", City;

        fieldelement(CustomerData; Customer.Name)
        {
          fieldattribute(No; Customer."No.")
          {
          }
          fieldattribute(City; Customer.City)
          {
          }
        }
        fieldelement(BalanceLCY; Customer."Balance (LCY)")
        {
        }
        textelement(ExportType)
        {
          trigger OnBeforePassVariable()
          begin
            ExportType := 'Full';
          end;
        }
      }
    }
  }
}
```

Where each element appears:

* `textelement(Customers)` -> structural root node
* `textelement(ExportInfo)` -> additional text node not bound directly to a table field
* `tableelement(Customer; Customer)` -> record loop through the `Customer` table
* `fieldelement(CustomerData; ...)` -> outputs a nested element for each customer
* `fieldattribute(...)` -> outputs values as XML attributes on that element
* `fieldelement(BalanceLCY; ...)` -> outputs a normal child element with field content
* `RequestFilterFields = "No.", City` -> request page/filter options for the user before export

### 4. Why XmlPorts still matter
Not every integration is JSON over REST. Some systems still require:
- XML
- text file exchange
- predefined import/export structure

### 5. Good practices
- keep schema explicit
- avoid putting too much business logic directly in the XmlPort
- use helper code for transformation/validation if needed

---

## 17. Role Center Page

### 1. What it is
A Role Center page is the main home/landing page for a role in Business Central.

Example AL code:

```al
page 50100 "Sales Manager Role Center"
{
  PageType = RoleCenter;
  ApplicationArea = All;
  UsageCategory = Administration;

  layout
  {
    area(RoleCenter)
    {
      group(Control1900724808)
      {
        ShowCaption = false;
        // "Sales Cue" is an existing page object (typically a CardPart/Cue page)
        // embedded here as a Role Center part to show KPI tiles/cues.
        part(SalesCuePart; "Sales Cue")
        {
          ApplicationArea = All;
        }
        // "Customer List" is a normal list page object embedded as a part
        // so the user can see customers directly on the Role Center.
        part(CustomerListPart; "Customer List")
        {
          ApplicationArea = All;
        }
      }
    }
  }

  actions
  {
    area(Sections)
    {
      group(Sales)
      {
        action(Customers)
        {
          ApplicationArea = All;
          RunObject = page "Customer List";
        }

        action(SalesOrders)
        {
          ApplicationArea = All;
          RunObject = page "Sales Order List";
        }
      }
    }
  }
}
```

What this example shows:

* `PageType = RoleCenter`
* `part(...)` for embedded content on the home page
* role-focused navigation actions
* a page designed as a landing page, not as a normal document/list page

### 2. Page type
```al
PageType = RoleCenter;
```

### 3. What it usually contains
- cues
- activities
- actions
- page parts
- lists/charts
- role-focused navigation

### 4. Why it is special
A Role Center is not just another page. It defines the user’s starting experience and emphasizes the processes and KPIs most important for that role.

### 5. Development style
Most Role Center development is about:
- composing parts
- adding actions
- defining cues and overview content

It is usually not the place for heavy business logic.

### 8. Typical developer scenario

Suppose you build a Role Center for a warehouse manager.

The page may include:

* cues for open warehouse tasks
* parts with document queues
* actions for common warehouse processes
* links to setup and reports

Example AL code:

```al
page 50101 "Warehouse Manager RC"
{
  PageType = RoleCenter;
  ApplicationArea = All;
  Caption = 'Warehouse Manager';

  layout
  {
    area(RoleCenter)
    {
      group(Control1900724808)
      {
        ShowCaption = false;

        part(WarehouseCues; "Warehouse Activities")
        {
          ApplicationArea = All;
        }

        part(PicksToHandle; "Warehouse Pick List")
        {
          ApplicationArea = All;
        }

        part(ReceiptsToHandle; "Warehouse Receipt List")
        {
          ApplicationArea = All;
        }
      }
    }
  }

  actions
  {
    area(Sections)
    {
      group(Warehouse)
      {
        action(WarehousePicks)
        {
          ApplicationArea = All;
          Caption = 'Warehouse Picks';
          RunObject = page "Warehouse Pick List";
        }

        action(WarehouseReceipts)
        {
          ApplicationArea = All;
          Caption = 'Warehouse Receipts';
          RunObject = page "Warehouse Receipt List";
        }

        action(WarehouseSetup)
        {
          ApplicationArea = All;
          Caption = 'Warehouse Setup';
          RunObject = page "Warehouse Setup";
        }

        action(WarehouseReports)
        {
          ApplicationArea = All;
          Caption = 'Warehouse Shipment Status';
          RunObject = report "Warehouse Shipment Status";
        }
      }
    }
  }
}
```

What this example maps to:

* `WarehouseCues` -> cues for open warehouse tasks
* `PicksToHandle` and `ReceiptsToHandle` -> parts with document queues
* `WarehousePicks` and `WarehouseReceipts` -> actions for common warehouse processes
* `WarehouseSetup` and `WarehouseReports` -> links to setup and reports

---

## 18. InStream and OutStream

### 1. What they are
Streams are the standard AL mechanism for reading and writing content.

- `InStream` = read
- `OutStream` = write

How to remember it:

Think from the perspective of **your AL code**:

* `InStream` = data flows **into your code**, so your code reads from it
* `OutStream` = data flows **out from your code**, so your code writes to it

Simple memory trick:

* `In` -> input for your code -> read
* `Out` -> output from your code -> write

Example intuition:

* when you read from a BLOB, file, or uploaded content, you usually get an `InStream`
* when you generate file content or write into a BLOB, you usually use an `OutStream`

### 2. Why they matter
Streams are used for:
- BLOB fields
- uploads/downloads
- generated files
- temporary in-memory data
- integration content handling

### 3. Temp Blob
`Temp Blob` is the standard helper codeunit for temporary stream storage in memory.

Why it is useful:
- avoids unnecessary temp files
- easy bridge between generation and download/upload logic

Example AL code:

```al
procedure CreateAndReadTempContent()
var
  TempBlob: Codeunit "Temp Blob";
  OutS: OutStream;
  InS: InStream;
  Content: Text;
begin
  TempBlob.CreateOutStream(OutS);
  OutS.WriteText('Hello from Temp Blob');

  TempBlob.CreateInStream(InS);
  InS.ReadText(Content);

  Message(Content);
end;
```

What happens here:

* `CreateOutStream(OutS)` -> prepares a writable stream into the temporary blob
* `WriteText(...)` -> writes content into memory
* `CreateInStream(InS)` -> prepares a readable stream from the same temporary blob
* `ReadText(...)` -> reads the content back

Typical practical extension:

* write generated content with `OutStream`
* reopen it with `InStream`
* pass it to `DownloadFromStream(...)`, upload logic, or integration code

### 4. DownloadFromStream
This sends stream content to the client as a downloadable file.

```al
TempBlob.CreateOutStream(OutS);
OutS.WriteText('Hello');

TempBlob.CreateInStream(InS);
DownloadFromStream(InS, '', '', '', FileName);
```
---

## 19. FlowField

### 1. What it is
A FlowField is a virtual calculated field. It is not physically stored in the table.

### 2. Why use it
Use a FlowField when the value should be derived from other data, such as:
- a customer balance
- count of related entries
- latest related date
- existence of related records

### 3. Key properties
- `FieldClass = FlowField`
- `CalcFormula = ...`

### 4. Common CalcFormula types
* `Sum` -> adds values from matching records, for example total amount
* `Average` -> calculates the average value from matching records
* `Count` -> counts how many matching records exist
* `Exist` -> returns whether at least one matching record exists
* `Lookup` -> returns one field value from a matching record
* `Min` -> returns the smallest value from matching records
* `Max` -> returns the largest value from matching records

Simple intuition:

* `Sum`, `Average`, `Count` = aggregation
* `Exist` = yes/no existence check
* `Lookup` = fetch one related value
* `Min`, `Max` = boundary values from the matching set

### 5. Filter construction inside CalcFormula
Common pieces:
* `const(...)` -> uses one fixed constant value in the filter
* `field(...)` -> takes the filter value from another field on the current record
* `filter(...)` -> applies a fixed filter expression
* `upperlimit(...)` -> uses the upper limit of a filter from another field, often for date-range logic

Examples:

`const(...)`

```al
CalcFormula = Count("Sales Header" where("Document Type" = const(Order)));
```

Meaning:

* always filter `Document Type` to `Order`

`field(...)`

```al
CalcFormula = Sum("Sales Line".Amount where("Sell-to Customer No." = field("No.")));
```

Meaning:

* use the current record's `"No."` value as the filter value

`filter(...)`

```al
CalcFormula = Count(Customer where(City = filter('W*')));
```

Meaning:

* apply a fixed filter pattern, here cities starting with `W`

`upperlimit(...)`

```al
CalcFormula = Sum("Cust. Ledger Entry".Amount where("Posting Date" = field(upperlimit("Date Filter"))));
```

Meaning:

* use the upper boundary of the current record's `"Date Filter"` when calculating the FlowField

### 6. FlowField vs FlowFilter
This is a classic distinction.

FlowField:
- calculated result

FlowFilter:
- special filter field that influences FlowField calculation

### 7. Calculation behavior
In AL code, you often need:
```al
Customer.CalcFields(Balance);
```

On pages, FlowFields may be calculated automatically when shown, but you should not assume that in raw AL code.

---

## 20. Access Modifier

### 1. Why it matters
Access modifiers control who can use members and therefore affect:
- extensibility
- encapsulation
- breaking changes
- size of your public API surface

### 2. internal
`internal` means the member is only accessible inside the same extension/module.

Use it when:
- external apps should not depend on the member
- it is an implementation detail
- you want freedom to refactor later

### 3. protected
`protected` has a narrower meaning in AL than in many OOP languages.

Exact visibility:

* for **table fields**, `protected` means the field can be accessed only in:
* the same table
* table extensions of that table

So for table fields:

* `public` -> any code can access it
* `internal` -> only the same extension/module can access it
* `local` -> only the same table or table extension where the field is declared
* `protected` -> the table and its table extensions can access it

There is also the `protected var` concept:

* protected variables can be shared between an object and its extensions, for example a page and its page extensions, or a table and its table extensions

So the safest way to remember `protected` is:

* it is for extension-aware visibility
* it exposes members to the base object and its extensions
* it is not a general "visible to subclasses everywhere" modifier like in C# or Java

## 21. KQL for Application Insights

### 1. What it is
KQL (Kusto Query Language) is the query language used to analyze telemetry in Application Insights / Azure Monitor.

For MB-820, you need the basics:
- how to filter
- how to select columns
- how to aggregate
- how to inspect custom dimensions

### 2. Common tables
- `traces`
- `requests`
- `dependencies`
- `exceptions`
- `customEvents`

What these tables are:

* `traces` -> general log-style telemetry, including many custom log messages and diagnostics
* `requests` -> incoming operations handled by the system, for example API/web requests
* `dependencies` -> outgoing calls from the system to external dependencies, for example HTTP calls, SQL, or other services
* `exceptions` -> captured errors and exception details
* `customEvents` -> business or application events that were explicitly emitted as named events

How to think about them:

* `traces` = "messages/log lines"
* `requests` = "work the system received"
* `dependencies` = "work the system called outward"
* `exceptions` = "failures/errors"
* `customEvents` = "named business/application events"

### 3. Core operators
* `where` -> keeps only rows that match a condition
* `project` -> selects only the columns you want to see
* `extend` -> creates an additional calculated column
* `summarize` -> groups rows and calculates aggregates such as `count()`
* `order by` -> sorts the result
* `take` -> returns only the first N rows from the current result

Example query:

```kusto
traces
| where timestamp > ago(1d)
| where customDimensions.EventId == "CUSTOMER-SYNC-FAILED"
| extend Company = tostring(customDimensions.CompanyName)
| summarize Failures = count() by Company
| order by Failures desc
| take 10
```

How it reads step by step:

* `where timestamp > ago(1d)` -> only rows from the last day
* second `where` -> only failure events for customer sync
* `extend` -> create a readable `Company` column from custom dimensions
* `summarize` -> count failures per company
* `order by` -> show the biggest problem companies first
* `take 10` -> only return the top 10 rows

### 6. Why custom dimensions matter
Telemetry emitted from AL often stores business-specific dimensions in `customDimensions`. That is why well-designed telemetry and KQL usage go together.

What `customDimensions` are:

`customDimensions` is a bag of additional key-value pairs attached to one telemetry event.

They are used to store business or technical context that is not covered by the standard columns, for example:

* company name
* customer number
* integration name
* result status
* document type

Why they matter:

* they make telemetry searchable and groupable in KQL
* they let you answer business questions, not only technical ones
* they are often the most useful part of custom telemetry from AL

Example AL code:

```al
procedure LogCustomerSyncFailure(CustomerNo: Code[20])
var
  CustomDimensions: Dictionary of [Text, Text];
begin
  CustomDimensions.Add('EventId', 'CUSTOMER-SYNC-FAILED');
  CustomDimensions.Add('CustomerNo', Format(CustomerNo));
  CustomDimensions.Add('IntegrationName', 'CRM');
  CustomDimensions.Add('Result', 'Failed');

  Session.LogMessage(
    'MYAPP-0001',
    'Customer synchronization failed.',
    Verbosity::Warning,
    DataClassification::SystemMetadata,
    TelemetryScope::ExtensionPublisher,
    CustomDimensions);
end;
```

In KQL, you can then read those values from:

* `customDimensions.CustomerNo`
* `customDimensions.IntegrationName`
* `customDimensions.Result`

Example KQL query:

```kusto
traces
| where timestamp > ago(1d)
| where customDimensions.Result == "Failed"
| extend CustomerNo = tostring(customDimensions.CustomerNo)
| extend IntegrationName = tostring(customDimensions.IntegrationName)
| summarize FailureCount = count() by CustomerNo, IntegrationName
| order by FailureCount desc
```

What it answers:

* which customers had failures
* for which integration
* how many failures happened in the last day

---

### 8. Typical developer scenario

Suppose your extension logs custom telemetry for a customer sync process.

With KQL you can answer questions like:

* how often did the sync run?
* how many failures happened today?
* which `EventId` appears most often?
* which customers or companies are affected?

This is why `customDimensions` are so important.

---

## Exam summary

Remember:

* KQL is pipe-based.
* `where` filters, `project` selects, `summarize` aggregates.
* Extension telemetry is often queried through `customDimensions`.

---

## 22. Interfaces

### 1. What they are
An interface defines a contract: a set of procedures that an implementation must provide.

It defines what can be done, but not how it is done.

### 2. Why they matter in AL
Interfaces help create:
- cleaner architecture
- decoupled code
- replaceable implementations
- more extensible design

### 3. Basic syntax
```al
interface IPriceProvider
{
  procedure GetPrice(ItemNo: Code[20]): Decimal;
}
```

Implementation:
```al
codeunit 50100 "Default Price Provider" implements IPriceProvider
{
  procedure GetPrice(ItemNo: Code[20]): Decimal
  begin
    exit(0);
  end;
}
```

### 4. When to use them
Use interfaces when:
- multiple implementations are expected
- you want plugin-like architecture
- business logic should depend on a contract rather than a concrete codeunit


### 6. Typical developer scenario

Suppose pricing can come from:

* standard logic
* customer contract logic
* an external pricing engine

If code depends on an interface like `IPriceProvider`, then the rest of the solution does not need to know which implementation is currently used.

---

## 23. JSON

### 1. Why JSON matters
JSON is the most common payload format in modern BC integrations. It appears in REST APIs, middleware communication, and service responses.

### 2. Main AL JSON types
- `JsonObject`: key/value structure
- `JsonArray`: ordered list
- `JsonValue`: scalar value such as text, number, boolean
- `JsonToken`: generic JSON node that can later be interpreted as object/array/value

Examples:

`JsonObject`

```al
var
  Obj: JsonObject;
begin
  Obj.Add('customerNo', '10000');
  Obj.Add('blocked', false);
end;
```

Represents JSON like:

```json
{
  "customerNo": "10000",
  "blocked": false
}
```

`JsonArray`

```al
var
  Arr: JsonArray;
begin
  Arr.Add('10000');
  Arr.Add('20000');
end;
```

Represents JSON like:

```json
["10000", "20000"]
```

`JsonValue`

```al
var
  Val: JsonValue;
begin
  Val.SetValue('Customer A');
end;
```

Represents one scalar JSON value, for example:

```json
"Customer A"
```

`JsonToken`

```al
var
  Tok: JsonToken;
begin
  Tok.ReadFrom('{"customerNo":"10000"}');
end;
```

`JsonToken` is the generic wrapper. After reading JSON, you can later convert it with `AsObject()`, `AsArray()`, or `AsValue()` depending on what the JSON node actually is.

### 4. Common operations
- `ReadFrom`
- `WriteTo`
- `Add`
- `Get`
- `Contains`
- `AsObject`
- `AsArray`
- `AsValue`

What they do:

* `ReadFrom` -> parses JSON text into a JSON variable
* `WriteTo` -> converts a JSON variable back to text
* `Add` -> adds a property to an object or an item to an array
* `Get` -> reads a property or item into a `JsonToken`
* `Contains` -> checks whether an object contains a given property
* `AsObject` -> interprets a `JsonToken` as `JsonObject`
* `AsArray` -> interprets a `JsonToken` as `JsonArray`
* `AsValue` -> interprets a `JsonToken` as `JsonValue`

Example AL code:

```al
procedure JsonOperationsExample()
var
  JsonObj: JsonObject;
  JsonArr: JsonArray;
  JsonTok: JsonToken;
  JsonText: Text;
  CustomerNo: Text;
begin
  JsonObj.Add('customerNo', '10000');
  JsonObj.Add('name', 'Customer A');

  JsonArr.Add('sales');
  JsonArr.Add('export');
  JsonObj.Add('tags', JsonArr);

  JsonObj.WriteTo(JsonText);

  Clear(JsonObj);
  JsonObj.ReadFrom(JsonText);

  if JsonObj.Contains('customerNo') then begin
    JsonObj.Get('customerNo', JsonTok);
    CustomerNo := JsonTok.AsValue().AsText();
  end;

  JsonObj.Get('tags', JsonTok);
  JsonArr := JsonTok.AsArray();
end;
```

What this example shows:

* `Add` builds the JSON
* `WriteTo` serializes it to text
* `ReadFrom` parses the text back
* `Contains` checks whether a property exists
* `Get` retrieves a property into `JsonToken`
* `AsValue` reads a scalar value
* `AsArray` reads an array node

The JSON built by that example looks like this:

```json
{
  "customerNo": "10000",
  "name": "Customer A",
  "tags": [
    "sales",
    "export"
  ]
}
```

### 5. Typical parse pattern
```al
var
  JsonObj: JsonObject;
  JsonToken: JsonToken;
begin
  JsonObj.ReadFrom(ResponseText);
  JsonObj.Get('customerNo', JsonToken);
end;
```

### 6. Typical build pattern
```al
JsonObj.Add('customerNo', Customer."No.");
JsonObj.Add('name', Customer.Name);
JsonObj.WriteTo(JsonText);
```

### 7. Common mistakes
- assuming every payload is a `JsonObject`
- not checking whether a property exists
- parsing before validating the HTTP response

---

### 10. Most important rules and practices

* Use `JsonObject` for key/value payloads.
* Use `JsonArray` for lists.
* Use `JsonToken` when the shape is not fixed yet.
* Check whether properties exist before reading them.
* Validate the HTTP response before parsing the JSON.

## 24. Style and StyleExpr on Page Fields

### 2. Style
`Style` defines which visual style should be used, for example:
- `Attention`
- `Favorable`
- `Unfavorable`
- `Strong`

![alt text](image.png)

### 3. StyleExpr
`StyleExpr` controls whether the style should actually be applied.

### 4. Example
```al
field(StatusText; StatusText)
{
  Style = Attention;
  StyleExpr = IsLate;
}
```

Meaning:
- when `IsLate` is true, the field gets the specified style

### 5. When to use it
Use style logic for:
- warnings
- positive/negative result emphasis
- making status more visible
---

## Exam summary

* `Style` defines the style.
* `StyleExpr` decides whether it is active.


## 25. Is There DataVersion in app.json

### 1. Short answer
No.

### 2. Why this is confusing
`app.json` contains manifest metadata such as app identity, version, dependencies, platform, application, and runtime. That makes it easy to assume every version-related concept lives there.

### 3. Where DataVersion belongs
`DataVersion` is runtime/module metadata and is read from `ModuleInfo`.

### 4. Why it matters
`DataVersion` tells you the data upgrade state of the app in the tenant. That is why it is especially relevant in upgrade logic.

## 26. Setup-related Patterns: No. Series, Adapter, Singleton

### 1. Setup table pattern
A setup table stores configuration for a feature or app.

Typical characteristics:
- usually one logical record per company
- accessed through helper code
- exposed through a setup page

Typical contents:
- number series codes
- URLs and integration settings
- defaults and feature toggles

Example AL code:

```al
table 50100 "My App Setup"
{
  DataClassification = CustomerContent;

  fields
  {
    field(1; "Primary Key"; Code[10])
    {
      DataClassification = SystemMetadata;
    }
    field(10; "Customer No. Series"; Code[20])
    {
      TableRelation = "No. Series";
    }
    field(20; "Service URL"; Text[250])
    {
    }
    field(30; "Feature Enabled"; Boolean)
    {
    }
  }

  keys
  {
    key(PK; "Primary Key")
    {
      Clustered = true;
    }
  }
}
```

```al
page 50100 "My App Setup"
{
  PageType = Card;
  SourceTable = "My App Setup";
  ApplicationArea = All;
  UsageCategory = Administration;

  layout
  {
    area(Content)
    {
      group(General)
      {
        field("Customer No. Series"; Rec."Customer No. Series")
        {
          ApplicationArea = All;
        }
        field("Service URL"; Rec."Service URL")
        {
          ApplicationArea = All;
        }
        field("Feature Enabled"; Rec."Feature Enabled")
        {
          ApplicationArea = All;
        }
      }
    }
  }

  trigger OnOpenPage()
  var
    SetupMgt: Codeunit "My App Setup Mgt.";
  begin
    SetupMgt.GetRecordOnce(Rec);
  end;
}
```

```al
codeunit 50100 "My App Setup Mgt."
{
  procedure GetRecordOnce(var Setup: Record "My App Setup")
  begin
    if not Setup.Get('SETUP') then begin
      Setup.Init();
      Setup."Primary Key" := 'SETUP';
      Setup.Insert();
    end;
  end;
}
```

What this shows:

* one logical setup record per company
* configuration fields such as URL, feature toggle, and No. Series
* a setup page for maintenance
* helper code to ensure the setup record exists
* page logic that creates/loads the setup record automatically when the page opens

### 2. No. Series pattern
Business Central has a standard numbering mechanism: No. Series.

Use it for:
- master data numbering
- document numbering
- posted document numbering

Good practice:
- use standard No. Series instead of inventing custom numbering logic

### 3. Adapter pattern
An adapter translates between two models, often:
- external payload structure
- internal BC domain model

Why it is useful:
- reduces coupling
- isolates mapping logic
- makes external contract changes easier to absorb
Example:
```al
codeunit 50110 "Customer Import Adapter"
{
  procedure MapExternalCustomerToBC(ExternalCustomer: JsonObject; var Customer: Record Customer)
  var
    Token: JsonToken;
  begin
    if ExternalCustomer.Get('number', Token) then
      Customer.Validate("No.", CopyStr(Token.AsValue().AsText(), 1, MaxStrLen(Customer."No.")));

    if ExternalCustomer.Get('displayName', Token) then
      Customer.Validate(Name, CopyStr(Token.AsValue().AsText(), 1, MaxStrLen(Customer.Name)));

    if ExternalCustomer.Get('phoneNumber', Token) then
      Customer.Validate("Phone No.", CopyStr(Token.AsValue().AsText(), 1, MaxStrLen(Customer."Phone No.")));
  end;
}
```

This adapter isolates external field names such as `displayName` from the internal BC table structure.

### 4. Singleton pattern
In BC discussions, singleton can mean:
- one central service/access point
- one logical setup record concept

Do not confuse a single setup record with object lifetime semantics from other languages.
Example:
```al
codeunit 50111 "Session Cache Mgt."
{
  SingleInstance = true;

  var
    LastCustomerNo: Code[20];

  procedure SetLastCustomer(CustomerNo: Code[20])
  begin
    LastCustomerNo := CustomerNo;
  end;

  procedure GetLastCustomer(): Code[20]
  begin
    exit(LastCustomerNo);
  end;
}
```

`SingleInstance = true` gives one codeunit instance per session. It is not the same as storing one setup record in the database.

---


## 27. TableRelation Syntax

### 1. What it is
`TableRelation` defines lookup and validation behavior for a table field by relating it to another table/field.

### 2. Simple example
```al
field(10; "Customer No."; Code[20])
{
  TableRelation = Customer."No.";
}
```

### 3. What it affects
- lookup behavior in the UI
- validation of entered values
- relationship semantics in the application

### 4. Conditional relation
```al
TableRelation =
  if ("Source Type" = const(Customer)) Customer."No."
  else if ("Source Type" = const(Vendor)) Vendor."No.";
```

### 5. More TableRelation syntax variants

Common patterns:

1. Relation to the target table primary key
```al
field(10; "Customer No."; Code[20])
{
  TableRelation = Customer;
}
```

2. Relation to a specific target field
```al
field(20; "Customer No."; Code[20])
{
  TableRelation = Customer."No.";
}
```

3. Relation with a fixed filter by `const`
```al
field(30; "Sell-to Customer No."; Code[20])
{
  TableRelation = Customer."No." where(Blocked = const(false));
}
```

4. Relation filtered by another field from the current record using `field`
```al
field(40; "Item No."; Code[20])
{
  TableRelation = Item."No." where("Item Category Code" = field("Item Category Filter"));
}
```

5. Relation with a normal AL filter expression using `filter`
```al
field(50; "Preferred Customer No."; Code[20])
{
  TableRelation = Customer."No." where("No." = filter('1*'));
}
```

6. Relation using the current record filter with `field(filter(...))`
```al
field(60; "Customer No. Filtered"; Code[20])
{
  TableRelation = Customer."No." where("Currency Code" = field(filter("Currency Filter")));
}
```

7. Conditional relation with `if ... else`
```al
field(70; "Source No."; Code[20])
{
  TableRelation =
    if ("Source Type" = const(Customer)) Customer."No."
    else if ("Source Type" = const(Vendor)) Vendor."No.";
}
```

Exam note:
- `const(...)` means fixed filter value
- `field(...)` means copy value from another field in the current record
- `filter(...)` means use a filter expression
- conditional `TableRelation` is a very common exam pattern

## 28. SourceTableView Syntax

### 1. What it is
`SourceTableView` defines a default/fixed view over the source table of an object such as a page.

It can define:
- sorting
- order
- fixed filters

### 2. Example
```al
SourceTableView = sorting("No.") order(ascending) where(Blocked = const(false));
```

Full page example:
```al
page 50120 "Active Customer List"
{
  PageType = List;
  SourceTable = Customer;
  ApplicationArea = All;
  UsageCategory = Lists;
  SourceTableView = sorting("No.") order(ascending) where(Blocked = const(false));

  layout
  {
    area(Content)
    {
      repeater(General)
      {
        field("No."; Rec."No.")
        {
          ApplicationArea = All;
        }
        field(Name; Rec.Name)
        {
          ApplicationArea = All;
        }
        field("Phone No."; Rec."Phone No.")
        {
          ApplicationArea = All;
        }
      }
    }
  }
}
```

Here `SourceTableView` is defined in the page object header, together with properties such as `PageType` and `SourceTable`.

### 3. Meaning
- `sorting("No.")`: use a specific sort key
- `order(ascending)`: ascending order
- `where(...)`: fixed filter applied to the dataset

---
## 29. RunPageLink and RunPageView

### 1. Why these properties matter
These two properties are easy to confuse, but they solve different problems.

### 2. RunPageLink
`RunPageLink` passes dynamic filters from the current record to the target page.

Example:
```al
RunPageLink = "Salesperson Code" = field(Code);
```

Full action example:
```al
pageextension 50121 "Salespersons Ext." extends "Salespersons/Purchasers"
{
  actions
  {
    addlast(Processing)
    {
      action(OpenAssignedCustomers)
      {
        ApplicationArea = All;
        Caption = 'Assigned Customers';
        Image = Customer;
        RunObject = page "Customer List";
        RunPageLink = "Salesperson Code" = field(Code);
      }
    }
  }
}
```

What this does:
- the action opens `Customer List`
- `field(Code)` takes the `Code` value from the current salesperson record
- that value is passed as a filter to the target page field `Salesperson Code`
- result: the user sees only customers assigned to the current salesperson

Typical use:
- drilldown actions from one page to related records
- navigation from header to lines or from master data to linked entries

### 3. RunPageView
`RunPageView` defines a static sort/filter view on the target page.

Example:
```al
RunPageView = sorting("No.") where(Blocked = const(false));
```

Full action example:
```al
pageextension 50122 "Customer List Action Ext." extends "Salespersons/Purchasers"
{
  actions
  {
    addlast(Processing)
    {
      action(OpenActiveCustomers)
      {
        ApplicationArea = All;
        Caption = 'Active Customers';
        Image = Customer;
        RunObject = page "Customer List";
        RunPageView = sorting("No.") where(Blocked = const(false));
      }
    }
  }
}
```

What this does:
- the action opens `Customer List`
- records are sorted by `No.`
- only unblocked customers are shown because of `where(Blocked = const(false))`
- this filter/sort is static and does not depend on the current record

Typical use:
- opening a page with a predefined business view
- limiting users to a clean subset such as open, active, or unblocked records

### 4. Example together
```al
RunObject = page "Customer List";
RunPageLink = "Salesperson Code" = field(Code);
RunPageView = sorting("No.") where(Blocked = const(false));
```
---

## 30. Object Ranges

### 1. What they are
Object ranges define which object IDs your extension can use.

In `app.json`, this is handled through:
- `idRanges`

### 2. Why they matter
Object ID collisions must be avoided across:
- base app
- your app
- other apps

### 2a. Microsoft-defined object ranges

Official range overview:

1. `0-49,999`
- reserved for Business Central base application functionality
- do not use this range for extensions or customizations

2. `50,000-99,999`
- used for customer customizations and test/training purposes
- common for PTE/internal solutions, sandbox work, and learning examples

3. `100,000-999,999`
- reserved for Microsoft localization objects for specific countries/regions
- partners should not use this range

4. `1,000,000-69,999,999`
- RSP object range
- intended for the Registered Solution Program
- can be used for partner apps, but Microsoft currently advises new publishers not to request this range

5. `70,000,000-74,999,999`
- App object range for Business Central online apps
- this is the range Microsoft currently recommends for new AppSource publishers

Practical interpretation:
- `base app` = `0-49,999`
- `partner/customer customizations` = usually `50,000-99,999`
- `Microsoft localizations` = `100,000-999,999`
- `older/legacy partner program range` = `1,000,000-69,999,999`
- `current AppSource app range` = `70,000,000-74,999,999`

Exam note:
- AppSource apps cannot use arbitrary partner ranges; they must use the range assigned by Microsoft
- `50,000-99,999` is common in training and PTE scenarios, not for public AppSource apps
- localization objects in `100,000-999,999` are Microsoft-owned, not general partner space

### 3. AppSource angle
AppSource apps must use Microsoft-assigned ranges. This is stricter than a simple internal custom project.

### 4. Example
```json
"idRanges": [
  {
    "from": 50100,
    "to": 50199
  }
]
```
---

## 31. Description on a Page Field

### 1. What it is
`Description` is developer-oriented metadata. It is not the main user-facing page text property.

### 2. Do not confuse it with
- `Caption`
- `ToolTip`

### 3. Key difference
- `Caption` = visible label in UI
- `ToolTip` = help text shown to users
- `Description` = metadata, not the normal field label mechanism

---

## 32. What Can Be Changed in an Object Extension

### 1. Core idea
Extensions can add and modify within supported boundaries, but they cannot freely redesign published base objects.

### 2. By extension type

#### tableextension

Can:
- add new fields
- add new keys
- add field groups
- modify some properties of existing fields
- add triggers on added fields

Cannot:
- remove standard fields
- change the data type of an existing base field
- remove or replace base keys
- redefine the base table structure freely

Typical use:
- add custom business data to standard tables
- add secondary keys for custom access patterns

#### pageextension

Can:
- add fields, groups, parts, and actions
- move existing controls in supported ways
- hide or show controls through supported properties
- modify some properties of existing controls/actions
- add triggers on added actions and controls

Cannot:
- completely replace the original page layout
- delete standard controls from the base object
- change unsupported properties of base controls
- redesign the whole page as if it were your own page object

Typical use:
- add custom fields to card/list pages
- add actions to navigate or run processes

#### enumextension

Can:
- add new enum values

Cannot:
- remove existing enum values
- change the meaning of standard enum values
- freely reorder Microsoft enum values in a way that changes the original contract

Typical use:
- extend business options such as document type, source type, or workflow states

#### reportextension

Can:
- add new datasets in supported areas
- add layouts
- modify request page elements in supported ways
- add triggers supported by report extensions

Cannot:
- fully rewrite the original report logic
- remove the base dataset structure arbitrarily
- replace the standard report implementation line by line

Typical use:
- add custom columns to an existing report
- provide an additional Word/RDLC/Excel layout

#### permissionsetextension

Can:
- add permissions to an existing permission set

Cannot:
- remove permissions from the base permission set
- completely redefine the standard permission set behavior

Typical use:
- grant access to custom tables, pages, or codeunits together with a standard role

#### profileextension

Can:
- customize role center-related profile settings in supported ways
- set startup behavior and profile configuration metadata

Cannot:
- turn a profile extension into a full replacement of the role center application
- bypass UI limits of the underlying pages

Typical use:
- tailor user experience for a role without creating everything from scratch

#### pagecustomization

Can:
- customize layout and actions for a specific profile
- hide, move, or promote controls in supported ways

Cannot:
- add new AL business logic like a normal page extension
- extend the underlying table schema

Typical use:
- role-specific UI personalization delivered by the extension

### 3. Safe exam rule

Think like this:
- extensions can add and adjust
- extensions usually cannot remove or fundamentally rewrite standard objects
- if the change would break the published contract of the base app, it is usually not allowed

---

## 33. rad.json

### 1. What it is
`rad.json` is a generated file used by RAD publishing workflows in the AL toolchain.

### 2. Why it exists
It helps development tooling track changed application objects for faster publish loops in workspace/project scenarios.

### 3. Important facts
- generated automatically
- not intended for manual editing
- related to development workflow, not runtime business behavior

### 4. Why it matters and how RAD publish works
RAD publish is fast and useful during development, but it does not fully replace a complete publish/validation flow.

`rad.json` matters mainly because it explains some behavior of fast inner-loop publishing.

If a developer assumes RAD publish behaves exactly like a full publish, they can misunderstand what was really deployed.

RAD publish uses delta compilation.

That means:
- the AL tooling tracks only changed objects during the current RAD session
- those changes are written to `rad.json`
- publishing can then send only the delta instead of rebuilding and republishing the full app package

What `rad.json` stores:
- metadata about changed application objects in the current RAD session
- changed page customizations
- changed profiles

Important behavior:
- `rad.json` is updated on build, publish, and debug actions
- it is not meant for manual editing
- if you close VS Code without build, publish, or debug, RAD changes from that session can be lost

What RAD publish does not include like a normal full publish:
- translation files
- permission files
- custom Word/RDLC report layouts
- table data
- web service definitions

Because of that:
- RAD publish is good for fast inner-loop development
- RAD publish is not the final validation/deployment mechanism
- after larger refactoring, rename operations, or failed RAD publish, do a full publish

Practical flow:
1. Change one or more AL objects.
2. Build or start RAD publish/debug.
3. AL tooling records changed objects in `rad.json`.
4. RAD publish sends only that delta to the target environment.
5. After a successful RAD publish, the RAD file is cleared or deleted.

Exam note:
- `rad.json` is temporary tooling metadata for fast publishing
- it does not describe the whole app manifest like `app.json`
- final app state should be validated with full publish, not only RAD publish
---

## 34. Azure Apps

### 1. Assumed meaning
The most likely meaning of this topic is Microsoft Entra app registrations used for Business Central integrations.

### 2. What an app registration is
An external application calling BC APIs usually needs an identity in Microsoft Entra ID.

That identity can use:
- client ID
- client secret
- certificate

### 3. Typical integration flow
1. Register the app in Microsoft Entra ID.
2. Configure access/permissions.
3. Obtain an OAuth2 token.
4. Send it as `Authorization: Bearer ...`.
5. Call Business Central API/OData endpoints.

### 4. Common scenarios
- background services
- middleware integrations
- portals or external apps calling BC APIs

### 5. Clarify
If by “Azure apps” you meant Azure Functions, Key Vault, or Application Insights specifically, then this topic should be split into separate notes.

---

## 35. Publishing an Extension to AppSource

### 1. What it means
Publishing to AppSource is much stricter than publishing a PTE to a sandbox.

### 2. Main concerns
- app identity and versioning
- analyzer compliance
- object ranges
- naming/affixes
- support/help/privacy metadata
- compatibility and upgrade safety

### 3. Typical high-level flow
1. prepare manifest and app metadata
2. validate with analyzers
3. package/sign according to process
4. submit through the Microsoft/Partner publication flow
5. pass validation/approval

### 3a. Detailed AppSource publishing flow

1. Prepare the extension for AppSource
- finalize `app.json` metadata
- use the correct Microsoft-assigned AppSource object range
- define affixes, version, dependencies, help/privacy/support links
- make sure the app is upgrade-safe and does not introduce breaking schema changes

2. Run self-validation before submission
- compile with required analyzers, especially `AppSourceCop`
- fix warnings/errors that would block validation
- test the app thoroughly before submission
- test on Business Central online, not only on-premises
- test every supported country/region and test upgrade scenarios

3. Package the app
- build the `.app` package
- keep the same App ID for the life of the app
- for an update, increase the version number and include upgrade logic when needed

4. Submit through Partner Center
- open the existing offer or create the Marketplace offer
- upload the `.app` package
- align the Partner Center version with the version in `app.json`
- provide or update listing/marketing metadata required for the offer
- submit for validation

5. Automated technical validation starts
- validation runs when the app is published from Partner Center
- the submission is checked with the AL compiler and `AppSourceCop`
- validation runs for each extension in the submission
- validation also runs for each targeted Business Central version and for each supported country/region

6. Validation result
- if validation fails, fix diagnostics and submit again
- if validation succeeds, the app moves through certification/publication and becomes available in the service

7. Important rule after first publication
- once the app is already published to AppSource/Marketplace, that published version becomes the baseline for future submissions
- later versions must avoid breaking changes
- if an object must be retired, use obsoletion strategy instead of simply deleting it

### 3b. Update submission flow

For a new version of an existing AppSource app:
- increase the version in `app.json`
- do not change the App ID
- include and test upgrade codeunits if data upgrade is needed
- upload the new `.app` to the existing Partner Center offer
- submit again through the same validation flow

### 3c. Common failure points

- using the wrong object range
- changing published objects in a breaking way
- testing only on one country/region
- testing only on-premises instead of Business Central online
- assuming AppSource validation replaces full internal QA

Exam note:
- AppSource publishing is not just "publish from VS Code"
- the real process includes Partner Center submission, technical validation, and marketplace/certification flow
- AppSource updates must keep the same App ID and pass validation again

### 4. Why analyzers matter
AppSource validation is stricter because the app must be safe and supportable across many customer tenants.

### 5. Why breaking changes are dangerous
AppSource apps often have many dependent customers and integrations. A breaking change can make upgrades fail or break tenants at scale.

---

### 6. Why AppSource publishing is different from PTE publishing

A local or PTE publish mainly proves that the extension can be deployed.

AppSource publishing must additionally prove that the app is:

* supportable
* analyzable
* upgrade-safe
* appropriately packaged for broad customer use
---

## 36. app.json

### 1. What it is
`app.json` is the extension manifest. It defines identity, versioning, dependencies, compatibility, and several behavioral settings.

### 2. Important core fields
- `id`
- `name`
- `publisher`
- `version`
- `brief`
- `description`
- `platform`
- `application`
- `runtime`
- `dependencies`
- `idRanges`

### 2a. Full example
```json
{
  "id": "6f9619ff-8b86-d011-b42d-00cf4fc964ff",
  "name": "Sales Add-on",
  "publisher": "Adatum",
  "version": "1.2.0.0",
  "brief": "Adds sales validation and setup.",
  "description": "Business Central extension for additional sales checks and setup.",
  "platform": "26.0.0.0",
  "application": "26.0.0.0",
  "runtime": "15.0",
  "idRanges": [
    {
      "from": 50100,
      "to": 50149
    }
  ],
  "dependencies": [
    {
      "id": "11111111-2222-3333-4444-555555555555",
      "name": "Common Library",
      "publisher": "Adatum",
      "version": "1.0.0.0"
    }
  ],
  "contextSensitiveHelpUrl": "https://docs.adatum.com/bc/",
  "resourceExposurePolicy": {
    "allowDebugging": false,
    "allowDownloadingSource": false,
    "includeSourceInSymbolFile": false,
    "applyToDevExtension": true
  }
}
```

### 2b. What the key fields really control

- `id` = technical identity of the app; changing it is a big breaking change because table data binding uses the app ID
- `name` and `publisher` = branding/identity metadata; they can change, but versioning and dependency references must stay aligned
- `version` = upgrade path and package version
- `platform` = required Business Central platform version
- `application` = required application/base app version
- `runtime` = AL runtime feature level used by the extension
- `dependencies` = other extensions that must exist at compile/publish time
- `idRanges` = object ID space allowed for this app

### 3. Why it matters
`app.json` affects:
- compilation
- dependency resolution
- publish compatibility
- analyzer behavior
- extension exposure policy

### 4. resourceExposurePolicy and showMyCode
Modern source/debug exposure settings live in `resourceExposurePolicy`.

Important flags:
- `allowDebugging`
- `allowDownloadingSource`
- `includeSourceInSymbolFile`
- `applyToDevExtension`

`showMyCode` is old terminology. For current BC, the exam-safe answer is:
- `app.json`
- specifically `resourceExposurePolicy`

### 5. Dependency example

Example:
```json
"dependencies": [
  {
    "id": "11111111-2222-3333-4444-555555555555",
    "name": "Common Library",
    "publisher": "Adatum",
    "version": "1.0.0.0"
  }
]
```

This means:
- the app cannot compile correctly without symbols for that dependency
- the dependency must be compatible with the declared version
- public APIs from that dependency can be used by this app

### 6. Resource exposure example

Example:
```json
"resourceExposurePolicy": {
  "allowDebugging": true,
  "allowDownloadingSource": false,
  "includeSourceInSymbolFile": false,
  "applyToDevExtension": true
}
```

Meaning:
- dependent apps can debug into this extension if allowed
- source download is still blocked
- source is not included in symbol packages
- the rule can also apply to dev extensions
---

## 37. Context-sensitive Help Property

### 1. What it is
Business Central supports context-sensitive help so users can open documentation related to the page or request context they are currently using.

### 2. Two levels to remember
1. app-level base help URL in `app.json`
2. object-level page mapping property

### 3. App-level setting
In `app.json`:
- `contextSensitiveHelpUrl`

### 4. Object-level setting
Use:
- `ContextSensitiveHelpPage`

Supported objects include:
- pages
- page extensions
- request pages for reports/xmlports
- queries

### 5. How it works
- `contextSensitiveHelpUrl` = base location
- `ContextSensitiveHelpPage` = target help page/article path

Example in `app.json`:
```json
"contextSensitiveHelpUrl": "https://docs.adatum.com/bc/",
"supportedLocales": [
  "en-US",
  "en-GB"
]
```

Page example:
```al
page 50130 "Reward Card"
{
  PageType = Card;
  SourceTable = Customer;
  ApplicationArea = All;
  ContextSensitiveHelpPage = 'sales/reward-card';

  layout
  {
    area(Content)
    {
      group(General)
      {
        field("No."; Rec."No.")
        {
          ApplicationArea = All;
          ToolTip = 'Specifies the customer number.';
        }
        field(Name; Rec.Name)
        {
          ApplicationArea = All;
          ToolTip = 'Specifies the customer name.';
        }
      }
    }
  }
}
```

Page extension example:
```al
pageextension 50131 "Customer Card Help Ext." extends "Customer Card"
{
  ContextSensitiveHelpPage = 'sales/customer-rewards';

  layout
  {
    addlast(General)
    {
      field("Reward Level"; Rec."Customer Price Group")
      {
        ApplicationArea = All;
        ToolTip = 'Specifies the reward level for this customer.';
      }
    }
  }
}
```

Important nuance:
- the final help URL is built from `contextSensitiveHelpUrl` + `ContextSensitiveHelpPage`
- if `ContextSensitiveHelpPage` is not set, Business Central can only fall back to the app-level help location
- on a page extension, the property applies to controls added by that extension, not to the whole base page

Request page example:
```al
report 50132 "Sales Summary"
{
  UsageCategory = ReportsAndAnalysis;
  ApplicationArea = All;
  DefaultLayout = RDLC;
  RDLCLayout = 'SalesSummary.rdl';
  dataset
  {
    dataitem(Customer; Customer)
    {
      column(No_; "No.")
      {
      }
    }
  }

  requestpage
  {
    ContextSensitiveHelpPage = 'reports/sales-summary';
  }
}
```
---

## 38. Event Types

### 1. Why events matter
Events are a key part of extension-safe Business Central design. They let you extend behavior without directly modifying base code.

### 2. Main event publisher types
- `IntegrationEvent`
- `BusinessEvent`
- `InternalEvent`

Example publisher code:
```al
codeunit 50140 "Sales Event Publisher"
{
  [IntegrationEvent(false, false)]
  procedure OnBeforeApproveSalesOrder(var SalesHeader: Record "Sales Header"; var IsHandled: Boolean)
  begin
  end;

  [BusinessEvent(false)]
  procedure OnSalesOrderApproved(SalesOrderNo: Code[20]; CustomerNo: Code[20])
  begin
  end;

  [InternalEvent(false)]
  internal procedure OnAfterBuildApprovalBuffer(var TempNameValueBuffer: Record "Name/Value Buffer" temporary)
  begin
  end;
}
```

### 3. IntegrationEvent
Use this for public extensibility points. Other extensions can subscribe to it.

Subscriber example:
```al
codeunit 50141 "Sales Approval Subscriber"
{
  [EventSubscriber(ObjectType::Codeunit, Codeunit::"Sales Event Publisher", 'OnBeforeApproveSalesOrder', '', false, false)]
  local procedure HandleOnBeforeApproveSalesOrder(var SalesHeader: Record "Sales Header"; var IsHandled: Boolean)
  begin
    if SalesHeader."Sell-to Customer No." = '' then
      exit;

    if SalesHeader.Amount = 0 then begin
      IsHandled := true;
      SalesHeader.Status := SalesHeader.Status::Open;
    end;
  end;
}
```

Why it is used:
- create extensibility hooks for other apps
- allow subscribers to influence behavior
- common for `OnBefore...` and `OnAfter...` patterns

### 4. BusinessEvent
Represents a business-significant event, often meaningful for business process integration.

Typical shape:
```al
[BusinessEvent(false)]
procedure OnSalesInvoicePosted(PostedInvoiceNo: Code[20]; CustomerNo: Code[20]; PostingDate: Date)
begin
end;
```

Good practice:
- publish business meaning, not low-level implementation detail
- keep the contract stable
- think of it as closer to a public integration contract than to an internal hook

### 5. InternalEvent
Published for internal use only within the same module. It helps decouple code without creating a public external event contract.

Typical use:
```al
[InternalEvent(false)]
internal procedure OnAfterCalculateDiscount(var SalesLine: Record "Sales Line")
begin
end;
```

Why it is safer:
- other apps cannot normally subscribe to it
- you can refactor more freely inside your own solution
- useful when you want decoupling without public API responsibility

Scope of `InternalEvent`:
- intended for use inside the same module/app boundary
- not meant as a public extensibility contract for arbitrary external extensions
- useful when one part of your app should react to another part without creating a public dependency surface
- can be exposed only to specific friend modules if `internalsVisibleTo` is used deliberately
- best choice when you want decoupling, but you do not want to promise a stable public hook to the outside world

### 6. Why choice matters
Publishing an event creates compatibility responsibility. Public events should be added deliberately and their semantics should remain stable.

### 7. Other event sources
Also remember platform/system trigger events such as table and page trigger events.

Trigger event subscriber example:
```al
codeunit 50142 "Customer Trigger Subscriber"
{
  [EventSubscriber(ObjectType::Table, Database::Customer, 'OnAfterValidateEvent', 'Name', false, false)]
  local procedure CustomerNameValidated(var Rec: Record Customer; var xRec: Record Customer; CurrFieldNo: Integer)
  begin
    if Rec.Name <> xRec.Name then;
  end;
}
```

Important nuance:
- `IntegrationEvent` and `BusinessEvent` are public event contracts
- `InternalEvent` is internal to the module, but can also be exposed to specific friend modules through `internalsVisibleTo`
- event type changes are compatibility-sensitive, especially for AppSource apps

### 7a. IntegrationEvent vs BusinessEvent

`IntegrationEvent`:
- general extensibility hook
- often technical or process-oriented
- commonly used for `OnBefore...` / `OnAfter...` patterns
- subscribers may influence or extend behavior

Example:
```al
[IntegrationEvent(false, false)]
procedure OnBeforeCreateShipment(var SalesHeader: Record "Sales Header"; var IsHandled: Boolean)
begin
end;
```

This event means:
- another extension can inject custom logic before shipment creation
- `IsHandled` can be used to override or short-circuit standard behavior

`BusinessEvent`:
- represents something important that happened in the business process
- should describe a business fact, not a low-level implementation step
- often used for integration scenarios, notifications, or external event-driven consumers

Example:
```al
[BusinessEvent(false)]
procedure OnShipmentCreated(SalesOrderNo: Code[20]; PostedShipmentNo: Code[20]; CustomerNo: Code[20])
begin
end;
```

This event means:
- shipment creation already happened
- the event communicates a business outcome
- subscribers should treat it as a stable business contract

Simple rule:
- use `IntegrationEvent` when you want an extensibility point in code flow
- use `BusinessEvent` when you want to publish that a business-relevant thing happened
---

## 39. Sequential Tips

### 1. Assumed meaning
I assume this refers to teaching tips and guided onboarding/tours in the BC UI.

### 2. Teaching tips
Teaching tips help explain:
- a page area
- a field
- an action
- a workflow step

### 3. Related properties
Common properties include:
- `AboutTitle`
- `AboutText`

Example:
```al
page 50150 "Sales Onboarding"
{
  PageType = Card;
  SourceTable = "Sales & Receivables Setup";
  ApplicationArea = All;
  UsageCategory = Administration;
  AboutTitle = 'Set up sales before users start working';
  AboutText = 'This page guides you through the most important sales setup fields such as posting groups and number series.';

  layout
  {
    area(Content)
    {
      group(General)
      {
        field("Customer Nos."; Rec."Customer Nos.")
        {
          ApplicationArea = All;
          ToolTip = 'Specifies the number series for customers.';
          AboutTitle = 'Define customer numbering';
          AboutText = 'Choose a number series so new customers get numbers automatically.';
        }
        field("Sales Invoice Nos."; Rec."Sales Invoice Nos.")
        {
          ApplicationArea = All;
          ToolTip = 'Specifies the number series for sales invoices.';
          AboutTitle = 'Define invoice numbering';
          AboutText = 'Choose the number series that will be used when sales invoices are created.';
        }
      }
    }
  }

  actions
  {
    area(Processing)
    {
      action(OpenPostingSetup)
      {
        ApplicationArea = All;
        Caption = 'Posting Setup';
        Image = Setup;
        RunObject = page "General Posting Setup";
        AboutTitle = 'Review posting setup';
        AboutText = 'Open the posting setup page to confirm how sales transactions will post to the G/L.';
      }
    }
  }
}
```

How the "next tip" mechanism works:
- there is no AL property like `NextTip` or `NextStep`
- the web client builds the tour automatically from all eligible teaching tips on the page
- the page-level teaching tip is the starting point
- after that, Business Central shows control-level teaching tips for supported fields, groups, parts, and actions
- the `Next` button in the UI is generated by the client, not by custom AL code

What the code above does:
- page `AboutTitle` + `AboutText` creates the first page-level tip
- field-level `AboutTitle` + `AboutText` create the next steps in the tour
- the action-level `AboutTitle` + `AboutText` adds another step for the action bar
- together, these tips become one in-product guided tour

Practical rule:
- to create a sequence, add teaching tips to multiple visible page elements
- you do not explicitly wire step 1 to step 2 in AL
- the client decides the tour flow from the page structure and supported controls

Order of tips:
- first, the page teaching tip is shown
- then, the tour continues with control teaching tips
- control tips are shown for supported visible elements such as fields, groups, parts, and actions
- in practice, the client follows the page structure/visible UI order
- there is no AL property to explicitly set custom step order

Important nuance:
- the "page tip first, then control tips" sequence is documented by Microsoft
- the exact detailed control-by-control order is client-driven, so treat it as UI behavior rather than a configurable AL contract

### 4. Why “sequential”
The idea is to guide the user through a series of learning points instead of only showing isolated tooltip text.

What this really means:
- there is no separate AL object called "Sequential Tip"
- the sequence is created by combining multiple teaching tips across page, fields, parts, and actions
- this is often used in onboarding flows, setup pages, and guided tours

### 5. Key rules and limitations
- `AboutTitle` and `AboutText` must both be set for the teaching tip to appear
- teaching tips are a web client feature
- they are different from `ToolTip`

Difference to remember:
- `ToolTip` = short field/action help
- `AboutTitle` + `AboutText` = teaching tip / onboarding guidance
- context-sensitive help = external help article link system

Common limitations:
- not every page type shows page-level teaching tips
- page-level teaching tips are ignored on page types such as `RoleCenter`, `NavigatePage`, `ConfirmationDialog`, `StandardDialog`, and `HeadlinePart`
- on lookup pages, the tip is not shown automatically in the same way as on normal pages

---

## 40. Error Collections

### 1. What it is
Error collection allows AL to gather multiple collectible errors instead of stopping immediately on the first one.

### 2. Why it matters
This is useful in validation scenarios where you want to show all detected problems together instead of failing fast on the first issue.

### 3. Main elements
- `[ErrorBehavior(ErrorBehavior::Collect)]`
- `ErrorInfo`
- `System.HasCollectedErrors()`
- `System.GetCollectedErrors()`
- `System.ClearCollectedErrors()`

About the `ErrorBehavior` parameter:
- for collected errors, the relevant option is `ErrorBehavior::Collect`
- there is no second commonly used alternative enum member such as `Throw`
- the normal "stop immediately" behavior is simply the default when you do not use collect behavior

So in practice:
- `[ErrorBehavior(ErrorBehavior::Collect)]` = collectible errors are gathered within the method scope
- no `ErrorBehavior` attribute = regular error behavior, so `Error(...)` stops execution immediately

Related nuance:
- even inside a collect scope, an error must still be collectible to be gathered
- `ErrorInfo` can be marked collectible
- a non-collectible error still stops execution immediately

Example contrast:
```al
[ErrorBehavior(ErrorBehavior::Collect)]
procedure ValidateWithCollection()
begin
  Error(ErrorInfo.Create('Collectible validation error', true));
end;

procedure ValidateWithoutCollection()
begin
  Error('Normal error');
end;
```

Meaning:
- in `ValidateWithCollection`, the collectible error can be gathered and processed later in that scope
- in `ValidateWithoutCollection`, the error stops execution immediately

### 4. Example scenario
Before posting, validate several conditions such as:
- required setup exists
- dimensions are valid
- posting date is open
- customer data is complete

With collected errors, more than one problem can be reported in one pass.

### 5. Important nuance
Not every error automatically becomes a collected error. The method context and error behavior must support collection.

### 6. Important warning
Clearing collected errors does not automatically roll back database changes. Error collection is about error handling behavior, not automatic transaction rollback.

Example:
```al
codeunit 50160 "Customer Validation Mgt."
{
  procedure ShowCustomerValidationResult(var Customer: Record Customer)
  var
    Errors: List of [ErrorInfo];
    ErrorItem: ErrorInfo;
    ErrorText: Text;
  begin
    Errors := CollectCustomerValidationErrors(Customer);

    foreach ErrorItem in Errors do
      ErrorText += ErrorItem.Message + '\';

    if ErrorText <> '' then
      Message(ErrorText);
  end;

  [ErrorBehavior(ErrorBehavior::Collect)]
  local procedure CollectCustomerValidationErrors(var Customer: Record Customer): List of [ErrorInfo]
  var
    Errors: List of [ErrorInfo];
    CustomerError: ErrorInfo;
  begin
    if Customer."Customer Posting Group" = '' then begin
      CustomerError := ErrorInfo.Create(
        StrSubstNo('Customer %1 is missing Customer Posting Group.', Customer."No."),
        true,
        Customer,
        Customer.FieldNo("Customer Posting Group"));
      Error(CustomerError);
    end;

    if Customer."Gen. Bus. Posting Group" = '' then begin
      CustomerError := ErrorInfo.Create(
        StrSubstNo('Customer %1 is missing Gen. Bus. Posting Group.', Customer."No."),
        true,
        Customer,
        Customer.FieldNo("Gen. Bus. Posting Group"));
      Error(CustomerError);
    end;

    if System.HasCollectedErrors() then
      Errors := System.GetCollectedErrors(true);

    exit(Errors);
  end;
}
```

What this shows:
- the collectible errors are raised inside the `[ErrorBehavior(ErrorBehavior::Collect)]` scope
- each `ErrorInfo.Create(..., true, ...)` creates a collectible error with record/field context
- `GetCollectedErrors(true)` returns the list and clears the collection before leaving the collect scope
- if you do not clear/handle collected errors, Business Central shows the aggregated error at the end of the scope
- keeping validation and presentation in separate procedures is often cleaner than mixing both concerns

Batch validation example:
```al
[ErrorBehavior(ErrorBehavior::Collect)]
procedure ValidateCustomers(var Customer: Record Customer)
begin
  if Customer.FindSet() then
    repeat
      if Customer."Customer Posting Group" = '' then
        Error(ErrorInfo.Create(
          StrSubstNo('Customer %1 is missing Customer Posting Group.', Customer."No."),
          true,
          Customer,
          Customer.FieldNo("Customer Posting Group")));

      if Customer."Gen. Bus. Posting Group" = '' then
        Error(ErrorInfo.Create(
          StrSubstNo('Customer %1 is missing Gen. Bus. Posting Group.', Customer."No."),
          true,
          Customer,
          Customer.FieldNo("Gen. Bus. Posting Group")));
    until Customer.Next() = 0;
end;
```

When to use it:
- pre-posting checks
- import validation
- assisted setup validation
- batch master data cleanup checks

When not to rely on it alone:
- when rollback behavior is critical
- when side effects should not happen before all checks pass
- when you need transactional isolation, use patterns such as `Codeunit.Run` and proper transaction design

## 41. How do permissions defined in an object work? Does this only work if the user has indirect access? What if I have permissions in the object but they haven’t been assigned to the user?

### 1. What it is
This refers to the `Permissions` property on an AL object such as a codeunit, page, report, xmlport, or query.

Example:
```al
codeunit 50170 "Post Something"
{
  Permissions = tabledata "Cust. Ledger Entry" = rm;
}
```

Meaning:
- while this object runs, it can use the extra permissions declared in the property
- this is not the same as assigning a permission set to the user
- the extra access is only available through that object at runtime

### 2. Default behavior vs object permissions
By default, an object runs with the same permissions as the user.

If you define `Permissions` on the object:
- the object can perform the listed operations on behalf of the user
- but only during execution of that object
- the user does not permanently gain those permissions outside the object

Typical use:
- posting routines
- controlled creation of ledger entries
- actions that users must do through a business process, not directly in the table

### 3. Does this only work with indirect access?
Yes, this is the key scenario.

The classic rule is:
- if the user has `direct` permission already, the object property is not needed for that operation
- if the user has only `indirect` permission, the operation succeeds only through an object that has the matching `Permissions` property
- if the user has `no` permission at all, the object property does not help and runtime still fails

So the important exam idea is:
- `Permissions` on an object is mainly a way to let an object use permissions that the user has only indirectly
- it does not magically bypass the whole security model

### 4. Runtime matrix to remember
- no user permission + no object permission = runtime error
- no user permission + object permission = runtime error
- indirect user permission + no object permission = runtime error
- indirect user permission + object permission = success
- direct user permission + no object permission = success
- direct user permission + object permission = success

This is the safest exam interpretation.

### 5. User still needs access to run the object
The user must still be allowed to execute/open the object itself.

For example:
- a codeunit with extra table permissions still requires the user to be able to run the codeunit through the calling process
- a page with extra permissions still requires access to the page

So object permissions do not mean:
- “the user can now do anything”

They mean:
- “when this object runs, it may perform these extra operations in a controlled way”
---

## 42. Bc SaaS is multi-tenant – where do you create a tenant? Are the environments visible in the Admin Centre tenants?

### 1. First clarify the word “tenant”
In Business Central SaaS, `tenant` does **not** usually mean something you manually create inside Business Central itself.

In the online model, the tenant is essentially the customer's:
- Microsoft Entra tenant
- Microsoft 365 / Dynamics 365 tenant boundary

Business Central environments then live **inside** that tenant.

So the safest exam interpretation is:
- first you have an Entra/Microsoft 365 tenant
- then Business Central environments are provisioned within it

### 2. Where is the tenant created?
Normally, you do **not** create a new Business Central SaaS tenant in the Business Central Admin Center.

The tenant is created at the Microsoft cloud identity/subscription level, for example when:
- a company is onboarded into Microsoft 365 / Microsoft Entra
- a customer gets their Dynamics 365 Business Central subscription
- a partner provisions a customer tenant through Microsoft cloud onboarding processes

So from a practical BC exam point of view:
- the tenant comes from Microsoft cloud tenancy
- the Business Central Admin Center is mainly for managing BC environments inside that tenant

### 3. What do you create in the Business Central Admin Center?
In the Business Central Admin Center, you typically create and manage:
- production environments
- sandbox environments
- updates
- notifications
- environment operations such as copy or restore, where supported

So:
- **tenant creation** = not the normal task of the BC Admin Center
- **environment creation** = yes, this is a normal BC Admin Center task

### 4. Are environments visible in the Admin Center?
Yes.

The Business Central Admin Center shows the environments that belong to the current tenant.

Typical examples:
- Production
- Sandbox 1
- Sandbox 2

For each environment, admins can usually see/manage things such as:
- environment type
- version
- update state
- country/region
- operations like copy, upgrade handling, or open environment

### 5. Are “tenants” visible there as a list?
Usually, no, not in the way people often imagine.

The Business Central Admin Center is typically scoped to one tenant context.
What you normally see there is:
- the current tenant context
- the list of Business Central environments inside that tenant

But the normal BC Admin Center experience is:
- you are already inside one tenant
- then you manage that tenant's environments

### 6. Why Business Central SaaS is called multi-tenant
Business Central online is a multi-tenant service because Microsoft runs one cloud service platform for many customers.

But each customer tenant is logically isolated.

That means:
- Microsoft operates the shared SaaS platform
- customer data and environments stay separated by tenant

This is different from saying:
- one customer admin manually creates many low-level BC tenants in the Admin Center
---

## 43. Where commitbehavior is used?

### 1. What it is
`CommitBehavior` is an AL method attribute that controls what happens if code calls `Commit()` inside that method scope.

Syntax:
```al
[CommitBehavior(CommitBehavior::Ignore)]
local procedure MyProcedure()
begin
end;
```

Available options:
- `CommitBehavior::Ignore`
- `CommitBehavior::Error`

Meaning:
- `Ignore` = explicit `Commit()` calls are ignored
- `Error` = explicit `Commit()` calls cause an error

### 2. Is it only used in tests?
No.

This is the most important answer.

`CommitBehavior` is **not** test-only. It is a general runtime feature for AL methods.

It can be used in:
- production code
- integration/event scenarios
- validation flows
- tests

So the exam-safe answer is:
- tests are only one possible use case
- the attribute is meant more broadly for transaction/commit control

### 3. Where it is commonly used
Typical real uses:
- on methods that must stay atomic
- on event publishers, so subscribers cannot unexpectedly commit
- on validation logic, where partial persistence would be dangerous
- on test methods or helper methods, when you want to stop code from committing during a test flow

### 4. Very important event scenario
One of the most important practical uses is on extensibility points such as events.

Example:
```al
codeunit 50180 "Posting Mgt."
{
  [CommitBehavior(CommitBehavior::Ignore)]
  [IntegrationEvent(false, false)]
  procedure OnBeforeFinalizePosting()
  begin
  end;

  procedure PostDocument()
  begin
    // do work
    OnBeforeFinalizePosting();
    // do more work
    Commit();
  end;
}
```

Why this matters:
- subscribers may contain third-party code
- without protection, a subscriber could call `Commit()` in the middle of your business process
- that could break atomicity and leave partially persisted data

So `CommitBehavior` is often used to protect important transaction boundaries in extensible code.

### 6. Scope rules to remember
`CommitBehavior` only applies:
- to the method scope where it is declared
- to explicit `Commit()` calls

Important official nuance:
- it does **not** apply to implicit commits performed as part of `Codeunit.Run`

That is an exam trap.

So if the question is:
- “Does `CommitBehavior` block every possible database commit?”

the safe answer is:
- no, it controls explicit `Commit()` calls in method scope, not every possible commit mechanism

### 7. Nested scope behavior
You can only make commit behavior more restrictive, not less restrictive.

Practical meaning:
- if a parent scope effectively behaves like `Error`, a child method cannot relax that to `Ignore`
- the stronger restriction wins

So think of it as:
- commit restrictions can flow downward
- child code cannot weaken a stricter outer rule

### 8. Typical options and when to choose them
Use `CommitBehavior::Ignore` when:
- you want to silently suppress explicit commits
- you want subscriber code or helper code to continue running, but without persisting mid-way

Use `CommitBehavior::Error` when:
- a commit inside that scope would be a real bug
- you want to fail fast and make the violation obvious

Simple interpretation:
- `Ignore` = protective and tolerant
- `Error` = protective and strict
---

## 44. What does the “AllowScheduling” option in the report mean?

### 1. What it is
`AllowScheduling` is a report property that determines whether the report can be scheduled to run in the background.

Example:
```al
report 50190 "Customer List Export"
{
  UsageCategory = ReportsAndAnalysis;
  ApplicationArea = All;
  AllowScheduling = true;
}
```

Default:
- `true`

### 2. What the user sees
If `AllowScheduling = true`:
- the report request page offers the `Schedule` action from `Send to`
- the user can choose a date/time to run the report later in the background

If `AllowScheduling = false`:
- the `Schedule` action is not available
- the report can still be run immediately, but not scheduled from the request page

So this property does **not** mean:
- “the report is background-only”

It means:
- “the report supports user scheduling from the request page”

### 3. What “scheduling” means here
Scheduling means the user does not have to run the report right now in the interactive session.

Instead, the user can:
- choose when it should run
- let it execute later in the background

Typical use cases:
- long-running reports
- reports sent to file/email/print later
- recurring operational reports users want to queue up

### 4. Important relation to request page UX
`AllowScheduling` also affects request page behavior together with `SaveValues`.

Very important rule:
- if `AllowScheduling = true` **and** `SaveValues = true`, the report supports multiple previews
- the request page stays open after preview, so users can change options and preview again

If either property is `false`:
- the report does not support multiple previews
- after preview, the request page closes
- users get `Preview and Close` instead of the normal repeatable preview experience

This is a common exam nuance.
---

## 45. What is ExecutionContext in launch.json?

### 1. What it is
`executionContext` in `launch.json` is a setting used for **snapshot debugging**.

It specifies what kind of snapshot session Visual Studio Code should establish.

Available values:
- `Debug`
- `DebugAndProfile`
- `Profile`

Example:
```json
{
  "name": "snapshotInitialize: Microsoft production cloud",
  "type": "al",
  "request": "snapshotInitialize",
  "environmentType": "Production",
  "environmentName": "production",
  "breakOnNext": "WebClient",
  "executionContext": "DebugAndProfile"
}
```

### 2. Where it is used
This setting is relevant for:
- `request: "snapshotInitialize"`

It is used when you initialize a snapshot debugging session against:
- cloud environments
- on-prem environments

It is **not** the main setting for normal:
- `launch`
- `attach`

So if the question is about standard publish/debug launch configurations, `executionContext` is usually not the key property there.

### 3. What the values mean
`Debug`:
- creates a snapshot mainly for debugging
- lets you inspect execution flow in the recorded snapshot
- focused on debugging rather than profiling output

`DebugAndProfile`:
- combines debugging and profiling capabilities
- useful when you want to inspect code flow and also analyze performance-related information

`Profile`:
- creates a profiling-oriented snapshot
- used when performance profiling is the main goal
- especially relevant with AL Profiler scenarios

Simple rule:
- `Debug` = debug
- `DebugAndProfile` = debug + profile
- `Profile` = profile only

### 4. Relation to AL Profiler
`executionContext` is closely related to profiling.

Important nuance:
- if you want to use the snapshot for profiling, `executionContext` must be `DebugAndProfile` or `Profile`

This is why the property often appears together with:
- `profilingType`
- `profileSamplingInterval`
- `snapshotVerbosity`

### 5. Typical related settings
In snapshot debugging, `executionContext` is often used together with:
- `breakOnNext` = which next session to hook into, for example `WebClient`, `WebServiceClient`, or `Background`
- `snapshotVerbosity` = how much execution detail to record
- `profilingType` = instrumentation or sampling, depending on profiling mode

So a good way to remember it is:
- `breakOnNext` tells **which session**
- `executionContext` tells **what kind of snapshot/profiling connection**
---

## 46. What is usePublicURLFromServer in launch.json?

### 1. What it is
`usePublicURLFromServer` is a `launch.json` setting that affects which base URL Visual Studio Code uses when opening/debugging Business Central.

It is mainly relevant for:
- on-prem development
- scenarios where the server's public URL and the developer's preferred URL are different

### 2. What it controls
This setting decides whether VS Code should use:
- the `PublicWebBaseURL` returned by the Business Central server

or

- the host specified in the `server` property in `launch.json`

So in simple terms:
- `true` = trust the server's public URL
- `false` = override that behavior and use the `server` value from `launch.json`

### 3. Why this exists
This solves a common local/on-prem development problem.

Example problem:
- you press `F5`
- Business Central opens using something like `http://some-server-name:48900`
- but you actually wanted `http://localhost:48900`

Without this setting, the server can redirect you to its configured public web base URL.

With:
```json
"usePublicURLFromServer": false
```

VS Code uses the host from your `launch.json` instead.

### 4. Typical example
```json
{
  "name": "Your own server",
  "type": "al",
  "request": "launch",
  "server": "http://localhost",
  "serverInstance": "BC250",
  "authentication": "Windows",
  "usePublicURLFromServer": false
}
```

Meaning:
- when debugging starts, VS Code does not rely on the NST `PublicWebBaseURL`
- it uses `http://localhost` from the `server` setting

### 5. When to use `true`
Use `true` when:
- the Business Central server is configured correctly with the right public URL
- users/devs should open the environment through that public endpoint
- reverse proxy / DNS / published external address should be respected

### 6. When to use `false`
Use `false` when:
- local development should open a different host than the server advertises
- `localhost` should be used instead of machine name
- the server's public URL is inconvenient or wrong for your debugging setup
- you want the `server` field in `launch.json` to win
---

## 47. What is ODataKeyFields on api page?

### 1. What it is
`ODataKeyFields` is a page property that defines which field or fields are used as the OData key for identifying a record through the endpoint.

It is especially important on:
- API pages
- pages exposed through OData

Example:
```al
page 50200 CustomerApi
{
  PageType = API;
  APIPublisher = 'adatum';
  APIGroup = 'sales';
  APIVersion = 'v1.0';
  EntityName = 'customer';
  EntitySetName = 'customers';
  SourceTable = Customer;
  ODataKeyFields = SystemId;
}
```

### 2. What it controls
`ODataKeyFields` determines how a single record is addressed in the URL.

So this property controls:
- which field acts as the public key in the OData/API endpoint
- how Business Central resolves requests for one specific entity

Typical effect:
- collection URL = `/customers`
- single-record URL = `/customers(<key>)`

If `ODataKeyFields = SystemId`, the key in the URL is based on `SystemId`.

### 3. Why it matters so much on API pages
On API pages, the external consumer needs a stable way to identify one entity.

That is why `SystemId` is very commonly used:
- it is globally unique
- it is stable
- it is better for integrations than business fields that can change

So the exam-safe practical answer is:
- `ODataKeyFields` defines the external record identifier used by the OData/API endpoint
- on modern API pages, `SystemId` is usually the best choice

### 4. Important difference from table primary key
This is a very important nuance.

`ODataKeyFields` does **not** change:
- the primary key of the source table
- database storage structure
- table indexing by itself

It only changes:
- which field(s) the OData/API endpoint uses as the key in the URL and entity identification

So:
- table PK = internal table/database key definition
- `ODataKeyFields` = public OData/API identification key

These are related concepts, but not the same thing.

### 5. Can it contain more than one field?
Yes.

You can define multiple fields if the endpoint should identify a record by a composite key.

Conceptually:
```al
ODataKeyFields = "Document Type", "No.";
```

But in practice for API pages:
- a single stable field such as `SystemId` is usually cleaner and safer for integrations
---

## 48.  What is Read Scale-Out in business central? how it works? where can it be configured?

### 1. What it is
Read Scale-Out means Business Central can route some **read-only workloads** to a read-only replica of the database instead of always using the primary read-write database.

In database terms:
- primary database = read/write
- replica/secondary = read-only copy used for reads

### 2. How it works in Business Central
Business Central can use a read-only replica when the workload is clearly intended for reading only.

The key mechanism is:
- `DataAccessIntent = ReadOnly`

This tells the server:
- “if a read-only replica is available, try to use it for this workload”

Important nuance:
- this is a **hint**, not an absolute guarantee
- if no replica is available, Business Central can still use the primary database

So the safe interpretation is:
- `ReadOnly` enables routing to a replica when supported
- `ReadWrite` means use the primary database

### 3. Which object types use it
In practice, this feature is mainly relevant for:
- reports
- API pages
- queries exposed through OData/API

Important nuance:
- for pages, `DataAccessIntent` only has effect on pages of type `API`
- for queries, it matters when the query is exposed through OData/API
- for reports, it applies to report execution when the server can run it against a read-only replica

Example:
```al
report 50210 "Sales Analysis"
{
  UsageCategory = ReportsAndAnalysis;
  ApplicationArea = All;
  DataAccessIntent = ReadOnly;
}
```

API page example:
```al
page 50211 CustomerApi
{
  PageType = API;
  SourceTable = Customer;
  Editable = false;
  DataAccessIntent = ReadOnly;
}
```

### 4. What happens if code tries to write
If the workload is running against a read-only replica:
- `Insert`
- `Modify`
- `Delete`

are not allowed.

If code attempts write operations there:
- Business Central throws a runtime error/exception

So `Read Scale-Out` is for:
- viewing
- reporting
- querying

It is not for:
- posting
- updates
- business processes that must change data

### 5. Where can it be configured?
There are two levels to remember.

#### Developer level
In AL, use:
- `DataAccessIntent` property on supported objects

Typical values:
- `ReadOnly`
- `ReadWrite`

#### Admin level
Admins can override predefined data access intent for supported objects in the client using:
- `Database Access Intent List`

This lets admins control whether certain reports, API pages, or queries should prefer read-only access.

### 8. SaaS vs on-prem
This is an important exam distinction.

#### Business Central online
In SaaS, Microsoft manages the platform and read scale-out support is available as part of the service architecture.

From the customer/admin point of view:
- you do not configure Azure SQL replicas directly
- you mainly control usage through object design and admin data access intent settings

#### Business Central on-prem
On-prem, the infrastructure must support replicas.

That means configuration depends on:
- SQL Server / database replica setup
- Business Central Server configuration
- environment architecture prepared by admins/infrastructure team

So on-prem has a bigger infrastructure/configuration responsibility than SaaS.
