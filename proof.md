---
kind: result
evidence_artifacts: [src/mechanism.py, src/verify_mechanism.py, out/verify_mechanism.txt]
rerun_command: ["python3", "src/verify_mechanism.py"]
rerun_expect: "ALL CHECKS PASSED"
---

# Proof: ln(1/ε*_N) = N − O(1)

Everything on this page is proved here. Two textbook facts are used and are proved in full in Section 2 (they are Myerson's payment formula in its inequality form and the optimality of a posted price for one buyer). No statement is taken on trust from a program; the programs in Section 9 re-check the mechanism independently of the algebra.

## 0. Result

Notation. H_n = 1 + 1/2 + … + 1/n, γ = 0.5772… is Euler's constant, and

    Λ_N = Σ_{m=3}^{N} (m−2)/(m−1) = N − 1 − H_{N−1}      (Λ_2 = 0).

**Theorem 1.** For every N ≥ 2,

    e^{−N} < e^{−N} / (1 − (N+1)e^{−N})  ≤  ℓ_N  ≤  ε*_N  ≤  e^{−Λ_N}/(N−1)  =  e^{1+H_{N−1}} e^{−N}/(N−1),

where ℓ_N is the sharper form of the lower bound,

    ℓ_N = sup_{0<x<1} Φ_N(x),      Φ_N(x) = ( x(1 + ln(1/x)) − 1 + (1−x)^N ) / ( 1 − x(1 + ln(1/x)) ).

Every single value Φ_N(x) is a lower bound on ε*_N. For example ε*_3 ≥ Φ_3(0.1166) > 0.0894 and ε*_4 ≥ Φ_4(0.0275) > 0.0237, against 0.0622 and 0.0202 from the closed form, and ℓ_2 = 1. For large N the sharper form gains little: ℓ_N divided by the closed form is 1.44, 1.18, 1.09, 1.04 for N = 3, 4, 5, 6 (numerical maximisation, `out/bounds_table.txt`).

**Corollary.** For every N ≥ 2,

    N − 1 − (H_{N−1} − ln(N−1))  ≤  ln(1/ε*_N)  <  N.

Since 1 ≥ H_n − ln n ↓ γ, this gives N − 2 ≤ ln(1/ε*_N) < N for all N ≥ 2, and N − 1 − γ − o(1) ≤ ln(1/ε*_N) < N as N → ∞. Hence

    ln(1/ε*_N) = N − O(1) = (1 + o(1))·N,   g(N) = N,
    1 ≤ liminf e^N ε*_N ≤ limsup e^N ε*_N ≤ e^{1+γ} ≈ 4.84.

**Theorem 2 (two bidders, exact).** ε*_2 = 1, attained by the second-price auction. (Two independent proofs of the lower bound: ℓ_2 = 1, and a direct averaging argument.)

**Proposition 3 (standard mechanisms).** For every N ≥ 2 the smallest loss of a standard DSIC, ex-post IR mechanism (one that never sells to a bidder who is not a highest bidder) is exactly 1/(N−1), attained by the second-price auction. So the exponential rate of Theorem 1 needs sales to bidders who are not the highest.

The lower bound of Theorem 1 is Section 3 (Theorem L2). The upper bound is the mechanism of Section 4, with its incentive proof in Section 5 and its revenue proof in Section 6. Theorem 2 is Section 7, Proposition 3 is Section 8. Section 10 states what is not proved.

## 1. Model

A mechanism for N bidders is a pair (q, t) of measurable maps on [0,1]^N: q_i(v) ∈ [0,1] is the probability that bidder i gets the object, Σ_i q_i(v) ≤ 1, and t_i(v) ∈ ℝ is the expected payment of bidder i. A mechanism that randomises is described by the expectations of its allocation and payments over its own randomness.

- DSIC: v_i q_i(v) − t_i(v) ≥ v_i q_i(v_i', v_{−i}) − t_i(v_i', v_{−i}) for all i, v, v_i'.
- Ex-post IR: v_i q_i(v) − t_i(v) ≥ 0 for all i, v.

The lower bounds are proved for this class, which is the weakest reading (incentives and participation in expectation over the mechanism's coins). The mechanism of Section 4 satisfies the strongest reading: truthful bidding is dominant and participation is rational for every realisation of its coins, only the winner pays, and he pays at most his bid.

Revenue is R(v) = Σ_i t_i(v); by IR, R(v) ≤ Σ_i v_i q_i(v) ≤ 1. For a distribution F on [0,1], Π(F) is the set of joint laws on [0,1]^N all of whose N marginals are F, and the guarantee is G(F) = inf_{π ∈ Π(F)} E_π[R]. The mechanism has loss ε ≥ 0 if G(F) ≥ E_F[v] − ε·E_F[1−v] for every F. ε*_N is the infimum of the losses.

Write mean(v) = (v_1 + … + v_N)/N.

**Lemma 1 (a pointwise inequality suffices).** If R(v) ≥ mean(v) − ε(1 − mean(v)) for every v ∈ [0,1]^N, the mechanism has loss ε.

*Proof.* For π ∈ Π(F), E_π[mean(v)] = (1/N)Σ_i E_π[v_i] = E_F[v]. Take E_π of the pointwise inequality. ∎

**Lemma 1′ (converse after symmetrising).** Let (q, t) be DSIC and ex-post IR with loss ε. For a permutation σ of the bidders let (σv)_i = v_{σ(i)}, and define q^s_i(v) = (1/N!)Σ_σ q_{σ^{-1}(i)}(σv), t^s_i(v) likewise. Then (q^s, t^s) is DSIC, ex-post IR, anonymous (q^s_{σ^{-1}(i)}(σv) = q^s_i(v)), standard if (q, t) is standard, and its revenue R^s satisfies R^s(v) ≥ mean(v) − ε(1 − mean(v)) for every v.

*Proof.* Each relabelled mechanism v ↦ (q_{σ^{-1}(i)}(σv))_i is DSIC, IR and feasible, and these properties are preserved by averaging; being standard is preserved because relabelling keeps the set of highest bidders. R^s(v) = (1/N!)Σ_σ R(σv). Fix v, let F be the empirical distribution of (v_1,…,v_N) and π the law of σv for a uniformly random σ. Each coordinate of σv is uniform on the list v_1,…,v_N, so π ∈ Π(F), and E_F[v] = mean(v). Hence R^s(v) = E_π[R] ≥ G(F) ≥ mean(v) − ε(1 − mean(v)). ∎

**Corollary (the problem is an ex-post one).** ε*_N is the infimum of the ε for which some DSIC, ex-post IR mechanism has R(v) ≥ mean(v) − ε(1 − mean(v)) at every profile v ∈ [0,1]^N: revenue must track the average of the bids, with a loss proportional to the average distance of the bids from 1. (Lemma 1 gives one inequality and Lemma 1′ the other.)

Lemma 1′ is used in Sections 7 and 8 and by the LP programs, not in Theorem 1.

## 2. Two standard lemmas

**Lemma 2 (payment inequality).** Let (q, t) be DSIC and ex-post IR. For every i and v_{−i}, s ↦ q_i(s, v_{−i}) is nondecreasing on [0,1], and for every v_i,

    t_i(v) ≤ v_i q_i(v) − ∫_0^{v_i} q_i(s, v_{−i}) ds.

*Proof.* Fix i and v_{−i}; write q(s), t(s), u(s) = s q(s) − t(s). DSIC for true value s' against report s gives u(s') ≥ s' q(s) − t(s) = u(s) + (s' − s) q(s). Exchanging s and s' and adding, (s' − s)(q(s') − q(s)) ≥ 0, so q is nondecreasing, hence Riemann integrable. For a partition 0 = s_0 < s_1 < … < s_n = v_i, summing u(s_{k+1}) ≥ u(s_k) + (s_{k+1} − s_k) q(s_k) gives u(v_i) ≥ u(0) + Σ_k (s_{k+1} − s_k) q(s_k). The sum tends to ∫_0^{v_i} q as the mesh tends to 0, and u(0) ≥ 0 by IR. So v_i q(v_i) − t(v_i) ≥ ∫_0^{v_i} q. ∎

**Lemma 3 (one buyer: a posted price is best).** Let q: [0,1] → [0,1] be nondecreasing and V a random variable with values in [0,1]. Then

    E[ V q(V) − ∫_0^V q(s) ds ]  ≤  q(1) · sup_{p ∈ [0,1]} p·P(V ≥ p).

*Proof.* For θ ∈ [0,1) let A_θ = {s ∈ [0,1] : q(s) > θ}. As q is nondecreasing, A_θ is an up-set of [0,1]; if it is nonempty let p_θ = inf A_θ, so (p_θ, 1] ⊂ A_θ ⊂ [p_θ, 1]. Since 0 ≤ q ≤ 1, q(s) = ∫_0^1 1{s ∈ A_θ} dθ, so by Tonelli, for v ∈ [0,1],

    v q(v) − ∫_0^v q(s) ds = ∫_0^1 [ v·1{v ∈ A_θ} − |A_θ ∩ [0,v]| ] dθ,

where |·| is Lebesgue measure. If v ∉ A_θ the bracket is 0 (A_θ ∩ [0,v] is empty because A_θ is an up-set). If v ∈ A_θ then v ≥ p_θ and |A_θ ∩ [0,v]| ≥ v − p_θ, so the bracket is at most p_θ. So the bracket is at most p_θ·1{v ≥ p_θ}, and it is 0 when A_θ is empty, which is the case exactly when θ ≥ q(1) (q is nondecreasing, so its supremum is q(1)). Taking expectations (θ ↦ p_θ is monotone, hence measurable),

    E[ V q(V) − ∫_0^V q ] ≤ ∫_0^{q(1)} p_θ·P(V ≥ p_θ) dθ ≤ q(1)·sup_p p·P(V ≥ p). ∎

## 3. Lower bound: ε*_N ≥ Φ_N(x) for every x, in particular ε*_N > e^{−N}

Fix x ∈ (0,1). Let W be uniform on (0,1] and V = min(1, x/W). Then P(V ≥ p) = min(1, x/p) for p ∈ (0,1]: this is the equal-revenue distribution F_x on [x,1], with an atom of mass x at 1. Three facts:

    P(V = 1) = x,      sup_p p·P(V ≥ p) = x,      E[V] = ∫_0^1 P(V ≥ p) dp = x + x ln(1/x).

**Proposition L1 (no mechanism beats "sell only to a bidder with value 1").** Let (q, t) be any DSIC, ex-post IR mechanism for N bidders and π the product law F_x^{⊗N} ∈ Π(F_x). Then

    E_π[R] ≤ 1 − (1−x)^N ≤ N x.

*Proof.* Fix i and v_{−i}. By Lemma 2, t_i(v) ≤ v_i q_i(v) − ∫_0^{v_i} q_i(s, v_{−i}) ds. Under π, v_i is independent of v_{−i} with law F_x, so Lemma 3, applied to the nondecreasing function q_i(·, v_{−i}), gives

    E_{v_i}[ t_i(v_i, v_{−i}) ] ≤ x·q_i(1, v_{−i}) = E_{v_i}[ q_i(v_i, v_{−i})·1{v_i = 1} ],

the equality because P(v_i = 1) = x. (t_i ≤ 1 is bounded above, so the expectations are defined in [−∞, 1].) Take the expectation over v_{−i} (Fubini) and sum over i:

    E_π[R] ≤ E_π[ Σ_i q_i(v)·1{v_i = 1} ] ≤ E_π[ 1{max_j v_j = 1}·Σ_i q_i(v) ] ≤ P_π(max_j v_j = 1) = 1 − (1−x)^N,

using Σ_i q_i ≤ 1. Finally 1 − (1−x)^N ≤ N x (Bernoulli). ∎

**Theorem L2.** If a DSIC, ex-post IR mechanism for N bidders has loss ε, then ε ≥ Φ_N(x) for every x ∈ (0,1). Hence ε*_N ≥ ℓ_N = sup_x Φ_N(x), and

(a) ℓ_N ≥ Φ_N(e^{−N}) ≥ e^{−N}/(1 − (N+1)e^{−N}) > e^{−N} for every N ≥ 2;
(b) ℓ_2 = 1.

*Proof.* The product law is in Π(F_x), so by Proposition L1 and the definition of loss, 1 − (1−x)^N ≥ G(F_x) ≥ E[V] − ε(1 − E[V]). Here 1 − E[V] > 0, because x(1 + ln(1/x)) < 1 on (0,1) (it increases to 1 at x = 1). Solving for ε gives ε ≥ Φ_N(x).

(a) With 1 − (1−x)^N ≤ N x, Φ_N(x) ≥ (x(1 + ln(1/x)) − N x)/(1 − x(1 + ln(1/x))). At x = e^{−N} the numerator is e^{−N}(1 + N − N) = e^{−N} and the denominator is 1 − (N+1)e^{−N} ∈ (0,1) for N ≥ 2.

(b) ℓ_2 ≤ ε*_2 ≤ 1 by Theorem 8 below. Conversely let x = 1 − h with h ↓ 0. Then ln(1/x) = h + h²/2 + O(h³) and x(1 + ln(1/x)) = 1 − h²/2 + O(h³). So the numerator of Φ_2 is −h²/2 + h² + O(h³) = h²/2 + O(h³), the denominator is h²/2 + O(h³), and Φ_2(1−h) → 1. ∎

*Remark 1 (the bound also holds for mechanisms designed knowing F).* The argument uses one marginal at a time. So for F = F_x even the best mechanism tailored to F has guarantee Opt_N(F) ≤ E_F[v] − Φ_N(x)·E_F[1−v]. Together with Theorem 8 below: the largest relative gap between the full-surplus bound and the optimal correlation-robust guarantee, sup_F (E_F[v] − Opt_N(F))/E_F[1−v], lies between ℓ_N and ε_N; for N = 2 it equals 1.

*Remark 2 (numerical confirmation).* `src/check_lower.py` solves, on value grids, the linear program for the revenue-maximal DSIC, ex-post IR mechanism against the independent equal-revenue law. In 7 cases (N = 2, 3, 4; x = e^{−N} and other values, among them the maximisers quoted in Section 0) the optimum agrees with 1 − (1−x)^N to 8 digits (so Proposition L1 is attained: sell at price 1 when some bidder has value 1), and the same program exceeds the bound for a law that is not equal-revenue.

*Remark 3 (an observation, not used anywhere).* At x = c·e^{−N}, Φ_N(x) = c(1 − ln c)e^{−N}(1 + o(1)), which is largest at c = 1. Numerically the maximiser of Φ_N approaches e^{−N} and ℓ_N divided by the closed form tends to 1 (`out/bounds_table.txt`), so the sharper form does not change the constant 1 in liminf e^N ε*_N ≥ 1.

## 4. The mechanism M_N (lead-markup lottery)

Fix N ≥ 2. For a bid profile v ∈ [0,1]^N rank the bidders by value, ties broken in favour of the smaller index: i ranks above j if v_i > v_j, or v_i = v_j and i < j. Write v_(k) for the value of the k-th ranked bidder, so v_(1) ≥ v_(2) ≥ … ≥ v_(N). The *top* bidder is the one ranked first, and the *top m* are those ranked 1,…,m.

Constants. c_m = (m−2)/(m−1) for 3 ≤ m ≤ N. Intervals I_2 = (0, 2/N] and I_m = ((m−1)/N, m/N] for 3 ≤ m ≤ N; they partition (0,1]. For U ∈ (0,1], m(U) is the index with U ∈ I_{m(U)}. The *lead factor* ζ: (2/N, 1] → (0,1] is

    ζ(U) = exp( − Σ_{k=m+1}^{N} c_k − c_m (m − N U) )      for U ∈ I_m, 3 ≤ m ≤ N.

(Z1) ζ is continuous and strictly increasing on (2/N, 1]: on I_m its exponent is increasing and affine in U because c_m > 0, and at U = m/N the formulas for I_m and I_{m+1} both give exp(−Σ_{k>m} c_k).
(Z2) ζ(1) = 1 and ζ(U) → exp(−Σ_{k=3}^N c_k) = e^{−Λ_N} as U ↓ 2/N; so e^{−Λ_N} < ζ(U) ≤ 1.
(Z3) ζ′(U) = N c_m ζ(U) on the open interval ((m−1)/N, m/N).

**Definition of M_N.** The mechanism draws, independently of the bids, U uniform on (0,1] and a uniformly random *priority order* σ (a bijection of the bidders onto {1,…,N}; smaller σ is better). Given the bids v, let m = m(U).

1. If m = 2, the top bidder wins.
2. If m ≥ 3, call *lead event* the event L: v_(1) − v_(2) ≥ ζ(U)·(1 − v_(2)).
   - If L holds, the top bidder wins.
   - If L fails, the bidder with the best priority among the top m−1 wins.
3. The winner i pays his *threshold* p_i = inf W_i, where W_i ⊂ [0,1] is the set of bids s with which i would win, the realisation (U, σ) and the other bids v_{−i} held fixed. Nobody else pays.

For N = 2 only case 1 occurs: M_2 is the second-price auction. In words: with probability 2/N it is a second-price auction; with probability 1/N each, for m = 3,…,N, it is a lottery among the m−1 highest bidders at (as shown below) at least the m-th highest price; but a top bidder whose lead over the second bid is at least the fraction ζ(U) of the room 1 − v_(2) above the second bid takes the object outright. In the lottery cases a bidder who is not the highest wins: M_N is not standard.

*Example (N = 3).* Λ_3 = 1/2 and ε_3 = e^{−1/2}/2 ≈ 0.3033, against 1/2 for the second-price auction. With probability 2/3, M_3 is a second-price auction. With probability 1/3, U is uniform on (2/3, 1] and ζ(U) = e^{−3(1−U)/2} ∈ (e^{−1/2}, 1]: if the highest bid leads the second by at least ζ(U)(1 − v_(2)) the highest bidder wins, and otherwise a fair coin picks one of the two highest bidders. At v = (1, y, y) the highest bidder always wins; he pays y if U ≤ 2/3 or the coin favours him, and y + ζ(U)(1 − y) otherwise. So R(v) = y + (1 − y)(1 − e^{−1/2})/3, against mean(v) = y + (1 − y)/3 and 1 − mean(v) = 2(1 − y)/3: the loss is (1 − y)e^{−1/2}/3 = ε_3(1 − mean(v)).

## 5. Incentives

Fix a realisation (U, σ), a bidder i and the others' bids v_{−i}. Let w_1 ≥ w_2 ≥ … ≥ w_{N−1} be the others' values listed in their ranking order; this order does not depend on i's bid s. Let m = m(U).

**Lemma 4 (monotone).** W_i is an up-set of [0,1]: if s ∈ W_i and s < s' ≤ 1 then s' ∈ W_i.

*Proof.* The number of others ranked above i is nonincreasing in s. So T = {s : i is the top bidder} and B = {s : i is among the top m−1} are up-sets, and T ⊂ B.

If m = 2, W_i = T. Let m ≥ 3 (so N ≥ 3 and w_2 exists) and write ζ = ζ(U).

(a) For s ∈ T: v_(1) = s and v_(2) = w_1, so L holds iff s ≥ θ, where θ = w_1 + ζ(1 − w_1).

(b) For s ∉ T: the top bidder is the first-ranked other, v_(1) = w_1, and v_(2) = max(s, w_2) (the second-ranked is either i, and then s ≥ w_2, or the second-ranked other, and then w_2 ≥ s). L holds iff w_1 − x ≥ ζ(1 − x) with x = max(s, w_2), i.e. iff (1 − ζ)x ≤ w_1 − ζ. So "L fails" is the condition (1 − ζ)·max(s, w_2) > w_1 − ζ, whose truth is nondecreasing in s.

(c) Let P be the event that σ(i) < σ(j) for each of the m−2 first-ranked others j. P does not depend on s. Whenever i is among the top m−1, the rest of the top m−1 are exactly the m−2 first-ranked others, so i has the best priority among the top m−1 iff P.

By the rules: for s ∈ T, i wins iff s ≥ θ or P. For s ∉ T, i wins iff L fails, s ∈ B and P.

If P is false, W_i = T ∩ [θ, 1], an intersection of up-sets. If P is true, W_i contains T, and W_i \ T = {s ∉ T : L fails at s} ∩ B. Take s ∈ W_i and s' > s. If s' ∈ T then s' ∈ W_i. If s' ∉ T then s ∉ T, L fails at s hence at s' by (b), and s' ∈ B as B is an up-set; so s' ∈ W_i. ∎

**Lemma 5 (DSIC, ex-post IR, feasible, for every realisation).** For every (U, σ): exactly one bidder wins; bidding one's value is a dominant strategy; the winner pays at most his bid and the others pay nothing.

*Proof.* The rules name exactly one winner. Fix i, v_{−i}, and a true value v_i. If W_i is empty, i never wins and never pays, whatever he bids. Otherwise the price p_i = inf W_i does not depend on i's bid, and by Lemma 4 every bid above p_i wins and every bid below p_i loses. If v_i > p_i, the truthful bid wins and yields v_i − p_i > 0; any other bid yields v_i − p_i or 0. If v_i < p_i, the truthful bid loses and yields 0; any winning bid yields v_i − p_i < 0. If v_i = p_i every bid yields 0. So truth is dominant and the truthful utility is ≥ 0. A winner's own bid lies in W_i, so p_i ≤ v_i. ∎

Consequently q_i(v) = P_{U,σ}(i wins at v) and t_i(v) = E_{U,σ}[p_i·1{i wins at v}] form a DSIC, ex-post IR mechanism in the sense of Section 1.

## 6. Revenue

For a profile v and U ∈ (0,1] let ρ(v, U) be the expectation over σ of the winner's payment.

**Lemma 6.** For every v and U, with m = m(U):

(a) if m = 2: ρ(v, U) = v_(2);
(b) if m ≥ 3 and L fails: ρ(v, U) ≥ v_(m);
(c) if m ≥ 3 and L holds: ρ(v, U) ≥ v_(m) + c_m·ζ(U)·(1 − v_(2)).

*Proof.* Notation of Section 5 for the winner i.

A preliminary fact, for m ≥ 3: every s ∈ W_i satisfies s ≥ w_{m−1}. Indeed a winner is the top bidder or among the top m−1, in both cases among the top m−1; if s < w_{m−1}, the m−1 first-ranked others all have values > s and rank above i, so i is not among the top m−1. Moreover, if i is among the top m−1 at the profile v itself, then the (m−1)-th ranked other is the m-th ranked bidder overall, so w_{m−1} = v_(m). Hence in that case p_i ≥ v_(m).

(a) The winner is the top bidder and W_i = T, whose infimum is w_1 = v_(2).

(b) The winner is among the top m−1 at v, so p_i ≥ v_(m) for every σ.

(c) The winner is the top bidder i, so w_1 = v_(2) and w_{m−1} = v_(m). The event P of Lemma 4(c) says that i has the best priority within a fixed set of m−1 bidders (himself and the m−2 first-ranked others), so it has probability 1/(m−1). If P fails, W_i = T ∩ [θ, 1] and p_i ≥ θ = v_(2) + ζ(U)(1 − v_(2)). If P holds, p_i ≥ v_(m) by the preliminary fact. Therefore

    ρ(v, U) ≥ v_(m)/(m−1) + ((m−2)/(m−1))·(v_(2) + ζ(U)(1 − v_(2))) ≥ v_(m) + c_m ζ(U)(1 − v_(2)),

using v_(2) ≥ v_(m). ∎

**Lemma 7.** For δ ∈ [0,1],  ∫_{2/N}^{1} c_{m(U)}·ζ(U)·1{ζ(U) ≤ δ} dU = (δ − e^{−Λ_N})^+ / N.

*Proof.* By (Z1) and (Z2), {U ∈ (2/N,1] : ζ(U) ≤ δ} is empty if δ ≤ e^{−Λ_N} and is the interval (2/N, U_δ] with ζ(U_δ) = δ otherwise. By (Z3), c_{m(U)}ζ(U) = ζ′(U)/N except at finitely many points, and ζ is continuous and piecewise smooth, so the integral is (ζ(U_δ) − lim_{U↓2/N} ζ(U))/N = (δ − e^{−Λ_N})/N. ∎

**Theorem 8 (revenue of M_N).** For every N ≥ 2 and every v ∈ [0,1]^N the expected revenue R(v) of M_N satisfies

    R(v) ≥ mean(v) − e^{−Λ_N}·(1 − v_(2))/N ≥ mean(v) − ε_N·(1 − mean(v)),     ε_N = e^{−Λ_N}/(N−1).

Hence, by Lemma 1, M_N has loss ε_N for every marginal F and every joint law, and ε*_N ≤ ε_N.

*Proof.* R(v) = ∫_0^1 ρ(v, U) dU. The interval I_2 has length 2/N and each I_m, m ≥ 3, has length 1/N. By Lemma 6,

    R(v) ≥ (2/N) v_(2) + (1/N) Σ_{m=3}^{N} v_(m) + (1 − v_(2)) ∫_{2/N}^{1} c_{m(U)} ζ(U) 1{L} dU.      (1)

Let d = v_(1) − v_(2) ≤ 1 − v_(2). If v_(2) < 1, L is the event ζ(U) ≤ δ with δ = d/(1 − v_(2)) ∈ [0,1], and by Lemma 7 the last term of (1) equals (1 − v_(2))(δ − e^{−Λ_N})^+/N ≥ (d − e^{−Λ_N}(1 − v_(2)))/N. If v_(2) = 1 the last term of (1) is 0 = (d − e^{−Λ_N}(1 − v_(2)))/N, as d = 0. (For N = 2 the integral is empty, Λ_2 = 0, and the same bound holds because d ≤ 1 − v_(2).) So

    R(v) ≥ (2 v_(2) + Σ_{m≥3} v_(m) + v_(1) − v_(2))/N − e^{−Λ_N}(1 − v_(2))/N = mean(v) − e^{−Λ_N}(1 − v_(2))/N.

Finally N(1 − mean(v)) = Σ_k (1 − v_(k)) ≥ Σ_{k≥2} (1 − v_(k)) ≥ (N−1)(1 − v_(2)), so (1 − v_(2))/N ≤ (1 − mean(v))/(N−1). ∎

*Remark (the analysis of M_N is exact).* At v = (1, y, …, y) with y < 1 (and at each of its permutations) the lead event holds for every U > 2/N, the top bidder always wins, and he pays y when he has the best priority among the top m−1 and y + ζ(U)(1 − y) otherwise; so ρ(v,U) = y + c_m ζ(U)(1 − y), R(v) = y + (1 − y)(1 − e^{−Λ_N})/N, and (mean(v) − R(v))/(1 − mean(v)) = ε_N. The law that puts the value 1 on a uniformly random bidder and y on the others has equal marginals, so the loss of M_N is exactly ε_N: a better upper bound needs a different mechanism.

**Proof of Theorem 1 and the Corollary.** The lower bound is Theorem L2 and the upper bound is Theorem 8. Taking logarithms: ln(1/ε*_N) ≥ Λ_N + ln(N−1) = N − 1 − (H_{N−1} − ln(N−1)), and ln(1/ε*_N) < N. The sequence H_n − ln n decreases from 1 (n = 1) to γ. ∎

Where the exponent comes from. Lower bound: one bidder with an equal-revenue value on [x,1] is worth x(1 + ln(1/x)) on average but pays at most x, and the seller needs 1/N of the first from him: this fails once ln(1/x) > N − 1. Upper bound: the second-price part and the lotteries collect everything except the top bidder's lead, (v_(1) − v_(2))/N; the lead is collected by a price v_(2) + ζ(U)(1 − v_(2)) whose markup is spread log-uniformly, at a cost in probability of 1/N per unit of ln(markup) and a little more (the factor 1/c_m) because the top bidder already holds a 1/(m−1) share of each lottery. With total probability 1 the log-range of markups is Λ_N = N − 1 − H_{N−1}.

## 7. Two bidders: ε*_2 = 1

Upper bound: Theorem 8 with N = 2 (second-price auction, ε_2 = 1).

Lower bound, first proof: Theorem L2(b), ε*_2 ≥ ℓ_2 = 1. The hard marginals are equal-revenue laws on [x,1] with x close to 1.

Lower bound, second proof (uses neither independence nor a particular marginal; it is the argument that the linear programs for N = 2 led to). Let (q, t) be DSIC and ex-post IR for N = 2 with loss ε. By Lemma 1′ we may assume it is anonymous with R(v) ≥ mean(v) − ε(1 − mean(v)) = 1 − (1+ε)(1 − mean(v)) for all v. Write a(s|y) = q_1(s, y) = q_2(y, s).

(i) Let D ∈ (0,1) and x, y ∈ [1−D, 1]. By IR, R(x,y) ≤ x a(x|y) + y a(y|x) ≤ a(x|y) + a(y|x), and R(x,y) ≥ 1 − (1+ε)D. So a(x|y) + a(y|x) ≥ 1 − (1+ε)D.

(ii) At the profile (1, y): by Lemma 2 for bidder 1 and IR for bidder 2, R(1,y) ≤ a(1|y) − ∫_0^1 a(s|y) ds + y a(y|1) ≤ 1 − ∫_0^1 a(s|y) ds, using a(1|y) + a(y|1) ≤ 1. Also R(1,y) ≥ 1 − (1+ε)(1−y)/2. So ∫_0^1 a(s|y) ds ≤ (1+ε)(1−y)/2.

(iii) Integrate (ii) over y ∈ [1−D,1]: ∫_{1−D}^1 ∫_{1−D}^1 a(s|y) ds dy ≤ (1+ε)D²/4. By the symmetry of the square and (i), the same double integral equals (1/2)∫∫ (a(s|y) + a(y|s)) ds dy ≥ (D²/2)(1 − (1+ε)D). Hence 1 − (1+ε)D ≤ (1+ε)/2 for every D ∈ (0,1), and D → 0 gives ε ≥ 1. ∎

## 8. Standard mechanisms: the best loss is exactly 1/(N−1)

Upper bound. For the second-price auction R(v) = v_(2), and (N−1)v_(2) + 1 ≥ Σ_i v_i = N·mean(v), i.e. v_(2) ≥ mean(v) − (1 − mean(v))/(N−1). By Lemma 1 its loss is at most 1/(N−1).

Lower bound. Let (q, t) be standard, DSIC, ex-post IR with loss ε. By Lemma 1′ we may assume it is anonymous, standard, with R(v) ≥ mean(v) − ε(1 − mean(v)) for all v. Fix y ∈ (0,1) and let G(s) = q_1(s, y, …, y), nondecreasing by Lemma 2. For s > y bidder 1 is the only highest bidder, so the others get nothing and by IR pay at most 0; by Lemma 2, R(s, y, …, y) ≤ s G(s) − ∫_0^s G. Let G_+ = lim_{s↓y} G(s).

- s ↓ y: s G(s) ≥ R(s, y,…,y) ≥ mean − ε(1 − mean) → y − ε(1−y). So y G_+ ≥ y − ε(1−y).
- s = 1: R(1, y,…,y) ≤ G(1) − ∫_y^1 G ≤ 1 − (1−y) G_+ ≤ 1 − (1−y)(1 − ε(1−y)/y) = y + ε(1−y)²/y, while R(1, y,…,y) ≥ y + (1−y)/N − ε(N−1)(1−y)/N.

Dividing the resulting inequality by 1 − y: ε(1−y)/y + ε(N−1)/N ≥ 1/N, i.e. ε ≥ 1/(N − 1 + N(1−y)/y). Let y ↑ 1: ε ≥ 1/(N−1). ∎

## 9. Programs and outputs

The proofs above do not depend on any program. The programs are independent checks and evidence. The source files are: [mechanism.py](src/mechanism.py), [verify_mechanism.py](src/verify_mechanism.py), [check_lower.py](src/check_lower.py), [bounds_table.py](src/bounds_table.py), [lp_grid.py](src/lp_grid.py), [lp_sym.py](src/lp_sym.py), [lp_cone.py](src/lp_cone.py), [lp_evidence.py](src/lp_evidence.py). Outputs as run: [verify_mechanism.txt](out/verify_mechanism.txt), [check_lower.txt](out/check_lower.txt), [bounds_table.txt](out/bounds_table.txt), [lp.txt](out/lp.txt).

Run the commands below from the repository root with Python 3, NumPy and SciPy.

| program | what it does | output page |
|---|---|---|
| `src/mechanism.py` | the allocation rule of M_N only (no payment formula) | |
| `src/verify_mechanism.py` | derives thresholds from the rule by bisection; checks monotonicity, DSIC, IR and one winner per realisation (N = 3..6); computes R(v) by quadrature and checks Theorem 8 on random and adversarial profiles (N = 3,4,5,6,8); checks the exactness remark; cross-checks the σ-averaging against all N! orders; checks that the same test rejects the second-price auction | `out/verify_mechanism.txt` |
| `src/check_lower.py` | Proposition L1 on grids: the revenue-maximal DSIC, IR mechanism against independent equal-revenue values earns 1 − (1−x)^N, at most N·x; the same program exceeds the bound for a law that is not equal-revenue | `out/check_lower.txt` |
| `src/bounds_table.py` | the bounds of Theorem 1 for N up to 100: closed form, sharper form ℓ_N with its maximiser x, and ε_N | `out/bounds_table.txt` |
| `src/lp_grid.py`, `src/lp_sym.py` | grid linear programs: exact optimum over DSIC, IR mechanisms on a finite value grid, a relaxation, so its value must not exceed ε_N (a falsification test of Theorem 8); with the option `standard`, the same for standard mechanisms (Proposition 3) | `out/lp.txt` |
| `src/lp_cone.py` | scaling-limit linear program near (1,…,1) (evidence on the constant only) | `out/lp.txt` |
| `src/lp_evidence.py` | runs every LP case quoted and writes `out/lp.txt` | `out/lp.txt` |

Commands and expected last lines:

    python3 src/verify_mechanism.py     ->  ALL CHECKS PASSED                      (about 3 minutes)
    python3 src/check_lower.py          ->  LOWER-BOUND STEP CONFIRMED ON GRIDS    (seconds)
    python3 src/bounds_table.py         ->  table, then the limit e^(1+gamma)      (seconds)
    python3 src/lp_grid.py              ->  GRID LP CONSISTENT WITH UPPER BOUND    (about 20 seconds)
    python3 src/lp_evidence.py          ->  END OF LP EVIDENCE                     (about 10 minutes)

## 10. What is proved and what is not

Proved: Theorem 1 and its Corollary for every N ≥ 2; ε*_2 = 1; the loss of M_N is exactly ε_N = e^{−Λ_N}/(N−1); the best standard mechanism has loss exactly 1/(N−1).

Not proved: the constant. For N ≥ 3 the value of ε*_N is known only within the factor ε_N/ℓ_N between the two bounds of Theorem 1 (3.39 at N = 3, 4.36 at N = 4, tending to e^{1+γ} ≈ 4.84). Whether lim e^N ε*_N exists, and whether M_N is optimal for some N ≥ 3, are open here. See `answer.md` for the numerical evidence, which is not a proof.
