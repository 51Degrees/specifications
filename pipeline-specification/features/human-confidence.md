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
and nothing more. A consumer never reads a Value from a sealed result and
never redeems one, because the package does both.

| **Property**            | **Values**                 |
|-------------------------|----------------------------|
| `HumanConfidence`       | `High`, `Medium`, or `Low` |
| `HumanConfidenceSource` | `Active` or `Passive`      |

HumanConfidence can also be `Unknown`, which the built-in script in
[Derived Property Element](../pipeline-elements/derived-property-element.md)
returns. A sealed result always redeems to `High`, `Medium`, or `Low`.

HumanConfidenceSource says how HumanConfidence was worked out for the
request. `Passive` means HumanConfidence was worked out from the request
alone. `Active` means the browser also ran the 51Degrees browser tests.

The route decides whether HumanConfidence is sealed, never its source.
Through the web browser, HumanConfidence is always a sealed result, whether
it is `Active` or `Passive`, because the browser can't be trusted. Through a
server, it is never sealed. A call comes through a server where the call
itself presents a License Key valid for Human Confidence. Every other call
gets a sealed result, being the 51Degrees client script, the browser's own
calls, and a server's call that presents a Resource Key alone. Only a call
through a server redeems a sealed result.
[When HumanConfidence arrives sealed](#when-humanconfidence-arrives-sealed)
sets out what follows. On a request that carries no sealed result, the two Properties are
the ones the Pipeline gives without this page, which where the Pipeline uses
the cloud are the ones in the `derived` member of the remote server's
response.

Where the request has no sealed result, HumanConfidence is High, Medium, Low
or Unknown and nothing else. If the remote server returns any other string,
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

A request carries a sealed result where its Evidence holds
`query.humanconfidence` with a value that is not empty or only white space.
A value that is empty or only white space is no sealed result, and the
package does not send it to the remote server. On every request that
carries a sealed result, the language package's server-side Pipeline MUST redeem the sealed
result itself, as
[Redeeming through the JSON call](#redeeming-through-the-json-call) sets
out, and MUST give the two Properties as this table says.

| **Case**                           | **HumanConfidenceSource**                                                 | **HumanConfidence**                   |
|------------------------------------|---------------------------------------------------------------------------|---------------------------------------|
| The sealed result was redeemed     | `Passive` or `Active`, as the sealed result carries it                   | The Value, `High`, `Medium`, or `Low` |
| The sealed result was not redeemed | Empty                                                                    | `Medium`                              |

The Value is `Medium` whenever a sealed result was not redeemed, because
Human Confidence can't be worked out from a sealed result that didn't
redeem. The remote server gives the same Value for a sealed result it does
not redeem. A package MUST NOT give `High` or `Low` for a sealed result it
has not redeemed.

After a redemption HumanConfidenceSource is `Passive` or `Active`, as the
sealed result carries it, and a package never chooses either word itself.
Where the sealed result was not redeemed, HumanConfidence is `Medium` and
HumanConfidenceSource is empty, which shows that something went wrong. Empty
means HumanConfidenceSource has no value. Where the language's form for no
value carries a message, the message is `The sealed result was not
redeemed.` in every case, and a package MUST NOT pass on a reason or a
status from the response. HumanConfidenceSource is empty only where
HumanConfidence is `Medium`. Nothing else is returned.

A package MUST redeem a sealed result once for a request. Every read of
HumanConfidence for that request gives the same Value and makes no further
request to the remote server.

On a request that carries no sealed result, nothing on this page changes
what the Pipeline does.

Redemption belongs to the package. An example MUST NOT redeem a sealed
result itself, and only shows the two Properties being read.

## The transaction

Each sealed result is bound to the page that asked for it by a
**transaction**, a value used for one page only. The name is the one a
[sealed 51Did creator context result](../../did-specification/package-surface.md#a-sealed-creator-context-result)
uses. For Human Confidence the package issues the transaction, so a
transaction is REQUIRED for every sealed result the package redeems. For
51Did the caller issues it, and it is OPTIONAL.

In this specification a challenge is only a type of browser test, and never
this value. The transaction was once called a challenge, and 51Did keeps
`challenge` as an obsolete name for it.

1. The package MUST give each page it serves a new transaction, and MUST
   keep the transaction on the server, under a page id it puts in the page.
2. The consumer's page code sends the transaction to the remote server
   when it asks for Human Confidence, and the remote server binds the
   sealed result to that transaction. The page code also sends the page id
   back with the sealed result.
3. The package MUST send the transaction it kept when it redeems the sealed
   result, so the sealed result redeems only for the page it was made for.
   It looks the transaction up by the `query.humanconfidencepage` the page
   sends back, then deletes it, so each page id works once.

A package MUST NOT use one transaction for two pages, and MUST NOT take the
transaction it redeems with from the request. The package issues and checks
the transaction itself, so a consumer has no need of it.

## Redeeming through the JSON call

The JSON call is the request that the
[Cloud Request Engine](../pipeline-elements/cloud-request-engine.md) makes to
the `json` endpoint for each Flow Data, as its
[processing](../pipeline-elements/cloud-request-engine.md#processing)
describes. The package redeems through that call. It MUST NOT make another
request to redeem, and it uses no other endpoint. The call holds this
Evidence.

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
sealed result redeemed and empty where it did not. That member answers for
the sealed result alone, as
[How the remote server redeems a sealed result](#how-the-remote-server-redeems-a-sealed-result)
sets out.

### Where the sealed result is not redeemed

On a request that carries a sealed result, a package MUST give
HumanConfidence `Medium` and HumanConfidenceSource empty, where any of these
is true:

- The Pipeline has no Cloud Request Engine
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
`Medium` and HumanConfidenceSource empty, in its place.

## How the remote server redeems a sealed result

The remote server redeems sealed Human Confidence results and sealed 51Did
creator context results under the same rules.

- A sealed result redeems once on each instance of the remote server. Each
  instance keeps its own record of what it has redeemed, so a caller that
  needs single use across every instance applies its own once-only rule as
  well.
- A sealed result redeems within 10 seconds of being made.
- A sealed result redeems only for the account it was made for.
- A sealed result made with a transaction redeems only with that
  transaction, and one made with none only with none.
- A response that carries an unsealed result is never cached.

### The redeem endpoints

The remote server has two redeem endpoints. `id/redeem` redeems a sealed
51Did creator context result, as
[Package surface](../../did-specification/package-surface.md#a-sealed-creator-context-result)
sets out for a package. `hc/redeem` redeems a sealed Human Confidence result
for a server that does not use a package. A package redeems through the
JSON call instead, and makes no request to `hc/redeem`.

Both endpoints take the sealed result as `sealedResult` and the License Key
of the account it was made for, plus `transaction` if the sealed result was
made with one. `id/redeem` also takes the 51Did as `51did`, and still accepts
the old names `result` and `challenge` (see
[Package surface](../../did-specification/package-surface.md#names-that-are-obsolete)).
`hc/redeem` accepts neither, and ignores `value` too, so a call that sends
only `value` has no sealed result and is not redeemed.

`hc/redeem` answers with a JSON object that holds `humanConfidence` and
`humanConfidenceSource` and nothing else, the same two Properties the JSON
call gives. Where the sealed result redeemed, `humanConfidence` is `High`,
`Medium`, or `Low`, and `humanConfidenceSource` is `Passive` or `Active`, as
the sealed result carries it. Where it did not, `humanConfidence` is
`Medium` and `humanConfidenceSource` is empty.

`id/redeem` answers with a JSON object that holds these members.

| **Member**                           | **`id/redeem`**                                                     |
|--------------------------------------|---------------------------------------------------------------------|
| The unsealed result                  | `signature`, `context`, `factors` where sent, and `humanConfidence` |
| `status`                             | What happened                                                       |
| `verifiedAt`, `secondsSinceVerified` | Where `status` is `success` or `expired`                            |

`status` holds one of these words.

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

At `id/redeem`, the unsealed result is present only where `status` is
`success`. On any other status, `context` holds the same word as `status`,
as it did before `status` was added. On `success`, `humanConfidence` is the
Value the 51Did carries, or `humanConfidenceNullReason` in its place, as
[The Human Confidence Value](../../did-specification/package-surface.md#the-human-confidence-value)
sets out.

### The JSON call

On a call that holds `humanconfidence`, the `humanconfidence` in the
`derived` member of the response answers for that sealed result alone. It is
the Value where the sealed result redeemed, and `Medium` where it did not.
The `humanconfidencesource` beside it is `Passive` or `Active`, as the sealed
result carries it, where it redeemed, and empty where it did not. The remote
server never answers such a call with a Value worked out from the call's other
Evidence.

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

A request that names HumanConfidence is also given the browser tests, as
the JavaScript Property `browserderived.BrowserTestsJavaScript`. The
[JavaScript Builder](../pipeline-elements/javascript-builder.md)'s client
script runs it like any other JavaScript Property, and sends the answers
with its next request. So on a page:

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
through a server.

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

A package SHOULD NOT offer the consumer an accessor for the transaction. Some
languages can't keep a value from the consumer in every case, so this is not
a MUST.

A package MUST NOT write the sealed result, the License Key, or the
transaction, in whole or in part, to a log entry or an error message. For
these three values this rule applies in place of the one in
[License Key](../pipeline-elements/cloud-request-engine.md#license-key), and
it covers every message the Cloud Request Engine builds from a request or a
response.

## Required tests

There MUST be a test for each of these:

- A sealed result that redeems gives the Value in the response as
  HumanConfidence, with HumanConfidenceSource `Passive` or `Active` as the
  response gives it
- Each case in
  [Where the sealed result is not redeemed](#where-the-sealed-result-is-not-redeemed)
  gives HumanConfidence `Medium` and HumanConfidenceSource empty, and the
  read adds no error of its own
- Two reads of HumanConfidence for one request make one request to the
  remote server
- A request that carries a sealed result is neither stored in nor served
  from a cache
- The call holds one transaction, being the one the package kept, sent as
  `transaction`, where the request's Evidence also holds a `transaction` or
  a `challenge`
- No log entry and no error message holds the sealed result, the License
  Key, or the transaction
- A read of HumanConfidence or HumanConfidenceSource with a credential that
  does not carry it gives no value and the message that says why

## Notes for implementers

- A change to this behavior is made in every language's package together,
  for the reasons given in
  [Package surface](../../did-specification/package-surface.md#why-the-surface-is-the-same-in-every-language).
- Code comments SHOULD link to the sections here rather than repeat the
  rules, as set out in the
  [repository notes for implementers](../../README.md#notes-for-implementers).
