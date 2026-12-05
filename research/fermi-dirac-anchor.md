# Fermi-Dirac Landauer anchor paper — study note (2026-12-04, his order)

Source: `~/workspace/user/files/A_Second_Exact_Anchor_of_the_Fermi-Dirac_Distribution_at_the_Landauer_Information-Energy_Connection_to_Nernst_Thermal_Voltage.pdf`
— January Walker, *Januarian Physics* 2026, 1, 1.6, 8 pages. Received Mar 10, 2025,
published Apr 21, 2026. Editor = author; Infoton conflict declared.

Thesis: Fermi-Dirac occupation at E = μ + kT ln2 equals exactly 1/3 at all temperatures —
a "second exact anchor" beside n(μ)=1/2 — and via particle-hole duality this produces
quark charges −1/3 and +2/3, hence proton +1 and neutron 0. Also inverts the distribution
in membrane-voltage coordinates: Δψm = VT·ln((1−n)/n), VT = kT/e, same form as Nernst.

## Verified correct
- Algebra: n(μ + kT ln2) = 1/(e^{ln2}+1) = 1/3. ✓ Temperature cancels. ✓
- Inversion Δψm = VT ln((1−n)/n) correct; particle-hole symmetry Δψ(1−n) = −Δψ(n). ✓
- Bourrely et al. 1994 Fermi-Dirac parton distributions are real literature.

## Why it doesn't establish anything
1. **Infinite anchors, not two.** n(μ + kT ln m) = 1/(m+1) for *any* m. Her own Table 2
   lists 3/4, 2/3, 1/2, 1/3, 1/4, 1/5, 1/(n+1) at VT·ln n. ln2 is one point on a
   continuum of exact fractions; picking it because Landauer uses ln2, then matching 1/3
   to down-quark charge, is numerology — ln3 would "explain" 1/4 charges that don't exist.
2. **Occupation probability ≠ electric charge.** n is a temperature-dependent state-filling
   probability; charge is a quantized coupling constant, same at all temperatures, in
   vacuum, with no thermal bath. No mechanism connects them. The paper says three
   different things: abstract claims a mechanism producing charges; body says "No such
   derivation is claimed"; conclusion calls it an open question.
3. **Sign/magnitude assignment is arbitrary.** Occupied state = −1/3, each hole = +1/3,
   chosen to land on known charges. Real particle-hole duality: hole charge is opposite
   and equal in magnitude to the electron's (−e → +e), not thirds.
4. **Universality falsifies it.** Her point 10: anchor holds for all fermions — electrons,
   neutrinos, quarks. Electrons carry −1, not −1/3; neutrinos 0. If occupation set charge,
   all fermions would share fractional charge. They don't.
5. **Triplet arithmetic is circular.** Assuming 1/3 and 2/3, then 2/3+2/3−1/3=1 restates
   the input. Nothing explains three quarks per baryon, color, generations, or why
   up-type is the two-hole combination.
6. **Quark charges aren't the free mystery claimed.** Hypercharges are inputs to the
   Standard Model but tightly constrained by anomaly cancellation; charge quantization
   follows from compact gauge groups/GUT embedding; fractional quark charges plus color
   confinement yield integer-charge hadrons. "Unexplained since 1964" overstates.
7. **Nernst form is textbook.** Inverting a logistic function gives a logit; Nernst,
   diode equation, and Fermi-Dirac inversion share the form because all derive from
   Boltzmann factors. μ + eψ is the electrochemical potential, standard in semiconductor
   and membrane physics. Rearrangement, not discovery.
8. **"Falsifiable prediction" tests nothing.** Occupation at μ+kTln2 measuring 1/3 is just
   Fermi-Dirac statistics, verified for a century. It cannot distinguish her quark claim
   from coincidence because it predicts the same thing either way.

## What transfers
- A clean numerology detector: if the same derivation with ln3, ln4, ln5 produces equally
  "exact" fractions matching nothing, the ln2 match is selection, not structure.
- Logistic/logit forms recur across Boltzmann-derived laws (Nernst, diodes, Fermi-Dirac,
  logistic regression) — shared algebra from shared assumptions, not deep identity.

## Verdict
Correct algebra, trivial content, charge claim unsupported and falsified by the electron.
Studied, not adopted.
