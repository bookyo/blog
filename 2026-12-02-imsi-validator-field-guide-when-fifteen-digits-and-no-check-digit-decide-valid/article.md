---
title: "Fifteen Digits, No Check Digit: What an IMSI Validator Proves"
---

A validator told me an IMSI was valid. I trusted that for about a year, until I typed 310999999999999 on purpose — a number I made up at the keyboard — and it came back clean. The IMSI is fifteen digits, not one of them is a checksum, and yet its green check mark looks exactly like the one you get for a credit card.

## Three fields, and one of them is not fixed width

An IMSI reads left to right in three parts. The first three digits are the MCC, a country code drawn from a registry the tool fills with 212 entries. The next two or three digits are the MNC, which names the network. The remaining digits are the MSIN, the subscriber's slot inside that network.

The standard permits a total length between 6 and 15 digits. The tool requires exactly 15, which is the near-universal real-world case and also the first place a valid identifier can fail: for example, a shorter national assignment returns `IMSI must be exactly 15 digits (found 14)`.

Two things decide the answer, and neither is arithmetic. The split offset decides where the MNC ends. The lookup table decides whether the pieces resolve. Each real defect below comes from one of those two, while the digit content itself passes untouched — for instance, MCC: 460, MNC: 00, MSIN: 1234567890 is accepted without a single character being re-examined.

## The case that works: 460-00 on China Mobile

A clean input is worth reading once before you break it. Feed 460001234567890 into the [IMSI validator](https://elysiatools.com/en/tools/imsi-validator) and the output splits it into MCC: 460, MNC: 00, MSIN: 1234567890. The carrier table holds a 460 block with 19 entries, and MNC 00 resolves to China Mobile.

The output shows a small JSON record with a boolean and a list of errors. Here the errors array is empty, country resolves to China, carrier resolves to China Mobile, and valid comes back true. Nothing in that path performs a checksum, because there is no checksum to perform — a detail that matters more with each case below.

## The case that breaks: a 3-digit MNC shifts the split

Now take 310260123456789, a genuine T-Mobile US assignment. The public registry defines 310-260, so the MNC is three digits wide. The tool reads two, so MNC becomes 26 and the MSIN becomes 0123456789, a value that begins with the last digit of the network code.

The carrier name comes out right by accident, since 310-26 is another T-Mobile range. The subscriber part is off by one digit, and it is the field you would use to join against a subscriber record. A two-digit assumption does not fail loudly on a three-digit world; it fails quietly, one digit to the left.

## The case that lies: 310-410 is not T-Mobile

One digit of difference changes the answer completely. The number 310410123456789 is an AT&T Mobility assignment in the public registry, yet the tool reads MNC 41 and reports T-Mobile. The reason sits in the table's shape, not in its data.

MCC 310 maps its two-digit space to carriers in blocks: 00 through 25 go to AT&T, 26 through 99 go to T-Mobile. That is 26 slots for one carrier and 74 for the other, so most inputs inherit a block label instead of a match. A prefix table proves things about prefixes, and it should be read as nothing more.

## The case that passes: a number I invented

Try 310999999999999. MNC 99 resolves to T-Mobile, MSIN 9999999999 is well formed, and the answer is valid true with zero errors. I measured the rate instead of guessing it: across 20,000 random fifteen-digit strings, 37 passed on their own, and when the leading three digits were drawn from the tool's own MCC list, 206 passed.

That lands near 1 in 97 for a number no SIM ever carried. A check with that base rate is still useful, because the alternative is no check at all. It proves nothing about the subscriber, and that difference is the whole article.

## The case that fails: a real subscriber in India

Run 404451234567890, which belongs to a Bharti Airtel block in India, and the result is valid false with `Unknown MNC: 45 for MCC: 404`. Nothing is wrong with that IMSI. The carrier table covers 17 of the 212 MCCs in the tool's own country list, which is 8 percent of the registry it knows about.

Coverage, not corruption, produces that error. The distinction matters when the false negative lands in a normalisation job: a real subscriber gets rejected at the gate, and the log says the number is unknown, not the table incomplete.

## No checksum, so valid is a shape claim

Here the IMSI separates from its neighbours. A payment card number ends in a Luhn digit, and an IMEI does as well, so a single mistyped key breaks the arithmetic and the value dies at the door. The IMSI carries no such digit, and the tool's own source states the consequence plainly: "IMSI does not use a Luhn checksum."

Remove the arithmetic and you remove the cheapest error catcher available. What remains is a length gate plus a prefix lookup, which is a legitimate design for a formatting tool and a misleading one for an identity check. The same fifteen digits would survive a transposition of any two keys in the MSIN.

## Where the check earns its place

Treat the output as a shape gate, not an identity proof. Build it into the request handler before the row reaches your subscriber table, so a fourteen-digit paste fails there instead of inside a batch job at midnight, and read the country field as a free hint. Reach for [the IMSI validator](https://elysiatools.com/en/tools/imsi-validator) when the job is cleanup, and for the network when the job is proof.

Cut the plaintext out of your logs. The MSIN follows a person across networks for as long as the subscription lives, which is the reason interception hardware targets it, and a debug log that prints it is a debug log that outlives its purpose. Explore more tools at [elysiatools.com](https://elysiatools.com/en/tools).

For a year I read valid true as a green light, and I was reading the wrong field. The check tells you the number is shaped like an IMSI. Whether the subscriber exists is a question only the network can answer, and the point is this: keep the gate, drop the assumption.
