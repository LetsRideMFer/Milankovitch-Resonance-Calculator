# milankovitch_resonance

Derives Earth's Milankovitch cycle periods from fundamental secular
frequencies, and includes a general-purpose statistical tool for testing
whether *any* set of periods shows genuine near-integer resonance
structure -- or just looks like it does.

## Two tools in one package

**1. Frequency-combination calculator.** Reproduces the real climatic
precession and obliquity periods from Earth's precession constant
combined with Laskar's secular (g/s) frequency table:

```python
from milankovitch_resonance import precession_short, precession_long, obliquity_main

precession_short()   # ~19,156 years (known: ~19,000)
precession_long()    # ~23,049 years (known: ~23,000)
obliquity_main()      # ~41,221 years (known: ~41,000)
```

All three trace back to the *same* mechanism: the precession constant
combined with a different secular frequency each time. Three
"separate" cycles turn out to be one mechanism wearing different faces.

**2. Resonance significance tester** -- not specific to Milankovitch
cycles at all. Given any set of named periods, tests whether their
pairwise ratios show more near-integer structure than a properly
range-matched random baseline produces by chance:

```python
from milankovitch_resonance import monte_carlo_significance, G_PERIODS_YEARS, S_PERIODS_YEARS

combined = {**G_PERIODS_YEARS, **S_PERIODS_YEARS}
result = monte_carlo_significance(combined, tolerance_pct=2.0)
# {'observed_hit_rate': 0.145, 'random_mean_hit_rate': 0.140, 'p_value': 0.435}
```

This is the same method used to test claims about Etna eruption
clustering, Neptune-Pluto vs. Laplace resonance tightness, and
earthquake recurrence intervals -- packaged here as a reusable,
general tool rather than a one-off script.

## Key finding

The g/s secular frequency table -- 13 real, independent planetary
perturbation frequencies -- shows **no statistically significant
near-integer resonance structure** (p=0.435 at 2% tolerance, and this
holds across a range of tolerance thresholds; see tests/). This is a
genuine, quantified negative result: there is no hidden numerology in
this data, despite some individual pairs looking suggestively close to
whole-number ratios on casual inspection.

## Installation

```bash
pip install -e .
```

## Sources

- Precession constant (50.29"/yr): IAU 2006/P03 precession model.
- Secular frequencies g1-g9, s1-s4: Laskar, J. et al. (2010), "La2010:
  a new orbital solution for the long-term motion of the Earth,"
  Table 6.
- Known target periods for validation: Berger, A. (1978), "Long-term
  variations of daily insolation and Quaternary climatic changes."

## Limitations

- `obliquity_main()`'s p+s3 combination is reconstructed from the
  general Berger-formalism approach and validated by matching the
  known result -- it is not drawn from a single directly-cited
  formula the way the eccentricity/precession combinations are. See
  code comments for this caveat.
- `monte_carlo_significance()` uses a log-uniform random baseline; this
  is a reasonable default but not the only possible null model.

## License

MIT
