# Web integration

The web integration feature is intended to simplify usage of the Pipeline API
in websites/applications that are built using a particular web framework.

The exact details will vary significantly based on the web framework that
is being used. The capabilities and common usage of the target web framework
will need to be fully understood so that the integration is in keeping with that
ecosystem, rather than simply repeating what worked for some other
language/framework.

Some common tasks that the web integration performs are:

- Creation of Pipeline on start-up.
- Manage Flow Data lifecycle
  - Create Flow Data when an HTTP request comes in
  - Populate Evidence values and call 'Process'
  - Make the processed Flow Data easily accessible to other parts of the
    application so the results can be used.
  - Handle [resource cleanup](resource-cleanup.md) once request handling is
    completed.
- Handling requests for [client-side](#client-side-features) functionality.
- Set HTTP response headers to request additional information if needed.

## Flow Data and threads

The web integration creates one Flow Data for each request, and disposes of
it when the request ends. An application MUST NOT use a Flow Data from two
threads at once, as
[thread safety](thread-safety.md#general-rules-for-parallel-operation)
describes. Most web frameworks run each request's code one step at a time,
so an application only puts a Flow Data on two threads at once when it hands
work from a request to other threads or tasks, or keeps the Flow Data after
the request has ended.

Every web integration example, and the documentation of every web
integration, MUST say that a Flow Data cannot be used by two threads at once,
and MUST show it. For example, an example that hands work to another thread or
task reads the values it needs from the Flow Data into its own variables
first, and passes those values rather than the Flow Data.

## Pipeline configuration

The web integration makes use of several Flow Elements in order to support
[client-side](#client-side-features) functionality.

Where the web integration is responsible for creation of the Pipeline, it
will also need to ensure that these additional Flow Elements are present.

- The [Sequence Element](../pipeline-elements/sequence-element.md) MUST be
  present. If not, it MUST be added as the first element in the Pipeline.
- The [JSON Builder Element](../pipeline-elements/json-builder.md) MUST be
  present. If not, it MUST be added immediately before the JavaScript Builder
  Element.
- The [JavaScript Builder Element](../pipeline-elements/javascript-builder.md)
  MUST be present. If not, it MUST be added after all other elements except
  the [Usage Sharing Element](../pipeline-elements/usage-sharing-element.md#position-in-the-pipeline),
  which is always last.

Another Flow Element is needed to allow the web integration to automatically
set HTTP response headers.

- The [Set Headers Element](../pipeline-elements/set-headers-element.md) MUST
  be present. If not, it MUST be added after all other elements except the
  [Usage Sharing Element](../pipeline-elements/usage-sharing-element.md#position-in-the-pipeline),
  which is always last.

Note that Set Headers Element does not interact with JavaScript Builder Element,
etc. Consequently, it doesn't matter which of the two comes later, as long as
both are added after any non-core Elements and before the Usage Sharing
Element.

For all of these elements, there MUST be configuration options to allow
users to prevent them being added (or disable them) if they wish to do so.

## Populating Evidence

The web integration SHOULD automatically populate [Evidence](evidence.md) from
the web request.

It MAY use the Pipeline's [accepted Evidence](advertize-accepted-evidence.md)
feature to determine if individual values need to be added to Evidence or not.

A web integration SHOULD NOT read or parse parts of the web request for Evidence
that no Flow Element can accept, e.g. the body of a form. If a filter function
cannot rule out a prefix, count its Flow Element as accepting a key with that
prefix.

This does not apply to `server.http-request` below, which still has its form
parameters.

An alternative approach would be to wrap the web request structure itself as
Evidence, and hence defer processing until the Evidence is actually used.

Whichever approach it takes, the web integration MUST also add the web request
itself to Evidence under the key `server.http-request`, whether or not any
Flow Element accepts that key. The value is a read-only view of the request
with these named parts, and the web integration adds it on every request.

- headers
- cookies
- query
- session
- client IP address
- protocol
- method
- path

An implementation MAY add the query string, whole and undecoded. If the
integration cannot give the path as it was sent, the value MAY have the method
and the query string without it.

The [Usage Sharing
Element](../pipeline-elements/usage-sharing-element.md#accepted-evidence)
accepts no Evidence, and reads the request from this value instead, so that it
can share headers no other Flow Element accepts. As a whole it never takes part
in a cache key, the ETag or the Vary header, since no Flow Element accepts
`server.http-request`.

The [Agent Signature Element](../pipeline-elements/agent-signature-element.md)
MAY also use it to get the method, path, and query string when the Evidence is
missing any of them. If it does, the ETag covers those three values.

In any case, the list below illustrates the type of data that can be used
and the Evidence names they would be associated with.

- All HTTP headers. (Except cookies header) Key is `header.[header name]`
- All cookies. Key is `cookie.[cookie name]`
- All query string parameters. Key is `query.[parameter name]`
- All form parameters from POST requests. Key is `query.[parameter name]`
- Where there is an HTTP session object, data stored in the session. Key is `session.[value name]`
- Public client IP. Key is `server.client-ip`
- Request protocol. Can come from the request itself or headers such as
  `X-Origin-Proto` or `X-Forwarded-Proto`. Key is `header.protocol`. (The Agent
  Signature Element has [its own
  rule](../pipeline-elements/agent-signature-element.md#rebuilding-the-signature-base)
  for those headers)
- Request method. Key is `server.request-method`
- Request path. Key is `server.request-path`
- Request query string, whole and undecoded. Key is `server.request-query`
- Scheme of the connection, exactly `http` or `https`, or empty if the server
  cannot tell. Key is `server.request-scheme`

The three request line values (`server.request-method`, `server.request-path`
and `server.request-query`) MUST be supplied exactly as they appeared on the
request line, byte for byte, with no decoding and no normalisation. The [Agent
Signature Element](../pipeline-elements/agent-signature-element.md) rebuilds the
parts of a request that a signature covers and checks the signature against the
rebuilt text, so one changed byte makes a valid signature read as invalid. This
is also why the query string is carried whole under `server.request-query` as
well as decoded into the `query.[parameter name]` pairs, because the decoded
pairs lose the ordering and encoding of the original and cannot rebuild it. An
integration that supplies these keys MUST supply all three on every request,
with `server.request-query` empty when the request has no query string, so that
an absent key always means the integration does not supply the request line
rather than that the request had no query. A web integration that populates
Evidence through the Pipeline's [accepted
Evidence](advertize-accepted-evidence.md) feature only adds these values when an
element in the Pipeline asks for them, so a Pipeline without such an element
carries no new values.

Same for `server.request-scheme`. To find out, the integration asks the Pipeline
if each key is accepted and doesn't use the [published
list](advertize-accepted-evidence.md#published-list), which might not have it.

Request targets can also be a full address, e.g. `http://example.com/page?a=1`.
Take the path and query string from after the host. If there is no path,
`server.request-path` is either empty or `/` (the Agent Signature Element reads
empty as `/`). If an `http` or `https` target has no host (`http:/page`) then
`header.host` is missing or empty and the path is what follows the scheme. Use
the target as it was sent for all of this.

The integration (even one that can't supply the request line values) MUST supply
`server.request-scheme` whenever a Flow Element accepts it and the request came
over a connection, i.e. it was received by a web server or framework.

| The request                                              | `server.request-scheme` | `header.protocol`        |
|----------------------------------------------------------|-------------------------|--------------------------|
| Came over a secured connection                           | `https`                 | As the list above has it |
| Came over a connection that is not secured               | `http`                  | As the list above has it |
| Came over a connection, and the server cannot tell which | Empty                   | As the list above has it |
| Came over no connection                                  | Left out                | Left out                 |

`server.request-scheme` is the scheme of the connection itself. The integration
MUST NOT read it from a header, or from a request target that is a full address.
Some frameworks have a proxy setting that replaces the scheme they report with
the one from a header, such as ProxyFix, `UseForwardedHeaders` or
`RemoteIpValve`. The integration MUST use the scheme from before that, as
long as it can still be read. If the server only flags TLS when it is present, no
flag means `http`.

An empty value is only for servers known to give no TLS information at all, or
where the integration can tell that the scheme was replaced and the original is
gone. It MUST supply the empty value in those cases and MUST NOT take the scheme
from anything else. Flow Elements then treat the scheme as not known, and don't
fall back to `header.protocol`. (Our own choice, there is no RFC for this case)

If the integration can't tell whether the scheme was replaced then it passes on
the one it has. Sites with a proxy setting like that, or where the value is empty,
have to set the [fixed
scheme](../pipeline-elements/agent-signature-element.md#configuration-options)
for signatures that cover the scheme.

The integration and the Pipeline MUST keep the empty value, i.e. not treat it as
a missing key. The two have different cache keys and ETags.

Some integrations are also called without a request, e.g. from the command line.
To tell if there is one they MUST look for something only a request has, such as
a method or headers. The peer address alone is not enough, and a missing
sign of TLS says nothing either.

`server.request-scheme` and `header.protocol` MUST both be left out if there is
no connection. The integration MUST NOT default them, but does keep a
`header.protocol` that the caller added to the Evidence.

`server.request-scheme` and its values MUST be the same in every language. The
values MUST be in lowercase, see section 3.1 of [RFC
3986](https://www.rfc-editor.org/rfc/rfc3986#section-3.1): "the canonical form
is lowercase". Section 3.3 of [RFC
9112](https://www.rfc-editor.org/rfc/rfc9112#section-3.3) defines the two, "if
the request is received over a secured connection, the target URI's scheme is
'https'; if not, the scheme is 'http'".

## Setting response headers

The [Set Headers Element](../pipeline-elements/set-headers-element.md) will
produce an output that describes which response headers need to be set to which
values.

However, it has no access to the web request itself. Consequently, the web
integration logic will need to take this output and actually set the necessary
response headers.

Where the relevant headers are already set to some value, append the new
value, rather than replacing the existing value.

## Client-side features

There are two major client-side features that the web integration provides:

1. Enable the execution of JavaScript snippets which can be used to gather
   additional Evidence. Handle passing this data back to the Pipeline for
   processing.
2. Allow the user to access results of Pipeline processing in client side
   code.

### Access to results

Generally, this is achieved by adding a specific JavaScript include to the HTML
page. The web integration intercepts the request to this URL and serves a
JavaScript object that can be used to access the results from processing.

### JavaScript snippets

Elements can return Properties with a type of
[Javascript](properties.md#the-javascript-type). For these Properties,
the Property value contains JavaScript code that is intended to be
executed on the client device.

As these JavaScript Property values are part of the result set, they will
already be accessible in client-side code through the JavaScript include that
is discussed in the section above.

Therefore, in order to meet this requirement, the JavaScript include will need to:

1. Identify these JavaScript Property values
2. Execute the snippets
3. Call back to the server, including the results from the execution of the
   snippets
4. Use the result from the callback to update the result data set
5. Repeat if there are any JavaScript Property values in the new result set.
   (only repeat up to a configurable limit in order to avoid infinite loops)

### Flow Elements

These features are implemented using the web integration logic itself, along
with several Flow Elements:

- [Sequence Element](../pipeline-elements/sequence-element.md) - Used to
  prevent the infinite loops described in the section above.
- [JSON Builder Element](../pipeline-elements/json-builder.md) - Converts the
  Property values in the current Flow Data into a JSON data object.
- [JavaScript Builder Element](../pipeline-elements/javascript-builder.md) -
  Takes the output from JSON Builder Element and packages it within a JavaScript
  template.

### Intercepted Urls

In order for this to work, the web integration needs to intercept requests
to two urls. These SHOULD be configurable, but the default values are:

- `/51Degrees.core.js` - Serves the JavaScript produced by JavaScript Builder Element.
- `/51dpipeline/json` - Serves the JSON produced by JSON Builder Element.

#### Client-side caching

Where possible, we want to prevent the client from evaluating JavaScript or
making requests unnecessarily. To achieve this, the web integration will
need to include logic to set HTTP cache control headers when responding to
requests to these intercepted endpoints.

##### Storing results of POST requests

Requests to the JSON endpoint will be POST requests, as opposed to the GET
requests made to the JavaScript endpoint.

This is a problem because most browsers do not consider POST requests to be
cache-able and will not respect cache headers.

The reference implementations work around this by using the session storage
API. See the
[JavaScript Builder Element](../pipeline-elements/javascript-builder.md#session-storage-caching)
for more details.

##### Cache header detail

The HTTP response headers that MUST be set for the JSON and JavaScript endpoints
are as follows. The Pipeline Evidence key filter is the union of the accepted
Evidence of the Pipeline's Flow Elements, and a Flow Element accepts only the
Evidence that can change its results ([Advertise accepted
Evidence](advertize-accepted-evidence.md#flow-elements)), so the ETag ([RFC 9110
section 8.8.3](https://www.rfc-editor.org/rfc/rfc9110#section-8.8.3)) and the
Vary header ([RFC 9110 section
12.5.5](https://www.rfc-editor.org/rfc/rfc9110#section-12.5.5)) cover only those
keys. The Usage Sharing Element accepts none. `If-None-Match` changes no result,
so no Flow Element accepts it, and a revalidation's ETag is the same as the one
it sends.

The filter also has any exceptions named on a Flow Element's page. All of the
filter's keys go into the ETag, but Vary only gets the headers that [the Flow
Elements give for it](advertize-accepted-evidence.md#vary-header).

| **Header**     | **Values**                                                                          | **Purpose**                                                                                             |
|----------------|-------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| Cache-Control  | max-age=1800 private                                                                | Cache item lifetime is 30 minutes. Only local client caches can cache this content.                  |
| Vary           | the headers the Flow Elements [give for it](advertize-accepted-evidence.md#vary-header) (e.g. User-Agent) | Let the cache know that if one of these headers changes, the cached content will need to be re-fetched. |
| ETag           | Weak entity tag `W/"<hash>"` of the Evidence values in the Evidence key filter, as the request supplied them (see below) | Assists caches in re-validating expired content                                                         |
| Content-Type   | application/x-javascript or application/JSON                                        | Indicate the type of content being returned                                                             |
| Content-Length | Content length in bytes                                                             | Indicate the expected length of the content                                                             |

In order to validate the ETag, the JSON and JavaScript endpoints will need to check for
an 'If-None-Match' header in the request. This will be sent when a cached item’s
lifetime has expired and the cache needs to check if what it holds is still
valid.

If the value in the 'If-None-Match' header matches the calculated ETag value for
the current request, then the content in the cache is still valid and the
endpoint does not send it again. Which status code it sends depends on the
method, as described below.

The ETag depends on the Evidence alone, as the request supplied it (see
below), so the endpoint can compare the 'If-None-Match' header with the ETag
before the Pipeline processes the request. It MUST do so, and MUST NOT process
a request whose 'If-None-Match' header matches. Running the Pipeline is how the
endpoint performs the request method, and
[RFC 9110 section 13.2.1](https://www.rfc-editor.org/rfc/rfc9110#section-13.2.1)
says a server "MUST evaluate received request preconditions ... just before it
would process the request content (if any) or perform the action associated
with the request method".
[Section 13.1.2](https://www.rfc-editor.org/rfc/rfc9110#section-13.1.2) says
that when an If-None-Match condition evaluates to false the server "MUST NOT
perform the requested method".

The ETag MUST be calculated from the Evidence values in the Pipeline's Evidence
key filter exactly as the request supplied them, before any Flow Element has
added or replaced a value. A Flow Element MAY add Evidence while it processes,
as [Adding Evidence values](evidence.md#adding-evidence-values) describes, and
the [Sequence Element](../pipeline-elements/sequence-element.md#process) adds a
new `query.session-id` and an incremented `query.sequence` on every request. A
hash of the Evidence after processing would therefore differ on every request,
and a revalidation would never get a 304 status code. The web integration
MUST keep the supplied values and calculate the ETag from them, both for the
response and for the 'If-None-Match' comparison.

The same Evidence MUST give the same ETag in every process running the same
build of the Pipeline API. A browser revalidates with the ETag it kept, and its
request can reach a server that has restarted since, or another server behind a
load balancer. A hash that is keyed afresh in each process, such as .NET's
`string.GetHashCode`, gives a different ETag in every process, so a browser's
revalidation never matches and it gets the full response every time.

The ETag MUST be sent as a weak entity tag, `W/"..."`, because it is not a
strong validator.
[RFC 9110 section 8.8.1](https://www.rfc-editor.org/rfc/rfc9110#section-8.8.1)
says a strong validator "changes value whenever a change occurs to the
representation data that would be observable in the content of a 200 (OK)
response to GET". The ETag depends on the Evidence alone, so a data file update
that changes the JSON or JavaScript for the same Evidence leaves the ETag as it
was, and so can a new version of the package.
[Section 8.8.3](https://www.rfc-editor.org/rfc/rfc9110#section-8.8.3) says
such an entity tag MUST be marked weak with the prefix `W/`, which is case
sensitive. The endpoint compares the 'If-None-Match' header with the weak
comparison that
[section 13.1.2](https://www.rfc-editor.org/rfc/rfc9110#section-13.1.2)
requires, in which two entity tags match when their quoted parts are the same,
with or without `W/` on either, so a revalidation still matches.

A response to a request whose processing recorded errors, in the Flow Data
errors collection described under
[Process function](exception-handling.md#process-function), differs from the
table above in two rows. It MUST carry `Cache-Control: private, no-cache` and
MUST NOT carry an ETag. `private` keeps the response out of shared caches, as
the table's value does for every other response, because a shared cache may
otherwise store a response made for one visitor
([RFC 9111 section 5.2.2.7](https://www.rfc-editor.org/rfc/rfc9111#section-5.2.2.7),
[section 3](https://www.rfc-editor.org/rfc/rfc9111#section-3)). A browser may
keep a `no-cache` response as long as it asks the server before using it again
([section 5.2.2.4](https://www.rfc-editor.org/rfc/rfc9111#section-5.2.2.4)),
and it asks with the ETag it kept. With no ETag it has
nothing to revalidate with, so its next request gets a full response, built
once processing works again, rather than a 304 that keeps the faulty one.

The same headers are sent when the request carried a value whose key the
Pipeline accepts by the time the headers are set but which is not in the
Evidence, and when a Flow Element does not yet know which Evidence it accepts.

The ETag depends on the Evidence alone, so a request whose 'If-None-Match'
header matches the ETag gets the same status code when processing would record
errors as at any other time. As [RFC 9110 section
13.1.2](https://www.rfc-editor.org/rfc/rfc9110#section-13.1.2) requires, the
answer is a 304 status code (Not Modified) to a GET or HEAD request and a 412
status code (Precondition Failed) to any other method, such as a POST to the
JSON endpoint. So a browser that holds a good response to a GET request keeps it
through an outage. There are two cases where no 'If-None-Match' header matches
and the request is processed:

- A Flow Element does not yet know which Evidence it accepts, so the ETag cannot
  be calculated.
- The request carried a value whose key the Pipeline accepts, but the value is
  not in the Evidence. An ETag made from the rest could match one made from all
  of it.

A 304 response has no content, and MUST carry each of the Cache-Control, Vary
and ETag headers, and the Content-Location, Date and Expires headers, that a 200
response to the same request would carry
([RFC 9110 section 15.4.5](https://www.rfc-editor.org/rfc/rfc9110#section-15.4.5)).
Because a matching request is not processed, its 304 carries the headers in
the table above, which are the ones a 200 to the same request carries when its
processing records no errors. That holds during an outage too, so a browser
that holds a good response keeps it, and its cache keeps the ETag and
`max-age`.
A cache finds the response it holds by the ETag and updates that response's
headers from these
([RFC 9111 section 4.3.4](https://www.rfc-editor.org/rfc/rfc9111#section-4.3.4)).

Caching, whether by the browser with the ETag or in session storage, could
lead to responses that are not strictly
correct if the JavaScript snippet is getting data values that might change over time.
For example, if we're using JavaScript to get location and the user has moved then
session storage will still contain the previous location lookup response.
In practice this seems unlikely to cause any real issues, as long as the cache
max-age is not too long. Max-age SHOULD be configurable to allow this to be addressed
if it is found to be an issue for a particular client.
