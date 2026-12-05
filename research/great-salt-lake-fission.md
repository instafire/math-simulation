# Great Salt Lake fission paper — study note (2026-12-04, his order)

Source: `~/workspace/user/files/The_Thermodynamic_Effects_of_Nuclear_Fission_in_the_Great_Salt_Lake_Basin.pdf`
— "The Thermodynamic Effects of Nuclear Fission in the Great Salt Lake Basin", January Walker,
*Januarian Physics* 2026, 1, 1.5, 68 pages. Received Mar 12, published Mar 27, 2026.
Editor = author. Subtitle: "A Planetary Information Security Officer Report."

Thesis: Utah's Operation Gigawatt (up to 4 GW SMR capacity; Holtec SMR-300 twin unit
proposed at Brigham City) must not be built. 13-reactor fleet rejects 8.97 GW waste heat,
"evaporating 101,543 acre-feet/yr" from a terminal basin, 49% of lake volume over a license;
decay heat needs active water cooling for 24,110 years (Pu-239 half-life); M6.75 quake
"mathematically certain" in that window; 14 of 50 I&C materials exhaust before license end;
brine shrimp collapse in a decade; lake-effect snow −90 inches by 2034 Olympics; proximate
cause is the 1964 IBM byte standard omitting Landauer. Long liability section naming
legislators, officials, universities, ~50 banks.

## Verified correct / sound
- Latent-heat arithmetic: 8.97 GW ÷ 2.26 × 10⁶ J/kg = 101,543 AF/yr equivalent. ✓ (as a
  unit conversion; see flaw 1)
- SMR-300: 1,050 MWth, ~300 MWe, ~750 MW waste heat per unit; Carnot bound 50% at
  600K/300K, real ~29-33%. ✓
- Great Salt Lake crisis is real: ~4,191.6 ft, near record low, ~800 sq mi exposed bed,
  toxic dust, south-arm salinity ~142 g/L vs Artemia reproductive threshold ~150-180 g/L,
  GSL supplies ~40-50% of global Artemia cyst market, 10M migratory birds. Water
  diversions are the established primary driver.
- Wasatch Fault hazard real; Brigham City segment capable of M6.75-7.5; alluvial soil
  amplifies ground motion; site-specific PSHA vs generic 0.5g design basis is a legitimate
  licensing question (and one NRC licensing actually requires).
- Operation Gigawatt, Holtec Utah agreement, HB249, Valar Ward 250 airlift (Feb 2026)
  are real events. Nuclear cost overruns and ratepayer exposure are real debates.

## Fatal flaws
1. **Waste heat ≠ lake evaporation.** The 101,543 AF/yr assumes every watt of fleet waste
   heat evaporates basin water. His own air-cooled water table says 53 AF/yr per unit
   (689 AF/yr for 13) — the abstract figure is 147× his own table. A third figure,
   3,548 AF/yr/unit, appears in the operational section. Three irreconcilable water
   numbers in one paper. Air-cooled plants reject heat to atmosphere; endorheic means no
   water outlet, not "no thermal exit pathway" — the atmosphere radiates to space.
   Scale check: solar input on the lake ≈ 492 GW; fleet waste heat is 1.8% of that.
   Natural lake evaporation ≈ 2.43M AF/yr; even his inflated figure is 4% of it, and the
   real consumptive use (~700 AF/yr air-cooled) is 0.03%.
2. **Decay-heat power law extrapolated 24,110 years.** ANS-5.1 P = 0.066·t^-0.2 is a
   short/medium-term fit. Real decay heat is a sum of exponentials: Cs-137/Sr-90 (30-yr
   half-lives) dominate to ~300 years, then collapse. At 24,110 years his formula gives
   0.58 MW for two reactors; reality is Pu-239 alpha heat ~1.9 W/kg × ~8 t Pu ≈ 15 kW
   ceiling — ~40× lower, and passively air-cooled in dry casks regardless.
3. **"Active water cooling for 24,110 years" is false.** Spent fuel moves to dry casks
   after ~5-10 years of pool cooling; dry casks are passive air convection, no water,
   no electricity, no electronics, no operators. Pu-239 half-life is a radiotoxicity
   timescale, not a cooling requirement. The entire "civilization must maintain cooling
   for 24,110 years" edifice rests on this.
4. **Seismic probability misapplied.** 43% in 50 years is M≥6.75 somewhere on the whole
   Wasatch fault zone, applied here to the single Brigham City segment. Segment recurrence
   is ~1,000+ years; expected events in 24,110 years ≈ 24, not 207. Exceeding design
   basis also ≠ failure (margin beyond 0.5g exists); 84th-percentile conditional
   exceedance is framed as near-certain destruction.
5. **Static reserve depletion.** Reserves ÷ production = "years to depletion" for
   chromium (14), zinc (16), gold (18), copper (40). Reserves are an economic inventory
   that grows with exploration and price; this ratio has falsely predicted exhaustion for
   50 years. Recycling and substitution ignored. I&C is also only needed for operation +
   pool cooling (~50 years), not 24,110.
6. **Snow math contradicts itself.** Text says lake-effect enhances cool-season
   precipitation 5-10%; model then applies 21.7% precipitation loss to total Snowbird
   snowfall. Losing all lake effect caps loss at ~10%. The 8.4M → 0.8M AF lake collapse
   by 2034 is driven by his assumed 1M AF/yr diversion continuing unchecked, with
   reactors a minor term; table arithmetic doesn't reconcile (2029 row jumps to 10M AF).
   "300-inch depressed baseline" vs Snowbird's ~500-inch average is asserted.
7. **Ratepayer double-count.** Lazard LCOE upper bound ($192/MWh) already includes
   capital recovery; multiplying by generation then applying a further 207% overrun
   counts capital twice. Industrial-vs-residential rate gap treated as pure subsidy,
   ignoring cost-of-service differences.
8. **1964 byte as proximate cause** of data-center energy demand is unfalsifiable
   narrative; remedy proposed is Congress directing NIST to redesign the byte. Landauer
   floor is ~10⁷× below actual compute energy; byte width is not the binding constraint.
9. **Liability section** names every HB249 voter, ~50 banks (including for attending a
   conference or COP28 declaration), universities, and officials for "not commissioning a
   thermodynamic basin analysis" — the analysis being his own invalid one. Advocacy
   petition in journal costume; "Planetary Information Security Officer" is a self-title.

## What transfers / worth keeping
- The real, defensible core: GSL is in genuine crisis from diversions; siting water-using
  industry in its basin deserves scrutiny; seismic site characterization at Brigham City
  matters; SMR economics/ratepayer risk is a live debate. All documented better elsewhere
  (USGS, Utah Geological Survey, GSL Strike Team assessments).
- Reusable checks: heat rejected ≠ water evaporated (ask cooling type); power-law fits
  die outside their fitted range; zone probability ≠ segment probability; reserves are
  not crustal abundance; passive dry casks end the active-cooling clock in ~a decade.

## Verdict
A real lake crisis and a real siting debate, buried under invalid thermodynamics: the
headline evaporation figure contradicts the paper's own water table by 147×, and the
24,110-year active-cooling claim is simply false. Studied, not adopted.
