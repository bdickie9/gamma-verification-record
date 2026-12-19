# Independent Verification of Sondow's Criterion for the Euler–Mascheroni Constant γ

**Record of:** Bradley Scott Dickover (IntelligenXX LLC), Anoka, Minnesota, USA
**Record date:** December 19, 2026
**Status:** Computation in progress — extended run active

## The question

The Euler–Mascheroni constant γ ≈ 0.5772156649… has been studied since 1734. Whether γ is rational — expressible as a fraction p/q in lowest terms — remains unproven.

## Method

Sondow's criterion (J. Sondow, Proc. Amer. Math. Soc. 131, 2003): with I_n = C(2n,n)·γ + L_n − A_n ∈ (0, 16^(−n)), if the fractional part {log S_n} exceeds 2^(−n) at step n, then any rational representation γ = p/q in lowest terms must satisfy **q > 2n**.

## Verified results (exact integer arithmetic, self-gated against known checkpoints)

- **Phase 1 (completed Dec 18, 2026):** exhaustive verification n = 1…250 plus checkpoints n = 300, 400, 500, 750, 1000 — all passed. At n = 1000, {log S_n} = 0.864139. **Earned bound: q > 2000.**
- **Phase 2 (Dec 18, 2026):** checkpoint n = 1250 verified ({log S_n} = 0.9417683290218317; both internal conditions true). **Earned bound: q > 2500.**
- **Phase 3 (launched Dec 18, relaunched Dec 19, 2026 — running):** ladder of checkpoints n = 2500, 5000, 7500, 10000, 12500, 15000. If the ladder verifies at n = 15000, the bound becomes **q > 30000**.
- **Witness Board (launched Dec 19, 2026 — running):** Prévost's (2008) construction computed jointly with Sondow's sequence, including joint diagnostics (E_n = max(a_n, b_n), cross-correlation, double-dip list). Diagnostics only — no theorem is claimed for these objects.

## Calibration (stated plainly, on the record)

- Sebah previously computed {log S_n} for n ≤ 2500 and verified the inequality at n = 10000. Results to date are **independent verification**, not first computation.
- The strongest published denominator bound by heavier methods is q > 10^242080 (Papanikolaou, 1997).
- Nothing in this record proves γ irrational. Each verified step raises the floor on any possible denominator.

## Direction

The direction of this work — the choice of construction, the instruction to push it to the limits of its own, and the decision to extend it past previously published checkpoints — is Bradley Scott Dickover's. Computation and verification were carried out on his systems under his direction.

## Addendum — December 19, 2026: a proved recurrence for Sondow's sequence

A separate line of work, begun the same day, examined the internal structure of Sondow's construction itself — specifically the rational sequence A_n in the decomposition above. Four steps of exact computation and proof established the following.

- **A recurrence exists (verified, then proved).** A_n satisfies an explicit polynomial recurrence of order 4 and degree 6, with 35 rational coefficients. The recurrence was first discovered by exact finite-field fitting, then recovered over the rationals and verified exactly for every n = 0…66, including terms never used in fitting.
- **The recurrence is proved for all n.** The proof proceeds by exact factorisation of the recurrence operator through the annihilator of the central binomial coefficient, reducing the claim to a single auxiliary identity; that identity follows from a closed two-dimensional moment system whose key relation is derived from the classical hypergeometric differential equation for the kernel sum, together with an explicit telescoping certificate for that kernel (itself proved for all n). Several links in the chain are exact computer-algebra computations (SymPy), reproducible from the scripts preserved with the working notes (`cmf-hunt-step1` through `cmf-hunt-step4`, December 19, 2026) — proofs in the computer-algebra sense, labelled as such in the reports, not hand proofs.
- **Calibration, stated plainly.** No published form of this recurrence was found in Sondow's papers or the subsequent literature checked. The result is a structural theorem about Sondow's 2003 construction. It does **not** advance the irrationality question: the earned denominator bound remains **q > 2500**, and the matrix-field question that motivated the hunt — a second flat direction for the associated cocycle — remains open.

— Recorded December 19, 2026
