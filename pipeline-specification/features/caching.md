# Caching

## Overview

Aspect Engines MAY support the addition of a cache.
This is intended to improve performance when the Engine receives a process
request containing Evidence values that are sufficiently similar to a previous request.

As with any caching strategy, the implications for memory use and
performance will need to be investigated by profiling in the target environment.
Such concerns are the responsibility of the end
user of the Pipeline API, rather than the implementor of the API.
However, the implementor MUST ensure that there are tests to demonstrate that
the caching system can provide some benefit in the limited scope of the
testing environment.

In practice, we have found that the primary use-case for caching is the
[Cloud Request Engine](../pipeline-elements/cloud-request-engine.md).
This works well when cloud requests are being made for one product.
(For example, Device Detection.) However, it becomes significantly less
effective when the cloud request is being made for multiple products.
At present, there are no plans to address this as most users only
query one product at once.

## Process flow

With a cache added, the logical execution of the process function within
the Engine will be something like this:

```pseudo-code
var result = null
var cacheKey = null

if(cache is enabled)
  cacheKey = createKey(getRelevantEvidence(flowData))
  result = cache.Get(cacheKey)
endif

if(result == null)
  result = doNormalProcessing()

  if(cache is enabled and result may be cached)
    cache.Add(cacheKey, result)
  endif
endif

flowData.Add(engineDataKey, result);
```

Results that must not be added are described in
[Values created for one request](#values-created-for-one-request).

Warning - don't take the pseudo code above as a template. Real production code
is likely to vary significantly from this in order to account for concurrency
concerns, error handling, other features, etc.

## Generation of keys

All Flow Elements MUST [advertize](advertize-accepted-evidence.md) the
Evidence keys that they make use of.
You will need to use this to build a list of the relevant Evidence keys
and values that are present in the Flow Data.

Engines that send Evidence to a remote server MUST build the key from the
accepted Evidence that they send. What the [Cloud Request
Engine](../pipeline-elements/cloud-request-engine.md#processing) leaves out of
its request is not relevant Evidence. If only part of a value is sent, e.g. for a
`referer`, then only that part is in the key.

Other considerations when creating keys:

- Cache keys MUST always be generated deterministically. This means
  that the order that Evidence values are considered must be the same each
  time. See the [Evidence](evidence.md#overview) page for details on the
  defined order of Evidence keys.

- Comparison of Evidence keys MUST be case-insensitive. For example,
  the following keys are considered the same:

  ```json
  "query.user-agent": "abc"
  ```

  ```json
  "query.User-Agent": "abc"
  ```

- Comparison of Evidence values MUST be case-sensitive.

## Cache implementation

The system SHOULD allow any cache conforming to a simple interface to be
used.

In general, it has been observed that third-party caches such as Guava tend
to be too slow for this scenario. Instead, the reference implementations use
a custom sharded LRU cache. This ensures that memory use is always well-defined
and that the cache can cope with concurrent requests reasonably well. Most
importantly, it can be kept simple enough to be extremely performant.

Configuration options:

| Name        | Default             | Description                                                           |
|-------------|---------------------|-----------------------------------------------------------------------|
| Size        | 1000                | Number of items stored in the cache before it starts evicting things. |
| Concurrency | Number of CPU cores | Number of shards in the cache.                                        |

[This article](https://medium.com/@yewang2018/lru-cache-design-8257850a69fe)
describes the internals of such a cache. You can also review the
[Java](https://github.com/51Degrees/51degrees-java/blob/main/pipeline/pipeline.caching/src/main/java/fiftyone/caching/LruCacheBase.java)
, [.NET](https://github.com/51Degrees/51degrees-dotnet/blob/main/caching/Caching/LruCacheBase.cs)
and [C](https://github.com/51Degrees/51degrees-cxx/blob/main/src/common/cache.c)
reference implementations.

A cache MAY also keep its entries on disk, as [disk cache](disk-cache.md) says.

## Data lifetime and concurrency issues

The cache stores the instance of Aspect Data that was generated based
on the Evidence values in the key.

Where [resource cleanup](resource-cleanup.md) is needed, the lifetime
of such data objects is usually tied to the Flow Data that is generated
for that request.

However, cached Aspect Data instances can persist long after the original
Flow Data that resulted in their creation is gone.

Consequently, if the Aspect Data produced by an Engine requires
cleanup, then that Engine MUST NOT allow a cache to be added.

In addition, this functionality can result in a scenario where a single
instance is accessed by multiple threads simultaneously.
If access to the properties of an Aspect Data implementation cannot be
guaranteed to be thread-safe, then the corresponding Engine MUST NOT
allow a cache to be added.

An Engine whose Element Data another Flow Element also writes MUST NOT use a
cache that gives one instance to more than one request, because the other Flow
Element would write into an instance that other requests are reading, as
[thread safety](thread-safety.md#aspect-data) describes. A cache that stores a
copy of the instance and gives each request a copy of its own MAY be used. Such a
cache MUST say that it does so, in a way that the Engine can read. A cache that
does not say so counts as one that gives one instance to more than one request.

A Flow Element that writes into the Element Data of a Flow Element with another
Element Data key MUST declare the keys it writes. They do not change once the
Pipeline is built. The declaration is what these checks read:

- When a Pipeline is built, it MUST NOT build where a Flow Element in it, at any
  depth of parallel groups, writes into the Element Data of an Engine that has a
  cache of the first kind. A cache that the Engine ignores does not count.
- Once the Pipeline is built, an Engine in it whose Element Data another Flow
  Element writes MUST refuse such a cache with an error. That holds for a
  [Cloud Aspect Engine](../pipeline-elements/cloud-aspect-engine.md#configuration-options)
  too, which ignores a cache at any other time.
- Where an implementation cannot hold a Flow Element to the keys it declared,
  the Engine MUST check again each time it is about to use its cache, and MUST
  NOT use it where the check fails.

A Pipeline MUST apply these checks however it is built or configured.

Design note - There are various routes that could potentially be explored
to allow caches to still work in the scenarios described above. (Creating
a duplicate of the instance, reference counting to ensure cleanup happens,
etc.) 51Degrees has decided not to pursue these at present, so the caches that
the packages supply do none of this. A caller can supply a cache of its own that
gives each request a copy, where the rules above allow one.

## Values created for one request

Some results hold a value created for the one request that asked for it,
which a later request with the same Evidence must not receive. A
[51Did](../../did-specification/README.md) is one. The cloud service creates
a new 51Did for every request, so two requests with identical Evidence
receive different 51Dids.

A cache MUST NOT store a result that holds such a value, and MUST NOT serve
one that it finds. For the
[Cloud Request Engine](../pipeline-elements/cloud-request-engine.md), a
response whose JSON has a top-level member named `fodid`, in any case, is
neither stored in nor served from the cache, and the request goes to the
cloud service instead.

A redeemed [Human Confidence](human-confidence.md) Value is another such
value, because a sealed result redeems once. For the Cloud Request Engine, a
request whose Evidence holds `query.humanconfidence` with a value that is not
empty or only white space is neither stored in nor served from the cache, and
the request goes to the cloud service instead. A response that holds, in any
element, a `humanconfidence` other than `High`, `Medium`, or `Low`, or a
[JavaScript Property](properties.md#the-javascript-type) of the
`browserderived` Element that is not empty, carries a sealed result, and is
neither stored in nor served from the cache. A Property of `browserderived`
is a JavaScript Property where the response lists it in
`javascriptProperties`, as `browserderived.` followed by its name, the
whole entry matched in any letter case, or where the Cloud Request
Engine's accessible Properties give it the javascript type, its name again
matched in any letter case. Where the
accessible Properties list no type for it and the response has no
`javascriptProperties`, any Property of `browserderived` that is not empty
counts as one.
A sealed result is time-limited and redeems once, so a cached copy would
serve a sealed result that has expired or been redeemed.

A request also carries values made for the one request in its Evidence. For
the Cloud Request Engine, a request whose Evidence holds `session-id`,
`sequence`, `ja4`, or `h2`, under any prefix and in any case, is neither
stored in nor served from the cache, because the result it asks for is made
for that one request.

Every other response is cached as before.
