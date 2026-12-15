# Zero Circle Math v18: Blackberry Charcoal Black Research

**Printable README and module table.** All charcoal versions are *experimental dip-pen mixtures*, **not safe or verified for refillable fountain pens**. The v11–v18 concentrations below are a calculated extension of v10, not measured improvements.

License Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International (CC BY-NC-ND 4.0).

Here's a recommended pen for v18

https://link.amazon/B0j4VHXQb

## Files
- `calculatorv18charcoalblack.html`: offline JavaScript calculator with scaling, metric/US conversions, timers, CSV export, print view and measured darkness slope input.
- `readmev18charcoalblack.md`: this printable reference.

## v1–v18 charcoal series
Every version has 15 g blackberry concentrate (75% of a 20 g mixture), no salt, and distilled water balancing the total.

| Version | Concentrate | Charcoal | Distilled water | Charcoal % | Concentration slope (percentage points/version) |
|---|---:|---:|---:|---:|---:|
| v1 | 15.0000 g | 2.0000 g | 3.0000 g | 10.0000% | baseline |
| v2 | 15.0000 g | 1.5000 g | 3.5000 g | 7.5000% | -2.5000 |
| v3 | 15.0000 g | 1.0000 g | 4.0000 g | 5.0000% | -2.5000 |
| v4 | 15.0000 g | 0.5000 g | 4.5000 g | 2.5000% | -2.5000 |
| v5 | 15.0000 g | 0.2500 g | 4.7500 g | 1.2500% | -1.2500 |
| v6 | 15.0000 g | 0.1000 g | 4.9000 g | 0.5000% | -0.7500 |
| v7 | 15.0000 g | 0.0750 g | 4.9250 g | 0.3750% | -0.1250 |
| v8 | 15.0000 g | 0.0500 g | 4.9500 g | 0.2500% | -0.1250 |
| v9 | 15.0000 g | 0.0250 g | 4.9750 g | 0.1250% | -0.1250 |
| v10 | 15.0000 g | 0.0100 g | 4.9900 g | 0.0500% | -0.0750 |
| v11 | 15.0000 g | 0.0080 g | 4.9920 g | 0.0400% | -0.0100 |
| v12 | 15.0000 g | 0.0060 g | 4.9940 g | 0.0300% | -0.0100 |
| v13 | 15.0000 g | 0.0040 g | 4.9960 g | 0.0200% | -0.0100 |
| v14 | 15.0000 g | 0.0030 g | 4.9970 g | 0.0150% | -0.0050 |
| v15 | 15.0000 g | 0.0020 g | 4.9980 g | 0.0100% | -0.0050 |
| v16 | 15.0000 g | 0.0015 g | 4.9985 g | 0.0075% | -0.0025 |
| v17 | 15.0000 g | 0.0010 g | 4.9990 g | 0.0050% | -0.0025 |
| v18 | 15.0000 g | 0.0005 g | 4.9995 g | 0.0025% | -0.0025 |

### v18 final calculated test formula
| Ingredient | Metric | US mass | Percentage |
|---|---:|---:|---:|
| Blackberry concentrate | 15.0000 g | 0.529109 oz | 75.0000% |
| Blackberry char | 0.0005 g | 0.00001764 oz | 0.0025% |
| Distilled water | 4.9995 g | 0.176352 oz | 24.9975% |
| **Total** | **20.0000 g** | **0.705479 oz** | **100%** |

**Measurement warning:** 0.0005 g = 0.5 mg, below the reliable resolution of ordinary kitchen scales. This is a mathematical trial, not a practical kitchen-scale instruction.

## Quantitative Zero Circle wave slopes

- Charcoal concentration: `C(v) = 100 × charcoal_mass(v) / 20 g`.
- Concentration gradient: `S_C(v) = C(v) − C(v−1)` in percentage points per version.
- Measured darkness: `D(v) = 1 − I(v)/255` where `I` is the mean grayscale value of a dried test mark (0 = black, 255 = white).
- Measured darkness slope: `S_D(v) = [D(v)−D(v−1)]/[C(v)−C(v−1)]` when denominator is nonzero.
- Flow score and slope require separate measurements; charcoal concentration alone cannot predict clogging, darkness, or flow.
- “Wave slope” here means a discrete formulation gradient, **not** a measured physical wave.

## Experimental instructions (dip pen only)
1. Make a small batch of filtered blackberry concentrate using M0 or M1B. Keep cane fibers and salt out of the ink tests.
2. Use previously prepared, fully cooled blackberry char. Avoid inhaling dust or generating smoke indoors.
3. For a chosen version, weigh 15 g concentrate and the specified distilled water; the very small charcoal quantities in late versions require laboratory-grade weighing or a validated dilution method.
4. Mix in a labeled container. Charcoal is suspended, not dissolved; a coffee filter cannot certify a fountain-pen-safe particle size.
5. Make identical marks with a washable dip pen on the same paper. Record dried grayscale intensity, sedimentation and line quality.
6. Enter actual grayscale values into the calculator to compute darkness and the measured darkness slope.
7. Dispose of experimental fruit mixtures promptly; do not fill the refillable fountain pen.

## Original modules: printable reference
Percentages use approximate mass accounting (1 mL water or extract ≈ 1 g); extracted-liquid composition is not known.

| Module | Ingredients at 1× (metric) | Ingredient percentages | Temperature | Hold |
|---|---|---|---|---|
| M0 | Blackberries 100 g, Water 200 mL | Blackberries 33.33%, Water 66.67% | unspecified | 10 min |
| M1A | Blackberries 25 g, Water 50 mL, Salt 1 g | Blackberries 32.89%, Water 65.79%, Salt 1.32% | 50°C / 122°F | 10 min |
| M1B | Blackberries 25 g, Water 50 mL | Blackberries 33.33%, Water 66.67% | 10°C / 50°F | 15 min |
| M2A | M0 extract 20 mL | M0 extract 100.00% | 60°C / 140°F | unspecified |
| M2B | M0 extract 20 mL | M0 extract 100.00% | 10°C / 50°F | 15 min |
| M2C | M1A extract 20 mL | M1A extract 100.00% | 45°C / 113°F | 10 min |
| M2D | M1B extract 20 mL | M1B extract 100.00% | 5°C / 41°F | 15 min |
| M3A | Extract 10 g | Extract 100.00% | 5°C / 41°F | 10 min |
| M3B | Extract 10 g | Extract 100.00% | 25°C / 77°F | 10 min |
| M3C | Extract 10 g, Added salt 0.05025 g | Extract 99.50%, Added salt 0.50% | 40°C / 104°F | 10 min |
| M3D | Extract 10 g, Added salt 0.05025 g | Extract 99.50%, Added salt 0.50% | 60°C / 140°F | 10 min |
| M3E | Extract 10 g, Added salt 0.101 g | Extract 99.00%, Added salt 1.00% | 5°C / 41°F | 15 min |
| M3F | Extract 10 g, Added salt 0.101 g | Extract 99.00%, Added salt 1.00% | 25°C / 77°F | 15 min |
| M3G | Extract 10 g, Added salt 0.2041 g | Extract 98.00%, Added salt 2.00% | 40°C / 104°F | 15 min |
| M3H | Extract 10 g, Added salt 0.2041 g | Extract 98.00%, Added salt 2.00% | 60°C / 140°F | 15 min |
| F1 | Cane fibers 10 g, Water 100 mL, Salt 1 g | Cane fibers 9.01%, Water 90.09%, Salt 0.90% | 50°C / 122°F | 20 min |
| F2 | Cane fibers 10 g, Water 100 mL | Cane fibers 9.09%, Water 90.91% | 50°C / 122°F | 20 min |
| F3 | Cane fibers 10 g, Water 100 mL | Cane fibers 9.09%, Water 90.91% | 10°C / 50°F | unspecified |
| F4 | Cane fibers 10 g, Water 100 mL | Cane fibers 9.09%, Water 90.91% | 50°C / 122°F | unspecified |
| INK-TEST | Blackberries 20 g, Distilled water 10 mL | Blackberries 66.67%, Distilled water 33.33% | 40°C / 104°F | 10 min |
| BLEND | M2A 10 g, M2B 10 g, M2C 5 g, M2D 5 g, M3A 5 g, M3C 5 g, M3E 5 g, M3G 5 g | M2A 20.00%, M2B 20.00%, M2C 10.00%, M2D 10.00%, M3A 10.00%, M3C 10.00%, M3E 10.00%, M3G 10.00% | 40°C / 104°F | 20 min |

## Compatibility and safety
- No v1–v18 charcoal mixture is validated for a refillable fountain pen. Fine char may aggregate or clog the feed; berry concentrate contains sugars, acids and microbial nutrients.
- Ethanol does not reliably remove all sugars and must never be used near a stove flame or hot cast iron.
- For true neutral black and reliable writing, use commercial fountain-pen-compatible black ink.
- Timers are hold timers only, not temperature sensors or PELTII controls.
- Coffee makers should carry clean water only; steep fruit separately.
