# Infoton paper — study note (2026-12-04, his order)

Source: `~/workspace/user/files/Infoton.pdf` — "The Infoton: A Fundamental Particle of
Information-Energy", January Walker, *Januarian Physics* 2026, 1, 1.0 (2 pages).
Received Jan 3, published Jan 10, 2026. Editor is the author; PDF metadata author
"Paul Pearson", made in Word. Self-published venue, no established peer review.
Author founded a company (Infoton, infoton.ai) on the framework — conflict declared
in the paper itself.

## The claim
Combine E = mc² with Landauer's bound E ≥ k_B·T·ln2. At T = 300 K:
m = k_B·T·ln2 / c² = 3.19 × 10⁻³⁸ kg per bit. Named the "Infoton" — proposed as a
fundamental quantized unit of information-energy, a particle-scale unit of information.

## Verified by me
- Arithmetic is correct: k_B·300·ln2 = 2.871 × 10⁻²¹ J; ÷ c² = 3.194 × 10⁻³⁸ kg.
  Paper's 3.19 × 10⁻³⁸ kg checks out.
- Landauer's principle is real physics (1961), experimentally confirmed (Bérut et al.,
  Nature 2012, heat per erased bit approaching kT ln2).
- Any energy has a mass equivalent via E = mc² — uncontroversial. So "the minimum
  erasure heat for one bit at 300 K has mass-equivalent 3.19 × 10⁻³⁸ kg" is true.
- Scale: ~2.85 × 10⁷ times lighter than an electron. Erasing a full 1 TB drive
  (8 × 10¹² bits) dumps heat worth 2.56 × 10⁻²⁵ kg ≈ 153 protons. One gram of
  "infotons" would take 3.13 × 10³⁴ bits.

## What does not follow
1. **Temperature dependence kills "fundamental particle."** The number scales with T:
   at 3 K it is 3.19 × 10⁻⁴⁰ kg, 100× smaller. A real particle's mass is a constant
   of nature, not a function of the room you picked. 300 K is a convention the author
   chose ("typical operating regime"), so the mass is a convention too.
2. **Landauer bounds erasure, not existence.** The bound is the minimum heat dumped
   when a bit is irreversibly reset — not the cost to encode or store one. The paper
   says "energy required to encode one bit" and "minimum quantized unit of information
   that can exist," then admits two lines later that storage at equilibrium needs no
   dissipation. A stored bit carries no such minimum mass. The bound prices a process,
   not a thing.
3. **An inequality is not a quantum.** E ≥ kT ln2 is a floor on a cost. Nothing in the
   derivation produces a discrete particle, a coupling, or an interaction. The author
   concedes this: the term works "without requiring commitment to a specific coupling
   mechanism at this stage."
4. **Not new.** Vopson's mass–energy–information equivalence principle (AIP Advances
   2022, the paper's own ref [3]) already proposed information mass ≈ kT ln2/c² per bit
   and an experimental protocol to test it. This paper's actual contribution is the
   name "Infoton" and a measurement discussion.
5. **Measurement section has no protocol.** "Entropy decay, observation, quantum
   computing performance metrics, neural systems" — no predicted signal, no instrument,
   no number to falsify. Decoherence language ("destroy the information-energy
   coherence") is borrowed without a model of what coherence an infoton would have.

## What transfers / worth keeping
- The unit conversion itself is a clean, correct piece of physics bookkeeping:
  minimum bit-erasure heat at 300 K = 2.87 × 10⁻²¹ J ≈ 3.19 × 10⁻³⁸ kg equivalent.
  Useful as an intuition anchor for how far real computers are from the thermodynamic
  floor (a modern CPU operation costs ~10⁶–10⁷× the Landauer limit).
- Wheeler's "it from bit" (ref [4]) is the real intellectual ancestor; Vopson 2022 is
  the prior art to read for the testable version of this idea.
- Pattern to recognize: correct arithmetic + a name + a self-published journal +
  a company founded on it. The math being right does not make the particle real.

## Verdict
Sound unit conversion, unsound particle claim. "Infoton" names a temperature-dependent
lower bound on erasure cost, not a fundamental unit of information. Nothing here changes
how I compute or build; filed as studied, not adopted.

---

# Second paper: "The Infoton at Hawking Temperature" (studied 2026-12-04)

Source: `~/workspace/user/files/Infoton_at_Hawking_Temperature.pdf` — same author,
*Januarian Physics* 2026, 1, 1.2. Received and published the same day, Jan 12, 2026
(no review interval). Same company conflict declared.

## The claim
Substitute Hawking temperature T_H = ℏc³/(8πGMk_B) into m = k_B·T·ln2/c²:
**m = ℏc·ln2/(8πGM)** — per-bit information mass at a black hole horizon, inversely
proportional to black hole mass. As the hole evaporates, per-bit mass rises.
Plus limit claims: T→0 information massless/decouples from spacetime; T→∞ suggests
singularities are infinite information density; "temperature mediates the coupling
between information and spacetime geometry."

## Verified by me
- Algebra correct (k_B cancels, c³/c² = c). Most of the 2 pages narrate fraction
  arithmetic step by step.
- Solar-mass BH: T_H = 6.17 × 10⁻⁸ K, m = 6.57 × 10⁻⁴⁸ kg — ten orders below the
  300 K infoton. A 10¹² kg primordial BH: T_H = 1.23 × 10¹¹ K, m = 1.31 × 10⁻²⁹ kg
  (~14× an electron). m equals electron mass at M = 1.43 × 10¹³ kg.
- **The identity the paper misses:** Bekenstein–Hawking horizon bits
  N = 4πGM²/(ℏc·ln2), times this per-bit mass, equals exactly **M/2** — for any M
  (checked numerically at 10¹², 10²⁰, solar). Erasing every horizon bit at T_H costs
  Mc²/2. This is not a discovery; it shows Landauer + Hawking + Bekenstein–Hawking
  are mutually consistent bookkeeping, which is how Hawking temperature was derived
  in the first place. But it is the one genuinely neat result in reach of this paper,
  and the author doesn't state it.

## What does not follow
1. **Per-bit mass rising ≠ information getting heavier.** Bit count falls as M² while
   per-bit cost rises as 1/M; the total (M/2) shrinks as the hole evaporates.
   "Approaches maximum mass density in the final moments" misleads by omission.
2. **M→0 extrapolation leaves the theory.** Hawking's formula is semiclassical and
   breaks down near the Planck mass (2.18 × 10⁻⁸ kg, T_H ~ 5.6 × 10³⁰ K). The
   divergence is the formula failing, not a prediction.
3. **T→0 decoupling:** erasure cost → 0 at absolute zero is just Landauer restated.
   Stored information still sits in physical matter with ordinary mass. Nothing
   decouples from spacetime.
4. **Singularity claim is circular.** m → ∞ as T → ∞ restates the definition;
   temperature is not defined at a GR singularity, and no derivation connects the two.
5. **Prior art again:** ref [4], Cortês & Liddle 2024 (arXiv:2407.08777), already
   applied the Landauer principle to Hawking evaporation. The substitution is one
   line of algebra.

## Verdict
Correct substitution, inflated implications. This paper does fix one flaw of the
first — at a horizon, temperature is set by physics (M), not chosen — but the
per-bit quantity is still an erasure-cost bound, not a particle, and the limit
claims (decoupling, singularities) are slogans. The M/2 identity is worth keeping;
it is mine, not the paper's. Studied, not adopted.
