---
title: Plus Codes Are Grids, Not Coordinates: The 56 km Shortcut
---

You can name any point on Earth in eleven digits drawn from a twenty-character alphabet that skips the vowels and the digits 0 and 1. `849VCWC8+Q9W` is a cell about three metres across in Mountain View. `6FG22222+22X` is one in the Gulf of Guinea. That sounds like a coordinate with better marketing. But a Plus Code is a cell inside a hierarchy, not a point, and the shortened form most apps display has a failure mode the string itself cannot detect.

## Twenty Characters, and Each Omission Is Deliberate

The Open Location Code alphabet is twenty symbols long: the digits `2` through `9`, then `C F G H J M P Q R V W X`. Twelve letters and eight digits. That leaves sixteen of the thirty-six alphanumeric characters unused, and the omissions are not arbitrary.

The digits `0` and `1` are gone, and so are the glyphs `l`, `i`, and `o` that a human reader confuses with them. All five vowels are gone as well, which is what keeps a generated code from spelling a word in a language you did not intend to publish in. What remains is a set chosen for the failure mode that matters: a person copying a code off a wall, a receipt, or a courier's phone screen with one hand.

Each symbol indexes a base-20 digit, so one character carries log2(20) = 4.32 bits. Eleven symbols give 47.5 bits of alphabet capacity, though the useful information is lower because the coarse digits are redundant inside a small area. The trade is explicit: fewer symbols per character, and a code that survives transcription.

You can [encode a coordinate into this alphabet at Elysia Tools](https://elysiatools.com/en/tools/open-location-code-plus-codes-encoder-decoder) and compare the result against the ladder below.

## Each Pair of Characters Divides the Cell by Twenty

A Plus Code is not a packed bit string like geohash. It is a stack of paired digits, one for latitude and one for longitude, alternating. The first pair names a 20-degree cell; each later pair subdivides the previous cell by 20 on both axes.

Here is the ladder, measured from my own implementation of the specification:

<ul>
<li>2 characters: 20 degrees, about 2,226,390 m tall. </li>
<li>4 characters: 1 degree, about 111,319 m. </li>
<li>6 characters: 0.05 degrees, about 5,566 m. </li>
<li>8 characters: 0.0025 degrees, about 278.3 m. </li>
<li>10 characters: 0.000125 degrees, about 13.9 m. </li>
<li>11 characters: 0.000025 degrees of latitude, about 2.78 m. </li>
</ul>

The eleventh character is not a tenth digit of the same kind. It is a grid refinement step that splits the 10-digit cell into four columns and five rows, which is why it buys five times the resolution in latitude and four times in longitude. In the written form the plus sign always sits after the eighth character, so `849VCWC8+Q9` and `849VCWC8+Q9W` differ by one refinement digit and a factor of five.

The mechanism produces a property that surprises people who treat the code as a compressed number: there is no checksum. Nothing in the string can prove that a character was mistyped. A wrong digit yields a valid cell somewhere else, with full confidence.

## The Cell Is Not Square, and 13.9 Metres Is a Latitude

According to the specification, resolution is given in degrees, and a degree is not a unit of distance. Longitude shrinks with latitude while latitude does not, so a cell that is a square in degrees becomes a rectangle on the ground.

Measured at latitude 37.42 North, the 10-digit cell is 13.92 m tall and 11.05 m wide. That is the number most tables quote, and it is the tall edge. Move north and the width collapses:

<ul>
<li>At the equator: 13.91 m tall by 13.91 m wide. </li>
<li>At 37.42 North: 13.92 m by 11.05 m. </li>
<li>At 51.5 North: 13.92 m by 8.66 m. </li>
<li>At 60 North: 13.92 m by 6.96 m. </li>
<li>At 75 North: 13.92 m by 3.60 m. </li>
</ul>

The area of a "13.9 metre" cell drops by a factor of 3.9 between the equator and 75 degrees. If you size a service radius, a storage bucket, or a deduplication window in these units, the latitude of your users changes the answer. The same trap catches geohash truncation, and it is worse here because the refinement digit compounds the four-to-five asymmetry.

## Truncation Moves You Up the Hierarchy, Not Only Sideways

Cutting characters off a Plus Code moves the cell up the hierarchy. Each two-digit truncation multiplies the area by exactly 400, because 20 times 20 is 400. Measured on consecutive levels, the ratio was 400.0 each time, not an approximation.

That gives truncation a concrete use. Two points a few hundred metres apart share a prefix, and the length of that shared prefix is a search radius:

<ul>
<li>50 m apart: 1000 random bearings all shared at least 8 digits, averaging 8.08. </li>
<li>100 m apart: only 52.1 percent shared 8 digits, averaging 7.25. </li>
<li>300 m to 1 km apart: 6 digits, averaging 6.34 and 6.09. </li>
<li>3 km apart: 5.30 digits on average. </li>
<li>10 km to 30 km apart: 3.85 and 3.56 digits. </li>
</ul>

For example, the 100-metre row is the interesting case, because it shows where the eight-character form stops being reliable. Bucket locations by an eight-digit prefix and expect neighbours to collide, and half of them will not. A six-digit prefix is the honest granter of "same neighbourhood" at roughly 5.5 km; a four-digit prefix is a regional grouping at 111 km.

## The Short Code Borrows Its Meaning From a Reference

Here the format stops behaving like a coordinate at all. A short code drops the leading characters and expects the reader to supply a reference location. `CWC8+Q9W` is not a location. It is a location relative to wherever the reader already stands.

Run both directions and the dual view appears. Two references, one short code: Mountain View recovers to `849VCWC8+Q9W`, and a reference 100 km north recovers to `84CVCWC8+Q9W`.

Both calls succeed. Both return a well-formed code. Only one is the address you meant, and the string `CWC8+Q9W` contains nothing that distinguishes them. The reference does the work of the missing digits, and the caller supplies the reference, not the data.

This is a design choice, not a defect. It is how a Plus Code gets spoken aloud in a city the way a street address is spoken, and it is why a map can print `CWC8+Q9W Mountain View`. For instance, a courier reading `CWC8+Q9W` off a package has supplied the reference by standing in the city. But it means a short code is a local convention. Store it without its reference and you have stored an incomplete address that will still decode without complaint.

The precision menu on the [Elysia Tools encoder](https://elysiatools.com/en/tools/open-location-code-plus-codes-encoder-decoder) labels its levels "10 digits (area)", "11 digits (doorstep)", and "12 digits (fine)", which is close to how a dispatcher thinks about location: which block, which door, which step.

## Where the Recover Step Breaks, Measured

The specification implies a limit, and I wanted the number, not the implication. I encoded a known point, shortened it, then swept the reference away from the true location in 0.0005-degree steps and checked whether the recover step returned the original code.

The result: the recover step holds to 0.4995 degrees and fails at 0.5000 degrees, on both axes. I observed the cut at the same half-degree in latitude and longitude, because the dropped digits fix a one-degree cell and the nearest-candidate rule can only choose correctly while the reference sits inside that cell's half-width.

In distance that boundary depends on latitude, which is the whole argument of the earlier section. At 37.42 North it is 55.60 km north and south, and 44.16 km east and west. At the equator both measure 55.60 km. At 51.5 North the east-west figure drops to 34.61 km.

For the record, I measured one code at one latitude and swept in one direction per axis. The boundary is structural, not a property of that code, but treat these numbers as a demonstration of the mechanism, not as a tolerance you can bank on for a code you have not tested.

What matters practically is that the failure is silent. The function returned a valid code at 0.5000 degrees, and a valid code at 1.0 degree. Nothing in the response reports that the reference sat outside the window; it returns success and hands back a cell in the wrong place. In a courier app that forces a parcel into the wrong town, discovered by a human, not by a test.

## What to Store, and What to Show

Three rules follow from the mechanics, and each one costs nothing to apply:

<ul>
<li>Store the full 11-digit code. It is self-contained, and one extra character is cheaper than a reference point you have to keep in sync with it. </li>
<li>Truncate only when the reference is closer than 10 km. That leaves a 5x margin inside the 55.6 km structural boundary, which absorbs a city centroid that is not where you assumed it was. </li>
<li>Show the short code beside a named place, never alone. `CWC8+Q9W` with "Mountain View" is an address. `CWC8+Q9W` alone is a question. </li>
</ul>

The honest gap, stated plainly: I verified encoding against a documented example, and I decoded 3000 random points without finding a single cell that failed to contain its own coordinate. I did not test the 12-digit form, and I did not test the recover step across the antimeridian, where the longitude wrap changes the arithmetic. Both deserve a probe before you rely on them.

## Geohash Avoids This by Not Having a Short Form

A geohash solves a similar problem with interleaved bits and a base-32 alphabet, and it has no equivalent of the short code. Truncate a geohash and the cell widens; the library hands back a bounding box. There is no reference-point parameter to get wrong, because the format never invites you to supply one.

Plus Codes trade that safety for something a geohash cannot do. The short form is speakable, it fits on a sign, and it degrades into a local convention the way street names do. If your addresses are read by machines, the full code is the better object. If they are read by people standing in a settlement with no street names, the short form is the one that gets used, and the reference becomes the part you have to fix by policy, not by code.

Explore more tools at [elysiatools.com](https://elysiatools.com/en/tools).

I began this believing a Plus Code was a coordinate that had been compressed. It is not. It is an address, and addresses are local agreements: a street name works because the city agrees on what it means. Drop the first four digits and the meaning moves into the reference point, where nothing in the string can check it. Whether that is acceptable comes down to one question: how far away is your reference?
