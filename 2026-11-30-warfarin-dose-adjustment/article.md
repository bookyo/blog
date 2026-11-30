---
title: The Warfarin Nomogram Says 5.25 mg. Tablets Do Not Come That Way.
---

<strong>A warfarin nomogram can hand you 5.25 mg a day, and no pharmacy sells that tablet.</strong> The standard ladder for a target INR of 2.0 to 3.0 carries eight bands and one override, and it moves the weekly total by a percentage before dividing by seven. That division is where a dosing rule meets a blister pack — but the mismatch is not a defect in the calculator. It is the seam between a rule and a schedule.

## Eight bands, one override, and one fixed target

The inputs are short: current INR, an optional weekly dose in milligrams, and a checkbox for serious bleeding. That checkbox overrides the ladder at any INR, and it returns hold warfarin, vitamin K₁ 5–10 mg IV over 20–30 minutes, and 4-factor PCC, with FFP at 15–30 mL/kg when PCC is unavailable.

Leave the box clear and the INR alone picks the cell:

<ul>
<li>Below 1.5: increase the weekly total by 10% to 20%, recheck in 3 to 7 days. </li>
<li>1.5 to 1.9: increase by 5% to 15%, recheck in 7 days. </li>
<li>2.0 to 3.0: no change, recheck at 4 weeks. </li>
<li>3.1 to 3.5: decrease by 5% to 15%, recheck in 7 days. </li>
<li>3.6 to 4.0: decrease by 10% to 20%, recheck in 3 to 7 days. </li>
<li>4.1 to 4.4: hold 0 or 1 dose and cut about 20%, recheck in 3 to 5 days. </li>
<li>4.5 to 10: hold warfarin, consider vitamin K₁ 1–2.5 mg by mouth, recheck in 24 hours. </li>
<li>Above 10: hold warfarin, give vitamin K₁ 2.5–5 mg by mouth, recheck in 24 hours. </li>
</ul>

Each band answers how far to move. The recheck column answers something else: when the answer can be trusted. A 10% change with a 24-hour recheck is a different instruction in kind from a 10% change with a four-week recheck, and the ladder carries both.

The in-range cell is the one that reads oddly on a screen: "no change; continue current maintenance dose." Seven of the eight cells exist to bring a value back to that sentence, and the eighth cell is the sentence itself.

## Percentages scale with the dose. Milligrams do not.

A fixed step of 5 mg a week would overshoot a patient on 14 mg and stall one on 70 mg. The percentage band fixes that: 20% of a 14 mg week is 2.8 mg, and 20% of a 70 mg week is 14 mg. The rule keeps its proportional shape across the whole range.

The cost lands at the small end. On a 14 mg week, the 5% and 15% ends of one band span 14.7 to 16.1 mg, so both ends round into one extra milligram. Two numbers from a single band, one dispensed week. The band is a corridor, not a coordinate, and this is the first place the data has to say so.

## The arithmetic stops at INR 4.1

A concrete new weekly and daily dose appears only for bands written as a two-ended range. Five cells qualify, counting the no-change one. Enter 35 mg with an INR of 3.8 and the output is 28.0 to 31.5 mg a week, 4.0 to 4.5 mg a day.

For example, enter the same 35 mg with an INR of 4.2 and the numbers vanish. That cell is written as roughly 20% below with no range, so the multiplication is skipped and the tool reports the string "Hold + reduce" with no milligrams attached to it. The behavior is honest — a hold is not a dose — but it means the last three cells hand you an action and no arithmetic.

That matters before you read a blank field as a bug. Nothing failed; the ladder stopped because the next instruction is a pause. The output in those cells is a data record of category, action, percentage label, vitamin K, and recheck — five fields, zero milligrams.

## Two boundary seams, only one of them clinical

At 4.4 the output is hold 0 or 1 dose, cut about 20%, recheck in 3 to 5 days, no vitamin K. At 4.5 it adds vitamin K₁ 1–2.5 mg by mouth and pulls the recheck to 24 hours. A tenth of an INR buys a drug and a shorter leash.

Why there and not lower: according to the 9th edition of the ACCP guidance (Holbrook and colleagues, Chest 2012), an INR above target and a high INR are separated by a threshold, and a threshold cannot see a slope. A slow drift to 4.8 and a jump from 2.4 to 4.8 land in the same cell.

The second seam is smaller and mechanical. Type 3.05 and the tool answers with the 3.1 to 3.5 action. Type 4.45 and it answers with the 4.5 to 10 instruction, vitamin K included, though the label says the value sits below the band. The names run to one decimal and the branches are strict thresholds, so a value between two tenths drops into the next cell down.

Most labs report INR to one decimal, which keeps the artifact quiet in practice. A lab that reports two can land a value of 4.45 in the high band, and that is the one case where the seam carries clinical weight, because the answer adds vitamin K.

## Four INRs on the same 35 mg week

Same weekly dose, four readouts:

<ul>
<li>INR 1.2: 38.5 to 42.0 mg a week, 5.5 to 6.0 mg a day, recheck in 3 to 7 days. </li>
<li>INR 1.7: 36.75 to 40.25 mg a week, 5.25 to 5.75 mg a day, recheck in 7 days. </li>
<li>INR 2.6: 35 mg a week, 5.0 mg a day, recheck at 4 weeks. </li>
<li>INR 3.8: 28.0 to 31.5 mg a week, 4.0 to 4.5 mg a day, recheck in 3 to 7 days. </li>
</ul>

In the case of one 35 mg week, two patterns show up in that block. The magnitude is asymmetric when measured from the target: a 0.3 miss below the range moves the week by 1.75 to 5.25 mg, while an 0.8 miss above it moves the week by 3.5 to 7 mg. And only the in-range row escapes arithmetic entirely, which is the row most patients reach and the row with the cheapest instruction.

## 36.75 mg is not a prescription yet

Here the arithmetic hands off. 36.75 mg a week divides to 5.25 mg a day, and warfarin ships as 1, 2, 2.5, 3, 4, 5, 6, 7.5 and 10 mg tablets. No combination of whole tablets produces 5.25 mg a day for seven days.

The fix is a weekly schedule, not a decimal. 37.5 mg sits inside the band and inside a pillbox: six 5 mg tablets plus one 7.5 mg tablet. In the 28.0 to 31.5 band, 30 mg works as five days at 4 mg and two days at 5 mg. Both are legal answers, and neither appears in the calculator's output; a weekly total has to break into seven days, and no software step does that part.

That is the tool's first honest gap, and I would not want it closed. The pillbox depends on the strengths a pharmacy stocks, on who fills the box, and on whether the patient splits tablets at all. A program that picked the schedule would be inventing constraints it cannot see.

## Where the ladder refuses to work

The band set is valid for adult maintenance therapy at steady state, with a target of 2.0 to 3.0. It is not designed for induction at the start of therapy, for overlap with heparin or a DOAC, or for perioperative bridging. In the case of a mechanical mitral valve, where the target often runs 2.5 to 3.5, a different nomogram has to replace this one.

I read the source instead of guessing at any of that. The file states those assumptions above the code, cites the ACCP 9th edition and the University of Washington anticoagulation clinic nomogram, and labels its own output as not medical advice.

The second gap is mine. I have not run a study against a prospective cohort, and I would not claim otherwise: a nomogram transposed from a guideline inherits the guideline's research and none of its own. What I verified is narrower and still useful — that the bands, the percentages, the thresholds and the missing dose arithmetic above 4.1 are exactly what the published guidance puts there. The nomogram is a benchmark, and a benchmark is not a trial.

## Write down the number inside the range

A band hands you a corridor, and the corridor is the part of the decision the tool leaves open. Pick a number inside it, record that number next to the INR that produced it, and the next visit has data to compare against instead of a fresh guess. For instance, 37.5 mg beside an INR of 1.7 is a decision someone can defend; 37.5 mg with no INR beside it is folklore.

This is the discipline the ladder rewards. Two clinics can both follow the same nomogram correctly and choose 37.5 mg or 40 mg from the same corridor; six weeks later, only the one that wrote the number down can show whether the corridor held.

The calculator lives at [Elysia Tools](https://elysiatools.com/en/tools/warfarin-dose-adjustment), next to a urine anion gap calculator that applies the same corridor logic to a different fluid: [Elysia Tools](https://elysiatools.com/en/tools/anion-gap-renal). Health calculators sit under [the health category](https://elysiatools.com/en/categories/health), and the wider catalog starts at [elysiatools.com](https://elysiatools.com/en/tools).

I came to this calculator expecting the multiplication to be the hard part. It is not; five cells and a divide-by-seven are the easy section. The hard part is the seam at 4.5, where a number stops being a dose and becomes a holding pattern. If the ladder leaves you with one question, make it this: was the reading worth acting on at all? The nomogram can answer how much. It cannot answer whether.
