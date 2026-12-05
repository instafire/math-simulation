# Landauer Wall paper — study note (2026-12-04, his order)

Source: `~/workspace/user/files/The_Landauer_Wall_Thermodynamic_Limits_on_Quantum_and_Nuclear_Systems.pdf`
— "The Landauer Wall: Thermodynamic Limits on Quantum and Nuclear Systems", January Walker,
*Januarian Physics* 2026, 1, 1.4, 18 pages. Received Feb 26, published Mar 1, 2026.
Editor = author; footer DOI is an unfilled template placeholder (10.3390/xxxxx).
Company conflict declared (Infoton).

Thesis: ITER-class fusion is thermodynamically impossible. Two paths: (1) Landauer —
suppressing multi-scale plasma turbulence needs 10²⁴ ops/s, each bit at plasma temperature
1.5 × 10⁸ K costs kT ln2 = 1.435 × 10⁻¹⁵ J, so control floor = 1,435 MW > 500 MW output
(ℳ ≥ 1, "uncontrollable"); electron scale 10²⁷ ops/s → 1,435 GW. (2) Larmor — infoton
mass m = kT ln2/c² = 1.596 × 10⁻³² kg at ITER temperature, thermal velocity c/√ln2 =
1.201c, charge zero so gyroradius ρ = ∞: magnetic confinement cannot confine information.
Plus Q=10 wall-plug critique and a Semmelweis precedence section.

## Verified correct / sound
- Landauer arithmetic: k_B × 1.5 × 10⁸ × ln2 = 1.435 × 10⁻¹⁵ J/bit. ✓
- Multi-scale gyrokinetic simulation is genuinely at the edge of capability (Howard et al.
  2014 cross-scale coupling; Wilson et al. 2019 — both real). Real-time full simulation
  is impossible. True, and known.
- Q_sci vs wall-plug Q distinction is real (Krivit 2017, Jassby 2018, his refs 38/40):
  ITER Q=10 is plasma gain, no turbine, facility draws ~300 MW steady (peaks higher),
  DEMO ~2051 on EUROfusion roadmap. JET Q=0.67 (1997) is the tokamak record (paper omits
  NIF's inertial target gain >1 in 2022).
- Fission control Landauer cost negligible (ℳ ~10⁻²⁵) — correct, the honest result.

## Fatal flaws
1. **Wrong reservoir.** Landauer's T is the temperature of the reservoir coupled to the
   computer. ITER's control computers run at ~300 K and pay 2.87 × 10⁻²¹ J/bit. His
   rebuttal — "the plasma computes its own dynamics" — redefines turbulence dissipation
   as bit erasure. Plasma energy loss is already fully counted in the transport/radiation
   power balance; there is no extra 1,435 MW information cost on top. Direct falsification:
   ITER stored thermal energy ~350 MJ with design confinement ~3.7 s (loss ~95 MW). If the
   plasma really dissipated his electron-scale floor of 1,435 GW, stored energy would last
   0.24 ms. Observed confinement refutes the model, not the reactor.
2. **Strawman control requirement.** Nobody controls a tokamak by simulating every eddy in
   real time. ITER's plasma control system uses magnetic diagnostics, shape/position
   feedback, ELM pacing, disruption mitigation — kHz loops on reduced models. Confinement
   is passive: field geometry plus H-mode pedestal. Demanding 10²⁴ ops/s and declaring
   impossibility proves only that the invented requirement is impossible — same logic
   "proves" aircraft impossible because simulating every air molecule exceeds compute.
3. **Ops = bit erasures conflation.** Landauer bounds erasure of a bit, not each
   floating-point operation. Stacked on the wrong temperature, two errors compound.
4. **1.201c is a reductio presented as a discovery.** Classical equipartition √(kT/m)
   applied to mass-equivalent m = kT ln2/c² gives superluminal thermal velocity. That
   falsifies treating a bit as a gas particle; it does not reveal relativistic information
   particles. "Reaches the wall before light" is false — nothing propagates faster than c;
   the 1.2c is the broken formula announcing itself.
5. **Infinite gyroradius is trivial.** Any neutral entity — neutron, photon, neutrino —
   has ρ = ∞. Magnetic confinement confines the charged plasma whose pressure and current
   profiles determine stability. "Information cannot be confined" is a category error;
   information reaching the wall is called diagnostics and destabilizes nothing.
6. **Internal inconsistency.** Table 1 lists ITER control bit rate 10¹³–10¹⁵/s. At his own
   rate and his own plasma-temperature cost, Landauer power = 0.014–1.4 W. The "wall"
   appears only after inflating the requirement to full multi-scale simulation.
7. **Semmelweis framing.** Author casts himself as Semmelweis, hopes vindication comes
   faster than "twenty years and his death." The multiplication went unperformed for six
   decades because it is not a valid cost, not because of a knowledge silo. Persecution
   narrative pre-loaded before any review.

## What transfers / worth keeping
- The Q_sci vs engineering-Q distinction, and that multi-scale turbulence simulation is a
  genuine computational frontier — both real, both documented better by his own refs.
- A clean falsification test to reuse: if a claimed irreducible dissipation exceeds the
  system's measured total dissipation, the model is wrong. Stored energy ÷ claimed power
  vs observed confinement time kills this paper in one line.
- Pattern across all four papers: correct arithmetic, one category error at the load-bearing
  joint (erasure→existence, entropy→malware, dissipation→computation), inflated
  implications, self-published venue, company founded on the framework.

## Verdict
ITER has real problems — cost, schedule, materials, tritium breeding, wall-plug economics.
A Landauer wall is not one of them. Studied, not adopted.
