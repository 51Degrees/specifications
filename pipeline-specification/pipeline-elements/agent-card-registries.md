# Agent card registries

## Overview

The [Agent Signature Element](agent-signature-element.md) can be configured with
one or more registries of agent cards. A registry is a plain text document with
one card address per line, where `#` starts a comment and blank lines are
skipped. Each listed address MUST pass the same [address
checks](agent-signature-element.md#obtaining-the-key) as every other address
that the Element fetches, and a line that fails them is dropped.

Each card is indexed by its `jwks_uri`. When a signature of type `directory` or
`jwks_uri` resolves to a key address that matches an indexed card, the [card
Properties](agent-signature-element.md#element-data) are populated from that
card. Nothing else is.

See the element's page for [how to configure
them](agent-signature-element.md#configuration-options), [when they are first
read](agent-signature-element.md#start-up-activity), and [which cards are
rejected](agent-signature-element.md#the-agent-card-and-registries). A card never
changes the status of a signature.

Cards fetched for a member of type `cimd` are not part of this. They are kept
with their keys in the key directory cache, for the cache lifetime.

## Reading a registry

A registry and its cards are read together, but the registry and every card in it
each get a fetch timeout of their own. How this works will depend on the language:

- If the language can read the registries in the background, a request only
  waits for its card within the first fetch timeout of the read, and never past
  its own wait budget. The read carries on to the end of the list. It only stops
  early if a fetch is still running after its time limit, and then logs the
  cards that are left. An implementation MAY allow the fetch one more second to
  close first. The fetch has still failed then, and the read still stops. The
  read MUST NOT use up any of the Element's slots for key directory fetches.
- If a fetch can only run while a request waits on it, the timeout counts the
  time that requests have waited on that registry or card. If requests don't
  wait at all (a wait budget of 0) then it is part of the time between two
  requests.

Cards that can't be read are logged in the [same
way](agent-signature-element.md#algorithms) as key directories, but with a count
of their own. Each read also ends with one warning that has the number of them,
if any. Once the Element is disposed, this is only logged at debug level and
does not count towards the fixed number.

## Reading the registries again

The registry draft does not say how long a registry or card can be kept, so we
have gone with one hour. For each registry on its own:

- It MUST be read again, with every card it lists, once one hour has passed
  since its last fetch ended. Failed fetches count too, and a card that could
  not be fetched is not retried before then.
- A card expires one hour after its own fetch ended. As a read can take longer
  than that, a card can expire before the read that fetched it has finished, and
  it MUST NOT be used from then on.
- The next read is triggered by a signature that resolves to a key address that
  a card could match, i.e. one of a member of type `directory` or `jwks_uri`. It
  MUST NOT start by itself. Signatures that stop before step 8 of the
  [process](agent-signature-element.md#process) do not resolve one.
- One registry MUST NOT have two reads running at once. If a read takes more
  than an hour it still goes on to the end of the list, and the next one is
  triggered as above after it has ended.

## Which card is used

While a read is running, use each card as soon as the read has it. Until then
use the one from the previous read if it has not expired, without waiting. If no
registry has a card to use, the request waits as it does in the first read.

In languages that only fetch while a request waits, the request waits on the
read within its wait budget. This also applies if its card was fetched earlier
in the read but has expired by now. If the read still has no card for it, fall
back to the one from the previous read (unless expired).

After a read only the cards it gave are used. Cards that are no longer listed or
could not be fetched are discarded. If the registry itself could not be fetched
then it has no cards until it is read again.

The draft does not cover two cards with the same `jwks_uri`. We take the first
one listed in the registry, or during a read the first of the cards it has so
far. If the cards are in different registries then it is the first registry in
the configured order that has an unexpired card.

To avoid long reads, operators can configure a registry that lists fewer cards
or use a language that reads in the background.

## Test cases

Every implementation SHOULD test these cases. Times are from the end of the last
fetch of the registry, and every card is within its hour unless the case says
otherwise:

| Case | Expected |
| ---- | -------- |
| No signature arrives for three hours | Nothing is fetched |
| A signature of type `directory` after 59 minutes | Nothing is fetched, and its card is used |
| A signature of type `directory` or `jwks_uri` after 60 minutes, with no read running | The registry and each card it lists are fetched once |
| Only a signature of type `cimd`, or with an inline directory, after 60 minutes | The registry is not fetched |
| Only a signature that has expired, after 60 minutes | The registry is not fetched |
| 10 signatures at once after 60 minutes | The registry is fetched once |
| Two registries, and one was last fetched 60 minutes ago and the other 30 | Only the first is read again |
| A signature during the second read, before its card is fetched | The card of the first read is used, with no wait where the language reads in the background |
| The same, where the card of the first read was fetched more than 60 minutes ago | That card is not used, and the request waits as it does in the first read |
| A signature during the second read, after its card is fetched with a new `client_name` | The new name is used |
| Two cards with the same `jwks_uri`, and only the later one is fetched so far | The later one is used |
| The same two cards, once the read has ended | The first one listed is used |
| Two registries have a card with the same `jwks_uri`, and the first is read again but has no card for it in its hour | The card of the second registry is used, with no wait where the language reads in the background. In a language that fetches only while a request waits, the first registry's card is used where the read gives it within the wait budget |
| The first read is still running after 60 minutes | It goes on to the last card, and no second read starts. The next signature that could match a card starts one once the first read has ended |
| A card turns 60 minutes old while the read that fetched it is still running | It is no longer used, and the card Properties have no value until the next read has fetched it |
| On a quiet site, one signature arrives every two hours | Each one starts a read where the one before has ended, and the request waits for its card as it does in the first read. Where the card has not come by then, the card Properties have no value |
| In a language that fetches only while a request waits, the read is still running and the card it fetched is more than 60 minutes old | The card is not used. The request waits within its wait budget, which moves the read on, and the card Properties have no value until the next read has fetched the card |
| A card is no longer listed | It is used until the second read ends or its hour is over, whichever comes first, and then the card Properties have no value |
| A card cannot be fetched in the second read | The same, and it is tried again only when the registry is next read |
| The registry cannot be fetched in the second read | Its cards in their hour are used until that fetch has failed, and then the card Properties have no value. The registry is tried again after 60 minutes |
| A card of type `cimd` after 60 minutes, with a cache lifetime of 24 hours | The card is not fetched again |
