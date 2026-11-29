---
title: 2.5 L/s per Person Is Not a CO₂ Dilution Rate
---

<strong>Three numbers describe the same 100 m² office: 50 L/s, 80 L/s, and 167 L/s.</strong> I ran all three through one ventilation calculator, and a factor of 3.3 sits between the smallest and the largest. That spread is not a rounding artifact; it shows what a single label, required outdoor air, can do when it covers three different questions but nobody names which one the room is asking. A ventilation rate is not a quantity you measure. It is an answer to a question you have to name first.

## One air handler, three defensible answers

The [Ventilation Rate Calculator](https://elysiatools.com/en/tools/ventilation-rate-calculator) puts three routines in one form, and that layout carries the value. Mode one runs the ASHRAE 62.1 ventilation-rate procedure: a people component, an area component, and a zone-effectiveness divisor. Mode two applies the older per-person habit, occupants times a rate and nothing else. Mode three asks a dilution question, generation divided by an allowable concentration rise.

Each mode answers a question a different professional asks. The mechanical designer wants the code minimum for a permit. The commissioning agent wants a number the balancer can verify at the hood. The industrial hygienist wants a concentration target for a named gas. Feed all three the same 20-person, 100 m² office and they return 50, 80 and 167 L/s, and the calculator shows each derivation instead of hiding it behind a single box.

## The breathing zone is people plus floor area

The additivity is deliberate, and it shows in the arithmetic. People bring bioeffluents — breath, skin, clothing — so that load scales with headcount. Buildings bring emissions from carpet, paint, adhesive and printer, and those loads persist after the room empties. An unoccupied 100 m² office still carries the 30 L/s area term, which is why the procedure forces you to keep it.

The breathing-zone requirement is one addition. The people part gives Vpz = 2.5 × 20 = 50 L/s, the area part gives Vaz = 0.3 × 100 = 30 L/s, and the sum lands on Vbz = 80 L/s. Run the same inputs and the tool prints the chain: "Vpz=50 L/s, Vaz=30 L/s → Vbz=80 L/s. With Ez=1 → Voz=80 L/s = 288 m³/h = 169.51 CFM." Those three output units are one number in different clothes, and the conversion is exact, 1 L/s = 3.6 m³/h = 2.11888 CFM.

## Ez is a penalty for bad distribution, not a safety factor

Zone air distribution effectiveness answers a narrow physical question: of the air released into the zone, how much reaches the breathing zone before it leaves? Ceiling supply in cooling mode sets the reference at Ez = 1.0. Floor supply under a heating load, or a ceiling diffuser blowing straight into an extract grille, performs worse; according to the standard's published tables, those arrangements land near 0.7 to 0.8.

The calculator divides, Voz = Vbz / Ez, and the direction carries the argument. At Ez = 0.8 the office needs one division: 80 ÷ 0.8 = 100 L/s = 360 m³/h = 211.9 CFM. At 0.7 it needs 114.3 L/s. Poor distribution gets paid for in supply air, because air that short-circuits past the occupied zone burns fan energy without diluting anything. One caution follows: raising Voz helps only if the fresh-air fraction holds at the air handler. More total supply with the outdoor-air damper untouched is recirculation, not ventilation.

## 2.5 L/s will not hold 1000 ppm

Here is the arithmetic behind the 3.3. A sedentary adult generates roughly 0.005 L/s of CO₂. Outdoor air sits near 400 ppm, so a 1000 ppm target leaves a 600 ppm rise, a volume fraction of 0.0006. Divide generation by that fraction and you get 8.33 L/s per person, or 17.7 CFM, and 166.7 L/s for twenty people. The tool reports the chain in one line: "G=0.1 L/s, ΔC=600 ppm → Q=166.6667 L/s = 600 m³/h = 353.15 CFM."

The code number and the sensor number answer different questions. That 2.5 L/s people component is an acceptability floor aimed at body odour as a visitor perceives it on entry. The 1000 ppm figure is a demand-controlled-ventilation trigger, and CO₂ at that level serves as a proxy for exhalation, not a toxicological limit. Asking a CO₂ reading to defend a code-minimum design is the category error, and the ratio between the two sits near 3× for most setpoints. It widens with exertion, because CO₂ output tracks metabolic rate.

## Two contaminant paths, one unit trap

Contaminant mode splits into a gas path and a mass path, and the two are not interchangeable. The gas path takes generation in litres per second and reads the concentration difference as a volume fraction, which ppm already is. The mass path takes generation in mg/s or mg/h and a concentration in mg/m³, then converts cubic metres to litres. The bridge is molar volume: 24.45 L per mole at 25 °C, so mg/m³ = ppm × M / 24.45. For CO₂ that identity puts 1000 ppm at 1800 mg/m³.

Mix the two paths and the answer collapses. I ran one physical case both ways. Ten people at 0.005 L/s each generate 0.1 L/s of CO₂, which weighs 180 mg/s. Against a 600 mg/m³ rise, the mass path returns 0.3 m³/s, which is 300 L/s. Select the gas path, enter 600 as mg/m³, and the same tool returns 0.3 L/s. That factor of 1000 is a real defect in the current gas branch: the conversion produces 0.333 litres per cubic metre and then divides by it as though it were a volume fraction, dropping the final factor of 1000. Until that line is fixed, pair gas generation with ppm or switch to mass units. The unit selectors exist to expose the mismatch; copying the numbers into a spreadsheet removes that guardrail.

## A formaldehyde case the code table cannot reach

Material emissions have no row in the people-and-area procedure, which is where contaminant mode earns its place. Take a desk emitting 3 mg/h of formaldehyde into a room held at 0.1 mg/m³, about 81 ppb. The rate becomes 8.33 × 10⁻⁴ mg/s, and dividing by the concentration gives 8.33 L/s, or 30 m³/h. Ten such desks at 10 mg/h raise the requirement to 27.8 L/s, or 100 m³/h.

Both figures sit far below the office's 288 m³/h, and that ordering carries the useful news. Odour-driven ventilation dominates in dense occupancies; emission-driven ventilation dominates in tight, sparse, heavily furnished rooms. For example, a two-person studio of 30 m² clears the code minimum at 14 L/s while a wall of new cabinetry asks for roughly 30 L/s. Run both modes and you learn which constraint is in charge before anyone sizes a damper.

## Where this calculator should stop

It solves steady state, and buildings do not sit still. A 240 m³ room at 80 L/s has a nominal time constant of 3000 seconds, so a step change in generation takes about 50 minutes to reach 63 percent of its new equilibrium. Start-up after a weekend, a morning paint job, for instance a catered lunch — each one is a transient this steady-state answer cannot see.

Three more limits deserve plain statement. Ez is a table lookup, not a field measurement, so a design that ignores it under-reports, and the per-person mode applies no Ez at all. Occupant counts floor, so 20.9 people bill as 20. And 24.45 L/mol assumes 25 °C at sea-level pressure, an assumption a cold warehouse or a mountain lab breaks at two significant figures.

## What to write on the drawing

Three lines save an argument later. Name the mode and the question it answers. List inputs with units attached: people, floor area, rates, effectiveness, or a generation rate and an allowable concentration. Report the result in L/s, m³/h and CFM so the sheet, the submittal and the balancer's hood agree. The [full tool](https://elysiatools.com/en/tools/ventilation-rate-calculator) runs the arithmetic in one pass, and the [tools index](https://elysiatools.com/en/tools) covers the neighbouring calculators for airflow, pressure and duct sizing.

I began this piece assuming the three modes were three routes to a single answer, and that careful unit handling would make them converge. They do not converge. 50, 80 and 167 L/s are correct answers to different questions, and the only genuine error is answering one and labelling it another. So which question is your room asking: odour, CO₂, or a material emission rate? Name that one first. The arithmetic is the easy part.
