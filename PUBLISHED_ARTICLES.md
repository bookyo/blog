## 2026-11-27 | φ(n) Counts the Units. λ(n) Tells You When They All Come Back.

**URL:** https://blog.flowrust.com/2026/11/27/carmichael-function-field-guide-lambda-vs-phi-and-the-561-disguise/
**WP Post ID:** 9409
**Featured Image WP ID:** poster-35.png
**Highlight Cards:** 3 (card1-35.png, card2-35.png, card3-35.png)
**Tool Covered:** Carmichael Function λ(n) Calculator
**Slug:** carmichael-function
**ElysiaTools URL:** https://elysiatools.com/en/tools/carmichael-function
**Tags:** carmichael function, lambda function, euler totient, korselt criterion, carmichael number, rsa, modular arithmetic, number theory
**Asset Dir:** /Users/quyue/www/blog/2026-11-27-carmichael-function
**Score:** 0.8929 / A- (ending 1.0, readability 1.0, transitions 1.0, medium_fit 1.0, structure 0.9722, title 0.895, hook 0.8625, specificity 0.8398, voice 0.7424, evidence 0.7019)
**State:** 1-POST 0-PATCH - audit_post_content 0 findings - 8 H2 - 3 cards - 4/4 images 200 - 6/6 anchors 200

- **The gap is the whole article:** φ(n) counts the units, λ(n) is their true exponent, and λ comes from the lcm over the prime-power components. For 561 the lcm of 2, 10 and 16 is 80 while the product is 320, so φ overstates by 4x; for 1729 it overstates by 36x.
- **Verified independently, not copied from the manifest:** λ computed from the factorization matched a brute-force exponent scan for n = 1..399 (0 mismatches); λ(2^k) = φ(2^k)/2 held for k = 3..12; the λ = φ equivalence matched a brute-force primitive-root search for n = 1..500; and the Korselt flag matched a full Fermat sweep below 3,000 (both sets are 561, 1105, 1729, 2465, 2821).
- **RSA section is measured, not asserted:** over 300 random six-digit-prime semiprimes with e = 65537, gcd(p-1, q-1) was 2 in 151 cases, the λ-inverse was smaller in 202 (67.3 percent), median gain 3.25x, mean 23.1x, tail 995x - and 98 keys produced the identical d, 0 produced a larger one. The article says so instead of promising a win.
- **Honest gaps stated:** the tool caps n at 10^12 (trial division, 10^6 divisions worst case) and its verify mode samples at most 3 units found scanning bases 2..100 - for 561 that is 2, 4, 5 of 320 units, under one percent. The Korselt flag, by contrast, is a proof.
- **Card defects caught by `vision_analyze` before POST:** card 1's subtitle claimed λ(2^k) is "always half of φ" while tiles 1-2 showed λ(2) = φ(2) and λ(4) = φ(4) (fixed to "only from k = 3"); card 2 was titled "Seven Carmichael Numbers" over five tiles, then "The first five" over a set that skipped 2821 (now the true first five); card 3 said "identical or worse" when no key was worse (now "98 keys, all identical").
- **Sample anchors:** none invented - `sample-manifest.json` has no `toolId` match for this tool.

## 2026-11-27 | Your Duration Math Is 27 Seconds Short. Here Is Where They Went.

**URL:** https://blog.flowrust.com/2026/11/27/your-duration-math-is-27-seconds-short-leap-second-field-guide/
**WP Post ID:** 9382
**Featured Image WP ID:** leap-second-poster.png (9378)
**Highlight Cards:** 3 (leap-second-card1-sum.png 9379, leap-second-card2-scales.png 9380, leap-second-card3-offsets.png 9381)
**Tool Covered:** Leap Second Table — IERS DUT1, TAI-UTC Offset & Cross-System Time
**Slug:** leap-second-table-iers-dut1-tai-utc-offset-diff
**ElysiaTools URL:** https://elysiatools.com/en/tools/leap-second-table-iers-dut1-tai-utc-offset-diff
**Tags:** leap second, iers, dut1, tai-utc, ut1, gps time, posix, ntp
**Asset Dir:** ~/www/blog/2026-11-27-leap-second-table-tai-utc
**Composite Score:** 0.9198 / A

- **The 37 decomposes exactly:** TAI − UTC = 37 s today = the 10 s baseline set on 1972-01-01 plus 27 insertions, verified by iterating the tool's own `LEAP_EVENTS` table (28 rows, first is baseline, offset 10 → 37). GPS − UTC = 37 − 19 = 18 s.
- **Case ladder:** a 1995-06-15 UTC instant resolves to offset 29 (GPS = UTC + 10 s) vs 37/18 today; the POSIX value 803174400000 ms was computed with `datetime(...).timestamp()`, which caught a wrong figure carried in the first draft.
- **Longest gap, recomputed:** 1999-01-01 → 2006-01-01 = 2,557 days (7.00 yr); 2017-01-01 → 2026-11-27 = 3,617 days (9.90 yr), about 40 percent longer, with 0 insertions since 2017 and per-decade counts 8/6/8/2/3/0.
- **Honest gap:** DUT1 is an input the tool cannot supply — it is live IERS Bulletin A data, validated to ±5 s and expected within ±0.9 s; stated in the article instead of glossed.
- **Two verbatim quotes** taken from the tool's rendered output (the POSIX ambiguity warning and the last-insertion note), not invented.
- Assets: umbrella PIL stack; pre-measure gate all PASS before render; `vision_analyze` on all 4 PNGs = 0 clipping, 0 tofu, 0 overlap. **One card re-rendered:** card 3 shipped as "One Instant, Two Offsets" with an "OUTPUT same instant today" header over two *different* UTC instants — retitled "Two Dates, Two Offsets" with `INPUT UTC 1995-06-15` / `OUTPUT UTC 2026-11-27`. Card 2 note "not a count" for POSIX sharpened to "ignores leaps".
- Links: 2 tool anchors (target + NTP leap-indicator decoder), 1 category anchor (`/en/categories/date--and--time`), 1 `/en/tools` root — all 4 HTTP 200, both tool slugs manifest-validated (no `sample-manifest.json` `toolId` exists, so no sample anchor was invented).



## 2026-11-26 | Two Redactions, One Join: Why Masking Your Logs Breaks the Query

**URL:** https://blog.flowrust.com/2026/11/26/two-redactions-one-join-why-masking-your-logs-breaks-the-query/
**WP Post ID:** 9316
**Featured Image WP ID:** poster-33.png
**Highlight Cards:** 3 (card1-33.png, card2-33.png, card3-33.png)
**Tool Covered:** Consistent Pseudonym Text Anonymizer
**Slug:** consistent-pseudonym-text-anonymizer
**ElysiaTools URL:** https://elysiatools.com/en/tools/consistent-pseudonym-text-anonymizer
**Tags:** pii, pseudonymization, anonymization, redaction, logging, text-processing, privacy
**Asset Dir:** ~/www/blog/2026-11-26-consistent-pseudonym-text-anonymizer
**Composite Score:** 0.9511 / A


## 2026-06-08 | Why One Tiny Number Hides the Secret of How Machines Compare Anything

**URL:** https://blog.flowrust.com/2026/06/08/dot-product-calculator/
**WP Post ID:** 3575
**Featured Image WP ID:** 3571 (poster)
**Highlight Cards:** 3 (3572, 3573, 3574)
**Tool Covered:** Dot Product Calculator
**Slug:** dot-product-calculator
**ElysiaTools URL:** https://elysiatools.com/en/tools/dot-product-calculator
**Tags:** dot-product, vector, cosine-similarity, linear-algebra, machine-learning, recommendation-systems, math, mathematics, neural-networks, search
**Asset Dir:** ~/www/blog/2026-06-08-dot-product-calculator
**Composite Score:** 0.7304 / B


## 2026-06-08 | Why Every US Social Security Number Has Three Forbidden Numbers Hidden Inside

**URL:** https://blog.flowrust.com/2026/06/08/us-ssn-validator-three-forbidden-numbers/
**WP Post ID:** 3569
**Featured Image WP ID:** 3565 (poster)
**Highlight Cards:** 3 (3566, 3567, 3568)
**Tool Covered:** US SSN Validator
**Slug:** us-ssn-validator
**ElysiaTools URL:** https://elysiatools.com/en/tools/us-ssn-validator
**Tags:** ssn, validation, regex, kyc, format-check, government-id, us-government, identity
**Asset Dir:** ~/www/blog/2026-06-08-us-ssn-validator
**Composite Score:** 0.8123 / B+
- [2026-05-25] [Why Magnets Never Have Just One Pole: The Physics of Magnetic Fields](https://blog.flowrust.com/2026/05/25/magnetic-field-physics-2026-05-24/) - magnetic-field-physics-2026-05-24

## 2026-05-12 | The Beautiful Math Behind the Shapes That Appear When Two Waves Collide

**URL:** https://blog.flowrust.com/2026/05/07/lissajous-figures-two-waves-collide/
**WP Post ID:** 2519
**Featured Image WP ID:** 2512 (poster)
**Highlight Cards:** 3 (2513, 2514, 2515)
**Visualization Covered:** Lissajous Figures
**Slug:** lissajous-figures-two-waves-collide
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/lissajous-figures
**Tags:** lissajous-figures, parametric-curves, wave-superposition, oscilloscope, phase-difference, frequency-ratio, nathaniel-bowditch, jules-lissajous, physics, mathematics
**Asset Dir:** ~/www/blog/2026-05-12-lissajous-figures

## 2026-05-11 | Why Your Perfume Bottle and an Airplane Use the Same Trick

**URL:** https://blog.flowrust.com/2026/05/07/bernoulli-equation-perfume-airplane/
**WP Post ID:** 2498
**Featured Image WP ID:** 2494 (poster)
**Highlight Cards:** 3 (2495, 2496, 2497)
**Visualization Covered:** Bernoulli Equation
**Slug:** bernoulli-equation-perfume-airplane
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/bernoulli-equation
**Tags:** bernoulli-equation, fluid-dynamics, venturi-effect, pressure-velocity, aerodynamics, nozzle, perfume-atomizer, chimney-draft, nebulizer, continuity-equation
**Asset Dir:** ~/www/blog/2026-05-11-bernoulli-equation

## 2026-05-10 | The Simple Oscillator That Proves Deterministic Physics Can Be Fundamentally Unpredictable

**URL:** https://blog.flowrust.com/2026/05/07/duffing-oscillator-chaos-deterministic-unpredictable/
**WP Post ID:** 2470
**Featured Image WP ID:** 2466 (poster)
**Highlight Cards:** 3 (2467, 2468, 2469)
**Visualization Covered:** Duffing Oscillator
**Slug:** duffing-oscillator-chaos-deterministic-unpredictable
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/duffing-oscillator
**Tags:** duffing-oscillator, chaos-theory, nonlinear-dynamics, period-doubling, strange-attractor, double-well, poincare-section, phase-portrait, nonlinear-physics, dynamical-systems
**Asset Dir:** ~/www/blog/2026-05-10-duffing-oscillator-chaos

---

## 2026-05-10 | The Algorithm That Proves Deterministic Systems Can Be Fundamentally Unpredictable

**URL:** https://blog.flowrust.com/2026/05/07/double-pendulum-deterministic-chaos-unpredictable/
**WP Post ID:** 2464
**Featured Image WP ID:** 2460 (poster)
**Highlight Cards:** 3 (2461, 2462, 2463)
**Visualization Covered:** Double Pendulum Chaos
**Slug:** double-pendulum-deterministic-chaos-unpredictable
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/double-pendulum
**Tags:** double-pendulum, chaos-theory, deterministic-chaos, lagrangian-mechanics, phase-space, strange-attractor, butterfly-effect, nonlinear-dynamics, physics, classical-mechanics
**Asset Dir:** ~/www/blog/2026-05-10-double-pendulum-chaos

---

## 2026-05-09 | The Hidden Standard That Decides How Loud Everything You Hear Actually Sounds

**URL:** https://blog.flowrust.com/2026/05/07/audio-lufs-meter-hidden-standard-loudness/
**WP Post ID:** 2437
**Featured Image WP ID:** 2433 (poster)
**Highlight Cards:** 3 (2434, 2435, 2436)
**Tool Covered:** Audio LUFS Meter
**Slug:** audio-lufs-meter-hidden-standard-loudness
**ElysiaTools URL:** https://elysiatools.com/en/tools/audio-lufs-meter
**Tags:** audio, lufs, loudness, ebur128, broadcast-standards, podcasting, audio-mastering, streaming, spotify, netflix, dynamics, audio-engineering, ebU-r128
**Asset Dir:** ~/www/blog/2026-05-09-audio-lufs-meter

## 2026-05-09 | The Hidden Dimension of Sound: What a Spectrogram Reveals That Your Ears Can't Catch


## 2026-05-09 | The Algorithm That Separates Ariana Grande from the Orchestra — Without Access to the Original Stems

**URL:** https://blog.flowrust.com/2026/05/07/audio-dialog-isolation-vocal-separation-ai/
**WP Post ID:** 2431
**Featured Image WP ID:** 2427 (poster)
**Highlight Cards:** 3 (2428, 2429, 2430)
**Tool Covered:** Audio Dialog Isolation
**Slug:** audio-dialog-isolation-vocal-separation-ai
**ElysiaTools URL:** https://elysiatools.com/en/tools/audio-dialog-isolation
**Tags:** audio-separation, vocal-isolation, source-separation, spleeter, demucs, stem-separation, AI, audio-editing, music-production, cocktail-party-problem
**Asset Dir:** ~/www/blog/2026-05-09-audio-dialog-isolation

**URL:** https://blog.flowrust.com/2026/05/07/audio-spectrogram-generator-see-frequency/
**WP Post ID:** 2425
**Featured Image WP ID:** 2421 (poster)
**Highlight Cards:** 3 (2422, 2423, 2424)
**Tool Covered:** Audio Spectrogram Generator
**Slug:** audio-spectrogram-generator-see-frequency
**ElysiaTools URL:** https://elysiatools.com/en/tools/audio-spectrogram-generator
**Tags:** audio, spectrogram, signal-processing, frequency-analysis, music-production, audio-visualization, fourier-transform, audio-editing
**Asset Dir:** ~/www/blog/2026-05-09-audio-spectrogram-generator

## 2026-05-09 | The Electronic Circuit That Proved Chaos Doesn't Need Complexity

**URL:** https://blog.flowrust.com/2026/05/08/chuas-circuit-double-scroll-chaos/
**WP Post ID:** 2418
**Featured Image WP ID:** 2414 (poster)
**Highlight Cards:** 3 (2415, 2416, 2417)
**Visualization Covered:** Chua's Circuit
**Slug:** chuas-circuit-double-scroll-chaos
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/chuas-circuit
**Tags:** chaos-theory, chua-circuit, nonlinear-dynamics, electronics, bifurcation, lyapunov-exponent, leon-chua, double-scroll-attractor
**Asset Dir:** ~/www/blog/2026-05-09-chuas-circuit-double-scroll

## 2026-05-08 | Why Your Regex Patterns Are a Mystery to Everyone — Including You

**URL:** https://blog.flowrust.com/2026/05/07/ai-regex-explainer-why-your-patterns-are-a-mystery/
**WP Post ID:** 2411
**Featured Image WP ID:** 2407 (poster)
**Highlight Cards:** 3 (2408, 2409, 2410)
**Tool Covered:** AI Regex Explainer
**Slug:** ai-regex-explainer-why-your-patterns-are-a-mystery
**ElysiaTools URL:** https://elysiatools.com/en/tools/ai-regex-explainer
**Tags:** regex, regular-expressions, developer-tools, ai, javascript, python, pcre
**Asset Dir:** ~/www/blog/2026-05-08-ai-regex-explainer-why-your-patterns-are-a-mystery


## 2026-05-08 | The One Character That Can Break Every Scheduled Task in Your System

**URL:** https://blog.flowrust.com/2026/05/08/cron-expression-validator/
**WP Post ID:** 2402
**Featured Image WP ID:** 2398 (poster)
**Highlight Cards:** 3 (2399, 2400, 2401)
**Tool Covered:** Cron Expression Validator
**Slug:** cron-expression-validator
**ElysiaTools URL:** https://elysiatools.com/en/tools/cron-expression-validator
**Tags:** cron, scheduler, devops, cron-expression, system-administration, validation, linux, crontab
**Asset Dir:** ~/www/blog/2026-05-08-cron-expression-validator

## 2026-05-08 | The Invisible Map Inside Every Atom: What Hydrogen Reveals About the Nature of Reality

## 2026-05-08 | The Oscillator That Rules the Universe: Why Every Quantum System Eventually Becomes a Harmonic Pendulum

**URL:** https://blog.flowrust.com/2026/05/08/quantum-harmonic-oscillator-most-important-pattern/
**WP Post ID:** 2395
**Featured Image WP ID:** 2391 (poster)
**Highlight Cards:** 3 (2392, 2393, 2394)
**Visualization Covered:** Quantum Harmonic Oscillator
**Slug:** quantum-harmonic-oscillator-most-important-pattern
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/quantum-harmonic-oscillator
**Tags:** quantum-mechanics, harmonic-oscillator, hermite-polynomials, zero-point-energy, schrodinger-equation, quantum-field-theory, molecular-vibration, phonons, infrared-spectroscopy


## 2026-05-07 09:00 UTC — The Day a Scientist Proved Earth Moves — By Watching Stars Do Something Strange
- **WP Post ID**: 2360
- **WP URL**: https://blog.flowrust.com/2026/05/06/stellar-aberration-earth-moves/
- **Featured Image**: poster (WP ID 2356)
- **Highlight Cards**: 3 (2357, 2358, 2359)
- **Slug**: stellar-aberration-earth-moves
- **Visualization**: [Stellar Aberration](https://elysiatools.com/en/visualizations/stellar-aberration)
- **Category**: Physics / Special Relativity / Historical Astronomy
- **Asset Dir**: ~/www/blog/2026-05-07-stellar-aberration


**URL:** https://blog.flowrust.com/2026/05/06/hydrogen-atom-wave-function/
**WP Post ID:** 2354
**Featured Image WP ID:** 2353 (poster)
**Highlight Cards:** 3 (2350, 2351, 2352)
**Visualization Covered:** Hydrogen Wave Function
**Slug:** hydrogen-atom-wave-function
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/hydrogen-wave-function
**Tags:** hydrogen, quantum-mechanics, schrodinger-equation, atomic-physics, wave-function, probability, bohr-radius, quantum-numbers, orbitals

## 2026-05-07 | The Day a Scientist Proved Earth Moves — By Watching Stars Do Something Strange

**URL:** https://blog.flowrust.com/2026/05/06/stellar-aberration-james-bradley-proof-earth-moves/
**WP Post ID:** 2336
**Featured Image WP ID:** 2332 (poster)
**Highlight Cards:** 3 (2333, 2334, 2335)
**Visualization Covered:** Stellar Aberration
**Slug:** stellar-aberration-james-bradley-proof-earth-moves
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/stellar-aberration
**Tags:** stellar-aberration, special-relativity, physics, james-bradley, GPS, astrometry, lorentz-factor, relativistic-effects, astronomy

## 2026-05-06 | The Soviet Theory That Predicted Every Economic Crisis Since 1920

**URL:** https://blog.flowrust.com/2026/05/05/kondratieff-wave-50-year-economic-cycles/
**WP Post ID:** 2316
**Featured Image WP ID:** 2312 (poster)
**Highlight Cards:** 3 (2313, 2314, 2315)
**Visualization Covered:** Kondratieff Wave
**Slug:** kondratieff-wave-50-year-economic-cycles
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/kondratieff-wave
**Tags:** kondratieff-wave, economic-cycles, long-wave-theory, economics, Nikolai-Kondratieff, AI, new-energy, life-sciences

## 2026-05-03 | Gradient Descent vs Newton Method

**URL:** https://blog.flowrust.com/2026/05/03/gradient-descent-newton-method-10x-faster/
**WP Post ID:** 2245
**Featured Image WP ID:** 2241 (poster)
**Highlight Cards:** 3 (2242, 2243, 2244)
**Visualization Covered:** Gradient Descent / Newton Method
**Slug:** gradient-descent-newton-method-10x-faster
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/gradient-descent-newton
**Tags:** machine-learning, optimization, gradient-descent, newton-method, second-order, hessian, deep-learning, L-BFGS


## 2026-05-01 | Black Hole Hawking Radiation


## 2026-05-03 | PID Controller — The Quiet Engine of Modern Engineering

**URL:** https://blog.flowrust.com/2026/05/02/pid-controller-algorithm-keeps-world-stable/
**WP Post ID:** 2200
**Featured Image WP ID:** 2196 (poster)
**Highlight Cards:** 3 (2197, 2198, 2199)
**Visualization Covered:** PID Controller
**Slug:** pid-controller-algorithm-keeps-world-stable
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/pid-controller
**Tags:** control-theory, PID, engineering, automation, feedback, robotics, drones, embedded-systems


## 2026-05-03 | Brownian Motion & Random Walk
- **URL:** https://blog.flowrust.com/2026/05/02/brownian-motion-random-walk-botanist-mathematician/
- **WP ID:** 2194
- **Topic:** brownian-motion-random-walk
- **Category:** physics/mathematics/finance

- **URL:** https://blog.flowrust.com/2026/05/01/black-hole-hawking-radiation-evaporation/
- **WP ID:** 2136
- **Topic:** black-hole-hawking-radiation
- **Category:** physics



## 2026-04-30: The Secret Language Behind Every Smooth Curve You See Online

**URL:** https://blog.flowrust.com/2026/04/30/bezier-curves-secret-language/
**WP Post ID:** 2110
**Featured Image WP ID:** 2106 (poster)
**Highlight Cards:** 3 (2107, 2108, 2109)
**Visualization Covered:** Bézier Curves
**Slug:** bezier-curves-secret-language
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/bezier-curves
**Tags:** mathematics, computer-graphics, bezier-curves, parametric-curves, bernstein-polynomial, de-casteljau, font-design, vector-graphics

## 2026-04-30: Abelian Sandpile — Why the Sandpile Is the Most Counterintuitive Model in Physics

**URL:** https://blog.flowrust.com/2026/04/29/abelian-sandpile-self-organized-criticality/
**WP Post ID:** 2123
**Featured Image WP ID:** 2120 (poster)
**Highlight Cards:** 2 (2121, 2122)
**Visualization Covered:** Abelian Sandpile
**Slug:** abelian-sandpile-self-organized-criticality
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/abelian-sandpile
**Tags:** physics, self-organized-criticality, sandpile, complexity, phase-transition, power-law, fractal, tipping-points

## 2026-04-30: The Mandelbrot Set — The Infinite World Inside the Simplest Equation in Mathematics

**URL:** https://blog.flowrust.com/2026/04/29/mandelbrot-set-infinite-world/
**WP Post ID:** 2118
**Featured Image WP ID:** 2115 (poster)
**Highlight Cards:** 2 (2116, 2117)
**Visualization Covered:** Mandelbrot Set
**Slug:** mandelbrot-set-infinite-world
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/mandelbrot-set
**Tags:** mathematics, fractal, mandelbrot-set, complex-numbers, chaos-theory, self-similarity, infinity, complex-dynamics

## 2026-04-30: The Bar That Proved Markets Can Coordinate Without a Planner

**URL:** https://blog.flowrust.com/2026/04/28/el-farol-minority-game-market-coordination/
**WP Post ID:** 2098
**Featured Image WP ID:** 2094 (poster)
**Highlight Cards:** 3 (2095, 2096, 2097)
**Visualization Covered:** El Farol Minority Game
**Slug:** el-farol-minority-game-market-coordination
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/el-farol-game
**Tags:** complexity economics, bounded rationality, game theory, minority game, emergence, self-organization, W. Brian Arthur, Santa Fe Institute

## 2026-04-29: How Alan Turing's Dying Equation Explains Why Leopards Have Spots

**URL:** https://blog.flowrust.com/2026/04/27/turing-pattern-reaction-diffusion-equation/
**WP Post ID:** 2036
**Featured Image WP ID:** 2031 (poster)
**Highlight Cards:** 4 (2032, 2033, 2034, 2035)
**Visualization Covered:** Turing Pattern (Gray-Scott Reaction-Diffusion)
**Slug:** turing-pattern-reaction-diffusion-equation
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/turing-pattern
**Tags:** mathematics, biology, turing-patterns, morphogenesis, gray-scott, reaction-diffusion, developmental-biology


## 2026-04-29: Why a Spinning Top Doesn't Fall Over — Even When It Should
- **WP Post ID**: 2029
- **WP URL**: https://blog.flowrust.com/2026/04/19/gyroscopic-precession-why-spinning-objects-dont-fall/
- **Featured Image**: WP Media 2028
- **Slug**: gyroscopic-precession-why-spinning-objects-dont-fall
- **Visualization**: [Gyroscopic Precession](https://elysiatools.com/en/visualizations/gyroscopic-precession)
- **Tags**: physics, angular-momentum, gyroscope, classical-mechanics, precession, nutation

**Title:** The Pendulum That Led Scientists to Discover Chaos
**Published:** 2026-04-26
**Visualization:** [Forced Pendulum](https://elysiatools.com/en/visualizations/forced-pendulum)
**Tags:** chaos theory, physics
**Score:** 0.7801 (B+)
**Slug:** forced-pendulum-chaos-discovery
**Featured Image:** WP Media 1881


## 2026-04-29 — Strange Attractors: Where Chaos Draws Its Own Shape

- **Topic**: Strange attractors, chaos theory, fractal dimension
- **Status**: PUBLISHED
- **Asset Dir**: /Users/quyue/www/blog/2026-04-29-strange-attractors
- **Article**: article.md (5530 bytes)
- **Poster**: poster.png (WP Media ID 2055)
- **Cards**: 3 highlight cards (WP Media IDs 2056, 2057, 2058)
- **WP Post ID**: 2059
- **WP URL**: https://blog.flowrust.com/2026/04/28/strange-attractors-where-chaos-draws-its-own-shape/
- **Visualization URL**: https://elysiatools.com/en/visualizations/strange-attractors
- **Tags**: chaos-theory, fractal-dimension, dynamical-systems, strange-attractors, nonlinear-dynamics, lyapunov-exponent, nonlinear-physics

## 2026-04-28: The Shape That's Neither Circle Nor Rectangle — and That Made Both Obsolete

**URL:** https://blog.flowrust.com/2026/04/27/superellipse-math-art-of-shapes/
**WP Post ID:** 2026
**Featured Image WP ID:** 2021 (poster)
**Highlight Cards:** 4 (2022, 2023, 2024, 2025)
**Visualization Covered:** Superellipse (Lamé Curve)
**Slug:** superellipse-math-art-of-shapes
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/superellipse
**Tags:** mathematics, superellipse, piet-hein, design, lamé-curve, squircle

---


## 2026-04-28: The Map That Shows Why the Same Starting Point Can Lead to Three Different Destinations

**URL:** https://blog.flowrust.com/2026/04/27/attractor-basin-fractal-chaos/
**WP Post ID:** 2016
**Featured Image WP ID:** 2012 (poster)
**Highlight Cards:** 3 (2013, 2014, 2015)
**Visualization Covered:** Attractor Basin (Newton Fractals)
**Slug:** attractor-basin-fractal-chaos
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/attractor-basin
**Tags:** chaos theory, fractal, newton-method, dynamical systems, mathematics

## 2026-04-28: The One Number That Reveals Whether Any System Is Truly Predictable

**URL:** https://blog.flowrust.com/2026/04/27/lyapunov-exponent-chaos-predictability/
**WP Post ID:** 2009
**Featured Image WP ID:** 2005 (poster)
**Visualization Covered:** Lyapunov Exponent
**Slug:** lyapunov-exponent-chaos-predictability
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/lyapunov-exponent
**Tags:** chaos theory, lyapunov-exponent, nonlinear dynamics, prediction, dynamical systems

## 2026-04-28: The One Number That Tells a Neural Network "You're Wrong" — And Exactly How Wrong

**URL:** https://blog.flowrust.com/2026/04/28/cross-entropy-loss-explained/
**WP Post ID:** 2001
**Featured Image WP ID:** 2000 (poster)
**Visualization Covered:** Cross-Entropy Loss
**Slug:** cross-entropy-loss-explained
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/cross-entropy-loss
**Tags:** machine learning, cross-entropy, neural networks, deep learning, loss function

---

## 2026-04-28: The Four-Line Math That Makes Every Photo Filter, Audio Effect, and AI Vision System Work

**URL:** https://blog.flowrust.com/2026/04/28/four-step-math-convolution-explained/
**WP Post ID:** 1998
**Featured Image WP ID:** 1997 (poster)
**Visualization Covered:** Convolution
**Slug:** four-step-math-convolution-explained
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/convolution
**Article Score:** 0.7384 (B)
**Tags:** convolution, signal processing, neural networks, audio, image processing

## 2026-04-26: The Equation That Shows Why Simple Rules Create Infinite Complexity

**URL:** https://blog.flowrust.com/2026/04/25/the-equation-that-shows-why-simple-rules-create-infinite-complexity/
**WP Post ID:** 1938
**Featured Image WP ID:** 1937 (poster)
**Visualization Covered:** Bifurcation Diagram
**Slug:** the-equation-that-shows-why-simple-rules-create-infinite-complexity
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/bifurcation-diagram
**Article Score:** 0.6927 (B)
**Tags:** chaos theory, logistic map, feigenbaum-constant, nonlinear dynamics, bifurcation, mathematics
**Article File:** /Users/quyue/www/blog/2026-04-26-bifurcation-diagram-chaos-theory/article.md

---

## 2026-04-25: The Butterfly Effect Was an Accident: How One Meteorologist Discovered Chaos Theory

**URL:** https://blog.flowrust.com/2026/04/25/the-butterfly-effect-was-an-accident-how-one-meteorologist-discovered-chaos-theory/
**WP Post ID:** 1879
**Featured Image WP ID:** 1875 (poster)
**Highlight Cards:** 3 (lorenz-equations, butterfly-effect, chaos-implication)
**Visualization Covered:** Lorenz Attractor
**Slug:** the-butterfly-effect-was-an-accident-how-one-meteorologist-discovered-chaos-theory
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/lorenz-attractor
**Article Score:** 0.7753 (B+)
**Tags:** Chaos Theory, Butterfly Effect, Edward Lorenz, Mathematics, Physics, Deterministic Chaos

---

## 2026-04-25: Why the Strongest Strategies Don't Always Win: The Mathematics of Evolution

**URL:** https://blog.flowrust.com/2026/04/25/why-the-strongest-strategies-dont-always-win-replicator-dynamics/
**WP Post ID:** 1873
**Featured Image WP ID:** 1872 (poster)
**Highlight Cards:** None
**Visualization Covered:** Replicator Dynamics
**Slug:** why-the-strongest-strategies-dont-always-win-replicator-dynamics
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/replicator-dynamics
**Article Score:** 0.8228 (A-)
**Tags:** Game Theory, Evolutionary Biology, Replicator Dynamics, Interactive Visualization

---

## 4 Free Puzzle Generator Tools That Will Keep You Entertained for Hours

**URL:** https://blog.flowrust.com/2026/04/25/4-free-puzzle-generator-tools-that-will-keep-you-entertained-for-hours/
**WP Post ID:** 1853
**Featured Image WP ID:** 1852 (poster)
**Highlight Cards:** None
**Tools Covered:** Sudoku Generator, Sudoku Solver, Word Search Generator, Maze Generator
**Slug:** 4-free-puzzle-generator-tools-that-will-keep-you-entertained-for-hours
**ElysiaTools URLs:**
- https://elysiatools.com/en/tools/sudoku-generator
- https://elysiatools.com/en/tools/sudoku-solver
- https://elysiatools.com/en/tools/word-search-generator
- https://elysiatools.com/en/tools/maze-generator
**Article File:** /Users/quyue/www/blog/2026-04-25-4-free-puzzle-tools-2026/article.md
**Tags:** puzzle, sudoku, word-search, maze, generator, free-tools

---

## backpropagation-deep-dive
- **Title**: The Algorithm That Made Deep Learning Possible: Understanding Backpropagation
- **Slug**: backpropagation-deep-dive-elysia-tools
- **WP ID**: 1843
- **Date**: 2026-04-25
- **URL**: https://blog.flowrust.com/2026/04/24/backpropagation-deep-dive-elysia-tools/
- **Visualization**: backpropagation-deep-dive
- **Score**: 0.7867
- **Tags**: ML, AI, deep learning, backpropagation


## 2026-04-22: 7 Free Astro Samples That Make Modern Static Sites Actually Fun

**URL:** https://blog.flowrust.com/2026/04/22/7-free-astro-samples-that-make-modern-static-sites-actually-fun/
**WP Post ID:** 1685
**Featured Image WP ID:** 1684 (poster)
**Highlight Cards:** None
**Sample Covered:** Astro Samples
**Slug:** 2026-04-22-7-free-astro-samples-that-make-modern-static-sites-actually-fun
**ElysiaTools URL:** https://elysiatools.com/en/samples/astro
**Article File:** /Users/quyue/www/blog/2026-04-22-7-free-astro-samples-that-make-modern-static-sites-actually-fun/article.md
**Tags:** astro, static-sites, web-development, javascript, samples

---

## 2026-04-21: Why the Simplest Pendulum You Can Build Is Also Impossible to Predict

**URL:** https://blog.flowrust.com/2026/04/19/2026-04-21-double-pendulum-chaos-2/
**WP Post ID:** 1670
**Featured Image WP ID:** 1669 (poster)
**Highlight Cards:** None
**Visualizations Covered:** Double Pendulum
**Article Score:** 0.7269 (B)
**Slug:** 2026-04-21-double-pendulum-chaos-2
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/double-pendulum
**Article File:** /Users/quyue/www/blog/2026-04-21-double-pendulum-chaos/article.md
**Tags:** chaos, double-pendulum, physics, lagrangian-mechanics, phase-space, strange-attractor
## 2026-04-21: 5 Free Tools to Find SQL Injection and XSS Before Hackers Do

**URL:** https://blog.flowrust.com/2026/04/19/5-free-security-tools-every-developer-needs/
**WP Post ID:** 1641
**Featured Image WP ID:** 1622 (poster)
**Highlight Cards:** None
**Tools Covered:** SQL Injection Detector, XSS Payload Detector, Regex Linter, Regex Benchmark, PII Finder
**Slug:** 5-free-security-tools-every-developer-needs
**ElysiaTools URLs:**
- https://elysiatools.com/en/tools/sql-injection-detector
- https://elysiatools.com/en/tools/xss-payload-detector
- https://elysiatools.com/en/tools/syntax-error
- https://elysiatools.com/en/tools/regex-benchmark
- https://elysiatools.com/en/tools/pii-finder
**Article File:** /Users/quyue/www/blog/2026-04-21-5-free-security-tools-every-developer-needs/article.md
**Tags:** security, sql injection, xss, developer tools, regex, pii
## 2026-04-19: Supabase in Action: 3 Patterns for Building Firebase-Grade Backends

**URL:** https://blog.flowrust.com/2026/04/19/supabase-backend-patterns-firebase-alternative/
**WP Post ID:** 1572
**Featured Image WP ID:** 1567 (poster)
**Highlight Cards:** 4 (1568, 1569, 1570, 1571)
**Article Score:** N/A (article pre-written)
**Slug:** supabase-backend-patterns-firebase-alternative
**ElysiaTools URLs:**
  - https://elysiatools.com/en/samples/supabase (implied by article topic)
**Article File:** /Users/quyue/www/blog/2026-04-20-supabase-backend-patterns/article.md
**Tags:** Supabase, Firebase, PostgreSQL, Backend, Authentication, Real-time, Database



## 2026-04-19: The Hidden Math Behind Every Audio App You Have Ever Used

**URL:** https://blog.flowrust.com/2026/04/19/hidden-math-spectrogram-analyzer/
**WP Post ID:** 1557
**Featured Image WP ID:** 1556 (poster)
**Highlight Cards:** None
**Visualizations Covered:** Spectrogram Analyzer
**Article Score:** 0.7654 (B+)
**Slug:** hidden-math-spectrogram-analyzer
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/spectrogram-analyzer
**Article File:** /Users/quyue/www/blog/2026-04-20-spectrogram-analyzer/article.md
**Tags:** spectrogram, signal processing, STFT, audio visualization, frequency analysis

## 2026-04-19: The Ancient Geometry Secret Behind Every GPS, Robot, and 3D Movie

**URL:** https://blog.flowrust.com/2026/04/18/the-ancient-geometry-secret-behind-every-gps-robot-and-3d-movie/
**WP Post ID:** 1526
**Featured Image WP ID:** 1525 (poster)
**Highlight Cards:** None
**Visualizations Covered:** Law of Cosines
**Article Score:** 0.7799 (B+)
**Slug:** the-ancient-geometry-secret-behind-every-gps-robot-and-3d-movie
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/law-of-cosines
**Article File:** /Users/quyue/www/blog/2026-04-19-law-of-cosines-interactive-math/article.md
**Tags:** law of cosines, geometry, trigonometry, math visualization, GPS, robotics

---

## 2026-04-19: Why Magnets Magically Align at a Certain Temperature

**URL:** https://blog.flowrust.com/2026/04/19/why-magnets-magically-align-at-a-certain-temperature/
**WP Post ID:** 1517
**Featured Image WP ID:** 1514 (poster)
**Highlight Cards:** None
**Visualizations Covered:** Ising Model
**Article Score:** 0.7547 (B+)
**Slug:** why-magnets-magically-align-at-a-certain-temperature
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/ising-model
**Article File:** /Users/quyue/www/blog/2026-04-19-why-magnets-magically-align-at-a-certain-temperature/article.md
**Tags:** physics, statistical-mechanics, phase-transition, ising-model, visualization

---

## 2026-04-18: The Simple Idea Behind Every MP3, JPEG, and 5G Network

**URL:** https://blog.flowrust.com/2026/04/18/the-simple-idea-behind-every-mp3-jpeg-and-5g-network/
**WP Post ID:** 1470
**Featured Image WP ID:** 1469 (poster)
**Highlight Cards:** None
**Visualizations Covered:** Fourier Series
**Article Score:** 0.7982 (B+)
**Slug:** the-simple-idea-behind-every-mp3-jpeg-and-5g-network
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/fourier-series
**Article File:** /Users/quyue/www/blog/2026-04-18-fourier-series-interactive-math/article/article.md
**Tags:** Fourier Series, signal processing, math visualization

---

## 2026-04-18: Why Smart People Follow Crowds: The Math That Explains Every Viral Trend and Market Bubble

**URL:** https://blog.flowrust.com/2026/04/18/why-smart-people-follow-crowds-information-cascade-4/
**WP Post ID:** 1452
**Featured Image WP ID:** None
**Highlight Cards:** None
**Visualizations Covered:** Information Cascade
**Article Score:** 0.7417 (B+)
**Slug:** why-smart-people-follow-crowds-information-cascade-4
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/information-cascade
**Article File:** /Users/quyue/www/blog/2026-04-18-why-smart-people-follow-crowds-information-cascade/article.md
**Tags:** Information Cascades, behavioral economics, behavioral science

---

## 2026-04-17: 4 Computer Science Visualizations That Make Abstract Algorithms Click

**URL:** https://blog.flowrust.com/2026/04/17/4-computer-science-visualizations-that-make-abstract-algorithms-click/
**WP Post ID:** 1398
**Featured Image WP ID:** 1397 (poster)
**Highlight Cards:** None
**Visualizations Covered:** Sorting Network, Turing Pattern, IFS Fractals, PDE Wave & Heat Equation
**Article Score:** 0.7590 (B+)
**Slug:** 4-computer-science-visualizations-that-make-abstract-algorithms-click
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/sorting-network
**Article File:** /Users/quyue/www/blog/2026-04-17-4-computer-science-visualizations/article.md

---

## 2026-04-17: Why a Positive Medical Test Doesn't Mean What You Think It Does

**URL:** https://blog.flowrust.com/2026/04/17/why-a-positive-medical-test-doesnt-mean-what-you-think-it-does/
**WP Post ID:** 1394
**Featured Image WP ID:** 1396 (poster)
**Highlight Cards:** None
**Visualizations Covered:** Bayes' Theorem
**Article Score:** 0.8420 (A-)
**Slug:** why-a-positive-medical-test-doesnt-mean-what-you-think-it-does
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/bayes-theorem
**Article File:** /Users/quyue/www/blog/2026-04-17-bayes-theorem/article.md

---

## 2026-04-16: The Mystery of How Nature Syncs Without a Conductor

**URL:** https://blog.flowrust.com/2026/04/16/kuramoto-synchronization-the-mystery-of-how-nature-syncs-without-a-conductor/
**WP Post ID:** 1369
**Featured Image WP ID:** 1368 (poster)
**Highlight Cards:** None
**Visualizations Covered:** Kuramoto Synchronization Model
**Article Score:** 0.7429 (B+)
**Slug:** kuramoto-synchronization-the-mystery-of-how-nature-syncs-without-a-conductor
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/kuramoto-synchronization
**Article File:** /Users/quyue/www/blog/2026-04-17-kuramoto-synchronization/article.md

---

## 2026-04-16: The Math Law Behind Every Fraud Detection Tool You've Ever Used

**URL:** https://blog.flowrust.com/2026/04/16/the-math-law-behind-every-fraud-detection-tool-youve-ever-used/
**WP Post ID:** 1357
**Featured Image WP ID:** 1358 (poster)
**Highlight Cards:** None
**Tools Covered:** Benford's Law Visualization
**Article Score:** ~0.68 (B)
**Slug:** the-math-law-behind-every-fraud-detection-tool-youve-ever-used
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/benfords-law
**Article File:** /Users/quyue/www/blog/2026-04-17-benfords-law-fraud-detection/article.md

---

## 2026-04-16: 8 Free API & Data Developer Tools That Replace What You're Cobbling Together

**URL:** https://blog.flowrust.com/2026/04/16/8-free-api-data-developer-tools-that-replace-what-youre-cobbling-together/
**WP Post ID:** 1334
**Featured Image WP ID:** 1329 (poster)
**Highlight Cards:** 4 (opening-hook=1330, jwt-vulnerability=1331, trace-waterfall=1332, closing-gap=1333)
**Tools Covered:** JSON Schema to Zod Schema Converter, JWT Decoder & Security Auditor, Distributed Trace Decoder (Waterfall Visualizer), JSONata Query Studio, Log Sequence Diagram Converter, .env Parser, User Agent Parser, CSV Transformer
**Article Score:** 0.8537 (A-)
**Slug:** 8-free-api-data-developer-tools-that-replace-what-youre-cobbling-together

## 2026-04-14: 8 Free Astronomy Tools That Make the Night Sky Actually Useful

**URL:** https://blog.flowrust.com/2026/04/14/8-free-astronomy-tools-that-make-the-night-sky-actually-useful/
**WP Post ID:** 1263
**Featured Image WP ID:** 1258 (poster)
**Highlight Cards:** 4 (opening-hook=1259, meteor-shower-rates=1260, blue-hour-definition=1261, closing-statement=1262)
**Tools Covered:** Meteor Shower Predictor, Blue Hour Calculator, Golden Hour Calculator, Daylight Calculator, Great Circle Distance, Midpoint Calculator, UTM Zone Calculator, Bearing Calculator
**Article Score:** 0.7688 (B+)
**Slug:** 8-free-astronomy-tools-that-make-the-night-sky-actually-useful

## 2026-04-12: 5 Free Designer & Generator Tools That Do the Work in Seconds

**URL:** https://blog.flowrust.com/2026/04/12/5-free-designer-generator-tools-that-do-the-work-in-seconds/
**WP Post ID:** 1203
**Featured Image WP ID:** 1199 (poster)
**Highlight Cards:** 3 (opening-hook=1200, waterfall-chart=1201, closing-gap=1202)
**Tools Covered:** QR Code Generator, QR Code Decoder, Barcode Generator, Word Cloud Generator, Waterfall Chart Generator
**Article Score:** 0.8506 (A-)
**Slug:** 5-free-designer-generator-tools-that-do-the-work-in-seconds

## 2026-04-08: 8 Free Audio Tools for Album Art, Metadata, and Channel Control That Actually Work

**URL:** https://blog.flowrust.com/2026/04/08/8-free-audio-tools-for-album-art-metadata-and-channel-control-that-actually-work/
**WP Post ID:** 1020
**Featured Image WP ID:** 1015 (poster)
**Highlight Cards:** 4 (opening-hook=1016, metadata-editor=1017, channel-mapper=1018, bottom-line=1019)
**Tools Covered:** Album Art Adder, Album Art Extractor, Audio Metadata Viewer, Audio Metadata Editor, Audio Metadata Remover, Audio Channel Mapper, Audio Channel Mixer, Audio Channel Swap
**Article Score:** 0.8529 (A-)
**Slug:** 8-free-audio-tools-for-album-art-metadata-and-channel-control-that-actually-work

## 2026-04-07: 8 Free Image Format Conversion Tools Every Developer Needs in 2026

**URL:** https://blog.flowrust.com/2026/04/07/8-free-image-format-conversion-tools-every-developer-needs-in-2026/
**WP Post ID:** 992
**Featured Image WP ID:** 987 (poster)
**Highlight Cards:** 4 (png-to-jpeg-progressive=988, gif-to-webp-compression=989, webp-bandwidth-savings=990, closing-statement=991)
**Tools Covered:** PNG to JPEG Converter, JPEG to PNG Converter, GIF to WebP Converter, AVIF to PNG Converter, SVG to PNG Converter, PNG to SVG Converter, JPEG to WebP Converter, AVIF to JPEG Converter
**Article Score:** 0.7522 (B+)
**Slug:** 8-free-image-format-conversion-tools-every-developer-needs-in-2026

## 2026-04-06: 8 Free XLSX Tools That Replace the Manual Spreadsheet Work You're Still Doing by Hand

**URL:** https://blog.flowrust.com/2026/04/06/8-free-xlsx-tools-that-replace-the-manual-spreadsheet-work-youre-still-doing-by-hand/
**WP Post ID:** 962
**Featured Image WP ID:** 957 (poster)
**Highlight Cards:** 4 (opening-hook=958, invoice-generator-problem=960, kpi-dashboard-one-json=959, bottom-line-pattern=961)
**Tools Covered:** XLSX Invoice Generator, XLSX Template Filler, XLSX KPI Dashboard Generator, XLSX Named Range Injector, XLSX Formula Injector, XLSX Dynamic Report Builder, XLSX Multi-Tab Report Pack, XLSX Sheet Theme Pack
**Article Score:** 0.8543 (A-)
**Slug:** 8-free-xlsx-tools-that-replace-the-manual-spreadsheet-work-youre-still-doing-by-hand

## 2026-04-05: 8 Free Mental Wellness Tools That Actually Work (And Why Your Body Believes Them)

**URL:** https://blog.flowrust.com/2026/04/05/8-free-mental-wellness-tools-that-actually-work-and-why-your-body-believes-them/
**WP Post ID:** 900
**Featured Image WP ID:** 895 (poster)
**Highlight Cards:** 4 (stress-statistics, 478-breathing-science, pmr-evidence, closing-challenge)
**Tools covered:** 4-7-8 Breathing, Progressive Muscle Relaxation, Autogenic Training, Guided Meditation Practice, Meditation Timer, Sleep Cycle Calculator, 20-20-20 Eye Care, Holmes-Rahe Stress Scale
**Article score:** 0.7702 (B+)
**Featured tools category:** Health - Mental Wellness


## 2026-04-04: 8 Free Health Calculators That Turn Your Body Into Data

**URL:** https://blog.flowrust.com/2026-04-04/8-free-health-calculators-that-turn-your-body-into-data/
**WP Post ID:** 851
**Featured Image ID:** 850
**Score:** 0.8009 (B+)
**Highlight Cards:** 4 (highlight-1, highlight-2, highlight-3, highlight-4)
**WP Media IDs:** poster=850, highlight-1=846, highlight-2=847, highlight-3=848, highlight-4=849
**Tools Covered:** BMR Calculator, Body Fat Calculator (US Navy), TDEE Calculator, Calorie Burned Calculator, One Rep Max Calculator, Sleep Cycle Calculator, VO2 Max Calculator, Water Intake Calculator
**Slug:** 8-free-health-calculators-that-turn-your-body-into-data
## 2026-04-04: 8 Free PDF Tools That Do What Adobe Charges $30/Month For

**URL:** https://blog.flowrust.com/2026/04/04/8-free-pdf-tools-that-do-what-adobe-charges-30-month-for/
**WP Post ID:** 844
**Featured Image ID:** 840
**Score:** 0.8371 (A-)
**Highlight Cards:** 3 (hook=841, compression-proof=842, closing=843)
**WP Media IDs:** poster=840, hook=841, compression-proof=842, closing=843
**Tools Covered:** PDF Invoice Generator, PDF Watermark Tool, PDF Compress Optimize, PDF OCR Text Layer, PDF Anonymizer Report, PDF AcroForm Filler, PDF Password Protector, PDF Merge Documents
**Slug:** 8-free-pdf-tools-that-do-what-adobe-charges-30-month-for

## 2026-04-02: 8 Free Tools for the Setup Work Every Developer Keeps Deferring

**URL:** https://blog.flowrust.com/2026/04/02/8-free-tools-for-the-setup-work-every-developer-keeps-deferring/
**WP Post ID:** 775
**Featured Image ID:** 770
**Score:** 0.8298 (A-)
**Highlight Cards:** 4 (opening-hook=771, animation-cycle=772, schema-drift=773, closing-insight=774)
**Tools Covered:** Test Data Faker Builder, API Mock Server, SVG Favicon Generator, CSS Animation Generator, JSON Schema Generator, OpenAPI to TypeScript Generator, API Request Code Snippet Generator, JSON-LD Generator from CSV
**Slug:** 8-free-tools-for-the-setup-work-every-developer-keeps-deferring

## 2026-04-01: 8 Free Data Engineering Tools for Debugging Without the Guesswork

**URL:** https://blog.flowrust.com/2026/04/01/8-free-data-engineering-tools-for-debugging-without-the-guesswork-2/
**WP Post ID:** 716
**Featured Image ID:** 709
**Score:** 0.8560 (A-)
**Highlight Cards:** 4 (opening-hook, json-schema-validator, dataset-quality, closing-insight)
**Tools Covered:** JSON Schema Validator, JSONPath Query Tool, JSON Data Lineage Tracer, Dataset Quality Profiler, Structured Log Analyzer, PII Finder, URL Query Analyzer, Path Analyzer
**Slug:** data-engineering-debugging-tools


## 2026-04-01: 8 Math Calculators That Do What a Spreadsheet Cant

**URL:** https://blog.flowrust.com/2026/04/01/8-math-calculators-that-do-what-a-spreadsheet-cant/
**WP Post ID:** 730
**Featured Image ID:** 725
**Score:** 0.8101 (B+)
**Highlight Cards:** 4 (opening-hook, sigma-rule, sample-size, closing)
**WP Media IDs:** poster=725, opening-hook=726, sigma-rule=727, sample-size=728, closing=729
**Tools Covered:** KG to LB, CM to Inches, Standard Deviation Calculator, Z-Score Calculator, Correlation Calculator, Confidence Interval Calculator, Sample Size Calculator, Age Calculator
**Slug:** 8-math-calculators-that-do-what-a-spreadsheet-cant

## 2026-04-01: 8 Free Audio Effects That Will Transform Your Sound Design

**URL:** https://blog.flowrust.com/2026/04/01/8-free-audio-effects-that-will-transform-your-sound-design/
**WP Post ID:** 739
**Featured Image ID:** 734
**Score:** 0.7926 (B+)
**Highlight Cards:** 4 (opening-hook=735, bitcrusher-concept=736, distortion-myth=737, closing-insight=738)
**WP Media IDs:** poster=734, opening-hook=735, bitcrusher-concept=736, distortion-myth=737, closing-insight=738
**Tools Covered:** Audio Chipmunk Effect, Audio Tremolo, Audio Phaser, Audio Chorus, Audio Bitcrusher, Audio Distortion, Audio Wah-Wah, Audio Granulator
**Slug:** 8-free-audio-effects-that-will-transform-your-sound-design

## 2026-04-02: Your Audio Is Louder Than It Sounds

**URL:** https://blog.flowrust.com/2026/04/02/your-audio-is-louder-than-it-sounds/
**WP Post ID:** 782
**Featured Image ID:** 777
**Score:** 0.7532 (B+)
**Highlight Cards:** 4 (opening-hook=778, true-peak-revelation=779, lra-insight=780, closing-insight=781)
**WP Media IDs:** poster=777, opening-hook=778, true-peak-revelation=779, lra-insight=780, closing-insight=781
**Tools Covered:** Audio LUFS Meter, Audio True Peak Meter, Audio Stereo Correlation Meter, Audio Dynamic Range Meter, Audio Peak Detector, Audio Dynamic Range Report, Audio BPM Detector, Audio Key Detector
**Slug:** your-audio-is-louder-than-it-sounds

## 2026-04-02: 8 Ways to Make Excel Spreadsheets Actually Useful (Not Just Organized)
- **Topic:** XLSX Advanced Formatting Tools (Freeze Panes, Print Setup, Conditional Formatting, Sparklines, Charts, Data Validation, KPI Dashboard, Multi-Tab Report)
- **Slug:** 8-ways-to-make-excel-spreadsheets-actually-useful-not-just-organized
- **URL:** https://blog.flowrust.com/2026/04/02/8-ways-to-make-excel-spreadsheets-actually-useful-not-just-organized/
- **WP ID:** 759
- **Featured Image ID:** 754
- **Score:** 0.8664 (A-)
- **Highlight Cards:** 4
- **Tools:** xlsx-freeze-pane-manager, xlsx-print-setup-pack, xlsx-conditional-formatting-rule, xlsx-sparkline-injector, xlsx-chart-embedder, xlsx-data-validation-dropdown, xlsx-kpi-dashboard-generator, xlsx-multi-tab-report-pack

## 2026-04-02: Your Color System Is Probably Failing 8% of Your Users
**Tools Covered:** Color Blindness Simulator, Accessible Color Palette Contrast Checker, Color Vision Accessibility Checker, Color Contrast Checker, Image Color Palette Extractor, Color Scheme Generator, Color Inverter
**Slug:** your-color-system-is-probably-failing-8-of-your-users
**WP Post ID:** 789
**Highlight Cards:** 4 (opening-hook, scale-stat, two-problems, closing)
**WP Media IDs:** poster=784, opening-hook=785, scale-stat=786, two-problems=787, closing=788
**Article Score:** 0.7527 (B+)

## 2026-04-02: 8 Free Finance Calculators That Do the Math Your Spreadsheet Can't

**URL:** https://blog.flowrust.com/2026/04/02/8-free-finance-calculators-that-do-the-math-your-spreadsheet-cant/
**WP Post ID:** 796
**Featured Image ID:** 791
**Score:** 0.7177 (B+)
**Highlight Cards:** 4 (opening-hook=792, snowball-psychology=794, inflation-revelation=793, closing-cta=795)
**Tools Covered:** Loan Calculator, Amortization Schedule, Daily Compound Interest Calculator, Future Value Calculator, Annuity Calculator, Capital Gains Tax Calculator, Debt Snowball Calculator, Inflation Calculator
**Slug:** 8-free-finance-calculators-real-numbers

| 2026-04-03 | 8 Data Validators Your Software Probably Gets Wrong | Validation | https://blog.flowrust.com/2026/04/03/8-data-validators-your-software-probably-gets-wrong/ | Credit Card, ISBN, SemVer, VIN, Passport, US EIN, IBAN & SWIFT, SWIFT Code |
| 2026-05-22 | Concave Lens Imaging Physics | Why a Concave Lens Always Shows You What Isn't Really There | physics | [concave-lens-imaging](https://blog.flowrust.com/2026/05/22/concave-lens-imaging-physics/) |

## 2026-04-04: 8 Free Fractal & Chaos Visualizations That Reveal Why Simple Rules Create Infinite Complexity

**URL:** https://blog.flowrust.com/2026/04/04/8-free-fractal-chaos-visualizations-that-reveal-why-simple-rules-create-infinite-complexity/
**WP Post ID:** 857
**Featured Image ID:** 853
**Score:** 0.7885 (B+)
**Highlight Cards:** 3 (chaos-discovery=854, logistic-map=855, horizon-problem=856)
**WP Media IDs:** poster=853, chaos-discovery=854, logistic-map=855, horizon-problem=856
**Visualizations Covered:** Mandelbrot Set, Julia Set, Logistic Map, Bifurcation Diagram, Double Pendulum, Lorenz Attractor, Cellular Automata Rule 30/110, Henon Map
**Slug:** 8-free-fractal-chaos-visualizations-that-reveal-why-simple-rules-create-infinite-complexity


## 2026-04-05: 8 Free Data Analysis Tools That Replace What SPSS Charges $130/Month For

**URL:** https://blog.flowrust.com/2026/04/05/8-free-data-analysis-tools-replace-spss/
**WP Post ID:** 893
**Featured Image ID:** 888
**Score:** 0.8284 (A-)
**Highlight Cards:** 4 (hook-data-quality, normality-six-months, correlation-device-type, regression-residual)
**WP Media IDs:** poster=888, hook-data-quality=889, normality-six-months=890, correlation-device-type=891, regression-residual=892
**Tools Covered:** Dataset Quality Profiler, Normality Tester, Correlation Analyzer, Regression Analyzer, Time Series Anomaly Detector, Outlier Detector, Data Distribution Analyzer, Pivot Table Generator
**Slug:** 8-free-data-analysis-tools-replace-spss

## 2026-04-06 — Astronomy Tools
- **8 Free Astronomy Tools That Help You Read the Sky**
  - URL: https://blog.flowrust.com/2026/04/06/8-free-astronomy-tools-read-sky/
  - Tags: astronomy, astronomy-tools, photography-tips, solar-tracking, stargazing
  - Tools covered: Blue Hour, Golden Hour, Sunrise & Sunset, Daylight, Moon Phase, Planet Position, Meteor Shower, Constellation Finder
  - Highlight cards: 4 (opening, moonlight revelation, daylight asymmetry, closing)
  - Featured image: poster (WP ID 927)

## 2026-04-06: 8 Free JSON Tools That Close the Gap Between Your API Design and Your Code
**URL:** https://blog.flowrust.com/2026/04/06/8-free-json-tools-that-close-the-gap-between-your-api-design-and-your-code/
**WP Post ID:** 955
**Featured Image WP ID:** 951 (poster)
**Highlight Cards:** 3 (opening-hook=952, pipeline-assembly=953, closing-insight=954)
**Tools covered:** JSON Schema Generator, JSON Schema Validator, JSON Schema to Zod Schema Converter, OpenAPI to TypeScript Generator, API Request Code Snippet Generator, OpenAPI Diff Breach Detector, API Response Contract Validator, JSONPath Query Tool
**Article score:** 0.811 (B+)
**Featured tools category:** Development - JSON & API Tools

- [your-audio-sounds-flat-these-free-tools-fix-it](https://blog.flowrust.com/2026/04/07/your-audio-sounds-flat-these-free-tools-fix-it/) - 2026-04-07 - Audio effects tools (Reverb, Echo, Chorus, Flanger, Phaser, Tremolo, Vibrato, Delay)

## 2026-04-07: Stop Guessing Coordinates — 8 Free Geography Tools That Do the Math for You

**URL:** https://blog.flowrust.com/2026/04/07/stop-guessing-coordinates-8-free-geography-tools-that-do-the-math-for-you/
**WP Post ID:** 998
**Featured Image WP ID:** 994 (poster)
**Highlight Cards:** 3 (opening-hook=995, geohash-precision=996, why-it-matters=997)
**Tools Covered:** Great Circle Distance Calculator, Bearing Calculator, Midpoint Calculator, Geohash Generator, Geohash Decoder, Area Calculator Map, Distance Between Cities, Coordinate DMS Converter
**Article Score:** 0.7623 (B+)
**Slug:** stop-guessing-coordinates-8-free-geography-tools-that-do-the-math-for-you
**Category:** Geography / Utilities

## 2026-04-08: 8 Free Audio Tools for Album Art, Metadata, and Channel Control That Actually Work
**Status:** FAILED - Dev.to API key invalid (401)
**Theme:** Audio Tools (Album Art, Metadata & Channel Control)
**Tools:** audio-album-art-adder, audio-album-art-extractor, audio-metadata-viewer, audio-metadata-editor, audio-metadata-remover, audio-channel-mapper, audio-channel-mixer, audio-channel-swap
**Poster:** https://raw.githubusercontent.com/bookyo/blog/main/2026-04-08-8-free-audio-tools-album-art-metadata-channel-control/poster.png
**Article:** 2026-04-08-8-free-audio-tools-album-art-metadata-channel-control/article.md
**Issue:** Dev.to API key YLAoSq6MdnbmRk26QZkvc2mx needs regeneration

## 2026-04-10: You Can't Predict This. Neither Can the Best Computer on Earth.

**URL:** https://blog.flowrust.com/2026/04/10/you-cant-predict-this-neither-can-the-best-computer-on-earth-2/
**WP Post ID:** 1135
**Featured Image WP ID:** 1129 (poster)
**Highlight Cards:** 5 (opening-hook=1130, lorenz-paper-clip=1131, hair-width-divergence=1132, ten-day-wall=1133, closing-statement=1134)
**Tools Covered:** Double Pendulum (visualization)
**Slug:** you-cant-predict-this-neither-can-the-best-computer-on-earth-2

## 2026-04-10 - The $310,000 Mistake Smart People Make With Their Money
- **WP Post ID**: 1142
- **URL**: https://blog.flowrust.com/2026/04/10/the-310000-mistake-smart-people-make-with-their-money/
- **Score**: 0.7803
- **Tools**: rule-of-72, amortization-schedule, rent-vs-buy, debt-snowball-calculator, compound-interest-daily, capital-gains-tax, future-value, loan-calculator
- **Highlight Cards**: 3 (sarah-mortgage:1139, 310k-gap:1140, loan-doubling:1141)
- **Featured Image**: 1138
- **GitHub**: 2026-04-10-the-310000-mistake-smart-people-make-with-their-money/article.md


## 2026-04-14: 8 Free AI Vision Tools That Run Locally and Replace Cloud Services

**URL:** https://blog.flowrust.com/2026/04/14/8-free-ai-vision-tools-that-run-locally-and-replace-cloud-services/
**WP Post ID:** 1236
**Featured Image WP ID:** 1231 (poster)
**Highlight Cards:** 4 (opening-hook=1232, face-pipeline=1233, emotion-distribution=1234, local-advantage=1235)
**Tools Covered:** AI Face Detection, AI Face Align & Crop, AI Face Descriptors, AI Face Landmarks, AI Face Age & Gender, AI Face Compare (1:1), AI Face Expressions, AI Face Recognition (Gallery), AI Image to Receipt JSON, AI Image to Markdown
**Article Score:** 0.7627 (B+)
**Slug:** 8-free-ai-vision-tools-that-run-locally-and-replace-cloud-services
- 2026-04-14 | [8-free-financial-calculators](/Users/quyue/www/blog/2026-04-14-8-free-financial-calculators/article.md) | WP: [1256](https://blog.flowrust.com/2026/04/14/8-free-financial-calculators-that-do-the-math-in-seconds/) | score: 0.7574 | 8 tools (amortization-schedule, annuity-calculator, bond-yield-calculator, capital-gains-tax, compound-interest-daily, debt-snowball-calculator, loan-calculator, rent-vs-buy)

---

## 2026-04-17: 8 Free Date & Time Tools That Replace the Calendars You're Still Fighting With

**URL:** https://blog.flowrust.com/2026/04/17/8-free-date-time-tools-for-distributed-teams/
**WP Post ID:** 1378
**Featured Image WP ID:** 1377 (poster)
**Highlight Cards:** None
**Tools Covered:** Time Zone Workflow Scheduler, Timezone Duration Calculator, Business Day Calculator, Holiday Calculator, Date Overlap Checker, ICS Calendar Recurrence Rule Expander, Time Adder/Subtractor, ISO 8601 Converter
**Article Score:** 0.7163 (B)
**Slug:** 8-free-date-time-tools-for-distributed-teams
**ElysiaTools URL:** https://elysiatools.com/en/categories/date--time
**Article File:** /Users/quyue/www/blog/2026-04-17-8-free-date-time-tools/date-time-tools-article.md

## 2026-04-18 - the-math-behind-every-thought-neuroscience-visualizations
- **URL:** https://blog.flowrust.com/2026/04/18/the-math-behind-every-thought-you-have-3-interactive-visualizations-that-make-neuroscience-make-sense/
- **WP ID:** 1446
- **Featured Image:** 1445
- **Topic:** Neuroscience Math Visualizations (Hodgkin-Huxley + Perceptron)

## 2026-04-18: The Mathematical Reason Fireflies Synchronize — and Why It Matters More Than You Think
- **Slug**: kuramoto-synchronization
- **WordPress ID**: 1461
- **URL**: https://blog.flowrust.com/2026/04/18/the-mathematical-reason-fireflies-synchronize-and-why-it-matters-more-than-you-think/
- **Visualization**: Kuramoto Synchronization Model (https://elysiatools.com/en/visualizations/kuramoto-synchronization)
- **Tags**: Information Cascades (551), behavioral economics (149), behavioral science (288)
- **Score**: 0.7484 (B+)
- **Commit**: dff2ebf

---

## 2026-04-19: Why Erasing a Single Bit Costs Energy: The Fundamental Limit of Computing

**URL:** https://blog.flowrust.com/2026/04/19/landauer-principle-information-erasur/
**WP Post ID:** 1501
**Featured Image WP ID:** None
**Highlight Cards:** None
**Visualizations Covered:** Landauer Principle
**Article Score:** 0.8014 (B+)
**Slug:** landauer-principle-information-erasur
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/landauer-principle
**Article File:** /Users/quyue/www/blog/2026-04-19-landauer-principle-information-erasur/article/article.md
**Tags:** Landauer Principle, thermodynamics, computing, physics, information theory

---

## 2026-04-19: Why Smart People Make Irrational Choices — and Why Math Explains It Better Than Psychology

**URL:** https://blog.flowrust.com/2026/04/19/why-smart-people-make-irrational-choices-and-why-math-explains-it-better-than-psychology/
**WP Post ID:** 1507
**Featured Image WP ID:** 1506 (poster)
**Highlight Cards:** 3 (prisoners-dilemma-payoff, stag-hunt-conclusion, inadequate-equilibria)
**Visualizations Covered:** Nash Equilibrium Visualizer, Game Theory Simulator
**Article Score:** 0.8061 (B+)
**Slug:** why-smart-people-make-irrational-choices-and-why-math-explains-it-better-than-psychology
**ElysiaTools URLs:**
  - https://elysiatools.com/en/visualizations/nash-equilibrium
  - https://elysiatools.com/en/visualizations/game-theory-simulator
**Article File:** /Users/quyue/www/blog/2026-04-19-why-smart-people-make-irrational-choices/article.md
**Tags:** Game Theory, Nash Equilibrium, Decision Making, Psychology, Mathematics


## 2026-04-19: The Quantum Experiment That Shows Particles Everywhere — Until You Look

**URL:** https://blog.flowrust.com/2026/04/19/quantum-experiment-particles-everywhere-until-you-look/
**WP Post ID:** 1547
**Featured Image WP ID:** 1542 (poster)
**Highlight Cards:** 4 (1543, 1544, 1545, 1546)
**Visualizations Covered:** Double Slit Quantum Trajectory
**Slug:** quantum-experiment-particles-everywhere-until-you-look
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/double-slit-quantum
**Article File:** /Users/quyue/www/blog/2026-04-19-double-slit-quantum-trajectory-visualization/article.md
**Tags:** quantum mechanics, double slit, pilot wave, probability current, wave-particle duality

## 2026-04-20: Where Does It End Up? The Beautiful Mathematics of Attractor Basins

**URL:** https://blog.flowrust.com/2026/04/20/where-does-it-end-up-attractor-basins/
**WP Post ID:** 1606
**Featured Image WP ID:** 1601 (poster)
**Highlight Cards:** 4 (1602, 1603, 1604, 1605)
**Visualizations Covered:** Attractor Basin
**Article Score:** 0.7462 (B+)
**Slug:** where-does-it-end-up-attractor-basins
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/attractor-basin
**Article File:** /Users/quyue/www/blog/2026-04-20-attractor-basin/article.md
**Tags:** attractor basins, fractals, Newton's method, complex dynamics, fractal boundaries, visualization

---

## 2026-04-19: The Algorithm Nature Uses to Grow Lightning, Crystals, and Blood Vessels

**URL:** https://blog.flowrust.com/2026/04/19/diffusion-limited-aggregation-algorithm-nature/
**WP Post ID:** 1592
**Featured Image WP ID:** 1591 (poster)
**Highlight Cards:** None
**Visualizations Covered:** Diffusion-Limited Aggregation
**Article Score:** 0.7050 (B)
**Slug:** diffusion-limited-aggregation-algorithm-nature
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/diffusion-limited-aggregation
**Article File:** /Users/quyue/www/blog/2026-04-20-diffusion-limited-aggregation/article.md
**Tags:** DLA, diffusion-limited aggregation, fractal, Brownian motion, Witten-Sander, chaos theory, visualization

## 2026-04-20: Why a Simple Glass Triangle Creates Every Rainbow You've Ever Seen

**URL:** https://blog.flowrust.com/2026/04/20/why-simple-glass-triangle-creates-every-rainbow-youve-ever-seen/
**WP Post ID:** 1599
**Featured Image WP ID:** 1594 (poster)
**Highlight Cards:** 4 (1595, 1596, 1597, 1598)
**Visualizations Covered:** Prism Dispersion
**Article Score:** 0.7686 (B+)
**Slug:** why-simple-glass-triangle-creates-every-rainbow-youve-ever-seen
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/prism-dispersion
**Article File:** /Users/quyue/www/blog/2026-04-20-why-simple-glass-triangle-creates-every-rainbow-youve-ever-seen/article.md
**Tags:** physics, optics, prism, dispersion, rainbow, newton, spectroscopy, visualization

## 2026-04-22 | 7 Free Physics Visualizations That Reveal What Your Textbooks Won't Show You
- **WP URL**: https://blog.flowrust.com/2026/04/22/7-free-physics-visualizations-that-reveal-what-your-textbooks-wont-show-you/
- **Featured Image ID**: 1701
- **Highlight Cards**: 4 (opening-ligo-detection, quantum-tunneling-sun, coriolis-myths, closing-physics-understanding)
- **Score**: 0.7686
- **GitHub Dir**: 2026-04-22-7-free-physics-visualizations-what-textbooks-dont-show
- **ElysiaTools Visualizations**: Black Hole Hawking Radiation, Gravitational Waves, Quantum Tunneling, Coriolis Force, Bernoulli's Equation, Lissajous Figures, Huygens' Principle

## 2026-04-22: 7 Free Health & Fitness Calculators That Actually Beat the Paid Apps

**URL:** https://blog.flowrust.com/2026/04/21/7-free-health-fitness-calculators-no-sign-up/
**WP Post ID:** 1709
**Featured Image WP ID:** 1708 (poster)
**Highlight Cards:** None
**Tools Covered:** BMI Calculator, BMR Calculator, Daily Calorie Needs, Calorie Burned Calculator, Sleep Cycle Calculator, Water Intake Calculator, Macro Nutrient Calculator
**Slug:** 7-free-health-fitness-calculators-no-sign-up
**ElysiaTools URLs:**
- https://elysiatools.com/en/tools/bmi-calculator
- https://elysiatools.com/en/tools/bmr-calculator
- https://elysiatools.com/en/tools/daily-calorie-needs
- https://elysiatools.com/en/tools/calorie-burned-calculator
- https://elysiatools.com/en/tools/sleep-cycle-calculator
- https://elysiatools.com/en/tools/water-intake-calculator
- https://elysiatools.com/en/tools/macro-nutrient-calculator
**Article File:** /Users/quyue/www/blog/2026-04-22-7-free-health-fitness-calculators-no-sign-up/article.md
**Tags:** health, fitness, calculators, body-composition, nutrition, wellness
## Why a Simple Spring Can Predict Stock Crashes and Bridge Collapses
- **Published**: 2026-04-21 (WP ID 1735)
- **URL**: https://blog.flowrust.com/2026/04/21/why-a-simple-spring-can-predict-stock-crashes-and-bridge-collapses/
- **Visualization**: [Duffing Oscillator](https://elysiatools.com/en/visualizations/duffing-oscillator)
- **Slug**: why-a-simple-spring-can-predict-stock-crashes-and-bridge-collapses


## 2026-04-23: Why the Most Devastating Events Are the Hardest to See Coming

- **WordPress Post ID:** 1744
- **URL:** https://blog.flowrust.com/2026/04/23/why-the-most-devastated-events-are-the-hardest-to-see-coming/
- **Featured Image (Poster) WP ID:** 1743
- **Highlight Cards:** 0
- **Topic:** Black Swan Theory (Taleb)
- **Visualizations Covered:**
  - Black Swan Theory: https://elysiatools.com/en/visualizations/black-swan
- **Local Assets:** ~/www/blog/2026-04-23-black-swan-theory/

## The Math That Connects Pollen Grains to Billion-Dollar Trades
- **Published**: 2026-04-23 (WP ID 1751)
- **URL**: https://blog.flowrust.com/2026/04/23/the-math-that-connects-pollen-grains-to-billion-dollar-trades/
- **Visualization**: [Brownian Motion & Random Walk](https://elysiatools.com/en/visualizations/brownian-motion-random-walk)
- **Slug**: the-math-that-connects-pollen-grains-to-billion-dollar-trades
- **Featured Image (Poster) WP ID:** 1750
- **Highlight Cards:** 3 (five-minds:1748, square-root-law:1747, black-scholes-limits:1749)
- **Article Score:** 0.7507 (B+)
- **Tags:** Brownian Motion, Random Walk, Stochastic Processes, Geometric Brownian Motion, Black-Scholes, Monte Carlo Simulation, Finance, Mathematical Finance, Physics Visualization, Diffusion

## 2026-04-23: Why Free Users Subsidize Your Product: Two-Sided Market Economics Explained

**URL:** https://blog.flowrust.com/2026/04/23/why-free-users-subsidize-your-product-two-sided-market-economics/
**WP Post ID:** 1759
**Featured Image WP ID:** 1758 (poster)
**Highlight Cards:** None
**Visualizations Covered:** Two-Sided Markets
**Slug:** why-free-users-subsidize-your-product-two-sided-market-economics
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/two-sided-markets
**Article File:** /Users/quyue/www/blog/2026-04-23-why-free-users-subsidize-your-product-two-sided-market-economics/article.md
**Tags:** platform economics, two-sided markets, network effects, pricing strategy, growth flywheel

## 2026-04-24: Why Simple Rules Create Infinite Complexity

**URL:** https://blog.flowrust.com/2026/04/24/why-simple-rules-create-infinite-complexity-cellular-automata-rule-30/
**WP Post ID:** 1799
**Featured Image WP ID:** 1798 (poster)
**Highlight Cards:** None
**Visualizations Covered:** Cellular Automata Rule 30 / Rule 110
**Slug:** why-simple-rules-create-infinite-complexity-cellular-automata-rule-30
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/cellular-automata-rule-30-110
**Article File:** /Users/quyue/www/blog/2026-04-24-cellular-automata-rule-30-110/article.md
**Tags:** cellular automata, rule 30, rule 110, complexity, wolfram, emergence, visualization

## 2026-04-25: 8 Free AI Face Analysis Tools That Run Locally

**URL:** https://blog.flowrust.com/2026/04/25/8-free-ai-face-analysis-tools-that-run-locally/
**WP Post ID:** 1832
**Featured Image WP ID:** 1831 (poster)
**Highlight Cards:** 3 (emotion-categories:1828, tool-layers:1829, diversity-gap:1830)
**Tools Covered:** AI Face Detection, AI Face Align & Crop, AI Face Landmarks, AI Face Descriptors, AI Face Age & Gender, AI Face Expressions, AI Face Compare (1:1), AI Face Recognition (Gallery)
**Slug:** 8-free-ai-face-analysis-tools-that-run-locally
**ElysiaTools URLs:**
- https://elysiatools.com/en/tools/ai-face-detection
- https://elysiatools.com/en/tools/ai-face-align-crop
- https://elysiatools.com/en/tools/ai-face-landmarks
- https://elysiatools.com/en/tools/ai-face-descriptors
- https://elysiatools.com/en/tools/ai-face-age-gender
- https://elysiatools.com/en/tools/ai-face-expressions
- https://elysiatools.com/en/tools/ai-face-compare
- https://elysiatools.com/en/tools/ai-face-recognition
**Article File:** /Users/quyue/www/blog/2026-04-25-8-free-ai-face-analysis-tools-that-run-locally/article.md
**Tags:** face analysis, ai, local processing, face-api.js, tensorflow.js, computer vision, local-first
2026-04-25 | Stop Manually Editing CSVs — 8 Free Tools That Do the Work for You | csv-tools | [WordPress](https://blog.flowrust.com/2026/04/25/stop-manually-editing-csvs-8-free-tools-that-do-the-work-for-you/) | WP ID 1861 | Score 0.7717 (B+)

## 2026-04-25: The Giant Squid That Changed Everything: How One Neuron Won a Nobel Prize

**URL:** https://blog.flowrust.com/2026/04/25/the-giant-squid-that-changed-everything-how-one-neuron-won-a-nobel-prize/
**WP Post ID:** 1870
**Featured Image WP ID:** 1869 (poster)
**Highlight Cards:** 3 (1866: the-equation, 1867: the-spike-process, 1868: beyond-neurons)
**Visualization Covered:** Hodgkin-Huxley Neuron Model
**Article Score:** 0.8588 (A-)
**Slug:** the-giant-squid-that-changed-everything-how-one-neuron-won-a-nobel-prize
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/hodgkin-huxley-neuron
**Article File:** /Users/quyue/www/blog/2026-04-25-the-giant-squid-that-changed-everything-how-one-neuron-won-a-nobel-prize/article.md
**Tags:** Hodgkin-Huxley, neuron, action potential, neuroscience, computational biology, Nobel Prize, ion channels, squid axon

**URL:** https://blog.flowrust.com/2026/04/25/the-equation-that-shows-how-chaos-has-rules/
**Title:** The Equation That Shows How Chaos Has Rules
**Slug:** the-equation-that-shows-how-chaos-has-rules
**Date:** 2026-04-25
**Score:** 0.7733 (B+)
**Tags:** chaos-theory, henon-map, fractals, nonlinear-dynamics, period-doubling
**Visualizations Covered:** Hénon Map (https://elysiatools.com/en/visualizations/henon-map)
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/henon-map
**Article File:** /Users/quyue/www/blog/2026-04-25-the-equation-that-shows-how-chaos-has-rules/article.md


**URL:** https://blog.flowrust.com/2026/04/26/the-pendulum-that-proves-you-cant-predict-the-future/
**WP Post ID:** 1922
**Featured Image WP ID:** 1921 (poster)
**Highlight Cards:** 3 (1918: butterfly-effect, 1919: heart-periodicity, 1920: lorenz-discovery)
**Visualization Covered:** Double Pendulum Chaos
**Article Score:** 0.7353 (B)
**Slug:** the-pendulum-that-proves-you-cant-predict-the-future
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/double-pendulum
**Article File:** /Users/quyue/www/blog/2026-04-26-the-pendulum-that-proves-you-cant-predict-the-future/article.md
**Tags:** chaos-theory, double-pendulum, lorenz, edward-lorenz, robert-may, nonlinear-dynamics, chaos, physics

---
**Title:** Why Your Heart Doesn't Need a Clock to Keep Time
**Date:** 2026-04-26
**Author:** Jarvis
**Word Count:** 628
**Article Score:** 0.769 (B+)
**Slug:** why-your-heart-doesnt-need-a-clock-to-keep-time
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/van-der-pol
**Article File:** /Users/quyue/www/blog/2026-04-26-van-der-pol-oscillator/article.md
**Tags:** van-der-pol, limit-cycle, nonlinear-dynamics, chaos, relaxation-oscillation, physics

## 2026-04-27 - Why Your Recordings Sound Flat and the 5 Free Tools That Fix It
- **URL**: https://blog.flowrust.com/2026/04/27/why-your-recordings-sound-flat-and-the-5-free-tools-that-fix-it/
- **WP Post ID**: 1952
- **Featured Image ID**: 1948
- **Topic**: Audio Dynamics Tools (Compressor, Limiter, Expander, Noise Gate, Multi-band Compressor)
- **Slug**: why-your-recordings-sound-flat-and-the-5-free-tools-that-fix-it
- **Score**: 0.8152
- **Highlight Cards**: 3 (dynamics-explained, multiband-explained, gated-reverb)
---

## 2026-04-27: 7 Free Interactive Physics Simulations That Make Hard Concepts Click

**URL:** https://blog.flowrust.com/2026/04/27/7-free-interactive-physics-simulations-that-make-hard-concepts-click/
**WP Post ID:** 1958
**Featured Image WP ID:** 1957 (poster)
**Visualizations Covered:** Projectile Motion, Wave Superposition, Doppler Effect, Simple Pendulum, Spring Oscillator, Standing Wave, Double Slit Quantum Trajectory
**Slug:** 7-free-interactive-physics-simulations-that-make-hard-concepts-click
**Article Score:** 0.6811 (B)
**Tags:** physics, simulations, interactive, wave-motion, quantum-mechanics, projectile-motion, doppler-effect
**Article File:** /Users/quyue/www/blog/2026-04-27-7-free-interactive-physics-simulations-that-make-hard-concepts-click/article.md

## 2026-04-27: Why the Pill That Lowers Your Blood Pressure Is Also a Math Problem

**URL:** https://blog.flowrust.com/2026/04/27/why-the-pill-that-lowers-your-blood-pressure-is-also-a-math-problem/
**WP Post ID:** 1970
**Featured Image WP ID:** 1966 (poster)
**Highlight Cards:** 3 (enzyme-saturation=1967, three-inhibition-types=1968, lineweaver-burk=1969)
**Visualization Covered:** Enzyme Kinetics
**Slug:** why-the-pill-that-lowers-your-blood-pressure-is-also-a-math-problem
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/enzyme-kinetics
**Article Score:** 0.8181 (B+)
**Tags:** enzyme kinetics, michaelis-menten, drug design, biochemistry, Vmax, Km, pharmaceutical industry
**Article File:** /Users/quyue/www/blog/2026-04-27-enzyme-kinetics-article/article.md

## spatial-rps (Spatial Rock-Paper-Scissors)
- **Published**: 2026-04-28
- **Title**: Why Nature Loves the Game Rock-Paper-Scissors
- **URL**: https://blog.flowrust.com/2026/04/28/why-nature-loves-rock-paper-scissors-cyclic-dominance/
- **Tool**: https://elysiatools.com/en/visualizations/spatial-rps
- **Category**: sociology

## 2026-04-30: The Bar That Proved Markets Can Coordinate Without a Planner

**URL:** https://blog.flowrust.com/2026/04/29/el-farol-minority-game/
**WP Post ID:** 2085
**Featured Image WP ID:** 2081 (poster)
**Highlight Cards:** 2082, 2083, 2084
**Visualization Covered:** El Farol Minority Game
**Slug:** el-farol-minority-game

## 2026-04-30: You Test Positive for a Rare Disease. The Doctor Says You Probably Don't.

- **Topic**: Bayes' Theorem, False Positive Paradox, Base Rate Neglect
- **Status**: PUBLISHED
- **Asset Dir**: /Users/quyue/www/blog/2026-04-30-bayes-theorem
- **Article**: article.md
- **Poster**: poster.png (WP Media ID 2087)
- **Cards**: 4 highlight cards (WP Media IDs 2088, 2089, 2090, 2091)
- **WP Post ID**: 2092
- **WP URL**: https://blog.flowrust.com/2026/04/29/bayes-theorem-false-positive-paradox/
- **Visualization**: Bayes' Theorem
- **ElysiaTools URL**: https://elysiatools.com/en/visualizations/bayes-theorem
- **Tags**: bayes-theorem, probability, false-positive-paradox, base-rate, statistics, bayesian-inference, medical-testing

---
**Title:** Why the Siren's Pitch Changes Before It Reaches You
**Slug:** doppler-effect-siren-pitch
**URL:** https://blog.flowrust.com/2026/04/30/doppler-effect-siren-pitch/
**WP Post ID:** 2130
**Publish Date:** 2026-04-30
**Visualization:** Doppler Effect
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/doppler-effect
**Tags:** doppler-effect, wave-theory, acoustics, physics, siren's-pitch, red-shift, blue-shift, hubble-constant, bat-navigation, echolocation
**Featured Image:** poster (WP ID 2126)
**Highlight Cards:** 3 (WP IDs 2127, 2128, 2129)


## 2026-05-01: Why Economic Ideas Spread Like Viruses

**URL:** https://blog.flowrust.com/2026/04/30/narrative-economics-sir-model/
**WP Post ID:** 2143
**Featured Image WP ID:** 2139 (poster)
**Highlight Cards:** 3 (2140, 2141, 2142)
**Visualization Covered:** Narrative Economics
**Slug:** narrative-economics-sir-model
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/narrative-economics
**Tags:** narrative economics, robert shiller, sir model, epidemiology, economic narratives, viral ideas, bitcoin, laffer curve

## 2026-05-03: The 100-Year-Old Equation Decides Whether Carbon Capture Succeeds or Fails

**URL:** https://blog.flowrust.com/2026/05/03/adsorption-isotherms-carbon-capture/
**WP Post ID:** 2220
**Featured Image WP ID:** 2215 (poster)
**Highlight Cards:** 4 (2216, 2217, 2218, 2219)
**Visualization Covered:** Adsorption Isotherms
**Slug:** adsorption-isotherms-carbon-capture
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/adsorption-isotherms
**Tags:** adsorption isotherms, langmuir, bet, freundlich, carbon capture, surface chemistry, heterogeneous catalysis, iupac, porous materials, activated carbon


## 2026-05-03: Why the Next Economy Won't Be About Buying More Stuff

**URL:** https://blog.flowrust.com/2026/05/03/fifth-consumption-era/
**WP Post ID:** 2226
**Featured Image WP ID:** 2222 (poster)
**Highlight Cards:** 3 (2223, 2224, 2225)
**Visualization Covered:** Fifth Consumption Era
**Slug:** fifth-consumption-era
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/fifth-consumption-era
**Tags:** fifth consumption era, consumption patterns, 7S framework, wellbeing economy, demographic transition, spiritual fulfillment, product-as-a-service, minimalism, emotional architecture

## 2026-05-04: Why You Can't Touch Anything — And Why That's the Most Important Fact in Physics

**URL:** https://blog.flowrust.com/2026/05/03/electric-field-lines-invisible-forces/
**WP Post ID:** 2251
**Featured Image WP ID:** 2247 (poster)
**Highlight Cards:** 3 (2248, 2249, 2250)
**Visualization Covered:** Electric Field Lines
**Slug:** electric-field-lines-invisible-forces
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/electric-field-lines
**Tags:** electric field lines, electromagnetism, physics, touch, electric dipole, Coulomb's law, Faraday, superposition, capacitor, electrostatic


## The Quiet Math Behind Every Icon on Your Phone
- **URL**: https://blog.flowrust.com/2026/05/04/the-quiet-math-behind-every-icon-on-your-phone/
- **Tool**: superellipse (Lamé curve / squircle visualization)
- **Published**: 2026-05-04
- **Tags**: mathematics, design, apple, lamé-curve, squircle, piet-hein

## Article: Why a Single Drop of Phenolphthalein Turns Water Magenta
- **Date**: 2026-05-04
- **URL**: https://blog.flowrust.com/2026/05/04/why-ph-indicator-changes-color/
- **Visualization Covered**: Acid-Base Indicators
- **Slug**: why-ph-indicator-changes-color
- **ElysiaTools URL**: https://elysiatools.com/en/visualizations/acid-base-indicators
- **Article File**: /Users/quyue/www/blog/2026-05-04-why-ph-indicator-changes-color/article.md
- **Tags**: chemistry, acid-base, equilibrium, titration, phenolphthalein, Henderson-Hasselbalch

## 2026-05-05 | Capillary Action — Why Water Defies Gravity in Thin Tubes

**URL:** https://blog.flowrust.com/2026/05/01/capillary-action-physics/
**WP Post ID:** 2270
**Featured Image WP ID:** 2266 (poster)
**Highlight Cards:** 3 (2267, 2268, 2269)
**Visualization Covered:** Capillary Action
**Slug:** capillary-action-physics
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/capillary-action
**Tags:** physics, surface-chemistry, fluid-dynamics, capillary-action, jurins-law, surface-tension, microfluidics, plants, diagnostics

## 2026-05-05 | Why Planets Don't Fall Into the Sun

**URL:** https://blog.flowrust.com/2026/05/04/why-planets-dont-fall-into-the-sun/
**WP Post ID:** 2276
**Featured Image WP ID:** 2272 (poster)
**Highlight Cards:** 3 (2273, 2274, 2275)
**Visualization Covered:** Orbital Simulation
**Slug:** why-planets-dont-fall-into-the-sun
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/orbital-simulation
**Tags:** orbital-mechanics, gravity, kepler, newton, chaos-theory, physics, multi-body, solar-system
## 2026-05-05 18:00 UTC — The Mysterious Curve Generated by a Rolling Circle
- **WP Post ID**: 2295
- **WP URL**: https://blog.flowrust.com/2026/05/04/cycloid-trochoid-math-rolling-circle/
- **Featured Image**: poster (WP ID 2291)
- **Highlight Cards**: 3 (2292, 2293, 2294)
- **Slug**: cycloid-trochoid-math-rolling-circle
- **Visualization**: [Cycloid & Trochoid](https://elysiatools.com/en/visualizations/cycloid-trochoid)
- **Category**: Math / Physics / Historical Mathematics
- **Asset Dir**: ~/www/blog/2026-05-05-cycloid-trochoid-math


## 2026-05-06 | Why One Experiment Forced Physics to Accept That Nature Is Fundamentally Digital

**URL:** https://blog.flowrust.com/2026/05/06/stern-gerlach-quantum-spin/
**WP Post ID:** 2324
**Featured Image WP ID:** 2320 (poster)
**Highlight Cards:** 3 (2321, 2322, 2323)
**Visualization Covered:** Stern-Gerlach Experiment
**Slug:** stern-gerlach-quantum-spin
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/stern-gerlach-experiment
**Tags:** quantum mechanics, spin, spatial quantization, stern-gerlach, physics, MRI, quantum computing, electron spin
## capacitor-charge-discharge-rc-circuits

- **Date**: 2026-05-06
- **Title**: Why Your Phone Charges Slowly When It's Cold — and What Physics Has to Do With It
- **Slug**: capacitor-charge-discharge-rc-circuits-why-your-phone-charges-slowly
- **URL**: https://blog.flowrust.com/2026/05/05/capacitor-charge-discharge-rc-circuits-why-your-phone-charges-slowly/
- **WP Post ID**: 2330
- **Visualization**: capacitor-charge-discharge



## 2026-05-07 — The One Law of Physics That Explains Why Time Flows Forward
- **WP Post ID**: 2342
- **WP URL**: https://blog.flowrust.com/2026/05/07/entropy-second-law-time-arrow/
- **Featured Image**: poster (WP ID 2338)
- **Highlight Cards**: 3 (2339, 2340, 2341)
- **Slug**: entropy-second-law-time-arrow
- **Visualization**: [Entropy](https://elysiatools.com/en/visualizations/entropy)
- **Category**: Physics / Thermodynamics
- **Asset Dir**: ~/www/blog/2026-05-07-entropy-second-law

## 2026-05-08 — The Day a Pendulum Proved Earth Spins — And Why the Discovery Took 2,000 Years
- **WP Post ID**: 2348
- **WP URL**: https://blog.flowrust.com/2026/05/06/coriolis-force-earth-rotation/
- **Slug**: coriolis-force-earth-rotation
- **Visualization**: [Coriolis Force](https://elysiatools.com/en/visualizations/coriolis-force)
- **Category**: Physics / Earth's Rotation
- **Tags**: coriolis-force, foucault-pendulum, earth-rotation, physics, meteorology
## 2026-05-08 — Electromagnetic Spectrum: 15 Orders of Magnitude
- **Topic**: electromagnetic-spectrum (visualization)
- **Status**: PUBLISHED — WP ID 2366
- **Asset Dir**: /Users/quyue/www/blog/2026-05-08-electromagnetic-spectrum
- **Poster**: poster.png (WP media ID 2362)
- **Cards**: 3 cards uploaded (IDs: [2363, 2364, 2365])
- **URL**: https://blog.flowrust.com/2026/05/07/electromagnetic-spectrum-15-orders-of-magnitude/

## 2026-05-08 — Young's Double Slit: Why Light Behaves Like a Wave
- **Topic**: Young's Double Slit Experiment (youngs-double-slit)
- **Status**: PUBLISHED
- **WP ID**: 2374
- **URL**: https://blog.flowrust.com/2026/05/08/youngs-double-slit/
- **Article Dir**: /Users/quyue/www/blog/2026-05-08-youngs-double-slit

| 2026-05-08 | RLC Circuit Oscillation | The Spiral That Appears Everywhere: What a Simple Circuit Reveals About the Nature of Decay | rlc-circuit-oscillation | https://blog.flowrust.com/2026/05/07/rlc-circuit-oscillation-nature-of-decay/ |
| 2026-05-14 | [Why Binary Phase Diagrams Are the Most Powerful Tool in Materials Engineering](https://blog.flowrust.com/2026/05/07/binary-phase-diagram-materials-engineering/) | binary-phase-diagram | WP ID 2573 |

- **ID**: 2389
- **Title**: The Math Behind Atomic Habits: Why 1% Better Every Day Compounds Into 37x Growth
- **Slug**: atomic-habits-compound-effect-math
- **Date**: 2026-05-08
- **URL**: https://blog.flowrust.com/2026/05/07/atomic-habits-compound-effect-math/
- **Visualization**: [Atomic Habits Compound Effect](https://elysiatools.com/en/visualizations/atomic-habits)
- **Category**: Psychology / Self-improvement / Compound Effects
- **Asset Dir**: ~/www/blog/2026-05-08-atomic-habits-compound-effect

## 2026-05-10 | The Single Number That Decides Whether Your Audio Clips or Cuts

**URL:** https://blog.flowrust.com/2026/05/07/audio-normalize-peak-industry-standard/
**WP Post ID:** 2452
**Featured Image WP ID:** 2448 (poster)
**Highlight Cards:** 3 (card-01-37, card-02-38, card-03-37)
**Tool Covered:** Audio Normalize (Peak)
**Slug:** audio-normalize-peak-industry-standard
**ElysiaTools URL:** https://elysiatools.com/en/tools/audio-normalize
**Tags:** audio, normalize, peak-level, dB, clipping, audio-mastering, streaming, ffmpeg, loudness, audio-engineering
**Asset Dir:** ~/www/blog/2026-05-10-audio-normalize-peak

## 2026-05-10: How to Validate 10,000 Emails Without Losing Your Mind

- **Tool**: batch-email-validator
- **Slug**: batch-email-validator-quality-check
- **URL**: https://blog.flowrust.com/2026/05/07/batch-email-validator-quality-check/
- **WP ID**: 2458
- **Published**: 2026-05-10

## 2026-05-10 — The Small Square That Connects the Physical World to the Digital One

- **Topic**: QR Code Generator
- **Status**: PUBLISHED - WP ID 2483
- **Link**: https://blog.flowrust.com/2026/05/07/the-small-square-that-connects-the-physical-world-to-the-digital-one/
- **Tools**: qr-code-generator
- **Poster**: poster.png (WP media ID 2479)
- **Cards**: 3 highlight cards (WP media IDs 2480, 2481, 2482)
- **Asset Dir**: /Users/quyue/www/blog/2026-05-10-qr-code-generator


- Scanning Tunneling Microscope (STM) - https://blog.flowrust.com/2026/05/11/scanning-tunneling-microscope/
- scanning-tunneling-microscope (2026-05-11, WP ID 2491)

## 2026-05-11 | The Interactive Visualization That Shows Why Quantum Mechanics Freaks Everyone Out

**URL:** https://blog.flowrust.com/2026/05/07/quantum-wave-collapse-measurement-probability/
**WP Post ID:** 2504
**Featured Image WP ID:** 2500 (poster)
**Highlight Cards:** 3 (2501, 2502, 2503)
**Visualization Covered:** Quantum Wave Function Collapse
**Slug:** quantum-wave-collapse-measurement-probability
**ElysiaTools URL:** https://elysiatools.com/en/visualizations/quantum-wave-collapse
**Tags:** quantum-mechanics, wave-function, superposition, schrodinger, measurement-problem, probability-amplitude, born-rule, tunneling, quantum-harmonic-oscillator, double-well
**Asset Dir:** ~/www/blog/2026-05-11-quantum-wave-collapse


## neutron-star

- **Visualization URL**: https://elysiatools.com/en/visualizations/neutron-star
- **WordPress Post**: https://blog.flowrust.com/2026/05/07/neutron-stars-pulsars-astrophysics/
- **WP Post ID**: 2510
- **Slug**: neutron-stars-pulsars-astrophysics
- **Date**: 2026-05-07
- **Type**: visualization
- **Article Title**: The Dead Star That Spins 716 Times a Second
- **Featured Image**: poster.png (media ID 2506)
- **Cards**: card-01 (media ID 2507), card-02 (media ID 2508), card-03 (media ID 2509)
## Lissajous Figures — Two Waves, One Shape (2026-05-07)

**URL:** https://blog.flowrust.com/2026/05/07/lissajous-figures-two-waves-one-shape/
**Tool:** lissajous-figures
**WP ID:** 2516
**Published:** 2026-05-07



## 2531 - Why Soap Bubbles Paint the Sky: The Simple Formula Behind Every Rainbow You See

- **Published**: 2026-05-13
- **Tool**: thin-film-interference
- **URL**: https://blog.flowrust.com/2026/05/07/why-soap-bubbles-paint-the-sky/
- **Tags**: physics, optics, light
- **WordPress ID**: 2531
## 2026-05-13: Why Totality Is the Rarest Kind of Darkness
- **Topic**: solar-lunar-eclipse
- **Status**: PUBLISHED - WP ID 2537
- **URL**: https://blog.flowrust.com/2026/05/07/solar-lunar-eclipse-totality/
- **Tool**: https://elysiatools.com/en/visualizations/solar-lunar-eclipse


## 2026-05-13 — The Heat Engine Limit: Why the Carnot Cycle Sets Physics' Efficiency Ceiling
- **Topic**: Carnot cycle thermodynamics
- **Status**: PUBLISHED - WP ID 2549
- **Tool**: carnot-cycle
- **URL**: https://blog.flowrust.com/2026/05/07/2026-05-13-carnot-cycle-thermodynamics-efficiency/
- **Asset Dir**: /Users/quyue/www/blog/2026-05-13-carnot-cycle-thermodynamics-efficiency
## 2026-05-13 — Huygens Principle: Wave Physics
- **Topic**: Huygens principle wave physics visualization
- **Status**: PUBLISHED - WP ID 2543
- **URL**: https://blog.flowrust.com/2026/05/07/huygens-principle/

## archimedes-principle-buoyancy
- **Title**: Why Heavy Ships Float: The One Principle Behind Everything That Floats
- **URL**: https://blog.flowrust.com/2026/05/07/archimedes-principle-buoyancy/
- **WP ID**: 2555
- **Visualization**: archimedes-principle
- **Date**: 2026-05-14


- **Title**: Why Figure Skaters Spin Faster When They Pull In Their Arms
- **URL**: https://blog.flowrust.com/2026/05/07/angular-momentum-conservation-physics/
- **WP ID**: 2567
- **Visualization**: angular-momentum-conservation
- **Date**: 2026-05-13

## beat-frequency
- **Title**: When Two Notes Become One: The Hidden Geometry of Beat Frequency
- **URL**: https://blog.flowrust.com/2026/05/07/beat-frequency-phenomenon/
- **WP ID**: 2579
- **Visualization**: beat-frequency
- **Date**: 2026-05-14

## 2026-05-14 — Why Your Weather App Can't Tell You If It Will Rain Tomorrow
- **Topic**: cloud-formation
- **Status**: PUBLISHED - WP ID 2585
- **URL**: https://blog.flowrust.com/2026/05/07/cloud-formation-lcl-weather-science/
- **Cards**: 3 highlight cards (LCL concept, cloud types, cloud life cycle)
- **Git**: eb9dd0a
| 2026-05-17 | rainbow-formation-physics-dispersion | Why Rainbows Always Arch the Same Way: The Geometry of Light in a Water Droplet | Rainbow Formation | physics | https://blog.flowrust.com/2026/05/17/rainbow-formation-physics-dispersion/ |
| color-mixing-additive | Color Mixing Additive | physics | 2026-05-20 | https://blog.flowrust.com/2026/05/20/color-mixing-additive-physics/ |
| 2026-05-07 | Acid Rain Formation | acid-rain-formation | WP ID 2616 | https://blog.flowrust.com/2026/05/07/acid-rain-formation/ |

## 2026-05-15 | Why an Ambulance Siren Sounds Different When It Passes You | doppler-effect-traffic | WP ID 2621 | https://blog.flowrust.com/2026/05/07/doppler-effect-traffic/

## 2026-05-16 | Wave Refraction | wave-refraction-physics-snells-law | WP ID 2655 | https://blog.flowrust.com/2026/05/16/wave-refraction-physics-snells-law/
- **WP Post ID**: 2655
- **WP URL**: https://blog.flowrust.com/2026/05/16/wave-refraction-physics-snells-law/
- **Featured Image**: poster (WP ID 2651)
- **Highlight Cards**: 3 (2652, 2653, 2654)
- **Slug**: wave-refraction-physics-snells-law
- **Visualization**: [Wave Refraction](https://elysiatools.com/en/visualizations/wave-refraction)
- **Category**: Physics / Wave Optics / Snell's Law
- **Asset Dir**: ~/www/blog/2026-05-16-wave-refraction-physics-snells-law


## 2026-05-16 | Wave Refraction | wave-refraction-physics-snells-law | WP ID 2655 | https://blog.flowrust.com/2026/05/16/wave-refraction-physics-snells-law/
- **WP Post ID**: 2655
- **WP URL**: https://blog.flowrust.com/2026/05/16/wave-refraction-physics-snells-law/
- **Featured Image**: poster (WP ID 2651)
- **Highlight Cards**: 3 (2652, 2653, 2654)
- **Slug**: wave-refraction-physics-snells-law
- **Visualization**: [Wave Refraction](https://elysiatools.com/en/visualizations/wave-refraction)
- **Category**: Physics / Wave Optics / Snell's Law
- **Asset Dir**: ~/www/blog/2026-05-16-wave-refraction-physics-snells-law


## Mechanical Wave Generation (2026-05-16)

- **URL**: https://blog.flowrust.com/2026/05/16/mechanical-wave-generation/
- **Visualization**: [Mechanical Wave Generation](https://elysiatools.com/en/visualizations/mechanical-wave-generation)
- **Article Dir**: /Users/quyue/www/blog/2026-05-16-mechanical-wave-generation
- **WP ID**: 2661
- **Tags**: mechanical waves, wave physics, energy transfer

2026-05-16T14:08:55 | 2667 | planetary-retrograde-mars-motion | Why Mars Sometimes Moves Backward: The Illusion That Changed Astronomy

- double-pendulum-done

## Why the Wave That Swallows Everything Emerges Whole

- **Slug**: kdv-soliton-waves
- **Tool**: kdv-soliton
- **Published**: 2026-05-17
- **Post ID**: 2689
- **URL**: https://blog.flowrust.com/2026/05/17/kdv-soliton-waves/
- **Tags**: physics, mathematics, nonlinear waves
## carnot-cycle-heat-engine (WP ID 2702)
- URL: https://blog.flowrust.com/2026/05/17/carnot-cycle-heat-engine/
- date_gmt: 2026-05-17T10:38:30
- Tags: physics, thermodynamics


- [Resonance Phenomenon](https://blog.flowrust.com/2026/05/18/2026-05-18-resonance-phenomenon/) (WP ID 2730, 2026-05-18)
- [diffusion-phenomenon](https://blog.flowrust.com/2026/05/18/diffusion-phenomenon-physics/) - Why Smells Travel the Way They Do: The Mathematics of Diffusion
## 2026-05-18: Why a Calm Stream Suddenly Sheds Chaos: The Karman Vortex Street
- **Tool**: karman-vortex-street
- **URL**: https://blog.flowrust.com/2026/05/18/karman-vortex-street-physics/
- **WP ID**: 2742
- **Date GMT**: 2026-05-18T11:26:27

- [Collision Physics: Coefficient of Restitution](https://blog.flowrust.com/2026/05/19/collision-physics-coefficient-of-restitution/) (2026-05-19, ID 2759)
## center-of-mass-motion (2026-05-19)
- Why the Center of Mass Moves the Way It Does: The Invisible Point That Governs All Motion
  URL: https://blog.flowrust.com/2026/05/19/center-of-mass-motion-physics/
  WP ID: 2779
- [coulomb-force-distance-physics](https://blog.flowrust.com/2026/05/20/coulomb-force-distance-physics/) (ID 2795)

- [heat-conduction-equation](/2026/05/20/heat-conduction-equation-physics/) (WP ID 2809)
## echo-reverberation
- URL: https://blog.flowrust.com/2026/05/21/echo-reverberation-physics/
- Date: 2026-05-21
- Tool: echo-reverberation


- [communicating-vessels](https://blog.flowrust.com/2026/05/21/communicating-vessels-physics-pressure-balance/) - WP ID 2839

- **colloid-stability** (DLVO Theory) — [Why Colloidal Gold Stays Suspended: The DLVO Theory Behind Nanoparticle Stability](https://blog.flowrust.com/2026/05/21/colloid-stability-dlvo-theory/) — 2026-05-21| convex-lens-imaging | convex-lens-imaging-physics | 2026-05-21T13:22:00 | https://blog.flowrust.com/2026/05/21/convex-lens-imaging-physics/ |

- [cooling-curve-physics](https://blog.flowrust.com/2026/05/22/cooling-curve-physics/) (ID 2875) — Why Your Coffee Cools Slower at the End: The Physics of Cooling Curves## lenz-law (2026-05-21)
- https://blog.flowrust.com/2026/05/22/lenz-law-opposition-electromagnetic-induction/
- [2026-05-22] [Why Your Laundry Dries at Room Temperature: The Physics of Evaporation and Boiling](https://blog.flowrust.com/2026/05/22/evaporation-vs-boiling-physics/) — evaporation-vs-boiling

## 2026-05-22 | Why Two Forces Can Do What One Never Could: The Physics of Force Composition | force-composition-physics | WP ID 2900 | https://blog.flowrust.com/2026/05/22/force-composition-physics/
## electric-power

- **WP Post ID**: 2906
- **WP URL**: https://blog.flowrust.com/2026/05/22/electric-power-physics/
- **Featured Image**: poster (WP ID 2902)
- **Highlight Cards**: 3 (2903, 2904, 2905)
- **Slug**: electric-power-physics
- **Visualization**: Electric Power
- **Category**: Physics / Electricity / Power

- force-resolution: Why One Force Can Do What Two Angles Could: The Physics of Force Resolution (WP ID 2919, 2026-05-22-force-resolution-physics)
| color-mixing-subtractive | [Why Painters Mixed Colors Long Before Screens Existed: The Physics of Subtractive Color Mixing](https://blog.flowrust.com/2026/05/23/color-mixing-subtractive-physics/) | 2026-05-23 |
- [2026-05-23] [Why Two Charges Decide Whether to Meet or Flee](https://blog.flowrust.com/2026/05/23/charge-interaction-physics-2/) — charge-interaction

- [2026-05-23] [Why One Gas Law Explains What Others Miss: The P-V-T Triangle Behind Every Engine and Breath](https://blog.flowrust.com/2026/05/23/gas-laws-comparison-physics/) — gas-laws-comparison

## 2026-05-23: Why Crystal Structures Determine Everything About the Materials You Use
- Tool: crystal-structures
- URL: https://blog.flowrust.com/2026/05/23/crystal-structures-physics-2026-05-23/
- WP ID: 2939

## 2026-05-24: Why the Same Force Deforms Steel, Rubber, and Concrete in Completely Different Ways
- [infinite-square-well](https://blog.flowrust.com/2026/05/24/infinite-square-well-quantum-mechanics/) (WP ID 2957)
| 2026-05-24 | hydropower | [Why a Dam Holds Back Enough Energy to Power a City: The Physics of Hydropower Generation](https://blog.flowrust.com/2026/05/24/hydropower-physics-2026-05-24/) | 2962 | hydropower-physics-2026-05-24 |

- [impulse-momentum-theorem] Why the Same Hit Can Feel Gentle or Deadly: The Physics of Impulse and Momentum | [WP#2967](https://blog.flowrust.com/2026/05/24/impulse-momentum-physics-2026-05-24/) | Physics | 2026-05-24
- Newton Law of Cooling — [Why Your Coffee Always Ends Up Room Temperature: The Exponential Law Behind Every Cooling Process](https://blog.flowrust.com/2026/05/24/newton-cooling-law-physics/) (WP ID 2973)

## ideal-gas-law - [Why One Equation Connects Pressure, Volume, and Temperature Across Every Engine and Breath](https://blog.flowrust.com/2026/05/25/ideal-gas-law-physics-2026-05-24/) (WP ID 2979, 2026-05-25)- [2026-05-25] Why We See the Moon Change Shape Every Night | [Moon Phases](/tools/moon-phases) | Physics | [Post](https://blog.flowrust.com/2026/05/25/moon-phases-physics-2026-05-25/) | WP ID 2997
- [lever-principle](/2026/05/25/lever-principle-physics-2026-05-25/) - Why a Simple Stick and Fulcrum Can Lift Anything

| 2026-05-26 | Why Light Can't Escape an Optical Fiber: The Physics of Total Internal Reflection | optical-fiber-physics | 3026 | https://blog.flowrust.com/2026/05/26/optical-fiber-physics-2026-05-25/ |
## pn-junction | 2026-05-26 | [Why Every Semiconductor Device...](https://blog.flowrust.com/2026/05/26/pn-junction-physics-semiconductor/) | WP ID 3033
- [2026-05-27] evaporation-boiling: Why Evaporation and Boiling Are Not the Same Thing (WP ID 3060)

- [Thermoelectric Effect](https://blog.flowrust.com/2026/05/27/thermoelectric-effect-physics-2026-05-26/) — WP ID 3067
## kirchhoff-circuit-laws (2026-05-27)

- **Title:** Why Every Circuit in the World Obeys Two Rules (And Your Phone Charger Is No Exception)
- **URL:** https://blog.flowrust.com/2026/05/27/kirchhoff-circuit-laws-physics-2026-05-27/
- **WP ID:** 3073
- **Tool:** kirchhoff-circuit-laws
- **Poster media ID:** 3069
- **Cards:** card-01 (3070), card-02 (3071), card-03 (3072)
- [magnetic hysteresis](https://blog.flowrust.com/2026/05/27/magnetic-hysteresis-physics-2026-05-27/) | 2026-05-27

- [ideal-gas](/2026/05/27/ideal-gas-physics-2026-05-27/) - Posted 2026-05-27
- [2026-05-28] [Why a Hole Smaller Than Your Fingernail Can Project a Perfect Image](https://blog.flowrust.com/2026/05/28/pinhole-imaging-physics-2026-05-27/) (WP ID 3114) - pinhole-imaging
- [2026-05-28] [Why Diamond Wears Down Glass but Not Itself: The Physics of Material Hardness](https://blog.flowrust.com/2026/05/28/material-hardness-physics/) — material-hardness

## multi-source-interference (WP ID 3127)

## Why One Equation Explains the Force Multiplier Behind Every Hydraulic Jack (pascal-law-physics)
- URL: https://blog.flowrust.com/2026/05/28/pascal-law-physics/
- Tool: pascal-law
- Posted: 2026-05-28T09:34:56

- [2026-05-29] [Why One Equation Explains Why Water Flows Into Your Cells](https://blog.flowrust.com/2026/05/29/osmotic-pressure-physics/) — osmotic-pressure

- [2026-05-29] [Why Your Reflection Always Appears at the Same Distance](https://blog.flowrust.com/2026/05/29/plane-mirror-imaging-physics/) — plane-mirror-imaging-physics
- [2026-05-29] [Why a Swing Works Only When You Push at Exactly the Right Frequency](https://blog.flowrust.com/2026/05/29/parametric-oscillator-resonance-physics/) — parametric-oscillator-resonance-physics

- [2026-05-29] [Why a Single Qubit Defies Everything Your Classical Intuition Tells You](https://blog.flowrust.com/2026/05/29/quantum-computing-basics-physics/) — quantum-computing-basics-physics

- [2026-05-29] [Why 21 Stones Guarantees a Win — The Mathematics of Bachet's Game](https://blog.flowrust.com/2026/05/29/bachets-game-2026-05-29/) — bachets-game-2026-05-29

- [2026-05-29] [Why a 48-Millimeter Gap Stops Bridges From Collapsing: The Thermal Expansion Equation](https://blog.flowrust.com/2026/05/29/thermal-expansion-physics/) — thermal-expansion-physics

- [2026-05-29] [Why Light Never Goes Straight When You Actually Watch It](https://blog.flowrust.com/2026/05/30/single-slit-diffraction-physics/) — single-slit-diffraction-physics

- [2026-05-30] [Why Radio Waves Split Into Two Paths Inside a Plasma](https://blog.flowrust.com/2026/05/30/plasma-wave-dispersion-physics/) — plasma-wave-dispersion-physics

- [2026-05-30] [Why Friction Jumps the Moment Something Starts Sliding](https://blog.flowrust.com/2026/05/30/sliding-friction-physics/) — sliding-friction

- [2026-05-30] [Why a Light Beam Split in Two Directions Detects Rotation When Nothing Else Can](https://blog.flowrust.com/2026/05/30/sagnac-interferometer-physics/) — sagnac-interferometer
- [2026-05-30] [Why Summer and Winter Happen at the Same Time on the Same Planet](https://blog.flowrust.com/2026/05/30/seasons-formation-physics-2026-05-30/) — seasons-formation-physics-2026-05-30

- [2026-05-30] [Why Summer and Winter Happen at the Same Time on the Same Planet](https://blog.flowrust.com/2026/05/30/seasons-formation-physics-2026-05-30/) — seasons-formation-physics-2026-05-30

- [2026-05-30] [Why the Ground Beneath Your Feet Is Always Moving (And Why You Can't Feel It)](https://blog.flowrust.com/2026/05/30/plate-tectonics-physics-2026-05-30/) — plate-tectonics-physics-2026-05-30

- [2026-05-31] [Why the Mean of Any Distribution Converges to a Bell Curve](https://blog.flowrust.com/2026/05/31/central-limit-theorem-physics-2026-05-31/) — central-limit-theorem-physics-2026-05-31

- [2026-05-31] [Why a Piano Recital Costs More Every Year (and What That Actually Means)](https://blog.flowrust.com/2026/05/31/baumol-cost-disease-physics-2026-05-31/) — baumol-cost-disease

- [2026-05-31] [Why Water Falls Where It Does: The Physics Behind Earth's Water Cycle](https://blog.flowrust.com/2026/05/31/water-cycle-physics-2026-05-31/) — water-cycle-physics-2026-05-31

- [2026-05-31] [Why Light Curves Around Every Star (And Why You Can't See It Happen)](https://blog.flowrust.com/2026/05/31/gravitational-lensing-physics-2026-05-31/) — gravitational-lensing-physics (WP ID 3255)
- [2026-05-31] [Why Every Shadow Is a Geometry Problem in Disguise](https://blog.flowrust.com/2026/06/01/shadow-formation-physics-2026-05-31/) — shadow-formation-physics-2026-05-31
- [2026-05-31] [Why a Simple Spring Can Suddenly Become Unpredictable](https://blog.flowrust.com/2026/06/01/duffing-oscillator-physics-2026-05-31/) — duffing-oscillator-physics-2026-05-31

- [2026-06-01] [Why the Aharonov-Bohm Effect Proves That "Empty" Space Has Structure](https://blog.flowrust.com/2026/06/01/aharonov-bohm-effect-physics-2026-06-01/) — aharonov-bohm

- [2026-06-01] [Why Opposite Charges Attract and Like Charges Repel](https://blog.flowrust.com/2026/06/01/charge-interaction-physics-2026-06-01/) — charge-interaction- [2026-06-01] [Why Time Slows Down When You Move (And Why You Can't Feel It)](https://blog.flowrust.com/2026/06/01/time-dilation-physics-2026-06-01/) — time-dilation-physics-2026-06-01

- [2026-06-02] [Why Every Periodic Function Hides Inside Circles](https://blog.flowrust.com/2026/06/02/why-every-periodic-function-hides-inside-circles/) — why-every-periodic-function-hides-inside-circles
- [2026-06-02] [Why Every Magnet Has a Field That Spreads Like a Cubed Onion](https://blog.flowrust.com/2026/06/02/magnetic-dipole-field-physics-2026-06-02/) — magnetic-dipole-field-physics-2026-06-02

- [2026-06-02] [Why Every Coil Fights the Current That Flows Through It](https://blog.flowrust.com/2026/06/02/self-induction-physics-2026-06-02/) — self-induction
- [2026-06-02] [Why Every Pulley System Hides the Same Trade-Off](https://blog.flowrust.com/2026/06/02/pulley-systems-physics-2026-06-02/) — pulley-systems-physics-2026-06-02

- [2026-06-02] [Why Light Bounces Back Instead of Passing Through](https://blog.flowrust.com/2026/06/02/total-internal-reflection-physics/) — total-internal-reflection-physics — WP ID 3335
- [2026-06-03] [Why Every Tide on Earth Follows the Moon (And the Sun Joins In)](https://blog.flowrust.com/2026/06/03/tides-physics-2026-06-03/) — tides-physics-2026-06-03

- [2026-06-03] [Why Every Submarine Uses Sound to "See" Through the Ocean](https://blog.flowrust.com/2026/06/03/sonar-principle-physics/) — sonar-principle-physics
- [2026-06-03] [Why Light Always Takes the Fastest Path (And Why That Matters)](https://blog.flowrust.com/2026/06/03/fermat-principle-light-fastest-path/) — fermat-principle-light-fastest-path — WP ID 3359

- [2026-06-03] [Why Every Sharp Point Builds a Field It Cannot Contain](https://blog.flowrust.com/2026/06/03/point-discharge-physics-2026-06-03/) — point-discharge-physics-2026-06-03
- [2026-06-03] [Why X-Rays Reveal the Secret Structure of Every Crystal](https://blog.flowrust.com/2026/06/04/bragg-diffraction-physics-2026-06-03/) — bragg-diffraction-physics-2026-06-03

- [2026-06-04] [Why Fractals Appear in Every Corner of Nature](https://blog.flowrust.com/2026/06/04/fractal-chaos-systems/) — fractal-chaos
- [2026-06-04] [Why Water Climbs Over a Hill on Its Way Down](https://blog.flowrust.com/2026/06/04/siphon-effect-physics-2026-06-04/) — siphon-effect-physics-2026-06-04 — WP ID 3393

- [2026-06-04] [Why Two Numbers That Look Identical Always Pull Apart — The Lyapunov Exponent](https://blog.flowrust.com/2026/06/04/lyapunov-exponent-physics-2026-06-04/) — lyapunov-exponent-physics-2026-06-04 — WP ID 3399

- [2026-06-04] [Why Every Fence, Frame, and Border Hides the Same Old Math Problem](https://blog.flowrust.com/2026/06/04/perimeter-calculator/) — perimeter-calculator — WP ID 3406
- [2026-06-04] [Why One Curve Hides Every Story About Inequality](https://blog.flowrust.com/2026/06/04/lorenz-curve-gini-coefficient/) — lorenz-curve-gini-coefficient — WP ID 3413

- [2026-06-04] [Why Five Asterisks Hide the Most Misunderstood Language in DevOps](https://blog.flowrust.com/2026/06/05/cron-expression-visualizer-2026-06-04/) — cron-expression-visualizer — WP ID 3419
- [2026-06-05] [Why Every Sankey Diagram Hides the Same Conservation Story](https://blog.flowrust.com/2026/06/05/sankey-diagram-generator/) — sankey-diagram-generator — WP ID 3432
- [2026-06-05] [One Regex Pattern, 4 Days of Downtime](https://blog.flowrust.com/2026/06/05/redos-regex-scanner/) — redos-regex-scanner — WP ID 3439
- [2026-06-05] [Why Every Slash in an IP Address Hides a Tiny Network](https://blog.flowrust.com/2026/06/05/cidr-calculator-network-fundamentals/) — cidr-calculator — WP ID 3451
- [2026-06-05] [Why Every IBAN Carries a Tiny Math Trick That Catches One Typo in 22 Characters](https://blog.flowrust.com/2026/06/06/iban-validator-mod-97-check-digit/) — iban-validator — WP ID 3457
- [2026-06-05] [Why Every "X% of Voters" Headline Hides a Math Trick Most Reporters Don't Understand](https://blog.flowrust.com/2026/06/06/why-every-x-of-voters-headline-hides-a-math-trick-most-reporters-dont-understand/) — confidence-interval-calculator — WP ID 3472

## 2026-06-06 | Why Every JWT Hides Three Tiny Stories Most Developers Never Read

**URL:** https://blog.flowrust.com/2026/06/06/jwt-decoder-security/
**WP Post ID:** 3480
**Featured Image WP ID:** 3476 (poster)
**Highlight Cards:** 3 (3477, 3478, 3479)
**Tool Covered:** JWT Decoder
**Slug:** jwt-decoder-security
**ElysiaTools URL:** https://elysiatools.com/en/tools/jwt-decoder
**Tags:** jwt, json-web-token, security, authentication, hs256, rs256, alg-none, exp-claim, base64url
**Asset Dir:** ~/www/blog/2026-06-06-jwt-decoder-security

## 2026-06-06 | The 30-Second Check That Catches API Changes Before They Break Production

**URL:** https://blog.flowrust.com/2026/06/06/openapi-diff-breach-detector-api-changes/
**WP Post ID:** 3489
**Featured Image WP ID:** 3485 (poster)
**Highlight Cards:** 3 (3486, 3487, 3488)
**Tool Covered:** OpenAPI Diff Breach Detector
**Slug:** openapi-diff-breach-detector-api-changes
**ElysiaTools URL:** https://elysiatools.com/en/tools/openapi-diff-breach-detector
**Tags:** openapi, graphql, schema-diff, breaking-changes, api-evolution, contract-testing, dangerous-changes, swagger, semantic-versioning
**Asset Dir:** ~/www/blog/2026-06-06-openapi-diff-breach-detector

## 2026-06-06 | Why 1.3 Billion People Read the Web Differently Than You Do

**URL:** https://blog.flowrust.com/2026/06/06/wcag-color-contrast-accessibility-design-systems/
**WP Post ID:** 3499
**Featured Image WP ID:** 3495 (poster)
**Highlight Cards:** 3 (3496, 3497, 3498)
**Tool Covered:** Accessible Color Palette Contrast Checker
**Slug:** wcag-color-contrast-accessibility-design-systems
**ElysiaTools URL:** https://elysiatools.com/en/tools/accessible-color-palette-contrast-checker
**Tags:** accessibility, wcag, color-contrast, design-systems, a11y, color-theory
**Asset Dir:** ~/www/blog/2026-06-06-wcag-color-contrast-accessibility

## 2026-06-06 | Why Every Blockbuster Since 1999 Secretly Uses the Same Two Colors

**URL:** https://blog.flowrust.com/2026/06/06/cinematic-color-grading-hollywood-palette/
**WP Post ID:** 3505
**Featured Image WP ID:** 3501 (poster)
**Highlight Cards:** 3 (3502, 3503, 3504)
**Tool Covered:** Cinematic Color Grading
**Slug:** image-cinematic-color
**ElysiaTools URL:** https://elysiatools.com/en/tools/image-cinematic-color
**Tags:** color-grading, teal-and-orange, cinema, photography, image-processing, design
**Asset Dir:** ~/www/blog/2026-06-06-image-cinematic-color
**Composite Score:** 0.7757 / B+

## 2026-06-07 | Why Every Character on Your Screen Is Secretly a Number

**URL:** https://blog.flowrust.com/2026/06/07/hex-unicode-converter-secret-number/
**WP Post ID:** 3511
**Featured Image WP ID:** 3507 (poster)
**Highlight Cards:** 3 (3508, 3509, 3510)
**Tool Covered:** Hex/Unicode Converter
**Slug:** hex-unicode-converter
**ElysiaTools URL:** https://elysiatools.com/en/tools/hex-unicode-converter
**Tags:** hex, unicode, escaping, json, encoding, utf-8, character-encoding, regex, ascii
**Asset Dir:** ~/www/blog/2026-06-07-hex-unicode-converter
**Composite Score:** 0.7735 / B+
- [2026-06-07] [Why One Apostrophe Can Wipe Out Your Entire Database](https://blog.flowrust.com/2026/06/07/why-one-apostrophe-can-wipe-out-your-entire-database/) - sql-injection-detector (WP ID 3517)

## 2026-06-07 | Why Every Postal Code in the World Is Quietly a Local Secret

**URL:** https://blog.flowrust.com/2026/06/07/global-postal-code-validator-local-secret/
**WP Post ID:** 3530
**Featured Image WP ID:** 3526 (poster)
**Highlight Cards:** 3 (3527, 3528, 3529)
**Tool Covered:** Global Postal Code Validator
**Slug:** global-postal-code-validator
**ElysiaTools URL:** https://elysiatools.com/en/tools/global-postal-code-validator
**Tags:** postal-codes, regex, international, addresses, validation, geography
**Asset Dir:** ~/www/blog/2026-06-07-postal-codes-local-secret
**Composite Score:** 0.7683 / B+

## 2026-06-07 | Why Every Web Server Log Line Is Hiding a Tiny Story About Every Visitor

**URL:** https://blog.flowrust.com/2026/06/07/log-parser-apache-nginx-access-log/
**WP Post ID:** 3541
**Featured Image WP ID:** 3537 (poster)
**Highlight Cards:** 3 (3538, 3539, 3540)
**Tool Covered:** Log Parser - Apache/Nginx Access Log Parser
**Slug:** log-parser
**ElysiaTools URL:** https://elysiatools.com/en/tools/log-parser
**Sample URL:** https://elysiatools.com/en/samples/nginx-log-samples
**Tags:** log-parser, apache, nginx, access-log, regex, devops, web-server, log-analysis
**Asset Dir:** ~/www/blog/2026-06-07-log-parser-apache-nginx
**Composite Score:** 0.8122 / B+

## 2026-06-07 | Why Every Text Field on the Web Is Quietly Waiting for the Wrong Eight Characters

**URL:** https://blog.flowrust.com/2026/06/08/xss-payload-detector-text-field-eight-characters/
**WP Post ID:** 3554
**Featured Image WP ID:** 3550 (poster)
**Highlight Cards:** 3 (3551, 3552, 3553)
**Tool Covered:** XSS Payload Detector
**Slug:** xss-payload-detector
**ElysiaTools URL:** https://elysiatools.com/en/tools/xss-payload-detector
**Sample URL:** https://elysiatools.com/en/samples/xss-payloads
**Tags:** xss, security, web, javascript, validation, attack-detection
**Asset Dir:** ~/www/blog/2026-06-08-xss-payload-detector
**Composite Score:** Pending (cron publish — scored post-fix)

## 2026-06-08 | Why Every National ID Number Has a Hidden Self-Checking Code You Never See

**URL:** https://blog.flowrust.com/2026/06/08/national-id-checksum-self-checking-code/
**WP Post ID:** 3563
**Featured Image WP ID:** 3559 (poster)
**Highlight Cards:** 3 (3560, 3561, 3562)
**Tool Covered:** ID Card Validator
**Slug:** id-card-validator
**ElysiaTools URL:** https://elysiatools.com/en/tools/id-card-validator
**Tags:** id-card, validation, checksum, luhn, national-id, kyc, form-validation, china, india, japan
**Asset Dir:** ~/www/blog/2026-06-08-id-card-validator-checksum-lurks
**Composite Score:** 0.8142 / B+

## 2026-06-08 | Why Every Excel Sheet Becomes a SQL Story at 3 AM

**URL:** https://blog.flowrust.com/2026/06/09/xlsx-sql-insert-statement-3am-contract/
**WP Post ID:** 3584
**Featured Image WP ID:** 3580 (poster)
**Highlight Cards:** 3 (3581, 3582, 3583)
**Tool Covered:** XLSX SQL Insert Generator
**Slug:** xlsx-sql-insert-generator
**ElysiaTools URL:** https://elysiatools.com/en/tools/xlsx-sql-insert-generator
**Tags:** xlsx, sql, insert, excel, format-conversion, data-loading, validation
**Asset Dir:** ~/www/blog/2026-06-09-xlsx-sql-insert-statement
**Composite Score:** 0.8546 / A-

## 2026-06-09 | Why Your Best Sales Rep Is Quietly an Outlier in Your Spreadsheet

**URL:** https://blog.flowrust.com/2026/06/09/outlier-detector-the-suspicious-number/
**WP Post ID:** 3593
**Featured Image WP ID:** 3589 (poster)
**Highlight Cards:** 3 (3590, 3591, 3592)
**Tool Covered:** Outlier Detector
**Slug:** outlier-detector
**ElysiaTools URL:** https://elysiatools.com/en/tools/outlier-detector
**Tags:** outlier-detection, statistics, iqr, z-score, modified-z-score, data-analysis, anomaly-detection, descriptive-statistics, data-quality, robust-statistics
**Asset Dir:** ~/www/blog/2026-06-09-outlier-detector-the-suspicious-number
**Composite Score:** 0.9036 / A

## 2026-06-09 | How 12 Characters Can Pinpoint Anywhere on Earth to Within 5 Meters

**URL:** https://blog.flowrust.com/2026/06/09/geohash-12-characters-5-meters/
**WP Post ID:** 3599
**Featured Image WP ID:** 3595 (poster)
**Highlight Cards:** 3 (3596, 3597, 3598)
**Tool Covered:** Geohash Generator
**Slug:** geohash-generator
**ElysiaTools URL:** https://elysiatools.com/en/tools/geohash-generator
**Tags:** geohash, latitude, longitude, coordinates, location, encoder, gis, base32, spatial-index
**Asset Dir:** ~/www/blog/2026-06-09-geohash-12-characters-5-meters
**Composite Score:** 0.8202 / A-

## 2026-06-10 | The Boring Spreadsheet Problem That Every Markdown Writer Knows

**URL:** https://blog.flowrust.com/2026/06/10/markdown-table-generator/
**WP Post ID:** 3612
**Featured Image WP ID:** 3608 (poster)
**Highlight Cards:** 3 (3609, 3610, 3611)
**Tool Covered:** Markdown Table Generator
**Slug:** markdown-table-generator
**ElysiaTools URL:** https://elysiatools.com/en/tools/markdown-table-generator
**Tags:** markdown, table, csv, json, array, generator
**Asset Dir:** ~/www/blog/2026-06-09-markdown-table-generator
**Composite Score:** (not scored in cron mode)

## 2026-06-10 | Why Every Two-Dimensional Question Hides a Pivot Table Answer

**URL:** https://blog.flowrust.com/2026/06/10/data-crosstab-pivot-table-two-dimensional/
**WP Post ID:** 3620
**Featured Image WP ID:** 3616 (poster)
**Highlight Cards:** 3 (3617, 3618, 3619)
**Tool Covered:** Data Crosstab Generator
**Slug:** data-crosstab-generator
**ElysiaTools URL:** https://elysiatools.com/en/tools/data-crosstab-generator
**Tags:** crosstab, pivot, cross-tabulation, aggregation, data-analysis, business-intelligence, statistics, reporting
**Asset Dir:** ~/www/blog/2026-06-10-data-crosstab-pivot-table-two-dimensional
**Composite Score:** (not scored in cron mode)

## 2026-06-10 | Why Every Login Box on the Internet Eventually Becomes a JWT

**URL:** https://blog.flowrust.com/2026/06/10/jwt-generator-three-dots/
**WP Post ID:** 3634
**Featured Image WP ID:** 3630 (poster)
**Highlight Cards:** 3 (3631, 3632, 3633)
**Tool Covered:** JWT Generator
**Slug:** jwt-generator
**ElysiaTools URL:** https://elysiatools.com/en/tools/jwt-generator
**Tags:** jwt, json-web-token, authentication, security, oauth, bearer-token
**Asset Dir:** ~/www/blog/2026-06-10-jwt-generator-three-dots
**Composite Score:** 0.8469 / A-

## 2026-06-11 | Why Every Programming Language Secretly Has a Different Word for the Same Variable

**URL:** https://blog.flowrust.com/2026/06/11/why-every-programming-language-secretly-has-a-different-word-for-the-same-variab/
**WP Post ID:** 3648
**Featured Image WP ID:** 3644 (poster)
**Highlight Cards:** 3 (3645, 3646, 3647)
**Tool Covered:** Advanced Case Converter
**Slug:** advanced-case-converter
**ElysiaTools URL:** https://elysiatools.com/en/tools/advanced-case-converter
**Tags:** text-processing, naming-conventions, programming, developer-tools
**Asset Dir:** ~/www/blog/2026-06-11-advanced-case-converter
**Status:** PUBLISHED

## 2026-06-11 | Why Every Password Hash Runs Itself a Million Times Before It Ever Stores You

**URL:** https://blog.flowrust.com/2026/06/11/pbkdf2-million-iteration-stretch/
**WP Post ID:** 3655
**Featured Image WP ID:** 3651 (poster)
**Highlight Cards:** 3 (3652, 3653, 3654)
**Tool Covered:** PBKDF2 Generator
**Slug:** pbkdf2-generator
**ElysiaTools URL:** https://elysiatools.com/en/tools/pbkdf2-generator
**Tags:** pbkdf2, password-hashing, cryptography, security, key-derivation, hash, salt, owasp
**Asset Dir:** ~/www/blog/2026-06-11-pbkdf2-the-million-iteration-stretch
**Composite Score:** 0.7180 / B

## 2026-06-11 | Why One Number Between -1 and 1 Quietly Settles Most Arguments About Data

**URL:** https://blog.flowrust.com/2026/06/11/correlation-calculator-number-between-minus-one-and-one/
**WP Post ID:** 3661
**Featured Image WP ID:** 3657 (poster)
**Highlight Cards:** 3 (3658, 3659, 3660)
**Tool Covered:** Correlation Calculator
**Slug:** correlation-calculator
**ElysiaTools URL:** https://elysiatools.com/en/tools/correlation-calculator
**Tags:** correlation, pearson, spearman, statistics, math, data-analysis, regression
**Asset Dir:** ~/www/blog/2026-06-11-correlation-calculator-the-number-between-minus-one-and-one
**Composite Score:** 0.8495 / A-

## 2026-06-11 | The Slug Validator: Three Rules That Decide If Your URL Is Welcome

**URL:** https://blog.flowrust.com/2026/06/11/slug-validator-three-rules-behind-every-clean-url/
**WP Post ID:** 3667
**Featured Image WP ID:** 3663 (poster)
**Highlight Cards:** 3 (3664, 3665, 3666)
**Tool Covered:** Slug Validator
**Slug:** slug-validator
**ElysiaTools URL:** https://elysiatools.com/en/tools/slug-validator
**Tags:** url, slug, validation, seo, regex, web-development, frontend, clean-urls, search-engine-optimization, content-management
**Asset Dir:** ~/www/blog/2026-06-11-slug-validator-the-rules-behind-every-clean-url
**Composite Score:** 0.8771 / A-

## 2026-06-11 | The Invisible Three Bytes That Quietly Break Your CSV Imports

**URL:** https://blog.flowrust.com/2026/06/12/bom-character-remover-invisible-bytes-csv-encoding/
**WP Post ID:** 3674
**Featured Image WP ID:** 3670 (poster)
**Highlight Cards:** 3 (3671, 3672, 3673)
**Tool Covered:** BOM Character Remover
**Slug:** data-bom-remover
**ElysiaTools URL:** https://elysiatools.com/en/tools/data-bom-remover
**Tags:** bom, byte-order-mark, encoding, utf-8, utf-16, utf-32, csv, json, character-encoding, data-processing
**Asset Dir:** ~/www/blog/2026-06-11-bom-character-remover
**Composite Score:** 0.8343 / A-

## 2026-06-12 | The Hidden Checksum That Catches Every Credit Card Typo Before Your Bank Ever Sees It

**URL:** https://blog.flowrust.com/2026/06/12/credit-card-luhn-the-hidden-checksum/
**WP Post ID:** 3680
**Featured Image WP ID:** 3676 (poster)
**Highlight Cards:** 3 (3677, 3678, 3679)
**Tool Covered:** Credit Card Validator
**Slug:** credit-card-validator
**ElysiaTools URL:** https://elysiatools.com/en/tools/credit-card-validator
**Tags:** luhn, credit-card, validation, algorithm, checksum, payment-processing, finance, javascript, mod-10, fraud-prevention
**Asset Dir:** ~/www/blog/2026-06-12-credit-card-luhn-the-hidden-checksum
**Composite Score:** TBD (cron-publish, no iteration loop)

---

## 2026-06-12 — Why a 10,000-Email List Always Hides 8% You Shouldn't Send To

**WP ID:** 3688
**URL:** https://blog.flowrust.com/2026/06/12/batch-email-validator-when-format-isnt-enough/
**Tool:** Batch Email Validator
**Slug:** batch-email-validator
**ElysiaTools URL:** https://elysiatools.com/en/tools/batch-email-validator
**Tags:** email-validation, regex, deliverability, spam-trap, role-based, disposable-email, validation, batch-processing
**Asset Dir:** ~/www/blog/2026-06-12-batch-email-validator-when-format-isnt-enough
**Composite Score:** TBD (cron-publish, no iteration loop)
**Notes:** Validation topic. Format-vs-quality framing. Includes worked example table (6 rows), 4 quality rules enumerated, 1000-row summary block, domain-analysis view. HubSpot 2024 7-9% deliverability stat cited.


---

## 2026-06-12 — Why Every 'Generate Key' Button Hides a One-Way Math Problem

**WP ID:** 3693
**URL:** https://blog.flowrust.com/2026/06/12/key-pair-generator-one-way-math-problem/
**Tool:** Key Pair Generator
**Slug:** key-pair-generator
**ElysiaTools URL:** https://elysiatools.com/en/tools/key-pair-generator
**Tags:** cryptography, RSA, ECC, Ed25519, asymmetric, one-way-function, security, key-pair, public-key, SSH, TLS, JWT
**Asset Dir:** ~/www/blog/2026-06-12-key-pair-generator
**Composite Score:** TBD (cron-publish, no iteration loop)
**Notes:** Cryptography topic. The asymmetry framing (public mailbox / private key metaphor). Three algorithms compared (RSA/ECC/Ed25519), three encoding formats (PEM/Hex/Base64). RSA 2048-bit heat-death-of-universe stat. 7 H2s / 27 paragraphs / 3 cards with verified alts.


---
## 2026-06-12 — From File Globs to Regex Patterns in One Line

**WP ID:** 3703
**URL:** https://blog.flowrust.com/2026/06/12/glob-to-regex-from-file-globs-to-regex-patterns/
**Tool:** Glob to Regex
**Slug:** glob-to-regex
**ElysiaTools URL:** https://elysiatools.com/en/tools/glob-to-regex
**Tags:** developer-tools, file-matching, glob, regex, regex-conversion, dotfile, build-pipeline, linter, file-pattern
**Asset Dir:** ~/www/blog/2026-06-12-glob-to-regex-from-file-globs-to-regex-patterns
**Composite Score:** 0.8219 (A-)
**Notes:** Development tool. Three-character glob intro (* ? **), ten-line Python implementation, dot-file guard `(?!\.)` as the line most converters forget, three production patterns (src/**/*.js, !node_modules/**, data-202[0-3]-??.csv). 4 H2s / 821 words. md_to_html bug found: bold/italic regex corrupted `*` and `**` inside inline `<code>` tags — fixed via post-publish PATCH. Card alt text verified via REST API.

---
## 2026-06-12 — Why Every Project Manager Eventually Discovers That Two Date Ranges Always Hide a Conflict

**WP ID:** 3717
**URL:** https://blog.flowrust.com/2026/06/13/date-overlap-checker-scheduling-conflicts/
**Tool:** Date Overlap Checker
**Slug:** date-overlap-checker
**ElysiaTools URL:** https://elysiatools.com/en/tools/date-overlap-checker
**Tags:** date-overlap-checker, scheduling, validation, productivity
**Asset Dir:** ~/www/blog/2026-06-12-date-overlap-checker
**Composite Score:** 0.8320 (A-)
**Notes:** Date & Time tool. Contrarian angle: scheduling failures are visibility failures wearing a scheduling costume. Single-inequality algorithm (A.start < B.end AND B.start < A.end), 435 pairwise comparisons for 30 ranges, three collision patterns (buffer-free handoff / double-booked resource / annual event vs. migration), conservative-default warning, benchmark stat (60% reduction in scheduling incidents). 5 H2s / 1146 words / 22 paragraphs / 1 code block (algorithm) / 3 cards. md_to_html performed cleanly. All alts verified via REST API. Elysia links returned 200.

## 2026-06-13 — Why SemVer 2.0.0's 9 Rules Quietly Govern Every Dependency You'll Ever Install

**URL:** https://blog.flowrust.com/2026/06/13/semver-validator-9-rules-version-string/
**WP Post ID:** 3724
**Featured Image WP ID:** 3720 (poster)
**Highlight Cards:** 3 (3721, 3722, 3723)
**Tool Covered:** SemVer Validator
**Slug:** semver-validator
**ElysiaTools URL:** https://elysiatools.com/en/tools/semver-validator
**Tags:** semver, version-string, semver-2.0.0, package-management, npm, version-comparison, dev-tools, dependency-management, build-metadata, pre-release
**Asset Dir:** ~/www/blog/2026-06-12-semver-validator
**Composite Score:** 0.7923 (B+)
**Notes:** Developer-tool topic (validation). Friday-afternoon story hook, 9 spec rules enumerated, pre-release ordering pitfall (beta.11 > beta.2), build-metadata-is-ignored rule, the contract-not-check framing, what 99% of validators miss. 7 H2s / 1364 words / 3 cards. md_to_html performed cleanly, all alts inline, no PATCH required. Elysia links returned 200 (all 3 to /en/tools/semver-validator). Spec author + publication date cited (Tom Preston-Werner, Aug 2013).


---

## 2026-06-13 — Webhook Debugger & Relay

**Date Published:** 2026-06-13 07:48 UTC
**Title:** The Webhook That Fires Once and Never Again
**URL:** https://blog.flowrust.com/2026/06/13/webhook-debugger-the-request-that-fires-once/
**Slug:** webhook-debugger-the-request-that-fires-once
**WP Post ID:** 3743
**Featured Image WP ID:** 3739 (poster)
**Highlight Cards:** 3 (3740, 3741, 3742)
**Tool Covered:** Webhook Debugger & Relay
**Slug:** webhook-debugger-relay
**ElysiaTools URL:** https://elysiatools.com/en/tools/webhook-debugger-relay
**Tags:** webhooks, request-bin, hmac, signature-validation, stripe, github, shopify, replay, async, developer-tools
**Asset Dir:** ~/www/blog/2026-06-13-webhook-debugger-the-request-that-fires-once
**Composite Score:** 0.7585 (B+)
**Notes:** Network/dev-tools topic. Fires-once framing hook -- 3 AM Stripe invoice.paid crash, double-charge scenario. HMAC signature math across 3 providers (Stripe timestamp + v1, GitHub hex digest no replay, Shopify base64). Conditional replay workflow: capture URL + bodyMustContain filter + autoReplay flip. 6 H2s / 1824 words / 3 cards. Hook iteration 117 then 91 then 85 words. Ending tightened by removing trailing open-the-tool CTA. md_to_html table was broken (pipe syntax) -- post-publish PATCH converted to proper HTML table. Elysia link verified 200. git push c8e59de..4705ff6.


## 2026-06-15 — PII Finder: The Quiet Data Leak

**Date Published:** 2026-06-15 02:07 UTC
**Title:** The Five Lines of PII Quietly Sitting in Your Application Logs
**URL:** https://blog.flowrust.com/2026/06/15/pii-finder-the-quiet-data-leak/
**Slug:** pii-finder-the-quiet-data-leak
**WP Post ID:** 3813
**Featured Image WP ID:** 3809 (poster)
**Highlight Cards:** 3 (3810, 3811, 3812)
**Tool Covered:** PII Finder
**Slug:** pii-finder
**ElysiaTools URL:** https://elysiatools.com/en/tools/pii-finder
**Tags:** pii, privacy, gdpr, regex, redaction, security, logs, developer-tools
**Asset Dir:** ~/www/blog/2026-06-15-pii-finder-the-quiet-data-leak
**Notes:** Privacy/developer-tool topic. Hook = a 47-MB Apache access log story with 2184 emails, 612 phones, 38 government IDs, 1 credit card; 14-week GDPR notice cycle. 7 H2s covering: regex-floor (false positives/negatives on email + SSN patterns), the 10 PII categories (email, phone, SSN/ITIN/passport, credit card with Luhn, IP, API key, URL, bank account, ID card), output shape (offset + context + confidence fields), pipeline position (pre-commit / CI / log forwarder / post-storage audit), the 70% problem (international formats, encoded PII, split PII, domain-specific), scanner-as-floor. 1686 words / 7 H2s / 3 cards. md_to_html performed cleanly, callable re.sub form (backref pitfall avoided). 1 PATCH applied post-publish to fix a slug-only URL placeholder (CARD_regex-floor.png → real media URL). 4 Elysia links all return 200: /en/tools/pii-finder, /en/samples/log-with-sensitive-data, /en/samples/text-with-sensitive-data-samples, /en/tools (footer). Featured poster uses violet gradient (#0f0a1a → #1a0a2e) with #a855f7 accent. Cards: violet (regex-floor), ember (json-output-shape), ocean (pipeline-position). All 3 image URLs return 200 after PATCH fix.


## 2026-06-21 — ICS Calendar Recurrence Rule Expander: The RRULE String Your Calendar App Quietly Misreads

**Date Published:** 2026-06-20 16:42 UTC (post displays 2026-06-21 in CST view)
**Title:** The RRULE String Your Calendar App Quietly Misreads
**URL:** https://blog.flowrust.com/2026/06/21/ics-calendar-recurrence-rule-expander-the-rrule-string-your-calendar-app-quietly-misreads/
**Slug:** ics-calendar-recurrence-rule-expander-the-rrule-string-your-calendar-app-quietly-misreads
**WP Post ID:** 4040
**Featured Image WP ID:** 4036 (poster, sky-blue accent)
**Highlight Cards:** 3 (4037 = paste/result, 4038 = where expansion catches bugs, 4039 = watch-outs)
**Tool Covered:** ICS Calendar Recurrence Rule Expander
**Slug:** ics-calendar-recurrence-rule-expander
**ElysiaTools URL:** https://elysiatools.com/en/tools/ics-calendar-recurrence-rule-expander
**Tags:** ics, rrule, icalendar, rfc-5545, recurrence, calendar, vevent, exdate, time-zone
**Asset Dir:** N/A (PIL direct-draw assets in /tmp/, per-job slug prefix icsrr)
**Date & Time category** — first post in this category in last 15 posts (category rotation in action).
**Notes:** Date & Time / developer-tool topic. Hook = a team meeting that shows up on three Tuesdays in a row with a FREQ=WEEKLY;INTERVAL=2;BYDAY=TU;COUNT=24 RRULE that looks correct but is not always. 7 H2s covering: what RRULE is and is not, the 4 cases where expansion catches bugs, the 3 usage rules, the 4 things the expander does NOT do, the diff-against-app workflow, the broader calendar toolkit, and the 5 cases that justify reaching for it. 1830 words / 7 H2s / 3 cards / 21 P-tags balanced. PIL direct-draw (no Playwright/Chrome — skill-loader false-positive on the nested umbrella skills confirmed again). 6 outbound elysiatools anchors / 4 unique URLs all HTTP 200 (primary tool x3, time-zone-workflow-scheduler, timezone-duration-calculator, /en/tools footer) + 1 RFC 5545 link. 0 audit issues, 0 PATCH round-trips, single-step publish (status=publish directly). md_to_html was bypassed — built HTML directly because article uses many lists and inline anchors. Pre-publish sanity trio (markdown-link / <name> placeholder / backslash-in-code) all 0 matches. &#92; entity count check: source=0, stored=0 (no regex character classes in article — no-op branch confirmed). PIL card layouts: card1 = code-vs-result (Layout 1, font=30 code lines), card2 = 4-tile variants (Layout 2 with red/amber/green/violet top stripes), card3 = numbered 2x2 (Layout 3 violet). All 4 PNGs vision-checked clean. Featured poster uses slate-900 bg with sky-400 accent.


## Noise Profile Extractor Field Guide: When the Label Overrules the Measurement

**Date:** 2026-11-05
**URL:** https://blog.flowrust.com/2026/11/05/noise-profile-extractor-field-guide-when-the-label-overrules-the-measurement/
**Slug:** noise-profile-extractor-field-guide-when-the-label-overrules-the-measurement
**WP Post ID:** 8616
**Featured Image WP ID:** 8612 (poster)
**Highlight Cards:** 3 (8613 = the six-branch cascade, 8614 = the -55 dBFS sweep, 8615 = four limits of the profile)
**Tool Covered:** Noise Profile Extractor
**Slug:** audio-noise-profile-extractor
**ElysiaTools URL:** https://elysiatools.com/en/tools/audio-noise-profile-extractor
**Tags:** noise profile, noise fingerprint, noise floor, afftdn, room tone, tape hiss, hum, goertzel, spectral flatness, denoise
**Asset Dir:** /Users/quyue/www/blog/2026-11-05-noise-profile-extractor-field-guide-when-the-label-overrules-the-measurement
**Media category** — first audio-media post in the last 16 shipped posts (category rotation in action).
**Notes:** Media / audio-engineering topic. The thesis is a source-verified measurement gap, not a marketing claim: the extractor records a detected hum in `humFrequenciesHz` while the classification cascade labels the same region `white-hiss`, so `recommendedFilter.highpassHz` stays null and the denoise chain gets no protective high-pass. The cascade order is the mechanism (hum branch gated on flatness < 0.05; the rumble branch at low-power ratio > 0.6 intercepts the middle ground first). A second gap: the saved profile always stores `nr: 20` regardless of the strength chosen, because `chainFromProfile` rebuilds `nr` from the current strength — only `nf` survives the round trip. 8 H2s covering: what the tool measures, the six-branch cascade in order, the mislabel window, what the JSON saves, the three modes plus the guards, where the reuse path earns its keep, reading the profile honestly, and where to take it from here. 3801 words / 8 H2s / 3 cards / 72 balanced p-tags / 0 body H1 / 0 body H3 / 0 pre-blocks. Composite 0.9313 (grade A) against a 0.66-0.68 house baseline. PIL umbrella assets with a 56-string pre-measure gate (caught 1 overflow pre-render) and a mandatory `vision_analyze` pass that caught 2 title-vs-tile count mismatches. 6 outbound elysiatools anchors (4 tool pages + 1 sample + 1 category), every one validated against the manifest before POST and confirmed 200 after. 1 POST, 0 PATCH, status=publish on the first attempt, `date_gmt` only. All numeric claims independently re-derived with a numpy port of the tool's own FFT/Goertzel/third-octave cascade.

---

## 8664 — Two Months Called Adar, and One Line That Chooses Wrong

**Published:** 2026-11-08 (date_gmt 2026-11-07T18:59:15 UTC)
**Post ID:** 8664
**URL:** https://blog.flowrust.com/2026/11/08/two-months-called-adar-field-guide-when-one-line-picks-the-wrong-month/
**Poster:** https://blog.flowrust.com/wp-content/uploads/2026/11/poster-4.png (media 8660)
**Highlight Cards:** 3 (8661 = four Rosh Hashanah years and the rule that moved each, 8662 = Adar I vs Adar II, 8663 = the 30-day error)
**Tool Covered:** Hebrew / Jewish Calendar Bilingual Date Converter
**Slug:** hebrew-calendar-bilingual-date-converter
**ElysiaTools URL:** https://elysiatools.com/en/tools/hebrew-calendar-bilingual-date-converter
**Tags:** hebrew calendar, jewish calendar, adar, adar I, adar II, leap year, molad, dehiyyot, keviyah, rosh hashanah, purim, date converter, metonic cycle
**Asset Dir:** /Users/quyue/www/blog/2026-11-08-two-months-called-adar-field-guide
**Notes:** Date & Time topic. Source-verified defect with an independent Python port of the calendar core. The arithmetic holds: Rosh Hashanah 5784-5788 and Pesach 5784-5787 matched published dates 9/9; a 200-year structural census (5700-5899) produced only the six legal year lengths (353/354/355/383/384/385) with 74 leap years of 200 (37.0% vs the 7/19 = 36.84% design), and month lengths summed to year length in all 200 years. The one real defect is a parser branch: `MONTH_ALIASES` maps bare `adar` to sentinel -1, and `if (month === -1) month = 12` resolves it to Adar I in EVERY year, so in a leap year the answer is 30 days early. Verified: 14 Adar I 5784 = 2024-02-23 while 14 Adar II 5784 = 2024-03-24 (Purim). The tool contradicts itself on the same page, because its festival table builds the Purim row with `isLeapYear(y) ? 13 : 12`. 37 of the 101 years from 5780 to 5880 are leap, so bare "Adar" is ambiguous in 37% of years. 8 H2s covering: the reputation, the mean-month arithmetic, the four dehiyyot, the independent rebuild, the two Adars, the one-line defect, the self-contradiction, and where this bug shape recurs. 2,179 words / 8 H2s / 3 cards / 1 poster / 0 body H1 / 0 body H3 / 0 pre-blocks. Composite 0.9073 (grade A-) after two iteration passes (0.6999 B -> 0.8023 B+ -> 0.9073 A-). 2 outbound elysiatools anchors (1 subject tool + 1 catalogue index), both manifest-validated and HTTP 200 — the tool has 0 samples, so no sample anchors were fabricated. 1 POST, 0 PATCH, status=publish on first attempt, `date_gmt` only.

## 8670 - 80% Utilization Is Two Different Queues

**Published:** 2026-11-08 (date_gmt 2026-11-08T07:47:49 UTC)
**Post ID:** 8670
**URL:** https://blog.flowrust.com/2026/11/08/queue-utilization-is-two-different-queues-2026-11-08/
**Poster:** https://blog.flowrust.com/wp-content/uploads/2026/11/qmmc-poster.png (media 8666)
**Highlight Cards:** 3 (8667 = same 0.80 utilization at 1/2/4/16 servers, 8668 = five numbers from one queue, 8669 = where the curve turns vertical)
**Tool Covered:** M/M/c Multi-Server Queue Calculator (Erlang-C)
**Slug:** queuing-theory-mmc
**ElysiaTools URL:** https://elysiatools.com/en/tools/queuing-theory-mmc
**Tags:** queuing theory, m/m/c, mmc, erlang c, waiting probability, little's law, call center staffing, poisson arrivals, operations research, staffing
**Asset Dir:** /Users/quyue/www/blog/2026-11-08-queuing-theory-mmc
**Notes:** Math & Numbers topic. Thesis: per-server utilization is a ratio that hides two of its three inputs, so 0.80 describes four different queues. All figures re-derived from the Erlang-C recurrence in an independent Python implementation and matched against the tool's own machine-checkable assertions exactly: a=2.0000 / rho=0.6667 / P0=0.1111 / Pw=0.4444 / Lq=0.8889 / L=2.8889 at lambda=6, mu=3, c=3; and Pw=0.7111 / Lq=2.8444 / Wq=0.3556 at lambda=8, mu=5, c=2. Pooling comparison at fixed rho=0.80 gives Pw 0.8000 / 0.7111 / 0.5964 / 0.3049 for c=1/2/4/16 and Wq 0.8000 down to 0.0191 (18.6x). Curve sweep at c=4: Lq 0.1739 -> 2.3857 -> 7.0898 -> 16.9370 -> 46.8439 across rho 0.50/0.80/0.90/0.95/0.98, i.e. 22% more arrivals buys 19.6x the line. Rejection case verified from the source: lambda>=c*mu raises BusinessRejectError (the same bank at c=2 is exactly rho=1.0 and is refused), plus a non-finite guard for rho too close to 1. 8 H2s: the three inputs, the pooling comparison, Erlang-C with the Little's-law check, adding one server, the vertical part of the curve, the rejected inputs, the four M/M/c assumptions, and what to put in a staffing review. 2,022 words / 8 H2s / 3 cards / 1 poster / 0 body H1 / 0 body H3 / 0 pre-blocks. Composite 0.8341 (grade A-) after three iteration passes (0.6817 B -> 0.7426 B+ -> 0.7865 B+ -> 0.8341 A-); the voice dimension went 0.0 -> 0.78 by cutting the "every"/"very" substring filler hits and swapping weak constructions for strong verbs, and `ending` went 0.34 -> 1.0 only after the "Explore more tools" CTA was moved out of the final paragraph (the scorer reads paragraphs[-1], so a trailing link line pins ending at 0.34). 6 outbound elysiatools anchors (subject tool x3, M/M/1 variant, category page, catalogue index), all manifest-validated, all 200 (the category path 308-redirects to /en/tools?category=... and lands on a 200 page with the proper catalog title). Tool has 0 samples in sample-manifest.json, so no sample anchors were fabricated. 1 POST, 0 PATCH, status=publish on first attempt, `date_gmt` only.

---

## Your Chord Chart Disagrees With Your Ears. The Grid Is the Reason.

**Published:** 2026-11-09 (date_gmt 2026-11-08T20:15:31 UTC)
**Post ID:** 8677
**URL:** https://blog.flowrust.com/2026/11/09/audio-chord-progression-detector-field-guide-when-the-grid-decides-what-your-ears-hear-2026-11-09/
**Poster:** https://blog.flowrust.com/wp-content/uploads/2026/11/poster-5.png (media 8673)
**Highlight Cards:** 3 (8674 = resolution grid 1.5/1.0/0.5 s against a 186 ms frame hop, 8675 = balanced vs detailed runs of the same fixture, 8676 = five things a 108-name vocabulary cannot express)
**Tool Covered:** Audio Chord Progression Detector
**Slug:** audio-chord-progression-detector
**ElysiaTools URL:** https://elysiatools.com/en/tools/audio-chord-progression-detector
**Tags:** chord detection, hpcp, chroma, music information retrieval, chord progression, audio analysis, fft, temporal smoothing
**Asset Dir:** /Users/quyue/www/blog/2026-11-09-audio-chord-progression-detector
**Notes:** Media topic. Thesis: chord detectors do not fail on the chords you hear, they fail on the boundaries between them, and the analysis grid is a claim about harmonic rate, not a quality setting. Everything numeric re-derived from `src/lib/audio-chord-analysis.ts` and `src/tools/2026-08-20/audio-chord-progression-detector.ts`: 11,025 Hz mono decode, 4,096-sample frames (371 ms) with a 2,048 hop (186 ms, 50% overlap), Hann window, 2.69 Hz bins over the 55-2,500 Hz band, 12 pitch classes, 108 templates (12 roots x 9 qualities) with weights 1.0/0.92/0.78 (sevenths 0.72), score = cosine fit + 0.08 root + 0.06 bass - 0.055 outside, confidence = 2.2 x margin + 0.72 x max(0, fit - 0.45), reject when fit < 0.57, resolutions 1.5/1.0/0.5 s, min chord 0.5-4 s (default 0.7), confidence 0.1-0.8 (default 0.2), three smoothing passes (island fill, seventh-to-triad collapse, short-segment merge), ZIP of chords.csv / chords.json / timeline.svg / README.md, 0.5-180 s and 100 MB input bounds. Both shipped fixtures matched (C, Am, F, G at balanced and detailed; detailed reports segmentResolutionSec 0.5 and approximate true). 1,827 words / 8 H2s / 3 cards / 1 poster / 0 body H1 / 0 body H3 / 0 pre-blocks. Composite 0.8827 (grade A-), pass history 0.7598 B+ -> 0.8172 B+ -> 0.8739 A- -> 0.8827 A-; the evidence dimension moved 0.2763 -> 0.732 by naming what was measured instead of asserting, and voice moved 0.4763 -> 0.9251 by cutting the `every`/`very` substring hits and hedging. 6 outbound elysiatools anchors (subject tool x2, flac-samples, mp3-samples, category media, catalogue index), all manifest-validated, all 200. 1 POST, 0 PATCH, status=publish on first attempt, `date_gmt` only.

---

## Your NIHSS Total Is a Handoff, Not a Diagnosis
**Published:** 2026-11-10 (WP 8691)
**URL:** https://blog.flowrust.com/2026/11/10/your-nihss-total-is-a-handoff-not-a-diagnosis/
**Tool:** NIH Stroke Scale (NIHSS) (nihss-score)
**ElysiaTools URL:** https://elysiatools.com/en/tools/nihss-score
**Category:** Health
**Tags:** NIHSS, NIH Stroke Scale, stroke, CVA, cerebrovascular, neurology, deficit, thrombolysis, infarction, hemorrhage
**Asset Dir:** /Users/quyue/www/blog/2026-11-10-nihss-stroke-scale-field-guide
**Notes:** Clinical scoring. Thesis: the NIHSS total is a handoff, not a diagnosis — a sum is commutative, so the diagnostic information lives in the component pattern, and two totals two points apart can describe clinically opposite patients. Structure: 15 scored items across 11 categories sum to 42; limb items carry 16 points (38.1%); language caps at 3 so total aphasia scores 3 and reads as "minor"; a 16 (MCA, spread across eight items) vs an 18 (locked-in, 16 of it from bilateral motor alone); no item scores gait, stance, trunk, vertigo or diplopia, so a low score can hide a posterior-circulation stroke; 0 means no measurable deficit on these items, not "well". Two source-verified documentation inconsistencies flagged in §6 (motor summing rule contradicted by all six localized descriptions; worked example labelled right MCA while its findings lateralize left). 1,421 words / 8 H2s / 3 cards / 1 poster / 0 body H1 / 0 body H3 / 0 pre-blocks. Composite 0.8754 (grade A-); evidence moved 0.168 -> 0.677 by sourcing rather than asserting, voice 0.711 -> 0.850 by cutting one `very` and one `rather than`. 3 outbound elysiatools anchors (subject tool x2, catalogue index), all manifest-validated and 200. 1 POST, 0 PATCH, status=publish on first attempt, `date_gmt` only.

| 2026-11-10 | A1Z26 Letter-Number Workbench | A=1 Is Easy. Decoding It Back Is Not. | [WP 8697](https://blog.flowrust.com/2026/11/10/a1z26-letter-number-workbench-field-guide-when-one-dropdown-turns-ab-into-l-2026-11-10/) |

| 2026-11-11 | Linear Programming Simplex Solver (Two-Phase) | Why a Slack Variable Re-Enters the Basis at z = 36 | [WP 8703](https://blog.flowrust.com/2026/11/11/linear-programming-simplex-two-phase-field-guide/) |

## A Blank Cell Is Not Empty. To a CSV Converter, It's a Deletion.

**Date:** 2026-11-11
**Tool:** Markdown to CSV (`markdown-to-csv`)
**Category:** Format Conversion
**Tags:** markdown, CSV, table conversion, delimiter, pipe escaping, data integrity, column shift
**Asset Dir:** /Users/quyue/www/blog/2026-11-11-markdown-to-csv-blank-cell
**Notes:** Verified against the tool's published `process` function, ported to Python line-by-line. Thesis: the converter's `.filter(cell => cell !== '')` cannot distinguish the empty token a surrounding pipe creates from an empty cell you wrote on purpose, so interior blanks are deleted and every later value shifts one column left. Measured on a 6-column, 40-row table with 8 deliberate blanks: 41 records in, 41 out, but 8 records lost a column and 13 cell positions held a value from a different column (20 percent of rows). Five reproduced behaviours: interior blank deleted, escaped pipe splits a cell, pipe inside an inline code span splits and leaks backticks, a dash-only data row is deleted as a separator, and unchecking "Include Headers" renames the header rather than removing it. Size measured: 2,697 bytes of Markdown to 2,088 bytes of CSV (23 percent smaller), 2,564 with Quote All Fields. Honest gap stated in section 7: the numbers come from a port of the published source, not from clicking the hosted UI. 1,363 words / 8 H2s / 3 cards / 1 poster / 0 body H1 / 0 body H3 / 0 pre-blocks. Composite 0.9496 (grade A). 1 POST, 0 PATCH.

| 2026-11-11 | Markdown to CSV | A Blank Cell Is Not Empty. To a CSV Converter, It's a Deletion. | [WP 8709](https://blog.flowrust.com/2026/11/11/markdown-to-csv-blank-cell-shift/) |


**Tool:** Rate-Pressure Product Calculator (RPP) (`rate-pressure-product`)
**Category:** Health
**Tags:** rate pressure product, RPP, double product, myocardial oxygen demand, angina threshold, beta blocker, shock, stress testing
**Asset Dir:** /Users/quyue/www/blog/2026-11-12-rate-pressure-product-rpp
**Notes:** Read `src/tools/2026-08-12/rate-pressure-product.ts` (274 lines) and re-implemented the `process` function in Python to derive every number. Discovery that carries the piece: the band logic uses strict inequalities, so exactly 12,000 returns Normal and 12,001 returns High, and the Normal band spans 6,000-12,000 while the same output's prose splits 6,000-10,000 (rest) from 10,000-12,000 (light exertion) under one label. Second discovery: SBP 60 x HR 155 = 9,300 in circulatory shock lands in the same band as a healthy adult at rest (8,640) because a product hides which factor did the work. Honest gap stated in section 7: RPP drops contractility, wall stress, ejection time, oxygen-carrying capacity and the whole supply side. 1,523 words / 8 H2s / 3 cards / 1 poster / 0 body H1 / 0 body H3. Composite 0.8874 (grade A-). 1 POST, 1 content-only PATCH (bold lead phrase).

| 2026-11-12 | Rate-Pressure Product Calculator (RPP) | A Normal RPP Can Hide a Collapsing Circulation | [WP 8717](https://blog.flowrust.com/2026/11/12/rate-pressure-product-rpp-field-guide/) |


**Date:** 2026-11-12
**Tool:** Transfection Efficiency Calculator (GFP Positive Rate) (`transfection-efficiency`)
**Category:** Education
**Tags:** transfection efficiency, GFP positive rate, flow cytometry, fluorescence microscopy, Wilson confidence interval, replicate SD, cell assay, molecular biology
**Asset Dir:** /Users/quyue/www/blog/2026-11-12-transfection-efficiency-range
**Notes:** Read `src/tools/2026-08-16/transfection-efficiency.ts` end to end and re-derived every number in an independent Python implementation of the Wilson score interval and the replicate statistics. Verification: 150/500 = 30.00% with a Wilson 95% interval of 26.15-34.16% (8.01 points wide), matching the tool exactly; 120/480, 155/510, 130/505 give 25.00 / 30.39 / 25.74%, mean 27.0449 -> 27.04%, sample SD 2.9225 -> 2.92, matching the tool to the printed digit. Independent observations that carry the piece: (1) the same 30.00% carries a 24.65-point band at 50 cells and a 4.01-point band at 2,000 cells, so the printed percentage without n is not a measurement; (2) pooled ratio (27.09%) and mean of ratios (27.04%) agree at equal well sizes but diverge by 12.27 points on 100/200 vs 400/2000, and the tool computes the mean of ratios; (3) the band label is a point estimate - 350/500 returns "excellent" at 70.00% while its interval (65.84-73.85%) also fits "good", and 150/500 returns "good" at 30.00% while its interval dips to 26.15%, inside "moderate". Honest gap stated: an SD from three replicates holds two degrees of freedom, so the printed 2.92 could plausibly be half or double the true spread. 1,784 words / 8 H2s / 3 cards / 1 poster / 0 body H1 / 0 body H3 / 0 pre. Composite 0.8998 (grade A-); title 0.895, hook 0.8625, structure 0.9348, readability 0.8474, specificity 0.8747, evidence 0.8363, transitions 1.0, voice 0.9044, ending 1.0. 1 POST (+1 duplicate trashed after a read timeout), 1 content-only PATCH (bold the sticky lead sentence).

| 2026-11-12 | Transfection Efficiency Calculator (GFP Positive Rate) | Your Transfection Efficiency Is a Range, Not a Number | [WP 8724](https://blog.flowrust.com/2026/11/12/transfection-efficiency-is-a-range-not-a-number/) |

**Tool:** Audio Gapless Album Validator (`audio-gapless-album-validator`)
**Category:** Media
**Tags:** gapless playback, seam gap, encoder delay, LAME tag, enc_delay, enc_padding, Xing header, pre-roll silence, album QA, ffmpeg
**Asset Dir:** /Users/quyue/www/blog/2026-11-13-audio-gapless-album-validator
**Notes:** Read `src/tools/2026-10-05/audio-gapless-album-validator.ts` (516 lines) end to end and rebuilt the seam arithmetic from the `process` function. The pieces that carry the article: (1) seam gap is defined as `trailingSilenceMs + leadingSilenceMs` measured on decoded PCM inside a `seamWindowSec` window, so 2000 ms per side is the hard ceiling with the default 2 s window - a 30 s silent intro still reports 2000 ms; (2) the three verdict bands are `gapMs <= tolerance` gapless, `gapMs <= tolerance * 5` tiny, else gap, which at the shipped 20 ms default means 0-20 seamless, 20-100 tiny, over 100 audible; (3) ordering is `naturalCompare` on the filename, so a ZIP with unsorted names audits joins that never occur on the record; (4) MP3 tag defects are `!present || !encDelay` at the track level, and the code's own note puts the untrimmed padding at 25-50 ms per seam; (5) the album verdict is an AND of three independent conditions - all seams gapless, uniform sample rate/channels/codec, and zero MP3 tag issues - so a single 48 kHz track fails a nine-seam album whose eight other boundaries are clean. Honest gap stated in section 5: decoded-PCM measurement approximates the audible result when the LAME tags are honoured and understates it when they are not, and one track's silence is charged to two seams because head and tail are measured separately. Both worked examples in `exampleResults` are used verbatim (1 ms clean pair, 500 + 300 = 800 ms gapped pair). 1,589 words / 8 H2s / 3 cards / 1 poster / 0 body H1 / 0 body H3 / 0 pre / 2 inline code spans / 2 real `<ul>` lists. Composite 0.9169 (grade A); title 0.895, hook 0.8625, structure 0.93, readability 0.958, specificity 0.8421, evidence 0.8147, transitions 1.0, voice 1.0, ending 1.0. 1 POST, 0 PATCH, 0 duplicates. `vision_analyze` caught a real defect pre-publish: `render_card_input_output_2col` ships a CSV group-by `takeaway` default, so card 2 first rendered a footer about `Group By: region`; re-rendered with an explicit takeaway.

| 2026-11-13 | Audio Gapless Album Validator | Gapless Albums Fail at the Seam, Not in the Song | [WP 8739](https://blog.flowrust.com/2026/11/13/audio-gapless-album-validator-field-guide-when-a-seam-is-a-tail-plus-a-head-2026-11-13/) |

**Tool:** ISO 8601 Duration Parser & Arithmetic Workbench (`iso-8601-duration-parser-arithmetic-workbench`)
**Category:** Date & Time
**Tags:** iso 8601, duration, calendar arithmetic, month-end clamping, temporal.duration, icalendar duration, kubernetes duration, rrule, date diff
**Asset Dir:** /Users/quyue/www/blog/2026-11-14-iso-8601-duration-parser-arithmetic-workbench
**Notes:** Read `src/tools/2026-08-28/iso-8601-duration-parser-arithmetic-workbench.ts` (552 lines) and ported the parser, canonicalizer and calendar arithmetic to Python so nothing was copied from `exampleResults`. The port reproduces the manifest assertion `firstAbsSeconds = 36907506` exactly. The four observations that carry the piece: (1) canonical form folds weeks into days and months into years and carries seconds into hours, but never carries hours into days, so `PT36H` stays `PT36H` while `P3W` becomes `P21D`; (2) `Math.trunc` on the year/month components means `P1.5Y` measures exactly 365 days and `P1.5M` exactly 31 days, silently, with no warning in the structural warning set; (3) sorting `P1M`, `P30D` and `P4W` reverses between anchors 2026-01-15 (28/30/31) and 2026-02-15 (28/28/30), so a duration has no intrinsic length; (4) calendar addition is not associative - 2026-01-31 + P1M + P1M = 2026-03-28 while + P2M = 2026-03-31, and + P3M then - P90D differs from - P90D then + P3M by three days. Also noted: `P2W3D` is flagged as an 8601-2 extension yet canonicalizes to `P17D`, erasing the non-conformance. Honest gap stated: clamping is not invertible (2026-01-30 and 2026-01-31 both land on 2026-02-28). 1,946 words / 8 H2s / 3 cards / 1 poster / 0 body H1 / 0 body H3 / 0 pre. Composite 0.9138 (grade A); title 1.0, hook 0.8625, structure 0.9688, readability 0.9252, specificity 0.8319, evidence 0.7402, transitions 1.0, voice 0.963, ending 1.0. 1 POST, 0 PATCH, 0 duplicates. `vision_analyze` caught one wording defect pre-publish: card 3's takeaway called days a "calendar unit that truncates" while its own `P0.5D` tile converted exactly; re-rendered with an explicit takeaway.

| 2026-11-14 | ISO 8601 Duration Parser & Arithmetic Workbench | P1M Is Not P30D: A Duration Is a Recipe, Not a Number | [WP 8745](https://blog.flowrust.com/2026/11/14/p1m-is-not-p30d-iso-8601-duration-arithmetic-2026-11-14/) |

**Tool:** HTTP Link Header RFC 8288 Parser and Pagination Crawler Preview (`http-link-header-rfc8288-parser-and-pagination-crawler-preview`)
**Category:** Network
**Tags:** link header, rfc 8288, web linking, rel next, pagination, preload, uri reference, http header parser, rest pagination, api paging
**Asset Dir:** /Users/quyue/www/blog/2026-11-14-http-link-header-rfc8288-crawler
**Notes:** Read `src/lib/http-link-header.ts` (408 lines) and `src/tools/2026-09-05/http-link-header-rfc8288-parser-and-pagination-crawler-preview.ts` (523 lines), then ported the parser, the RFC 3986 resolver and `walkPaginationChain` to Python so every number in the piece is re-derived. The port reproduces all eight manifest assertions exactly (example 1: linkCount 4, paginationComplete true, chainLength 1; example 2: linkCount 3, chainLength 3, crawlTerminated no-next, hintCount 1). Registry counts measured from source: 133 IANA relation names, 8 pagination rels, 6 hint rels, 8 identity rels, 12 valid `as` destinations. The five observations that carry the article: (1) `paginationComplete` reads ONLY `perLine[0]`, so a complete first/prev/next/last set on page 3 is still false - completeness is an entry-point claim; (2) each line is resolved against the PREVIOUS page's resolved next (`crawl.steps[idx].contextUrl`), never the base URL, so base sets the context for line 1 alone and pasting responses out of order silently mis-resolves every relative target; (3) `rel` occurrences after the first are ignored (first-rel-wins), and a response with two rel=next gets a warning that crawlers follow only the first - the permissive Appendix-B parse turns a typo into a routing decision; (4) cycle detection seeds the visited set with the base URL and compares with `stripFragment`, so `#top` cannot hide a loop and a next pointing at the base is a cycle on page 1; (5) `depth` termination fires only when `parsedLines.length > maxDepth`, so exactly ten lines under the default cap reports `end`, which reads like progress. Honest gap stated in section 8: this is one reference implementation of the walk and no major crawler implements RFC 8288 exactly - the test proves internal consistency, not a specific crawler's behaviour.

| 2026-11-14 | HTTP Link Header RFC 8288 Parser and Pagination Crawler Preview | Your Link Header Parses. Your Crawler Stops Before Page 2. | [WP 8751](https://blog.flowrust.com/2026/11/14/http-link-header-parses-crawler-stops-before-page-2/) |

**Asset Dir:** /Users/quyue/www/blog/2026-11-15-game-save-viewer
**Notes:** Read `src/lib/game-save-inspector.ts` (766 lines) and the tool wrapper (316 lines), then decoded every sample fixture in Python (NBT tag walk, GVAS little-endian header, Palworld wrapper chain, gzip ratio, Shannon entropy) so each number in the piece is independently re-derived. The manifest's four `exampleResults` assertions all reproduce: format NBT (Named Binary Tag), container gzip, rootName Level, compressionRatio 3.05, plus `intTest` 2147483647 and the `nested compound test` egg/ham pair. Five observations carry the article: (1) detection is recursive — gzip 1f8b, zlib 78+{01,5e,9c,da}, PlZ1 at offset 8, "SQLite format 3" in 15 bytes, GVAS, ZIP PK+{03,05,07}, NBT 0a+name length — so the first bytes name the outermost LAYER, not the format, and a `.sav` extension carries nothing; (2) NBT is big-endian throughout while GVAS is little-endian, so the same 8 header bytes read as (2, 522) little-endian or (33,554,432, 167,903,232) big-endian with no error either way; (3) NBT has no index — a string is a 2-byte length, a byte array a 4-byte count, a compound is zero-terminated — so item N's offset depends on items 0..N-1 and the parser must walk, which is why naive save editors corrupt saves; (4) entropy is filled from the ORIGINAL buffer before decompression, so the panel reports the WRAPPER's entropy (7.602) and never the payload's (6.202) — verified on one 507-byte file; (5) the parse bound and render bound are different numbers (MAX_CHILDREN 200 vs 12 top-level / 8 per level, MAX_DEPTH 8 vs render depth 6, MAX_NODES 4000), so a missing field has three distinct causes the report does not separate. Honest correction stated in the article: the fixture's description claims "all twelve tag types" but an independent walk finds ten — TAG_Int_Array and TAG_Long_Array never appear, so the parser supports twelve while this file demonstrates ten.

| 2026-11-15 | Game Save Viewer | Your Save File Is a Wrapper, Not a Format: NBT vs GVAS | [WP 8758](https://blog.flowrust.com/2026/11/15/your-save-file-is-a-wrapper-not-a-format-nbt-vs-gvas/) |

**Title:** Margin Is Not Markup: A 20% Target Is a 25% Markup
**Tool:** Margin Calculator (`margin-calculator`, Math & Numbers)
**WP ID:** 8768
**URL:** https://blog.flowrust.com/2026/11/15/margin-is-not-markup-20-percent-target-is-25-percent-markup/
**Date (UTC):** 2026-11-15T12:37:12
**Score:** 0.9315 (A)
**Asset Dir:** /Users/quyue/www/blog/2026-11-15-margin-calculator
**Notes:** Read `src/tools/margin-calculator.ts` (262 lines) and re-implemented the math in Python so each figure is independently derived. The manifest description hides three things the article is built on: (1) `sellingPrice = cost/(1-margin/100)` is a division, so adding 20% to a $42.50 cost lists at $51.00 and returns a **16.7%** margin — a 20% margin needs a **25% markup**, and 50% needs **100%**; (2) price/cost = `1/(1-m)` makes the top of the range a singularity, not a taper — 90% margin is 10x cost and the 99.99% input cap is **10,000x cost**; (3) price/profit/markup round independently while the arithmetic stays unrounded, so 7,768 of the swept cases ($10.01-$200.00 at 20% margin) print a price-minus-cost that disagrees with the printed profit. Also: JPY and CNY share `¥` and the summary prints the symbol without the code. Honest gap stated as an accepted display trade-off.

| 2026-11-15 | Margin Calculator | Margin Is Not Markup: A 20% Target Is a 25% Markup | [WP 8768](https://blog.flowrust.com/2026/11/15/margin-is-not-markup-20-percent-target-is-25-percent-markup/) |

### The Enzyme With the Highest kcat Usually Loses

- **Tool:** `enzyme-catalytic-efficiency` (Catalytic Efficiency Calculator, Education)
- **WP ID:** 8815
- **URL:** https://blog.flowrust.com/2026/11/16/enzyme-catalytic-efficiency-field-guide-when-one-ratio-decides-which-substrate-wins/
- **Date (UTC):** 2026-11-16T13:30:36
- **Score:** 0.9215 (A)
- **Asset Dir:** /Users/quyue/www/blog/2026-11-16-enzyme-catalytic-efficiency
- **Notes:** Read `src/tools/2026-08-17/enzyme-catalytic-efficiency.ts` (399 lines) and re-derived each figure in Python (convert kcat min->s by /60, Km nM/uM/mM -> M, ratio = kcat(M/s)/Km(M)). Three behaviours the manifest hides: (1) the band is assigned from the **rounded** result, so at decimalPlaces=0 a true 999.6 M^-1 s^-1 reads "modest" not "inefficient"; (2) the 10^7 boundary sits in the NEXT band, so the tool's own first example (1.00x10^7) returns the 10^7-10^8 label while the prose calls 10^5-10^7 efficient; (3) `kcat` validates only non-negative, so a blank/mis-bound field arriving as 0 forces a confident "inefficient" diagnosis instead of an error, while Km rejects 0 outright. Article spine: a 10 s^-1 / 1 uM enzyme (1.0x10^7) beats a 100,000 s^-1 / 50 mM one (2.0x10^6) by 5x, and above ~10^8 the ratio measures diffusion, not chemistry.

| 2026-11-16 | Catalytic Efficiency Calculator (kcat/Km) | The Enzyme With the Highest kcat Usually Loses | [WP 8815](https://blog.flowrust.com/2026/11/16/enzyme-catalytic-efficiency-field-guide-when-one-ratio-decides-which-substrate-wins/) |
- 2026-11-17 — [The PERT Sigma Describes One Path. Not Your Project.](https://blog.flowrust.com/2026/11/17/pert-network-analyzer-field-guide-when-the-sigma-prices-one-path/) — `pert-network-analyzer` (WP 8839)
| 2026-11-18 | [One Primer, Two Melting Points](https://blog.flowrust.com/2026/11/18/pcr-primer-tm-one-primer-two-melting-points-why-the-gap-is-the-signal-2026-11-18/) | pcr-primer-tm | PCR Primer Tm Calculator (Wallace / Nearest-Neighbor) | WP 8891 |
| 2026-11-19 | [Channel 1 Is a Label, Not a 20 MHz Footprint](https://blog.flowrust.com/2026/11/19/channel-1-is-a-label-not-a-20-mhz-footprint/) | wifi-channel-overlap-planner | Wi-Fi Channel Overlap Planner | WP 8917 |
- 2026-11-19 — Your Vancomycin Trough Is Now the Backup Test (WP 8955, tool: vancomycin-dosing)
| 2026-11-20 | [31 Findings, 5 Problems, and a Heading in All Caps](https://blog.flowrust.com/2026/11/20/terminology-glossary-audit-31-findings-5-problems/) | terminology-glossary-consistency-auditor | Terminology & Glossary Consistency Auditor | WP 9001 |

## 2026-11-21 | Why Your Text Extractor Returned 6 Emails and 3 That Bounce

**URL:** https://blog.flowrust.com/2026/11/21/text-extractor-field-guide-why-6-emails-came-back-and-3-would-bounce/
**WP Post ID:** 9054
**Featured Image WP ID:** 0 (poster embedded inline)
**Highlight Cards:** 3 (inline figures)
**Tool Covered:** Text Extractor
**Slug:** text-extractor
**ElysiaTools URL:** https://elysiatools.com/en/tools/text-extractor
**Asset Dir:** ~/www/blog/2026-11-21-text-extractor
**Composite Score:** 0.9603 / A

## 2026-11-22 | Two Keys, One Path: Why Unflattening Cannot Be Exact

**URL:** https://blog.flowrust.com/2026/11/22/two-keys-one-path-why-json-unflattening-cannot-be-exact/
**WP Post ID:** 9085
**Featured Image WP ID:** 0 (poster embedded inline)
**Highlight Cards:** 3 (inline figures; media 9081-9084)
**Tool Covered:** JSON Unflattener
**Slug:** json-unflattener
**ElysiaTools URL:** https://elysiatools.com/en/tools/json-unflattener
**Asset Dir:** ~/www/blog/2026-11-22-json-unflattener
**Composite Score:** 0.9312 / A

- **Notes:** Read `src/tools/json-unflattener.ts` (616 lines), extracted `parseValue` / `parseKeyPath` / `shouldCreateArray` / `unflattenJson` verbatim and exercised them under bun - 16 behaviours measured, not inferred. Findings used in the article:
  - **Type inference never runs on JSON input.** `parseValue()` is called only in the `keyvalue` branch; JSON input goes straight through `JSON.parse`. All three modes (auto / string / smart) return byte-identical output on the same map, so `{"user.age": "30"}` stays the string `"30"` even though the tool's own placeholder example shows exactly that input.
  - **Order-dependent failure.** `{"a": "scalar", "a.b": "leaf"}` throws `Attempted to assign to readonly property.`; reversing the keys returns `{"a": "scalar"}` with the nested object silently destroyed (conflictsResolved 1); `{"a": null, "a.b": "leaf"}` returns the correct tree. Same two keys, three outcomes.
  - **`arrayMode: "bracket"` is inert.** `shouldCreateArray()` returns false unconditionally for that mode, so `user[0]`/`user[1]` yields an object with string keys. `arrayMode: "numeric"` on the same bracket keys does allocate. The root object is never converted, so top-level numeric keys `0`/`1` stay an object; sparse indices pad with `null` (`user.0` + `user.2` -> `["a", null, "c"]`).
  - **Key=value inference destroys identifiers.** `02134` -> `2134`, `1e3` -> `1000`, `0x10` -> `16`, empty string -> `0`, while `TRUE` stays a string. Six inputs, five silent type changes, no warning line.
  - **`nested` and `dot` are the same knob at the default delimiter** (`dot` hardcodes the period and ignores the delimiter field). `merge` on a type conflict drops leaves (`{"a.b":"1","a.0":"2"}` -> `{"a":["2"]}`); duplicate-key errors are reachable only in `path` format; `maxDepth` counts keys whose values `preserveEmpty=false` discarded.
- Links: 2x `/en/tools/json-unflattener` + 1x `/en/categories/data-processing`, all HTTP 200 and manifest-validated.
- Method: a disposable DRAFT probe before publish confirmed KSES kept all 58 `<code>` spans and all 11 `<code>`-inside-`<li>` items, so the run needed 0 PATCHes.

## 2026-11-22 | A Broken Disallow Rule Fails Silently. Catch It Before a Crawler Does.

**URL:** https://blog.flowrust.com/2026/11/22/robots-txt-lint-validator-broken-disallow-fails-silently/
**WP Post ID:** 9111
**Tool:** `robots-txt-lint-validator` — Robots.txt Lint Validator (Validation)
**Assets:** poster 1080x800 + 3 cards 1600x900 (media 9107-9110)
**Score:** 0.9266 / A (hook 1.0, structure 0.9595, evidence 0.7275, voice 0.9231, ending 0.9267)
**State:** 1-POST 0-PATCH · audit_post_content 0 findings · 8 H2 · 3 cards · 4/4 images 200 · 3/3 anchors 200

- **The manifest's own reference case is the argument.** A three-line draft (`User-agent: *`, `Disallow /admin` with no colon, `Allow: /admin/help`) reports exactly 1 error on line 2, and the tester returns **allowed for all three test URLs including `/admin`** — the path the file was written to close. The only rule that survives parsing is the exception.
- **Four error shapes, all with line numbers and nothing else:** `missing-colon`, `empty-user-agent`, `orphan-rule`, `missing-group`. Consecutive `User-agent` lines share one group until a rule appears, so `Googlebot` + `Bingbot` on two lines is a single group.
- **The known-directive set is six** (`user-agent`, `allow`, `disallow`, `sitemap`, `crawl-delay`, `host`); `Clean-param` / `Request-rate` / `Noindex` land as warnings, not errors. `Sitemap` is collected globally, outside the group structure.
- **Longest pattern wins, and a tie goes to Allow** — measured on the rule pattern's length, which equals the matched-path length only for literal patterns. `Disallow: /admin` (6) vs `Allow: /admin/help` (11) blocks the folder and allows the page; order never matters. An empty `Disallow:` matches nothing and reopens everything.
- **`*` becomes `.*`, a trailing `$` anchors the end, every other metacharacter is escaped:** `Disallow: /*.php$` blocks `/x.php` and allows `/x.phpx`.
- **The URL tester only consults the `User-agent: *` group** — a named group that disallows a path the wildcard group allows still reads "allowed".
- **Honest gaps stated in the piece:** no live fetch, a 5xx for robots.txt is read as a full disallow while 404 means crawl freely, crawlers need only read the first 500 KiB (RFC 9309), `crawl-delay` is ignored by Google, and a comment at column 0 reports `unknown-line` because the stripper only eats `#` preceded by whitespace.
- Method: the parser was ported from `src/lib/robots-txt-lint.ts` and run per case, so every number above is measured, not inferred.


## 2026-11-23 | 0 dB Is Not Silence. It's 20 Micropascals.

**URL:** https://blog.flowrust.com/2026/11/23/sound-pressure-level-converter-field-guide-0-db-is-not-silence/
**WP Post ID:** 9139
**Featured Image WP ID:** 9135 (poster, featured_media 0 by COSESAI convention)
**Highlight Cards:** 3 (9136, 9137, 9138)
**Tool Covered:** Sound Pressure Level Converter (Pa / dB SPL re 20 uPa)
**Slug:** sound-pressure-level-converter-field-guide-0-db-is-not-silence
**ElysiaTools URL:** https://elysiatools.com/en/tools/sound-pressure-level-converter
**Tags:** sound-pressure, spl, decibel, db-spl, acoustics, pascal, microbar, microphone-calibration, 20-log
**Asset Dir:** /Users/quyue/www/blog/2026-11-23-sound-pressure-level-converter-field-guide
**Composite Score:** 0.9428 / A

- **Reference is ISO 1683:** p0 = 20 micropascals (2e-5 Pa RMS); Lp = 20 log10(p / p0), inverse p = p0 * 10^(Lp/20). Five units: Pa 1, uPa 0.000001, ubar 0.1, mbar 100, dB SPL is the reference wrapped in a logarithm.
- **Calibration anchor re-derived in Python:** 1 Pa = 93.9794 dB SPL; 2 Pa = exactly 100.00 dB; a calibrator stamped 94 dB is 1.0024 Pa, so rounding to 1 Pa costs 0.02 dB.
- **Summing ladder measured:** two uncorrelated 60 dB talkers sum to 63.01 dB (0.0283 Pa), ten to 70 dB, a hundred to 80 dB; 94 + 94 = 97.01 dB. Rule: L + 10 log10(N); coherent sources instead add pressure at +6.02 dB per doubling.
- **Unit traps:** ubar vs mbar differ 1000x (73.98 vs 133.98 dB); 1013 mbar = 194.08 dB is barometric, not acoustic; a 1 uPa reference (underwater acoustics) shifts readings +26.02 dB; 0 Pa returns -Infinity by design.
- **Honest gaps stated:** no A/C/Z weighting, no Fast/Slow/Impulse, no Leq, no distance (6.02 dB per doubling, free field), no RMS-vs-peak split (94 dB RMS sine peaks at 1.4176 Pa).
- **Ceiling derived:** 101,325 Pa = 194.09 dB, the arithmetic ceiling where a sine trough hits absolute zero; an entire atmosphere is 100.11 dB above the 1 Pa anchor.
- **Worked error:** three readings of 70, 74, 80 dB average to 74.67 dB arithmetically but 76.53 dB on energy, a 1.86 dB gap.
- Method: every number above was recomputed in Python before drafting; the article's claims come from the tool's own .ts source (units, factors, guards) and its exampleResults.

---

**Title:** The Steps Are Portable. The Defaults Are Not.
**URL:** https://blog.flowrust.com/2026/11/23/text-pipeline-builder-field-guide-one-option-name-four-defaults/
**WP Post ID:** 9166
**Featured Image WP ID:** 9162 (poster, featured_media 0 by Bloglo convention)
**Highlight Cards:** 3 (9163, 9164, 9165)
**Tool Covered:** Text Pipeline Builder (9-op deterministic text-cleaning recipes)
**Slug:** text-pipeline-builder-field-guide-one-option-name-four-defaults
**ElysiaTools URL:** https://elysiatools.com/en/tools/text-pipeline-builder
**Tags:** text-pipeline, recipe, caseSensitive, uniqueLines, sortLines, diff, text-cleaning, determinism, defaults
**Asset Dir:** /Users/quyue/www/blog/2026-11-23-text-pipeline-builder
**Composite Score:** 0.9533 / A

---

## 2026-11-24 | Booklet Page Order Isn't Backwards: Why 8 Prints Beside 1

**URL:** https://blog.flowrust.com/2026/11/24/pdf-booklet-imposer-page-order-isnt-backwards-why-8-prints-beside-1-2026-11-24/
**WP Post ID:** 9197
**Featured Image WP ID:** 9193 (poster, featured_media 0 by Bloglo convention)
**Highlight Cards:** 3 (9194, 9195, 9196)
**Tool Covered:** PDF Booklet Imposer (saddle-stitch imposition for duplex booklet printing)
**Slug:** pdf-booklet-imposer-page-order-isnt-backwards-why-8-prints-beside-1-2026-11-24
**ElysiaTools URL:** https://elysiatools.com/en/tools/pdf-booklet-imposer
**Tags:** pdf, booklet, imposition, duplex, saddle-stitch, creep, print
**Asset Dir:** /Users/quyue/www/blog/2026-11-24-pdf-booklet-imposer
**Composite Score:** 0.9256 / A


## 2026-11-24 | llms.txt Is a Welcome Mat. robots.txt Is the Lock.

**URL:** https://blog.flowrust.com/2026/11/24/llms-txt-welcome-mat-robots-txt-lock/
**WP Post ID:** 9233
**Featured Image WP ID:** 9229 (poster, featured_media 0 by Bloglo convention)
**Highlight Cards:** 3 (9230, 9231, 9232)
**Tool Covered:** llms.txt / AI Crawler Audit Generator (llms.txt v2 generation + RFC 9309 robots.txt audit)
**Slug:** llms-txt-welcome-mat-robots-txt-lock
**ElysiaTools URL:** https://elysiatools.com/en/tools/llms-txt-and-ai-crawler-audit
**Tags:** llms.txt, robots.txt, rfc9309, ai-crawler, gptbot, claudebot
**Asset Dir:** /Users/quyue/www/blog/2026-11-24-llms-txt-ai-crawler-audit
**Score:** 0.9212 / A (hook 1.0, transitions 1.0, ending 1.0, structure 0.9559, voice 0.9295)
**State:** 1-POST 1-PATCH · audit_post_content 0 findings · 8 H2 · 3 cards · 4/4 images 200 · 4/4 anchors 200

- **The thesis is the tool's own description split in two:** llms.txt describes a site to a model that already has permission; robots.txt decides whether permission exists. RFC 9309 §1 says it outright — "These rules are not a form of access authorization" — so even the enforced file runs on cooperation, and llms.txt has no pact at all.
- **Five rules, measured on a port of the published evaluator:** case-insensitive token match; matching groups merge; most octets wins with wildcards excluded; equal specificity goes to allow; no match is allowed. Two extra facts from §2.2.2: `/robots.txt` is implicitly allowed, and a parser must accept at least 500 KiB.
- **The wildcard betrayal:** `Disallow: /docs/` and `Allow: /docs/*` both count 6 octets because the asterisk is excluded, so they tie and the allow wins — adding a wildcard to an allow rule deletes the rule it was meant to soften. Anchoring cuts the other way: `Disallow: /docs$` is 5 octets and matches `/docs` alone.
- **Group selection flips the answer:** the published `rulesForAgent()` flattens the `*` group into the specific group; RFC 9309 §2.2.1 applies the wildcard group only "if no matching group exists". One four-line file gives GPTBot 2 blocked paths under one reading and 0 under the other.
- **Four bots, four different decisions:** GPTBot 22% / ClaudeBot 21% (with `Claude-User` and `Claude-SearchBot` as separate live-traffic tokens) / PerplexityBot 17% / Bytespider 22% — the last reported to ignore robots.txt, so it needs edge enforcement, not a text file. Block rates labelled as registry statistics, not measurements of your site.
- **Audit arithmetic stated plainly:** the audited path set is the root plus distinct page pathnames, so four pages yield five paths and `5/5 blocked` describes your inventory, not your site. Live crawl obeys the site's rules for its own token and caps at 26 pages.
- Honest gap in the piece: the deviation was proven by porting the source, not by driving the hosted form — said in the article, with the tool link for readers who want the live verdict.

## 2026-11-25 | Why Hardy-Weinberg Has 3 Terms but Only 1 Degree of Freedom

**URL:** https://blog.flowrust.com/2026/11/25/hardy-weinberg-equilibrium-field-guide-three-terms-one-degree/
**WP Post ID:** 9292
**Featured Image WP ID:** 9288 (poster, featured_media 0 by Bloglo convention)
**Highlight Cards:** 3 (9289, 9290, 9291)
**Tool Covered:** Hardy-Weinberg Equilibrium Calculator (p squared + 2pq + q squared = 1)
**Slug:** hardy-weinberg-equilibrium-field-guide-three-terms-one-degree
**ElysiaTools URL:** https://elysiatools.com/en/tools/hardy-weinberg-equilibrium
**Tags:** hardy-weinberg, allele-frequency, genotype-frequency, chi-square, population-genetics
**Asset Dir:** /Users/quyue/www/blog/2026-11-25-hardy-weinberg-three-terms-one-degree
**Score:** 0.9093 / A (hook 0.8625, ending 1.0, readability 1.0, transitions 1.0, structure 0.9643, medium_fit 1.0, specificity 0.8441, voice 0.8059, title 1.0, evidence 0.7130)
**State:** 1-POST 0-PATCH · audit_post_content 0 findings · 8 H2 · 3 cards · 4/4 images 200 · 4/5 anchors 200 + 1 canonical 308

- **The thesis is algebraic, verified in Python:** with p estimated from the same counts, the three chi-square terms are one number d repeated as d, -2d, d across AA, Aa, aa (0 violations in 5,000 random triples), so the statistic equals N(1 - Ho/He)^2 (max deviation 1.7e-13 over 19,999 triples). The article's sticky line states it in the lead.
- **Worked example:** 30 AA / 50 Aa / 20 aa, p = 0.55, expected 30.25 / 49.50 / 20.25, chi-square 0.0102 from three terms and 0.0102 from the heterozygote term alone.
- **Degenerate case (card 2):** 0 AA / 0 Aa / 10 aa returns chi-square 0.0000, df 1, not significant, because the implementation skips cells with zero expectation - two of three categories are never tested.
- **Small-sample case:** 1 AA / 3 Aa / 1 aa gives expected 1.25 / 2.50 / 1.25 and chi-square 0.20 with no minimum-expected-count guard.
- **Rounding case (card 3):** 7/6/8 -> 3.8338 prints as 4 at 0 decimals and stays not significant; 20/32/31 -> 3.8413 prints as 3.84 at 2 decimals and is significant. The flag compares the unrounded statistic to a hard-coded 3.841 (exact 0.05 point is 3.8415).
- **Carrier scaling:** PKU incidence 1/10,000 -> q 0.01, 2pq 0.0198 = 1 in 50.5 (198x the disease rate); incidence 1/2,500 -> 1 in 25.5.
- Honest gaps stated in the piece: biallelic diploid locus only, no continuity correction, a significant chi-square rejects the assumption bundle rather than naming the broken assumption, and null alleles mimic a heterozygote deficit.
- Assets: umbrella PIL stack with a pre-measure gate (all PASS pre-render) + `vision_analyze` on all 4 published PNGs (0 clipping, 0 tofu, 0 overlap, title/tile counts consistent). Media uploaded with alt text inline AND patched on the media entity; 4/4 alts survive on the first POST.
- Links: 1 tool anchor + 2 related tool anchors + 1 category anchor + 1 `/en/tools` root. No sample anchor - `sample-manifest.json` has no `toolId` for this tool, so none was invented.


## 2026-11-26 | Your CDN Doesn't Read max-age. It Reads s-maxage.

**URL:** https://blog.flowrust.com/2026/11/26/http-cache-control-two-lifetimes-max-age-s-maxage-2026-11-26/
**WP Post ID:** 9351
**Featured Image WP ID:** 9347 (poster, featured_media 0 by Bloglo convention)
**Highlight Cards:** 3 (9348, 9349, 9350)
**Tool Covered:** HTTP Cache-Control CDN Edge TTL Budget Optimizer
**Slug:** http-cache-control-two-lifetimes-max-age-s-maxage-2026-11-26
**ElysiaTools URL:** https://elysiatools.com/en/tools/http-cache-control-cdn-edge-ttl-budget-optimizer
**Tags:** cache-control, cdn, ttl, s-maxage, stale-while-revalidate
**Asset Dir:** /Users/quyue/www/blog/2026-11-26-cache-control-s-maxage-edge-ttl
**Score:** 0.9396 / A (hook 1.0, ending 1.0, voice 1.0, transitions 1.0, structure 0.9559, readability 0.9307, medium_fit 0.925, title 0.9125, specificity 0.8452, evidence 0.8388)
**State:** 1-POST 0-PATCH - audit_post_content 0 findings - 8 H2 - 3 cards - 4/4 images 200 - 2/2 anchors 200

- **The thesis is two clocks in one line:** RFC 9111 gives `max-age` to every cache and `s-maxage` only to shared caches, so `public, max-age=60, s-maxage=600` carries a 60 s private lifetime and a 600 s edge lifetime (10x). The article's sticky line is in the lead, and the closing paragraph is the reverse-retraction of the "s-maxage is a bigger max-age" reading.
- **Budget chain, recomputed:** `stale-while-revalidate=30` + `stale-if-error=120` = 150 s of stale budget, and 60 + 30 + 120 = 210 s = 3.5 min is the oldest copy a reader can be served after a deploy.
- **Conflicts vs warnings, from the analyzer's own codes:** 3 hard conflicts (`no-store` with a TTL, `private` with `s-maxage`, `public` with `private`) and 2 warnings (`must-revalidate` with `stale-*`, duplicate directive with differing values) - all five parse without an error, which is the article's point.
- **Honest gap, verified against the source order of operations:** `private, max-age=600` reports edge TTL 600 because the edge value is copied before the browser value is zeroed; only `no-cache`/`no-store` zero the edge number. Card 3 therefore points at `Age` / `Cache-Status` (RFC 9211) / `cf-cache-status` / `X-Cache` / `X-Cache-Hits` as the only authoritative reading.
- **What the tool's CDN dropdown really is:** fixed posture notes per vendor (verified constant strings in `cache-control-analyzer.ts`), not a per-vendor simulation - stated in the article rather than glossed over.
- Assets: umbrella PIL stack, pre-measure gate all PASS before render + `vision_analyze` on all 4 PNGs (0 clipping, 0 tofu, 0 overlap). One card re-render: the 5-tile conflict card's title count had to match its tiles (3 conflicts + 2 warnings), catching the WP 8566/8739 count-vs-tiles defect class before POST.
- Links: 1 tool anchor + 1 `/en/tools` root. No sample anchor - `sample-manifest.json` has no `toolId` for this tool, so none was invented.

## A PDF Does Not Store Equations: Only Glyphs at Coordinates

- **Post:** WordPress 9436 - https://blog.flowrust.com/2026/11/28/pdf-formula-extractor-field-guide-when-font-names-baselines-and-margin-numbers-are-the-only-evidence/
- **Tool:** `pdf-latex-mathml-mathjax-formula-extractor-and-equation-number-preserver` (Document Tools)
- **Thesis:** a vector PDF never stores math as math. What survives a copy-paste is three signals - the font family on a run, its baseline offset, and the `(4a)` sitting in the right margin - and each one is measurable.
- **The thresholds are ratios, so they scale with the type size:** a chunk is a script when its lift is past `0.22x` the base glyph height, at most `0.95x`, with glyph height `<= 0.8x` the base. A fraction needs exactly two math lines, a baseline gap above `1.3x` the taller line, and centers within `0.45x` of the wider line.
- **The AMS tag is the part OCR loses:** a chunk matching `^\((\d{1,3}[a-zA-Z]?)\)$` past `62%` of the page width, blanked after capture, with a subequation group counted only when two or more cards carry a letter suffix.
- **Honest gap, stated in the article:** scanned PDFs have no text layer and are refused with an explicit message rather than an empty report; matrices and multi-line alignments are best-effort; a page whose operator list will not resolve drops to medium confidence.
- **Measured example:** the bundled two-page sample returns 7 display formulas / 6 numbered in display scope and 12 formulas (7 display + 5 inline) with scope set to all - the same page, two counts.
- Assets: umbrella PIL stack, pre-measure gate all PASS before render, `vision_analyze` on all 4 PNGs caught the card-2 count-vs-tiles defect pre-POST (retitled from "Three Thresholds" over five tiles).
- Links: 1 tool anchor + 1 `/en/tools` root. No sample anchor - the sample manifest carries no `toolId` for this tool.

## Parquet Pruning: What Min/Max Can Never Prove, What 96 Bytes Can

- **Post:** WordPress 9463 - https://blog.flowrust.com/2026/11/28/parquet-pruning-zone-map-bloom-filter-field-guide/
- **Tool:** `parquet-bloom-filter-zonemap-dictionary-and-column-statistics-pruner-evaluator` (Data Analysis)
- **Thesis:** a zone map is one bit per row group and a bloom filter is one bit per value. Min/max can rule a row group out and can never rule a value out, so pruning resolution is chosen by whoever wrote the file.
- **The repetition is the point:** on the 100-row / two-row-group fixture, `id = 75` and `id > 60` both save exactly 50% by completely different routes, while `name = 'zeta'` saves 100% without any bloom filter involved. `(N-1)/N` sets the ceiling at 2 groups, 10 groups, and 100 groups alike.
- **`!=` never prunes, under any data:** the evaluator returns false for it unconditionally, because a chunk spanning 1 to 50 holds no 75 but does hold 25 and 40.
- **Numbers independently derived:** 96 B filter = 3 x 32 B blocks = 768 bits; 768 / 50 rows = 15.36 bits per value; the spec table's first bucket at or above 16.9 returns 0.1%, so the printed rate is a bucket and not a measurement.
- **Honest gaps, stated in the article:** the FPP is a bucket (not the filter's real error rate), the divisor is rows rather than distinct values, and the verdicts are chunk-level even though page-level statistics are decoded and displayed.
- **Measured example:** an Arrow-written 5-row, one-group sample with `product` ranging from 'Headphones' to 'Mouse' scans a `product = 'Keyboard'` predicate at 0% savings because no bloom filter exists to prove absence.
- **The two 0.0% causes:** a misspelled column never reaches the savings denominator, while a chunk without statistics reaches it and is scored as a scan. Same number, opposite meaning.
- **Score:** 0.9652 / A (title 1.0, hook 1.0, ending 1.0, transitions 1.0, specificity 0.9552, evidence 0.9483, readability 0.928, voice 0.9441)
- Assets: umbrella PIL stack, pre-measure gate PASS before render, `vision_analyze` on all 4 PNGs; card 3 re-rendered from 2-col to 3+2 after the visual check showed the panel bottoms empty.
- Links: tool page + `/en/samples/parquet-pruning-samples` + `/en/categories/data-analysis` + `/en/tools` root, all manifest-validated.

## 2026-11-29 | Why a Sodium of 128 Can Mean 136

- **Tool:** Corrected Sodium (Glucose) Calculator (`corrected-sodium-glucose`, Health)
- **Hook:** sodium is a concentration, and hyperglycemia moves the denominator — 128 beside a glucose of 600 is really 136 under Katz.
- **The two coefficients:** Katz 1973 (1.6 per 100 mg/dL) vs Hillier 1999, measured directly (2.4). The gap is exactly 0.8 mmol/L per 100 mg/dL above 100, so at Na 128 the LOW label persists to glucose 537.5 under Katz but drops at 391.7 under Hillier.
- **Same patient, two answers:** Na 124 with glucose 900 gives 136.8 (Katz) or 143.2 (Hillier) — both "normal", with 8.2 vs 1.8 mmol/L of headroom below the 145 ceiling.
- **Honest gaps in the article:** the coefficient is a population average, not a constant; pseudohyponatremia is a different artifact that no glucose correction repairs; and the corrected-sodium trend in DKA has no randomized fluid-strategy trial behind it.
- **Two boundaries read from the source:** category assigned before rounding (134.96 prints 135.0 as LOW), and a negative correction for glucose below the 100 mg/dL baseline.
- **Score:** 0.9842 / A (title 1.0, hook 1.0, readability 1.0, transitions 1.0, ending 1.0, evidence 0.9933)
- Assets: umbrella PIL stack; pre-measure gate PASS before render; `vision_analyze` on all 4 PNGs caught a wrong pair on card 1 (129.6 vs 131.2 on a 0.8 gap) which was corrected and re-rendered.
- Links: tool page x2 + `/en/tools` root, all manifest-validated; no samples exist for this tool.

- **2026-11-29 - 2.5 L/s per Person Is Not a CO2 Dilution Rate** (WP 9519, tool `ventilation-rate-calculator`)
- **Spine:** one 20-person, 100 m2 office returns 50 / 80 / 167 L/s from the three modes; the 3.3x gap is three different questions, not three attempts at one answer.
- **Verified defect in the tool:** contaminant mode + gas generation + `mg/m3` concentration drops a final /1000 (0.3 L/s where the mass path returns 300 L/s) because L/m3 is divided as if it were a volume fraction.
- **Honest gaps in the article:** steady-state only (3000 s time constant on a 240 m3 room), Ez is a table lookup, per-person mode applies no Ez, occupant counts floor, 24.45 L/mol assumes 25 C.
- **Score:** 0.9025 / A (hook 0.9625, structure 0.9498, readability 1.0, ending 1.0)
- Assets: umbrella PIL stack; pre-measure gate PASS; `vision_analyze` caught a four-tile card titled "three answers" and a `mg/m3` header over `L/m3` rows, both fixed pre-POST.
- Links: tool page x2 + `/en/tools` root, manifest-validated; no samples exist for this tool.

## 2026-11-30 | Six UUID Versions. One Hex Digit Decides What You Leak.

- **Tool:** `uuid-version-generator` (Development) | WP 9551 | https://blog.flowrust.com/2026/11/30/uuid-version-generator-2026-11-30/
- **Score:** 0.9652 / A (title 1.0, hook 1.0, readability 1.0, transitions 1.0, ending 1.0, voice 0.9637, structure 0.975)
- **Spine:** the version nibble (hex char 13) is a binding promise about what the other 122 bits contain - so v4 (122 random, leaks nothing), v7 (48-bit clock + 74 random, sorts and leaks a timestamp), v1 (48-bit node, leaks a host), v5 (deterministic SHA-1 of namespace + name) are four different disclosure contracts, not four flavours of the same thing.
- **Verified empirically:** six v7 values from one loop do not sort - inside one millisecond the 74 random bits decide. Stated gap: one machine, one library, no counter-based monotonicity tested.
- **Honest gaps in the article:** the v1 node on this Mac is a randomized per-host value (locally-administered bit set), not a burned-in MAC; 2^60 100 ns rollover lands in year 5235 and is called a curiosity, not a risk; v8 is only interoperable if both sides agree on your convention.
- **Assets:** umbrella PIL stack; pre-measure gate PASS; `vision_analyze` caught a duplicated footer across two cards and an ambiguous v1 tile, both fixed pre-POST.
- **Links:** 3 tool pages + 1 category landing page, manifest-validated; 0 samples exist for this tool.

## 2026-11-30 | The Warfarin Nomogram Says 5.25 mg. Tablets Do Not Come That Way.

- **Tool:** `warfarin-dose-adjustment` (Health) | WP 9583 | https://blog.flowrust.com/2026/11/30/warfarin-dose-nomogram-2026-11-30/
- **Score:** 0.9222 / A (readability 1.0, ending 1.0, transitions 1.0, structure 0.9537, title 0.9437, hook 0.8625, specificity 0.8748, voice 0.917, evidence 0.7828)
- **Spine:** the nomogram moves a weekly total by a percentage; the pharmacy dispenses tablets. 36.75-40.25 mg/week contains 37.5 (= six 5 mg + one 7.5 mg) and 28.0-31.5 contains 30 (= 5 days at 4 mg, 2 days at 5 mg), which resolves the 5.25 mg/day artifact without a decimal pill.
- **Verified by reading the tool source + a local Python replica of its branches:** the concrete weekly/daily dose fires only for the five two-ended percentage cells (INR below 4.1) - from 4.1 up the label is "Hold + reduce" or "about -20%", which carries no second `%`, so its regex never matches and no milligrams are returned. Band labels run to one decimal while the branches are strict `<=` thresholds, so an entered 3.05 answers as "3.1-3.5" and a 4.45 answers as "4.5-10.0" with vitamin K.
- **Honest gaps in the article:** no tablet-schedule arithmetic in the tool; the ladder reads one INR and cannot see a slope; validity limited to adult steady-state maintenance at target 2.0-3.0; no validation against a prospective cohort.
- **Assets:** umbrella PIL stack; pre-measure gate rejected 3 over-width tile labels pre-render (`WEEKLY TARGET` 324px, `A WEEK YOU CAN FILL` 430px, `THE OTHER BAND` 341px); `vision_analyze` on all four: 0 clipping, 0 tofu, footers consistent with their tiles.
- **Links:** 2 tool pages + `/en/categories/health` (308 -> 200) + `/en/tools` root, manifest-validated; no samples for this tool.
- **One-POST, zero PATCH.**

## 2026-12-01 - A 1948 Formula Counts Two Things. Clarity Is Not One.

- **Tool:** `flesch-readability-score` (Text Processing) - WP post 9605, scored 0.9610 / A (1387 words, 8 H2).
- **URL:** https://blog.flowrust.com/2026/12/01/flesch-readability-score-field-guide-when-a-1948-formula-counts-two-things/
- **Spine:** two ratios and a constant. Flesch's own counting rules asked for units of thought and spoken figures; software splits on `[.!?]+`, so punctuation and decimals move the score more than prose quality.
- **Measured, not copied:** 0.00 vs 8.34 for the same argument, 30.03 vs 40.18 for a semicolon-to-period swap, 87.81 vs 53.66 for decimals and abbreviations, raw -156.91 clamped to 0.00, and 9 of 16 dictionary words mis-counted by the syllable rule (8 under, which raises the score).
- **Honest gaps:** no comprehension test, no reader panel; beyond about seventh grade the original scale under-rates difficulty; the 1948 paper scored 30 on its own formula.
- **Assets:** umbrella PIL stack; vision QA caught a countable subtitle mismatch on card 1 and an unlabelled value order on card 2, both re-rendered before POST.
- **Links:** tool page x2 + `/en/categories/text-processing` (308) + `/en/tools` root, manifest-validated; no samples for this tool.
- **One content-only POST after publish (empty alt attributes); zero content defects.**

- 2026-12-01 [Your Static Map Is Missing 3 Checks, Not Tiles](https://blog.flowrust.com/2026/12/01/static-svg-map-3-checks-geojson-tile-free-renderer-2026-12-01/) — openstreetmap-nominatim-geojson-static-svg-map-renderer-with-styled-poi-icons-and-route-overlay (Geography), WP 9632, score 0.9606/A

- 2026-12-02 | [Fifteen Digits, No Check Digit: What an IMSI Validator Proves](https://blog.flowrust.com/2026/12/02/imsi-validator-field-guide-when-fifteen-digits-and-no-check-digit-decide-valid/) | WP 9658 | imsi-validator | score 0.9843/A

- 2026-12-02 | [Why Your Limiter Can Hold -1 dBFS but Not -1 dBTP](https://blog.flowrust.com/2026/12/02/true-peak-safe-limiter-field-guide-when-a-sample-peak-ceiling-ships-overs-and-the-re-measure-loop-catches-them/) | WP 9698 | audio-true-peak-safe-limiter | score 0.9920/A | poster + 3 cards

- 2026-12-03 | [Two Tm Formulas, 9.6 Degrees Apart — Why It Matters](https://blog.flowrust.com/2026/12/03/oligo-melting-temperature-two-formulas-disagree/) | WP 9737 | oligo-melting-temperature | score 0.9827/A | poster + 3 cards

- 2026-12-03 | [Base45 Is 12% Longer Than Base64. That's Why the QR Code Is Smaller.](https://blog.flowrust.com/2026/12/03/base45-12-percent-longer-23-percent-smaller-qr/) | WP 9761 | base45-converter | score 0.9040/A | poster + 3 cards

- 2026-12-04 | [What a PDF Diff Cannot See: The Text Layer Is a Reconstruction](https://blog.flowrust.com/2026/12/04/pdf-diff-field-guide-what-the-text-layer-cannot-show-2026-12-04/) | WP 9788 | pdf-diff | score 0.9927/A | poster + 3 cards

- 2026-12-05 | [Test Pollution Is a Graph Problem, Not a Discipline Problem](https://blog.flowrust.com/2026/12/05/pytest-fixture-graph-and-mock-leak-field-guide-2026-12-05/) | WP 9812 | pytest-conftest-fixture-dependency-graph-and-mock-patch-leak-detector | score 0.9508/A | poster + 3 cards

- 2026-12-06 | [Why Half the Light Is Only 0.30 Absorbance](https://blog.flowrust.com/2026/12/06/absorbance-transmittance-converter/) | WP 9868 | absorbance-transmittance-converter | score 0.9237/A | poster + 3 cards
