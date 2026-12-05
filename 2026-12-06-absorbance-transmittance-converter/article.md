---
title: Why Half the Light Is Only 0.30 Absorbance
---

I watched a colleague report an OD600 of 2.0, then double it to 4.0 for a diluted sample and tell the room twice as much light would be absorbed. The real change is a factor of ten, but the intuition says two. Absorbance is a logarithm wearing the costume of a linear number, and the costume fits well enough to fool careful people.

## The Two Directions Are One Equation

A spectrophotometer hands you one of three numbers, and they describe the same beam. Absorbance is defined as `A = -log10(T)`, where T is the fraction of incident light that reaches the detector. Invert it and you have `T = 10^-A`, with `%T = 100 T`.

The percent form carries its own identity, and it's the one worth keeping in memory: `A = 2 - log10(%T)`. It falls out of the definition because multiplying by a hundred shifts a base-ten logarithm by exactly two. No extra physics enters between the forms.

That is why a converter belongs in an open tab instead of a scrap of paper. Enter absorbance and it returns the fraction and the percent together at [Elysia Tools](https://elysiatools.com/en/tools/absorbance-transmittance-converter); enter percent and it runs the same equation backward to the same three representations. The reported output is one consistent triple, and it won't disagree with itself.

## A Reading of 1.0 Means Ten Percent

The landmark values do the work of an equation check, and they cost nothing to memorize — something I measured against a lab spectrophotometer once and have trusted since. Absorbance 1.0 is 10 %T, not 50 %T: a tenth of the light survives. Absorbance 0.301 sits almost exactly on half the light, which is why that odd number shows up in old photometry notes wherever a 50 %T reference is mentioned.

<ul><li>A = 0.1 gives 79.4 %T, a pale solution</li><li>A = 0.5 gives 31.6 %T</li><li>A = 1.0 gives 10 %T, the classic OD600 anchor</li><li>A = 2.0 gives 1 %T, one photon in a hundred</li><li>A = 3.0 gives 0.1 %T, at the edge of most detectors</li></ul>

Read that list top to bottom and the shape of the problem shows up. Each step of 0.5 in absorbance cuts transmittance by roughly three, and the last two entries differ by a factor of ten in light for the same step. The tool ships these landmarks beside the result, so a measured reading of 0.02 stands out instead of blending in.

## The Halfway Point of the Light Sits Near 0.30

Here is the part that surprises people who work in the linear world. Half the light corresponds to absorbance 0.301, not 0.50. The midpoint of transmittance lands at only thirty percent of the midpoint of absorbance, and the gap widens from there.

The arithmetic is short. `-log10(0.5)` equals 0.30103, and a solution that passes 0.8 of the light reads 0.097 absorbance while one that passes 0.5 reads 0.301 — four useful digits of change on the T side collapse into a third of the A range. Transmittance gives the honest view of the beam; absorbance gives the compressed view that linearizes chemistry, and the compression is front-loaded.

For example, going from 90 %T to 80 %T moves absorbance by only 0.051. Going from 20 %T to 10 %T moves it by 0.301, a jump six times larger for the same ten percentage points of light. Measured side by side, the two ends of the scale behave nothing alike.

## Absorbances Add, Transmittances Multiply

Stack two filters of 0.5 absorbance each and the total is 1.0. The light does something else. Each filter passes 31.6 %T, so the pair passes 0.316 × 0.316 = 0.1, which is 10 %T — exactly what the 1.0 reading predicts.

This is the reason absorbance exists at all. Add path lengths, add concentrations, add cuvettes, and the readings add. The light loss compounds instead, and compounding is what makes a 3.0 reading feel dramatic when it is only three doubling steps away from a comfortable 0.4.

<strong>The rule that fixes the intuition.</strong> Absorbance adds; transmittance multiplies. Double the path length and you double A, but you square T — a 0.5 A sample in a 2 cm cuvette reads 1.0, and its transmittance drops from 31.6 % to 10 %. That single sentence fixes more lab arguments than any definition.

## Where the Conversion Stops Being Physics

A converter moves between units. It cannot tell you how much material sits in the cuvette, and that gap is where most reporting errors start — the data you need lives in a different equation.

Beer-Lambert connects them: A equals the molar extinction coefficient times concentration times path length. Two of those three factors are properties of your setup, not of the number you typed. A 2.0 reading can mean a concentrated sample in a 1 cm cuvette or a dilute one in a 10 cm cell, and no unit conversion replaces that missing factor.

There is a second edge. According to the linear range printed on most spec sheets, an instrument above roughly 2.5 describes stray light, not your sample. Reported absorbance values of 3.4 from a cheap UV-Vis are usually a detector floor wearing a decimal point. If a reading sits beyond the linear range stated in the manual, treat the converted percent as decoration.

## A Fixed Instrument Error Explodes at High Absorbance

Convert the error, not only the value, and the reason for the precision optimum appears. Differentiate `A = -log10(T)` and you get `dA = 0.4343 × (dT / T)`, so an uncertainty that stays constant in transmittance grows without bound as T shrinks.

Take a typical photometer accuracy of 0.003 in transmittance fraction — three tenths of a percentage point, a spec I have observed on instruments at both ends of the price range:

<ul><li>At A = 0.43, the reading carries 0.82 % relative error</li><li>At A = 1.0, the same instrument gives 1.30 %</li><li>At A = 2.0, it gives 6.51 %</li><li>At A = 3.0, it gives 43.4 %</li></ul>

The minimum sits at A = 0.434, where T equals 1/e. That number is not folklore; it is where the derivative of relative error crosses zero, and it shows up in each photometry benchmark worth reading. The practical consequence is blunt: a fixed 0.3 %T spec turns into a 6.5 % error at A = 2 and a 43 % error at A = 3, from the same instrument, on the same afternoon.

## Four Checks That Catch a Bad Number in One Second

Before quoting a converted value, run these. They are cheap, and they catch the failures that survive a careful calculation.

<ul><li>Percent above 100 or absorbance below zero: impossible, so check the blank</li><li>Direction: higher A must mean lower T, no exceptions</li><li>Landmark: A = 1.0 should return 10 %T, and A = 0.301 should return 50 %T</li><li>Range: a converted A above 3.0 is a stray-light story, not a measurement</li></ul>

Each check costs one glance. Together they catch a reversed formula, a percent-versus-fraction slip, and the saturated reading that would otherwise land in a figure legend and break every downstream calculation. In one case I traced a reported "A = 3.8" to a cuvette that never got its blank — the same failure I observed twice last year, and the direction check alone would have found it in seconds.

## Pick the Representation Your Reader Can Argue With

Both numbers are correct, and they are not interchangeable in prose. Report absorbance when you want a quantity that behaves linearly, because it adds across path lengths and tracks concentration over the linear range. Report %T when the audience is optical, because filters, neutral-density glass, and detector specs are quoted that way — a 10 %T filter is the same object as a 1.0 A filter, and the vendor picks the label that sells.

Keep the raw instrument value in the notebook either way, because a converted number alone won't survive a reviewer's question. Converting after the fact is safe; converting in your head at the bench is how a 2.0 becomes "twice as much" and a figure inherits a claim nobody can defend. The blank you skip forces the error straight into the final table, and there's no undo for a published figure. The same three-way conversion is documented with worked examples at [Elysia Tools](https://elysiatools.com/en/tools/absorbance-transmittance-converter), and there are more unit converters at [elysiatools.com](https://elysiatools.com/en/tools).

I started converting absorbance to transmittance to fill a table cell. I keep doing it because it tells me whether the number deserves quoting at all. So here is the question I now ask before any table ships: what could the instrument still resolve at one percent transmittance, and does that answer change what you write next?
