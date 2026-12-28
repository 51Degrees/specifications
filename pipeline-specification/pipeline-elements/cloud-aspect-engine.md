# Cloud Aspect Engine

A Cloud Aspect Engine is a type of Engine that works with the
[Cloud Request Engine](cloud-request-engine.md) to enable users
to refer processing of Evidence to a remote server.

See the link above for an overview of how these Engines work together.

At time of writing, there are 3 concrete Cloud Aspect Engine implementations:

- [Device Detection](../../device-detection-specification/pipeline-elements/device-detection-cloud.md)
- [Device Lookup (TAC and native key)](../../device-detection-specification/pipeline-elements/hardware-profile-lookup-cloud.md)
- [Location](https://github.com/51Degrees/51degrees-dotnet/blob/main/location/GeoLocation/Cloud/FlowElements/GeoLocationCloudEngine.cs)
  (Location is not yet included in this specification repository)

## Accepted Evidence

Cloud Aspect Engines do not use any Evidence values, they just consume
the output from the Cloud Request Engine.

## Element Data

The Element Data definition will be different for each Cloud Aspect Engine.
The key requirement is that the Element Data for a Cloud Aspect Engine MUST
be interface compatible with the Element Data for the equivalent on-premise
Engine.

For example, both cloud and on-premise Device Detection Engines in C#
produce an Element Data that implements the interface `IDeviceData`.

## Start-up activity

Cloud Aspect Engines do not intrinsically contain Property metadata, they
derive that from the Cloud Request Engine that precedes them in
the Pipeline.

Each Cloud Aspect Engine accesses that data to obtain Property metadata relating 
to the Properties that it populates.

The Cloud Request Engine normally resolves this information when it is
[built](cloud-request-engine.md#start-up-activity), so a Cloud Aspect Engine
built after it can read the accessible Properties and populate its Property
metadata at build time. A definitive configuration error (such as an invalid
Resource Key) fails the Pipeline build rather than surfacing on first use.

However, after a transient failure (for example the cloud temporarily
unreachable at build time) the Cloud Request Engine still builds and retries
discovery on first use. A Cloud Aspect Engine therefore MUST treat the Property
metadata as failable, lazily-completed data: it MUST tolerate the metadata
being temporarily absent and MUST NOT permanently cache an empty result
obtained before the Cloud Request Engine's discovery has completed.

A Cloud Request Engine built on a
[License Key](cloud-request-engine.md#license-key) alone resolves its
accessible Properties as one built on a Resource Key does (see
[Discovery under a License Key](cloud-request-engine.md#discovery-under-a-license-key)).
Where the Property metadata is empty, for example before discovery has
completed, a Cloud Aspect Engine MUST still work, reading the response JSON
and inferring the type of each value from the value itself, as it already
does, and anything that reads the metadata to decide what the Engine can
produce MUST tolerate finding nothing there.

Once the Cloud Request Engine's discovery has completed, a Resource Key can be
valid and still include no product that holds a particular Cloud Aspect
Engine's Properties. That is not a definitive configuration error, so the
Cloud Aspect Engine MUST NOT fail the Pipeline build. It builds with empty
Property metadata and MUST log the missing product once per Cloud Aspect
Engine instance, at warning level, naming its Data Key. It MUST NOT log the
missing product again on each response. This does not conflict with the rule
above against caching an empty result, because an empty product list before
discovery has completed is temporary, and after discovery it is final.

## Processing

The precise processing that occurs depends on the Aspect this
Engine relates to. In essence though, it simply needs to filter and
deserialize the raw JSON from the Cloud Request Engine:

1. Get the raw JSON from the Cloud Request Engine's Element Data, waiting on
   its [lazy property's](../features/thread-safety.md#lazy-properties) task if
   the response has not yet arrived. If the request failed, record the
   failure once, as the Cloud Request Engine's error, as its
   [processing](cloud-request-engine.md#processing) describes, and add no
   error of this Engine's own for it, neither recording one nor throwing one,
   as [exception handling](../features/exception-handling.md#lazy-properties)
   requires. That holds whether the Engine meets the failure through the
   task, or, in a package that cannot run a task in the background, finds the
   Cloud Request Engine's own error for the request already in this Flow
   Data's errors. The Engine then adds its Element Data holding no Property
   values, skips step 2 and returns without an error, so that each of its
   Properties is missing and a read of one gives the `CloudRequestFailed`
   reason that [properties](../features/properties.md#deciding-the-reason)
   describes. A Property that another Flow Element then writes, as the
   [Agent Signature Element](agent-signature-element.md#what-the-element-writes)
   writes `IsCrawler`, has the value that was written.
   Otherwise take the portion that relates to this Aspect by using the
   appropriate string Data Key. (For example, `device` for Device Detection)
2. Deserialize that portion of the raw JSON to construct the Element Data result.

Where the response JSON has no portion for the Engine's Data Key, the Cloud
Aspect Engine leaves the Element Data without values and raises no error.

The primary difficulty with this process is usually converting from the JSON
format to whatever structure is needed to support the
[Null Values](../features/properties.md#null-values) feature.

For example, in C#, this feature is implemented with the `AspectPropertyValue`
type. Each value in the JSON is a simple raw string/numeric/boolean value, so
there needs to be logic to:

1. Determine the generic `AspectPropertyValue` type that is needed.
2. Create an instance of that type.
3. Populate the instance with the value from the raw JSON.
4. If there is no value in the JSON, Look for a JSON Property with the same
   name suffixed with `nullreason`. Use this value to set the `NoValueMessage`
   on the instance.

## Configuration options

There are no specific configuration options for this Engine.

The [caching](../features/caching.md) feature will not work
with this Engine because it does not use any Evidence, hence there
is no key to use in the cache.
It is recommended that caching is applied to the Cloud Request Engine instead
(Though this also becomes problematic if more than one Cloud Aspect Engine
is involved)

A cache configured on a Cloud Aspect Engine is ignored. The Engine warns once
that the cache has no effect, and does not throw. The one exception is an Engine
whose Element Data another Flow Element in its Pipeline writes, as the
[Agent Signature Element](agent-signature-element.md#setting-iscrawler) writes
Device Detection's. Once that Pipeline is built, the Engine refuses with an
error a cache that
[caching](../features/caching.md#data-lifetime-and-concurrency-issues) does not
allow it.

Implementors MAY chose to restrict the available configuration options accordingly.
