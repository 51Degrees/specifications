# Agent Signature Element

The Agent Signature Element reads the three HTTP request headers that an
automated agent sends when it signs its request under the IETF Web Bot Auth
protocol, checks the signature against a public key that the agent
publishes, and reports what the signature proves. A request that carries a
Web Bot Auth signature says it was sent by an automated agent, whether or
not the signature checks out, so the Element also sets `IsCrawler` in the
Element Data of
[Device Detection](../../device-detection-specification/README.md), as
[setting IsCrawler](#setting-iscrawler) describes.

An **agent** here means a program that fetches pages on someone's behalf,
such as a search crawler or an assistant acting for a user, rather than a
person using a browser. Almost no traffic is signed today, so a request with
no signature at all is the ordinary case and MUST NOT be reported as a
failure.

Four terms are used throughout this specification:

- A **key directory** is a small JSON document that an agent publishes at a
  well known address, holding the public keys that the agent signs with.
- A **thumbprint** is a short hash of a public key, worked out from
  the key itself, so two parties can name the same key without sending the
  whole key.
- The **signature base** is the exact block of text that the agent signed,
  rebuilt line by line by the verifier from the parts of the request that
  the agent said it covered.
- An **agent card** is a JSON document in which an agent says who it is,
  what it is for and where its keys are. The registry draft calls it a
  Signature Agent Card.

The standards this Element implements are:

- [draft-ietf-webbotauth-httpsig-protocol-00](https://datatracker.ietf.org/doc/draft-ietf-webbotauth-httpsig-protocol/),
  the protocol itself.
- [draft-meunier-webbotauth-httpsig-directory-00](https://datatracker.ietf.org/doc/html/draft-meunier-webbotauth-httpsig-directory),
  the key directory.
- [draft-meunier-webbotauth-registry-03](https://datatracker.ietf.org/doc/html/draft-meunier-webbotauth-registry-03),
  the agent card and the registry of cards.
- [RFC 9421](https://datatracker.ietf.org/doc/html/rfc9421), HTTP Message
  Signatures, which defines the signature base and how a signature is
  checked.
- [RFC 8941](https://datatracker.ietf.org/doc/html/rfc8941), Structured
  Field Values, which defines the syntax of all three headers.
- [RFC 7638](https://datatracker.ietf.org/doc/html/rfc7638) and
  [RFC 8037 Appendix A.3](https://datatracker.ietf.org/doc/html/rfc8037#appendix-A.3),
  which define the thumbprint that the `keyid` signature parameter carries.

A signed request carries three headers. The example below is taken from the
protocol draft and is wrapped here for width only, as a real header is on
one line:

```
Signature-Agent: sig="https://signer.example.com"
Signature-Input: sig=("@authority" "signature-agent";key="sig");
    created=1700000000;expires=1700011111;keyid="ba3e64==";
    tag="web-bot-auth"
Signature: sig=:abc==:
```

All three headers are RFC 8941 dictionaries. The dictionary key, `sig`
above, is the signature label and MUST match across the headers for the
three parts to belong to one signature.

## Accepted Evidence

The Element accepts these eight Evidence keys:

- `header.signature`
- `header.signature-input`
- `header.signature-agent`
- `header.host`
- `header.protocol`
- `server.request-method`
- `server.request-path`
- `server.request-query`

Where forwarded Evidence is trusted, as
[trusting forwarded Evidence](#trusting-forwarded-evidence) describes, the
Element also accepts the same eight names under the `query.` prefix:

- `query.signature`
- `query.signature-input`
- `query.signature-agent`
- `query.host`
- `query.protocol`
- `query.request-method`
- `query.request-path`
- `query.request-query`

If forwarded Evidence is not trusted, which is the default, then only
`query.signature` and `query.signature-input` are accepted from this second
list. The other six MUST NOT be. The Element just uses the two to see whether [a
signature was passed on](#a-signature-that-was-passed-on).

There are also four keys that are used to [determine the
scheme](#rebuilding-the-signature-base) of the request. These are accepted
whether or not forwarded Evidence is trusted, but not if a [fixed
scheme](#configuration-options) is set:

- [`server.request-scheme`](../features/web-integration.md#populating-evidence)
- `header.forwarded`
- `header.x-origin-proto`
- `header.x-forwarded-proto`

Nothing else is accepted. Note that an implementation MUST NOT put the last four
in the [published
list](../features/advertize-accepted-evidence.md#published-list), as that is
where callers learn what to forward. They are still used for caching if there is
no fixed scheme. The details are below, where the Vary column is what this
Element adds to the [Vary
header](../features/advertize-accepted-evidence.md#vary-header):

| Key                                                                      | Cache keys and ETag           | Vary header                          | Published |
|--------------------------------------------------------------------------|-------------------------------|--------------------------------------|-----------|
| `server.request-scheme`                                                  | Where no fixed scheme is set  | Never, because it is not a header    | No        |
| `header.forwarded`, `header.x-origin-proto`, `header.x-forwarded-proto`  | Where no fixed scheme is set  | Where forwarded Evidence is trusted as well | No        |

The `query.` keys that are accepted will be part of the cache keys and the ETag,
but are never named in Vary.

Vary doesn't cover a change in `server.request-scheme`, or in one of the three
headers if forwarded Evidence is not trusted and there is no
`server.request-scheme`. A browser can then use the answer it has for as long as
[Cache-Control](../features/web-integration.md#cache-header-detail) allows, and
the ETag only counts once it asks again.

An implementation MUST NOT put the `query.` form of any of the eight names in
the published list either, regardless of whether forwarded Evidence is trusted.
Some Flow Elements also leave these keys out of what they pass on. See [Passing
Evidence on](../features/advertize-accepted-evidence.md#passing-evidence-on) for
details.

The tests for this are described in [caching cases](#caching-cases).

Evidence keys MUST be matched without regard to case.

As [Advertise accepted
Evidence](../features/advertize-accepted-evidence.md#flow-elements) requires, a
key is only accepted if it can change the results of the Element. There is one
exception, which is that `header.protocol` is still accepted when a fixed scheme
is set.

`header.host` and `header.protocol` are needed for what RFC 9421 calls the
`@authority` and `@scheme` derived components. (The protocol draft says that a
signer has to cover either `@authority` or `@target-uri`.) Apart from the four
scheme keys, there is no other Evidence that these can be built from. The
request line, for `@method`, `@path`, `@query` and `@target-uri`, comes from
`server.request-method`, `server.request-path` and `server.request-query`. The
remaining three are the signature headers.

In theory, a signature can cover any request header. This Element only reads the
ones in the eight keys above though, so if anything else is covered then the
result is Unverified with reason `ComponentUnavailable`. This is the case even
if the header is available elsewhere, e.g. the caller has supplied
`header.content-type` or it is in the web request that the web integration
supplies as `server.http-request` ([Populating
Evidence](../features/web-integration.md#populating-evidence)).

### Trusting forwarded Evidence

The operator of a Pipeline may want to send its Evidence on to another service
of their own. If they use the [Cloud Request
Engine](cloud-request-engine.md#processing) for this then the prefix is removed
from every key on the way. For example, `header.signature` becomes
`query.signature` and `server.request-method` becomes `query.request-method` by
the time it gets to the service.

The trust forwarded Evidence option allows the Element to check signatures that
have arrived in this way. It is off unless set, and [the
status](#a-signature-that-was-passed-on) will then show that a signature was
passed on but not checked.

Note that this only works for one hop. The service will [not send
on](../features/advertize-accepted-evidence.md#passing-evidence-on) any keys
that it received under `query.`, so if it calls another service then that one
has no signature to check. It will report Absent, even if the first service has
the option off and didn't check the signature either.

The option is off in the 51Degrees Cloud service. Cloud customers that want to
check signatures will need to add the Element to the Pipeline that receives the
request, after Device Detection. The headers there are still as the agent sent
them.

With the option on, a request whose Evidence holds `query.signature` or
`query.signature-input` is read wholly from the `query.` keys. Each of the eight
keys this page names under `header.` or `server.` is read under `query.` with
the same name, so `header.host` becomes `query.host` and `server.request-method`
becomes `query.request-method`. A signature that covers a header which is not
one of the eight names reports Unverified with reason `ComponentUnavailable`, as
it does with the option off. A request whose Evidence holds neither key is read
from the `header.` and `server.` keys as the rest of this page describes. The
two prefixes MUST NOT be mixed in one signature, because the `query.` keys
describe the request that reached the Pipeline which forwarded them and the
`header.` keys describe the request the service received, so a signature base
built from both would be one that no agent signed.

If `query.signature` or `query.signature-input` only has spaces and tabs in it
then it counts as empty, and an empty one is treated as if it is not there.

The option MUST be off by default. A web integration turns query string
parameters into Evidence under the `query.` prefix, so with the option on, a
visitor could put a signature, a host and a path in the address of an ordinary
page and have the Element check those in place of the request that actually
arrived. A signature captured from a genuine agent on any site could then be
replayed and reported as Verified, which is what covering `@authority` and the
path exists to prevent. Forwarded Evidence and a typed query string cannot be
told apart once they arrive, so the option is only for a service that knows it
receives forwarded Evidence, and never for one that a browser can reach.

The option MUST NOT be on in a service that can be called by anyone other than
the operator's own servers.

When the option is on, [the scheme reported by a
gateway](#rebuilding-the-signature-base) will be used as well. This covers all
three of the headers that a gateway can use. The gateway is only trusted for a
header if it sets that header itself on every request, or removes the one from
the sender. Take `Forwarded` for example. If the gateway passes it on without
writing to it then the last element is the sender's own.

A public site (i.e. one that a browser can reach) MUST NOT turn the option on,
even if it is behind a gateway. Use the [fixed scheme](#configuration-options)
there instead. If the gateway takes HTTPS and calls the site over HTTP then set
it to `https`.

If this isn't done, the scheme will be the one that the gateway connected with
(`http`, from `server.request-scheme`). A signature that was made for `https`
will then come out as Invalid if it covers `@scheme`, `@target-uri`, or an
`@authority` with port 80 or 443.

Things are more complicated if the gateway accepts both HTTP and HTTPS but
always calls the site over HTTP, as there is no single fixed scheme that will be
correct. There are a few ways to handle this:

- Have the gateway redirect all HTTP requests to HTTPS and only forward the ones
  that it received over HTTPS. The fixed scheme is then `https`.
- Have the gateway call the site with the same scheme that it was called with,
  and leave the fixed scheme unset.
- Use a separate private port or address for each of HTTP and HTTPS (that only
  the gateway can call). Each will need its own Pipeline and fixed scheme.

Every implementation SHOULD test passing the Evidence on. For this, set up a
front Pipeline with an Agent Signature Element and a Cloud Request Engine, which
calls a service that has the option on. Run everything twice, with the option
off in the front Pipeline and then with it on (which a public site MUST NOT do).

| The request that the front Pipeline received                                          | What it sends to the service                      |
| ------------------------------------------------------------------------------------- | ------------------------------------------------- |
| `?host=other.example` in the address                                                   | `host` from the Host header only                  |
| `?signature=` with a value in the address                                              | No `signature`                                    |
| `?signature-input=` with a value in the address                                        | No `signature-input`                              |
| All three in the address, and signature headers of its own                             | `host`, `signature`, and `signature-input` from the headers |
| The same three as form fields of a POST body, and no signature headers                 | `host` from the Host header, and neither of the others |
| `?host=other.example`, where the list from `evidencekeys` has `query.host`             | `host` from the Host header only                  |
| `?host=other.example`, where a Flow Element of the operator's own accepts and publishes `query.host` | `host` from the Host header only. That Flow Element still gets `query.host` |
| `?HOST=other.example` in the address                                                   | `host` from the Host header only                  |
| `?protocol=` with a value in the address                                               | `protocol` from `header.protocol` only            |
| `?request-method=GET` in the address of a POST request                                 | `request-method` with `POST`, from `server.request-method` |
| `?signature-agent=` with a value in the address                                        | No `signature-agent`                              |
| No parameter, and the application added `query.host` to the Evidence                   | `host` from the Host header only                  |
| A POST request with a header `Request-Method: GET`, where a Flow Element accepts `header.request-method` | `request-method` with `POST`, from `server.request-method` |

In all of these cases, usage sharing does not share the `query.` keys (either
from the Evidence or from `server.http-request`) and the JavaScript Builder does
not write them to its script.

### A signature that was passed on

It's possible for a service with the option off to be sent a forwarded
signature. When this happens, the status is Unverified with reason
`ForwardedNotTrusted`. The following all need to be true:

- `header.signature` and `header.signature-input` are both missing or empty.
- `query.signature` and `query.signature-input` are both present and neither is
  empty.
- The text `web-bot-auth` (in lowercase) appears in `query.signature-input`.

In any other case, the two `query.` keys have no effect.

The Element MUST only search for the text in the raw Evidence value. It MUST NOT
parse either of the values or fetch anything.

Only the two mandatory Properties have a value with this status. The Element
MUST NOT set `IsCrawler` in the `device` Element Data either.

The status is intended for the operator of the Pipeline that forwarded the
signature, as that is the place to check it. Operators SHOULD NOT base any
decisions on it.

With the option off, the tests for every implementation SHOULD include the
following. (In the table, "there" means that the value is not empty.) For the
rows that give `ForwardedNotTrusted`, nothing is fetched and `IsCrawler` is
unchanged.

| Signature headers                | `query.signature` | `query.signature-input`           | Expected                              |
| -------------------------------- | ----------------- | --------------------------------- | ------------------------------------- |
| none                             | there             | none                              | Absent, `NoSignature`                 |
| none                             | none              | there, with the text              | Absent, `NoSignature`                 |
| none                             | there             | there, without the text           | Absent, `NoSignature`                 |
| none                             | empty             | there, with the text              | Absent, `NoSignature`                 |
| none                             | there             | only spaces                       | Absent, `NoSignature`                 |
| none                             | there             | there, with `tag="web-bot-auth"`  | Unverified, `ForwardedNotTrusted`     |
| both, empty                      | there             | there, with the text              | Unverified, `ForwardedNotTrusted`     |
| none                             | there             | cannot be parsed, with the text   | Unverified, `ForwardedNotTrusted`     |
| none                             | there             | there, with `tag="Web-Bot-Auth"`  | Absent, `NoSignature`                 |
| none                             | there             | sent twice and joined into one value, with the text in the second | Unverified, `ForwardedNotTrusted` |
| none                             | there, as a field of a POST form | the same, with the text | Unverified, `ForwardedNotTrusted`  |
| none                             | there, as `QUERY.Signature` | there, as `QUERY.Signature-Input`, with the text | Unverified, `ForwardedNotTrusted` |
| both, with a signature           | there             | there, with the text              | The answer for the signature headers  |
| only one of the two              | there             | there, with the text              | Invalid, `Malformed`                  |

## Start-up activity

The accepted Evidence, the [published
list](../features/advertize-accepted-evidence.md#published-list) and the list of
Property metadata SHOULD all be built once on start-up, not for each request.

The key directory cache and whatever the implementation uses to make HTTPS
requests are created on start-up and released when the Element is disposed
of. A client the Element makes for itself MUST NOT follow redirects,
because the address fetched is chosen by whoever sent the request, and a
redirect would move the fetch somewhere the checks made before the request
never saw. Where a client for HTTPS requests is supplied by the caller,
the Element MUST NOT dispose of it, because the caller owns it, and the
caller decides for themselves whether it follows redirects.

Registries of agent cards, where any are configured, MAY be read lazily on
first use rather than on start-up, because a card never changes whether a
signature is valid.

## Element Data

The Element Data key is `agent-signature`. Every Property is a value that
can say it has no value together with the reason why, so an absent detail
never looks like an answer. Only `AgentSignature` and
`AgentSignatureReason` always have a value.

| **Name**                    | **Type**  | **Description**                                                                                                                                                       |
|-----------------------------|-----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| AgentSignature              | string    | The outcome, one of `Absent`, `Invalid`, `Unverified`, `Timeout` and `Verified`. Always has a value.                                                                  |
| AgentSignatureReason        | string    | Why the outcome is what it is, one of the 19 reason codes in the table below. Always has a value.                                                                     |
| AgentSignatureAgent         | string    | The `Signature-Agent` member value exactly as the agent sent it, for example `https://chatgpt.com`. Has a value once the header has been read.                        |
| AgentSignatureKeyId         | string    | The `keyid` signature parameter, being the thumbprint of the key the agent signed with. Has a value once the signature has been paired with its parameters.           |
| AgentSignatureAlgorithm     | string    | The RFC 9421 registry name of the algorithm settled on, or the name the agent asked for when the Element does not verify that algorithm.                              |
| AgentSignatureCreated       | date time | The point in time the `created` parameter names.                                                                                                                      |
| AgentSignatureExpires       | date time | The point in time the `expires` parameter names.                                                                                                                      |
| AgentSignatureNonce         | string    | The `nonce` parameter, when the agent sent one. Checking that a nonce is never reused is the caller's job, see [error handling](#error-handling).                     |
| AgentSignaturePurpose       | string    | What the agent says it uses fetched pages for, taken from the key directory's `purpose` field, or from the agent card when the directory does not say.                |
| AgentSignatureName          | string    | The `client_name` field of the agent card.                                                                                                                            |
| AgentSignatureProductToken  | string    | The `rfc9309-product-token` field of the agent card, being the name the agent answers to in a robots.txt file, so that a caller can join it to `CrawlerProductTokens`. |
| AgentSignatureCardUrl       | string    | The `client_id` field of the agent card, which is the address the card was fetched from.                                                                               |

Property names MUST be matched without regard to case.

The Element also writes one Property of another Flow Element's Element
Data, `IsCrawler` in the `device` Element Data of Device Detection, as
[setting IsCrawler](#setting-iscrawler) describes.

Implementations MUST NOT add any messages to the ones below. When a signature
lists a component twice, the message for headers that could not be read is used.

NGINX, Varnish and HAProxy are a special case as these integrations are built on
C only. They give their usual text for a Property with no value, and the message
below is written to the log.

Where a Property has no value it MUST carry a message saying why. The messages
are:

| **Situation**                                                          | **Message**                                                        |
|------------------------------------------------------------------------|--------------------------------------------------------------------|
| No signature headers in the request                                     | No signature headers were present in the request                    |
| The signature or its headers could not be read                          | The signature headers could not be read                             |
| No signature in the request carried the Web Bot Auth tag                | No signature in the request was made for automated agent traffic    |
| The signature named no agent                                            | The signature named no agent, so there was nowhere to fetch a key from |
| The signature covered nothing tying it to the request                   | The signature covered nothing that ties it to this request, so it was not checked. |
| The agent carried its key set inline and inline key sets are off        | The agent sent its key with the request rather than publishing it, which this element does not accept. |
| A signature was passed on and forwarded Evidence is not trusted         | The signature was not in the request headers, so this element did not check it. |
| Any other outcome, where the signature simply did not carry the detail  | The signature did not carry this information                        |
| Purpose, where the key directory was never read                         | The signature was not verified so the directory was not read        |
| Purpose, where the key directory was read and says nothing              | The agent does not say what its keys are for                        |
| Any agent card Property, where no card was found                        | No agent card available                                             |

## Setting IsCrawler

A request that carries a Web Bot Auth signature identifies itself as operating
without human interaction, whatever its `User-Agent` header says and whether or
not the signature checks out. So the Element sets `IsCrawler`
itself, where Device Detection's Properties include it, and every Flow Element
after it, Human Confidence among them, reads the value the Element set.

### When a request carries a Web Bot Auth signature

A request carries a Web Bot Auth signature when the Evidence the Element
reads holds both a `Signature` header and a `Signature-Input` header, and
at least one signature in them is tagged `web-bot-auth`. A signature is
tagged `web-bot-auth` only when a member of `Signature-Input` has a value
that is an Inner List with the parameter `tag="web-bot-auth"` among its
parameters, and a member of `Signature` with the same label has a value
that is a Byte Sequence. Section 4.1 of
[RFC 9421](https://www.rfc-editor.org/rfc/rfc9421#section-4.1) says the
value of each `Signature-Input` member "is the covered components ordered
set serialized as an Inner List, including all signature metadata
parameters identified by the label", and section 5.2 of
[draft-ietf-webbotauth-httpsig-protocol-01](https://datatracker.ietf.org/doc/html/draft-ietf-webbotauth-httpsig-protocol-01#section-5.2)
makes the tag one of those parameters, saying of a Web Bot Auth signature
that its "tag MUST be web-bot-auth". A member whose value is not an Inner
List, such as `sig1=?1;tag="web-bot-auth"`, is not a signature input, so
it carries no signature tagged `web-bot-auth`, whatever parameters it
has. Section 2.3 of
[RFC 9421](https://www.rfc-editor.org/rfc/rfc9421#section-2.3) defines
the `tag` parameter as a String, so a member whose tag is written as the
Token `tag=web-bot-auth` is not tagged `web-bot-auth`. In the same way,
section 4.2 of
[RFC 9421](https://www.rfc-editor.org/rfc/rfc9421#section-4.2) says the
value of each `Signature` member "is a Byte Sequence containing the
signature value for the message signature identified by the label", so a
`Signature` member whose value is not a Byte Sequence, such as `sig1=?1`
or `sig1=abc`, is not a signature for that label, and a tagged signature
input with only such a member does not count.

The Evidence is read as the [process](#process) reads it. If forwarded Evidence
is trusted and the request holds a `query.signature` or `query.signature-input`
that is not empty, the `query.` keys are read.

Whether the signature checks out does not matter. The Element sets
`IsCrawler` for a request that carries a Web Bot Auth signature whatever
the outcome, so it does so for every Invalid, Unverified, Timeout, and
Verified outcome that the process reaches with such a signature. Nor does
the `Signature-Agent` header matter, so the Element sets `IsCrawler` for a
request whose `Signature-Agent` header is missing or cannot be read, where
its two other headers carry a signature tagged `web-bot-auth`.

These requests do not carry a Web Bot Auth signature, and the Element does
not set `IsCrawler` for them:

- A request with no `Signature` and no `Signature-Input` header, which
  reports Absent.
- A request with one of the two headers and not the other.
- A request that reports Unverified with reason `ForwardedNotTrusted`.
- A request whose `Signature` or `Signature-Input` header cannot be read,
  since no signature can be found in it.
- A request whose signatures all carry another tag or none, being HTTP
  Message Signatures made for some purpose other than Web Bot Auth, which
  reports Invalid with reason `TagMismatch`.
- A request where the only `Signature-Input` member carrying
  `tag="web-bot-auth"` has a value that is not an Inner List.
- A request where every `Signature` member whose label matches a tagged
  `Signature-Input` member has a value that is not a Byte Sequence.
- A request with a `Signature-Agent` header alone.

### What the Element writes

If the request carries a Web Bot Auth signature then the Element sets
`IsCrawler` to true, with a value, in the `device` Element Data, whatever Device
Detection set it to. It MUST only do this if Device Detection has loaded
[Property metadata](../features/properties.md#property-metadata) that lists
`IsCrawler` as available. This rules out Property names, a Resource Key and data
files without `IsCrawler`. Metadata that is not loaded doesn't count. The check
is made for each request when the Element runs. It MUST NOT cause the metadata
to be fetched, because the visitor's request would wait for it.

If there's no such metadata then the Element writes nothing. `IsCrawler` is then
what Device Detection wrote or, if it wrote no `IsCrawler`, has the reason from
[properties](../features/properties.md#deciding-the-reason). The Element also
doesn't set it when running [in a parallel
group](#where-the-element-goes-in-the-pipeline). No other Property of that
Element Data is changed, and if there is no Web Bot Auth signature then the
Element does not write to it at all.

If that metadata is loaded, the Element also sets `IsCrawler` in a `device`
Element Data that holds no values. There is one after a cloud request that
failed, and after a response with no portion for Device Detection. A read of
`IsCrawler` after that gives the value the Element set, and not one from a
[results instance](../features/thread-safety.md#results-instances).

Where the Flow Data holds no `device` Element Data, because the Pipeline
has no Device Detection Engine, the Element writes nothing there and adds no
error or warning. Its own Properties are not affected.

Device Detection has finished writing its Element Data when the Element
runs, because no Engine processes in a background task:
[lazy loading](../advanced-features/lazy-loading.md) has no effect. Where the
Engines of an implementation can still process in a background task, the Element
MUST wait for Device Detection to finish before it sets `IsCrawler`, for no
longer than Device Detection's lazy loading timeout. It MUST write nothing where
that wait times out or is canceled, or where Device Detection fails. A value
written then could be replaced by Device Detection's, or written at the same
time as it.

### Where the Element goes in the Pipeline

The Element MUST be added to the Pipeline after the Device Detection Engine,
because Device Detection writes `IsCrawler` when it processes, and a value
it writes after the Element would replace the Element's.

The Element and Device Detection share the `device` Element Data, as
[thread safety](../features/thread-safety.md#element-data) describes, so:

- The Element MUST NOT be a member of a
  [parallel](../advanced-features/parallel-processing.md) group, because a
  member writes only its own Element Data. Where Device Detection is a
  member of a group, the Element runs after that group.
- A Device Detection Engine MUST NOT use a cache that gives one instance to
  more than one request, as
  [caching](../features/caching.md#data-lifetime-and-concurrency-issues)
  requires of an Engine whose Element Data another Flow Element also writes.
  Neither Device Detection Engine uses one today. The
  [on-premise](../../device-detection-specification/pipeline-elements/device-detection-on-premise.md)
  Engine supports no results cache, and a cache added to a
  [Cloud Aspect Engine](cloud-aspect-engine.md#configuration-options) is
  ignored, or refused where it is added after the Pipeline is built.

The Element MUST NOT write the `device` Element Data while it runs as a member of
a parallel group, whatever the request carries. It still gives its own Properties.
What counts is whether another Flow Element can run beside the Element, at any
depth of groups. So an Element alone in its group is not in a parallel group here,
unless that group is inside one that has other members.

An implementation that knows, when the Pipeline is built, in what order its Flow
Elements will run SHOULD write a warning, as this table says. Device Detection is
recognized by its Element Data key, `device`:

| **Layout**                                                           | **Warning** |
|----------------------------------------------------------------------|-------------|
| The Element after Device Detection, and not in a parallel group      | None        |
| The Element before Device Detection, in a parallel group or not      | One         |
| The Element and Device Detection in the same parallel group          | One         |
| The Element in any other parallel group, after Device Detection      | One         |
| No Device Detection in the Pipeline                                  | None        |

Each warning names its layout, says that the Element does not set `IsCrawler`
there, and is written once for each Pipeline. With no Device Detection there is
no `IsCrawler` to set, so nothing is written wherever the Element is. In every
layout the Pipeline MUST still be built, and the Element still gives its own
Properties.

An implementation that never runs Flow Elements in parallel knows that the Element
is not in a parallel group, so the Element sets `IsCrawler`. Where an
implementation runs them in parallel and cannot tell whether the Element is in a
group, the Element MUST NOT write the `device` Element Data. No warning names a
layout then. If the Pipeline has Device Detection, the Element SHOULD write one
warning that `IsCrawler` is not set.

The Element belongs before every Flow Element with a value that depends on
`IsCrawler`. One is a [Derived Property Element](derived-property-element.md)
that runs the Human Confidence script, which would otherwise read `IsCrawler`
before the Element sets it. No warning is given for that, because
[where a Derived Property Element sits is not
judged](derived-property-element.md#the-pipeline-check).

## Process

Nearly every request carries no signature at all, so the Element MUST test
for the two signature headers before it parses or allocates anything, and
MUST answer that case from values that do not change between requests.

The steps below run in order and stop at the first failure. Each failure
names the status and the reason code that the two mandatory Properties
report. Whatever the steps decide, the Element then sets `IsCrawler` where
the request carries a Web Bot Auth signature, as
[setting IsCrawler](#setting-iscrawler) describes. The Element MUST NOT
throw for any header content, whatever a sender puts in the three headers,
and MUST NOT stop the Pipeline.

If any of the three signature headers is empty after trimming the whole value
then treat it as if it wasn't sent (see section 3.2 of [RFC
9651](https://www.rfc-editor.org/rfc/rfc9651#section-3.2)).

1. Neither `header.signature` nor `header.signature-input` is present,
   nor, where forwarded Evidence is trusted, `query.signature` or
   `query.signature-input`. Status **Absent**, reason `NoSignature`. Every
   other Property has no value.

   If forwarded Evidence is not trusted and there is [a signature that was
   passed on](#a-signature-that-was-passed-on) then the status will be
   **Unverified** with reason `ForwardedNotTrusted` rather than Absent. As with
   Absent, this MUST come from values that are constant between requests.

   The Element SHOULD look at `query.signature-input` first.
2. One of the two headers is present without the other, or either fails to
   parse, or the same label does not appear in both, or the
   `Signature-Agent` header fails to parse. Status **Invalid**, reason
   `Malformed`. The same holds where a member of `Signature-Input` is not an
   Inner List, or a member of `Signature` is not a Byte Sequence. One such
   member is enough, so no other signature in the request is checked. The
   Element still sets `IsCrawler` where another member is a signature tagged
   `web-bot-auth`.
3. No signature carries the parameter `tag="web-bot-auth"`. Status
   **Invalid**, reason `TagMismatch`. Where more than one signature
   carries that tag, each is checked independently through the steps
   below, which is what the protocol draft asks for and what the
   draft's reverse proxy case needs, since a proxy adds a second
   signature beside the agent's own. The first that verifies answers
   the request, and where none does the first tagged signature's
   outcome is reported. The number checked MUST be bounded (the .NET
   implementation checks three), because each one can cost a
   directory wait and the header is written by the sender. Signatures
   carrying other tags are discarded without counting.
4. The signature's covered components name one component identifier more
   than once. Status **Invalid**, reason `Malformed`. Section 2 of
   [RFC 9421](https://www.rfc-editor.org/rfc/rfc9421#section-2) says
   that "Within a single list of covered components, each component
   identifier MUST occur only once". It also says that "the order of
   parameters is not significant when comparing two component identifiers".
   So two identifiers are the same where they have the same name and the
   same parameters with the same values, whatever order the parameters are
   in. The name and each parameter are compared in their strict
   serialization, which also finds one identifier spelled two legal ways.
   The signature base keeps the order the signer sent. This is checked
   before anything else about the signature, so no signature base is built
   for it.
5. The signature's `created` or `expires` names a time outside the range
   the implementation can hold. Status **Invalid**, reason `Malformed`.
   Carrying such a value forward as the nearest time the implementation
   can hold would make a `created` far in the future read as one long
   ago, and the signature would then pass the check at step 7 rather
   than failing it.
6. The signature is missing `created`, `expires` or `keyid`. Status
   **Invalid**, reason `MissingParameter`. The `keyid`, `alg`, and `nonce`
   parameters are each read only where written as a String, as section 2.3
   of [RFC 9421](https://www.rfc-editor.org/rfc/rfc9421#section-2.3)
   defines them, and a value of another type is read as absent. So a
   `keyid` written as a Token is missing here.
7. `created` is later than now plus the clock skew, status **Invalid**,
   reason `NotYetValid`. `expires` is earlier than now minus the clock skew,
   status **Invalid**, reason `Expired`. Where a maximum lifetime is
   configured and `expires` minus `created` is longer than it, status
   **Invalid**, reason `Expired`.
8. No `Signature-Agent` member can be used for this signature, see
   [finding the agent](#finding-the-agent). Status **Unverified**, reason
   `NoAgent`. A signature with no key to check it against has not been
   found wanting, so the status is not Invalid. Only the name and the `key`
   of a covered component are looked at here. Any other parameter is judged
   at step 11.
9. The member that applies carries its key set inline in a `data:` URI and
   the Element is not configured to accept an inline key set. Status
   **Unverified**, reason `InlineDirectory`. A key set sent with the
   request is chosen by whoever sent the request, so a signature that
   checks out against it proves only that the sender holds the matching
   private key and says nothing about which agent sent the request.
10. The covered components include neither `@authority` nor `@target-uri`.
   Status **Invalid**, reason `UnboundSignature`. The protocol draft has an
   agent cover one of the two so that the signature says something about
   the request it arrived on. A signature covering neither would check out
   just as well against a request sent to any other site, so one captured
   elsewhere could be replayed here. Only the name of a component is looked
   at here, and its parameters are judged at step 11.
11. A covered component cannot be rebuilt from the accepted Evidence, see
    [rebuilding the signature base](#rebuilding-the-signature-base). Status
    **Unverified**, reason `ComponentUnavailable`. Where a component takes
    the signature base past 64 KB, the base is not built. Status
    **Unverified**, reason `BaseTooLarge`. The components are taken in the
    order the signature lists them, so the first one that cannot be rebuilt
    or that passes the limit decides the reason. The length starts with the
    `"@signature-params"` line, so that line can make the first component pass
    the limit.
12. The key directory is resolved through the cache, see
    [obtaining the key](#obtaining-the-key).
    - The fetch has not finished when the wait budget runs out. Status
      **Timeout**, reason `DirectoryPending`.
    - The fetch failed, meaning a refused address, a network error, a
      status other than 200, a media type that is not allowed, a response
      longer than the configured size limit, a document that could not be
      read, or a directory response signature that did not check out.
      Status **Unverified**, reason `DirectoryUnavailable`.
    - The directory was read and holds no key that the `keyid` names. Status
      **Invalid**, reason `UnknownKey`. A directory that resolves without the
      key is evidence that the key was withdrawn, which is why this is
      Invalid where a directory that will not resolve is not.
    - The key carries `nbf` or `exp` values that exclude the moment named by
      `created`. Status **Invalid**, reason `KeyExpired`.
13. The algorithm is settled from the key and the `alg` parameter, see
    [algorithms](#algorithms). Where the algorithm is not one the Element
    verifies, status **Unverified**, reason `UnsupportedAlgorithm`.
14. The signature base is checked against the key. A signature that does
    not check out gives status **Invalid**, reason `SignatureMismatch`, except
    where the rule for an empty query under [rebuilding the signature
    base](#rebuilding-the-signature-base) says otherwise. A signature that checks
    out gives status **Verified**, reason `Verified`.

Once the key directory has been read, the purpose and the agent card
Properties are populated whatever the later steps decide, so a signature
that fails at step 13 or 14 still reports what the agent publishes about
itself.

### Finding the agent

Each `Signature-Agent` member is a string holding a URI with an optional
`type` parameter, which is one of `directory`, `jwks_uri` and `cimd` and
defaults to `directory`. A member with any other type MUST make the header
unreadable, which reports `Malformed`.

The URI resolves to the address the keys are fetched from:

| **Type**  | **Member value**                              | **Key address**                                                    |
|-----------|-----------------------------------------------|----------------------------------------------------------------------|
| directory | a bare origin                                  | the origin followed by `/.well-known/http-message-signatures-directory` |
| jwks_uri  | the address of the keys themselves              | as given                                                             |
| cimd      | the address of an agent card                    | the card, then the card's `jwks_uri`, or the keys the card carries inline in its `jwks` field |
| directory | a `data:` URI carrying the directory inline     | none, and the directory is refused unless inline key sets are configured on |

A member of type `directory` MUST be a bare origin, with at most the path
`/` and with no query, fragment or user information. The well known path is
joined onto the member as text, so a member ending in `?` or `#` would
otherwise turn the well known path into a query or a fragment and let the
sender choose the whole address fetched.

If a member has an address to fetch then this MUST be a URI as defined by [RFC
3986](https://www.rfc-editor.org/rfc/rfc3986). If not, the header is unreadable
(`Malformed`). The same goes for any host that isn't one of the following:

- A name. This has one or more labels separated by single dots. Each label
  starts with a letter or digit ([RFC
  1123](https://www.rfc-editor.org/rfc/rfc1123#section-2.1) section 2.1) and can
  have up to 63 ASCII letters, digits, hyphens and underscores. The name MAY end
  in a dot.
- An IPv6 address in square brackets, with no zone identifier.

The scheme MUST be `https`, and the sole exception is a `data:` URI of type
`directory`. The protocol draft permits `http`, and this Element does not,
because a key fetched over plain HTTP proves nothing about who sent it. A
`data:` URI MUST state the media type
`application/http-message-signatures-directory+json`, so an implied
`text/plain` is rejected. A directory carried in a `data:` URI is accepted
only where the operator has turned the inline directory option on, which
is off by default, and a signature resolved that way otherwise reports
Unverified with reason `InlineDirectory` as step 9 of the
[process](#process) describes.

The member that applies to a signature is the one that the signature covers,
which is settled as follows:

- Where the covered components include `"signature-agent";key="<label>"`,
  the member with that label is used. Where no member carries the label, the
  status is Unverified with reason `NoAgent`.
- Where the covered components include the whole header as
  `"signature-agent"` with no label, the sole member is used. Where the
  header carries more than one member, there is no way to tell which one
  signed, so the status is Unverified with reason `NoAgent`.
- Where the covered components include no `signature-agent` component at
  all, the status is Unverified with reason `NoAgent`, even where the header
  is present, because anyone can add a header to a request and only the
  covered part of a request is protected by the signature.

Verifiers MAY also accept the older form in which `Signature-Agent` is a
bare quoted string rather than a dictionary. That member has no label. This
is on by default and is configurable, see
[configuration options](#configuration-options).

### Rebuilding the signature base

The signature base is built as RFC 9421 section 2.5 sets out. There is one
line for each covered component, in the order the signer listed them,
written as the strict RFC 8941 serialization of the component identifier,
then a colon and a space, then the value, then a newline. The last line is
the text `"@signature-params"`, then a colon and a space, then the strict
serialization of the `Signature-Input` member's inner list with its
parameters in the order the signer sent them. The signature is then
checked over the ASCII bytes of that text. Strict serialization matters
because a compliant signer builds its base from the strict form whatever
spacing its header carries, so a verifier that copied the header text as
sent would wrongly reject a signer whose spacing differs legally from the
strict form, such as one writing a space after a parameter semicolon.

- A component identifier that is not a string MUST make the signature
  unverifiable.
- A component identifier listed twice has already made the signature
  Invalid at step 4 of the [process](#process), because RFC 9421 section
  2 has each occur only once. An implementation that builds the base by
  other means MUST still refuse such a list, because RFC 9421 forbids a
  base that is ambiguous.
- The signature base MUST hold no more than 64 KB, being 65,536 bytes of
  the text above including the `"@signature-params"` line, counted before
  the base is built. That line is counted first, although it comes last in the
  base. The length of each component's line is then added as its value is found.
  The signature reports Unverified with reason `BaseTooLarge` as soon as a
  component that can be rebuilt takes the length past the limit. The components
  after it are not read. An
  implementation names the limit as a constant with its unit, such as
  `MAX_SIGNATURE_BASE_BYTES`. The limit applies whatever the identifiers
  are, so it holds for identifiers that differ only in their `key`. The
  base of a Web Bot Auth signature is a few hundred bytes.
- For a header component that is one of the [eight accepted
  Evidence](#accepted-evidence) keys, use the value of that Evidence with any
  surrounding space removed. Headers that were sent more than once are joined
  with `, `, including any empty ones (section 2.1 of [RFC
  9421](https://www.rfc-editor.org/rfc/rfc9421#section-2.1)). In `Signature` and
  `Signature-Input` an empty one beside another leaves a stray comma, which
  fails to parse as in section 4.2.2 of [RFC
  9651](https://www.rfc-editor.org/rfc/rfc9651#section-4.2.2).
- Any other header component MUST make the signature report Unverified
  with reason `ComponentUnavailable`, and MUST NOT be read from other
  Evidence or from `server.http-request`, because a header outside the
  accepted Evidence is outside the cache keys, the ETag and the Vary
  header.
- A component that carries the `key` parameter is a named member of a
  dictionary header, and the value is the strict serialization of that
  member's value with its parameters. A member with no explicit value
  serializes as `?1`, which RFC 8941 defines as boolean true.
  The `key` parameter is read only where written as a String, as section
  2.1.2 of [RFC 9421](https://www.rfc-editor.org/rfc/rfc9421#section-2.1.2)
  has it name the member. A component whose `key` is of another type names
  no member, so it cannot be rebuilt, and a `signature-agent` component
  with such a `key` names no `Signature-Agent` member.
- The `sf`, `bs` and `tr` parameters ask for a header to be rewritten before
  it is signed, which this Element does not do, so a component carrying any
  of them cannot be rebuilt.
- A component with a parameter that the Element does not know, or that does not
  apply to that component, cannot be rebuilt either, so the signature reports
  Unverified with reason `ComponentUnavailable`. Section 2.5 of [RFC
  9421](https://www.rfc-editor.org/rfc/rfc9421#section-2.5) says "If the
  component identifier has a parameter that is not understood, produce an
  error". The only parameter that this Element rebuilds a request component with
  is `key`, on a header that is a dictionary. In the signature over a directory
  response, the only parameter is `req`, on `@authority`.
- The `req` parameter names part of a related request, which only arises
  when signing a response, so a request component carrying it cannot be
  rebuilt.
- `@authority` is built from `header.host` as in section 2.2.3 of [RFC
  9421](https://www.rfc-editor.org/rfc/rfc9421#section-2.2.3). An IPv6 address
  keeps its square brackets.
- `header.host` has the authority of the request, but without the user if there
  is one. See section 3.2.2 (and 3.3) of [RFC
  9112](https://www.rfc-editor.org/rfc/rfc9112#section-3.2.2) for HTTP/1.1, and
  section 8.3.1 of [RFC
  9113](https://www.rfc-editor.org/rfc/rfc9113#section-8.3.1) for HTTP/2. If
  there is no host in it, e.g. `:8080`, then `@authority` and `@target-uri`
  can't be rebuilt.
- The order for working out `@scheme` is described below. Spaces and tabs around
  the value are removed first (but not inside quotes in `Forwarded`) and it's
  converted to lowercase as in section 2.2.4 of [RFC
  9421](https://www.rfc-editor.org/rfc/rfc9421#section-2.2.4). The scheme from a
  request target like `https://example.com/page` is not used, because section
  7.4 of [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110#section-7.4) ties
  `https` to a secured connection.
- Gateways report the scheme that they were called with in `X-Origin-Proto`,
  `X-Forwarded-Proto` or the `proto` parameter of `Forwarded` (section 5.4 of
  [RFC 7239](https://www.rfc-editor.org/rfc/rfc7239#section-5.4)). These are
  only used for `@scheme` if [forwarded Evidence is
  trusted](#trusting-forwarded-evidence).
- For `Forwarded`, only the last element that is not empty is used as that's the
  one from the trusted gateway (sections
  [4](https://www.rfc-editor.org/rfc/rfc7239#section-4) and 8.1 of RFC 7239). If
  it doesn't have a `proto` then an earlier element MUST NOT be read to find
  one. With nothing but empty elements the whole header counts as empty.
- An error in any element means that `Forwarded` can't be parsed. The grammar is
  in section 4 of [RFC 7239](https://www.rfc-editor.org/rfc/rfc7239#section-4)
  and section 5.6 of [RFC
  9110](https://www.rfc-editor.org/rfc/rfc9110#section-5.6). We take "MUST NOT
  occur more than once per field-value" to mean once in each element.
- `X-Forwarded-Proto` can also be a list. The last value is used here too, even
  if it is empty. (There's no RFC for this one.)
- The scheme MUST be read in the order below. This is based on section 3.3 of
  [RFC 9112](https://www.rfc-editor.org/rfc/rfc9112#section-3.3), which takes it
  from configuration or a trusted gateway if possible and otherwise from the
  connection. The RFC doesn't say which of the first two comes first, or when to
  give up as in step 2, so we chose this.
  1. The [fixed scheme](#configuration-options), if one is set.
  2. The scheme that the gateway gives in the three headers, if forwarded
     Evidence is trusted. The scheme is not known if any of
     these is true:
     - two of the headers give different schemes
     - `X-Origin-Proto` holds a comma-separated list
     - one of the headers is present but is empty, cannot be parsed, or gives
       anything but `http` or `https`

     If a well-formed `Forwarded` has no `proto` in its last element, carry on
     with the other two headers and then the next step.
  3. [The scheme of the
     connection](../features/web-integration.md#populating-evidence),
     `server.request-scheme`, if there was none from a gateway.
  4. `header.protocol`, if there is no `server.request-scheme` key. The Evidence
     might have been supplied by a caller, or by a web integration that does not
     supply `server.request-scheme`. If it has any of `header.forwarded`,
     `header.x-origin-proto` and `header.x-forwarded-proto`, whatever the value,
     then `header.protocol` can be what that header says, so the scheme is not
     known. This is also why a web integration and this Element SHOULD be
     updated together.
  5. No `header.protocol` either, so the scheme is not known.
- The scheme is also not known if the key being read is `server.request-scheme`,
  `header.protocol`, or `query.protocol` and it is empty or anything but `http`
  or `https`. This is our choice too. Don't go on to a later step in this case,
  or in the ones listed in step 2.
- Without a known scheme there is no default port (the RFCs don't cover this),
  and an implementation MUST NOT assume one. This means that signatures that
  cover `@scheme` or `@target-uri`, or `@authority` if the port is 80 or 443,
  are reported as Unverified with reason `ComponentUnavailable`. `@authority`
  can still be rebuilt with any other port (or no port).
- Forwarded signatures use `query.protocol` instead of this order, and the
  scheme is not known without that key. A forwarded `query.request-scheme` is
  ignored. The protocol may have come from a header, which [web
  integration](../features/web-integration.md#populating-evidence) allows, and
  any result that depends on the scheme is only as reliable as that header.
- The [callback URL](javascript-builder.md#callback-url) of the JavaScript
  Builder Element doesn't use this order. It takes its protocol from
  `header.protocol`, whether or not forwarded Evidence is trusted, because
  browsers [block](https://www.w3.org/TR/mixed-content/#should-block-fetch) an
  `http` callback from an `https` page.
- The base is ASCII text. A component with a character outside ASCII in its
  value cannot be rebuilt (Unverified, reason `ComponentUnavailable`), and the
  character MUST NOT be replaced by another.
- `@method` is the value of `server.request-method`, and `@path` that of
  `server.request-path`.
- `@query` is the value of `server.request-query` with a leading `?` added, even
  if there's nothing after it (RFC 9421 section 2.2.7).
- `@target-uri` is assembled from the scheme, `@authority` (so without an empty
  or default port), the path and the query (section 2.2.2 of [RFC
  9421](https://www.rfc-editor.org/rfc/rfc9421#section-2.2.2)).
- An empty `server.request-query` can mean that there was no query, or that the
  target ended in a bare `?`. These can't be assumed to be the same address
  (section 6.2.3 of [RFC
  3986](https://www.rfc-editor.org/rfc/rfc3986#section-6.2.3)). Build
  `@target-uri` without the `?` first. If a signature that covers it doesn't
  match then it MUST be checked again with a `?` at the end of `@target-uri`,
  without a fetch. A match the second time is Unverified with reason
  `ComponentUnavailable`, because the Evidence doesn't say if the `?` was there.
  No match is Invalid with reason `SignatureMismatch`. `@query` isn't affected by
  this, as it is `?` either way.
- If the first check doesn't match but the `?` would take the signature base
  past 64 KB, then there is no second check. The result is also Unverified with
  reason `ComponentUnavailable`. If the base is already past 64 KB without the
  `?` then it's `BaseTooLarge` before any check, like any other signature.
- See [web integration](../features/web-integration.md#populating-evidence) for
  the Evidence keys used here. The three `server.request-` ones above have the
  request line byte for byte. If the Evidence does not have all three
  `server.request-` keys, an implementation MAY take the three from
  `server.http-request` if they are all there.
- Signatures that cover a component whose Evidence key is missing report
  Unverified with reason `ComponentUnavailable`, e.g. if the web integration
  does not supply the request line.
- For `CONNECT` and `OPTIONS *` there is no path in the target, so `@path` is
  `/`, the same as for any empty path (section 2.2.6 of [RFC
  9421](https://www.rfc-editor.org/rfc/rfc9421#section-2.2.6)). `OPTIONS *` is
  our choice, as section 4.2.3 of [RFC
  9110](https://www.rfc-editor.org/rfc/rfc9110#section-4.2.3) is for a path "not
  being used as the target of an OPTIONS request".

### Scheme cases

The rules above are complicated enough that every implementation SHOULD test
them with these cases. For a signature that was not forwarded:

| Fixed scheme | Trusted | Gateway headers                                            | `server.request-scheme` | `header.protocol` | Scheme    |
| ------------ | ------- | ---------------------------------------------------------- | ----------------------- | ----------------- | --------- |
| `https`      | no      | none                                                       | `http`                  | `http`            | `https`   |
| `https`      | yes     | `X-Forwarded-Proto`: `http`                                | `http`                  | `http`            | `https`   |
| none         | no      | none                                                       | `https`                 | `http`            | `https`   |
| none         | no      | `X-Forwarded-Proto`: `https`                               | `http`                  | `https`           | `http`    |
| none         | no      | none                                                       | none                    | `https`           | `https`   |
| none         | no      | `X-Origin-Proto`: `https`                                  | none                    | `https`           | not known |
| none         | no      | `X-Origin-Proto`, empty                                    | none                    | `https`           | not known |
| none         | no      | `Forwarded`: `for=192.0.2.1`                               | none                    | `https`           | not known |
| none         | no      | none                                                       | none                    | none              | not known |
| none         | no      | none                                                       | `HTTPS`                 | `http`            | `https`   |
| none         | no      | none                                                       | empty                   | `https`           | not known |
| none         | no      | none                                                       | `ftp`                   | `https`           | not known |
| none         | no      | none                                                       | none                    | `HTTPS`           | `https`   |
| none         | no      | none                                                       | none                    | empty             | not known |
| none         | no      | none                                                       | none                    | `ftp`             | not known |
| none         | yes     | none                                                       | `http`                  | `http`            | `http`    |
| none         | yes     | `X-Forwarded-Proto`: `https`                               | `http`                  | `https`           | `https`   |
| none         | yes     | `X-Forwarded-Proto`: `http`                                | `https`                 | `https`           | `http`    |
| none         | yes     | `X-Forwarded-Proto`: `HTTPS`                               | `http`                  | `http`            | `https`   |
| none         | yes     | `X-Forwarded-Proto`: `http, https`                         | `http`                  | `http`            | `https`   |
| none         | yes     | `X-Forwarded-Proto`: `https,`                              | `http`                  | `http`            | not known |
| none         | yes     | `X-Forwarded-Proto`: `https, `                             | `http`                  | `http`            | not known |
| none         | yes     | `X-Origin-Proto`: `http, https`                            | `http`                  | `http`            | not known |
| none         | yes     | `X-Origin-Proto`: `https`, `X-Forwarded-Proto`: `http`     | `http`                  | `https`           | not known |
| none         | yes     | `X-Origin-Proto`: `https`, `X-Forwarded-Proto`: `https`    | `http`                  | `http`            | `https`   |
| none         | yes     | `Forwarded`: `proto=http, proto=https`                     | `http`                  | `http`            | `https`   |
| none         | yes     | `Forwarded`: `proto=https,`                                | `http`                  | `http`            | `https`   |
| none         | yes     | `Forwarded`: `proto=http, , proto=https, ,`                | `http`                  | `http`            | `https`   |
| none         | yes     | `Forwarded`: `, ,`                                         | `http`                  | `http`            | not known |
| none         | yes     | `Forwarded`: `proto=https`, `X-Forwarded-Proto`: `http`    | `http`                  | `http`            | not known |
| none         | yes     | `Forwarded`: `proto=https, for=192.0.2.1`                  | `http`                  | `http`            | `http`    |
| none         | yes     | `Forwarded`: `proto=https, ;`                              | `http`                  | `http`            | `http`    |
| none         | yes     | `Forwarded`: `proto=https, for=192.0.2.1`                  | none                    | `https`           | not known |
| none         | yes     | `Forwarded`: `for=192.0.2.1`, `X-Forwarded-Proto`: `https` | `http`                  | `https`           | `https`   |
| none         | yes     | `Forwarded`: `proto="https`                                | `http`                  | `http`            | not known |
| none         | yes     | `Forwarded`: `proto=http , proto=https`                    | `http`                  | `http`            | `https`   |
| none         | yes     | `Forwarded`: `for="[2001:db8::1]";proto="https"`           | `http`                  | `http`            | `https`   |
| none         | yes     | `Forwarded`: `for,proto=https`                             | `http`                  | `http`            | not known |
| none         | yes     | `Forwarded`: `Proto=https`                                 | `http`                  | `http`            | `https`   |
| none         | yes     | `Forwarded`: `proto=https;proto=https`                     | `http`                  | `http`            | not known |
| none         | yes     | `Forwarded`: `proto=https;PROTO=https`                     | `http`                  | `http`            | not known |
| none         | yes     | `Forwarded`: `for=192.0.2.1;for=192.0.2.2;proto=https`     | `http`                  | `http`            | not known |
| none         | yes     | `Forwarded`: `proto = https`                               | `http`                  | `http`            | not known |
| none         | yes     | `Forwarded`: `for=192.0.2.1; proto=https`                  | `http`                  | `http`            | not known |
| none         | yes     | `Forwarded`: `for=192.0.2.1 ;proto=https`                  | `http`                  | `http`            | not known |
| none         | yes     | `Forwarded`: `for=[2001:db8::1];proto=https`               | `http`                  | `http`            | not known |
| none         | yes     | `Forwarded`: `proto=" https"`                              | `http`                  | `http`            | not known |
| none         | yes     | `Forwarded`: `proto="\https"`                              | `http`                  | `http`            | `https`   |
| none         | yes     | `X-Forwarded-Proto`, empty                                 | `http`                  | `http`            | not known |
| none         | yes     | `X-Forwarded-Proto`: `ftp`                                 | `http`                  | `http`            | not known |
| none         | yes     | none                                                       | none                    | none              | not known |
| none         | yes     | none                                                       | `ftp`                   | `https`           | not known |

For a signature that was forwarded (the fixed scheme and the other keys can be
anything):

| `query.protocol` | Scheme    |
| ---------------- | --------- |
| `https`          | `https`   |
| `http`           | `http`    |
| `HTTPS`          | `https`   |
| empty            | not known |
| `ftp`            | not known |
| none             | not known |

The web integration's part SHOULD be tested too, with a Flow Element that accepts
`server.request-scheme`:

| Request line       | Connection             | `header.protocol` | `server.request-scheme` | Scheme    |
| ------------------ | ---------------------- | ----------------- | ----------------------- | --------- |
| cannot be supplied | over TLS               | `http`            | `https`                 | `https`   |
| cannot be supplied | not over TLS           | `https`           | `http`                  | `http`    |
| supplied           | the server cannot tell | `https`           | empty                   | not known |
| cannot be supplied | none                   | none              | none                    | not known |

No fixed scheme, forwarded Evidence not trusted, and no gateway headers.
`header.protocol` in the third row can come from a request target that is a full
address.

`@authority` then depends on the scheme. It is built from `query.host` for a
forwarded signature:

| `header.host`      | Scheme `http`      | Scheme `https`     | Scheme not known       |
| ------------------ | ------------------ | ------------------ | ---------------------- |
| `example.com`      | `example.com`      | `example.com`      | `example.com`          |
| `example.com:`     | `example.com`      | `example.com`      | `example.com`          |
| `example.com:8080` | `example.com:8080` | `example.com:8080` | `example.com:8080`     |
| `example.com:80`   | `example.com`      | `example.com:80`   | `ComponentUnavailable` |
| `example.com:443`  | `example.com:443`  | `example.com`      | `ComponentUnavailable` |

### Caching cases

Every implementation SHOULD test these cases with the JSON or the JavaScript
endpoint of a [web
integration](../features/web-integration.md#cache-header-detail). Use a Pipeline
where no other Flow Element accepts the four keys. The Evidence is the same in
both requests apart from the one key named.

Keep `header.protocol` the same as well. A web integration can take it from
`X-Origin-Proto` or `X-Forwarded-Proto`. Either:

- Give the Evidence to the Pipeline directly (the `server.request-scheme` row
  needs this).
- Send both requests over TLS to an integration that takes `https` from the
  connection whatever those headers say.

The results below are for that condition only, including the row for a fixed
scheme:

| Fixed scheme | Trusted   | The key that differs       | First request | Second request | ETags     |
| ------------ | --------- | -------------------------- | ------------- | -------------- | --------- |
| none         | yes or no | `server.request-scheme`    | `http`        | `https`        | different |
| none         | yes or no | `header.forwarded`         | `proto=http`  | `proto=https`  | different |
| none         | yes or no | `header.x-origin-proto`    | `http`        | `https`        | different |
| none         | yes or no | `header.x-forwarded-proto` | `http`        | `https`        | different |
| `https`      | yes or no | any one of the four        | as above      | as above       | the same  |

When the three headers are in Vary:

| Fixed scheme | Trusted   | `Forwarded`, `X-Origin-Proto`, and `X-Forwarded-Proto` in Vary |
| ------------ | --------- | -------------------------------------------------------------- |
| none         | yes       | all three                                                      |
| none         | no        | none of them                                                   |
| `https`      | yes or no | none of them                                                   |

If another Flow Element accepts and publishes `header.x-forwarded-proto` then
the Vary header names `X-Forwarded-Proto` in every one of these cases. The other
two headers stay as in the table.

### Obtaining the key

Keys are fetched over HTTPS and held in a cache. The cache is keyed on the
resolved key address together with the member type, not on the origin and
not on the `keyid`, so an agent that names its keys directly and an agent
that names an origin are held apart. The type belongs in the key because
what a fetch does with an address depends on the type, and the sender
writes both, so keyed on the address alone a request naming a real agent's
key address under the wrong type would cache a failure that then answers
the real agent's requests for the negative cache lifetime.

The cache MUST be bounded. It is a least recently used cache of a configurable
size.

Requests MUST NOT queue behind a fetch. The behavior is:

- On a miss, one fetch is started for that address and every request that
  arrives while the fetch runs waits on the same fetch. Twenty first
  requests for one agent MUST cause one fetch, not twenty.
- A request waits for the fetch only for the wait budget. Where the fetch
  has not finished by then, the request reports **Timeout** with reason
  `DirectoryPending` and the fetch is left running, so that a later request
  from that agent finds the result. This means that the first request from
  an agent the Pipeline has never seen can report Timeout, which is
  deliberate and is not a fault.
- Where the request has already been abandoned by the caller before the
  lookup starts, no fetch is started at all and the request reports Timeout.
- A fetch that fails is remembered as a failure for the negative cache
  lifetime, which is shorter than the ordinary lifetime, so an outage at one
  agent does not cause a fetch on every request.
- An entry older than its lifetime is refreshed by starting a fresh fetch,
  while the copy already held answers the request that triggered the
  refresh and every other request that arrives while the refresh runs,
  for no longer than keys already held may answer, as the point below
  sets. This is what the protocol draft asks for, because a directory that
  fails to resolve MUST NOT throw away a key already held. Where the refresh
  succeeds and the key is gone, the next request reports `UnknownKey`.
- Keys already held answer for at most one further cache lifetime while
  refreshes keep failing, and then answer no longer. Taking a directory
  offline is how an agent withdraws a key that has been stolen, so keys
  that answered for ever after the directory stopped responding would
  make withdrawal impossible.
- Where a response carries `Cache-Control: max-age`, the shorter of that
  value and the configured lifetime is used. The configured lifetime is
  never exceeded.
- A directory carried inline in a `data:` URI is neither fetched nor
  cached, and is only read at all where inline key sets are configured on.

Every address fetched comes from a header the sender wrote, or from a
document fetched because of one, so an address MUST be checked before a
request is made rather than trusted:

- Key directory, agent card, `jwks_uri` and registry addresses MUST be
  HTTPS and MUST carry no user information, because anything before an
  `@` in the authority names a user rather than a host and is a well worn
  way of writing an address that reads as one host and connects to
  another.
- A fetch MUST connect only to an address that the IANA
  [IPv4](https://www.iana.org/assignments/iana-ipv4-special-registry/) and
  [IPv6](https://www.iana.org/assignments/iana-ipv6-special-registry/)
  Special-Purpose Address Registries mark as globally reachable or do not list.
  It MUST NOT connect to a multicast address (`224.0.0.0/4`, `ff00::/8`). It
  MUST NOT connect to a site-local address (`fec0::/10`) either, which [RFC
  3879](https://www.rfc-editor.org/rfc/rfc3879#section-4) deprecates. [RFC 6890
  sections 2.2.2](https://www.rfc-editor.org/rfc/rfc6890#section-2.2.2) and
  [2.2.3](https://www.rfc-editor.org/rfc/rfc6890#section-2.2.3) list the first
  entries of the registries, and [RFC 8190 section
  2.1](https://www.rfc-editor.org/rfc/rfc8190#section-2.1) defines globally
  reachable. This page describes the IPv4 registry as updated on 8 December
  2026, and the IPv6 registry as updated on 9 October 2025.
- A block whose Globally Reachable column holds anything but True, `N/A` and
  blank included, is refused. The registries give `N/A` for 6to4 (`2002::/16`)
  and Teredo (`2001::/32`), and do not say what it means for a fetch. Refusing
  them is a choice made here. Where one block is inside another, the smaller one
  decides.
- An IPv4-compatible (`::/96`) or NAT64 (`64:ff9b::/96`) address is held to the
  same rule for the IPv4 address it carries as well. An IPv4-mapped address
  (`::ffff:0:0/96`) written in the URI is refused, and one that a name resolves to
  is read as the IPv4 address it carries.
- The rule applies to an address written in the URI and to every address a name in
  it resolves to. The Element resolves the name itself, checks each address it
  gets, and connects to an address it checked, never resolving the name a second
  time. Where no address passes, the fetch fails as a refused address.
- A client supplied by the caller resolves names and connects by itself, so the
  Element cannot do either check for it. The caller MUST then apply the same
  rule in that client, or send the fetches through a proxy that does. Each
  implementation MUST document this where it documents the client option. The
  Element still checks an address written in the URI.
- Redirects MUST NOT be followed on directory and card fetches, and a directory
  or card whose final address is not the address asked for MUST be rejected. The
  second rule is also for a client supplied by the caller, whether or not that
  client follows redirects.
- The response body is read against a configurable size limit, and a body
  longer than the limit makes the fetch fail. The documents are small,
  and the address they are read from is chosen by whoever sent the
  request, so the size has to be held down.

The fetch itself:

- The request sends an `Accept` header of
  `application/http-message-signatures-directory+json`, and a `User-Agent`
  header naming the product and its version.
- The response MUST have status 200. A directory MUST carry the media type
  `application/http-message-signatures-directory+json`. Where the address
  came from a `jwks_uri`, `application/json` is accepted as well, because
  keys named directly are an ordinary JSON document.
- The document MUST be an object with a `keys` array holding at least one
  key. Each key carries `kty` and, depending on the key type, `kid`, `use`,
  `alg`, `crv`, `x`, `y`, `n` and `e`, and MAY carry `nbf` and `exp`. The
  top level `purpose` and `signature_agent` fields are kept.
- A host name can have several addresses, and the drafts leave open which to
  use. The Element's own client goes through the ones that it may connect to in
  the order the resolver gave, or IPv4 first in languages that look up each
  family separately.

  The Element's own client MUST try at most eight in one fetch, i.e. the first
  eight in that order that pass the address check, including repeats and both
  families. The connect timeout is an equal share of the fetch time left between
  those still to try, so the last one can use all of it. Neither of these can be
  configured. TLS and the response use the time that remains, up to the fetch
  timeout for the whole fetch.

  The order, the shares and the limit of eight are our choice. [RFC
  1123](https://www.rfc-editor.org/rfc/rfc1123#section-2.3) section 2.3 says
  that applications "SHOULD be prepared to try multiple addresses from the list
  until success is obtained", but neither it nor [RFC
  8305](https://www.rfc-editor.org/rfc/rfc8305) says how many. Unlike the client
  in RFC 8305, ours does not sort the addresses, and one attempt ends before the
  next starts.

- A key directory or an agent card MUST NOT be read if its JSON nests objects
  and arrays more than 64 levels deep, counting the outermost one.
- `nbf` and `exp` are Unix seconds. A value above 100,000,000,000 is a time
  more than a thousand years away, so implementations MUST read such a value
  as milliseconds, divide it by 1,000 and log the fact at debug level. At
  least one published directory serves milliseconds.
- In the signature over a directory response, header components with the `key`
  parameter cannot be rebuilt and the directory is unavailable.
- The `keyid` from the signature is matched first against the thumbprint
  worked out from each key, and then against the `kid` that the directory
  gives each key. The protocol draft says `keyid` carries the thumbprint,
  while some directories also use the thumbprint as the `kid`, so both are
  tried.
- Where the response carries `Signature` and `Signature-Input` headers with
  `tag="http-message-signatures-directory"`, the signature over the response
  MUST be checked with the key in the body that its `keyid` names, and a
  check that does not pass makes the directory unavailable. A response
  carrying no such headers MUST be accepted, because the directory draft
  only recommends them and agents signing today do not all send them. A
  response signed under some other tag says nothing about the directory and
  is accepted. The tag is a String. A response whose tag is the same text
  written as a Token is signed under another tag, and is accepted in the
  same way. A `Signature-Input` header that cannot be read carries no such
  headers, so the response is accepted. Where `Signature-Input` can be read
  and carries the tag, but the `Signature` header or its member for that
  label cannot be read, the check does not pass, so the directory is
  unavailable. A response with such a `Signature-Input` and no `Signature`
  header at all is unavailable in the same way. Because a `Signature-Input`
  member that carries the tag but
  is not an Inner List is not a signature, it is skipped, and the response
  is accepted where no other member carries the tag. Where two or more
  members carry the tag, only the first in header order is checked, and
  that check alone decides. A `Signature` header with no `Signature-Input`
  header carries no such headers, so the response is accepted and
  `Signature` is not read.
- Where the response carries a `Content-Digest` header with a `sha-256`
  member, the digest MUST be checked over the body whenever the header is
  there, whether or not the response carries a signature, and before any
  response signature is checked. A digest that does not match makes the
  directory unavailable. A digest the implementation cannot read is not
  evidence against the response, so the response is accepted and its
  signature, where it carries one, is still checked.

### The agent card and registries

The agent card carries `client_id`, `client_name`, `client_uri`, `contacts`,
either `jwks_uri` or the keys inline in `jwks`, and inside a `web_bot_auth`
object the fields `rfc9309-product-token`, `purpose`, `trigger` and
`expected-user-agent`.

A card MUST be rejected where `client_id` is missing or is not the address
the card was fetched from, where the card carries both `jwks` and
`jwks_uri`, or where the request was redirected, because the registry draft
says a card is returned directly with a 200.

A card reaches the result in two ways:

1. The `Signature-Agent` member has type `cimd`. The card is the thing
   fetched and its keys are the directory. Where the card cannot be read,
   the status is Unverified with reason `DirectoryUnavailable`.
2. One or more registries of cards are configured, and one of them has a card
   that matches the signature. Only the card Properties are populated from it.
   See [agent card registries](agent-card-registries.md).

A card that cannot be fetched MUST NOT change the signature status. The card
Properties simply have no value.

### Algorithms

The algorithm is settled from the key and from the optional `alg` signature
parameter:

- Where the key names an algorithm in the JOSE names that RFC 7518 and
  RFC 8037 register, it is mapped to the RFC 9421 registry name. `EdDSA`
  becomes `ed25519`, `PS512` becomes `rsa-pss-sha512`, `ES256` becomes
  `ecdsa-p256-sha256` and `HS256` becomes `hmac-sha256`.
- Where the key names no algorithm, the key type decides. An `OKP` key on
  the `Ed25519` curve is `ed25519`, an `EC` key on `P-256` is
  `ecdsa-p256-sha256`, and an `oct` key is a shared secret and so is
  `hmac-sha256`. An `RSA` key does not say on its own which RSA algorithm it
  is for, so the signature has to.
- Where the key and the signature both name an algorithm and the two differ,
  there is nothing safe to check with, so the algorithm is treated as
  unsupported and the name reported is the one the signature asked for.
- Where neither names an algorithm, the algorithm is unsupported and the
  name reported is whatever the key said about itself.

`ed25519`, `rsa-pss-sha512` and `ecdsa-p256-sha256` MUST be verified. Any other
name, `hmac-sha256` included, reports Unverified with reason
`UnsupportedAlgorithm`. `hmac-sha256` is never verified because the protocol
draft forbids shared secrets for signing requests, and a request that arrives
signed that way points at a misconfigured agent, so it SHOULD be logged at
warning level once for each key id rather than on every request.

Failed fetches of a key directory or an agent card are logged in the same way,
once for each address and kind of document, up to a fixed number and at debug
level after that. No more than 200 characters of the address are written, with
non-printable characters, backslashes and `'` escaped.

The following are only logged at debug level, and do not count towards the fixed
number:

- addresses that the Element refuses to fetch, or doesn't start a fetch for
  because too many are running
- fetches that are stopped by the Element being disposed, or that fail after
  that

Some languages can't keep a count across processes. In that case the limit is
kept with 1,000 slots, and if the slot for an address is taken then it's logged
at debug level.

The `hmac-sha256` warning also stops at a fixed number of key ids and is at
debug level after that. The key id is escaped and cut like the address.

All of these counts are reset after 60 minutes (monotonic clock). Anything that
is still failing is then logged as a warning again. Implementations that log the
first `Timeout` for each directory do the same with that.

Notes for implementers:

- Keys that are not in the form given in section 4.1 of [RFC
  7517](https://www.rfc-editor.org/rfc/rfc7517#section-4.1) and either sections
  6.2.1 and 6.3.1 of [RFC
  7518](https://www.rfc-editor.org/rfc/rfc7518#section-6.2.1) or section 2 of
  [RFC 8037](https://www.rfc-editor.org/rfc/rfc8037#section-2) can't be read.
  So `kty` (and `crv`, unless it's an RSA key) has to be there in the right
  letter case, `x` and `y` have to be the right length (32 bytes for the `x` of
  Ed25519, see section 5.1.5 of [RFC
  8032](https://www.rfc-editor.org/rfc/rfc8032#section-5.1.5)), and `n` can't
  start with a zero byte.
- RSA-PSS uses a salt the same length as the hash, being 64 bytes, as
  RFC 9421 section 3.3.1 specifies.
- ECDSA signatures are the 64 byte pairing of r and s that RFC 9421 section
  3.3.4 specifies, not a DER encoding.
- An RSA key whose modulus is shorter than 2,048 bits or longer than 8,192 bits
  MUST count as a key the implementation cannot read.
- A key the implementation cannot read MUST count as a signature that did not
  check out (Invalid with reason `SignatureMismatch`, unless the rule for an empty
  query applies).

### Statuses

| **Status** | **Meaning**                                                                                                                            |
|------------|------------------------------------------------------------------------------------------------------------------------------------------|
| Absent     | The request carried no signature headers. This is the ordinary case and is never evidence against the request.                           |
| Invalid    | The request carried a signature and something about the signature or its headers is wrong.                                               |
| Unverified | The request carried a signature that could not be checked. This is not evidence against the agent.                                       |
| Timeout    | The agent's key directory was still being fetched when the wait budget ran out. The fetch continues, so a later request finds the result. |
| Verified   | The signature checked out against a key the agent publishes.                                                                             |

### Reason codes

| **Reason code**      | **Status** | **Meaning**                                                                                          |
|----------------------|------------|--------------------------------------------------------------------------------------------------------|
| NoSignature          | Absent     | Neither the `Signature` header nor the `Signature-Input` header was present.                           |
| Malformed            | Invalid    | One of the two headers was present without the other, one of the three headers could not be read, a label was in only one of the two, a member was of the wrong type, or a signature named one component identifier more than once. |
| TagMismatch          | Invalid    | No signature in the request carried the `web-bot-auth` tag.                                            |
| MissingParameter     | Invalid    | The signature was missing one of the required `created`, `expires` and `keyid` parameters.             |
| Expired              | Invalid    | The signature had expired, or it was valid for longer than the configured maximum lifetime.            |
| NotYetValid          | Invalid    | The signature was created further into the future than the configured clock skew allows.               |
| NoAgent              | Unverified | The signature named no agent, so there was nowhere to fetch a key from.                                |
| InlineDirectory      | Unverified | The agent carried its key set inline in a `data:` URI and the Element is not configured to accept that. |
| UnboundSignature     | Invalid    | The signature covered neither `@authority` nor `@target-uri`, so nothing ties it to this request and one captured elsewhere could be replayed here. |
| ComponentUnavailable | Unverified | The signature covered part of the request that the Element does not read, or that the Evidence the Pipeline holds cannot rebuild. |
| ForwardedNotTrusted  | Unverified | The request had no signature headers, but [a signature was passed on](#a-signature-that-was-passed-on) in its parameters, and this service does not check one passed on by another server. |
| DirectoryPending     | Timeout    | The key directory was still being fetched when the wait budget ran out.                                |
| DirectoryUnavailable | Unverified | The key directory could not be fetched or could not be read.                                           |
| UnknownKey           | Invalid    | The key directory was read and holds no key with the key id the signature names, which is evidence that the key was withdrawn. |
| KeyExpired           | Invalid    | The key itself was not valid at the time the signature was created.                                    |
| UnsupportedAlgorithm | Unverified | The signature uses an algorithm this Element does not verify.                                          |
| BaseTooLarge         | Unverified | The signature base would have held more than 64 KB, so the signature was not checked.                  |
| SignatureMismatch    | Invalid    | The signature did not check out against the key the agent publishes.                                   |
| Verified             | Verified   | The signature checked out against a key the agent publishes.                                           |

Every reason code MUST be exposed as a constant that a caller can compare
against.

### Error handling

Verification is an enrichment and never a gate. Every failure, from a
header that cannot be parsed through to an agent whose server is down, MUST
be reported through the two mandatory Properties and MUST NOT stop the
Pipeline or raise an error out of the Element.

Checking that a `nonce` is never reused is out of scope. The nonce is
reported as a Property and the caller decides how long to remember one for,
because only the caller knows the traffic.

Where the implementation runs Flow Data concurrently, the cache and the
fetching MUST be safe to use from more than one thread at once, and a
network call MUST NOT be made while a lock is held.

## Configuration options

| **Parameter**                  | **User configurable** | **Optional** | **Default**             | **Notes**                                                                                                                       |
|--------------------------------|-----------------------|--------------|-------------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| HTTP client                     | yes                   | yes          | one owned by the Element | The client that key directories, agent cards and registries are fetched with. A client the Element makes for itself does not follow redirects. A client supplied by the caller is not disposed of by the Element and is used exactly as it was given, so the caller MUST meet the [rule for addresses](#obtaining-the-key) in it. |
| Cache size                      | yes                   | yes          | 1000                    | The number of key directories held in the cache.                                                                                 |
| Cache lifetime                  | yes                   | yes          | 24 hours                | How long a fetched key directory is reused for. This matches the `max-age` the drafts recommend a directory is served with.       |
| Negative cache lifetime         | yes                   | yes          | 5 minutes               | How long a failed fetch is remembered for.                                                                                       |
| Wait budget                     | yes                   | yes          | 350 milliseconds        | How long a request waits for a fetch before it reports Timeout.                                                                  |
| Fetch timeout                   | yes                   | yes          | 5 seconds               | The time limit on a single fetch.                                                                                                |
| Clock skew                      | yes                   | yes          | 60 seconds              | The tolerance on the `created` and `expires` parameters, which allows for clocks that differ a little.                            |
| Maximum lifetime                | yes                   | yes          | zero, meaning no limit  | The longest a signature may be valid for. A signature valid for longer reports Invalid with reason `Expired`. There is no limit by default, because the protocol draft only recommends one, and it recommends 24 hours. |
| Registry                        | yes                   | yes          | none                    | The address of a registry of agent cards. More than one MAY be configured.                                                       |
| Allow the older Signature-Agent | yes                   | yes          | true                    | Whether the bare quoted string form of the `Signature-Agent` header, which the earlier drafts used, is accepted.                  |
| Allow inline directory          | yes                   | yes          | false                   | Whether a key set carried inline in a `data:` URI is accepted. Off by default, because an inline key set is chosen by whoever sent the request, so a signature that checks out against it says nothing about which agent sent the request. Turn it on only where every caller is already trusted, such as a test harness. |
| Trust forwarded Evidence        | yes                   | yes          | false                   | Whether a signature forwarded under the `query.` prefix is checked, as [trusting forwarded Evidence](#trusting-forwarded-evidence) describes. With it off, [a signature that was passed on](#a-signature-that-was-passed-on) reports `ForwardedNotTrusted`. Off by default, because with it on a visitor could put a captured signature in a query string and have it reported as Verified. Turn it on only in a service of the operator's own that only the operator's servers can call. It has to be the first service that the signature is sent to, because a service does not send on what it received under `query.`. It also decides whether [the scheme a gateway gives](#rebuilding-the-signature-base) counts. A public site behind a gateway MUST NOT turn it on, and sets the fixed scheme instead. |
| Fixed scheme                    | yes                   | yes          | none                    | The scheme that every request to the site is taken to have when [the signature base is rebuilt](#rebuilding-the-signature-base), exactly `http` or `https`. Any other value MUST be refused when the Element is built. Set it where a gateway takes HTTPS and calls the site over HTTP, so that no header has to be trusted for the scheme. On a public site this is the safe way to give the scheme. |
| Maximum response size           | yes                   | yes          | 262,144 bytes           | The most that is read from a key directory, agent card or registry response before the fetch is abandoned.                       |

Every period MUST be checked when the Element is built, and a negative
period or one longer than a year MUST be refused there. A bad period that
only surfaced on the request path would make the request that happened to
arrive first carry the blame for a setting made at start-up.

Every option except the HTTP client MUST also be settable from a Pipeline
configuration file, so that the Element can be added by name without
writing code. The client is the exception because a configuration file
holds text and a client cannot be written as text.
