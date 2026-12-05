# Deterministic Subexponential DLP (Liu, Zhang, Ren) — study note (2026-12-04, his order)

Source: `~/workspace/user/files/2026-3020.pdf` — Shuchang Liu, Bingsheng Zhang, Kui Ren
(Zhejiang University), 23 Nov 2026, 25 pages. AI disclosure: OpenAI Astra + Gemini 4 used
throughout; theorems claimed Lean-verified via prove2.me.

Claim: assuming OpenAI's Oct 2026 Cauchy–Hermite Boolean tensor contraction construction
(ref [12], "The Exponential Time Hypothesis is false", unrefereed preprint), a uniform
deterministic Turing machine solves prime-order ECDLP and F*_p DLP in worst-case time
2^{O(b/√log log b)} = p^{o(1)}, space 2^{O(b/(log b)^{1/4})}, zero random bits, no GRH,
no smoothness heuristics. Prior Oct 2026 work (Akshima et al., Kaarelson) got Las Vegas
(randomized) versions; deterministic was open even in F*_p.

## Structure (two randomness barriers removed)
1. **Stage I — deterministic factor bases.** Affine-interval hash factor bases F1..Fm;
   potential Φ(S) combining collision energy and size variance, E[Φ] ≤ 373/336 < 64/57;
   method of conditional expectations bit-by-bit, each conditional sum computed exactly
   by tensor contraction (Theorem 2.2). Result: sumset covers ≥7/8 of group; every target
   has a worst-case 2m-term decomposition. Also deterministic primitive root (Prop 3.3)
   without Dirichlet L-function zero-free regions.
2. **Stage II — relation harvesting without sampling.** Fixed-shift relations + consistency
   rows certify the true logarithm table uniquely (Prop 4.1). False candidate tables are
   separated deterministically: nonnegative filter polynomial Q of degree 8m+2 prevents
   modular cancellation across witnesses; exact integer Z_Q recovered via binomial-basis
   expansion in truncated series.
3. **Terminal-preserving partial contraction.** Lookup tensors exceed the contraction
   degree limit, but only β = 4mk = Θ(b) boundary wires exist. Contract the low-degree
   arithmetic core partially (bounded depth), keep boundary exact, digit-expand residual
   vertices, Kronecker substitution, degree-sensitive scalar contraction. This is the
   technical core: compress the core, preserve the terminals.

## Assessment
- **Entirely conditional.** Sole premise is an unrefereed claimed ETH refutation. ETH
  refutation would be a landmark; extraordinary claims in a fast-moving Oct–Nov 2026
  preprint cluster (OpenAI, Anthropic, Rudich–Rousseau factoring, Akshima, Kaarelson)
  need independent verification before any of this is believed. Ref [22] (Szeider) notes
  exhaustive search below 2^{131071} — constants may make it vacuous in practice.
- Internal structure is serious mathematics, not Walker-style: explicit constants,
  dimensional/complexity accounting, stated assumptions, prior-art table accurate
  (BSGS/Pollard √p, NFS L_p[1/3] heuristic, Shoup/Nechaev generic lower bounds — note
  generic bounds don't apply because algorithm uses group representation, as index
  calculus does).
- I cannot verify the proofs line-by-line here; Lean claim is itself unverified by me.
  Status: studied as conditional result, not adopted as established. If premise holds,
  ECC/DLP-based crypto (ECDSA, DH, much of TLS/blockchain signing) is broken in
  principle — subexponential, still infeasible at real sizes for a long time given
  constants, but the security foundation changes. That conditional is doing all the work.

## Transfer to the Box simulation (applied same turn)
1. **Tensor contraction for beliefs:** replace independent pairwise beliefs with exact
   contraction over the joint belief network — agents infer others' beliefs jointly,
   not one at a time.
2. **Conditional-expectation derandomization:** deterministic seeded mode; spawn/food
   placement chosen bit-by-bit to guarantee coverage (7/8-cover analogue) instead of
   pure randomness; reproducible runs.
3. **Counterexample separation:** agents actively seek witness encounters that falsify
   false belief tables (nonnegative-filter analogue: accumulate evidence that cannot
   cancel out).
4. **Terminal-preserving compression:** compress internal belief core, keep reputation
   boundary exact — bounded-depth partial contraction as the Level-2/3 reasoning budget.

## Verdict
Serious conditional mathematics on an unverified premise. Methods transfer; conclusion
held at arm's length pending verification of the ETH claim.
