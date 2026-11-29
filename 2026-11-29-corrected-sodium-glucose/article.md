---
title: Why a Sodium of 128 Can Mean 136
---

A man arrives with a glucose of 600 mg/dL and a sodium of 128 mmol/L. I have watched that exact pair get labelled hyponatremia and treated with saline. But the sodium is not the number that matters here: correct for the glucose and it reads 136, squarely normal. The arithmetic takes ten seconds. Knowing which number is real changes what you do next.

A sodium result is a concentration, and a concentration moves when the water moves. That is the whole trick, and it is worth stating plainly before any formula.

Glucose is osmotically active, but it needs insulin to enter most cells. In a patient with a glucose of 600 mg/dL, the glucose stays in the extracellular fluid and pulls water out of the cells toward it. Sodium stays where it was the entire time.

Nothing left the body. The compartment holding the sodium got bigger. According to Adrogué and Madias, writing in the New England Journal of Medicine in 2000, the result is a translocational hyponatremia: the sodium rides the water instead of leaving the body. Each liter of plasma water now carries that same sodium in a larger volume, so the printed concentration falls to 128 while total body sodium holds steady.

## Sodium is a ratio, and glucose moves the denominator

Each sodium result is a fraction: sodium per liter of plasma water. Clinicians read it as a quantity and treat it as a substance, but the lab prints a ratio, and the denominator is the part that glucose can move.

That distinction decides the case above. A sodium of 128 in a euglycemic patient means water excess or sodium loss. A sodium of 128 beside a glucose of 600 means neither, until you remove the dilution.

The correction forces one question: What would this sodium read if the glucose were 100 mg/dL? That is a hypothetical, not a measurement, and it is the honest way to describe the output.

## Two coefficients, twenty-six years apart

Katz published the arithmetic in 1973. The paper title is the argument in miniature: "Hyperglycemia-induced hyponatremia — calculation of expected serum sodium depression." His rule increases the sodium by 1.6 mmol/L for each 100 mg/dL of glucose above 100.

Twenty-six years later, Hillier, Abbott and Barrett measured the factor directly. They reported 2.4, not 1.6, in "Hyponatremia: evaluating the correction factor for hyperglycemia" (Am J Med, 1999). The measured slope is the steeper of the two, and the difference does not stay small.

Both formulas share one shape. That is why the disagreement is easy to miss: corrected sodium = measured sodium + coefficient × (glucose − 100) / 100, with glucose in mg/dL. Only the coefficient changes.

## The formulas disagree by exactly 0.8 per 100 mg/dL

Subtract one coefficient from the other: 2.4 − 1.6 = 0.8. The gap is a straight line in glucose, and you can compute it in your head. One number for the gap: 0.8 mmol/L per 100 mg/dL of glucose above 100.

At 250 mg/dL the two formulas differ by 1.2 mmol/L. At 600 they differ by 4.0. At 1,200 they differ by 8.8, which is most of a treatment category. For example, a sodium of 132 with a glucose of 250 lands at 134.4 under Katz and 135.6 under Hillier: one value below the line, one above it.

Now make it clinical. Take a measured sodium of 128 and ask when each formula stops calling the patient truly hyponatremic. Katz needs a glucose of 537.5 mg/dL to push the corrected value to 135. Hillier clears the same patient at 391.7. Between those two glucose values, one sodium, one patient and one lab print produce two opposite verdicts, 146 mg/dL of glucose apart. For instance, at a glucose of 450 mg/dL the same sodium reads 133.6 under Katz and 136.4 under Hillier: hyponatremic by one method, normal by the other.

## One patient, two verdicts, one number

Use the case the tool ships as its own example: sodium 124, glucose 900 mg/dL, no other abnormality. Katz returns 124 + 1.6 × 8 = 136.8 mmol/L. Hillier returns 124 + 2.4 × 8 = 143.2 mmol/L.

Both land inside the 135–145 band, so both call the patient normal. The category hides the distance the two coefficients create. Katz leaves 8.2 mmol/L of headroom below the 145 ceiling; Hillier leaves 1.8. At the next glucose check, that difference decides whether you are watching a normal value or a free-water deficit.

The same split shows up on the example that most people try first. Sodium 128 with a glucose of 600 gives 136.0 under Katz, the number that makes the clinician relax, and 140.0 under Hillier. The verdict: 136.0 reads normal, 140.0 drifts toward hypernatremia.

## What the corrected number rules in, and what it cannot see

The formula fixes one artifact and leaves another untouched. Translocation is what it corrects: glucose holds water in the extracellular space and dilutes the sodium. Pseudohyponatremia is a different failure, and no coefficient fixes it.

Pseudohyponatremia works differently. A high lipid or protein fraction, such as marked hypertriglyceridemia or a paraprotein, displaces plasma water in the sample, and an indirect ion-selective electrode reads a falsely low sodium while measured osmolality is normal. Correcting for glucose moves that number in the wrong direction, because there was never a dilution to remove.

The coefficient is also a population average, not a physical constant. Katz derived 1.6; Hillier measured 2.4 in the study that followed, and neither is a law of nature. If the glucose is falling under insulin, the correction that was right an hour ago is stale, because the denominator is on its way back.

## Where it breaks: hypoglycemia, and the rounding line

Read the tool's source and two boundaries show up. The first is direction. The formula is linear, so a glucose below the 100 mg/dL baseline makes it subtract: a sodium of 140 with a glucose of 60 returns 139.36 mmol/L. The formula was designed for hyperglycemia, so on the low side it produces a number with no physiological meaning, and nothing in the interface flags it.

The second is precision. The category is assigned to the unrounded value, while the printed number is rounded. Sodium 130 with a glucose of 410 gives 134.96. One decimal place reduces that to a printed 135.0, and the label still reads "Corrected sodium LOW".

Nudge the glucose to 412.5 and the raw value is exactly 135.0, which the tool reports as NORMAL. Read the category and the number together; a display of 135.0 can sit on either side of the line, and only the raw value says which.

## The trend carries more than the single value

DKA and HHS get the correction read twice: once on arrival, once after the glucose starts to fall. The direction is the message. Insulin moves glucose into cells, water follows it back, the denominator shrinks, and a corrected sodium of 136 on arrival should climb as the glucose normalizes.

A corrected sodium that stays flat or drops while the observed glucose falls points the other way. Free water is being lost faster than sodium, and the deficit is growing while the printed glucose looks fine.

I have not seen a study that randomizes fluid strategy on this trend. The argument is mechanistic, and I would treat the direction as a prompt to recheck sodium and glucose together, not as a target to chase.

## One line, two units, no arithmetic

The [Corrected Sodium (Glucose) Calculator](https://elysiatools.com/en/tools/corrected-sodium-glucose) runs both coefficients and prints the 135 and 145 categories side by side. It also takes glucose in mmol/L, which cuts the conversion step when a European lab report lands in front of you.

That conversion is the one place people introduce a 20% error: 33.3 mmol/L is 599.4 mg/dL, not 33.3. Multiply by 18 before the division, because the formula's 100 mg/dL baseline means nothing on a mmol/L scale. Note also that 5.5 mmol/L, the reference printed on the tool's own form, is 99.0 mg/dL — a hair under the baseline, so the formula subtracts 0.016 mmol/L instead of adding. At one decimal place the corrected value is indistinguishable from the measured one.

For a glucose of 900 mg/dL, the [tool page](https://elysiatools.com/en/tools/corrected-sodium-glucose) is faster than a mental 2.4. The rest of the catalog, including the electrolyte and osmolality calculators that share this arithmetic, sits at [Elysia Tools](https://elysiatools.com/en/tools).

The point is not that 136 is the real sodium. It is that 128 and 136 answer two different questions, and only one of them is about water. Next time a sodium looks low beside a glucose of 600, ask what the lab would print if the glucose were 100 — and then decide whether you are treating a sodium problem or a sugar problem.
