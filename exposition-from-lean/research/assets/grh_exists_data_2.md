---
type: lemma
title: "Existence of admissible data with many thick places"
status: draft
source:
  kind: note
depends_on: [grh_exists_prime_mod_eq_one_log_mem, grh_prime_inert_or_eq_mul, grh_q_eq_iff_legendre_sym_ne_neg_one, grh_place_class_place_of_int, grh_exists_three_term_free, grh_two_pow_dvd_n1, grh_n1_mul_d_dvd_m_omega, grh_chi_k_eq_one_of_mod_eq_one, grh_abs_norm_span_eq_mul_star, grh_exists_nat_cast_mem, grh_two_pow_le_of_pow_eq_one, grh_exists_mul_principal]
uses_definitions: [grh_data_2, grh_tower_deg, grh_parameters_2, grh_parameters_c, grh_parameters_m_omega, grh_parameters_place_class, grh_parameters_phi, grh_place_of_int, grh_prime_seven_mod_eight]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_data"
  module: "New.Data.DataExist"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/DataExist.lean"
  lines: "49-108"
  statement_hash: "db87e71d5045"
  proof_hash: "f936517c8f08"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md) with $`N_0,d\in\mathbb N`$, $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. Let $`\varepsilon\in\mathbb R`$ satisfy $`0<\varepsilon/6`$ and $`\varepsilon<1/100`$. For every sufficiently large real $`x`$, there exists an [admissible datum](../definitions/grh_data_2.md) $`D`$ over $`P`$, with exponent $`s`$, such that

```math
x_D=x,\qquad
\log(x_{1,D})=x^{\varepsilon/6},\qquad
(10^6\log x)^2\le\log(x_{1,D}),
```

```math
\log\log(b_D)=\varepsilon\log x,\qquad
\frac{3^{\ell(s)+5}2^s}{\log(b_D)}\le |\mathrm{Thick}|.
```

Here $`x_D`$, $`x_{1,D}`$, and $`b_D`$ are the scales of $`D`$, the exponentials of its stored real logarithmic scales. The set $`\mathrm{Thick}`$ of thick places of $`D`$ is a finite subset of the infinite places of $`E(P,s)`$. For $`s\in\mathbb N`$, the [tower degree](../definitions/grh_tower_deg.md) is $`3^{\ell(s)+5}2^s`$, where $`\ell(s)=\lfloor\log_3 s\rfloor`$ for $`s\ge1`$ and $`\ell(0)=0`$.

## Proof

Write $`a=\varepsilon/6`$, $`K=\mathbb Q(i\sqrt d)`$, $`H=h_K`$ for the class number, and $`Q=N_0d`$. The parameter conditions give $`N_0>0`$ and $`4\mid Q`$, so $`Q\ge4`$. Choose a natural number $`n>\max\{99Q/a,6\}`$. For $`t`$ sufficiently large put $`W=e^{at}`$ and assume

```math
\begin{gathered}
t\ge3,\qquad W\ge10^{12}t^2,\qquad W\ge2H+10^6,\qquad W\ge e^{10^{12}c(P)},\\
W\ge (N_0\cdot8019+2)10368^n t^{n+1},\qquad W\ge8019\cdot2^n n t.
\end{gathered}
```

Here $`c(P)`$ is the [parameter constant](../definitions/grh_parameters_c.md). These bounds hold eventually since $`e^{at}/t^j\to\infty`$ for every fixed natural $`j`$. Also take $`t`$ large enough for [the existence of a prime congruent to one in every sufficiently large logarithmic window](grh_exists_prime_mod_eq_one_log_mem.md) with fixed modulus base $`Q`$ and exponent bound $`n`$. At this $`W`$, the lemma gives a prime $`p\equiv1\pmod{Q^v}`$ with $`\log p\in[U,U+W]`$ whenever $`v\in\mathbb N`$, $`v>1`$, $`Q^v\le W^n`$, and $`U\in[W,W^n]`$.

Set the stored logarithmic scales $`(\log x_D,\log b_D,\log x_{1,D})=(t,W^6,W)`$. Take $`m=2^{u+1}`$ and $`r=3^{v+1}`$, with $`u,v\in\mathbb N`$, such that

```math
e^{t/2}\le m\le2e^{t/2},\qquad e^{5t}\le r\le3e^{5t}.
```

In each case the smallest power of the indicated base at least as large as the lower endpoint has the required form and satisfies the upper bound. Put $`s=22(u+1)`$. Since $`\log m\le t/2+\log2`$ and $`\log2\ge1/2`$, we have $`s\le22+22t\le32t`$. Further, $`2^s=m^{22}\ge e^{11t}\ge W`$ since $`a<11`$. Choose $`k\in\mathbb N`$ so that, with $`B_0=2^k`$,

```math
B_0^n\le\frac{2^s}{W}<2^n B_0^n.
```

Such $`k`$ exists by taking the largest $`k`$ with $`(2^n)^k\le 2^s/W`$. The size bound on $`s`$ and the choice of $`n`$ give

```math
2(s+6)\log Q\le(64t+12)Q\le76tQ< n\,a\,t.
```

Thus $`Q^{2(s+6)}\le W^n`$, and $`2^s\le Q^{2(s+6)}\le W^n`$. In particular $`B_0^n\le 2^s/W\le W^n`$, so $`B_0\le W`$. The modulus $`Q^{2(s+6)}`$ is $`M_\omega(s)^2`$, the square of the [residue-character order parameter](../definitions/grh_parameters_m_omega.md), and has exponent $`2(s+6)>1`$.

The stored scales satisfy the five scale conditions of an admissible datum. Indeed, $`\log(W^6)=6\log W=\varepsilon t`$. This is at least $`10^{12}c(P)`$ by the lower bound on $`W`$ and $`\log W\ge0`$. Its product with $`100`$ is at most $`t`$. The bounds $`10^6t\le W`$ and $`10^6W\le W^6`$ follow from the displayed lower bounds on $`W`$. The last condition holds with equality since $`6\log(\log x_{1,D})=6\log W=\log(\log b_D)`$.

To build the thick set, write $`C_s=3^{\ell(s)+5}`$, $`M=N_0C_s`$, and $`L=324s`$. Then $`N_1=N_1(P,s)=M2^s`$. Let $`\phi=\mathrm{cyc}_{2^{s+1}}`$ be the [reduction of the cyclotomic class](../definitions/grh_parameters_place_class.md) for the divisor $`2^{s+1}\mid N_1`$ supplied by [the divisibility](grh_two_pow_dvd_n1.md) of $`N_1(s)`$ by $`2^{s+1}`$. In the group $`\Phi(P,s)`$ of [infinite places](../definitions/grh_parameters_phi.md) put $`\sigma_-=\mathrm{cyc}^{-1}(-1)`$ and $`\gamma=\mathrm{cyc}^{-1}(M+1)`$, the [infinite places attached to these integers](../definitions/grh_place_of_int.md). Since $`M+1`$ is coprime to $`N_0`$, [the reduction of the place associated with a coprime integer](grh_place_class_place_of_int.md) identifies $`\phi(\gamma)`$ with the unit represented by $`M+1`$ modulo $`2^{s+1}`$. Its multiplicative order $`o`$ is positive in this finite unit group. Since $`M+1>1`$, $`o>0`$, and $`(M+1)^o\equiv1\pmod{2^{s+1}}`$, the [bound from a power congruence modulo a power of two](grh_two_pow_le_of_pow_eq_one.md) gives $`2^s\le(M+2)o`$.

Since $`s\ge1`$, we have $`C_s\le243(s+1)\le8019t`$. Also $`L\le10368t`$. Therefore

```math
(M+2)(LB_0)^n
\le (N_0\cdot8019+2)10368^n t^{n+1}\frac{2^s}{W}
\le 2^s
\le (M+2)o.
```

Cancel $`M+2>0`$ and apply [the existence of a large finite subset of a cyclic coset avoiding bounded three-term relations](grh_exists_three_term_free.md) with homomorphism $`\phi`$, elements $`\sigma_-,\gamma`$, and integers $`n,B_0,L`$. Here $`L>0`$ because $`s=22(u+1)`$. It gives a finite set $`T`$ with $`|T|\ge B_0^n/(nB_0^2)`$, each member of which has the form $`\sigma_-\gamma^j`$ for some $`j\in\mathbb N`$. Its third conclusion is exactly the required three-term condition. For $`0< i< j\le324s`$ and $`\sigma,\tau,\rho\in T`$, the equality $`\phi(\tau/\sigma)^j=\phi(\rho/\sigma)^i`$ implies $`\phi(\tau/\sigma)=1`$. For any natural divisor $`m'`$ of $`N_1`$ that divides $`M`$, the reduction $`\mathrm{cyc}_{m'}`$ modulo $`m'`$ sends $`\sigma_-`$ to $`-1`$ and $`\gamma`$ to $`1`$. This follows from [the reduction of the place associated with a coprime integer](grh_place_class_place_of_int.md) applied to $`-1`$ and $`M+1`$ and the congruence $`M+1\equiv1\pmod{m'}`$. The homomorphism consequently sends every element of $`T`$ to $`-1`$, as required by the other thick-set condition. Finally, $`2^s\le W2^nB_0^n`$, $`W^3\ge8019\cdot2^nnt`$, and $`B_0\le W`$ give

```math
\frac{3^{\ell(s)+5}2^s}{W^6}
=\frac{C_s2^s}{W^6}
\le\frac{8019t\,2^nB_0^n}{W^5}
\le\frac{B_0^n}{nW^2}
\le\frac{B_0^n}{nB_0^2}
\le|T|.
```

For each $`i\in\{0,\ldots,H\}`$ let $`U_i=10W^6+2iW`$. Since $`2(H+1)\le W`$, we have $`W\le U_i`$ and $`U_i+W\le10W^6+W^2\le11W^6\le W^n`$, using $`n\ge7`$ and $`W\ge11`$. Apply the prime lemma with exponent $`2(s+6)`$ to choose $`p_i\equiv1\pmod{M_\omega(s)^2}`$ with $`\log p_i\in[U_i,U_i+W]`$. These intervals are strictly ordered and disjoint since their left endpoints are spaced by $`2W`$. Hence the primes are distinct, and exponentiating their bounds gives $`e^{10W^6}\le p_i\le e^{11W^6}`$. [The divisibility](grh_n1_mul_d_dvd_m_omega.md) $`N_1d\mid M_\omega`$ gives $`p_i\equiv1\pmod{N_1d}`$. The original congruence also gives $`M_\omega(s)^2\mid p_i-1`$, with $`p_i-1`$ an ordinary nonnegative difference since $`p_i`$ is prime.

Since $`16\mid18480`$, $`18480\mid N_0`$, and $`N_0\mid 2(d+1)`$, cancellation of $`2`$ gives $`8\mid d+1`$. Thus $`d\equiv7\pmod8`$ and, by reduction modulo $`4`$, $`d\equiv3\pmod4`$. Together with the given primality of $`d`$, the first congruence supplies the [prime congruent to seven modulo eight](../definitions/grh_prime_seven_mod_eight.md) required by the residue-norm criterion. The second supplies the hypothesis for the prime-ideal decomposition and the principal-ideal norm formula. For each $`i`$, apply the [existence of a finite prime containing a given rational prime](grh_exists_nat_cast_mem.md) to the number field $`K`$ and the prime $`p_i`$ to obtain a prime ideal $`I_i`$ above $`p_i`$ in $`\mathcal O_K`$. The congruence modulo $`N_1d`$ gives $`\chi_K(p_i)=1`$ by [the value of the quadratic character on the residue class of one](grh_chi_k_eq_one_of_mod_eq_one.md). Thus [the characterization of prime residue-field norm by the quadratic character](grh_q_eq_iff_legendre_sym_ne_neg_one.md) gives absolute norm $`p_i`$ for $`I_i`$. This excludes the inert norm $`p_i^2`$ in [the description of prime ideals above a rational prime in a quadratic field](grh_prime_inert_or_eq_mul.md). Its other branch supplies a prime ideal $`J_i`$ of absolute norm $`p_i`$ such that $`(p_i)=I_iJ_i`$. Among the $`H+1`$ ideals $`I_i`$, two have the same class in the class group of order $`H`$, say $`[I_i]=[I_j]`$ with $`i\ne j`$. Since $`I_jJ_j=(p_j)`$, we have $`[I_i][J_j]=[I_j][J_j]=1`$, so $`I_iJ_j=(\alpha)`$ for some $`\alpha\in\mathcal O_K`$. Multiplicativity of the absolute ideal norm gives $`\mathrm N((\alpha))=p_ip_j`$. By the [absolute norm of a principal ideal in an imaginary quadratic field](./grh_abs_norm_span_eq_mul_star.md) this is $`\alpha\overline\alpha`$ in $`\mathcal O_K`$. Take $`(g_0,g_1)=(p_i,p_j)`$ and $`\pi_G=\alpha`$. The choices verify primality, both congruence or divisibility conditions, injectivity, the size intervals $`[(e^{W^6})^{10},(e^{W^6})^{11}]`$, and the norm identity.

For the remaining prime-window condition let $`U\in[100W^6,2^s]`$. Then $`U\in[W,W^n]`$. The same prime lemma with exponent $`2(s+6)`$ gives a prime congruent to $`1`$ modulo $`M_\omega(s)^2`$ with logarithm in $`[U,U+W]`$. Since $`W\le W^3=\sqrt{W^6}`$, this logarithm belongs to the required interval $`[U,U+\sqrt{\log b_D}]`$.

These data define an admissible datum $`D`$ over $`P`$ with $`\mathrm{Thick}=T`$. For $`x=e^t`$ we have $`x_D=x`$, $`\log(x_{1,D})=W=x^{\varepsilon/6}`$, and $`\log\log(b_D)=\log(W^6)=\varepsilon\log x`$. The bound $`W\ge10^{12}t^2`$ proves the required lower bound on $`\log(x_{1,D})`$, and the bound on $`|T|`$ gives the claimed inequality since $`\log(b_D)=W^6>0`$. Every sufficiently large real $`x`$ has this form with $`t=\log x`$ above all the fixed thresholds.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/DataExist.lean#L49-L108)

```lean
/-- Let 0 < ε < 1/100. For all large x there are admissible data with scale x, log x₁ = x^{ε/6}
≥ (10⁶ log x)², log log b = ε log x, and at least 3^c 2^s / log b thick places. -/
lemma exists_data P {ε : ℝ} (e0 : 0 < ε / 6) (e1 : ε < 1 / 100) : ∀ᶠ x in atTop, ∃ D : Data P,
    D.x = x ∧ log D.x₁ = x ^ (ε / 6) ∧ (1e6 * log x) ^ 2 ≤ log D.x₁ ∧
    log (log D.b) = ε * log x ∧ towerDeg D.s / log D.b ≤ #D.thick := by
  have ⟨n, h⟩ := exists_nat_gt (99 * P.N₀ * P.d / (ε / 6) ⊔ 6)
  have E (k : ℕ) := tendsto_exp_mul_div_rpow_atTop k _ e0
  have ev k c := E k (mem_atTop c)
  rw [← map_exp_atTop, eventually_map]
  filter_upwards [E 0 (exists_prime_modEq_one_log_mem (P.N₀ * P.d) n (by grind [Parameters])),
    ev 2 1e12, ev (n + 1)
    ((P.N₀ * 8019 + 2) * 10368 ^ n), mem_atTop 1, ev 0 (2 * classNumber P.K + 1e6), Ioi_mem_atTop 0,
    mem_atTop 2, ev 0 (1e12 * P.c).exp, ev 1 (8019 * 2 ^ n * n)] with x hg h3 hL lx h5 x0 _ hf hC
  simp_all [↓rpow_natCast, le_div_iff₀, div_lt_iff₀, ← exp_mul, mul_comm x]
  have N (x y : ℝ) (e : 1 ≤ x := by simp; bound) (h : 1 < y := by simp) := exists_nat_pow_near e h
  obtain ⟨⟨h, n0⟩, ⟨o, m1, m2⟩, e, r1, r2⟩ := h, N (x / 2).exp 2, N (5 * x).exp 3
  let s := (o + 1) * 22
  have s8 : s ≤ 32 * x := by simp [s, pow_le_iff_le_log, exp_pos] at *; nlinarith [log_two_gt_d9]
  have W0 := exp_pos (ε / 6 * x)
  have ⟨k, k1, k2⟩ := N (2 ^ s / _) (2 ^ n) ((one_le_div W0).2 (by
    grw [pow_mul, ← le_self_pow₀, ← m2, e1] <;> bound)) (mod_cast by grind)
  set W := exp (_ * x)
  have Y i j (h : i ≤ j := by lia) : W ^ i ≤ W ^ j := by bound
  have s6 := @pow_le_of_le_log ((P.N₀ * P.d) ^ ((s + 6) * 2)) W n W0 (by
    grw [log_pow, log_exp, ← mul_assoc, ← h, log_le_self] <;> simp [field]; grind)
  have s5 : 2 ^ s ≤ W ^ n := s6.trans' (mod_cast by gcongr <;> nlinarith only [P.lt_d, pos P.N₀])
  obtain ⟨hg, w2⟩ := hg _ (by lia) s6, Y 2 6
  simp [pow_mul, field] at hg k2
  choose i1 p hp hm l u using fun i : Fin (classNumber P.K + 1) ↦ have : 0 ≤ i * W ∧ (i + 1) * W * 2
    ≤ W ^ 2 := ⟨by bound, by grw [i.is_le]; nlinarith only [h5]⟩; And.intro this (hg (10 * W ^ 6
    + 2 * i * W) (by bound) (by nlinarith only [this, Y 7 n, w2, h5]))
  have hN i := (hm i).of_dvd (P.N₁_mul_d_dvd_M_omega.pow out)
  choose I J nI nJ eJ using fun i ↦ have := Fact.mk (hp i); (FinPlace.exists_natCast_mem P.K
      (p i)).imp fun w h ↦ (prime_inert_or_eq_mul w h).imp fun _ ↦
      (·.2.resolve_left (by simp [(q_eq_iff_legendreSym_ne_neg_one w h).2, sq,
      P.chiK_eq_one_of_modEq_one (hN i), (hp i).ne_one]))
  have ⟨i, j, ne, α, hα⟩ := exists_mul_principal (⟨_, eJ · |>.symm⟩)
  let M := P.N₀ * 3 ^ (Nat.log 3 s + 5)
  have := @Parameters.placeClass_placeOfInt P s (M + 1) (mod_cast by simp [M])
  have ⟨T, t1, t2, t⟩ := exists_three_term_free (P.placeClass P.two_pow_dvd_N₁) (P.placeOfInt s
    (-1)) (P.placeOfInt s (M + 1)) n (2 ^ k) (324 * s) (by lia) (le_of_mul_le_mul_left (.trans (by
    unfold M; norm_cast; grw [pow_add, Nat.pow_log_le_add_one]; rify
    grw [← (le_div_iff₀ W0).1 k1, lx, ← hL, s8, s8]; ring; rfl)
    (@two_pow_le_of_pow_eq_one (M + 1) (mod_cast by
    simp) _ s (orderOf_pos _) (this ▸ Units.ext_iff.1 (pow_orderOf_eq_one _)))) (pos _))
  refine ⟨⟨_, W ^ 6, W, s, _, _, s8, T, p ∘ ![i, j], α, ?_, ?_, ?_, ⟨o, rfl, rfl⟩, ⟨e, rfl⟩,
    fun _ k ↦ (by cases t1 · ·; simp [*, P.placeClass_placeOfInt isCoprime_one_left.neg_left,
    Units.ext_iff, (ZMod.natCast_eq_zero_iff M _).2 k]), t, ?_, ?_, fun _ ↦ (hm _).symm.dvd',
    (Fin.strictMono_iff_lt_succ.2 fun i ↦ by
    rify; grw [← log_lt_log_iff, u, ← l] <;> simp [(hp _).pos]; bound).injective.comp
    (by simpa), by
    simp [pow_le_iff_le_log, le_pow_iff_log_le, (hp _).pos, exp_pos]; grind, ?_, ?_⟩, ?_⟩ <;>
    simp [m2.le, r2.le, ← absNorm_span_eq_mul_star, ← hα, nI, nJ, hp, hN]
  simp [W]; and_intros <;> nlinarith only [e0, e1, w2, lx, h3, hf, h5]
  iterate 2 simpa [pow_succ']
  grw [← le_sqrt_of_sq_le w2]; intros
  apply hg <;> grind
  use by bound, by simp [W, field]
  grw [← t2, towerDeg, pow_add, Nat.pow_log_le_add_one]; simp; grw [k2, s8, pow_succ,
    pow_right_comm]
  field; grw [(lt_of_pow_lt_pow_left₀ n W0.le (by grw [← s5, pow_right_comm, k1]; bound) :), lx]
  nlinarith only [hC, Y 3 5]
```
