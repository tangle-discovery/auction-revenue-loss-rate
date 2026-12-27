VERDICT: PROVED

# How the loss constant ε*_N behaves: ln(1/ε*_N) = N − O(1)

**Answer.** g(N) = N. The best loss decays like e^{−N}, up to a bounded factor:

    for every N ≥ 2:    e^{−N}  <  e^{−N}/(1 − (N+1)e^{−N})  ≤  ε*_N  ≤  e^{1+H_{N−1}}·e^{−N}/(N−1),

where H_n = 1 + 1/2 + … + 1/n. Taking logarithms,

    N − 1 − (H_{N−1} − ln(N−1))  ≤  ln(1/ε*_N)  <  N,

so N − 2 ≤ ln(1/ε*_N) < N for every N ≥ 2, and N − 1 − γ − o(1) ≤ ln(1/ε*_N) < N as N → ∞ (γ = 0.5772…, Euler's constant). Hence ln(1/ε*_N) = (1 + o(1))·N, and more precisely ln(1/ε*_N) = N − O(1).

Both bounds are proved in `proof.md` for every N ≥ 2, every marginal F and every joint law.

## The two bounds

**Lower bound, for every DSIC, ex-post IR mechanism (proof.md, Section 3).** Take the equal-revenue marginal F_x on [x,1]: P(v ≥ p) = min(1, x/p). Under independent values no mechanism earns more than 1 − (1−x)^N ≤ N·x (only sales to a bidder with value 1 earn anything net of rents), while E[v] = x(1 + ln(1/x)). So every x gives

    ε*_N ≥ Φ_N(x) = ( x(1 + ln(1/x)) − 1 + (1−x)^N ) / ( 1 − x(1 + ln(1/x)) ),

and x = e^{−N} gives the closed form above. Each bound uses one marginal only, so it also holds for a mechanism designed knowing F.

**Upper bound, one mechanism for all F (proof.md, Sections 4 to 6).** The mechanism M_N draws U uniform on (0,1] and a random priority order of the bidders:

- if U ≤ 2/N: second-price auction;
- if (m−1)/N < U ≤ m/N for some m = 3,…,N: the bidder with the best priority among the m−1 highest bidders wins, unless the highest bid v_(1) leads the second v_(2) by at least ζ(U)·(1 − v_(2)), in which case the highest bidder wins;
- the winner pays the smallest bid with which he would still have won.

The lead factor ζ increases from e^{−Λ_N} to 1, with ζ′ = N·((m−2)/(m−1))·ζ on the m-th interval and Λ_N = N − 1 − H_{N−1}. For every realisation of (U, priority) the allocation is monotone in each bid, so truthful bidding is dominant and participation is ex-post rational. For every profile v,

    revenue(v) ≥ mean(v) − ε_N·(1 − mean(v)),     ε_N = e^{−Λ_N}/(N−1) = e^{1+H_{N−1}} e^{−N}/(N−1),

and taking expectations under any joint law with marginals F gives the loss ε_N. The mechanism is not standard: in the lottery cases a bidder who is not the highest wins.

| N | lower bound, closed form | lower bound, best Φ_N(x) | upper bound ε_N | upper / lower | best standard mechanism, 1/(N−1) |
|---|---|---|---|---|---|
| 2 | 0.2278 | 1 (as x → 1) | 1 | 1 (exact) | 1 |
| 3 | 0.06217 | 0.08940 | 0.3033 | 3.39 | 0.5 |
| 4 | 0.02016 | 0.02378 | 0.1038 | 4.36 | 0.3333 |
| 5 | 0.007022 | 0.007619 | 0.03677 | 4.83 | 0.25 |
| 6 | 0.002523 | 0.002627 | 0.01322 | 5.03 | 0.2 |
| 8 | 3.365e−4 | 3.397e−4 | 1.741e−3 | 5.13 | 0.1429 |
| 10 | 4.542e−5 | 4.552e−5 | 2.321e−4 | 5.10 | 0.1111 |
| 20 | 2.061e−9 | 2.061e−9 | 1.024e−8 | 4.97 | 0.0526 |
| 50 | 1.929e−22 | 1.929e−22 | 9.433e−22 | 4.89 | 0.0204 |
| N → ∞ | e^{−N} | e^{−N} | 4.84·e^{−N} | e^{1+γ} ≈ 4.84 | about 1/N |

(From `src/bounds_table.py`; output in `out/bounds_table.txt`. Every entry of the three bound columns is proved; the third column is Φ_N at the x printed there.)

## Sharper statements, with what is proved and what is not

Proved in `proof.md`:

1. **Second term.** ln(1/ε*_N) = N − κ_N with 0 < κ_N ≤ 1 + H_{N−1} − ln(N−1) ≤ 2, and limsup κ_N ≤ 1 + γ ≈ 1.577. Equivalently 1 ≤ liminf e^N ε*_N ≤ limsup e^N ε*_N ≤ e^{1+γ}.
2. **Two bidders, exact.** ε*_2 = 1: the second-price auction is loss-optimal for two bidders. Two independent proofs of the lower bound: Φ_2(x) → 1 as x → 1, and a direct averaging argument over profiles near (1,1) (Section 7).
3. **Standard mechanisms, exact.** The best loss of a standard mechanism is exactly 1/(N−1), attained by the second-price auction (Section 8). Against e^{−N+O(1)} over all mechanisms this is an exponential separation.
4. **Mechanisms tailored to F.** The largest relative gap sup_F (E_F[v] − Opt_N(F))/E_F[1−v] between the full-surplus bound and the optimal correlation-robust guarantee for a known F lies between the same two bounds, and equals 1 for N = 2 (Section 3, Remark 1).
5. **The mechanism M_N is analysed exactly.** Its loss equals ε_N; the worst case is one bidder at 1 and all others at a common value y (Section 6, Remark).
6. **The problem is an ex-post one.** ε*_N is the smallest ε for which some DSIC, ex-post IR mechanism has revenue(v) ≥ mean(v) − ε(1 − mean(v)) at every profile (Section 1, Corollary).

Not proved:

- The constant: whether e^N·ε*_N converges, and to what value in [1, e^{1+γ}]. For N ≥ 3 the exact ε*_N is unknown.
- Whether M_N is optimal for any N ≥ 3. The numerical evidence below suggests that for N = 3 neither proved bound is tight.

Numerical evidence on the constant. Each value is the exact optimum of a linear program over DSIC, ex-post IR mechanisms on a finite value grid, a relaxation, so it lies below ε*_N up to solver tolerance. It is evidence and no part of any proof. Output: `out/lp.txt`.

- N = 2: grid values 0.670, 0.828, 0.899 on grids of 30, 76, 153 points, rising towards the proved value 1.
- N = 3: grid values 0.063, 0.089, 0.110 on grids of 21, 27, 35 points concentrated near 1, still rising. The largest, 0.110, is above the proved lower bound 0.0894 and is 0.36 times ε_3 = 0.3033. So ε*_3 very likely exceeds what independent values can prove, and where it lies in [0.11, 0.30] is open.
- Standard mechanisms only, N = 3: 0.292, 0.369, 0.398 on grids of 21, 31, 45 points, rising towards the proved value 1/2 and already above ε_3 = 0.303.
- Every unrestricted grid value is below ε_N, as the upper bound requires (N = 2, 3, 4, 5).

## Checks run

- `src/verify_mechanism.py` rebuilds payments from the allocation rule alone (thresholds by bisection) and confirms: one winner, monotone allocation, no profitable misreport and no negative utility in 12,960 (profile, realisation, bidder) cases (N = 3, 4, 5, 6); the revenue inequality on 1,080 random and adversarial profiles (N = 3, 4, 5, 6, 8), smallest slack −7·10⁻¹⁶ (rounding); equality on the worst-case profile; and that the same test rejects the second-price auction. Output: `out/verify_mechanism.txt`, ending `ALL CHECKS PASSED`.
- `src/check_lower.py` solves for the revenue-maximal DSIC, ex-post IR mechanism against independent equal-revenue values on grids, in 7 cases (N = 2, 3, 4): the optimum equals 1 − (1−x)^N to 8 digits each time, and the same program exceeds the bound for a law that is not equal-revenue. Output: `out/check_lower.txt`.
- All programs were re-run from the published page bytes in an empty directory; the outputs are identical to the published ones.
- No proof step depends on a program.

## Sources and novelty

- Zhang, arXiv:2105.04697v2: page 24 states that the maxmin mechanism over all dominant-strategy mechanisms for a general number of bidders is open; Remark 5 (page 19) gives the O(1/N) rate for the best standard mechanism. Read in full text.
- Bachrach and Talgam-Cohen, arXiv:2205.09008 ("Distributional Robustness: From Pricing to Auctions"): its Open Question 1 (page 29) asks for the max-min optimal auction for n ≥ 3 in a neighbouring model (known mean and upper bound, i.i.d. bidders), not in the known-marginal, unknown-correlation model studied here.
- Two web searches on 2026-12-15 found no statement of an exponential rate, or of a non-standard mechanism achieving one, in this model. This is not a full literature review; novelty is not claimed as verified.

ANSWER: SETTLED
