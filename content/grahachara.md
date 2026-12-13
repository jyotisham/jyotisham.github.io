---
title: grahachAra — compact ephemeris kernels
---

[grahachAra](https://github.com/jyotisham/grahachAra) is a Python package
holding compact planetary ephemeris kernels and the tools to build them.
It is the ephemeris-data backend of [Jyotisha Python
tools](https://jyotisham.github.io/jyotisha-py/): jyotisha's backend tiers
(JPL DE430 for the modern range, then a slimmed DE441 kernel, then
astropy's built-in ephemeris as fallback) read these kernels for dates
outside DE430's ~1550–2650 coverage, giving accurate positions over the
full ~13200 BCE to 17191 CE span of DE441.

## What it is

- **Kernels**: slimmed/packed extractions of JPL DE-series ephemerides
  containing only Sun, Earth, Moon and Mercury…Saturn — the bodies
  jyotisha needs. Uranus, Neptune, Pluto and satellite segments are dropped.
- **Packed format**: heliocentric planet/Earth series and a geocentric
  Moon series (small coefficients, in the spirit of the Swiss
  Ephemeris `.se1` files), stored as per-column variable-width quantized
  integers. DE430 packs from 120 MB to 14.5 MB at ≤0.006″ fidelity;
  DE441 from 3.3 GB to ~0.4 GB.
- **Builders** (`grahachara-fetch-de441`, `grahachara-build-packed`,
  `grahachara-slim-spk`): download a JPL kernel once, slim/pack it, and
  install it locally for jyotisha to discover. Kernel data itself is not
  stored in the repository.

## Links

- Repository: [github.com/jyotisham/grahachAra](https://github.com/jyotisham/grahachAra)
- Used by: [Jyotisha Python tools](https://jyotisham.github.io/jyotisha-py/)
  (see its ephemeris backend, adopted to resolve the Swiss Ephemeris
  AGPL licensing incompatibility, jyotisham/jyotisha#218)

## Quick start

```bash
pip install git+https://github.com/jyotisham/grahachAra
grahachara-fetch-de441 --packed-helio   # builds ~/.cache/jyotisha/de441_helio_packed.npz
```
