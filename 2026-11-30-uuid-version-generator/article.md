---
title: Six UUID Versions. One Hex Digit Decides What You Leak.
---

I generated six UUID v7 values in one loop and sorted them. The list came back shuffled. Each ID carries a 48-bit Unix-millisecond timestamp in its first 12 hex characters, so they sort by creation time at the scale of a millisecond — but inside one millisecond the remaining 74 random bits decide the order instead. A v7 sorts one row per millisecond. Put ten rows in the same millisecond and the sort is a coin toss.

## The thirteenth hex character is a version number, and it is binding

Count the hexadecimal characters of a dashed UUID from one. Characters one through eight form the first group, nine through twelve the second, thirteen through sixteen the third. Character thirteen, the first digit of the third group, is the version. Character seventeen, the first digit of the fourth group, carries the variant.

Two positions cost six bits: 4 for the version, 2 for the variant. Together they govern what the other 122 mean. According to the standard, a reader is entitled to act on that digit, which is why a wrong value is a defect and not a quirk.

<ul><li>Version — 4 bits at hex position 13. Values 1 through 8 are defined; 0 marks the nil UUID.</li><li>Variant — 2 bits at hex position 17. The top two bits read "10" for the RFC 9562 variant.</li><li>Payload — the remaining 122 bits, whose layout the version digit assigns.</li></ul>

Six versions appear in the generator's version selector: v1, v4, v5, v6, v7 and v8. The default is v7, not v4. That default makes a claim about your workload, and it is worth checking against the table in front of you.

## v4 spends 122 bits on nothing, and that is the feature

v4 fills the payload with 122 random bits from the system CSPRNG. Two facts follow, and the second one changes how you should read the ID.

<ul><li>The space holds 2^122 values — 5.3 × 10^36 of them. A 50 percent chance of a single collision arrives near 2^61 births, which is 2.3 × 10^18 IDs.</li><li>At a billion IDs per second, exhausting that space takes 1.7 × 10^20 years. The universe is roughly 1.4 × 10^10 years old.</li></ul>

A v4 removes the clock, the host and the name from the payload. When one shows up in a URL, a log line or a support ticket, the reader learns only that the row exists. For example, a v4 in a public bug report dates nothing and identifies no machine. That silence is the whole product.

What you pay for it is order. A v4 cannot sort, cannot be regenerated, and cannot be derived from anything. The ID is a fact you must store, not a fact you can compute.

## v7 buys sort order with 48 bits of clock

Strip the version and variant and v7 leaves 74 bits — but the first 48 are not random at all. They are a big-endian Unix millisecond counter, which is why the value sorts, and why the value dates your rows.

RFC 9562 ships a test vector, and decoding it shows the mechanism in one line: <code>017f22e2-79b0-7cc3-98c4-dc0c0c07398f</code>. Read the leading twelve hex characters as an integer and you get 1645557742000, which is 2022-02-22T19:22:22Z — a deliberately symmetric instant. A table that orders by this column returns rows in creation order without a second index on a timestamp field. That single property is why so many teams have replaced auto-increment keys with v7.

It also hands an outsider a clock. Post a v7 in a public issue tracker and the reader learns when that row was created, to the millisecond, with no query and no permission.

## My v7 list came back out of order

The test took four lines. Generate six values in a loop, sort the list, compare it to generation order. The first value I made was <code>01a229e3-bf8f-7515-aead-e916f3061a7c</code>; the lexicographically smallest was <code>01a229e3-bf8f-70b1-96fd-8071fa82b749</code>. The first twelve characters match, so both carry the same timestamp, and the random tail forced the later row first.

The ladder runs in three steps: 1 row per millisecond, 10 rows inside one millisecond, and 1,000 rows spread across a second. In the common case v7 sorts. In the crowded case the 74 random bits decide, and the order is whatever the CSPRNG returned. In the third case the time prefix dominates again, and the sort recovers.

So v7 gives you time-prefixed identifiers, not monotonic ones. Strict monotonicity needs a counter in the random field. RFC 9562 permits that method and names it "monotonicity", and a library that implements it will return increasing values inside a millisecond. I measured my result on one machine with one library and did not exercise a counter-based implementation, so I can show you that the failure exists, not how often your stack hits it.

## v1 still hands out a node address

v1 predates the sortable versions by decades and packs a different payload into the same 128 bits.

<ul><li>A 60-bit Gregorian timestamp in 100-nanosecond units, counted from 1582-10-15, not 1970-01-01. That gap is 141,427 days, or 12,219,292,800,000 milliseconds.</li><li>A 14-bit clock sequence, which keeps two generators on one host from colliding.</li><li>A 48-bit node, designed to hold a MAC address — and on some systems it still does.</li></ul>

The 60-bit counter lasts 2^60 × 100 nanoseconds, or 3,653 years, so it runs dry around the year 5235. That is a curiosity, not a risk.

On this Mac the node the generator reported came out as <code>e225dc6a80d1</code>. The first octet is 0xe2, which sets the locally-administered bit and clears the group bit — a randomized per-host value, not a burned-in network card address. In that case the leak is a stable machine identifier, and whether it is your real hardware address depends on the operating system and the library. That gap between what the spec promises and what the host reports is the one I observed, and it is why the check matters.

And v1 breaks the sort. Its timestamp is split across the first three groups with the low-order bits first, so lexicographic order and chronological order disagree the moment the low counter carries.

## v5 turns the collision into the contract

v5 is the only version here that is a function, not a sample. It hashes the namespace bytes followed by the name bytes with SHA-1, keeps the first 122 bits, and stamps version 5 and the RFC variant on top.

I recomputed the documented example independently. The DNS namespace <code>6ba7b810-9dad-11d1-80b4-00c04fd430c8</code> followed by the name <code>example.com</code> hashes to <code>cfbff0d1-9375-5685-968c-48ce8b15ae17</code>. Run it again next year on another machine and you get the same string. That determinism is the point: a re-import cannot create duplicates, because the ID for a given name was fixed before the import ran.

Four namespaces ship in the standard: DNS, URL, OID and X.500 — <code>6ba7b810</code>, <code>6ba7b811</code>, <code>6ba7b812</code> and <code>6ba7b814</code>. There is no <code>6ba7b813</code>. The numbering leaves a hole, and anyone building a lookup table from the RFC text will meet it.

Where v5 breaks is exactly where it succeeds. Anyone who can guess your names can mint your IDs, and a name like <code>invoice-1001</code> is not a secret. For instance, a public list of order numbers hands an attacker the full set of primary keys. For example, a v5 built over an incrementing invoice name is a sequence anyone can regenerate. SHA-1 over a short, predictable string is a fingerprint, not a password hash.

## v6 and v8 answer two different complaints

v6 is v1 with the timestamp fields reshuffled so the high-order bits come first. Same 60-bit Gregorian counter, same node, different geometry — and the reordering fixes the sort. In my six-value test the v6 list came back in generation order: 6 values in, 6 values out, no reordering. That is the property v1 lacks. RFC 9562 published that reordering in 2024, roughly four decades after the layout it repairs.

v8 is what the standard calls "custom": version nibble 8, RFC variant, and 122 bits that mean whatever you and your other services agree they mean. This tool fills them with CSPRNG bytes, which produces a random-looking value that is standards-shaped and semantically empty. Reach for v8 when your wire format needs information in a place the standard does not put it, and treat the result as an internal contract, not a public identifier. That edge case is rare, and it is the only one the standard leaves open.

## Decode the string before you trust it

Structural validation is cheap, and it proves less than it looks. A 36-character string with dashes at 8-4-4-4-12 and hex in all other positions passes a format check whether or not its version digit tells the truth about its payload.

Decode mode clarifies the payload data in five seconds. It reports the version, the variant, the hex without dashes, and — for v1, v6 and v7 — the embedded timestamp as a UTC instant. Paste a v7 whose clock reads 1997 and you have caught a fabricated or converted value. Paste a v1 and you learn which host minted it, which is either an audit trail or an incident report. The decoded data settles cases like those faster than any guess about where an ID came from.

The tool also refuses to run v5 without a name. That refusal is correct: a namespaced hash with nothing to hash has nothing to return.

Generate and decode at [Elysia Tools](https://elysiatools.com/en/tools/uuid-version-generator). If you only need v1, v4 or v5, the older [UUID Generator](https://elysiatools.com/en/tools/uuid-generator) is a narrower surface. If you are auditing values that already exist, the [UUID Validator](https://elysiatools.com/en/tools/uuid-validator) reads version and variant without generating anything. The Development category these live in is at [elysiatools.com](https://elysiatools.com/en/categories/development).

In short, the version digit is a specification, not a preference. I opened with v7 and will retract it as a default: if rows belong to users and creation time is sensitive, v4 is still correct. If rows arrive in bulk and you read them back in order, v7 earns its leak. If the same input must always produce the same ID, only v5 will do. Which of those three is your table — and did you choose the version, or did your library?
