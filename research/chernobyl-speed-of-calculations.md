# Chernobyl / Speed of the Calculations — study note (2026-12-04, his order)

Source: `~/workspace/user/files/The_Speed_of_the_Calculations_...pdf`
— January N. Walker, *Januarian Physics* 2026, 1, 1.11, 206 pages, published May 20, 2026.
Header: "Planetary Information Security Officer Report on Nuclear Information Systems."
Editor = author.

Thesis: every nuclear safety I&C computer (SKALA 1986 → MELTAC 2026) is "byte-based"
and bounded too slow vs prompt-critical doubling time 22.6 ms. SKALA loop tens of
seconds; MELTAC 30 ms. Landauer Safety Margin LSM = (R_control × ΔP_min)/(N × dP/dt),
claimed dimensionless Shannon C/H ratio; LSM < 1 = "Landauer Temporal Blindness Window."
Beyond-design-basis earthquake could drive prompt criticality; analysis never performed;
ten PISO compliance items must close before further deployment, with compliance template.

## Sound / fair points
- SKALA was slow (parameter cycle minutes-scale for full calculations; limited I/O),
  operators worked with stale/incomplete state info; Soviet engineers did note
  calculation speed (Habr retrospective quote). INSAG-7 history (operator blame →
  design blame: positive void coefficient, graphite rod tips) correctly summarized.
- General principle that observability/latency matters in control of fast transients is
  real engineering (control theory, not Landauer).
- She concedes the industry's defense is prevention by physics/design basis — which is
  in fact the correct safety philosophy (see below).

## Why the framework fails
1. **LSM is dimensionally wrong.** R [bit/s] × ΔP_min [W] ÷ (N × dP/dt [W/s]) = bits,
   not dimensionless. Numerator and denominator are not both bit/s. N × dP/dt counts the
   same core power change once per sensor channel. ΔP_min is a free resolution choice —
   pick finer resolution, LSM grows arbitrarily. It is not Shannon C/H: source entropy
   rate of a reactor is not dP/dt divided by a resolution.
2. **Landauer bound is irrelevant to loop latency.** Real logic dissipates ~10⁻¹² J/op,
   nine orders above the 2.87 × 10⁻²¹ J/bit floor. Loop time is set by sensor dynamics,
   filtering, voting, bus cycles, and actuator mechanics — not erasure thermodynamics.
   "Byte-based architectural class" has no derived speed bound; analog hardwired trips
   (the fastest protection) are not byte-based at all.
3. **Protection philosophy misrepresented.** Reactor protection systems are not designed
   to *track* prompt criticality — no I&C of any architecture can: rod insertion takes
   seconds, prompt period at her doubling time is ~33 ms. Safety rests on making prompt
   supercriticality unreachable: rod worth limits below β, shutdown margin, negative
   Doppler (and negative void in modern LWR/SMR designs), interlocks. If prompt
   supercriticality somehow occurs, the excursion is terminated by inherent feedback
   (Doppler, expansion) or core disassembly in milliseconds — physics, not computation.
   Demanding a control loop faster than prompt-neutron kinetics is demanding the
   impossible and calling its absence a defect.
4. **SKALA was not the protection system.** AZ-5 scram was hardwired; SKALA was
   monitoring/advisory. Faster SKALA calculations would not have inserted rods faster,
   and the excursion's positive-scram graphite-tip effect acted in seconds. INSAG-7's
   causal account stands; computation speed was at most a contributing situational-
   awareness factor during the preceding hours, not the excursion mechanism.
5. **MELTAC figures assumed, not sourced.** ~10⁹ bit/s, N = 5,000, ΔP_min = 2.1 kW are
   stated assumptions; "10¹⁷ times slower" finding is arithmetic on assumptions through
   a dimensionally broken formula.
6. **Authority structure repeats.** Ten items "must be addressed through the PISO,"
   compliance template, closure judged against her framework. Disclosure of I&C
   parameters is a reasonable transparency ask; a self-appointed officer's compliance
   regime is not a regulatory finding. Seismic beyond-design-basis analysis in fact
   exists (seismic PSA, beyond-design-basis evaluations post-Fukushima); "never
   performed" overstates — what hasn't been performed is her LSM calculation, because
   LSM is not a recognized quantity.

## What transfers
- Latency/observability analysis of safety I&C is legitimate; state it in control-theory
  terms (loop delay vs process time constant), where it is already standard practice.
- Detector: a dimensionless safety metric whose value moves with an arbitrary resolution
  choice (ΔP_min) measures the choice, not the reactor.

## Verdict
Real history, broken metric, impossible requirement presented as defect, compliance
regime for a self-appointed office. Studied, not adopted.
