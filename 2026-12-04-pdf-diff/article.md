---
title: What a PDF Diff Cannot See: The Text Layer Is a Reconstruction
---

<strong>I diffed two versions of a 40-page contract and the tool reported 0.94 similar.</strong> That number is true and useless: one clause on page 12 had changed from "shall" to "may", and the risk lived in those four letters. But the stranger part is what the file itself holds. The PDF never stored a sentence, a word, or a line — only instructions for drawing glyphs at coordinates. My diff had been reconstructing language from geometry.

## The PDF Never Stored Your Sentences

A PDF is a page description, not a document. Editors such as Microsoft Word and Apple Pages store characters, runs and styles. The specification (ISO 32000) defines how to paint marks at coordinates: set the font, move the text cursor, show these glyph codes. A paragraph is a stack of those operations that happens to line up.

Extraction reverses the process with guesses. The extractor groups glyphs by baseline, infers spaces from gaps wider than a fraction of the font size, and guesses reading order from position. In one case I observed, a two-column paper extracted as alternating half-lines, because a left-column line and a right-column line sat at the same height.

Kerning breaks word boundaries before the comparison starts. A single word can arrive as three separate show-text strings separated by numeric spacing offsets, the same offsets that tighten letter pairs. For example, a compacted heading can extract as four fragments, and the extractor has to rebuild one word from four positions. The strings inside the file are painting artifacts. The words come later, as an inference.

Fonts add a second layer of loss. When a subset font ships without a Unicode mapping table, extraction returns either nothing or the raw glyph codes as nonsense letters. Ligatures are another case, and a common one. "office" set with a single fi ligature can extract as a different Unicode string from the "office" in the other file. The two strings sit one character apart and zero meaning apart.

## What the Diff Compares, Step by Step

PDF Diff runs a fixed pipeline on each page pair. It extracts the text layer, applies the two normalization switches, splits the result into tokens at your chosen granularity, and runs a sequence comparison. The output is JSON, not a screenshot, and that is what makes it usable inside a review process.

The report exposes its own shape. Fields include pageCountOriginal, pageCountModified and an overallSimilarity value, 0.94 on the shipped sample pair. Below those sit a statusCounts block and per-page counters including originalTokens, inserted, deleted and changeRatio. Each modified page carries inline hunks marked equal, insert or delete.

The published example compares a 6-page sample document with its revised twin at word-level, case-insensitive, whitespace collapsed. Page count: 6 on each side, with an overallSimilarity of 0.94. That figure belongs to [the shipped worked example](https://elysiatools.com/en/tools/pdf-diff) and to those two files. It is a benchmark on one small pair, not a promise about your corpus.

## Three Granularities Answer Three Different Questions

Word-level: Read the change as a sentence. Start here, because a human reviewer needs a readable hunk and not a character map. Its weakness is the extraction plumbing above. For example, one kerned word split into two strings becomes one insertion plus one deletion, so the report shows movement where the page shows none.

Line-level: Closest to how a proofreader reads. It is also the most fragile. Move one word and the rest of the line re-wraps, so a single edit can light up four lines. On a regenerated file, any line whose spacing shifted can register as modified.

Character-level: It finds the digit inside a token. "30 days" and "90 days" differ by one substituted character, and the word-level view reports only that a token changed. "1,000" against "10,000" is the same story with an inserted zero. For documents such as invoices, dosage tables and specification sheets, this is the mode that answers the question.

## The Two Checkboxes That Decide Your Answer

Both switches ship with a default, and each default is wrong for one class of document.

Case sensitivity is off. Small-caps typesetting and fonts that lack lowercase glyphs both emit capitals for ordinary words, so a case-folded comparison avoids a page of noise about "NOTICE" against "Notice". Turn it on when case carries meaning: defined terms in a contract, identifiers in code, chemical formulas, and any file where "Company" names a party while "company" names a noun.

Whitespace collapsing is on. Extracted spaces are geometry; table padding becomes a run of spaces, a stretched line emits wider gaps, and a regenerated file rarely reproduces either. Collapsing runs compares characters instead of layout. Turn it off for fixed-width data, code listings, ASCII diagrams and indented outlines, where the spacing is the content.

## Pages Are Matched by Number, Not by Content

Page pairing is positional. Page 7 of the original is compared with page 7 of the revision, and surplus pages are reported as added or removed when the counts differ. The behavior is documented, and it is also the largest source of misleading output.

Insert one page near the front of a 40-page file and pages 2 through 40 each compare against the wrong original page. The report returns with 39 modified pages and a similarity score that reads like a catastrophe, while the real edit is a single inserted page. My first encounter with that pattern had me convinced the file had been rewritten.

I could not find a content-based alignment option in the tool's inputs, and the trade looks deliberate. Page-anchored output stays explainable: you can follow a hunk on a printed copy. Fuzzy alignment can silently reorder pages and bury an insertion. The practical rule is short. When a run of modified pages starts at page N, check page N-1 for an insertion before reading a hunk.

## Why 0.94 Similarity Hides a Catastrophe

Similarity is a token ratio, and a long document gives it a large denominator. A 40-page contract carries roughly 15,000 tokens; a four-token clause change leaves 14,996 matched, which rounds to 1.0 at two decimals. The number reports how much text survived. It says nothing about what the surviving text now does.

The dangerous edits are one token wide. "Shall" to "may" turns an obligation into a discretion. "30" to "90" moves a deadline by two months. For instance, "includes" to "excludes" inverts the scope of a warranty. Each is a single replaced token in a sea of unchanged ones, and each one changes the meaning of the agreement.

Read the page status list before the score. An overall 0.94 with 2 of 40 pages modified is a short reading list. The same 0.94 with 6 of 6 pages modified tells you the documents were regenerated, not edited, and no hunk deserves trust until you know why the pages moved.

## Where a PDF Diff Cannot Help You at All

Scanned pages carry no text layer. Both documents extract to an empty string, both pages match, and the report returns near-perfect similarity for two files it never read. That failure looks exactly like success, so check first: if a cursor cannot select text on the page, the extraction holds no data and there is nothing for a text diff to compare.

Vector-outlined type is the same problem from the design side. When an export converts text to curves, the glyphs become paths and extraction returns nothing. Filled forms and annotations fail differently. Widget values, sticky notes and comments live outside the content stream, so a signed or annotated document can compare as identical to its blank original.

Layout-only revisions are invisible by design. Move a figure, swap a logo, rescale a chart to fit the margin, and the words are unchanged, so the score is 100% while the page looks different to a reader. Visual or pixel comparison is the right instrument there. A PDF also keeps no revision history, which is why a text diff and a review trail answer different questions.

Multi-column pages and wide tables stay the classic false-positive source, since reading order is inferred from position and columns can interleave. Encrypted or permission-restricted files are the other hard stop: when the text layer is locked, nothing downstream runs.

## A Workflow That Survives Review

Six checks, in this order, turn a JSON report into a review you can defend.

<ul><li><strong>Prove the text layer exists.</strong> Each number after this point is meaningless on an empty extraction. </li><li><strong>Run word-level first.</strong> Readable hunks are what a second reviewer needs. </li><li><strong>Re-run the numeric pages in character mode.</strong> Digits hide inside whole tokens. </li><li><strong>Enable case sensitivity when terms are defined.</strong> "Company" and "company" are different parties. </li><li><strong>Read the per-page status list before the similarity score.</strong> The score compresses 40 pages and the list names the pages worth opening. </li><li><strong>Confirm page counts before trusting alignment.</strong> A one-page insertion reads as 39 edits. </li></ul>

The comparison itself runs at [PDF Diff on Elysia Tools](https://elysiatools.com/en/tools/pdf-diff). Upload the original and the revision, and the report arrives as structured JSON you can paste into a review ticket.

If you need to grade the extracted text before comparing it, two sibling tools cover the checks this one does not run. [PDF Word Count](https://elysiatools.com/en/tools/pdf-word-count) handles volume and token totals; [PDF Accessibility Check](https://elysiatools.com/en/tools/pdf-accessibility-check) handles tagging and reading order. Explore more tools at [elysiatools.com](https://elysiatools.com/en/tools).

So the useful question is not whether two files match, but whether the sentence that changed is one you would have signed. A diff can point at the paragraph. It cannot read it for you. When a tool next reports 99.8% similar, which paragraph carries the missing 0.2%? Open that one before you trust the score.
