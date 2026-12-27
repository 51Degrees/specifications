# Human Confidence

Human Confidence is how confident the remote server is that a person is
using the browser. This page says what a consumer reads, what the language
package does when the Value reaches the publisher's server sealed, how the
remote server answers a redemption, and what a 51Did carries.

A sealed result is one the browser carries exactly as the remote server made
it. Redemption takes a sealed result and gives the unsealed result. For Human
Confidence the unsealed result is the Value, being `High`, `Medium`, or
`Low`.

## What a consumer reads

A consumer reads two Properties of the `derived` Element Data, as set out in
[Derived Property Element](../pipeline-elements/derived-property-element.md),
and nothing more. A consumer never reads a Value from a sealed result. Its
server redeems one in one of the three ways that
[How a server redeems a sealed result](#how-a-server-redeems-a-sealed-result)
sets out.

| **Property**            | **Values**                 |
|-------------------------|----------------------------|
| `HumanConfidence`       | `High`, `Medium`, or `Low` |
| `HumanConfidenceSource` | `Active` or `Passive`      |

HumanConfidence is never `Unknown`. Where it can't be worked out, it has no
value, with a message that says what happened and what to do, and the
built-in script in
[Derived Property Element](../pipeline-elements/derived-property-element.md)
does the same. A sealed result always redeems to `High`, `Medium`, or `Low`.

HumanConfidenceSource is `Passive` or `Active`. A sealed result, once
redeemed, gives the Value and the source it carries.

A server's call reaches the remote server over the server's own connection,
so what the remote server sees of that connection is the server's and never
the visitor's. On a call through a server only what the server supplies
counts, being the visitor's `ja4`, `h2`, and `client-ip`, as the remote
server receives them. A server that passes on the browser test answers
supplies those as well.

The route decides whether HumanConfidence is sealed, never its source.
Through the web browser, HumanConfidence is always a sealed result, whether
it is `Active` or `Passive`, because the browser can't be trusted. Through a
server, it is never sealed. A call comes through a server where the call
itself presents a License Key valid for Human Confidence and requests
HumanConfidence. A License Key that is valid, on a call that does not
request HumanConfidence, is not enough. Every other call
gets a sealed result, being the 51Degrees client script, the browser's own
calls, and a server's call that presents a Resource Key alone. Only a call
through a server redeems a sealed result.
[When HumanConfidence arrives sealed](#when-humanconfidence-arrives-sealed)
sets out what follows. On a request that carries no sealed result, the two Properties are
the ones the Pipeline gives without this page, which where the Pipeline uses
the cloud are the ones in the `derived` member of the remote server's
response.

Where the request has no sealed result, HumanConfidence is High, Medium or
Low and nothing else. If the remote server returns any other string,
for example a sealed value meant for a server to redeem, the Property has no
value and the [Missing Properties](properties.md#missing-properties) reason
applies.

Where the credential does not carry HumanConfidence or HumanConfidenceSource,
and the request carries no sealed result, that Property has no value, and a
read of it gives a message that says why, as for any other Property the
credential does not carry. The message is the remote server's null reason
where the response holds the Property as null, as the
[Cloud Aspect Engine](../pipeline-elements/cloud-aspect-engine.md#processing)
describes, and the reason from
[Missing Properties](properties.md#missing-properties) where the response
leaves the Property out. A test that reads either Property with such a
credential MUST expect no value and that message, and an example shows that
message as it shows any other Property with no value.

## When HumanConfidence arrives sealed

Where the page uses the 51Degrees client script with the remote server,
HumanConfidence reaches the page as a sealed result, `Active` or `Passive`.
The consumer's own page code always sends it to the publisher's server as
the parameter `humanconfidence`, which the
[web integration](web-integration.md#populating-evidence) adds as the
Evidence `query.humanconfidence`. Page code never reads HumanConfidenceSource
to decide whether to send it. A package's documentation gives the lines of
page code a consumer writes.

### How a server redeems a sealed result

The page code hands the sealed result to its server, as it does a 51Did,
and nothing does this for it. The server then redeems the sealed result in
one of three ways.

1. Through its Pipeline, with the sealed result as the Evidence
   `query.humanconfidence`, as the rest of this section and
   [Redeeming through the JSON call](#redeeming-through-the-json-call) set
   out. This is the normal course. The consumer reads the two Properties
   and never a status.
2. Through the
   [Human Confidence class library](#the-human-confidence-class-library) in
   its language, as a 51Did is redeemed through the 51Did client.
3. With its own request to `hc/redeem`, as
   [The redeem endpoints](#the-redeem-endpoints) sets out.

The class library and the request to `hc/redeem` are outside a Pipeline,
and give the redemption's status, as a 51Did redemption does.

A request carries a sealed result where its Evidence holds
`query.humanconfidence` with a value that is not empty or only white space.
A value that is empty or only white space is no sealed result, and the
package does not send it to the remote server. On every request that
carries a sealed result, the Cloud Request Engine in the package's
server-side Pipeline MUST redeem the sealed result itself, as
[Redeeming through the JSON call](#redeeming-through-the-json-call) sets
out, and MUST give the two Properties as this table says.

| **Case**                           | **HumanConfidenceSource**                              | **HumanConfidence**                   |
|------------------------------------|--------------------------------------------------------|---------------------------------------|
| The sealed result was redeemed     | `Passive` or `Active`, as the sealed result carries it | The Value, `High`, `Medium`, or `Low` |
| The sealed result was not redeemed | No value, with a message that says why                 | `Medium`                              |

The Value is `Medium` whenever a sealed result was not redeemed, because
Human Confidence can't be worked out from a sealed result that didn't
redeem. The remote server gives the same Value for a sealed result it does
not redeem. A package MUST NOT give `High` or `Low` for a sealed result it
has not redeemed.

After a redemption HumanConfidenceSource is `Passive` or `Active`, as the
sealed result carries it, and a package never chooses either word itself.
Where the sealed result was not redeemed, HumanConfidence is `Medium` and
HumanConfidenceSource has no value, which shows that something went wrong.
Its message says why, as
[Where the sealed result is not redeemed](#where-the-sealed-result-is-not-redeemed)
sets out. HumanConfidenceSource has no value only where HumanConfidence is
`Medium`. Through a Pipeline there is no status Property, and nothing else
is returned.

A package MUST redeem a sealed result once for a request. Every read of
HumanConfidence for that request gives the same Value and makes no further
request to the remote server.

On a request that carries no sealed result, nothing on this page changes
what the Pipeline does.

Through a Pipeline, redemption belongs to the package, so an example that
uses a Pipeline only shows the two Properties being read.

## The transaction

Each sealed result is bound to the page that asked for it by a
**transaction**, a value used for one page only. The name is the one a
[sealed 51Did creator context result](../../did-specification/package-surface.md#a-sealed-creator-context-result)
uses. Through a Pipeline the package issues the transaction, so a
transaction is REQUIRED for every sealed result a Pipeline redeems. Outside
a Pipeline, and for 51Did, the caller issues the transaction and it is
OPTIONAL. The
[Human Confidence class library](#the-human-confidence-class-library) sends
whatever transaction the caller gives it, even an empty one, which is what
the 51Did client does for a sealed creator context result. `hc/redeem`
accepts any transaction it is sent, empty or not, and redeems only where
the transaction matches (see
[How the remote server redeems a sealed result](#how-the-remote-server-redeems-a-sealed-result)).

In this specification a challenge is only a type of browser test, and never
this value. The transaction was once called a challenge, and 51Did keeps
`challenge` as an obsolete name for it.

The three rules below apply through a Pipeline.

1. The package MUST give each page it serves a new transaction, and MUST
   keep the transaction on the server, under a page id it puts in the page.
2. The consumer's page code sends the transaction to the remote server
   when it asks for Human Confidence, and the remote server binds the
   sealed result to that transaction. The page code also sends the page id
   back with the sealed result.
3. The package MUST send the transaction it kept when it redeems the sealed
   result, so the sealed result redeems only for the page it was made for.
   It looks the transaction up by the `query.humanconfidencepage` the page
   sends back, then deletes it, so each page id works once. Deleted means
   that it can never be used again.

When it works through a Pipeline, a package MUST NOT use one transaction
for two pages, and MUST NOT take the transaction it redeems with from the
request. The package issues and checks the transaction itself. The
consumer's page code carries the transaction and the page id in the way
the package's documentation shows, but the consumer never makes or reads
either.

The server that served the page is where the package keeps a transaction
it issues through a Pipeline, so the request that carries the sealed
result has to reach that server. If the request reaches another server,
that server holds no transaction for the page and the sealed result is
not redeemed.

## Redeeming through the JSON call

The JSON call is the request that the
[Cloud Request Engine](../pipeline-elements/cloud-request-engine.md) makes to
the `json` endpoint for each Flow Data, as its
[processing](../pipeline-elements/cloud-request-engine.md#processing)
describes. Through a Pipeline, the package redeems in that call and makes
no other request to redeem. The call holds this Evidence.

| **Evidence**            | **Value**                                |
|-------------------------|------------------------------------------|
| `query.humanconfidence` | The sealed result, exactly as it arrived |
| `query.transaction`     | The transaction the package kept         |

The transaction the package kept MUST be the only transaction in the call.
Evidence under any prefix whose key strips to `transaction` or `challenge`,
in any letter case, MUST therefore be left out of the call, as the Engine's
[processing](../pipeline-elements/cloud-request-engine.md#processing) does
for `values`, `resource`, `license`, and `licence`, and the package's own
transaction sent as `transaction` in its place. `challenge` is left out as
well, because it is the older name for the same value.

The page id travels only to the browser, so Evidence whose key strips to
`humanconfidencepage`, in any letter case and under any prefix, is left out
of the call too. Only `query.humanconfidence` carries the sealed result to
redeem, so a `humanconfidence` under any other prefix is left out as well.

The call carries the
[License Key](../pipeline-elements/cloud-request-engine.md#license-key) from
the package's own configuration, and a package MUST NOT take the License Key
from Evidence. On a request that carries a sealed result, its
[Requested Properties](../pipeline-elements/cloud-request-engine.md#requested-properties)
MUST name `derived.HumanConfidence` and `derived.HumanConfidenceSource`,
which the package adds where the configured list does not hold them. A name
the package adds MUST be left out
of the comparison and the report that
[Properties the remote server did not return](../pipeline-elements/cloud-request-engine.md#properties-the-remote-server-did-not-return)
describes, so the report is made for the configured list alone and stays
the same from one request to the next. The Engine removes the prefixes as
it does for all Evidence, so the remote server receives `humanconfidence` and
`transaction`, beside `license`.

The call is the Engine's one request for the Flow Data, so the Engine's
`TimeoutSeconds` applies to it, and redemption has no timeout of its own.

The response gives the Value as `humanconfidence` in its `derived` member,
being `High`, `Medium`, or `Low`, which the package exposes as
HumanConfidence, and `humanconfidencesource` beside it, which the package
exposes as HumanConfidenceSource, being `Passive` or `Active` where the
sealed result redeemed. Where it did not, `humanconfidencesource` is null,
with a null reason that names the redemption's status. That member answers
for the sealed result alone, as
[How the remote server redeems a sealed result](#how-the-remote-server-redeems-a-sealed-result)
sets out.

### Where the sealed result is not redeemed

On a request that carries a sealed result, a package MUST give
HumanConfidence `Medium` and HumanConfidenceSource no value with a message
that says why, where any of these is true:

- Nothing in the Pipeline redeems the sealed result, as where it has no
  Cloud Request Engine
- The Cloud Request Engine has no License Key
- The package holds no transaction it kept for the page the request came
  from, as when the transaction was used before
- The Cloud Request Engine made no request for the Flow Data, as in a
  [recovery period](../pipeline-elements/cloud-request-engine.md#recovery-mode)
- The request failed, or did not complete within `TimeoutSeconds`
- The response's top-level `errors` list says that HumanConfidence is not
  covered by the credential
- The `derived` member of the response is absent, or holds no
  `humanconfidence`
- The `humanconfidence` in the response is null, or is any value other than
  `High`, `Medium`, or `Low`, `Unknown` included
- The `humanconfidencesource` in the response is anything other than
  `Passive` or `Active`

Every message says what happened and then what to do about it, in that
order, and is worded the same in every language and in the remote server.

Where the response holds `humanconfidencesource` as null, the message is the
remote server's null reason for it, passed on unchanged. The remote server
words it for the redemption's status, as this table gives it.

| **Status**    | **The remote server's null reason**                                                                          |
|---------------|--------------------------------------------------------------------------------------------------------------|
| `expired`     | `No value: the sealed result expired. Redeem it within 10 seconds of it being made.`                         |
| `replayed`    | `No value: the sealed result was replayed. Each one redeems once, so get a new one from the page.`           |
| `unreadable`  | `No value: the sealed result was unreadable. Send it exactly as the page received it, with its transaction.` |
| `unconfirmed` | `No value: the redemption was unconfirmed. Try again.`                                                       |

In every other case the message is the package's own for the case, worded
exactly as this table gives it. Where more than one case is true, the
message is for the first of them in the list above. A package never adds a
status Property.

| **Case**                                      | **Message**                                                                                                                                                                  |
|-----------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Nothing in the Pipeline redeems               | `No value: nothing in the Pipeline redeems the sealed result. Add a Cloud Request Engine with a License Key valid for Human Confidence, as the package documentation shows.` |
| No License Key                                | `No value: the Cloud Request Engine has no License Key. Give it a License Key valid for Human Confidence.`                                                                   |
| No transaction kept for the page              | `No value: no transaction is kept for this page. Send the sealed result once, with its page id, to the server that served the page.`                                         |
| No request made                               | `No value: the Cloud Request Engine made no request, because it is in a recovery period. Try again later.`                                                                   |
| The request failed or timed out               | `No value: the request to the remote server failed or timed out. Check the connection to the remote server and try again.`                                                   |
| HumanConfidence not covered                   | `No value: the License Key does not cover HumanConfidence. Use a License Key valid for Human Confidence.`                                                                    |
| No `humanconfidence` in the response          | `No value: the remote server returned no HumanConfidence. Check that the cloud endpoint supports Human Confidence.`                                                          |
| `humanconfidence` not High, Medium, or Low    | `No value: the remote server returned a HumanConfidence this package does not know. Update the package.`                                                                     |
| `humanconfidencesource` not Passive or Active | `No value: the remote server returned a HumanConfidenceSource this package does not know. Update the package.`                                                               |

With no Cloud Request Engine in the Pipeline, the
[Cloud Aspect Engine](../pipeline-elements/cloud-aspect-engine.md) for the
derived Properties still builds. For a request without a sealed result, both
Properties then have no value, and the message says the Pipeline has no Cloud
Request Engine.

A read of HumanConfidence or HumanConfidenceSource MUST NOT throw for any of
these, and MUST NOT add an error of its own to the Flow Data. A failed
request is still recorded once as the Cloud Request Engine's error, as its
[processing](../pipeline-elements/cloud-request-engine.md#processing)
describes, and [exception handling](exception-handling.md#process-function)
applies to that error as it does on any other request. A failure met once
processing has finished would otherwise reach the reader as an error from
the read, as that processing describes. For these two Properties on a
request that carries a sealed result, the read gives HumanConfidence
`Medium` and HumanConfidenceSource no value with that message, in its place.

## The Human Confidence class library

The Human Confidence class library redeems a sealed result outside a
Pipeline, as the 51Did client redeems a sealed creator context result. It
sits beside the 51Did client, in the same package, and shares that client's
Redemption outcome, transport, and error handling.

It redeems a sealed result with one POST request to `hc/redeem` under the
cloud endpoint it was given. Where it was given none, it uses the address in
`_51DEGREES_CLOUD_ENDPOINT`, as
[Environment variables](environment-variables.md#settings) sets out, and
where that is not set, `https://cloud.51degrees.com/api/v4/`. Every input
goes in the form body, and none in the URL.

| **Input**      | **Value**                                                                 |
|----------------|---------------------------------------------------------------------------|
| `sealedResult` | The sealed result, exactly as the caller received it.                     |
| `transaction`  | The transaction the page was given, or empty where it was given none.     |
| `license`      | The License Key the class library was given.                              |

The caller issues the transaction and gives it to the class library, which
sends it exactly as it was given and never makes one of its own.

The class library exposes three values from the answer.

| **Value**              | **From the answer**                                                                                                                        |
|------------------------|--------------------------------------------------------------------------------------------------------------------------------------------|
| HumanConfidence        | `humanConfidence`, being `High`, `Medium`, or `Low`                                                                                        |
| HumanConfidenceSource  | `humanConfidenceSource`, being `Passive` or `Active`                                                                                       |
| The Redemption outcome | `status`, with the values that [The Redemption outcome](../../did-specification/package-surface.md#the-redemption-outcome) gives for 51Did. Wherever it is not Success, HumanConfidence is `Medium` and HumanConfidenceSource has no value. |

The class library reads the answer where the status code is 200 or 503, and
reports a 503 as Unconfirmed whatever its body holds. Where the body of a
200 is not a JSON object, or holds no `status`, it reports the Redemption
outcome as Unreadable. It does the same where `status` is `success` but
`humanConfidence` is not `High`, `Medium`, or `Low`, or
`humanConfidenceSource` is not `Passive` or `Active`, because a package MUST
NOT read a value it does not know as a pass. It makes one request for each
sealed result and never repeats it, because a sealed result redeems once.
For any other status code, and where the request does not complete, it
raises an error and reports no outcome, as the 51Did client does.

Its calls keep to the
[Cloud Request Engine's rules for HTTP requests](../pipeline-elements/cloud-request-engine.md#http-requests),
so it never follows a redirect. It never writes the sealed result, the
License Key, or the transaction to a log entry or an error message.

## How the remote server redeems a sealed result

The remote server redeems sealed Human Confidence results and sealed 51Did
creator context results under the same rules.

- A sealed result redeems once.
- A sealed result redeems within 10 seconds of being made.
- A sealed result redeems only for the account it was made for.
- A sealed result made with a transaction redeems only with that
  transaction, and one made with none only with none.
- A response that carries an unsealed result is never cached.

### The redeem endpoints

The remote server has two redeem endpoints, and both answer in the same
shape. `id/redeem` redeems a sealed 51Did creator context result, as
[Package surface](../../did-specification/package-surface.md#a-sealed-creator-context-result)
sets out for a package. `hc/redeem` redeems a sealed Human Confidence result
for a server that calls it itself or through the
[Human Confidence class library](#the-human-confidence-class-library). Through
a Pipeline, the Cloud Request Engine redeems through the JSON call instead.

Both endpoints take the sealed result as `sealedResult` and the License Key
of the account it was made for, plus `transaction` if the sealed result was
made with one. `id/redeem` also takes the 51Did as `51did`, and still accepts
the old names `result` and `challenge` (see
[Package surface](../../did-specification/package-surface.md#names-that-are-obsolete)).
`hc/redeem` accepts neither, and ignores `value` too, so a call that sends
only `value` has no sealed result and is not redeemed.

Both answer with a JSON object that holds these members.

| **Member**                           | **`id/redeem`**                                                     | **`hc/redeem`**                                                            |
|--------------------------------------|---------------------------------------------------------------------|----------------------------------------------------------------------------|
| The unsealed result                  | `signature`, `context`, `factors` where sent, and `humanConfidence` | `humanConfidence`, and `humanConfidenceSource` where `status` is `success` |
| `status`                             | What happened                                                       | What happened                                                              |
| `verifiedAt`, `secondsSinceVerified` | Where `status` is `success` or `expired`                            | The same                                                                   |

`status` holds one of these words, which are the same at both endpoints.

| **`status`**  | **Meaning**                                                               |
|---------------|---------------------------------------------------------------------------|
| `success`     | The sealed result redeemed.                                               |
| `expired`     | The sealed result was not redeemed in time.                               |
| `replayed`    | The sealed result had already been redeemed.                              |
| `unreadable`  | The remote server could not read the sealed result with the inputs given. |
| `unconfirmed` | The remote server could not complete the redemption.                      |

The status code is 503 for `unconfirmed`, inviting a retry, and 200 for
every other answer.

`verifiedAt` is when the check was made, in UTC to the second, and
`secondsSinceVerified` is the number of seconds since then.

At `hc/redeem`, `humanConfidence` is `High`, `Medium`, or `Low`. Wherever
`status` is not `success`, `humanConfidence` is `Medium` and there is no
`humanConfidenceSource`. Where `status` is `success`, `humanConfidenceSource`
is `Passive` or `Active`, as the sealed result carries it.

At `id/redeem`, the unsealed result is present only where `status` is
`success`. On any other status, `context` holds the same word as `status`,
as it did before `status` was added. On `success`, `humanConfidence` is the
Value the 51Did carries, or `humanConfidenceNullReason` in its place, as
[The Human Confidence Value](../../did-specification/package-surface.md#the-human-confidence-value)
sets out.

### The JSON call

Only a call through a server, as
[What a consumer reads](#what-a-consumer-reads) defines it, has its sealed
result redeemed. A call through the browser that carries a sealed result
gets a new sealed result in its place.

On a call through a server that holds `humanconfidence`, the
`humanconfidence` in the `derived` member of the response answers for that
sealed result alone. It is the Value where the sealed result redeemed, and
`Medium` where it did not. The `humanconfidencesource` beside it is
`Passive` or `Active`, as the sealed result carries it, where it redeemed.
Where it did not, `humanconfidencesource` is null, with a null reason that
names the redemption's status and says what to do, as
[Where the sealed result is not redeemed](#where-the-sealed-result-is-not-redeemed)
gives it. The remote server never answers such a call with a Value worked
out from the call's other Evidence.

An unsealed result is a value created for one request, so the rule for a
request that carries a sealed result is in
[Caching](caching.md#values-created-for-one-request).

## Human Confidence in a 51Did

A 51Did can carry the Value the browser tests worked out on the call that
made it, so that a receiver of the 51Did can check whether it was made for a
person. Where no Value was worked out, the 51Did carries Absent.
[The Human Confidence Value](../../did-specification/package-surface.md#the-human-confidence-value)
says who can read it, which values there are, and on which request a 51Did
arrives when the call requested HumanConfidence.

## When a page's results complete

A request that names HumanConfidence is also given the browser tests. They
are Properties of the `browserderived` Element whose
[metadata](properties.md#property-metadata) gives the
[javascript type](properties.md#the-javascript-type), and there can be any
number of them. The remote server returns `browserderived` like any other
Element. A package MUST put every Property of `browserderived` that the
remote server returns into the Flow Data, through an Engine that reads
`browserderived` from the response as a
[Cloud Aspect Engine](../pipeline-elements/cloud-aspect-engine.md#processing)
reads its Element. That Engine takes each Property's type from the
[Cloud Request Engine](../pipeline-elements/cloud-request-engine.md)'s
accessible Properties, so the
[JSON Builder](../pipeline-elements/json-builder.md) lists its JavaScript
Properties like any other. Until those are read, the Engine works out each
type from the value, as any Cloud Aspect Engine does, so no browser test
is listed or run, and the page gets HumanConfidenceSource `Passive`. The
metadata alone says which Properties are browser tests, so this
specification names none of them. A package's
client side JavaScript processing MUST handle each one as it handles any
other JavaScript Property, and a package MUST NOT single out any one by a
name written into the package. The
[JavaScript Builder](../pipeline-elements/javascript-builder.md)'s client
script runs them, and sends the answers with its next request. So on a page:

- The first response holds every Property the request named.
  HumanConfidenceSource is `Passive`, and HumanConfidence is a sealed
  result.
- The client script reports complete only after the response to the
  request that carries the browser test answers. Its complete handlers run
  later than they would for a request that did not name HumanConfidence,
  by the time the tests take to run and one more request.
- The browser tests always call back, after their answers, after a
  failure, or when their time runs out, so a page is never left waiting
  for them.
- The response that carries the answers gives HumanConfidenceSource
  `Active` where the browser ran the tests, and `Passive` where it could
  not, with HumanConfidence a sealed result either way.

The remote server holds back only the 51Did, as
[The Human Confidence Value](../../did-specification/package-surface.md#when-a-51did-carries-the-value)
describes. Every other Property is in every response. A request that does
not name HumanConfidence completes exactly as before. A request where the
remote server hands out no browser tests, such as one from a server that
does not pass the page's script on, gets a `Passive` Value with no delay,
sealed where it comes through the browser and in the clear where it comes
through a server that supplies the visitor's JA4, H2, and IP address.

A package's documentation MUST say that naming HumanConfidence delays the
client script's complete handlers in this way, and that a page can read
the first response's Properties sooner through its change handlers.

## What a page's policy must allow

The browser tests run in the visitor's browser. Where a page sets a
Content Security Policy, it must allow these for the browser tests to run:

| **Directive** | **Must allow**                                 |
|---------------|------------------------------------------------|
| `script-src`  | The remote server's host, and `'unsafe-eval'`  |
| `connect-src` | The remote server's host                       |
| `worker-src`  | `blob:`                                        |

A page whose policy blocks any of these runs no browser tests. It still
gets every Property, with HumanConfidenceSource `Passive` and HumanConfidence
a sealed result, and a 51Did
made for it carries Absent. A package's documentation MUST list these
where it documents HumanConfidence for a page.

## What a package never exposes

The sealed result is the Evidence `query.humanconfidence`, and the page
carries the sealed result and the transaction. Beyond that, a package MUST
keep to these rules.

| **Value**         | **A package MUST NOT**                                                                                                                                                               |
|-------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| The sealed result | Add it to any Element Data, or to the output of the [JSON Builder](../pipeline-elements/json-builder.md) or the [JavaScript Builder](../pipeline-elements/javascript-builder.md)       |
| The License Key   | Put it into anything a page receives, including the output of the JSON Builder and the JavaScript Builder                                                                            |

A package SHOULD NOT offer the consumer an accessor for the transaction.

A package MUST NOT write the sealed result, the License Key, or the
transaction, in whole or in part, to a log entry or an error message. For
these three values this rule applies in place of the one in
[License Key](../pipeline-elements/cloud-request-engine.md#license-key), and
it covers every message the Cloud Request Engine builds from a request or a
response. It applies to the packages that handle Human Confidence.

## Required tests

There MUST be a test for each of these:

- A sealed result that redeems gives the Value in the response as
  HumanConfidence, with HumanConfidenceSource `Passive` or `Active` as the
  response gives it
- Each case in
  [Where the sealed result is not redeemed](#where-the-sealed-result-is-not-redeemed)
  gives HumanConfidence `Medium` and HumanConfidenceSource no value with the
  message for that case, and the read adds no error of its own
- Where the response holds `humanconfidencesource` as null, its null reason
  reaches HumanConfidenceSource unchanged, apart from any of the three values
  above, which are left out, and no status Property is added
- The class library makes one request to `hc/redeem` for a sealed result,
  reports each Redemption outcome, reports a 503 as Unconfirmed, and treats
  a redirect as a failure
- Two reads of HumanConfidence for one request make one request to the
  remote server
- A request that carries a sealed result is neither stored in nor served
  from a cache
- A response that carries a sealed result, a `humanconfidence` other than
  `High`, `Medium`, or `Low` in any element or a JavaScript Property of the
  `browserderived` Element that is not empty, is neither stored in nor
  served from a cache
- Two Properties of the `browserderived` Element under names the test
  makes up, which the accessible Properties give the javascript type, both
  reach the Flow Data and are both run by the client script with their
  answers sent on the next request
- A response that holds a Property of `browserderived` under a name the
  test makes up, with a value, is neither stored in nor served from a
  cache in each case the [caching rule](caching.md) gives
  - Only the accessible Properties give it the javascript type, under its
    name in a different letter case from the response
  - Only the response's `javascriptProperties` lists it
  - Only `javascriptProperties` lists it, in a different letter case from
    the response
  - The accessible Properties list no type for it and the response has no
    `javascriptProperties`
- The call holds one transaction, being the one the package kept, sent as
  `transaction`, where the request's Evidence also holds a `transaction` or
  a `challenge`
- No log entry and no error message holds the sealed result, the License
  Key, or the transaction
- Where the request carries no sealed result, a read of HumanConfidence or
  HumanConfidenceSource with a credential that does not carry it gives no
  value and the message that says why, described in
  [What a consumer reads](#what-a-consumer-reads)
- With a sealed result on the request, a response whose `errors` list says
  the credential does not cover HumanConfidence gives HumanConfidence
  `Medium` and HumanConfidenceSource no value, with the message for
  HumanConfidence not covered

## Notes for implementers

- A change to this behavior is made in every language's package together,
  for the reasons given in
  [Package surface](../../did-specification/package-surface.md#why-the-surface-is-the-same-in-every-language).
- Code comments SHOULD link to the sections here rather than repeat the
  rules, as set out in the
  [repository notes for implementers](../../README.md#notes-for-implementers).
