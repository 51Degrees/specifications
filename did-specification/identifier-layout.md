# Identifier layout

This page defines the byte structure of a 51Did, so that a reader can see
exactly what an identifier holds and an implementer can write a package that
reads it. The three levels the fields belong to, the 51Did, the Envelope and
the Match Key, are defined in the [section introduction](README.md).

Every multi-byte integer is unsigned and little endian.

## Envelope

A 51Did is carried in a signed
[OWID](https://github.com/SWAN-community/owid) Envelope. The remote server
issues version 3. Versions 1 and 2 differ only in how the date is encoded,
version 1 holding hours in two bytes and versions 2 and 3 holding minutes in
four.

| **Offset**    | **Length** | **Field**                                                                                  |
|---------------|------------|--------------------------------------------------------------------------------------------|
| 0             | 1          | Version, 3 as issued.                                                                       |
| 1             | variable   | Creator domain, ASCII text ending in a zero byte, at most 253 characters before that byte.  |
| after domain  | 4          | Date, minutes since 2020-01-01T00:00:00Z.                                                   |
| after date    | 4          | Payload length in bytes.                                                                    |
| after length  | variable   | Payload, the 51Did fields defined below.                                                    |
| after payload | 64         | Signature over the preceding bytes, ECDSA on the P-256 curve with SHA-256, r followed by s. |

The date and the signature change on every call, which is why two envelopes
for the same inputs are not equal, and why comparison is done on the Match
Key instead.

The date is the minute the issuer made the Envelope. An issuer MUST state
that moment to the minute and MUST NOT round it to a coarser unit such as
the day. A receiver reads how old an identifier is from this field, and it
is one of the few checks a receiver can make without calling anyone, so a
field that only moves at midnight makes every identifier issued that day
look equally fresh and hides a replay made hours after the original. The
cloud service stated midnight in releases up to and including 4.4.33, so
identifiers those releases issued carry a date up to a day earlier than the
moment they were made, and a receiver judging age on such an identifier MUST
allow for that.

The Envelope is signed, so a 51Did package MUST create instances only by
reading bytes that are already a complete Envelope. A caller cannot assemble
one, because an unsigned identifier would be indistinguishable from a signed
one further down the chain. Reading an identifier is not the same as
verifying it, and a package MUST keep the two answers separate.

An Envelope is exchanged as base64
([RFC 4648](https://www.rfc-editor.org/rfc/rfc4648)). The remote server
issues the standard alphabet with padding, and a page that puts an identifier
in a link uses the URL-safe alphabet, so a package accepts both on the way in.

A package MUST ignore white space before and after the text, so that a value
read from a file, or from a header with a trailing line break, reads as the
clean value does. White space is any character with the Unicode White_Space
property. A package MUST refuse a text with any other character outside the
alphabet, white space inside the text included, as
[RFC 4648 section 3.3](https://www.rfc-editor.org/rfc/rfc4648#section-3.3)
requires when the referring specification says nothing else. The issuer never
writes white space inside an identifier, so white space there is a sign of
damage, for example a `+` turned into a space by a form decoder, and skipping
it would read bytes other than the ones issued.

A text MUST use one alphabet. The two differ only in the characters for the
values 62 and 63, being `+` and `/` in the standard alphabet and `-` and `_` in the
URL-safe one, so a package MUST refuse a text holding a character from each
pair, such as both `+` and `-`. Base64 libraries write one alphabet or the
other and never a mix, and most of their decoders refuse a mixed text, so a
mixed text is a sign of damage, for example a value converted only in part.
A package that reads `-` as `+` and `_` as `/` before decoding MUST make this
check first, because that mapping hides the mix.
[RFC 4648 section 5](https://www.rfc-editor.org/rfc/rfc4648#section-5) says
the same, that the URL-safe encoding "should not be regarded as the same as
the "base64" encoding".

## Payload

The first five bytes are the same for every identifier type. Bits 6 and 7 of
the flags byte select the type, which determines the length and the meaning
of the Match Key that follows.

| **Offset** | **Length** | **Field**                                                           |
|------------|------------|----------------------------------------------------------------------|
| 0          | 1          | Flags.                                                               |
| 1          | 4          | License Id.                                                          |
| 5          | 32         | Match Key, a SHA-256, for the Probabilistic and Hashed Email types.  |
| 5          | 16         | Match Key, a GUID, for the Random type.                              |
| 37 or 21   | 1          | Terms, at the byte after the Match Key. See below.                   |

A payload MAY be longer than the fields above. Bytes after the Terms carry
a creator context section whose contents and lengths belong to the
remote server that issued the identifier. A package therefore applies a lower
bound to the payload length and never an upper one, and it exposes the same
four fields whatever follows them.

The Terms sits at the byte after the Match Key, so its offset follows from
the Type, being 37 where the Match Key is 32 bytes and 21 where it is 16. A
reader MUST take that offset from the Match Key length it read and never
from a constant, because a constant is right for one Type and silently
wrong for the other.

A reader MUST treat a payload with no byte after the Match Key as a Terms
of zero, which says the terms are not stated in the identifier.

Nothing in the payload says which field a byte belongs to, so a reader
takes the first byte after the Match Key as the Terms whatever wrote it.
An issuer writing a creator context section MUST therefore write the Terms
byte before it.

### License Id

The License Id is the raw value of the four bytes. On an identifier carrying
a creator context those bytes hold an encrypted value that only the issuer
can turn back into a licence, so the field identifies nothing outside
51Degrees, and two identifiers issued under one licence need not carry the
same value. It MUST NOT be used as a grouping or lookup key by a caller.

### Match Key

The Match Key is the stable, comparable part of the identifier. Two 51Dids
issued for the same inputs carry the same Match Key even though their
envelopes differ, so it is the value to use as a cache or de-duplication key,
and the value to compare when asking whether two identifiers stand for the
same thing.

#### Hashed Email match key

The Match Key of a Hashed Email identifier is the SHA-256 of these bytes, in
order:

1. The length of the salt in bytes, as one byte.
2. The salt.
3. The address part of the email, put in Unicode Normalization Form C and
   then lowercased, as UTF-8.

The length byte comes first so that no two pairs of email and salt give the
same bytes to hash, as they could if the salt were simply followed by the
email. The salt is at most 64 bytes, so its length always fits the one byte.

The address part is the `addr-spec` of the email read as a `mailbox` under
[RFC 5322 section 3.4](https://www.rfc-editor.org/rfc/rfc5322#section-3.4),
as defined below, being its `local-part`, then `@`, then its `domain`. The
local part and the domain are each taken as written, without the comments
and white space that RFC 5322 allows around them. A display name, the angle
brackets around the address and any comments are not part of the address
part, so `Tom <User@Example.COM>` and `user@example.com` give the same Match
Key. White space around the email, meaning the characters with the Unicode
`White_Space` property
([PropList.txt](https://www.unicode.org/Public/15.1.0/ucd/PropList.txt)),
is removed before the email is read as a `mailbox`, and every rule below
applies to what remains.

A local part that is a `quoted-string` is taken with its quote characters and
the `\` of each `quoted-pair`, although
[RFC 5322 section 3.2.4](https://www.rfc-editor.org/rfc/rfc5322#section-3.2.4)
says that neither is part of the string. So `"john"@example.com` and
`john@example.com` are different address parts and give different Match
Keys.

A `mailbox` here is one in the syntax of RFC 5322 section 3 without its
`obs-` rules, as
[RFC 6532 section 3.2](https://www.rfc-editor.org/rfc/rfc6532#section-3.2)
extends that syntax to allow UTF-8. RFC 6532 section 3.2 adds
`UTF8-non-ascii`, which
[RFC 6532 section 3.1](https://www.rfc-editor.org/rfc/rfc6532#section-3.1)
defines as any character outside ASCII written as UTF-8, to each of these
rules.

- `VCHAR =/ UTF8-non-ascii`, extending the printable characters of
  [RFC 5234 appendix B.1](https://www.rfc-editor.org/rfc/rfc5234#appendix-B.1),
  so the `\` of a `quoted-pair` may be followed by one.
- `ctext =/ UTF8-non-ascii`, extending the text of a comment in
  [RFC 5322 section 3.2.2](https://www.rfc-editor.org/rfc/rfc5322#section-3.2.2).
- `atext =/ UTF8-non-ascii`, extending the characters of an atom in
  [RFC 5322 section 3.2.3](https://www.rfc-editor.org/rfc/rfc5322#section-3.2.3),
  so a local part, a domain or a display name written without quotes may hold
  one.
- `qtext =/ UTF8-non-ascii`, extending the text of a quoted string in
  [RFC 5322 section 3.2.4](https://www.rfc-editor.org/rfc/rfc5322#section-3.2.4).
- `dtext =/ UTF8-non-ascii`, extending the text of a domain literal in
  [RFC 5322 section 3.4.1](https://www.rfc-editor.org/rfc/rfc5322#section-3.4.1).

RFC 6532 section 3.2 also extends `text`, which only a message body uses. So
`Üser@Exämple.com` is a `mailbox`, and the issuer accepts it.

The issuer MUST accept every such `mailbox`, except that it MAY refuse a
`mailbox` that holds any of the following.

- A line break, being the CR LF of folding white space.
- A `quoted-pair` of a space or a tab, being `\` followed by either.
- A display name that holds a `quoted-string` and any other word, such as
  `"Tom" Smith`.
- A `domain-literal`, being a domain written in `[` and `]`, that holds a
  character outside ASCII, such as `user@[Ü]`.
- U+FFFE, a code point that Unicode reserves for internal use and never
  assigns to a character.

The issuer MUST refuse every email that is not such a `mailbox`, and creates
no Hashed Email identifier from one it refuses. That includes an email that
uses the obsolete syntax of
[RFC 5322 section 4](https://www.rfc-editor.org/rfc/rfc5322#section-4),
being the `obs-` rules, such as `john . smith@example.com`, and an email that
is not one `mailbox`, such as `user name@example.com` or the list
`user@example.com, other@example.com`.

Normalization Form C is the one
[Unicode Standard Annex #15](https://www.unicode.org/reports/tr15/tr15-54.html)
defines, and it changes nothing in an email made only of ASCII. Lowercasing
replaces each character that has a simple lowercase mapping in field 13 of
[UnicodeData.txt](https://www.unicode.org/Public/15.1.0/ucd/UnicodeData.txt)
for Unicode 15.1 by that mapping, and leaves every other character as it is.
The one exception is U+0130 (LATIN CAPITAL LETTER I WITH DOT ABOVE), which is
left as it is although its mapping is U+0069. Unicode 15.0 has the same
mappings, and .NET's `String.ToLowerInvariant` lowercases in this way where
its ICU library implements Unicode 15.0 or 15.1.

For example, the salt `36 9C` and the email `Tom <User@Example.COM>` give the
bytes `02 36 9C` followed by the UTF-8 of `user@example.com`, and the Match
Key
`747e0f5f09ae03849ce0fc00c0579a2c8bf0b1a3146ca2e8f47c6b6e12e35287`.
The same salt and the email `"John"@Example.COM` give the bytes `02 36 9C`
followed by the UTF-8 of `"john"@example.com`, and the Match Key
`f9ce95a889a65380bfb6248846d13a6543898f94130990adc629c4fd8b14320e`.

The same salt and the email `Üser@Exämple.com` give the bytes `02 36 9C`
followed by the UTF-8 of `üser@exämple.com`, being
`C3 BC 73 65 72 40 65 78 C3 A4 6D 70 6C 65 2E 63 6F 6D`, and the Match Key
`55775e912df51d557b213ad416bbc6a8337cca7b7455c46212978485708d74cb`.
The key is the same whether `Ü` and `ä` are each written as one character
(U+00DC and U+00E4) or as `U` and `a` each followed by U+0308 (COMBINING
DIAERESIS), because Normalization Form C makes the two forms the same.
Lowercasing then replaces U+00DC by U+00FC and `E` by `e`, and leaves `ä` as
it is.

## Flags byte

| **Bits** | **Field**         | **Meaning**                                                                          |
|----------|-------------------|---------------------------------------------------------------------------------------|
| 0 to 2   | Usage             | The usage the identifier was created for. See below.                                  |
| 3        | Usage is indirect | Set when the Usage was worked out from another signal rather than stated by the caller. |
| 4 to 5   | Version           | Which layout the Payload follows. See below.                                          |
| 6 to 7   | Type              | The identifier type, which fixes the length of the Match Key.                         |

### Version

Bits 4 and 5 say which layout the Payload follows. The Envelope has a
version of its own at its first byte, and that one versions the Envelope.
This one versions the Payload, which is everything this page defines after
it.

| **Bits 4 to 5** | **Version** | **Meaning**                                     |
|-----------------|-------------|-------------------------------------------------|
| `00`            | 0           | The layout on this page.                        |
| `01`            | 1           | Not assigned.                                   |
| `10`            | 2           | Not assigned.                                   |
| `11`            | 3           | Not assigned, and the last this field can hold. |

The issuer MUST write the version of the layout it wrote. Today that is 0.

**A reader MUST refuse a Payload whose version it does not know.** It MUST
report it the way it reports a Payload it cannot read, naming the version
it found, and it MUST NOT read the fields as though the version were 0. A
later version exists precisely because a field moved, so reading it under
the old layout returns values that are wrong rather than absent, which is
worse than refusing.

Reading the version is therefore not optional. A version that nothing
checks protects nothing, because the first identifier carrying a new
layout would be misread by every package that ignored the field, which is
the outcome the version exists to prevent.

What the version does not protect is the meaning of a field that has not
moved. Redefining a row of the [Terms](#terms) table would move nothing,
so the version would stay 0, every reader would accept the payload and
every one of them would answer with the new meaning for an identifier
issued under the old one. Nothing in the format catches that, which is why
the rule against reusing or repointing an index is written as a MUST under
[Terms](#terms) rather than left to be inferred from this field.

The field holds four values and three of them are unassigned. Whoever
assigns version 3 has to say how the flags are extended beyond it, since
that value is the last this byte can express and a fifth layout needs a
further byte. That is a decision for then rather than now, and it is
possible only because a reader of version 0 refuses what it does not know
rather than guessing.

### Usage

The Usage decides where an identifier may go. One created for non-marketing
MUST NOT be passed to a demand source, and one created for standard or
personalized marketing may be passed only to a recipient that has accepted
the applicable terms.

The three usages are cumulative in the byte rather than exclusive, so every
marketing identifier also carries the non-marketing bit.

| **Bits 0 to 2** | **Usage**     | **Meaning**                                                                               |
|-----------------|---------------|---------------------------------------------------------------------------------------------|
| `000`           | Refused       | Not a usage. A reader MUST refuse the Payload, as set out below.                              |
| `001`           | Non-marketing | Created for use that is not marketing.                                                       |
| `011`           | Standard      | Standard marketing, being targeting unrelated to the person's browsing or interactions.      |
| `111`           | Personalized  | Personalized marketing, being targeting related to the person's browsing or interactions.    |

Because the values are cumulative, a reader MUST answer with the highest
usage granted, testing bit 2 first, then bit 1, then bit 0. A reader that
masks for the non-marketing bit alone reads every marketing identifier as
non-marketing, which is the wrong way round for a data protection decision.
This is why a package exposes a named Usage and does not expose the flags
byte, as set out in [Package surface](package-surface.md).

**A reader MUST refuse a Payload whose usage bits are all clear.** Every
usage the remote server accepts sets bit 0, and the server writes no flags
byte without one, so an identifier carrying `000` did not come from it and is
damaged or forged. A reader MUST report it the way it reports a Payload it
cannot read, and MUST NOT offer it as a fourth Usage. There is nothing a
caller could usefully do with such a value, since the only safe answer to it
is not to pass the identifier on, which is what a refusal already gives, and
a fourth value is one more case every caller has to remember to handle.

The names match the `id.usage` values the remote server accepts and reports,
being `non-marketing`, `standard` and `personalized`.

Bit 3 says how the Usage was arrived at. It is clear when the caller stated
the Usage directly, and set when the issuer worked the Usage out from some
other signal the caller sent. Today the only such signal is a consent string,
so today the bit is set only when the Usage was derived from one, but the
field records direct against indirect rather than consent strings as such,
and a later signal of another kind sets the same bit. Both are legitimate,
and the bit says nothing about which Usage the identifier carries.

The bit was first described as meaning a consent string specifically. It
has only ever been set in that case, so every identifier issued under the
earlier wording is described correctly by this one, and the change widens
the meaning without moving the field. That is why the Payload version is
unchanged, and it is not the kind of redefinition the
[Version](#version) section warns against, which is one that gives an
existing identifier a different answer.

### Terms

The Terms says which terms document the identifier was created under, so
that the terms travel with the identifier instead of alongside it.

The byte is an index into the table below and is not a version number. An
index is used so that a later document can live at any address, rather than
only at an address this specification could compose from a number.

| **Index** | **Document**                         | **Address**                 |
|-----------|--------------------------------------|-----------------------------|
| `0`       | Not stated in the identifier         | None                        |
| `1`       | Model Terms for Marketing, version 2 | `https://m4ow.uk/mtm/2.txt` |

This table is the whole of the definition. A new terms document is a new
index added here, and every package has to be released to know it, which is
the cost of a receiver being able to trust what it reads. An index MUST NOT
be reused or repointed once published, because an identifier issued under it
is meant to stay readable years later, and repointing an index rewrites what
a past identifier says it agreed to.

Every package MUST use these names for the values, cased the way that
language cases the members of an enumeration, so that two packages describe
one thing the same way.

| **Index**     | **Name**                  |
|---------------|---------------------------|
| `0`           | Not Stated                |
| `1`           | Model Terms For Marketing 2 |
| anything else | Unknown                   |

So .NET and Rust write `NotStated`, `ModelTermsForMarketing2` and
`Unknown`, whilst Java and Python write `NOT_STATED`,
`MODEL_TERMS_FOR_MARKETING_2` and `UNKNOWN`. Where a language already has
its own settled form for the Usage and the Type values, that form wins,
because the new members have to read as though they were always there.

The name carries the version of the document rather than leaving it to the
address alone, so that a reader of the code can see which document is meant
without following a link.

A package MUST answer with the address for an index it knows, and MUST NOT
fetch it. The receiver decides what to do with the address.

The index rather than the address is carried because an address is long, and
because a receiver has to know the exact document in force when the
identifier was made. An index that maps to one immutable document can be
checked years later, where an address whose contents can be edited cannot.

#### The Reserved type

The Reserved type has no defined Match Key length, so a reader takes every
byte after the header as the Match Key and no byte is left for the Terms.
An identifier of that type therefore reads as index 0, which is correct
under the rule above and needs no special handling. Whoever assigns that
type has to fix its Match Key length, and until they do a Reserved
identifier cannot carry Terms that a package could find.

#### An index a package does not know

A package will meet an index added after it was released, and it cannot
compose an address for one, since the address comes from the table rather
than from the number. It MUST answer with no address and MUST NOT build one
from the index.

A caller therefore cannot tell an index the package does not know from an
index of zero, because both answer with no address. That is deliberate,
since the two lead a caller to the same place, being that the identifier
does not tell them the terms and they have to look elsewhere. What must
never happen is a package composing an address for an index it does not
know, because that names a document it cannot know exists and a receiver
would record having accepted terms nobody wrote.

#### What zero does and does not mean

Zero does not mean the identifier is unrestricted. It means only that this
identifier does not carry the answer, so the answer has to come from
somewhere else, being the Terms Document Locator in an OpenRTB request or
whatever the surrounding protocol provides. **Carrying the Terms does not
remove the need to carry a Terms Document Locator where a protocol has
one.** Where both are present and they disagree, a receiver SHOULD treat the
identifier's own value as the one that describes the identifier, since it is
inside the signature and the accompanying data is not.

The Usage says where an identifier may go and the Terms says under which
document it was created. They answer different questions and a receiver
needs both.

#### What the issuer writes

| **Usage**                | **Terms written** |
|--------------------------|-------------------|
| Non-marketing            | `0`               |
| Standard marketing       | `1`               |
| Personalized marketing   | `1`               |

A non-marketing identifier carries zero because the Model Terms govern
marketing use and a non-marketing identifier is not created under them. It
is still barred from a demand source by its Usage, so zero here is not a
relaxation.

A marketing identifier carries the index of the document in force when it
was created, which today is `1`, being the Model Terms for Marketing
version 2. When a later document is published it gains an index and the
issuer writes that instead, and identifiers already issued keep saying what
they were created under.

The remote server MUST NOT issue a marketing identifier whose Terms is
zero, since a marketing identifier is always created under a document.

A terms document is agreed between parties, and each party is named by a
domain. 51Degrees is a party to the document that an identifier from its own
remote server was created under, and its name there is `51degrees.com`,
whichever host the server is reached at. So anyone who publishes or reads a
list of the parties to that document uses `51degrees.com`, and
`cloud.51degrees.com` has no entry of its own.

The Creator domain in the Envelope is a separate field. It is not the name to
look for in that list.

### Type

| **Bits 6 to 7** | **Type**      | **Match Key**             | **Meaning**                                         |
|-----------------|---------------|---------------------------|------------------------------------------------------|
| `00`            | Probabilistic | 32-byte SHA-256           | Derived from the device fingerprint and IP address.  |
| `01`            | Random        | 16-byte GUID              | Generated at random by the server.                   |
| `10`            | Hashed Email  | 32-byte SHA-256           | Derived from the caller-supplied email and salt.     |
| `11`            | Reserved      | Read as the bytes present | Not yet assigned.                                    |

A reader encountering the reserved type MUST NOT refuse the identifier, and
SHOULD unpack the header fields and expose the remaining payload bytes as
they are, so that an identifier of a type added later still reads.
