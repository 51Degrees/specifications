# Cloud Request Engine

Cloud Engines offload their processing to a remote system. This reduces
resource requirements and avoids the complexities of some local
Engines (For example,
[Device Detection on premise](../../device-detection-specification/pipeline-elements/device-detection-on-premise.md)
has a native component that requires additional dependencies that
can be difficult to get running in some environments)

The Pipeline API splits this cloud processing over two separate types of
Engine:

- Cloud Request Engine - The subject of this section, makes an HTTP
  call to a remote service and makes the raw JSON response available
  by adding it to its Aspect Data.
- [Cloud Aspect Engine](cloud-aspect-engine.md) - Designed to be swapped
  out with an equivalent On-premise Engine. Takes the raw JSON response
  from the Cloud Request Engine's Aspect Data and deserializes it to
  populate its own Aspect Data, which is interface compatible
  with the Aspect Data from the On-premise Engine.

The following diagram illustrates this process with a Device Detection
Cloud Engine:

![Cloud Engine flow](../images/Device%20Detection%20Cloud%20Engine.png)

A Pipeline will usually have a single Cloud Request Engine, but might have
multiple Cloud Aspect Engines - for example, a Location Cloud Engine,
Device Detection Cloud Engine, etc.

This approach is taken in order to allow Cloud Engines to behave as
similarly as possible to On-premise Engines from the user point of view,
while limiting the number of HTTP requests to the remote
server to one per Flow Data, regardless
of the number of different Aspects that are involved. This is important
for performance as the HTTP request time is the majority of the time
taken in many scenarios.

## Credentials

A request to the remote server is authenticated with either a Resource Key or
a License Key. Which of the two is supplied also decides whether the Engine
has to be told which Properties to ask for, because the two credentials carry
different information.

### Resource Key

A Resource Key is a token that serves both to authenticate a request to the
remote server and to specify which Property values are returned in the
result. Resource Keys are created using the
[51Degrees Configurator](https://51degrees.com/documentation/_concepts__configurator.html?utm_source=github&utm_medium=docs&utm_campaign=specifications&utm_content=pipeline-specification-pipeline-elements-cloud-request-engine.md&utm_term=resource-key).
See [Resource Key documentation](https://51degrees.com/documentation/_info__resource_keys.html?utm_source=github&utm_medium=docs&utm_campaign=specifications&utm_content=pipeline-specification-pipeline-elements-cloud-request-engine.md&utm_term=resource-key)
for more information.

A Resource Key is public by design, because it travels to the browser inside
a script URL, so everything the key carries is given away on every request
made with it. A caller that runs only on the server and does not need the key
in the browser SHOULD therefore use a License Key instead and name the
Properties it wants, so that the credential stays on the server and each
request returns only what that request needs.

The Resource Key is sent to the remote server using the key `resource`.

### License Key

A License Key is the credential held by the server and never published to the
browser. Unlike a Resource Key it names no Properties of its own, so a caller
that authenticates with a License Key alone MUST also supply the list of
Properties it wants. See [Requested Properties](#requested-properties).

The License Key is sent to the remote server using the key `license`. The
server also reads `licence` as another spelling of `license`, but the Engine
always sends `license`. The License Key MAY be sent alongside a Resource Key.
The remote server then uses both the licence behind the Resource Key and the
License Key given, and the response holds every Property the Resource Key
carries plus the [Requested Properties](#requested-properties) the License Key
grants. This serves a Resource Key for normal use that now and then needs
another License Key, for example to get a 51Did whose `id.usage` is standard
or personal.

The License Key is a license key for the purposes of
[logging](../features/logging.md#license-keys), so it MUST NOT appear in full
in a log entry or an error message.

### Requested Properties

Requested Properties is the list of Properties the caller wants in the
response. It is sent to the remote server using the key `values`, as a comma
separated list of fully qualified Property names, for example
`device.ismobile,device.iscrawler`.

The remote server honors that list whenever the request carries a License
Key. With a License Key alone the response holds only the Requested
Properties. With a License Key beside a Resource Key it holds every Property
the Resource Key carries plus the Requested Properties the License Key grants.
With a Resource Key and no License Key, each requested Property is added to
the Properties the Resource Key carries. One that the licence behind the
Resource Key does not grant is answered as null, with a `nullreason` saying
the Property is a paid feature that needs a License Key, and a name that is
not a Property is not returned.

This was measured against `cloud.51degrees.com`, asking for one Property and
varying only the credential. The exact counts depend on the keys used, so two
separate measurements are given:

| **Measurement**   | **Credential** | **Properties returned** | **Bytes** |
|-------------------|----------------|-------------------------|-----------|
| 20 September 2026 | Resource Key   | 15                      | 488       |
| 20 September 2026 | License Key    | 1                       | 37        |
| 21 September 2026 | Resource Key   | 17                      | 2,313     |
| 21 September 2026 | License Key    | 1                       | 42        |

In the second measurement the Resource Key response was byte for byte
identical to the same request sent with no `values` at all. Which Property was
asked for that day was not recorded. The measurement of 10 November 2026 below
shows that the list is not ignored under a Resource Key, because a requested
Property the Resource Key already carries leaves the answer unchanged, whilst
one it does not carry is added.

Measured again on 10 November 2026, a Resource Key carrying device and
location Properties, sent with a License Key and
`values=ip.RegisteredName,ip.Country`, gave the Resource Key's device and
location answers plus an IP Intelligence answer holding exactly the two
requested Properties. The same two keys with no `values` gave only the
Resource Key's answers.

Measured again on 10 November 2026 with a free Resource Key and a License
Key, asking for one device Property each time:

| **Credentials**                | **values**              | **Device Properties** | **HardwareVendor**                         |
|--------------------------------|-------------------------|-----------------------|--------------------------------------------|
| Resource Key                   | none                    | 14                    | absent                                     |
| License Key                    | `device.HardwareVendor` | 1                     | a value                                    |
| Resource Key and License Key   | `device.HardwareVendor` | 15                    | a value                                    |
| Resource Key                   | `device.HardwareVendor` | 15                    | null, with the paid feature `nullreason`   |
| Resource Key                   | `device.IsMobile`       | 14                    | absent, and `ismobile` is unchanged        |

The remote server builds the answer this way by design. It adds the licence
behind the Resource Key to any License Key the request carries, and the
Properties the Resource Key was created with to any Requested Properties, and
then answers each Property the combined licences grant and gives the rest as
null with a `nullreason`.

### Accepted combinations

The following table gives every combination and whether it is valid. "Yes" in
the Requested Properties column means a non-empty list. A value that is empty
or is only whitespace counts as absent.

| **Resource Key** | **License Key** | **Requested Properties** | **Valid** | **Reason**                                                                             |
|------------------|-----------------|--------------------------|-----------|----------------------------------------------------------------------------------------|
| Yes              | No              | No                       | Yes       | The Resource Key already states which Properties it carries.                           |
| Yes              | Yes             | No                       | Yes       | The response holds what the Resource Key carries, and the License Key adds no Property.|
| Yes              | Yes             | Yes                      | Yes       | The response adds the Requested Properties the License Key grants.                     |
| No               | Yes             | Yes                      | Yes       | The License Key names no Properties, so the caller names the ones it wants.            |
| No               | Yes             | No                       | **No**    | The remote server answers 400 to such a request, so every request would fail.          |
| Yes              | No              | Yes                      | Yes       | Each requested Property is added, as null with a reason where no licence grants it.    |
| No               | No              | Either                   | **No**    | There is nothing to authenticate with, and the remote server answers 401.              |

An Engine MUST refuse an invalid combination when it is built, in its builder
or constructor, rather than when a request is made. Two reasons:

- A License Key with no Requested Properties would otherwise fail every single
  request the Engine ever made. Catching it at build time turns a complete
  failure in production into one configuration error that a deployment sees
  once, before it serves anybody.
- Refusing at build time means the [Cloud Aspect Engines](cloud-aspect-engine.md)
  that follow always receive an answer, so a mistake in configuration never
  surfaces on the path that serves a request.

The error raised MUST explain why the combination cannot work rather than
restating the rule. For example, a License Key with no Requested Properties
is refused because the remote server answers 400 to every such request, so
every request the Engine made would fail.

## Accepted Evidence

Accepted Evidence is dependent on the supplied Resource Key. It is what the
Engine advertises to the Pipeline, for example for the web `Vary` header, and
it does not limit the Evidence the Engine sends, as
[Processing](#processing) says.

The Engine MUST leave out of its accepted Evidence the keys that
[Processing](#processing) always leaves out of the request, no matter which Flow
Element accepts them, even if the server lists them. The page id,
`humanconfidencepage`, is the exception, because the Engine reads it itself.

The Engine will make a request to its remote server to get this information.  The Engine
resolves it when it is built, retrying on first use only after a transient failure, see the
[start-up activity](#start-up-activity).

The `evidencekeys` request needs no credential, so an Engine built on a
License Key alone still resolves its accepted Evidence in the normal way.

## Element Data

The Element Data key is `cloud-response`. The
[JSON Builder](json-builder.md#process) leaves this Element Data out of its
output by that key.

| **Name**      | **Type** | **Description**                                   |
|---------------|----------|---------------------------------------------------|
| json-response | string   | The raw JSON response body from the HTTP request. |

`json-response` is a [lazy property](../features/thread-safety.md#lazy-properties)
whose task is the HTTP request the Engine starts while it processes, as
[processing](#processing) describes.

An example of the JSON response received from the server:

```json
{
  "device": {
    "hardwarevendor": "Apple",
    "hardwaremodel": "iPhone 14 Pro Max",
    "hardwarename": [
      "iPhone 14 Pro Max"
    ],
    "platformvendor": "Apple",
    "platformname": "macOS",
    "platformversion": "Unknown",
    "iscrawler": false,
    "javascripthardwareprofile": null,
    "javascripthardwareprofilenullreason": "None of the results contain a value for the requested property.",
    "devicetype": "SmartPhone",
    "setheaderbrowseraccept-ch": "Sec-CH-UA,Sec-CH-UA-Full-Version-List,Sec-CH-UA-Mobile,Sec-CH-UA-Platform",
    "setheaderhardwareaccept-ch": "Sec-CH-UA-Model,Sec-CH-UA-Mobile",
    "setheaderplatformaccept-ch": "Sec-CH-UA-Platform,Sec-CH-UA-Platform-Version"
  },
  "javascriptProperties": [
    "device.javascripthardwareprofile"
  ],
  "warnings": [
    "Low entropy client-hints were supplied in the evidence, but high-entropy client-hints were not.\nThis will lead to less accurate results, and indicates that permissions were not set correctly in the original response to the browser.\nFor more info on client-hint permissions, see http://51degrees.me/documentation/_device_detection__features__user_agent_client_hints.html."
  ]
}
```

## Start-up activity

There were design issues with a previous revision of this specification, and the
design of start-up activity has been revised. The implementation should follow
the revised design below for all APIs. The withdrawn fully lazy design and the
reasons it was wrong are kept at the end for context.

### Revised design (eager discovery at build time, transient-failure fallback)

On start-up the Engine resolves, for the configured credentials, the accessible
Properties (from the [configured](#configuration-options) `accessibleproperties`
endpoint) and the accepted Evidence keys (from `evidencekeys`). The Engine MUST
attempt both discovery requests when it is built (in its builder or constructor),
and MAY make them in parallel, so that in the normal case a built Engine is fully
initialised and immediately ready to process Flow Data.

The result from `accessibleproperties` populates a publicly accessible (read
only) collection describing the data and Properties expected from the cloud
service for this Resource Key. [Cloud Aspect Engines](cloud-aspect-engine.md) use
it to populate their Property metadata collections. The result from `evidencekeys`
populates the [accepted Evidence](#accepted-evidence) for the Engine.

How a discovery failure at build time is handled depends on its class:

- **Definitive configuration errors** - an HTTP 4xx response to a discovery
  request (for example an invalid Resource Key) - MUST fail the build with a
  critical error. Retrying with the same configuration can never succeed, so
  the Engine fails fast with a clear error at start-up instead of surfacing the
  misconfiguration on the first request.
- **Transient failures** - the service unreachable (DNS or connection failure),
  a timeout, or an HTTP 5xx response - MUST NOT fail the build. The Engine MUST
  log a warning, complete the build, and retry discovery on first use. Failures
  of those first-use retries are process-time failures, so
  [`SuppressProcessExceptions`](../features/exception-handling.md) applies to
  them as to any other processing error.

A temporary cloud outage at construction time therefore cannot prevent the
application from starting, while a misconfiguration surfaces immediately.

See [HTTP requests](#http-requests) for general details on HTTP request handling.

### Discovery under a License Key

An Engine built on a License Key alone MUST make the `accessibleproperties`
request with the License Key, sent as `license` in the body of a POST request
rather than in the URL, so that the key stays out of request logs. The remote
server answers it with every Property the License Key entitles, as it answers
a Resource Key with the Properties the key carries. Measured against
`cloud.51degrees.com` on 10 November 2026, it answers 200 to a License Key
alone, for both GET and POST, listing eight products. The Engine resolves its
accepted Evidence from `evidencekeys` as described above.

[Cloud Aspect Engines](cloud-aspect-engine.md) then take their Property
metadata from that answer, as they do under a Resource Key. Implementations
MUST NOT manufacture Property metadata from the
[Requested Properties](#requested-properties) list instead, because the type
of each Property would be unknown and a wrong type is worse than none.

### Consequences for consumers of the Engine

Discovery normally succeeds at build time. The headers for the web `Vary`
header, the keys and Properties that the SetHeaders element reads (client-hints
`Accept-CH`) and the Property metadata can then be read from the Engine while
the Pipeline is being assembled, and are correct and complete before the first
request.

After a transient discovery failure, the built Engine advertises empty accepted
Evidence and empty Property metadata until a first-use retry succeeds. Consumers
of this information therefore MUST tolerate it being temporarily absent and MUST
NOT permanently cache an empty result obtained before discovery has completed.

### Resilience

The concern that originally motivated lazy loading (an outage of the 51Degrees
cloud must not bring the customer service down) is met by the transient-failure
fallback above rather than by deferring all discovery.

In addition, implementations SHOULD allow an Engine to be built from a
previously obtained, persisted copy of the discovery results (the accepted
Evidence keys and the accessible Properties, which depend only on the
configured credentials). When supplied, the builder uses it and makes no cloud request, so the
Pipeline can be built offline and a short-lived or frequently-restarted host
(for example a serverless or edge / WebAssembly runtime) need not call the
cloud on every cold start. The persisted copy is read back from the builder
after a successful build.

### Why the fully lazy design was withdrawn

A previous revision deferred the `accessibleproperties` and `evidencekeys`
requests to the first `Process` call ("lazy" discovery) unconditionally, so
that a [`SuppressProcessExceptions`](../features/exception-handling.md)
Pipeline could absorb a cloud outage at start-up rather than failing
construction.

That design has been withdrawn, because it left a "built" Engine that was not
ready to process Flow Data even when the cloud was perfectly healthy:

- Construction did not mean ready. A built Engine reported an empty
  accepted-Evidence filter and empty Property metadata until its first `Process`,
  which is a broken abstraction.
- Consumers that read the Engine when the Pipeline is assembled, before any
  `Process`, saw nothing. Client-hints `Accept-CH` headers, for example, did not
  work on the first request. The SetHeaders element and the web `Vary` header
  use the Engine's advertised keys and Properties at Pipeline-build time, and
  these were empty under lazy loading.
- Metadata introspection before the first `Process` returned wrong, empty answers.
- It hid configuration errors: an invalid Resource Key only surfaced on the
  first request, in whatever context happened to trigger it, instead of at
  start-up.

The revised design keeps first-use retry only as the fallback path for
transient outages; it is no longer the normal start-up behaviour.

### Impact on implementations

Every SDK that adopted the withdrawn lazy design MUST warm discovery at Engine
construction as described above: attempt both requests at build time, fail the
build on a definitive configuration error, and fall back to first-use retry
only after a transient failure. This is a small, localised change to the Cloud
Request Engine. Adding the optional persisted-state constructor described
above is recommended so a Pipeline can also be built entirely offline.

## Processing

The Engine processes Flow Data by making an HTTP request to the server with the
Evidence values in the Flow Data, minus the exclusions in this section. The HTTP
API used for access to 51Degrees servers is defined at
<https://cloud.51degrees.com/api-docs/index.html>.

The Engine builds the request from the Evidence while it processes, on the
thread that processes the Flow Data. It then starts the HTTP request, adds its
Element Data with `json-response` as a
[lazy property](../features/thread-safety.md#lazy-properties) whose task is
that request, and returns without waiting for the response. Every reader of
`json-response`, including the
[Cloud Aspect Engines](cloud-aspect-engine.md#processing), waits on that task.
The task holds only the request it was given, and never reads the Flow Data.
Where the request fails, every reader waiting on the task gets the failure,
as [lazy properties](../features/thread-safety.md#lazy-properties) describes.
The first reader to meet the failure while the Flow Data is still being
processed MUST record it once in the Flow Data's errors, as an error of the
Cloud Request Engine and not of the reader, under the errors lock where the
reader is a member of a parallel group, so that
[exception handling](../features/exception-handling.md#lazy-properties)
treats it as a failure of the Cloud Request Engine's processing. A failure
met once processing has finished cannot be recorded, because writes to a
finished Flow Data fail, so it reaches only the reader, as an error from the
read.

Where a package cannot run a task in the background, as PHP cannot, there is
no task. The Engine makes the request and waits for the response while it
processes, as [lazy properties](../features/thread-safety.md#lazy-properties)
describes, so a failed request is recorded as the Cloud Request Engine's own
error, as
[exception handling](../features/exception-handling.md#process-function)
describes.

The Engine does not limit the request to the
[accepted Evidence](#accepted-evidence) that the `evidencekeys` request
returns, so it also sends Evidence the server does not list. What the server
uses changes over time, and knowing about the other Evidence is important to
continued optimization.

The request MUST NOT carry Evidence that the [Usage Sharing
Element](usage-sharing-element.md) never shares. This means that the remote
server gets no more than usage sharing could send it, except for `id.email`,
`id.salt`, and `humanconfidence` (see below). The same rules apply here, with or
without a Usage Sharing Element in the Pipeline.

[What is never shared](usage-sharing-element.md#what-is-never-shared) has the
list, being every key for which the usage sharing filter function always returns
false, even when all Evidence is shared. Matching is case-insensitive here too.
The Engine MUST therefore leave out of the request:

- `header.cookie`, the Cookie header of the request, matched as the whole key or
  after a `.`.
- `authorization` and `proxy-authorization`, matched as the whole key or after a
  `.`, such as `header.authorization`.
- Everything from the first `?` or `#` in a `referer`, such as `header.referer`.
  The rest of its value is sent.
- Any key whose prefix is `cookie.` and whose field does not start with `51D_`.
- `request-query` and `request-path`, matched as the whole key or after a `.`,
  such as `server.request-query` and `server.request-path`.
- `id.email` and `id.salt`, matched as the whole key or after a `.`, unless a
  Flow Element in the Pipeline accepts that exact key. This is an
  exception to the usage sharing rules. The remote server needs these values
  to create a 51Did from a hashed email. A Flow Element that accepts
  `query.id.email` lets `query.id.email` through, but not `header.id.email` or
  the whole key `id.email`.
- `humanconfidence`, matched as the whole key or after a `.`, unless the key is
  `query.humanconfidence` and a Flow Element in the Pipeline accepts it. The
  remote server needs it to redeem a
  [sealed Human Confidence result](../features/human-confidence.md#redeeming-through-the-json-call).
- Any key whose prefix is `query.`, which carries both query string and form
  parameters, unless its field starts with `51D_` or a Flow Element in the
  Pipeline accepts it, as
  [Advertise accepted Evidence](../features/advertize-accepted-evidence.md#flow-elements)
  describes. The Cloud Request Engine is itself a Flow Element in the
  Pipeline, so a `query.` key in its accepted Evidence is accepted.
- The eight `query.` keys in [Passing Evidence
  on](../features/advertize-accepted-evidence.md#passing-evidence-on), even if a
  Flow Element accepts them (including this one). Headers with the same names,
  such as `header.signature` and `header.host`, are sent like any other, with
  one exception:
- `header.request-method`. See the same section for why. `server.request-method`
  is sent.

Leaving out the eight `query.` keys means that:

- The service sees the header with the same name instead of the parameter, or
  `server.request-method` in the case of the method. If the request doesn't have
  one then the service gets nothing.
- Values that the application itself added under one of these keys are also left
  out. There is no option to keep them.
- A service that received them under `query.` doesn't send them on to a further
  service. If [trust forwarded
  Evidence](agent-signature-element.md#trusting-forwarded-evidence) is off in
  the first service and on in the second then neither checks the signature, and
  the second reports Absent.

[`server.request-scheme`](../features/web-integration.md#populating-evidence),
`header.forwarded`, `header.x-origin-proto`, and `header.x-forwarded-proto` MUST
also be left out by the Engine, unless the key is in its own [accepted
Evidence](#accepted-evidence). (Usage sharing does share these, like the method
and other headers) A service cannot use them for a signature that was passed on.

The Cloud service [doesn't check a passed-on
signature](agent-signature-element.md#trusting-forwarded-evidence) in any case.
If the operator has a service of their own that does, it [uses the
protocol](agent-signature-element.md#rebuilding-the-signature-base), which the
request already carries.

These rules are applied to the Evidence keys before their prefixes are removed.
The rules of the Usage Sharing Element that depend on its configuration, such as
its header block list, do not apply to the request. Apart from the keys above,
every other header, and every cookie whose name starts with `51D_`, is still
sent when the `evidencekeys` request does not list it.

The server can handle Evidence in a number of different forms, but where
possible, URL-encoded form data will be used. This is constructed by adding the
[credentials](#credentials) that were configured, being the Resource Key using
the key `resource` and the License Key using the key `license`, then the
[Requested Properties](#requested-properties) using the key `values` where a
list was configured, then adding each value from the Flow Data Evidence apart
from the exclusions in this section.

The remote server advertises `query.values` among its accepted Evidence keys,
so a value in the Flow Data Evidence could otherwise collide with the Property
list the Engine is already sending. The remote server also reads `licence` as
another spelling of `license`. Evidence under any prefix whose key strips to
`values`, `resource`, `license` or `licence`, in any letter case, MUST
therefore be left out of the request, because sending it would put a second
field of the same name, or a second spelling of the same credential, in the
request with no way for either side to know which one applied. The rule covers
`resource`, `license` and `licence` as well as `values`, and does not depend on
which keys the server advertises.

The Engine also leaves out of the request Evidence whose key strips to
`humanconfidencepage`, under any prefix and in any case, because the page id is
for the browser and is never sent to the remote server.

The web request view that a web integration adds under `server.http-request`,
as [web integration](../features/web-integration.md#populating-evidence)
describes, MUST also be left out of the request, in any letter case, because it
is a view of the whole web request and not a value to send.

When Evidence is added, its prefix MUST be removed.
For example, `query.user-agent` becomes `user-agent`.
This means that conflicts can occur when there are Evidence values for the same
key with different prefixes. Where there are conflicts, the precedence order
defined in [Evidence](../features/evidence.md) MUST be used to
determine which value to send to the remote server.

### Properties the remote server did not return

A Property that the credential does not cover is dropped from the response
without being named, so an Engine has to notice the difference itself.

Measured against `cloud.51degrees.com` on 21 September 2026, with a License
Key and a list of Properties:

- A Property the License Key does not cover, asked for **on its own**, answers
  200 carrying a top-level `errors` list that says the requested Properties
  are not included in the subscription.
- The same Property asked for **alongside a Property the License Key does
  cover** answers 200 carrying the covered Property, with **no `errors` list
  and nothing at all naming the Property that was dropped**.

An Engine that sent a list of Requested Properties MUST therefore compare what
it asked for against what came back, and report the difference. The comparison
MUST be case insensitive, because the remote server lowercases Property names
in its response, so `Device.IsMobile` is answered as `ismobile`. A Property
that is present but null MUST count as answered rather than dropped, because
such a Property carries a `nullreason` beside it explaining why it has no
value on this request, which is a different matter from entitlement.

The report MUST be made once rather than on every request, because the answer
cannot change while the credential and the list stay the same, and it MUST say
plainly that the Properties are not covered by the credential rather than
suggesting a fault. This report MUST NOT fail the request, because the
Properties that were covered came back and are usable. The first case above,
where the response does carry a top-level `errors` list, is handled by the
existing rule in [HTTP requests](#http-requests) and still raises an error.

An Engine authenticating on a Resource Key with no Requested Properties sends
no list, so there is nothing to compare and this costs it nothing. With a
Resource Key, Requested Properties and no License Key, a Property no licence
grants is answered as null with its `nullreason`, and so counts as answered.
A name the answer leaves out is then one that is not a Property, and the
report says so rather than naming a License Key that was never given.

See [HTTP requests](#http-requests) for general details on
HTTP request handling.

## HTTP requests

When making requests to the remote server during start-up or processing, some
common steps MUST be followed.

Firstly, the `Origin` HTTP Header MUST be set using the configured
[CloudRequestOrigin](#configuration-options).

Second, there are several scenarios that SHOULD cause an error to be thrown:

- If the top-level `errors` Property in the JSON response
  contains an entry, then it will need to be parsed and the text
  used as the message for the thrown error. (If there are multiple entries
  then a language-appropriate structure, such as the C# AggregateException
  SHOULD be used)
- If the HTTP response body is empty then the message will be
  `No data in response from cloud service at '[url]'`
- If neither of the above scenarios apply but the HTTP status code indicates
- failure (i.e. not 200), the message will be
  `Cloud service at '[url]' returned status code '[code]' with content [raw response]`
  (truncate raw response as needed)

Similarly to the `errors` array, any entries in the `warnings` array in the
response MUST be logged as warnings.

Third, a request to the remote server MUST NOT follow a redirect, whatever
credential it carries, being a Resource Key, a License Key, or none. A
redirect answer is a failure. Its error names the endpoint and the status
code and shows no credential. This holds for every client a package makes
for the remote server, the
[51Did client](../../did-specification/package-surface.md) included, and a
test MUST show that a redirect is not followed.

### Recovery Mode
**Note:** currently supported by the .NET and Rust implementations.

If responses from the cloud server become slow due to issues like network disruptions or potential attacks, this could result in timeouts, causing consumer requests to stall (e.g., waiting on a lock to access evidencekeys). Such a situation could degrade user experience and potentially deplete server resources (e.g., RAM or socket connections).

To mitigate this risk, if a significant number of request failures occur within a brief period, the engine can enter a "recovery period." During this phase, requests are bypassed, and a direct signal is sent indicating the temporary unavailability of the element (and the entire pipeline), preventing further strain on the system.

In case of ASP.NET Core / ASP.NET Framework integrations such errors will be suppressed -- as though under the effect of [`SuppressProcessExceptions`](../features/exception-handling.md) -- making the FlowData available, but without any usable data (except errors).

#### Failures that count

The recovery period belongs to the engine, so it is shared by every request
the engine handles. A failure counts towards `FailuresToEnterRecovery` only
when it says the cloud service is in trouble, being:

- a request that did not complete, such as a timeout or a connection failure
- a response with a status of 500 or more
- a response with a status of 429 (Too Many Requests)
- a response with a success status whose body could not be used

Any other status from 400 to 499 answers the content of that one request, such
as Evidence the service will not accept, and MUST NOT count. That includes 408
(Request Timeout) and 401 and 403 (a resource key the service does not accept),
which do not count towards the recovery period. Otherwise one
visitor sending a few such requests could start a recovery period that stops
every visitor's requests reaching the cloud service, and keep it going.

## Configuration options

These are the configuration options that are unique to this Engine. They
are in addition to all the configuration options defined for other features.
For example,
[caching](../../pipeline-specification/features/caching.md)

| **Name**                | **Type** | **Default**                                               | **Description**                                                                                                                                                                           |
|-------------------------|----------|-----------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| EndPoint                | string   | <https://cloud.51degrees.com/api/v4/>                     | The base URL for the cloud service. This will be suffixed with `json`, `accessibleproperties` or `evidencekeys` to form the complete URLs for the various endpoints called by the Engine. |
| DataEndPoint            | string   | <https://cloud.51degrees.com/api/v4/JSON>                 | The URL for the cloud service data end point                                                                                                                                              |
| PropertiesEndPoint      | string   | <https://cloud.51degrees.com/api/v4/accessibleProperties> | The URL for the cloud service Properties end point                                                                                                                                        |
| EvidenceKeysEndPoint    | string   | <https://cloud.51degrees.com/api/v4/Evidencekeys>         | The URL for the cloud service Evidence keys end point                                                                                                                                     |
| ResourceKey             | string   | null                                                      | The Resource Key to use when making requests to the cloud service. See [Credentials](#credentials) for which combinations are valid.                                                      |
| LicenseKey              | string   | null                                                      | The License Key to use when making requests to the cloud service. See [Credentials](#credentials) for which combinations are valid.                                                       |
| RequestedProperties     | list     | empty                                                     | The Properties to ask the cloud service for, as fully qualified names. Required with a License Key alone, and added to the Properties the Resource Key carries when one is given. See [Requested Properties](#requested-properties). |
| TimeoutSeconds          | integer  | 2                                                         | The timeout to use when making requests to the cloud service                                                                                                                              |
| CloudRequestOrigin      | string   | null                                                      | The value to set the 'Origin' header to when making requests to the cloud service                                                                                                         |
| FailuresToEnterRecovery | integer  | 10                                                        | The number of request failures that must occur within the timeframe defined by `FailuresWindowSeconds` for the engine to transition into a "recovery period."                             |
| FailuresWindowSeconds   | integer  | 100                                                       | The time frame in seconds within which the number of failed requests must reach the threshold set by FailuresToEnterRecovery for the engine to enter a "recovery period."                 |
| RecoverySeconds         | double   | 60.0                                                      | The duration of the recovery period in seconds. Set this to zero or a negative value to disable the recovery period.                                                                      | 
