# Usage sharing element

This Flow Element implements the [usage-sharing](../features/usage-sharing.md)
feature.

## Accepted Evidence

The Usage Sharing Element MUST NOT accept any Evidence. Its [accepted
Evidence](../features/advertize-accepted-evidence.md) is empty, so it never adds
a key to the Evidence a Pipeline accepts. The features that are built from a
Pipeline's accepted Evidence, being [caching](../features/caching.md) and the
ETag and Vary headers of the [client-side
endpoints](../features/web-integration.md#cache-header-detail), therefore never
depend on it. Usage sharing collects what it sees in order to share it, and none
of it changes a result, so none of it belongs in a cache key or an ETag.

The element does not add to the Vary header.

It shares instead what it finds, from two places:

- every Evidence value in the Flow Data, and
- the following from the web request, when the web integration supplies it as
  `server.http-request` (see [Populating
  Evidence](../features/web-integration.md#populating-evidence)):
  - all headers that are not [left out](#what-is-never-shared), even if no other
    Flow Element accepts them
  - cookies whose name starts with `51D_`, and session values likewise
  - query string and form parameters if the name starts with `51D_` or a Flow
    Element in the Pipeline accepts them, less the [eight keys that are never
    passed on](../features/advertize-accepted-evidence.md#passing-evidence-on)
  - client IP address, protocol and (if there is a request line) the method

  [Shared Evidence](#shared-evidence) gives the rules in full, including the
  block list for headers and the option to share all Evidence.

A key found in both places is shared once, with the value from the Evidence.

## Shared Evidence

Which of the keys it finds are shared is decided by a filter function. The
prefix of a key is everything before its first `.` and the field is everything
after it, so a field can itself contain a `.`. Keys are compared without regard
to case. A value from the web request is given the key it would have as
Evidence, for example `header.user-agent` for its User-Agent header,
`server.client-ip` for its client IP address and `header.protocol` for its
protocol.

#### What is never shared

Some Evidence is never shared, whatever the configuration (sharing all Evidence
included). In short:

- email address and its salt
- the request's credentials, path and query string
- query string and fragment of the referer
- cookies the site sets for itself, and parameters the Pipeline doesn't use
- eight `query.` keys that describe a request, listed in [Passing Evidence
  on](../features/advertize-accepted-evidence.md#passing-evidence-on)

The filter function MUST return false (i.e. not shared) for these keys,
matched as the whole key or after a `.`, whatever the configuration and even
when all Evidence is shared:

- `id.email`, which is a raw email address.
- `id.salt`, which is the salt used to make hashed email identifiers.
- `authorization` and `proxy-authorization` (e.g. `header.authorization`), the
  credentials of the request ([RFC
  9110](https://www.rfc-editor.org/rfc/rfc9110#section-11.6.2) sections 11.6.2
  and 11.7.2).
- `request-query`, which is the whole query string. Sharing it would undo the
  rules for query string parameters below.
- `request-path`, which is the path of the request. Sharing it makes each page
  a visitor opens look like a new session to the
  [session tracking](#session-tracking), and the path is the part of a URL most
  likely to carry a name or an identifier a site has put in it.
- `header.cookie`, which is the Cookie header of the request and carries every
  cookie ([RFC 6265 section 5.4](https://www.rfc-editor.org/rfc/rfc6265#section-5.4)).
  This holds for the Cookie header of the `server.http-request` view as well as
  for Evidence. The cookies starting `51D_` are shared as their own `cookie.`
  Evidence under the rules below, and no other cookie is shared through the
  header.
- `humanconfidence` and `humanconfidencepage`, which are a
  [sealed Human Confidence result](../features/human-confidence.md#when-humanconfidence-arrives-sealed)
  and the page it belongs to. Both are for the server that served the page.

A `referer`, e.g. `header.referer`, MUST only be shared up to the first `?` or
`#`. The rest is the query string or fragment of another page's address. Match
the name as for the names above.

So `query.id.email`, `server.request-path` and `header.cookie` are never shared, while
`query.valid.email` is an ordinary query string parameter, which the rule for
parameters below decides like any other. The
`server.http-request` value itself is never shared, only the values read from
it.

The Usage Sharing Element itself never shares `id.email` or `id.salt` in usage
sharing. The request of the
[Cloud Request Engine](cloud-request-engine.md#processing) sends either
key where a Flow Element in the Pipeline accepts that exact key. The remote
server needs them to create a 51Did from a hashed email. That request also
sends `humanconfidence`, which the remote server needs to redeem the result.

It MUST also return false, whatever the configuration and even when all
Evidence is shared, for any key whose prefix is `cookie.` and whose field does
not start with `51D_`. The `51D_` cookies carry the values the 51Degrees
JavaScript sends, and they are the only cookies shared. A cookie a site sets
for itself, such as its session cookie, is never shared.

Query string and form parameters follow the same rule as cookies, with one
addition. It MUST also return false, whatever the configuration and even when
all Evidence is shared, for any key whose prefix is `query.`, unless its field
starts with `51D_` or the key is Evidence the Pipeline uses. A key is Evidence
the Pipeline uses when a Flow Element in the Pipeline accepts it, as that Flow
Element's list of keys or its filter function says
([Advertise accepted Evidence](../features/advertize-accepted-evidence.md#flow-elements)).
The Usage Sharing Element accepts no Evidence, so it adds no key of its own.

It MUST also return false for the eight `query.` keys in [Passing Evidence
on](../features/advertize-accepted-evidence.md#passing-evidence-on), whichever
Flow Element accepts them. Applies to keys from the Evidence and from
`server.http-request`.

The `query.` prefix carries both the parameters of the query string and the
form parameters of a POST request body
([Populating Evidence](../features/web-integration.md#populating-evidence)).
Both are `query.` keys whether the element finds them in the Evidence or in
the `server.http-request` view, which carries the form parameters of a POST
request as well as the query string. So the rule is the same for GET and POST
requests. For example, `query.51D_ScreenPixelsWidth` is shared because of its
name, and `query.user-agent` and `query.session-id` are shared because the
Device Detection Engines and the [Sequence Element](sequence-element.md)
accept them. A parameter such as `password` that no Flow Element in the
Pipeline accepts is never shared.

Unless all Evidence is shared, it MUST also return false for any key where:

- Prefix = `header.` and field is in a user-configurable block list.
- Prefix = `session.` and field does not start with `51D_`

Anything else MUST return true. (i.e. it will be shared)

The [included query string parameters](#configuration-options) and
[share all query string parameters](#configuration-options) options are
deprecated and have no effect. An implementation that already offers either
one keeps it as a deprecated name, so that existing code and configuration
still build, and setting it MUST NOT change which parameters are shared.

A Pipeline that authenticates the requests it serves with a Resource Key or a
License Key MUST hold them as the Evidence `fiftyone.resource-key` and
`fiftyone.license-key`, and the filter function MUST return true for both,
whatever the configuration, because usage is counted against them.

The element accepts no Evidence, so it does not accept the session cookie
either. When the [track session](#configuration-options) option is on, the
element MUST read the cookie named by the
[session cookie name](#configuration-options) option from the same two places
as the values it shares, being the Evidence in the Flow Data and the web
request supplied as `server.http-request` (see
[Accepted Evidence](#accepted-evidence)), so that the
[session tracking](#session-tracking) can compare it. A cookie found in both
places is read once, with the value from the Evidence. The session cookie
MUST NOT be shared unless its name starts with `51D_`, as no other cookie is.

See [configuration options](#configuration-options) for more detail on the
configuration parameters that can affect this filter function.

## Position in the Pipeline

The Usage Sharing Element MUST be the last Flow Element in a Pipeline, and
MUST NOT be a member of a
[parallel group](../advanced-features/parallel-processing.md). A builder that
adds it adds it after every other Flow Element. A builder MUST refuse, with an
error saying that the usage sharing element must be the last Flow Element and
outside any parallel group, a Pipeline that puts it anywhere else, whether the
Pipeline is built in code or from a configuration.

It reads only the Evidence in the Flow Data, including the web request
supplied as `server.http-request`, and changes nothing in the Flow Data.
Flow Elements can add values to the Evidence as they process, so running
last means it shares what every other Flow Element has added, and running
outside any parallel group means no other Flow Element changes the Evidence
while it reads it.

It copies the values it shares during processing, on the thread that
processes the Flow Data, and the background thread that sends them never
reads the Flow Data, as [thread safety](../features/thread-safety.md)
requires.

## Element Data

This Flow Element does not add an Element Data instance to Flow Data.

## Start-up activity

When the element is built it creates a process identifier and starts
gathering the invariant values, some of which can become known only later.

### Process identifier

The element MUST create a process identifier when it is built, and MUST write
it to every record as the `ProcessId` element. A record that leaves out the
invariant values below is tied to them by this identifier.

The identifier is a version 4 UUID, as
[RFC 9562 section 5.4](https://www.rfc-editor.org/rfc/rfc9562#section-5.4)
defines it, "meant for generating UUIDs from truly random or pseudorandom
numbers". It MUST be written in the string format of
[section 4](https://www.rfc-editor.org/rfc/rfc9562#section-4) of that document,
which is 32 hexadecimal digits in groups of 8, 4, 4, 4 and 12 separated by
hyphens, for example `2f1b7c4e-9a53-4d0e-8c61-5b7e0a94d3f2`. The letters MAY be
in either case, and a reader MUST compare identifiers ignoring letter case.

The identifier is never stored, so a process that starts again creates a new
one. A process that builds more than one Usage Sharing Element, for example one
for each of two Pipelines, creates an identifier for each, because the
invariant values can differ between them.

### Invariant values

From the list of parameters in the processing section below, the ones that do
not change while the element lives, once they are known, are:

- Version
- Product
- Flow Elements
- Packages
- Language
- LanguageVersion
- ServerIP
- Platform

These are the invariant values. A static XML snippet can be generated for them
once they are all known.

A value that is not yet known when the element is built, such as a server
address still being looked up, becomes known at most once. Until then it MUST
be written as an empty element, as
[XML 1.0 section 3.1](https://www.w3.org/TR/xml/#sec-starttags) defines one,
for example `<ServerIP/>` or `<ServerIP></ServerIP>`, and a reader MUST
accept either form. Once such a value is known, the element MUST NOT change
it. The values written as repeated elements, Flow Elements and Packages, are
always known by the first record, because the first record is written after
the Pipeline is built.

The invariant values MUST be written to the first record the element writes.
They MUST be written again to the first record the element writes once an hour
or more has passed since it last wrote them. When one or more of them is not
yet known as the first record is written, for example a server address still
being looked up, the element MUST write all of them again to the first record
it writes after each such value becomes known. They MUST NOT be written to any
other record. A service that shares millions of records learns nothing more
from the same values in each one, and leaving them out makes every other
record smaller.

The values are written again each hour because a record can be lost, for
example when the message that holds it cannot be sent. The hour is measured
from when the values were last written to a record, whether or not that record
arrived.

Any value added to the record in future that cannot change while the element
lives, once it is known, is an invariant value too, and is written under the
same rule.

[Reading the records](#reading-the-records) says what this means for whatever
reads the records after they are sent.

## Processing

The process function SHOULD get the data it needs and complete as soon as
possible.
We recommend implementing a producer/consumer approach where the process
function just adds the raw data to a shared queue.

A background thread can then be used to consume items from this queue,
adding them to the XML payload and sending it once the queue holds the
configured quantity of data, as described below.

The complete XML document MUST contain a `<Devices>` root element with
each `<Device>` element containing the details related to a request.

Multiple `<Device>` elements will be batched up as part of each message.
The size of each batch is set by the
[minimum entries per message and take timeout](#configuration-options)
settings, as follows.

1. Unless sending is paused by the [back-off](#back-off-after-failed-sends), a
   message is started once the queue holds the minimum entries per message.
2. Entries are taken from the queue for it, waiting up to the take timeout for
   each one, until a wait ends with no entry or the message holds twice the
   minimum entries per message.
3. The message is sent.

A message therefore holds from the minimum entries per message to twice that
number. The one exception is disposal, when the data remaining in the queue is
sent even if it is fewer than the minimum entries per message (see
[Cleanup](#cleanup)).
With a take timeout of zero, a message takes only the entries already queued.
The take timeout only applies while a message is being filled, so an element
with an empty queue does not wake up to check it.

In the snippet below:

- Text in CAPS represent variable values.
- Things in [square brackets] are optional

The snippet shows a record that carries the
[invariant values](#invariant-values). A record that leaves them out has no
Version, Product, FlowElement, Package, Language, LanguageVersion, ServerIP or
Platform element, and is otherwise the same.

```xml
<Device>
  <ProcessId>PROCESS_ID</ProcessId>
  <SessionId>SESSION_ID</SessionId> 
  <Sequence>SEQUENCE</Sequence> 
  <DateSent>DATE_SENT</DateSent> 
  <Version>API_VERSION</Version> 
  <Product>API_NAME</Product>  
  <FlowElement>ELEMENT1</FlowElement> 
  <FlowElement>ELEMENT2</FlowElement>  
  <Package Name="PACKAGE1">PACKAGE1_VERSION</Package>
  <Package Name="PACKAGE2">PACKAGE2_VERSION</Package>
  <Language>LANG</Language> 
  <LanguageVersion>LANG_VERSION</LanguageVersion> 
  <ClientIP>IP_ADDRESS</ClientIP> 
  <ServerIP>IP_ADDRESS</ServerIP> 
  <Platform>PLATFORM PLATFORM_VER SERVICE_PACK</Platform> 
  <!--Each evidence value is represented as an entry in the form:--> 
  <PREFIX [escaped="true"] [truncated="true"] Name="FIELD">VALUE</PREFIX> 
  <!--For example:--> 
  <Header Name="user-agent">USER_AGENT</Header> 
  <Header Name="host">HOST</Header>
  <Cookie Name="51d_screenpixelsheight">SCREEN_HEIGHT</Cookie> 
</Device> 
```

- **ProcessId** - The [process identifier](#process-identifier), the same in
  every record the element writes.
- **SessionId** – A GUID generated by the [Sequence Element](sequence-element.md)
  used to identify a set of Evidence originating from the same source where
  multiple requests are initiated to resolve the JSON payload for
  updated Evidence, e.g. client-side overrides or geo location.
- **Sequence** – An integer paired with the SessionId which is incremented
  each time the sequence value is seen in Evidence to identify the number
  of requests in a session. (This incrementing is handled by the Sequence Element)
- **DateSent** - The date that the xml was constructed in UTC and formatted
  as: yyyy-mm-ddThh:nn:ss
- **Version** - The version of the Pipeline that is being used to generate
  the xml. E.g. “4.0”. The Package elements give the version of every
  package in use.
- **Product** - The name of the product that is generating the xml. For
  example, “Pipeline”
- **FlowElement** – An xml element exists for each FlowElement in the
  Pipeline. The text contains the fully qualified class name of the FlowElement.
- **Package** - In a record that carries the invariant values, an xml element
  MUST be written for every 51Degrees package in use, being the package that
  holds the Pipeline, the package that holds each FlowElement in the Pipeline,
  and every 51Degrees package those depend on. Each package is written once.
  The package of a FlowElement is its [package name and
  version](../conceptual-overview.md#package-name-and-version), which also says what
  a 51Degrees package is. Every FlowElement is asked, the ones in a parallel group
  too. Other packages MUST NOT be written, so what customers give for their own
  FlowElements is not shared, unless they give the name of a 51Degrees package.
  The `Name` attribute is the name the package is published under, as its
  language's package manager knows it (for example a NuGet package id, an npm
  package name, a Maven group and artifact id, a Go module path or a crate
  name), and the text is the version of that package in use, as that package
  manager gives it. Each package is released at its own version, so these
  elements say which release of each package is running, and so how far each
  release has spread.
- **Language** - The name of the language/framework within which the
  Pipeline is running.
- **LanguageVersion** - The version number of the language/framework
  within which the Pipeline is running.
- **ClientIP** - Public IP address of the client that sent the request to
  this server.
- **ServerIP** - IP address of the server where the xml is being generated, or
  an empty element while it is not yet known.
- **Platform** - The platform name, version and service pack if available.
- **Evidence** – The Evidence that is shared is what the element finds, as
  [accepted Evidence](#accepted-evidence) describes, less what the
  [shared Evidence](#shared-evidence) rules leave out.

Evidence values can be extremely long, or contain characters that are not
permitted in XML. In order to handle this, some mechanism MUST be implemented
to sanitize the values before they are added to the XML.

Where changes need to be made to the value, attributes are added to the XML
element for that Evidence entry to let the reader know the value was modified.

Currently, the defined attributes are:

- escaped - Indicates that the original evidence value included invalid
  characters, which have been replaced with escaped ones.
- truncated - Indicates that the original evidence value was too long. The
  value in the XML does not include all characters from the original.

A character that XML 1.0 does not allow is replaced by the text `\x` followed
by the code of the character as four lower-case hexadecimal digits, for
example `\x001f`, and the element for that Evidence entry is marked
`escaped="true"`.

A value longer than 10,000 characters is cut to 10,000 characters and the
element for that Evidence entry is marked `truncated="true"`. The limit counts
Unicode code points, and the cut never splits a character, so a character that
UTF-16 stores as two units (a surrogate pair, such as most emoji) is never
divided. The limit applies to the value as it was supplied, before any
character is replaced, so the `\x` escapes do not count towards it.

See the [ReplacedString](https://github.com/51Degrees/51degrees-java/blob/main/pipeline/pipeline.engines.fiftyone/src/main/java/fiftyone/pipeline/engines/fiftyone/flowelements/ShareUsageElement.java#L485)
function in Java for an example of this.

### Request detail

When sending the data, use the following details:

- URL configurable using the [share usage URL](#configuration-options) option.
- POST request
- XML content written to the body of the request using GZip compression
- HTTP Headers:
  - content-encoding = gzip
  - content-type = text/xml

Response will be a 200 on success. Anything else is a failure.
When failures occur, the status code and content of the response MUST be logged
to aid troubleshooting.

See the [BuildAndSendXml](https://github.com/51Degrees/51degrees-dotnet/blob/main/pipeline/Engines.FiftyOne/FlowElements/ShareUsageElement.cs#L117) method in C# for an example of this.

### Reading the records

This section is for whatever reads the records after they are sent.

A record either carries the [invariant values](#invariant-values) or leaves
them out, and both are complete records. A reader MUST NOT expect the invariant
values in every record. It ties a record that leaves them out to the values of
its process by the [process identifier](#process-identifier), which every
record carries.

The records of one process arrive in many messages, and a reader may come to
those messages in any order. The record that carries the invariant values can
be in a different message from a record that leaves them out, and can be read
after it. So a reader MUST match records to invariant values by the process
identifier across messages, in whichever order it reads them, and MUST NOT rely
on a record's place in a message or on the order the messages arrive in.

The values written again are the same values, except that one written empty
before can now be known. A reader that meets them more than once for one
process identifier MUST keep the latest it has read, except that it MUST NOT
replace a known value with an empty one, because it can read a later record
before an earlier one. A reader that works through records as they arrive
keeps each process's values for at least an hour after it last read them, and
longer to allow for the time a record waits to be sent, because that is how
long a process goes on writing records without them.

A process identifier that is never read with the invariant values, because the
record that carried them was lost and the process ended within the hour, has
none. Its records are still complete and their invariant values are unknown.

A record with no `ProcessId` element was written by a package from before this
rule, which writes the invariant values to every record.

## Session tracking

Note that this section is not concerned with actually identifying
the precise boundaries of user sessions. Just with reducing the volume
of unnecessary data that is shared.

When a user is browsing a website, they will typically make many HTTP
requests to access different resources, visit different pages, etc.

These requests will usually all generate exactly the same usage data.
We have no need for this duplicate data, so it MUST be discarded as
early as possible.

This can be achieved by maintaining a data structure containing
recently shared Evidence values, each with the time it was last shared.
For example, the C# implementation generates a hash of the Evidence
values using the same logic as the [caching](../features/caching.md)
feature.

The [repeat Evidence interval](#configuration-options) is a window that
starts when Evidence is shared and starts again only when the same Evidence is
next shared.

- Evidence with no matching entry MUST be shared, and an entry MUST be
  stored with the time it is shared.
- Evidence matching an entry shared less than the interval ago MUST NOT
  be shared, and the entry's time MUST NOT change.
- Evidence matching an entry shared the interval or more ago MUST be
  shared, and the entry's time MUST be set to the time it is shared.

So identical Evidence is shared at most once in each interval, however
often it is seen. The time MUST NOT be reset when matching Evidence is
seen but not shared, because Evidence seen continuously would then never
be shared again.

Entries MAY be removed once the interval has passed since they were
shared, and MAY be removed sooner to limit memory. Evidence matching no
entry is then shared as new.

The hash is of the values that would be shared, as the element accepts no
Evidence of its own for the caching logic to read, and also of the session
cookie when track session is on (see below).

The session id and sequence, `query.session-id` and `query.sequence`, MUST
NOT be included in the generation of this hash code, whatever the other
options say. They are still written to the record, because the Sequence
Element accepts both and so the [shared Evidence](#shared-evidence) rules
share them. Both keys are matched ignoring letter case, as every Evidence key
is (see
[Evidence](../features/evidence.md)), so `query.Sequence` is left out of the
hash and written to the record just as `query.sequence` is. The
[Sequence Element](sequence-element.md) adds both to Evidence for every
request, giving a request that arrives without a session id a new one, so
including either would make every request unique and nothing would be
discarded. Nothing is learned from the two values on their own, but they join
the records of one session. A request whose other values match an entry is
discarded even though its sequence differs. A request whose other values have
changed, such as a later callback carrying a new `51D_` value, is shared, and
the session id and sequence in its record show what changed within the
session.

By default the session cookie is not compared, so
identical Evidence matches the same entry whichever session it comes from. When the [track session](#configuration-options)
option is on, the value of the session cookie named by the
[session cookie name](#configuration-options) option is compared as well.
That cookie is the web framework's own, not the session id the Sequence
Element adds, which is never compared. Identical Evidence from a new session
then makes a new entry and is shared,
while a repeat within the same session matches the existing entry and is not.
The session cookie itself is not shared.

The session cookie name has no effect unless track session is on. Track
session works the same whether or not all Evidence is shared, because a cookie
whose name does not start with `51D_` is not shared either way. In .NET the
session cookie name defaults to
`asp.net_sessionid`, the ASP.NET session cookie.

We also include various [configuration options](#configuration-options)
for users to exclude any keys that might be identified to cause
oversharing of data.

## Error handling

As a general principle, share usage can be considered an important, but expendable
activity. If errors occur then they MUST be handled and
[logged](../features/logging.md) without disrupting anything else the Pipeline is doing.

For example, the queue of data to be sent has limited size. If this
becomes full, additional data can simply be discarded until there
is room to add entries again.
However, it is important that these actions are logged so that users
can identify potential issues with their usage sharing. A message MUST
NOT be logged for each entry discarded, as a busy server would flood its
log.

### Back-off after failed sends

Repeated failed sends MUST pause sending, so that a service that is down
or overloaded is not sent a message for every batch, and so that usage
data waits in the queue rather than being sent and lost. Only sending
pauses. Processing MUST NOT wait for, or be stopped by, the back-off.

A send fails when the request cannot be made, has no answer within the
time the implementation allows, or is answered with anything other than
200.
The batch that failed is dropped. It is not put back on the queue.

1. When the [failures to enter recovery](#configuration-options) number
   of sends have failed within the last
   [failures window seconds](#configuration-options), sending MUST pause
   for the [initial recovery delay](#configuration-options). Failures
   older than the window MUST NOT be counted. Successful sends between the
   failures do not reset the count, so a high rate of failures pauses
   sending even when some sends succeed.
2. The first send after a pause ends is a trial. If it fails, the delay
   MUST be multiplied by the [recovery multiplier](#configuration-options),
   up to the [maximum recovery delay](#configuration-options), and sending
   MUST pause again for the new delay. One failed trial is enough.
3. A successful send MUST end the back-off. The count of failures starts
   again from zero, and the next pause starts again from the initial
   delay.
4. During a pause, Evidence MUST still be added to the queue. New
   Evidence is discarded only when the queue is full.
5. When a pause ends and at least the
   [minimum entries per message](#configuration-options) are queued,
   sending MUST start again without waiting for more requests to be
   processed, and MUST continue until fewer than the minimum entries per
   message are queued, so a queue that filled during the pause drains at
   once.
6. A message SHOULD be logged as a warning when sending pauses or a pause
   is lengthened, giving the delay, and as information when sending
   resumes.

With the defaults, ten failed sends within 100 seconds pause sending for
2 seconds. While the trials keep failing the pauses grow to 4, 8, 16
seconds and so on, up to 300 seconds.

One message is sent at a time, so that while backing off a failing
service is sent one trial when each pause ends.

## Cleanup

As this element uses a producer/consumer queue and background processing,
it will need to handle cleanup a little more carefully than other elements.

1. If needed, block while the consumer sends data waiting in the queue.
2. Send a final message with any data remaining in the queue (even if it is
   less than the configured minimum batch size)
3. Free any resources associated with the queue and background processing.

Cleanup SHOULD complete within 5 seconds, so that closing the element does not
hold up the process that closes it. If the data waiting in the queue has not
all been sent after 5 seconds, the element SHOULD stop sending, discard the
data remaining in the queue and log a warning.

While sending is paused by the [back-off](#back-off-after-failed-sends),
cleanup MUST NOT wait for the pause to end and MUST NOT send. The data
remaining in the queue is discarded, and the number of entries discarded
SHOULD be logged.

## Configuration options

| **Parameter**                     | **User configurable** | **Optional** | **Default**                                                                  | **Notes**                                                                                                                    |
|-----------------------------------|-----------------------|--------------|------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------|
| Included query string parameters  | yes                   | yes          | none, as it has no effect                                                    | Deprecated, and has no effect. A query string or HTTP form parameter is shared only when its name starts with `51D_` or the Pipeline uses it (see [shared Evidence](#shared-evidence)). |
| Share all query string parameters | yes                   | yes          | none, as it has no effect                                                    | Deprecated, and has no effect. Setting it shares no query string or HTTP form parameter that would not otherwise be shared. |
| Share all Evidence                | yes                   | yes          | false                                                                        | If this flag is set, all Evidence values will be shared, apart from [what is never shared](#what-is-never-shared). |
| Blocked HTTP headers              | yes                   | yes          | All HTTP headers are shared except those that are [never shared](#what-is-never-shared) | Allows the user to exclude specific HTTP headers that they do not want to share.                                             |
| Ignore Flow Data Evidence filter  | yes                   | yes          | not set                                                                      | Allows the user to block a request from being shared if the specified criteria are met.                                      |
| Share percentage                  | yes                   | yes          | 1.0                                                                          | Used to set the approximate proportion of requests that will be shared. A value of 1 means that 100% of requests are shared. |
| Minimum entries per message       | yes                   | yes          | 50                                                                           | The number of requests that must be queued before a message is started. A message holds from this to twice this number.        |
| Maximum queue size                | yes                   | yes          | 1000, or ten times the minimum entries per message if that is larger         | The size of the queue that is used to buffer requests to be added to a usage sharing payload.                                |
| Add timeout milliseconds          | yes                   | yes          | 5                                                                            | The timeout to use when trying to add items to the usage sharing queue. If the request times out, the data will be discarded |
| Take timeout milliseconds         | yes                   | yes          | 100                                                                          | How long to wait for each entry when filling a message.                                                                      |
| Share usage URL                   | yes                   | yes          | <https://devices-v4.51degrees.com/new.ashx>                                  | The URL to send data to                                                                                                      |
| Repeat Evidence interval minutes  | yes                   | yes          | 20                                                                           | How long after Evidence is shared it is not shared again. A repeat after that is shared and starts a new interval.           |
| Track session                     | yes                   | yes          | false                                                                        | If this flag is set, the session cookie is compared along with the Evidence, so a repeat from a new session is shared.       |
| Session cookie name               | yes                   | yes          | `asp.net_sessionid` in .NET                                                  | The name of the cookie that holds the session id. It has no effect unless track session is on.                               |
| Failures to enter recovery        | yes                   | yes          | 10                                                                           | The number of failed sends within the failures window that pauses sending. From 1 to 100.                                    |
| Failures window seconds           | yes                   | yes          | 100                                                                          | The time over which failed sends are counted. 1 or more.                                                                     |
| Initial recovery delay seconds    | yes                   | yes          | 2.0                                                                          | The length of the first pause after failed sends. More than 0.                                                               |
| Maximum recovery delay seconds    | yes                   | yes          | 300.0                                                                        | The longest a pause can be. More than 0.                                                                                     |
| Recovery multiplier               | yes                   | yes          | 2.0                                                                          | What a pause is multiplied by each time the trial send when it ends fails. 1 or more.                                        |

The five recovery options set the
[back-off after failed sends](#back-off-after-failed-sends). An
implementation MUST reject a value outside the range given.
