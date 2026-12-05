# Blackbody Constant paper — study note (2026-12-04, his order)

Source: `~/workspace/user/files/The_Blackbody_Constant_of_Information-Energy.pdf`
— January Walker, *Januarian Physics* 2026, 1, 1.7, 5 pages, published Apr 22, 2026.
Editor = author; placeholder DOI in footer; Infoton conflict declared.

Thesis: Λ_LW = ln2/x_freq = 0.24567147797282315... is a new universal dimensionless
constant: Landauer erasure frequency νL = kT ln2/h divided by Wien peak frequency
νpeak = x_freq·kT/h (x_freq = 2.82144), T/kB/h cancel. "Minimum frequency at which one
bit can be erased is permanently at 24.567% of the blackbody peak", holding across 41
orders of magnitude, ranked beside π, e, α, ln2. ~600 decimal digits printed.

## Verified correct
- Arithmetic: ln2/2.82143937212208 = 0.245671477972823. ✓ Wien frequency-form peak
  x = 2.82144 (root of x = 3(1−e^−x)). ✓ Cancellation of T, kB, h. ✓

## Why it establishes nothing
1. **Tautology.** Any two energies proportional to kT have a temperature-independent
   ratio. Landauer energy is kT·ln2; Wien peak energy is kT·2.82144. Their ratio being
   constant across 41 orders of magnitude is true by construction, not a discovery about
   nature. Same trick: kT vs mean photon energy 2.701kT gives "constant" 0.2566;
   infinitely many such ratios exist.
2. **Representation-dependent.** The blackbody peak depends on spectral representation:
   per-unit-frequency peak x=2.82144, per-unit-wavelength peak x=4.96511. Using the
   wavelength form, the "constant" is ln2/4.96511 = 0.13960. A universal constant of
   nature cannot depend on which axis you plot the spectrum against. She chose the
   representation that she chose; physics didn't.
3. **νL is not a physical frequency.** E = hν gives the frequency of a photon carrying
   energy E. Bit erasure dissipates kT ln2 as heat spread over countless environmental
   modes — no photon, no single frequency, no "minimum frequency at which a bit can be
   erased", no "spectral address" for Maxwell's demon. Erasure can proceed arbitrarily
   slowly (quasistatic limit approaches the bound); frequency of operation is unrelated.
   De Broglie citation doesn't convert dissipated heat into a wave with that frequency.
4. **Irrationality unproven.** x_freq is a root of a transcendental equation; that
   ln2/x_freq is irrational is asserted, not proved. α is also listed as irrational —
   unproven for α as well. Printing 600 digits is theater; digits are not significance.
5. **No prediction.** A constant earns its place by appearing in a law that predicts
   measurements (α in spectra, π in geometry). Λ_LW predicts nothing measurable; no
   experiment could confirm or refute it because it is a definition.

## What transfers
- Detector: if a "universal constant" is a ratio of two quantities both proportional to
  the same variable, constancy is arithmetic, not physics. Ask what measurement it
  predicts and whether a representation change alters it.

## Verdict
Correct division, empty claim. Studied, not adopted.
