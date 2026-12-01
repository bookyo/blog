---
title: A 1948 Formula Counts Two Things. Clarity Is Not One.
---

A readability score is arithmetic wearing a judge's robe. I ran a 42-word paragraph through the same Flesch algorithm that [Elysia Tools' calculator](https://elysiatools.com/en/tools/flesch-readability-score) uses, and it returned 0.00 — a perfect bottom score for a sentence a human can still follow. Under the hood sit three integers: words, sentences, syllable groups. Yet teams file that number into style guides and accessibility tickets as if it measured comprehension.

## The Score Is Two Ratios and a Constant

Rudolf Flesch published the formula in 1948, in the Journal of Applied Psychology, under the title "A New Readability Yardstick." Formula A reads: RE = 206.835 - .846 × (syllables per 100 words) - 1.015 × (average sentence length in words).

Modern implementations divide by word count instead of scaling to 100, which is the same algebra with friendlier units. That is the whole model. Two ratios, two coefficients, one constant, no syntax tree, no vocabulary check, no idea what the words mean.

Flesch reported a multiple correlation of .7047 against a comprehension test, so the model explains about half the variance. The US Navy later contracted J. Peter Kincaid, whose 1975 team — Fishburne, Rogers, and Chissom — recast the same two counts as a grade level. That is why Flesch-Kincaid appears beside Flesch in most software, and why the two numbers track each other so closely.

## Short Sentences Pay. Long Words Cost.

The coefficients create an exchange rate. A word of extra sentence length costs 1.015 points. A fraction of a syllable per word costs 84.6 points, and that fraction normally runs between about 1.2 and 2.0, so the syllable term dominates the output.

I measured a compliance paragraph of 42 words written as one sentence. It scored 0.00. A rewrite of the same argument in five shorter sentences scored 8.34, on 34 words and 77 syllables. Both versions sit in the same band, because this calculator labels anything at or below 30 as "Extremely Difficult (Professional level)."

That compression matters. A floor of 0.00 tells a writer nothing about direction, and a jump from 0.00 to 8.34 looks like failure when it is a real improvement of roughly four words per sentence. The bands report severity; the raw number reports movement.

## Modern Counting Breaks Flesch's Own Rule

Flesch asked his counters for judgment that software does not have. His sentence-counting step told readers to follow units of thought, and he noted that "sometimes sentences are marked off by colons or semicolons." A two-clause sentence joined by a semicolon could count as one sentence or two, depending on meaning.

Calculators split on characters. Here is the cost, measured on two versions of a 20-word sentence with an identical 37 syllables:

<ul><li>Semicolon version: 30.03.</li><li>Period version: 40.18.</li></ul>

Ten points on a 100-point scale came from one keystroke that changed no word and no syllable. For a writer, that is a lesson about the instrument. Style choices move the readout as hard as prose quality does.

## The Syllable Counter Hears English Wrong

No browser calculator ships a pronunciation dictionary. They use heuristics, and the common one — the rule this calculator implements — removes a trailing e, counts vowel groups, then floors each word at one syllable.

I tested that rule against dictionary syllable counts for 16 words drawn from ordinary prose. Nine disagreed, and eight of the nine under-counted:

<ul><li><code>business</code>: counted 3, spoken 2.</li><li><code>people</code>: counted 1, spoken 2.</li><li><code>science</code>: counted 1, spoken 2.</li><li><code>comfortable</code>: counted 3, spoken 4.</li><li><code>available</code>: counted 3, spoken 4.</li><li><code>queueing</code>: counted 1, spoken 2.</li></ul>

Under-counting raises the score, because fewer syllables per word reads as easier prose. The errors tilt one way, and they cluster on business vocabulary such as comfortable, available, applicable, and comparable. A page dense with those words gets a discount it did not earn.

## A Decimal Point Buys 34 Points

Flesch's third step told counters to read symbols aloud: two syllables for a dollar sign, four for the year 1918. Software cuts punctuation into boundaries instead, and splits on each period, exclamation mark, or question mark.

A 13-word sentence containing one decimal and two abbreviations measured 87.81. The counter found seven sentences inside it. Here is what it saw, for instance:

<ul><li>Latency rose 3.</li><li>14 ms after the 2.</li><li>5 rollout, e.</li><li>g.</li><li>in the U.</li><li>S.</li><li>region.</li></ul>

The same observation written in plain words, without decimals or abbreviations, measured 53.66. The denser text scored 34 points easier, and the score improved because the counter broke the sentence into fragments. Any draft with versions, prices, timings, or the abbreviations e.g., i.e., and Dr. carries this inflation.

## The Floor at Zero Hides the Worst Cases

The implementation clamps its result between 0 and 100. A 21-word paragraph of institutional padding measured -156.91 before clamping and 0.00 after.

Anything below that floor collapses into one value, and the band table then maps the value to "Extremely Difficult (Professional level)." A draft twice as dense reports the same 0.00 as a draft four times as dense. The clamp forces two different documents into one number: if you want to rank your bad drafts, or show a colleague that a revision helped, the floor cannot tell them apart.

## What a Good Score Cannot See

Short sentences can carry heavy jargon and still pass. Observed case: six sentences about API rate limits averaged 4.5 words and 1.74 syllables per word, and the formula returned 55.00 — "Difficult (College level)" on this calculator's bands, close to the 50 to 60 range that Flesch's own table called "fairly difficult," the quality-magazine band.

Each sentence in that sample is unusable for a newcomer. It says 429, Retry-After, backoff, cooldown, and quota, without defining any of them. The formula sees short words and short sentences and finds nothing to complain about. It cannot see an undefined term, a pronoun with no antecedent, a passive clause hiding its actor, or information delivered in the wrong order.

Flesch knew where the yardstick stopped. He wrote that beyond about seventh grade the scale "under-rates grade level to an increasing degree," and the 1948 paper scored 30 on its own reading-ease formula. The inventor of the metric published a dense article that his metric condemned.

## How to Use a Number You Don't Trust

The score works as a tripwire, not a verdict. Four habits reduce the noise:

<ul><li>Measure one document before and after each edit, then read the delta. Absolute values mix the formula's bias with your prose.</li><li>Read the sentence-length term when you trim. Syllable density rarely moves enough to explain a jump, but a split sentence always does.</li><li>Suspect the counter when technical text scores above 60. Decimals and abbreviations inflate the sentence count and improve the score.</li><li>Run a read-aloud check on the three densest paragraphs. A listener's question is evidence the arithmetic cannot produce.</li></ul>

The calculator runs in the browser for free: [Elysia Tools' Flesch calculator](https://elysiatools.com/en/tools/flesch-readability-score). Paste a section, then paste the same text with one semicolon changed to a period, and watch the number move. That minute teaches the instrument's limits better than any style guide. Related tools sit under [text processing](https://elysiatools.com/en/categories/text-processing), and you can explore more tools at [elysiatools.com](https://elysiatools.com/en/tools).

I started this piece planning to argue that the Flesch score should be retired. The measurements pushed back. On my own draft the formula flagged a 42-word sentence I had defended as rhythm, and it was right. So keep the number and demote it: a smoke alarm, not a judge. Next time a score of 62 feels like a finish line, ask the harder question. Could a reader who missed your context restate your point? That answer, not the number, is the test.
