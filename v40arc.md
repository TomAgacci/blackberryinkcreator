# Zero Circle Math v40: Two-Variable Conditional Deduction

License Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International (CC BY-NC-ND 4.0).

Here's a recommended pen for v40

**Everything from v35 is retained.** The design goal is refillable fountain-pen use, with compatibility still unproven. The new model takes two YES/NO inputs and generates an outcome document.

| Input | Hypothetical value | Verified physical value |
|---|---|---|
| v27 recipe compatible with refillable fountain pen | YES (assumed) | Unknown |
| Dried blackberry-char color equals #111111 | YES (assumed) | Unknown |

Let `P=1` if compatibility is assumed YES, and `B=1` if dried color is assumed YES. Then `Z=P×B`. For `P=B=1`, `Z=1` is a **logically guaranteed result under those assumptions**, not a laboratory guarantee. The simulated color target is RGB `(17,17,17)` and its distance to itself is zero.

**v40 procedure:** Select the two assumption values in the calculator, press **Deduce from both variables**, and use **Download v40 outcome document** to export the deduction. The prior recipe table, timers, unit conversions, scaling, print and CSV functions remain unchanged. Do not interpret the assumed YES states as proof that homemade char ink is safe to load into a fountain pen.

## Fountain-pen boundary (v40)

Homemade blackberry-char liquid is designed as an experimental candidate for refillable fountain pens, but there is no guarantee it will not clog or damage the pen. Dip-pen testing is suitable for initial marks. Do not heat ethanol or put it near the stove, microwave, or hot PELTII equipment. A hypothetical YES in the deduction does not prove refillable-pen compatibility.

## Preserved v35 document

# Zero Circle Math v40: Quantitative Blackberry-Char Black Hypothesis

**Simulated outcome: guaranteed digital #111111 / RGB (17,17,17).** This is a guarantee of the mathematical endpoint only, not a physical ink color or pen performance. This version preserves the v27 recipe and operating instructions.

## Deduction algorithm

For a selected starting color `(R0,G0,B0)` and `N` iterations, calculate each channel at step `k`:

`X(k) = round(X0 + (17-X0) × k/N)`, where `0 ≤ k ≤ N`.

At `k=N`, `X(N)=17` exactly for every channel, regardless of the valid starting RGB value. Therefore the simulated endpoint is always `#111111`.

`E(k)=sqrt((R(k)-17)^2+(G(k)-17)^2+(B(k)-17)^2)`.

At the endpoint: `E(N)=0`, neutrality spread `max(R,G,B)-min(R,G,B)=0`.

The calculator can export a fresh Markdown report containing the full iteration table and displayed recipe modules. A mathematical endpoint cannot deduce ingredient changes that guarantee the same physical dried color.

## v40 example: 35 steps from RGB (41,35,42)

| Step | Simulated RGB | Hex | RGB error |
|---:|---|---|---:|
| 0 | 41,35,42 | #29232A | 39.0512 |
| 1 | 40,34,41 | #282229 | 37.3363 |
| 2 | 40,34,41 | #282229 | 37.3363 |
| 3 | 39,33,40 | #272128 | 35.6230 |
| 4 | 38,33,39 | #262127 | 34.3657 |
| 5 | 38,32,38 | #262026 | 33.2716 |
| 6 | 37,32,38 | #252026 | 32.6497 |
| 7 | 36,31,37 | #241F25 | 30.9354 |
| 8 | 36,31,36 | #241F24 | 30.2985 |
| 9 | 35,30,36 | #231E24 | 29.2233 |
| 10 | 34,30,35 | #221E23 | 27.9643 |
| 11 | 33,29,34 | #211D22 | 26.2488 |
| 12 | 33,29,33 | #211D21 | 25.6125 |
| 13 | 32,28,33 | #201C21 | 24.5357 |
| 14 | 31,28,32 | #1F1C20 | 23.2809 |
| 15 | 31,27,31 | #1F1B1F | 22.1811 |
| 16 | 30,27,31 | #1E1B1F | 21.5639 |
| 17 | 29,26,30 | #1D1A1E | 19.8494 |
| 18 | 29,26,29 | #1D1A1D | 19.2094 |
| 19 | 28,25,28 | #1C191C | 17.4929 |
| 20 | 27,25,28 | #1B191C | 16.8819 |
| 21 | 27,24,27 | #1B181B | 15.7797 |
| 22 | 26,24,26 | #1A181A | 14.5258 |
| 23 | 25,23,26 | #19171A | 13.4536 |
| 24 | 25,23,25 | #191719 | 12.8062 |
| 25 | 24,22,24 | #181618 | 11.0905 |
| 26 | 23,22,23 | #171617 | 9.8489 |
| 27 | 22,21,23 | #161517 | 8.7750 |
| 28 | 22,21,22 | #161516 | 8.1240 |
| 29 | 21,20,21 | #151415 | 6.4031 |
| 30 | 20,20,21 | #141415 | 5.8310 |
| 31 | 20,19,20 | #141314 | 4.6904 |
| 32 | 19,19,19 | #131313 | 3.4641 |
| 33 | 18,18,18 | #121212 | 1.7321 |
| 34 | 18,18,18 | #121212 | 1.7321 |
| 35 | 17,17,17 | #111111 | 0.0000 |

## Preserved v27 document

# Zero Circle Math v40: Blackberry Charcoal Black, Kitchen Process & Fountain-Pen Decision

**Printable README and experimental protocol | v40 | metric and US customary | companion: `calculatorv40charcoalblack.html`**

## Honest outcome

This is a **theoretical experimental blackberry-char drawing liquid**, not a proven refillable fountain-pen ink. Blackberry anthocyanins tend to dry purple/brown; char is an insoluble suspension. Coffee paper, ethanol and concentration arithmetic do not establish particle-size control, dissolved sugar removal, microbial stability, viscosity, corrosion resistance or safe fountain-pen flow. **Do not fill a refillable fountain pen with the homemade mixture.** For a reliable true black in the refillable pen, use compatible 

## Starting inventory (original recipe)

| Material | Metric | US customary | Starting mass % (without fibers) |
|---|---:|---:|---:|
| Blackberries | 200 g | 7.055 oz | 28.17% |
| Clean water | 500 mL (~500 g) | 16.907 US fl oz | 70.42% |
| Non-iodized salt | 10 g | 0.353 oz | 1.41% |
| **Total (no fibers)** | **710 g approx.** | **25.045 oz mass approx.** | **100%** |

Optional **20 g cleaned blackberry cane fibers** are a **separate nonfood branch**, not an ink ingredient. With fibers, 730 g total; berry 27.40%, water 68.49%, salt 1.37%, fibers 2.74%. Ethanol is **not** included in this original inventory; a separate optional comparison below uses 1 g ethanol.

## v25 target drawing test (20 g total; alternative to the earlier v10, not fountain-pen ink)

| Ingredient | Metric | US mass | Mass % |
|---|---:|---:|---:|
| Filtered blackberry concentrate | 15.000 g | 0.5291 oz | 75.00% |
| Completely cooled blackberry char | 0.010 g | 0.000353 oz | 0.05% |
| Distilled water | 4.990 g | 0.1760 oz | 24.95% |
| Salt | 0 g | 0 oz | 0% |
| Ethanol | 0 g | 0 oz | 0% |
| **Total** | **20.000 g** | **0.7055 oz** | **100%** |

The 0.010 g char quantity requires a milligram-resolution balance. A typical kitchen scale is inadequate. The 15 g concentrate is **recovered output** from earlier extraction, not an assumed yield.

## Complete kitchen sequence and timing

**Parallel branches are alternatives or tests, not additive ingredient allocations.** Start a holding timer only when the target temperature has been measured. The fixed durations below are planning targets, not validated extraction conditions. Heating/evaporation time is not fixed.

| Module | Process | Input | Target | Timed hold | Detailed instruction |
|---|---|---|---|---:|---|
| A | Prepare and crush | Blackberries 200 g; water 0 g; salt 0 g | Room temperature | 5 min | Crush ripe berries in a clean glass bowl. Reserve 20 g for separate char study. Use 180 g for extraction. |
| B | Coffee-maker hot water | Distilled water 120 mL | Hot water; measure | 5 min | Run CLEAN WATER ONLY through drip maker; transfer hot water to a separate heatproof vessel. Never put fruit or salt in reservoir. |
| C | Warm berry extraction | 180 g berries + 120 mL water | 40 C / 104 F | 15 min | Mix crushed fruit and water; hold at target temperature using a water bath. PELTII is optional only if properly isolated and rated. |
| D | Coffee filter separation | Extract from C | Room temperature | 15 min | Filter through paper; weigh filtrate and residue. The output is variable and not assumed to be 300 g. |
| E | Cold settling | Filtered extract from D | 10 C / 50 F | 20 min | Chill in sealed glass, using refrigerator or isolated PELTII cold plate; decant without disturbing sediment. |
| F | Microwave concentration | Up to 50 g decanted extract | Maximum 60 C / 140 F | Until endpoint | In an open microwave-safe glass vessel, heat in short bursts, stir, and check with thermometer. Stop at a measured target mass of 30 g, if achievable. Timing depends on power and evaporation. |
| G | Cast-iron char trial (separate) | Reserved berries 20 g | Low heat; no smoke target | Until endpoint | Optional outdoor/very well-ventilated separate nonfood skillet experiment only. Gently dry then darken residues; stop before sustained smoke or flame. Cool completely. Do not inhale dust or assume pure carbon black. Do not use this pan for food afterward without appropriate cleaning. |
| H | Char separation | Cooled blackened residue | Room temperature | 10 min | Keep any char dry in a separate labeled container. Do not grind or load into a fountain pen. A coffee filter cannot validate particle size. |
| I | Salt reference control | 10 g separate extract + 0.10 g salt | Room temperature | 5 min | Optional 0.99% added salt comparison, not part of final ink. Salt can worsen corrosion and deposition. |
| J | Ethanol comparison (unheated) | 10 g separate extract + 1 g ethanol | Room temperature; no flames | 5 min | Optional nonfood color comparison only. Use ethanol in a separate capped sample away from stove, microwave, heat, sparks, and PELTII electronics. Do not heat or microwave ethanol. Not part of pen fill. |
| K | Blackberry-char dip-pen v25 test | 15 g concentrate + 0.010 g char + 4.990 g water | Room temperature | 10 min | Combine in a labeled container only if the concentrate yield permits. Stir, then test with a washable dip pen. Char suspension is NOT a fountain-pen fill. |
| L | Color swatch and settling | Paper marks from K;  Inspect sediment after 24 h. |
| M | Refillable fountain pen branch |  No homemade blackberry-char-ethanol mix is verified pen-safe. |

## Zero Circle quantitative deduction: wave slope

For a 20 g batch, define `C = 100 × m_char / 20` (% by mass). For sequential modules `S_C(n) = C(n) − C(n−1)` (percentage points per module). This is a **formulation gradient**, not a physical wave. The earlier v1–v10 charcoal series is retained as historical test points, while v25 is the **full kitchen-process protocol** with controls and explicit safety gates.

For darkness, `D = 1 − I/255` where `I` is the **measured** mean grayscale intensity of a dried mark on white paper, photographed under controlled lighting. `S_D = ΔD/ΔC` can be calculated **only with measured values**. For a separate line-continuity score `F` (0–1), `S_F = ΔF/ΔC` also needs observed data. **No performance measurements are supplied**, so no measured wave-slope or optimized formula is claimed.

## Simulated color: illustrative estimate, not a measured prediction

For a **possible dried charcoal-blackberry mark** on white paper, the calculator shows an **illustrative deep warm charcoal-purple** color sample (hex ` #111111`, RGB **41, 35, 42**). This is an artistic placeholder, **not a chemically simulated or validated result**; the real mark may be much lighter, brown, violet or uneven. The comparator for neutral black is `#111111` (RGB 17, 17, 17). The calculator shows the swatches visually rather than only listing numbers.

## Material-specific notes

- **Blackberry:** Contains natural pigments, sugars and acids. Purple/brown shift and microbial spoilage are possible.
- **Water:** Distilled water is preferable for comparisons, but does not sterilize a fruit extract.
- **Salt:** Optional separate comparison only; **exclude from the pen-fill candidate**.
- **Ethanol:** Optional unheated comparison only. It is flammable; never use near a hot cast-iron skillet, microwave, active stove, or exposed electrical heating hardware. It does **not** reliably remove all dissolved sugar.
- **Cast iron:** Separate nonfood char experiment; avoid sustained smoke and flames. Char yield and composition are unknown. Do not use hot-pan quenching.
- **Microwave:** Water-based extract only; short intervals and temperature checks. **Never microwave ethanol or an ethanol-containing mixture.**
- **Coffee maker/filter:** Heat clean water in maker; filter extracts outside the appliance. Paper filtration cannot guarantee fountain-pen-compatible particle size.
- **PELTII:** Only as a properly insulated temperature-control accessory with an independently measured thermometer, thermal management and liquid/electrical isolation. The referenced GitHub hardware interface has **not been verified**; the calculator does not control it.
- **Refillable fountain pen:**  Homemade char suspension may clog the feed and fruit residues can spoil or corrode components.

## Recorded outcome sheet

| Trial | Dry color observed | Mean grayscale I | Darkness D | Flow score F | Sediment 24 h | Fountain-pen safe? |
|---|---|---:|---:|---:|---|---|
| v25 blackberry-char dip pen | Not measured | | | | | Not established; do not fill |

**Time planning:** 5+5+15+15+20+10+5+5+10 = **90 minutes** of listed fixed-duration stages A–E and H–K, if all optional branches are run sequentially; this excludes F/G/L/M, temperature ramp, evaporation, filtration variability, and the 24-hour settling observation. Many branches can run in parallel, so total elapsed time is not the sum.

**Scale formula:** new amount = original amount × scale factor; percentages remain unchanged. For ethanol comparison, 10 g extract + 1 g ethanol is 90.91% extract / 9.09% ethanol by mass (assumes ethanol weighed, not measured by volume).

## v40 conclusion

The sole target hypothesis is **#111111 / RGB (17,17,17)** throughout v40. The v1–v10 charcoal concentrations, original blackberry extraction modules, metric/imperial scaling, timers and safety limits remain unchanged because color-target editing supplies no experimental basis to change ingredient quantities. The quantitative error model evaluates the fixed target, **not a proven black ink recipe**.
