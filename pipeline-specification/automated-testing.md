# Automated Testing

## Types of tests

The reference implementations contain a considerable number of tests for
both functional testing and regression testing.

The tests provided are almost all [unit tests](https://en.wikipedia.org/wiki/Unit_testing),
though some unit tests also serve as
[integration tests](https://en.wikipedia.org/wiki/Integration_testing) -
for example, requiring access to live cloud server instances to pass - however
they are not distinguished as such in continuous integration. Note that
some tests are perhaps incorrectly named as integration tests.

## Performance Tests

Some level of performance regression testing is carried out in certain areas.
This is, of necessity, a gross test, since unit tests are carried out in a
wide range of environments during CI and automated build and distribution.

Performance benchmarking is not carried out as part of automated testing. Hence,
external test tools, such as JMeter, are not used as part of automated testing.

## Test Frameworks

The reference implementations make use of standard test frameworks. Java uses
JUnit4 and JUnit5 while C# uses MSTest.

## Test Tools

Mocking frameworks, Mockito in Java and Moq in C#, are used quite extensively. It is
a matter of debate as to what extent is appropriate for such tools. On the
one hand they make creating stub implementations approachable, especially where
injection of test dependencies is not possible. On the other hand, it would
often be better to consider the need for injection of test dependencies in the
design of the classes under test.

It is somewhat inconsistent to provide interfaces and default
implementations of those interfaces without considering test implementations
of those interfaces, and use of those test implementations, rather than
using a mocking tool on the default implementation.

Note in particular that mocking a logger can't be considered
good practice since the logging frameworks concerned provide no-op loggers
for such purposes.

Use of mocking tools can have unwanted side effects in terms of performance
and in terms of making it quite difficult to determine causes of test failures
when they result from incorrect specification of the mocked object. Debugging
mocks can be a lot harder than debugging test implementations. Therefore it
is essential that implementors are very familiar with mocking or any other test
tool that is used when creating the tests.

Code coverage is another testing tool that may be helpful in seeing which
areas of logic require tests to be added. However, it is not recommended that
code coverage is used as a metric. This is because, even with 100% coverage,
there are many scenarios that might not be tested. Thus, the focus should be on
ensuring different usage scenarios are tested, rather than ensuring a certain
percentage of the code is covered by tests.

## Test Cases

This section itemizes key tests, by module of the reference
implementation they are found in.

In all cases all methods of all classes SHOULD be tested for correct operation
when valid data is supplied, and correct exceptional operation is taken for
incorrect data. The cases listed here are mostly concerned with testing that
underlying functionality is correctly implemented where internal state of
the object can vary. For example a Flow Data can only be processed once, so
there MUST be a test to check that an attempt to process it twice, fails.

Numerous additional tests exist (to a total of around 500, running to
thousands of lines of code) in the reference implementations and the code of
those implementations can be consulted for more details.

### FiftyOne.Pipeline.Core

Flow Data Element Data list:

- test adding, finding and listing Element Data, including adds from the
  members of a parallel group at the same time, with every member's Element
  Data present afterwards and listed in Pipeline order

Pipeline:

- test for correct processing of Flow Data with one, two and three Flow Elements.
- test of correct operation of parallel flow.
- test that throwing exceptions while processing does not prevent later Flow
  Elements from running and either throws an exception at the end or not (based
  on configuration)
- test that Flow Data contains correct errors at end.

PipelineBuilder and PipelineOptions:

- check exceptional operation such as adding a closed Flow Element
- check build from options
- check Build from serialized options with abbreviated names
  - check for serialized options containing wrong option and values
  - check for constructor values
- check build from fluent builder

Flow Data:

- check that Flow Data is processed exactly once on call of process
- check that attempt to process twice fails
- check that access to Flow Data when Pipeline closed fails
- check that access to Flow Data results before processing fails
- check that adding Evidence, Element Data, errors or warnings after
  processing fails
- check that the members of a parallel group can add errors and warnings at
  the same time, with all of them present afterwards
- check that exceptions thrown by members of a parallel group are added to
  the Flow Data's errors by the parallel element once every member has
  stopped

Flow Element:

Create a Test Element and associated data

- check correct process() logic
- check for correct creation of associated data type
- check for correct access following processing
- check, for every Flow Element in the repository, that a write to its
  Element Data after the Flow Element has finished processing fails, as
  [thread safety](features/thread-safety.md#element-data) requires

Java Only:

Lookup: The Java reference implementation allows interpolation of values
(environment variables etc.) in Pipeline options files. Test for correct
operation of the various items that can be interpolated.

### FiftyOne.Pipeline.Engines

Pipeline Overhead:

Create a test Pipeline and check that the processing cost is within
reasonable bound for the cases:

- repeated execution of Pipeline
- repeated execution of Pipeline with caching enabled on Engine
- repeated execution of Pipeline with parallel Flow Data (This is an
  advanced feature, so may not be implemented)

AspectEngine:

- check Aspect Engine uses cache correctly
- if the deprecated lazy loading option is still offered, check that setting
  it, with or without a timeout, changes nothing, so that the Engine processes
  on the calling thread and gives the same values
- check that a lazy property's task runs once, that every reader waits for
  it, and that a failed task gives every waiting reader its error
- check, where the package can run a task in the background, that the Cloud
  Request Engine's process function returns before the HTTP response
  arrives, that every reader of `json-response` waits for it, and that the
  request's task does not read the Flow Data, and, where the package cannot,
  that the response has arrived when the process function returns
- check that a failed Cloud Request Engine request met by Cloud Aspect
  Engines during processing is recorded once, as the Cloud Request Engine's
  error, and that one met after processing reaches only the reader, as an
  error from the read
- check, for a failed Cloud Request Engine request, that the Flow Data's
  errors hold one error, the Cloud Request Engine's, and that a read of a
  Property of each Cloud Aspect Engine gives the `CloudRequestFailed` reason,
  using the package's own Cloud Aspect Engines rather than stand-ins
  - with every one of the package's Cloud Aspect Engines, one after the
    other in one Pipeline
  - where the package offers parallel processing, with the Cloud Request
    Engine before the group and two Cloud Aspect Engines that have different
    Data Keys as members of one parallel group. A package with only one
    Cloud Aspect Engine of its own adds a second, built on the same Cloud
    Aspect Engine code with another Data Key
- check that an Engine whose Element Data another Flow Element also writes
  does not use a cache that gives one instance to more than one request, and
  that a cache that does not say which kind it is counts as one
- check the case where a Flow Element can declare an Engine's key after the
  Pipeline is built. The Engine stops using its cache once the key is declared
- check that disposing an Engine while process calls, lazy tasks and a
  refresh are running waits for them, with no crash and every value read
  intact

DataUpdateService:

DataUpdate is a complex process with many options.

- check that the options cannot be set inconsistently
- check that the callbacks are fired on update completion successfully
- check that Engine refresh is triggered on file update if configured
- check that programmatic update works correctly and resets remote update properly
- check that remote update triggers correctly and resets correctly in the event
  of both successful and unsuccessful download, with various failure scenarios
  such as HTTP timeout, HTTP 429, 400, MD5 check failure etc.
- check that Engine refreshes with correct data and that any data associated
  with earlier copy is freed correctly
- carry out a repeated refresh test to look for memory leaks
- check that refreshing from several threads at once, while Flow Data
  created before and during the refreshes are processed and read on other
  threads, leaves every value read intact

No test reaches the Distributor, as
[data update tests](features/data-updates.md#tests) says. A test of a data
update serves a data file the build has already fetched from a local HTTP
server in place of the Distributor.

The checks below are for
[License Keys with several products](features/data-updates.md#license-keys-with-several-products),
and are the same in every language. Each runs one check for an update
against a local HTTP server in place of the Distributor. The loaded data
file has the product name `V4TAC` and no product is configured, unless the
check says otherwise. The messages and statuses are those that
[data updates](features/data-updates.md#logging) lists.

- check that a first response with the data file gives one request with no
  `Product`, one `Checking for update from` message, and
  `AUTO_UPDATE_SUCCESS`
- check that a 300 that offers `IPIV4Enterprise` and `V4TAC`, with a
  `Location` header that names a second server, gives a second request to
  the first server with `Product=V4TAC` as the last parameter and the rest
  of the query unchanged, no request to the second server,
  `Requesting product` and then `Checking for update from` at Information
  level, and `AUTO_UPDATE_SUCCESS`
- check that a 300 whose only matching URI has `product=v4tac` gives a
  second request with `Product=v4tac`, and `AUTO_UPDATE_SUCCESS`
- check that a first request with an `If-Modified-Since` header, answered
  with a 300 that offers `V4TAC`, gives a second request with the same
  `If-Modified-Since` value
- check that a 300 in answer to the second request gives two requests and
  no third, the `HTTP status code '300'` message naming the URL of the
  second request, and `AUTO_UPDATE_HTTPS_ERR`
- check that a 300 that offers only `IPIV4Enterprise` gives one request,
  the message `Product 'V4TAC' is not offered` with
  `Products offered: 'IPIV4Enterprise'`, and `AUTO_UPDATE_HTTPS_ERR`
- check that a 300 that offers `V4TAC`, where no product name is known,
  gives one request, the message `Product '' is not offered` with
  `Products offered: 'V4TAC'`, and `AUTO_UPDATE_HTTPS_ERR`
- check that an update on start-up, with no Engine loaded and a data file of
  the product `V4TAC` at the configured location, answered with a 300 that
  offers `IPIV4Enterprise` and `V4TAC`, gives a second request with
  `Product=V4TAC`, and `AUTO_UPDATE_SUCCESS`, and the same for an IP
  Intelligence data file of the product `IPIV4Enterprise`
- check that an update on start-up, with no data file at the configured
  location, answered with a 300 that offers `V4TAC`, gives one request, the
  message `Product '' is not offered`, and `AUTO_UPDATE_HTTPS_ERR`
- check that a 300 whose body is not JSON, one with no `AvailableUris`
  list, one with an empty list, and one whose list gives no `Product`
  value, each gives one request, the `HTTP status code '300'` message, and
  `AUTO_UPDATE_HTTPS_ERR`
- check that a configured product of `V4TAC`, answered with a 300 that
  offers `V4TAC`, gives one request with `Product=V4TAC`, the
  `HTTP status code '300'` message, and `AUTO_UPDATE_HTTPS_ERR`
- check that a configured product of `V4TAC`, answered with a 403, gives
  one request with `Product=V4TAC`, the `Access denied` message, and
  `AUTO_UPDATE_ERR_403_FORBIDDEN`
- check that a data update URL of the caller's with `product=V4TAC` in its
  query, and another product in dataUpdateProduct, gives one request whose
  query has that parameter unchanged and no other `Product`, and that a 300
  in answer is the `HTTP status code '300'` message and
  `AUTO_UPDATE_HTTPS_ERR`
- check that a data update URL of the caller's with `Product=` in its
  query, answered with a 300 that offers `V4TAC`, gives a second request
  whose query has `Product=V4TAC` once, as the last parameter
- check that a 300 that offers `V4TAC`, followed by a 304 to the second
  request, gives the `No data newer than` message naming the URL of the
  second request, and `AUTO_UPDATE_NOT_NEEDED`
- check that a 307 from the first server to a second server, which answers
  with a 300 that offers `V4TAC`, gives a second request to the second
  server with `Product=V4TAC`, no request to a URI from the list, the
  `Requesting product` message naming the second server, and
  `AUTO_UPDATE_SUCCESS`

MissingPropertyService:

- check that "upgrade needed" is returned for a Property that is available in a different tier
- check that "unknown" is return for a Property that is not known
- check that "not in resource" is returned for Cloud Engine
- check unknown returned otherwise

### FiftyOne.Pipeline.Engines.Fiftyone

ShareUsage:

- check that ShareUsage substitutes illegal XML characters correctly and truncates values
- check that a batch whose send failed, because the request could not be
  made, had no answer in time or was answered with anything other than 200,
  is dropped rather than put back on the queue
- check that adding more data stops when queue is full and resumes when it is no longer so
- check that all data in the queue is sent
- check minimum batch size and maximum batch size
- check operation of tracker (i.e. not sending duplicated data)
- check, in a Pipeline with the
  [Sequence Element](pipeline-elements/sequence-element.md), once with the
  default options, once with all Evidence shared and once with track session
  on and the same session cookie in both requests, that two requests that
  differ only in `query.session-id` or `query.sequence`, with either key in
  any letter case, are shared once within the repeat Evidence interval, and
  that the record carries both, as they are in the Evidence after the
  Sequence Element has run, as Evidence entries, matching their names
  ignoring letter case, and in its `SessionId` and `Sequence` elements
- check operation of filtering of headers
- check, for parameters in a query string and in the form body of a POST
  request, that a `password` parameter no Flow Element accepts is never
  shared, even when all Evidence is shared, that a parameter whose name starts
  with `51D_` is shared, and that a parameter a Flow Element in the Pipeline
  accepts is shared
- check that setting the deprecated included query string parameters or share
  all query string parameters option changes nothing that is shared
- check, for cookies and the Cookie header found in the Evidence and in the
  web request supplied as `server.http-request`, that a cookie whose name does
  not start with `51D_`, the session cookie included when its name does not
  start with `51D_`, and the Cookie header are never shared, with track
  session on, in one run with all Evidence shared and in another with all
  Evidence not shared and a blocked HTTP headers list that leaves out Cookie,
  and that a cookie whose name starts with `51D_`, in any letter case, is
  shared
- check operation of SessionID
- check operation on shut down
- check that ShareUsage does not impose an undue burden on performance
- check that every Pipeline a builder makes has the usage sharing element
  last, outside any parallel group
- check that a builder refuses, with an error, a Pipeline that puts the usage
  sharing element anywhere but last, or in a parallel group
- check that every record carries a `ProcessId` element holding a version 4
  UUID in the string format that
  [process identifier](pipeline-elements/usage-sharing-element.md#process-identifier)
  gives, with its letters in either case, and, comparing identifiers ignoring
  letter case, that it is the same in every record one usage sharing element
  writes, and that two usage sharing elements built in one process write
  different identifiers
- check, with every invariant value known before the first record, and with
  the test moving time on rather than waiting, that the
  [invariant values](pipeline-elements/usage-sharing-element.md#invariant-values)
  are written to the first record and left out of the records after it, that
  a record written just under an hour after they were last written still
  leaves them out, and that the first record written once an hour or more has
  passed carries them and the records after it leave them out again
- check, in the same way, that when a message carrying the invariant values
  fails to send, after an earlier message carrying them was sent, the records
  written within the hour after the record in the failed message that carried
  them still leave them out, and the first record written once that hour has
  passed carries them
- check, in a package that can write a record before an invariant value is
  known, such as one that looks up the server address in the background,
  holding back that lookup in the test until records have been written, that
  the first record carries the invariant values with that value as an empty
  element, as
  [XML 1.0 section 3.1](https://www.w3.org/TR/xml/#sec-starttags) defines
  one, checked by reading the record as XML, that the records after it leave
  the invariant values out, within the hour, until that value or another such
  value becomes known, that all the invariant values are written again to the
  first record written after each such value becomes known and left out of
  the records after that, within the hour, until the next such value becomes
  known, and that a value does not change once known. A package that knows
  every invariant value before it writes the first record leaves this test
  out
- check that a record carrying the invariant values has one
  [`Package`](pipeline-elements/usage-sharing-element.md#processing) element
  for every 51Degrees package in use, being the package that holds the
  Pipeline, the package that holds each Flow Element and every 51Degrees
  package those depend on, each written once, with the name its package
  manager knows it by in the `Name` attribute and the version in use, as that
  package manager gives it, as its text, and that a record leaving out the
  invariant values has none
- check that a Flow Element from outside 51Degrees that gives a package name and
  version of its own adds no `Package` element, and that one that extends a
  51Degrees class and gives neither doesn't either

SetHeaders

- check that headers are set correctly, where multiple attempts to set
  same header, for example

### AgentSignature

With a Device Detection Engine before the Agent Signature Element, and the
Derived Property Element running the Human Confidence script after both. The
Engine's Properties include `IsCrawler` unless the line says otherwise:

- check a request with a desktop Chrome `User-Agent`, the Evidence that the
  51Degrees JavaScript sends once it has run, and a Web Bot Auth signature. It
  gives `IsCrawler` true in the `device` Element Data and a `HumanConfidence` of
  Low. Check it for each of the outcomes Invalid, Unverified, Timeout, and
  Verified
- check, with an on-premise Device Detection Engine, that the same request
  without the Evidence from the JavaScript gives `IsCrawler` true, and a
  `HumanConfidence` with no value
- check that the same request with no signature headers leaves the `device`
  Element Data as Device Detection wrote it, and the same
  `HumanConfidence` as a Pipeline with no Agent Signature Element gives
- check that a request with one of `Signature` and `Signature-Input` and
  not the other, with signatures that carry another tag or none, or with a
  `Signature-Agent` header alone, leaves `IsCrawler` as Device Detection
  wrote it
- check the same for a `Signature` or `Signature-Input` header that cannot be
  read, for a tagged `Signature-Input` member whose label is not in
  `Signature`, and for a `tag` written as a Token
- check the same for a signature under the `query.` keys where forwarded
  Evidence is not trusted, which reports Unverified with reason
  `ForwardedNotTrusted`
- check that a request with several signatures, one of them tagged
  `web-bot-auth`, gives `IsCrawler` true
- check that a Web Bot Auth signature leaves every other Property of the
  `device` Element Data as Device Detection wrote it
- check, with `Signature` holding a member `sig1`, that a `Signature-Input`
  of `sig1=?1;tag="web-bot-auth"`, a bare item and not an Inner List,
  leaves `IsCrawler` as Device Detection wrote it, that an Inner List with
  `tag="web-bot-auth"` gives `IsCrawler` true, and that an Inner List
  without the tag leaves it
- check that a signature whose covered components name one identifier
  twice, such as `"@authority"`, reports Invalid with reason `Malformed`,
  and that the request still gives `IsCrawler` true
- check the same for `"signature-agent";key="sig";req` beside
  `"signature-agent";req;key="sig"`, which are one identifier with its
  parameters in another order
- check that a signature covering `"@authority"`, `"@query"`, and
  `"@target-uri"`, for a request whose query is 40,000 bytes long, reports
  Unverified with reason `BaseTooLarge` and still gives `IsCrawler` true
- check that the same signature is checked as usual where the query is 1,000
  bytes long
- check that a base of exactly 65,536 bytes is built and one of 65,537 is not
- check that a component that takes the base past the limit gives
  `BaseTooLarge` where a header the Element does not accept is listed after it,
  and that the reason is `ComponentUnavailable` where that header is listed
  first
- check that a `nonce` of 66,000 bytes gives `BaseTooLarge` where `"@authority"`
  is listed before a header the Element does not accept
- check that a component with a parameter the Element does not know, such as
  `"host";x=1`, or one that does not apply to it, such as `"@method";key="a"`,
  reports Unverified with reason `ComponentUnavailable`
- check that a signature covering `"signature-agent";key="sig"` and
  `"@authority";x=1`, and no other component that ties it to the request, reports
  `ComponentUnavailable` and not `UnboundSignature`, where the `Signature-Agent`
  header has a member `sig`
- check that a signature covering `"@authority"` and
  `"signature-agent";key="sig";x=1` reports `ComponentUnavailable` and not
  `NoAgent`, where the `Signature-Agent` header has a member `sig`
- check, with a `Signature-Input` member `sig1` that is an Inner List with
  `tag="web-bot-auth"`, that a `Signature` member `sig1` holding a Byte
  Sequence gives `IsCrawler` true, and that `sig1=?1` and `sig1=abc`, which
  are not Byte Sequences, leave `IsCrawler` as Device Detection wrote it
- check that each of those members of the wrong type reports Invalid with
  reason `Malformed`, and that a good signature `sig1` beside a member
  `sig2=?1` in both headers reports the same and gives `IsCrawler` true
- check that a fetch refuses each of these addresses:
  - `10.0.0.1`, in a block that the registries mark False
  - `2002:808:808::1` (6to4) and `2001::1` (Teredo), in blocks marked `N/A`
  - `192.88.99.1`, in a block with a blank mark
  - `224.0.0.1`, a multicast address
  - `fec0::1`, a site-local address
  - `64:ff9b::a00:1` (NAT64) and `::a00:1` (IPv4-compatible), which carry
    `10.0.0.1`
- check that a fetch takes `192.0.0.9`, which is marked True inside a block
  marked False, and `64:ff9b::808:808` and `::808:808`, which carry `8.8.8.8`
- check that the IPv4-mapped address `::ffff:808:808` is refused where it is
  written in the URI, and is read as `8.8.8.8` where a name resolves to it
- check, with a client that the caller supplies, that a URI with a refused
  address is refused before the client is used
- check that a name that resolves to a refused address and to one that passes
  is fetched from the one that passes, and that a name with only refused
  addresses reports Unverified with reason `DirectoryUnavailable`
- check that a request with a Web Bot Auth signature and an unreadable
  `Signature-Agent` header, or with none, gives `IsCrawler` true
- check that a `keyid` written as a Token reports `MissingParameter`, that an
  `alg` or a `nonce` written as a Token is read as absent, and that a
  `signature-agent` component whose `key` is a Token reports `NoAgent`
- check that an RSA key with a modulus shorter than 2,048 bits reports Invalid
  with reason `SignatureMismatch`
- check that a key directory response is not used where its `Content-Digest`
  does not match, where the signature tagged for the directory does not check
  out, or where that tag has no `Signature` member that can be read
- check that a key directory response is used where it has no signature, where
  its signature has another tag or the tag as a Token, and where its
  `Content-Digest` or `Signature-Input` cannot be read
- check that, while every refresh fails, a key directory already held answers
  for one further cache lifetime and no longer
- check that, where forwarded Evidence is trusted, a signature under the
  `query.` keys gives `IsCrawler` true
- check, with a cloud Device Detection Engine, that a Web Bot Auth signature
  gives `IsCrawler` true where the cloud request failed, and where the response
  has no `device` portion
- check, with a Device Detection Engine built with Property names that leave
  `IsCrawler` out, and no Derived Property Element, that a request with a Web Bot
  Auth signature leaves the `device` Element Data as Device Detection wrote it. A
  read of `IsCrawler` gives `PropertyExcludedFromEngineConfiguration`, where the
  Engine is on-premise and its data file has `IsCrawler`
- check the same with a Resource Key that does not include `IsCrawler`. The read
  gives `PropertyNotAccessibleWithResourceKey`, where the key includes another
  `device` Property and the cloud request worked
- check the same with a data file that does not have `IsCrawler`. The read gives
  `DataFileUpgradeRequired`, where the Engine's metadata lists `IsCrawler` or its
  Element Data has a typed accessor for it
- check, with a Resource Key that includes `IsCrawler`, a request with a Web Bot
  Auth signature while the request for the key's Properties fails, the Engine's own
  retry included. The Element writes nothing, and the only fetch is that retry.
  A read of `IsCrawler` gives the value in the cloud response, or
  `CloudRequestFailed` where the response has none. Once the Properties have
  loaded, a further such request gives `IsCrawler` true
- check, with an on-premise Device Detection Engine, that every way of reading
  `IsCrawler` gives the value the Element set
- check that, in a Pipeline with no Device Detection Engine, the Element
  adds no error or warning and reports its own Properties as it does with
  one
- check that building the Pipeline writes no warning where the Element comes
  after Device Detection and is not in a parallel group, with Device Detection
  in a group before it and on its own
- check that building the Pipeline writes one warning, and still builds it,
  where the Element comes before Device Detection, in a parallel group or not
- check the same where the Element and Device Detection are in the same parallel
  group
- check the same where the Element is in a parallel group that comes after
  Device Detection and does not hold it
- check a request with a Web Bot Auth signature where the Element is in a parallel
  group after Device Detection, and where it is in the same group. `IsCrawler`
  stays as Device Detection wrote it, and the Element gives its own Properties
- check that an Element alone in a group, after Device Detection, sets
  `IsCrawler`, and that no warning is written
- check, where a group can hold a group, that an Element alone in a group inside
  one that has other members leaves `IsCrawler` as Device Detection wrote it
- check that the warning for each layout that has one says that the Element does
  not set `IsCrawler`
- check a Pipeline that has Device Detection and runs Flow Elements in parallel,
  where it cannot be told whether the Element is in a group. The Element leaves
  `IsCrawler` as Device Detection wrote it. One warning says that `IsCrawler` is
  not set, and none names a layout
- check that building the Pipeline writes no warning where it has no Device
  Detection, with the Element in a parallel group and not
- in an implementation whose Engines can still process in a background
  task, check that the Element sets `IsCrawler` after such a Device
  Detection has finished, and sets nothing where that Device Detection
  does not finish within its lazy loading timeout or fails
- check that a Pipeline with the Element and an Engine under the `device` key
  does not build where the Engine has a cache that gives one instance to more than
  one request, in a parallel group or not, and from a configuration file as well
  as in code
- check that the Engine refuses such a cache added after such a Pipeline is
  built, and that a cloud Device Detection Engine refuses it too
- check that an Engine under the `device` key that supports a cache takes one
  that gives each request a copy of its own, before the Pipeline is built and
  after
- check that a cloud Device Detection Engine given a cache before the Pipeline
  is built ignores it with one warning, and that the Pipeline is built

### JSONBuilder

- check that the output is valid JSON
- check that the maximum iterations is observed
- check that disallowed elements are not put in the output
- check that the serialization is correct

### JavaScriptBuilder

- check for normal, empty, invalid and delayed execution Properties

### Web

Tests in this area will vary by the Web support features of the language and platform.

Some Aspects of these tests look rather like integration tests and ideally will
require a [headless browser](https://en.wikipedia.org/wiki/Headless_browser) for execution.

Things to check:

- operation of the SetHeaders Engine
- operation of the JSON and JavaScript Engines
  - operation of the JavaScript that is produced  
- operation of the Sequence Element

### AgentSignature, a signature that was passed on

- with forwarded Evidence not trusted, check each
  [case of a signature that was passed on](pipeline-elements/agent-signature-element.md#a-signature-that-was-passed-on):
  - a signed link with `signature` alone reports Absent with reason `NoSignature`
  - both parameters without the text `web-bot-auth` report the same
  - both parameters with that text report Unverified with reason
    `ForwardedNotTrusted`
  - the same parameters beside the request's own signature headers report what the
    headers alone report
  - an empty parameter counts as one that is not there
  - a parameter sent twice, and form fields of a POST body
  - the text in another letter case, and a key in another letter case
- check that a request that reports `ForwardedNotTrusted` causes no fetch and gives
  no other Property a value
- check that it leaves `IsCrawler` in the `device` Element Data as it was
- check, with forwarded Evidence trusted and not trusted, that the published list has
  no `query.` form of the eight names
- check each
  [case of a front Pipeline](pipeline-elements/agent-signature-element.md#trusting-forwarded-evidence)
  with the Cloud Request Engine, usage sharing, and the JavaScript Builder
- check that two requests that differ in one of the two parameters have different
  ETags

### Evidence that is not sent, and values that were lost

- check, in a cloud request and in usage sharing, that a `referer` is cut at the first
  `?` or `#`, with either one first, and that `authorization`,
  `proxy-authorization`, and `referer` have the same rule after another prefix, such
  as `server.authorization`
- check that a key the Cloud Request Engine never sends is not in its accepted
  Evidence where the server lists it, and that two requests that differ only in such
  a value share one cached result
- check that a request with a value that is accepted and not in the Evidence is
  processed whatever its `If-None-Match` header, and has no ETag

### AgentSignature, an empty query and the size of a key

With a signature that covers `@target-uri` and an empty `server.request-query`:

- one made without a `?` reports Verified
- one made with a `?` reports Unverified with reason `ComponentUnavailable`, and causes
  no second fetch
- one that matches neither reports Invalid with reason `SignatureMismatch`
- one whose base is past 64 KB only with the `?`, and that does not match without it,
  reports Unverified with reason `ComponentUnavailable`

With an RSA key:

- one of 2,048 bits and one of 8,192 bits can each check a signature
- one of 2,047 bits and one of 8,193 bits report Invalid with reason
  `SignatureMismatch`
