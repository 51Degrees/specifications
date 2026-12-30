# Usage sharing

Users of the Pipeline API have the option to share data about their
usage of the system.

This process is very important to engine providers and users as it is
used to help improve the accuracy of products.

For example, the 51Degrees Device Detection product relies on usage data
from customers to give a good view of what user-agents, client-hints, etc
are active in the real world. This is a constantly evolving picture, so
good quality data is essential.

Data is shared in XML format, with multiple process requests aggregated
to produce each payload.

Shared data includes details such as:

- Evidence values, apart from
  [what is never shared](../pipeline-elements/usage-sharing-element.md#what-is-never-shared).
- Pipeline configuration.
- OS, programming language, and API versions, including the names and versions of
  the 51Degrees packages in use.

Not all of this is in every record. Some values stay the same once they are
known, e.g. the OS, the Flow Elements in the Pipeline, and the packages with
their versions. These are the [invariant
values](../pipeline-elements/usage-sharing-element.md#invariant-values). They are
sent with the first record and after that only about once an hour, not with every
record. If one of them wasn't known in time, e.g. the address of the server, then
they are all sent once more when it is.

Every record has a [process
identifier](../pipeline-elements/usage-sharing-element.md#process-identifier).
It is the same in all the records from one usage sharing element, so records
without the invariant values can be matched with the ones that have them.

For more technical details, see the
[share usage element](../pipeline-elements/usage-sharing-element.md).
