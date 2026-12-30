# Advertise accepted Evidence

## Summary

All Flow Elements and Pipelines MUST be capable of programmatically
describing the Evidence keys that they can make use of.

## Flow Elements

For the majority of Flow Elements, simply returning a list of Evidence
values they can use would be sufficient.
For example, the Device Detection Engine will accept `query.user-agent`,
`header.user-agent`, `query.sec-ch-ua`, `header.sec-ch-ua`, etc.

Where listing the keys is impractical, a Flow Element can use a filter
function that returns true if the supplied key is accepted by the Element and
false otherwise.

Every Flow Element MUST declare the Evidence it accepts. Where an
implementation's base Flow Element provides a default, that default MUST
accept no Evidence, so an Element that declares nothing accepts nothing and
the Pipeline keeps no Evidence on its behalf. A default that accepts every key
would make the Pipeline accept every key, whatever its other Elements read.

A Flow Element can keep Evidence in the Flow Data without accepting it, where its
own page says so. The
[JavaScript Builder Element](../pipeline-elements/javascript-builder.md#accepted-evidence)
can do this for `query.` keys, and then an Element that declares nothing can
still read them, as long as they can't change its results.

An Element MUST accept only the Evidence that can change its results, because
the Pipeline's accepted Evidence decides the cache keys and the ETag. Exceptions
are possible, but only for a key that the Element's own page names as one. It is
valid for an element not to make use of any Evidence values at all. Cloud Aspect
Engines, which use the output from the Cloud Request Engine, accept none. The
[Usage Sharing
Element](../pipeline-elements/usage-sharing-element.md#accepted-evidence)
accepts none either. It shares what it finds in the Flow Data and in the web
request, and none of that changes a result.

### Published list

Flow Elements can also publish a list of the keys they accept, for callers to
read. If the Flow Element returns a list (with or without a function for more
keys) then that's the one it publishes, less any keys that its page leaves out.

Flow Elements with only a filter function have no published list.

The Cloud service does publish a list. A Pipeline that sends its Evidence there
uses it to find out what to send.

The published list MAY omit an accepted key if the Flow Element's page says so.
Omitted keys still count towards the cache keys and the ETag.

Note that acceptance is decided by the list or filter function
[above](#flow-elements), not by the published list. To find out if a key is
accepted, an implementation MUST ask the Pipeline and MUST NOT rely on the
published list. This is for adding Evidence from a web request, building a cache
key and calculating the ETag.

### Passing Evidence on

Evidence is passed on by the [Cloud Request
Engine](../pipeline-elements/cloud-request-engine.md#processing), the [Usage
Sharing
Element](../pipeline-elements/usage-sharing-element.md#what-is-never-shared) and
the [JavaScript Builder
Element](../pipeline-elements/javascript-builder.md#process). They have their
own rules for `query.` keys, but all three MUST leave out these eight, even if a
Flow Element accepts or publishes them:

- `query.signature`
- `query.signature-input`
- `query.signature-agent`
- `query.host`
- `query.protocol`
- `query.request-method`
- `query.request-path`
- `query.request-query`

Matching is case-insensitive and on the whole key, so `header.host` for example
is unaffected.

A service with the [trust forwarded
Evidence](../pipeline-elements/agent-signature-element.md#trusting-forwarded-evidence)
option on takes these names to be the request as a front server received it, and
that is all the front server sends under them.

The list is only for those three. Other Flow Elements can still accept one of
the eight for their own use (a `host` parameter, say) and they get it from their
own Pipeline as normal.

The Cloud Request Engine MUST also leave out `header.request-method`, matched
the same way, as it sends values without the prefix and `request-method` always
has to be the method of the request line, i.e. from `server.request-method`. The
other two never put a header in place of that value. Usage sharing keeps the
prefix, and the JavaScript Builder only passes on `query.` keys.

### Vary header

For every Flow Element in the Pipeline that accepts Evidence, the Vary header
MUST name:

- Every header in its published list.
- Headers its page wants in Vary that aren't in the published list.
- If it uses a filter function, every other header that can change its result,
  unless its page leaves that header out.

There is no way to get the last two from the list or the function, so the Flow
Element MUST provide those header names itself, alongside its published list if
it has one. This applies even if the request didn't have the header, so that
caches also revalidate when one turns up that wasn't there before.

A header goes in Vary if any one of the Flow Elements that accept it has it
there.

The Pipeline MUST give web integrations both the accepted Evidence of its Flow
Elements (for cache keys and the ETag) and the header names for Vary.

## Usage

This feature is used to enable or assist with other features.

- [caching](caching.md) - cache keys will be generated based on the values of
  the Evidence keys that the Engine accepts.
- [web integration](web-integration.md#populating-evidence) - Relevant data
  from a web request is automatically added to Evidence.
