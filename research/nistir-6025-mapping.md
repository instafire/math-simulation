# NISTIR 6025 Mapping deck — study note (2026-12-04, his order)

Source: `~/workspace/user/files/NISTIR_6025_Mapping-baae2f8.pdf`
— January N. Walker, 34-slide deck, PDF created Oct 31, 2026. Pitch to NIST: adopt
Information Physics definitions of bit/data/Infoton, mapping onto NISTIR 6025 (1997 IT
metrology report, cited by page) and NIST SP 800-239. Includes Chernobyl slide, DDoS
thermodynamic auditing proposal, "Infoton P30 Demo," author bio (PISO, Infoton company,
financial-institution ISO / product-management claims — unverified).

Proposals: bit redefined with ln(p) for prime p; data = physical, Landauer cost paid;
SI⇄IT table expressing all seven base units via kBT ln(p); SMART benchmarks per SP 800-239
section using E=kBTln(p), dm/dt=P/c², Λ=0.24567, ISM (her LSM); energy-provider anomaly
reporting for DDoS; Euler φ(p), p=30 architecture.

## Fair points
- kT ln N is the correct generalization of Landauer to N-state erasure (p need not be
  prime — any alphabet size works; primality is irrelevant).
- Data-center energy/water accountability is a real policy topic — but it already has
  metrology: PUE, WUE, CUE, metered kWh/liters, GHG Protocol. The gap is disclosure
  practice, not absence of SI linkage.
- Bit is indeed dimensionless and not an SI unit; specifying the quantity matters —
  standard metrology, already known.

## Errors
1. **SI table dimensionally wrong.** Luminous intensity "ν_L = kBTln(p)/h" is a frequency
   (Hz), not candela. Amount of substance "RTln(p)" is J/mol, not mol. Electric current
   formula is dimensional gibberish. Time/length rows are constructed quantities, not
   definitions of second/meter. A metrology proposal that fails dimensional analysis on
   its own summary slide.
2. **Water arithmetic wrong by ~100×.** Her E₆₄ = 1.79 × 10⁻¹¹ J at 10⁹ ops/s = 0.018 W;
   evaporating a 0.05 g drop (~113 J latent) takes ~6,300 s, not 63 s. "10⁻⁹-word
   operations per second" typo compounds it. "An email evaporates a glass of water"
   conflates infrastructure energy (real, dominated by cooling/network/idle power, many
   orders above Landauer) with the Landauer floor (64-bit at 10⁹ ops/s: 1.8 × 10⁻¹⁰ W).
   The floor explains none of the observed consumption; metering actual power does.
3. **p=30 contradicts prime requirement.** 30 is not prime; φ(30)=8. The architecture
   pitch abandons the deck's own prime-state framing without explanation.
4. **Security claims overreach.** Data having location/cost/identity via thermodynamics
   does not yield auditable security: thermal telemetry cannot attribute heat to specific
   data, distinguish exfiltration from legitimate compute, or replace attestation.
   DDoS detection via grid anomaly reporting is slower and coarser than existing
   network telemetry by orders of magnitude.
5. **Benchmarks inherit prior flaws.** Λ and ISM/LSM inserted into SP 800-239 sections
   carry the tautology and dimensional error from earlier papers. Arrhenius and Shannon
   entropy are legitimate tools, not hers.
6. **Citation sloppiness.** "NISTIR 6035" for 6025 on slide 3; testimonial quote from
   "Michael anderson, Ceo – rocket presentations"; 11 conflicting data definitions
   asserted without source.

## What transfers
- Pitch-deck form of the program: standards-body adoption as the route to authority,
  complementing the Act (legal) and compliance template (regulatory). Same framework,
  three institutional costumes.
- Energy-per-operation accounting at facility level is worth doing — with meters, not
  Landauer floors.

## Verdict
Advocacy deck; dimensional errors on the centerpiece table; real topic (DC resource
accounting) already served by existing metrics. Studied, not adopted.
