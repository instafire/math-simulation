# CyberAtomics paper — study note (2026-12-04, his order)

Source: `~/workspace/user/files/CyberAtomics-_Computational_Thermodynamic_Weapons_of_Mass_Destruction.pdf`
— "CyberAtomics: Computational Thermodynamic Weapons of Mass Destruction", January Walker,
*Cybersecurity Mindfulness* 2026, 1, 1.1, 36 pages. Received Jan 20, published Jan 28, 2026.
Editor = author, same self-published pattern as the Infoton papers. Framed as a cybersecurity
disclosure prompted by a letter from Sen. Elizabeth Warren (Warren has publicly pressed on
mining energy since 2022; the personal letter is unverifiable as stated).

Thesis: Bitcoin is "planetary malware" / a "CyberAtomic" thermodynamic weapon of mass
destruction that must be shut down immediately. Built from: SHA-256 output entropy 8.0/8.0
exceeds the 7.2 malware-file threshold; no off switch; 950 EH/s ≈ 135 TWh/yr ≈ 7,698
Hiroshima-equivalents/yr, 2,099,993.63 by 2140; Adam Back was credential-phished by Satoshi;
pool concentration = imminent 51% attack; Great Salt Lake / ecosystem harm; asymptotic
supply + fee-market security failure; data-center overhead trillions.

## Verified correct / sound
- Energy arithmetic: 950 EH/s × 16.2 J/TH = 15.39 GW ≈ 135 TWh/yr. Hashrate and network
  efficiency figures are plausible for 2025. Bitcoin's energy use is genuinely large
  (~0.5% of global electricity, mid-size-country scale) — a real policy debate.
- Hiroshima conversion arithmetic: 15 kt = 6.276 × 10¹³ J; 4.85 × 10¹⁷ J/yr ÷ that ≈
  7,700/yr. (Framing is the problem, not the division — see below.)
- Supply cap 20,999,999.9769 BTC, 2,310,000 sats short of 21M — correct, well known.
- Pool concentration (Foundry ~30%, AntPool ~20%) roughly right; centralization pressure
  is a real concern in the literature. GHash.io 2014 episode real.
- Post-subsidy fee-market security is a genuine open research question (Budish 2018,
  Carlsten et al. 2016). ASIC e-waste is real. Power/thermal forensics for clandestine
  mining is a real law-enforcement technique. Great Salt Lake decline and toxic dust are
  real; Utah HB230 (2025) is real.

## False or broken
1. **"Difficulty only escalates or plateaus; it never decreases" — false.** Difficulty
   adjusts both ways every 2,016 blocks; it fell ~45% in Jun–Jul 2021 after China's mining
   ban, and fell repeatedly in 2018–19 and 2022. The one-way "ratchet" thesis rests on this.
2. **Entropy 8.0/8.0 = malware is a category error.** Max file entropy is a property of any
   good hash, cipher, or compressor — every TLS session and zip file scores ~8.0. The 7.2
   threshold is a triage flag for packed files, not a malware definition. The paper itself
   concedes Signal (8.0 entropy) is fine because it has an off switch — so entropy was
   never the criterion. "No single off switch" also describes email, DNS, and the internet;
   every miner and node can stop individually, and the network persists only while people
   choose to run it.
3. **Shannon ≠ thermodynamic entropy.** "2.432 × 10²³ bits discarded per second" conflates
   hash-output randomness with erased bits. Actual energy per hash is 1.62 × 10⁻¹¹ J,
   ~2.2 × 10⁷× above the Landauer floor for 256 bits (7.35 × 10⁻¹⁹ J) — mining heat is
   ordinary inefficiency, not an entropy weapon signature.
4. **Hiroshima framing proves nothing.** Same joules, opposite effects: low-grade heat
   spread over a year and a continent vs explosive release in microseconds. By this metric
   global electricity (~30,000 TWh/yr) is 1.72 million Hiroshimas/yr. The conversion is a
   unit change dressed as a weapon classification.
5. **Economic model refuted by the industry existing.** Electricity priced at $0.20/kWh
   throughout (miners pay ~$0.03–0.07). Table 2 shows deep losses every year; §9 claims
   −$41.6B/yr by 2026. A 50 MW facility: his cost model says $119M/yr opex; revenue at
   $100k BTC is ~$53M/yr — every miner losing 55% forever cannot be the steady state.
   Table 2 also contradicts itself (2009 coins worth $2,600 in text, $52,560 in table).
6. **Three irreconcilable energy figures:** 135 TWh (§5), 300 TWh in 2026 (Table 6),
   350 TWh/yr locked in (Tables 2/6). The 2.1M-Hiroshima total assumes 350 TWh/yr flat
   for ~110 years — which contradicts §9's own argument that fee revenue will fail and
   hashrate collapse. Can't have both perpetual lock-in and economic collapse.
7. **Overhead tables invented.** Table 7 percentages sum to ~101% and double-count
   (cooling inside PUE and again as line items). "Validation node network 0.8%" implies
   ~6.2 kW per node; a real node draws 10–50 W — off by ~200×. $10.57T operating costs
   extrapolate the inflated model × 800 facilities × 110 years. Dysprosium exhaustion by
   2035: ASICs contain negligible rare earths.
8. **Adam Back "credential phish" is reframing.** Satoshi emailed Back in Aug 2008 asking
   about citing Hashcash; Back replied with pointers. A citation request is not spear
   phishing, and Back's later open advocacy (Blockstream co-founder) is psychoanalyzed as
   "capture / cognitive dissonance lock-in" — unfalsifiable. The BSTR 25,000 BTC
   contribution is a real 2025 event with a conspiratorial frame.
9. **§6 mechanisms absent.** Mining heat does not degrade atomic clocks (lab/GPS-disciplined,
   temperature-controlled) or decohere distant quantum computers (isolation is local to
   each machine). "Quantum economy computational rights" is invented. Transformer aging
   rules describe engineered load limits, not an attack.
10. **Great Salt Lake causal chain unquantified.** "Utah mining = entire state electricity
    usage" misreads the EIA national figure. Waste-heat evaporation vs solar input on the
    lake is never sized; asserted, not measured.
11. **Dopamine-by-design:** variable-reward psychology of trading/mining is a fair topic;
    "engineered identical to slot machines" as Satoshi's design intent is asserted without
    evidence.

## What transfers / worth keeping
- The real, defensible core: PoW energy scale, pool centralization, fee-market security
  after subsidy, ASIC e-waste, local grid/water impacts. All documented better elsewhere
  (Cambridge CBECI, Budish, de Vries).
- Side-channel detection (power draw, thermal, entropy) for hidden computation is a real
  technique — the one cybersecurity idea here with operational value.
- Pattern recognition: correct arithmetic in places, false load-bearing claim (difficulty
  ratchet), broken economics, analogy presented as classification (entropy→malware,
  joules→bombs), internal contradictions between sections, advocacy conclusion fixed in
  advance ("must be shut down immediately" is in the abstract).

## Verdict
Advocacy document in journal costume. The energy numbers are roughly right; nearly every
inference built on them is wrong, unfalsifiable, or self-contradictory. Studied, not adopted.
Nothing here changes trading posture (watch remains off at his order regardless).
