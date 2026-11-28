---
title: "Parquet Pruning: What Min/Max Can Never Prove, What 96 Bytes Can"
---

<strong>I opened a 100-row Parquet fixture expecting the bloom filter to earn its keep.</strong> The filter proved nothing: both predicates I ran against the `id` column saved exactly 50% of the bytes, and the third, a string equality, hit 100% because of a dictionary range, not a bloom bit. That is what a zone map is: one bit per row group. It can rule a row group out, but it can never rule a value out.

## The Fixture: Two Row Groups, Three Predicates, One Number

The sample file holds 100 rows split into two row groups. Row group 0 carries `id` values 1 through 50. Row group 1 carries 51 through 100. The `name` column is dictionary-encoded, each column chunk stores min/max statistics, page headers carry their own page-level statistics, and `id` gets a 96-byte split-block bloom filter.

Three WHERE clauses go in, and three verdicts come out: 50%, 50%, 100%.

<ul><li><code>id = 75</code> — row group 0 pruned by the zone map, row group 1 scanned</li><li><code>id &gt; 60</code> — row group 0 pruned by the zone map, row group 1 scanned</li><li><code>name = 'zeta'</code> — both row groups pruned, 100% of the column's bytes saved</li></ul>

Two predicates with almost nothing in common produce the identical number. That repetition is the first thing worth noticing. The 50% is not a property of your query. It is a property of where the file was cut.

The evaluator behind this builds its verdict from a decoded footer and scores predicates against it, so the numbers above are read out of the file, not assumed: [Elysia Tools](https://elysiatools.com/en/tools/parquet-bloom-filter-zonemap-dictionary-and-column-statistics-pruner-evaluator).

## What the Footer Already Knows

None of these verdicts required reading a data page.

A Parquet file ends with a Thrift-encoded footer in the compact protocol, and that footer holds the whole map. FileMetaData points at row groups, row groups point at column chunks, column chunks carry offsets and compressed sizes, and the statistics sit there as raw binaries that only mean something once you decode them against the column's physical type, such as a 4-byte little-endian int, an 8-byte double, or a plain UTF-8 string.

That is why pruning is cheap. The measured decision costs one footer parse, and a benchmark of it is a file open, not a table scan. A reader without statistics has to touch bytes to answer `id = 75`. A reader with a zone map touches a few hundred bytes of metadata and stops, and it stops before the storage layer is asked for the column at all.

The tool also walks each page header from the recorded offsets, which is how it can show data pages, dictionary pages and page-level statistics side by side. That walk costs nothing at query time, and it breaks open a question the last section answers. For instance, page-level statistics are decoded and displayed on equal footing with the chunk-level ones, and the verdict still comes from the chunk.

## A Zone Map Can Only Answer From Outside

A zone map stores two numbers per chunk: the minimum and the maximum. Given a predicate, the only thing that map can do is ask whether the target could sit inside that interval. It answers in two words. Maybe, or never.

Never is only available from the outside. The rules are narrow, and the narrowness is the lesson:

<ul><li><code>=</code> and <code>IN</code> prune only when each target falls outside the interval</li><li><code>&lt;</code> prunes when the chunk's minimum is already at or past the bound; <code>&gt;</code> prunes when the maximum is at or below it</li><li><code>BETWEEN</code> prunes when the interval is disjoint on either side</li><li><code>!=</code> never prunes, under any data</li></ul>

That last line is worth sitting with. A chunk spanning 1 to 50 holds no 75, so `id != 75` looks like a sure prune. It is not. The same chunk holds 25 and 40, and `id != 75` must return those rows. The predicate is satisfied by most of what sits inside the range, which is exactly the region a zone map cannot reason about. So the evaluator returns false for it unconditionally, and that is correct, not lazy.

A range can prove that something is missing from outside. It has nothing to say about anything inside.

## Row Group Count Is Your Pruning Resolution

Follow the interval logic to its end and the ceiling appears.

A point lookup survives a zone map unless it lands inside a group's interval. For a value the file contains, at most `N - 1` of `N` evenly populated row groups can be excluded, so a zone map caps savings at `(N - 1) / N`. The ceiling is arithmetic: 50% at two groups, 90% at ten, 99% at a hundred.

In practice you choose that `N` when you build the file, not when you read it. Row group size is the dial, and it is a design decision you make once. A 1 GB dataset written with 128 MB row groups has 8 of them, so 87.5% is the hard ceiling before any statistics are consulted, and the expected value sits below it because real predicates land inside intervals far more often than that arithmetic suggests.

Increase the group count and you reduce the bytes that any one decision can exclude, which is the whole trade in one sentence. Smaller groups buy resolution and charge you twice: more footer metadata to parse, and worse compression because each chunk starts fresh. Sorting or clustering on the column you filter forces each interval tighter and buys resolution for free, which is why a clustered table prunes on a column nobody thought to index.

The consequence is blunt. If you query by `id` and your writer cut the file into 8 groups by insertion time, your zone map will exclude about one group out of eight, whatever your WHERE clause says.

## The Bloom Filter Answers a Narrower Question

Inside an interval the zone map is blind, and that is the gap a bloom filter fills. It answers one question about one value: have I seen this exact thing?

The fixture's filter is 96 bytes, which is three blocks of 32 bytes, which is 768 bits for 50 rows. The format hashes each value with XXH64 at seed 0, takes the high 32 bits to pick a block by multiply-shift instead of modulo, then sets one bit in each of the block's eight 32-bit words, choosing each bit from the top five bits of `imul(low, salt)`. The eight salt constants are the ones in the specification.

Two properties follow from that construction. A value that is present sets all eight bits, so the filter cannot produce a false negative. A value that is absent may still collide on all eight, so the filter can produce a false positive. Absence is a proof. Presence is a probability.

Which is why the filter only gets consulted for `=` and `IN`, and only after the zone map has already said the value could be there. You cannot hash an interval. `id > 60` gets no help from any bloom filter in any file, because a filter can replace a scan but never narrow one.

## 15.36 Bits per Value, and Why That Number Is Pessimistic

The report prints roughly 0.1% false-positive probability at 15.4 bits per value. That figure is derivable, and deriving it is the useful part.

The filter holds 768 bits across 50 rows, which is 15.36 bits per row. The spec's table gives five buckets: 6 bits per insert buys 10%, 10.5 buys 1%, 16.9 buys 0.1%, 26.4 buys 0.01%, and 41 buys 0.001%. The lookup takes the first bucket the value fits under, so 15.36 lands in the third one. The printed 0.1% is a bucket, not a measurement of your data.

It is also pessimistic, in two directions. The divisor is the row count, not the distinct count, so a column with heavy repetition is denser than the arithmetic claims. And the probability describes a randomly chosen absent value, for example a probe you will never run.

There is an honest gap here. A footer cannot report a filter's real error rate, only the bits-per-value bucket, which is a ceiling on a rate the writer targeted. What I observed in the fixture is narrower than that: a 96-byte filter, a bucket, and no evidence about how these particular 50 values hash. Treat the number as a ceiling and it will not surprise you; treat it as a target and you can improve the odds only on the write side.

The fixtures that exercise all of this, including the two-row-group file and the filter arithmetic, are downloadable here: [Parquet pruning samples](https://elysiatools.com/en/samples/parquet-pruning-samples).

## The 100% Row Is the One That Teaches Nothing

The most satisfying line in the report is also the least informative.

`name = 'zeta'` saves 100%, and no bloom filter touched it. The `name` column's minimum and maximum end below `zeta` in both row groups, so the zone map removes both chunks from the read path without opening a page. The query returns no rows because there are no rows. Either the data has no `zeta`, in which case you learned the answer before a page was touched, or your assumption about how those strings sort is wrong, in which case the 100% is hiding the surprise instead of reporting it.

The partial rows are where a decision happened. 50% means one group was excluded on evidence and another had to be opened. That is the row that proves something about your file.

The second fixture clarifies the contrast. An Arrow-written sample with 5 rows in a single group, a `product` column ranging from 'Headphones' to 'Mouse', and a predicate for 'Keyboard'. Keyboard sorts inside that interval, so the chunk is scanned. No bloom filter exists on `product`, so there is nothing else to consult, and the savings line reads 0%. One file, two predicates, opposite outcomes, and the only difference is what the writer left behind.

## The Percentage Belongs to a Column, Not the File

Read the savings denominator before you read the savings number.

That denominator is the predicate column's compressed size, summed across row groups. Not the file size. So 100% means each byte of `name` was skipped, not each byte of the file, and the number reported beside it is a per-column figure. Row-group pruning skips all the columns in an excluded group, so the real read saving is larger than the printed figure. The percentage is a per-column floor, and it is conservative for exactly that reason.

Then there are two different ways to print 0.0%, which look identical and mean opposite things.

A misspelled column never reaches the denominator, because the chunk lookup fails and the group is skipped before any bytes are counted. A chunk with no usable min/max statistics is added to the denominator and then scored as a scan. Both lines read 0.0%, and the verdict cell is the only place that tells you which cause you are looking at: unknown column, or no statistics. Those are not the same finding. One is a typo in your WHERE clause that you can fix in a second, such as `ids = 75` where the column is called `id`. The other is a file written without statistics, and no query you write will ever prune it, and writers ship such files by default when statistics collection is switched off.

A writer creates those statistics once, at write time, and each reader after that inherits the gain or the loss. That single bit of behaviour, per column chunk, changes more than your SQL does. The cell matters more than the percentage beside it.

Explore the full catalog of format and data tools at [elysiatools.com](https://elysiatools.com/en/tools), and if you want to see the pruning verdicts for your own layout, start from the [Data Analysis tools](https://elysiatools.com/en/categories/data-analysis).

A zone map is one bit per row group. A bloom filter is one bit per value. Neither reads your WHERE clause, because both were written into the file before the clause existed. So the pruning you get is the pruning someone else chose to leave you. Before you tune the query, check what resolution the file was built at, and whether anyone spent 96 bytes on the values you keep asking about. What if the honest answer is that nobody did?
