---
title: Two Tm Formulas, 9.6 Degrees Apart — Why It Matters
---

I ran the same 20-nucleotide primer through two Tm formulas this morning and got 60 °C and 50.4 °C. Both equations sit in textbooks and both are still taught in the same week of a molecular biology course. But only one of them knows what your buffer is doing. A melting temperature is not a property of your oligo — it is a property of your oligo in the salt you pipetted.

## The same 20-mer answers to two names

Take ATGCATGCATGCATGCATGC, a 20-mer with 50% GC. The Wallace rule counts bases: Tm = 2 × (A + T) + 4 × (G + C), so 2 × 10 + 4 × 10 = 60 °C. The salt-corrected Sambrook equation weighs the same sequence differently, and Tm = 81.5 + 16.6 × log10[Na⁺] + 0.41 × (%GC) − 600/n resolves at 50 mM sodium to 81.5 − 21.6 + 20.5 − 30 = 50.4 °C. Same molecule, same buffer, 9.6 °C apart.

The two numbers do not converge once you add more data. They disagree because they answer different questions: Wallace asks how many hydrogen bonds hold the duplex together, and Sambrook asks how stable a helix of that composition is inside an ionic environment. Run both through the [oligo melting temperature calculator](https://elysiatools.com/en/tools/oligo-melting-temperature) and it shows them side by side, which is the only reason the gap becomes visible at all.

## The salt term is worth more than the primer's length

Here is the part that surprises people who have not done the arithmetic. The 16.6 × log10[Na⁺] term cuts the estimate by 21.6 °C at a routine 50 mM buffer. The length term, −600/20, cuts it by 30 °C. The buffer moves the answer nearly as much as the sequence length does, and it is the one nobody writes on the tube.

Halving the sodium shifts the estimate by 5 °C, as this measured set shows:

<ul>
<li>20 mM: 43.8 °C. </li>
<li>50 mM: 50.4 °C. </li>
<li>100 mM: 55.4 °C. </li>
<li>500 mM: 67.0 °C. </li>
</ul>

Across the full 20 mM to 1 M span the estimate travels 28.2 °C, almost three times the disagreement between the two formulas. A buffer swap you would not think twice about changes the number further than a formula swap does.

## One extra base lowered the reported Tm

Auto mode switches formulas at 14 nucleotides, and that switch creates a cliff instead of a curve. A 13-mer of AATTGGCCAATTG measured 36 °C by Wallace, and auto mode picks Wallace precisely because the oligo is short. Add one guanine — AATTGGCCAATTGG — and the tool reports 34.6 °C from the salt-corrected equation instead.

Adding a base increased real duplex stability and reduced the printed number. The 14-mer's Wallace value would be 40.0 °C, so the switch removes 5.4 °C of it without announcing the change. This is not a bug in the calculator; it is the documented behavior of a length-based rule, and it is why a 13-mer and a 14-mer with matched GC content should never be compared by their printed Tms.

## Where the crude rule beats the better-looking equation

The M13 forward primer, GTAAAACGACGGCCAGT, makes a useful counterexample. It runs 17 nucleotides at 52.94% GC, and the estimates stack up like this: Wallace gives 52.0 °C, the 600/n equation gives 46.3 °C, and the nearest-neighbor model at 500 nM primer and 50 mM sodium gives 52.8 °C.

The crude rule lands within 0.8 °C of the thermodynamic answer. The salt-corrected formula — the one that looks more rigorous on a lab meeting slide — misses by 6.5 °C. The length term is a fudge factor, and 600/n over-penalizes a 17-mer that a nearest-neighbor model treats as a stack of dinucleotide steps. That gap should force a re-check of any protocol that replaced Wallace with the longer equation on the assumption that complexity buys accuracy.

## The length term nobody agrees on

That 600 is not a physical constant. References print the term as 500/n, 600/n, or 675/n, including the OligoCalc documentation, which writes the same quantity as 41 × (G+C)/n. The tool documents the spread instead of hiding it. At 17 nucleotides those three choices yield 29.4, 35.3, and 39.7 °C of length penalty, a 10.3 °C spread that traces back to which paper a developer read.

I cannot tell you which constant your vendor's page uses, because most product pages never print the equation. What I can report is that the 500/n form reproduces the M13 nearest-neighbor value almost exactly, at 52.2 against 52.8, while 600/n does not. My reading is that 500 was fitted to primers in this length range; treat that as a hypothesis, not a derivation. The equation has been copied forward for four decades, and the copyists never agreed on the constant.

## What neither formula can see

Both equations assume a perfect duplex in a monovalent buffer. The tool lists its assumptions: DNA, no mismatches, no formamide or DMSO, sodium between 0.01 and 1 M. A PCR master mix carrying 2 mM Mg²⁺ is not a 2 mM sodium solution, and neither equation contains a term for the divalent ion.

Neither equation sees sequence order either. GGCC and CGCG are both 100% GC and show measurably different duplex stability, because stacking energy depends on which base sits on which neighbor. That is the whole argument for nearest-neighbor thermodynamics: the model builds the duplex from 16 dinucleotide stacking parameters, terminal initiation terms, and a self-complementarity correction. According to the SantaLucia 1998 study that supplies those parameters, composition alone cannot reproduce a measured Tm, and the [PCR primer Tm calculator](https://elysiatools.com/en/tools/pcr-primer-tm) implements that model while still printing Wallace beside it.

## Three cases where the estimate fails in the wrong direction

Case one is a low-salt wash. At 20 mM the 20-mer above estimates 43.8 °C while Wallace still claims 60 °C. A wash designed at 60 °C overshoots the real duplex by 16 °C and the probe comes off the membrane.

Case two is a long probe, such as a 200-nucleotide capture oligo. The length term shrinks as n grows, so at 200 nucleotides −600/n is worth 3 °C and the equation has collapsed into a GC-only rule. Wallace at that length returns 600 °C for the same molecule, which is why the automatic switch does more work than its label suggests.

Case three is a mismatch. A single internal mismatch moves the melting temperature by about a degree, more when it sits near an end, and neither formula carries a term for it. A mismatch at the 3' end of a primer breaks extension outright, whatever the printed Tm says. If an assay has to separate a one-base difference, both numbers are the wrong instrument.

## What to write next to the number

Write three things beside the value: the method, the sodium concentration, and the length constant. "Tm 50.4 °C (Sambrook, 50 mM Na, 600/n)" is a claim a colleague can reproduce. "Tm 50 °C" is a rumor with a decimal point.

Then use the number for what it does well, and fix the label before you fix the protocol. Tm − 5 °C stays a reasonable annealing start, the 14-nucleotide boundary deserves a second look on any oligo near it, and anything that must discriminate a mismatch belongs in a nearest-neighbor model. For example, an annealing step of 55 °C on a primer whose 600/n Tm is 46.3 °C asks the polymerase to work 9 °C above the melting point, which is worth knowing before you blame the enzyme. Both calculators live in the [Education category](https://elysiatools.com/en/categories/education), and more tools sit at [elysiatools.com](https://elysiatools.com/en/tools).

I began this piece treating Tm as a property of the sequence. It is not — it is a property of the sequence, the salt, and the equation someone chose, and only one of those three travels on the tube label. That is why the useful question at the bench is never "what is this primer's Tm?" but "which buffer, which formula, and which number would move my annealing step?"
