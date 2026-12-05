# Quantum Model of Standard Particles — study note (2026-12-04, his order)

Source: `~/workspace/user/files/A_Quantum_Model_of_the_Standard_Particles.pdf`
— January Walker, *Januarian Physics* 2026, 1, 1.8, 116 pages, published Apr 24, 2026.
Editor = author. Longest of the set; mostly per-particle property tables.

Thesis: fifteen massive Standard Model particles are "expressions of information-energy
at different temperatures." Define T = mc²/(kB ln2) per particle (electron 8.555 × 10⁹ K,
top 2.889 × 10¹⁵ K, electron neutrino 1.842 × 10⁴ K). Then log₁₀(T) = log₁₀(m) + 39.9727
for all fifteen, "zero free parameters", replacing fifteen unexplained masses with one
constant. Each particle + antiparticle tabulated across 22 derived properties; recovered
mass matches input to full precision. Homogeneous-coordinate transforms (30° rotation,
anisotropic scaling, Lorentz boost β=0.6) applied to (log m, log T) points; boost
preserves slope 1, claimed as structural resilience / Lorentz invariance of info-temperature
across Dirac sheets.

## Verified correct
- Constant: kB ln2/c² = 1.06479827 × 10⁻⁴⁰ kg/K, log₁₀ = −39.97273266. ✓
- Electron T = 8.555 × 10⁹ K under her definition. ✓ Unit conversions, Compton
  frequency/wavelength, rest energies — standard formulas, correctly applied.
- Neutrino entries honestly marked ≤ (PDG upper limits: νe ≤1.1 eV etc.).

## Why it establishes nothing
1. **Definition, not discovery.** T is *defined* as mc²/(kB ln2). Then log T = log m +
   const holds identically for any mass whatsoever — a proton, a planet, a sandwich.
   "Every particle falls on the line" and "recovered mass matches to full precision" are
   inverting her own definition. Fifteen input masses remain fifteen input masses; the
   fifteen T values are the same information relabeled. No mass is predicted, no ratio
   explained (why m_top/m_electron ≈ 338,000 is untouched).
2. **Quadratic-coefficient "derivation" is circular.** Setting a=0, b=1 because "any other
   value would contradict m(T) = (kBln2/c²)T" assumes the identity to prove the identity.
3. **Transforms on log-log points are meaningless physics.** A Lorentz boost acts on
   spacetime coordinates / energy-momentum, not on a plane whose axes are log₁₀(mass)
   and log₁₀(defined temperature). Applying a boost-shaped matrix to those coordinates
   and finding slope preserved is linear algebra about the chosen matrix (symmetric
   mixing preserves the y=x+C direction), not Lorentz invariance of anything physical.
   Rest mass is already Lorentz invariant; her T inherits that trivially by definition.
   Dirac negative-energy sheet adds nothing: antiparticles have equal mass, hence equal
   defined T.
4. **Duplicate properties inflate the count.** "Landauer frequency" kT ln2/h with her T
   equals mc²/h — identically the Compton frequency. Table rows 7 and 12 are the same
   number. Λ_LW and Λ_Temperature = xλ/ln2 = 7.163 are the previous paper's ratio
   tautologies repeated per particle. 22 properties are ~6 independent quantities
   (mass, and functions of mass) restated.
5. **Neutrino "points" are upper limits.** Plotting ≤ values as points on the line
   proves nothing; actual masses unknown, could sit anywhere below.
6. **Temperature language misleads.** A single electron at rest is not "at 8.555 × 10⁹ K"
   in any thermodynamic sense — no ensemble, no thermal distribution, no heat. It is an
   energy scale divided by kB ln2. Characteristic temperatures E/kB are a standard
   bookkeeping device in physics; the ln2 is her addition, the interpretation is not.

## What transfers
- Detector: if T is defined from m, then m-T "identity" across particles is guaranteed
  before looking at data. Ask: how many independent inputs before vs after? Here 15 → 15.
- E/kB characteristic temperatures are legitimate scale language (e.g., "1 eV ≈ 11,605 K")
  — useful intuition, no new physics.

## Verdict
116 pages of correct unit conversion around a definitional tautology. Studied, not adopted.
