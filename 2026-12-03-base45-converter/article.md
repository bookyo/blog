---
title: Base45 Is 12% Longer Than Base64. That's Why the QR Code Is Smaller.
---

Base45 makes a payload 12% longer and the QR code that carries it 23% smaller. Both numbers hold at the same time, and the gap between them is the whole design of the encoding: it does not pack data more tightly, it packs drawings more tightly. I learned the difference the hard way, with a decoder that passed four thousand round-trip tests and then failed all four published test vectors.

## One payload, two bills

Take 1,000 bytes of signed certificate data. Base64 renders it as 1,336 characters. Base45 renders the same 1,000 bytes as 1,500 characters — 164 characters more, roughly 12% longer.

By the metric most engineers check first, Base45 loses. Its radix is smaller, its output is longer, and it spends three symbols where Base64 spends 1.33 to carry the same bytes. So why did the EU Digital COVID Certificate, a payload that had to survive being printed on paper and scanned by a phone, standardize on Base45 instead of the encoding the industry already knew?

Because the character count was never the bill that mattered. What mattered was how many modules a QR encoder has to draw, and there Base45 wins by a margin wide enough to change which QR version you can use. The [Base45 Converter](https://elysiatools.com/en/tools/base45-converter) is the quickest way to watch both sides of that trade with your own input.

## The alphabet is the QR alphanumeric table

Base45 uses 45 symbols: `0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ` followed by space, `$`, `%`, `&#42;`, `+`, `-`, `.`, `/`, `:`. That is not an arbitrary base. It is the QR alphanumeric character set from ISO/IEC 18004, symbol for symbol and in the same order — value 0 is `0`, value 36 is a space, value 44 is a colon.

The match is the design. A QR encoder in what the specification calls "alphanumeric mode" does not store bytes; it stores pairs of symbols from that 45-entry table, 11 bits per pair. Base45's digits are that same table, so a Base45 string enters the encoder without translation, and each of the 45 symbols is already legal where the encoder needs it.

Most base-N formats inherit a leftover alphabet. Base45 inherits the only alphabet its target can render.

## Why three characters hold two bytes

Two bytes hold 65,536 values. Three Base45 digits hold 45³ = 91,125 values, which is enough — and 25,589 values too many. Roughly 28.08% of all three-character groups are not valid Base45 at all: they decode above 65,535, and a strict decoder has to reject them.

One byte holds 256 values, and two digits hold 2,025, which is also enough. More precisely, 2,025 < 2,048 = 2¹¹: the pair fits inside the 11 bits the QR specification reserves for two alphanumeric symbols. The pair encoding in the QR spec is base-45 arithmetic in disguise, standardized decades before the RFC that named it.

The bit order is the part that bites. A 16-bit group goes out lowest digit first: `d0 = n % 45`, `d1 = (n % 2025) // 45`, `d2 = n // 2025`. Here is the RFC's first test vector worked out — the bytes `AB` are 0x4142, which is 16,706; and 16,706 = 8 × 2,025 + 11 × 45 + 11. The digits from lowest to highest are 11, 11, 8, which is `BB8`, not `8BB`.

## The 23% is not a typo

Here is the same 1,000-byte payload counted in QR bits instead of characters.

<ul>
<li>Base45: 1,500 characters → 750 symbol pairs × 11 bits = <strong>8,250 bits</strong> of alphanumeric payload</li>
<li>Base64: 1,336 characters → 1,336 bytes at 8 bits each = <strong>10,688 bits</strong> in what the spec calls "byte mode"</li>
<li>Difference: 2,438 bits, so Base45 <strong>reduces the drawing by 22.8%</strong> for identical input data</li>
</ul>

The gap survives at the ceiling too. A version 40 QR code at error-correction level L holds 4,296 alphanumeric characters or 2,953 bytes in byte mode, according to the capacity table in ISO/IEC 18004. At 1.5 characters per byte, 4,296 Base45 characters carry 2,864 bytes of payload; at 4 characters per 3 bytes, 2,953 Base64 characters carry 2,214 bytes. Same symbol size, 650 more bytes, a 29.4% larger payload.

Small payloads show the same ratio. For example, an 8-byte input spends 66 bits in Base45 and 96 bits in Base64, a 31% saving that arrives before any capacity limit is in sight. Neither figure depends on a particular library. Both come from the specification's capacity table and a pair of divisions, which means you can recompute them yourself instead of trusting a blog post that quotes them.

## My decoder passed 4,000 round trips and failed all four vectors

My first implementation wrote the three digits highest first — `alphabet[n // 2025]`, then the middle digit, then `n % 45` — and its decoder read them back in the same reversed order. I generated 4,000 random payloads and measured the round trip on each one through both functions. All 4,000 passed. The symmetry was perfect, and that was the trap.

Then I ran the four test vectors from the RFC. Zero of four passed. `AB` came out `8BB` when the standard says `BB8`, and `ietf!` came out `DEQEW80X` when the standard says `QED8WEX0`.

A mirrored pair of errors is invisible to round-trip testing, because the identity still holds. That is the failure I observed in the harness: encode backwards, decode backwards, and each payload survives. Interoperability is what breaks. A conformant decoder reading my `8BB` computes 8 + 11 × 45 + 11 × 2,025 = 22,778, which is the two bytes 0x58 and 0xFA — not `AB`. The same thing happens in reverse when my decoder reads a real certificate string, which is how a scanner app ends up showing garbage from a perfectly valid QR code.

The fix took one minute and the lesson outlasted it. A round trip proves your encoder and decoder agree with each other; only an external vector proves they agree with the standard. Four published vectors cost three seconds to run, and they catch byte order, digit order, chunk order, and padding in one pass.

## Space is digit 36, so never trim it

Four properties of the format that surprise people only after they ship it.

<ul>
<li><strong>Space is data.</strong> It is digit 36, not a separator. Trimming or stripping whitespace from a Base45 string can delete a real leading or trailing digit and shift all groups after it, turning a decodable payload into an error or, worse, into plausible garbage.</li>
<li><strong>Length is constrained.</strong> A Base45 string is always a multiple of three characters, or such a multiple plus two. A final group of one character cannot encode anything and has to be rejected, not padded.</li>
<li><strong>Case matters.</strong> Lowercase letters are not in the alphabet at all, so lowercasing a payload for a filename or a URL slug destroys it.</li>
<li><strong>Illegal groups exist.</strong> With 45³ above 65,535, a decoder that skips the overflow check accepts 28.08% more inputs than the standard permits, then silently emits wrong bytes. A strict decoder removes that whole group space before it reads a single byte, and the check is what separates a clean error from corrupted output.</li>
</ul>

None of these are footnotes you can skip. Each one is a data-loss bug waiting for a payload with an unlucky character in it.

## Where Base45 loses on purpose

Base45 is a bad choice the moment the constraint stops being a grid of black squares.

Store the same 1,000 bytes in a database column and Base45 costs you 1,500 characters against Base64's 1,336 and raw bytes' 1,000 — a 50% tax over binary with no benefit, because nothing is drawing the column. Put it in an HTTP header, a config file, or a filename and the same tax applies while the alphabet's space and colon characters start arguing with parsers. It carries no checksum and provides no encryption, so a corrupted character surfaces as wrong data, not as a clean error, unless your decoder validates the group bounds and the final-group length.

The honest summary is that Base45 is a specialist format with one job: get bytes into QR alphanumeric mode with as few modules as possible. The rest it does badly, and it does those things badly on purpose.

## When to reach for which

The decision fits in four lines.

<ul>
<li><strong>Payload must fit in a QR code</strong>, and the data is binary or signed: Base45. The 22.8% bit saving is what decides whether a certificate fits inside the largest symbol with room to spare, or spills past it.</li>
<li><strong>Payload must travel through text channels</strong> — JSON, email, headers, logs: Base64. It wins on characters, all mainstream parsers support it, and its alphabet avoids the quoting traps.</li>
<li><strong>Humans will type or read the payload out loud</strong>: neither. Reach for a Crockford-style alphabet without ambiguous characters, and add a checksum.</li>
<li><strong>You only need to decode one string</strong> and do not want to write the decoder: paste it into the [Base45 Converter](https://elysiatools.com/en/tools/base45-converter) and compare against a round trip in your own code.</li>
</ul>

Explore more tools at [elysiatools.com](https://elysiatools.com/en/tools), including the [QR Code Generator](https://elysiatools.com/en/tools/qr-code-generator) if you want to see the module count change for yourself.

If the constraint is a database column, Base45 is 12% pure overhead and you should reach for Base64 and stop thinking about it. If the constraint is a grid of black squares on a folded piece of paper, that 12% is the price of the 23%, and the format stops being a curiosity. The question is not which encoding is smaller. The question is who has to draw it.
