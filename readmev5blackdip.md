# Zero Circle Math v5: Blackberry + Salt Parallel Mixtures

License Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International (CC BY-NC-ND 4.0).

Here's a recommended pen for v10

https://link.amazon/B0j4VHXQb

**Purpose:** experimental dark blackberry drawing liquid, using only blackberry, salt and water. Heat/cooling and filtration are processes, not added ingredients. **Not a verified fountain-pen ink.**

## Fountain pen compatibility

A refillable fountain pen must **not** be filled with these homemade mixtures. Salt can corrode metal parts; blackberry sugars, acids, microbes and fine particles can clog or damage the feed. Coffee filtration does not remove dissolved sugars or sterilize the extract. Use a washable **dip pen** for the experiments. A neutral black, refillable fountain-pen result is not established; use a commercial fountain-pen-compatible black ink for the original black artwork.

## Zero Circle structure

The following is a **parallel test matrix**, not 15 successive additions to the same vessel. Each module has its own fresh ingredients; do not add all rows together. For a scaled run, multiply every ingredient by the scale factor. Water mass is approximated as 1 g per mL.

| Module | Circle | Blackberries | Water | Salt | Berry % | Water % | Salt % | °C / °F | Hold | Method |
|---|---|---:|---:|---:|---:|---:|---:|---|---|---|
| Z0 | Base | 40 g | 80 mL | 0 g | 33.33% | 66.67% | 0.00% | 40 / 104 | 10 min | Crush, warm, filter |
| P1A | Circle 1 | 10 g | 20 mL | 0 g | 33.33% | 66.67% | 0.00% | 10 / 50 | 15 min | Cold control |
| P1B | Circle 1 | 10 g | 20 mL | 0.1 g | 33.22% | 66.45% | 0.33% | 40 / 104 | 10 min | Low salt |
| P2A | Circle 2 | 10 g | 20 mL | 0 g | 33.33% | 66.67% | 0.00% | 5 / 41 | 15 min | Cold no salt |
| P2B | Circle 2 | 10 g | 20 mL | 0.05 g | 33.28% | 66.56% | 0.17% | 25 / 77 | 15 min | Trace salt |
| P2C | Circle 2 | 10 g | 20 mL | 0.1 g | 33.22% | 66.45% | 0.33% | 40 / 104 | 10 min | Warm salt |
| P2D | Circle 2 | 10 g | 20 mL | 0.2 g | 33.11% | 66.23% | 0.66% | 50 / 122 | 10 min | High salt |
| P3A | Circle 3 | 5 g | 10 mL | 0 g | 33.33% | 66.67% | 0.00% | 5 / 41 | 10 min | Control |
| P3B | Circle 3 | 5 g | 10 mL | 0.025 g | 33.28% | 66.56% | 0.17% | 10 / 50 | 10 min | Salt branch |
| P3C | Circle 3 | 5 g | 10 mL | 0.05 g | 33.22% | 66.45% | 0.33% | 20 / 68 | 10 min | Salt branch |
| P3D | Circle 3 | 5 g | 10 mL | 0.075 g | 33.17% | 66.33% | 0.50% | 25 / 77 | 10 min | Salt branch |
| P3E | Circle 3 | 5 g | 10 mL | 0.1 g | 33.11% | 66.23% | 0.66% | 30 / 86 | 15 min | Salt branch |
| P3F | Circle 3 | 5 g | 10 mL | 0.125 g | 33.06% | 66.12% | 0.83% | 35 / 95 | 15 min | Salt branch |
| P3G | Circle 3 | 5 g | 10 mL | 0.15 g | 33.00% | 66.01% | 0.99% | 40 / 104 | 15 min | Salt branch |
| P3H | Circle 3 | 5 g | 10 mL | 0.2 g | 32.89% | 65.79% | 1.32% | 50 / 122 | 15 min | Salt branch |

## Procedure for each independent module

1. Weigh ripe blackberries, clean water, and non-iodized salt according to its row.
2. Crush berries in a clean glass vessel; add water and dissolve the measured salt.
3. Bring the mixture to the indicated temperature with a suitable water bath or carefully monitored heating. Start the hold timer **after** reaching the target.
4. Cool to room temperature and pass through a coffee filter, then a finer filter if available.
5. Test with a dip pen on white paper. Record wet color, dried color, sediment and feathering. Do **not** fill a refillable fountain pen.
6. Discard used samples promptly. Do not rely on salt as a preservative.

## Zero Circle calculation

For each module, let `m = blackberry_g + water_mL + salt_g` (approximate grams). `berry% = 100 × blackberry_g / m`, likewise for water and salt. Each circle doubles the number of independent tests: 1, 2, 4, 8.

To avoid misrepresenting conservation of mass, the Zero Circle accumulator is a **data record**, not a claim that the same material can be reused in all branches: `Z(n) = union of measured outputs from circle n`.

## Color and pen test record

| Module | Wet color | Dry color | 24-hour color | Sediment | Paper feathering |
|---|---|---|---|---|---|
| | | | | | |

## Equipment notes

- Brew **plain water only** in a drip coffee maker; steep fruit outside the machine.
- Microwave only in microwave-safe open vessels, checking temperature frequently.
- Keep saltwater isolated from PELTII electronics; no direct electrical control is implemented.
- Salt, temperature cycling and concentration cannot guarantee a nonpurple neutral-black color.
- Use the companion `calculatorv5.html` for timers, scaling, metric/US units, printing and CSV export.
