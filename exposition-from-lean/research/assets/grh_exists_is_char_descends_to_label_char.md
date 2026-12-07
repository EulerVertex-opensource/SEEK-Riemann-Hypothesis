---
type: lemma
title: "A character with prescribed Shintani descents for an irreducible label"
status: draft
source:
  kind: note
depends_on: [grh_exists_torus_induced_descends_to, grh_rank_inner_green_cuspidal_mul_mu, grh_rank_inner_mul_eq_rank_inner_skew, grh_gap_block_average_mul_mu, grh_green_tau_eq]
uses_definitions: [grh_descends_to, grh_theta_char_2, grh_label_char, grh_fin_mean, grh_green_tau, grh_hall_skew, grh_is_char_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_isChar_descendsTo_labelChar"
  module: "Lib.LocalGL.Shintani.ShintaniLifting"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Shintani/ShintaniLifting.lean"
  lines: "57-116"
  statement_hash: "09821ee52d7a"
  proof_hash: "19757427113c"
---

## Statement

Let $`k`$ and $`k'`$ be finite fields, let $`K`$ be a field, and let $`r\in\mathbb N`$. Give $`k'`$ a $`k`$-algebra structure and give $`K`$ compatible $`k`$- and $`k'`$-algebra structures, so the map $`k\to K`$ is the composite through $`k'`$. Assume $`K`$ is algebraically closed and let $`T\colon K\to\mathbb C`$ be an injective multiplicative character. Let $`L`$ be a finite field with a $`k`$-algebra structure, let $`P\in k[X]`$, and let $`x\in K`$. Suppose $`P`$ is irreducible, monic, and squarefree, has degree $`r`$ and nonzero constant term, vanishes at $`x`$ under evaluation through $`k\to K`$, and satisfies $`[L:k]=r`$ in the sense that the field extension $`L/k`$ has that degree.

Set $`q=|k|`$ and let $`P_{k'}`$ be the polynomial obtained by mapping the coefficients of $`P`$ to $`k'`$. Write $`\theta_{M,y}`$ for the [character from a chosen exponent](../definitions/grh_theta_char_2.md) attached to $`T`$, $`M`$ and $`y`$: the character $`T^a`$ for a chosen natural exponent $`a`$ satisfying $`T(y)=\exp(2\pi i/(M-1))^a`$ when such an exponent exists. Over a field $`F`$, write $`C_{\eta,F}`$ for the Green function $`(\beta_{\eta,F}\mu_F)*\mathbf 1`$, where $`\beta_{\eta,F}`$ sums $`\eta`$ over the roots in $`K`$ of the characteristic polynomial with multiplicity, $`\mathbf 1`$ is the constant function on all similarity classes of endomorphisms, and $`\mu_F`$ is its inverse for the Hall product $`*`$. The Hall product sums over invariant subspaces, evaluating the first factor on the restriction and the second on the quotient. Products with $`\mu_F`$ in the displayed formula and descents are pointwise. Write $`\Xi_{P_{k'}}`$ for the [label character](../definitions/grh_label_char.md) of $`P_{k'}`$ attached to $`T`$. It is the Hall product over the monic irreducible factors $`S`$ of $`P_{k'}`$, with multiplicity, of $`(-1)^{\deg S}`$ times the rank-$`\deg S`$ part of $`C_{\theta_{|k'|^{\deg S},y_S},k'}`$, where $`y_S`$ is the chosen root of $`S`$ and the rank part is zero in other dimensions.

There exists a function $`\Phi\colon \mathrm{GL}_r(k')\rtimes\mathrm{Gal}(k'/k)\to\mathbb C`$ on the semidirect product that is the character of a finite-dimensional complex representation and satisfies both
```math
\Phi\text{ descends to }C_{\theta_{q^r,x},k}\mu_k\text{ over }k
\qquad\text{and}\qquad
\Phi\text{ descends to }(-1)^r\Xi_{P_{k'}}\mu_{k'}\text{ over }k'.
```
The Galois group acts entrywise on matrices. For $`k_0=k`$ or $`k'`$, the assertion that $`\Phi`$ [descends](../definitions/grh_descends_to.md) to $`H`$ over $`k_0`$ means the following. For every $`\sigma\in\mathrm{Gal}(k'/k)`$ whose fixed elements in $`k'`$ are exactly the image of $`k_0`$, every $`s`$ in the semidirect product, and every $`\gamma\in\mathrm{GL}_r(k_0)`$, if $`s`$ projects to $`\sigma`$ and $`s^{\mathrm{ord}(\sigma)}=(\iota_{k_0}(\gamma),1)`$, then $`\Phi(s)`$ is the value of $`H`$ on the similarity class of $`\gamma`$. Here $`\iota_{k_0}`$ maps matrix entries along $`k_0\to k'`$.

## Proof

Put $`m=[k':k]`$, $`b=\gcd(r,m)`$, $`d=r/b`$, and $`e=m/b`$. Irreducibility gives $`r>0`$. The cardinality formula for a finite-dimensional vector space over a finite field gives $`|k'|=q^m`$. Let $`N=k'(x)\subset K`$. Write $`F`$ for the $`q`$-power Frobenius of $`k'`$ and $`\varphi`$ for the $`q`$-power Frobenius of $`N`$. The powers $`F^h`$ for $`0\le h< m`$ enumerate $`\mathrm{Gal}(k'/k)`$, since the Frobenius generates the Galois group of an extension of finite fields.

The two root-period facts, Frobenius iterates fixing a root and equality of Frobenius iterates of a root, say that the roots $`x^{q^a}`$ are indexed distinctly by $`a`$ modulo $`r`$ and that $`x^{q^h}=x`$ exactly when $`r\mid h`$. Each $`x^{q^a}`$ is a root because $`q`$-power Frobenius fixes the coefficients of $`P`$, and the $`r`$ distinct roots exhaust its degree. Over $`k'`$, the Frobenius acts on these exponents by adding $`m`$ modulo $`r`$. Its orbits are the residue classes modulo $`b`$, and each has size $`d`$, the least positive $`v`$ with $`r\mid mv`$. Applying the same root-period fact over $`k'`$ to the monic irreducible factor containing any given root shows that the size of that root's orbit is the factor's degree. Thus the orbits are exactly the root sets of the monic irreducible factors of $`P_{k'}`$. The mapped polynomial is a label since labels are preserved under field extension, so each factor occurs once and has nonzero constant term. Index the factors as $`S_0,\ldots,S_{b-1}`$ and choose exponents $`0\le a_j< r`$ with $`x^{q^{a_j}}`$ a root of $`S_j`$. The residues of the $`a_j`$ modulo $`b`$ are distinct. The factor with root $`x`$ is the minimal polynomial of $`x`$ over $`k'`$, so $`[N:k']=d`$. The tower formula now gives
```math
[N:k]=md=re,\qquad |N|=q^{re}.
```
Since $`[L:k]=r`$ divides $`[N:k]`$, the embedding criterion for finite fields (an extension whose degree divides that of another embeds into it) gives a $`k`$-algebra embedding $`\psi\colon L\to N`$. Its image has $`q^r`$ elements, so $`\varphi^r`$ fixes it pointwise.

Write $`A=k'\otimes_k L`$. For each natural number $`a`$ define a $`k'`$-algebra map $`\chi_a\colon A\to N`$ by
```math
\chi_a(c\otimes\ell)=c\,\varphi^{-a}(\psi(\ell)).
```
This is the map given by the universal property of the tensor product, applied to the given inclusion of $`k'`$ and the $`k`$-algebra map $`\varphi^{-a}\circ\psi`$. For $`0\le j< b`$ and $`0\le i< e`$, set $`n_{ji}=a_j+ri`$. These integers give each residue modulo $`m`$ exactly once. Indeed, a congruence $`n_{ji}\equiv n_{j'i'}\pmod m`$ first gives $`a_j\equiv a_{j'}\pmod b`$, hence $`j=j'`$. It then gives $`e\mid i-i'`$ since $`\gcd(r/b,m/b)=1`$, hence $`i=i'`$. There are $`be=m`$ pairs. For all $`t\in A`$ one has
```math
\chi_0\bigl((F^{n_{ji}}\otimes\mathrm{id}_L)t\bigr)=\varphi^{n_{ji}}\bigl(\chi_{a_j}(t)\bigr).
```
On $`c\otimes\ell`$ the right-hand side is $`F^{n_{ji}}(c)\,\varphi^{ri}(\psi(\ell))=F^{n_{ji}}(c)\psi(\ell)`$, which is the left-hand side. Additivity extends the identity to $`A`$.

The map $`E\colon A\to\prod_{j=0}^{b-1}N`$ with coordinates $`\chi_{a_j}`$ is an isomorphism of $`k'`$-algebras. To prove injectivity, take a $`k`$-basis $`(\beta_h)_{h=1}^m`$ of $`k'`$ with trace-dual basis $`(\beta_h^*)_{h=1}^m`$. This dual basis exists because finite-field extensions are separable. Write $`t=\sum_h\beta_h^*\otimes\ell_h`$. The trace formula as a sum over Galois automorphisms gives, for each $`h`$,
```math
\begin{aligned}
\sum_{\tau\in\mathrm{Gal}(k'/k)}
\chi_0\bigl((\tau\otimes\mathrm{id}_L)(t(\beta_h\otimes1))\bigr)
&=\sum_{p=1}^{m}\mathrm{Tr}_{k'/k}(\beta_p^*\beta_h)\,\psi(\ell_p)\\
&=\psi(\ell_h).
\end{aligned}
```
If $`E(t)=0`$, then $`E(t(\beta_h\otimes 1))=0`$ since $`E`$ is multiplicative. Enumerating the automorphisms in this sum by the $`F^{n_{ji}}`$ and using the preceding identity shows that every summand vanishes. Thus all $`\psi(\ell_h)`$ vanish, and the injectivity of $`\psi`$ gives $`t=0`$. Both sides of $`E`$ have $`k'`$-dimension $`r`$, since $`\dim_{k'}A=[L:k]=r`$ and $`bd=r`$. This proves surjectivity. On units $`E`$ gives a bijection $`A^\times\to(N^\times)^b`$. If $`u_j=\chi_{a_j}(t)`$ are the coordinates of a unit $`t`$, then $`E`$ intertwines left multiplication by $`t`$ on $`A`$ with the direct sum of the multiplication operators by $`u_j`$ on $`N`$. Hence those operators have the same similarity class by the equality of similarity classes under an intertwining isomorphism.

We next compute a Hall inner product over $`k'`$. Write $`[g]`$ for the similarity class of $`g`$ and $`M_v`$ for multiplication by $`v`$ over $`k'`$. In this computation put $`\mu=\mu_{k'}`$, $`\eta_j=\theta_{|N|,x^{q^{a_j}}}`$, and let $`\langle H,B\rangle_n`$ be the rank-$`n`$ pairing, the average of $`\overline{H([g])}B([g])`$ over $`g\in\mathrm{GL}_n(k')`$. An [average](../definitions/grh_fin_mean.md) $`\mathbb E`$ below is uniform over the indicated finite set. For any product $`c`$ of $`h`$ of the factors $`S_j`$, indexed by a subset $`J`$, we claim that for every Hall function $`B`$ over $`k'`$,
```math
(-1)^{hd}\langle\Xi_c,B\mu\rangle_{hd}
=\mathbb E_{(u_j)_{j\in J}\in(N^\times)^J}
\left[\overline{\prod_{j\in J}\eta_j(u_j)}\,B\left(\left[\bigoplus_{j\in J}M_{u_j}\right]\right)\right].
```
For $`c=1`$, the Hall unit is $`1`$ in dimension zero. There is one automorphism in dimension zero, its Möbius value is $`1`$, and the tuple on the right is empty. Both sides are therefore $`B`$ evaluated at the zero-dimensional class.

For the induction step, prepend a factor $`S_j`$ to a product $`c`$ with $`h`$ factors. By multiplicativity of $`c\mapsto\Xi_c`$ and the label character of a monic irreducible polynomial, $`\Xi_{S_jc}=\tau_{S_j}*\Xi_c`$, where $`\tau_{S_j}`$ is the [Green class function](../definitions/grh_green_tau.md) of $`S_j`$. By [Green's class function from any root](./grh_green_tau_eq.md) at the selected root $`x^{q^{a_j}}`$, $`\tau_{S_j}`$ is $`(-1)^d`$ times the rank-$`d`$ part of $`C_{\eta_j,k'}`$, since $`|k'|^d=|N|`$. It vanishes outside rank $`d`$. The adjunction between Hall multiplication and the rank-$`d`$ [skew](../definitions/grh_hall_skew.md), the [rank pairing for multiplication by a function supported in one dimension](grh_rank_inner_mul_eq_rank_inner_skew.md), gives
```math
\langle\Xi_{S_jc},B\mu\rangle_{d+hd}
=\langle\Xi_c,\tau_{S_j}{}^{\perp}_d(B\mu)\rangle_{hd}.
```
For a similarity class $`a`$, let $`B_a([g])=B([g]\oplus a)`$, where the sum of classes means the class of the direct sum of representatives. By the definition of the skew and [the block-average identity for products](grh_gap_block_average_mul_mu.md) with $`\mu`$,
```math
\begin{aligned}
\bigl(\tau_{S_j}{}^{\perp}_d(B\mu)\bigr)(a)
&=(-1)^d\mu(a)\,\langle C_{\eta_j,k'},B_a\mu\rangle_d\\
&=(-1)^d\mu(a)\,\mathbb E_{v\in N^\times}\bigl[\overline{\eta_j(v)}\,B([M_v]\oplus a)\bigr].
\end{aligned}
```
The first equality uses only rank-$`d`$ values of $`\tau_{S_j}`$, and conjugation fixes its sign. The second uses the [Green cuspidal pairing as a mean over extension-field units](grh_rank_inner_green_cuspidal_mul_mu.md) with $`N\hookrightarrow K`$ and $`[N:k']=d`$. Thus the skew function is $`(-1)^d\mu`$ times the Hall function given by the last average. After multiplication by $`(-1)^{d+hd}`$, the remaining sign is $`(-1)^{hd}`$. Apply the induction hypothesis to that Hall function. The two averages combine into the average over the enlarged tuple by the iterated mean on a product and reindexing. The endomorphism evaluated by $`B`$ is the direct sum of the new operator and the previous ones, since a linear identification of the sum of their spaces intertwines these operators. This proves the claim.

Set $`\theta=\theta_{q^r,x}`$, let $`\iota_N\colon N\hookrightarrow K`$ denote inclusion, and put $`\lambda=\iota_N\circ\chi_0\colon A\to K`$. For $`t\in A^\times`$ define
```math
D(t)=\prod_{\tau\in\mathrm{Gal}(k'/k)}(\tau\otimes\mathrm{id}_L)(t).
```
If $`E(t)=(u_j)_j`$, the Frobenius identity and the enumeration by $`n_{ji}`$ give
```math
\chi_0(D(t))
=\prod_{j=0}^{b-1}\prod_{i=0}^{e-1}\varphi^{a_j+ri}(u_j)
=\prod_{j=0}^{b-1}\left(u_j^{\sum_{i=0}^{e-1}(q^r)^i}\right)^{q^{a_j}}.
```
Put $`Q=q^r`$, $`Q'=|N|=Q^e`$, and $`s=\sum_{i=0}^{e-1}Q^i`$. Since $`q\ge2`$, $`r\ge1`$, and $`e\ge1`$, we have $`Q\ge2`$ and $`Q'\ge2`$, so $`Q-1\ge1`$ and $`Q'-1\ge1`$, and the geometric-sum identity gives $`(Q-1)s=Q^e-1=Q'-1`$. Since $`P(x)=0`$ and $`P`$ has nonzero constant term, we have $`x\ne0`$ (as $`k\to K`$ is injective); cancelling $`x`$ from $`x^{q^r}=x`$ gives $`x^{Q-1}=1`$. Likewise, each $`u_j\in N^\times`$ lies in a multiplicative group of order $`Q'-1`$, so $`u_j^{Q'-1}=1`$ in $`N`$ by Lagrange's theorem, and hence in $`K`$ through the inclusion $`\iota_N`$ (with elements of $`N`$ viewed in $`K`$ in character arguments below). In particular, $`u_j`$ and $`u_j^s`$ are nonzero in $`K`$.

Set $`\zeta_Q=\exp(2\pi i/(Q-1))`$ and $`\zeta_{Q'}=\exp(2\pi i/(Q'-1))`$, which are primitive $`(Q-1)`$-th and $`(Q'-1)`$-th roots of unity in $`\mathbb C`$, respectively, and satisfy $`\zeta_{Q'}^s=\zeta_Q`$ because $`Q'-1=(Q-1)s`$. Since $`T`$ is a multiplicative character, $`T(x)^{Q-1}=T(x^{Q-1})=T(1)=1`$, so $`T(x)`$ is a natural power of $`\zeta_Q`$. Hence the chosen natural exponent $`\alpha`$ in the definition of $`\theta=\theta_{Q,x}=T^\alpha`$ satisfies $`T(x)=\zeta_Q^\alpha`$. Raising both sides to the power $`q^{a_j}`$ gives
```math
T(x^{q^{a_j}})=T(x)^{q^{a_j}}=\zeta_Q^{q^{a_j}\alpha}=\zeta_{Q'}^{sq^{a_j}\alpha}.
```
This exhibits the natural number $`sq^{a_j}\alpha`$ as a witness for the exponent predicate of $`\eta_j=\theta_{Q',x^{q^{a_j}}}=T^{\alpha_j}`$, so the chosen exponent $`\alpha_j\in\mathbb N`$ satisfies $`\zeta_{Q'}^{\alpha_j}=T(x^{q^{a_j}})=\zeta_{Q'}^{sq^{a_j}\alpha}`$. Because $`\zeta_{Q'}`$ is a primitive $`(Q'-1)`$-th root of unity, it follows that
```math
\alpha_j\equiv sq^{a_j}\alpha\pmod{Q'-1}.
```
Since $`T(u_j)^{Q'-1}=T(u_j^{Q'-1})=T(1)=1`$, writing $`\alpha_j`$ and $`sq^{a_j}\alpha`$ with their common remainder modulo $`Q'-1`$ shows that $`T(u_j)^{\alpha_j}=T(u_j)^{sq^{a_j}\alpha}`$. As $`u_j`$ and $`u_j^s`$ are nonzero in $`K`$, the definitions $`\theta=T^\alpha`$ and $`\eta_j=T^{\alpha_j}`$ together with multiplicativity of $`T`$ yield
```math
\eta_j(u_j)
=T(u_j)^{\alpha_j}
=T(u_j)^{sq^{a_j}\alpha}
=\bigl(T(u_j^s)^\alpha\bigr)^{q^{a_j}}
=\theta\left(u_j^{\sum_{i=0}^{e-1}(q^r)^i}\right)^{q^{a_j}}.
```
Multiplicativity of $`\theta`$ and the formula for $`\chi_0(D(t))`$ therefore give $`\theta(\lambda(D(t)))=\prod_j\eta_j(u_j)`$.

Take $`X=(-1)^r\Xi_{P_{k'}}\mu`$. For every Hall function $`B`$, the reality of $`\mu`$ (its values are fixed by complex conjugation) gives $`\langle X,B\rangle_r=(-1)^r\langle\Xi_{P_{k'}},B\mu\rangle_r`$. Apply the proved average formula with all $`b`$ factors. Reindex it by the bijection on units induced by $`E`$, using the invariance of the mean under a bijection. The intertwining of multiplication operators and the character identity just proved give
```math
\langle X,B\rangle_r
=\mathbb E_{t\in A^\times}\left[\overline{\theta(\lambda(D(t)))}\,B([M_t])\right],
```
where $`M_t`$ here is multiplication by $`t`$ on $`A`$ over $`k'`$. This is the pairing hypothesis for $`X`$ in the [Shintani descent of a character induced from tensor-product units](grh_exists_torus_induced_descends_to.md). Apply that theorem with $`[L:k]=r`$, the character $`\theta`$, and the $`k'`$-algebra map $`\lambda`$. It supplies a character $`\Phi`$ of the required semidirect product descending to $`C_{\theta,k}\mu_k`$ over $`k`$. The pairing identity gives the second descent for that same $`\Phi`$, to $`X`$ over $`k'`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Shintani/ShintaniLifting.lean#L57-L116)

```lean
/-- Let P over k be an irreducible label of degree r = [L:k] with root x in K. Some character of
GL_r(k') ⋊ Gal(k'/k) descends (`DescendsTo`) over k to C_θ·μ, θ = θ_x taken for |k|^r, and over
k' to (−1)^r Ξ_P·μ; here μ is the inverse of 𝟙, products pointwise. -/
lemma exists_isChar_descendsTo_labelChar [Finite L] (hP : Irreducible P) (hL : IsLabel r P) (hx :
  aeval x P = 0) (hn : finrank k L = r) : ∃ Φ : GalSemidirect k k' (Fin r) → ℂ, IsChar Φ ∧
  DescendsTo Φ (greenCuspidal k (thetaChar T (.card k ^ r) x)).mulMu ∧ DescendsTo
  Φ ((-1 : ℂ) ^ r • (labelChar T (P.map (algebraMap k k'))).mulMu) := by
  obtain ⟨rfl, i : IsIntegral k' x, Q, _, X, q⟩ := hL.2.2.1, .tower_top ⟨P, hL.1, hx⟩,
    @natCard_eq_pow_finrank k k', @finite_of_finite k' (k' ⊗[k] L),
    root_pow_card_pow_pred_eq_one hP hL.2.2.2 hx
  have D {S} {z : K} i s h a := (root_pow_card_pow_eq_self_iff (P := S) i s).symm.trans (Q ▸
    Nat.pow_mul _ _ a ▸ root_pow_card_pow_eq_self_iff hP (x := z) h)
  have G := adjoin.finrank i ▸ D (irreducible i) (by simp) hx
  obtain ⟨_, r, hr⟩ := finite_iff_finite.1 (adjoin.finiteDimensional i), (G _).1 dvd_rfl
  set N := k'⟮x⟯
  have ⟨g, a, ⟨c, d⟩, H⟩ := (hL.map k').induction_irreducible_mul K (p := fun n c ↦ c ∣ P.map _ →
    ∃ b, ∃ a : Fin b → ℕ,
    ((∀ z, aeval z c = 0 → ∃ j, ∃ v < finrank k' N, a j < P.natDegree ∧ z ^ .card k' ^ v = x ^ .card
    k ^ a j) ∧ b * finrank k' N = n) ∧ ∀ B, (-1) ^ n * rankInner n (labelChar T c) (mulMu B) =
    finMean fun u : _ → Nˣ ↦ (∏ j, conj (thetaChar T (.card N) (x ^ .card k ^ a j) (u j))) * B
    (simClassOf (LinearMap.mulLeft k' (u · |>.1)))) (by simp [simClassOf_eq_of_dim_zero, finMean,
    univ_eq_empty]) (fun S _ _ z m i o s ih h ↦ ?_) dvd_rfl
  obtain ⟨ψ⟩ := nonempty_algHom_of_finrank_dvd ⟨r, hn ▸ finrank_mul_finrank k k' N ▸ hr⟩
  let F := frobeniusAlgEquivOfAlgebraic k k'; let n (i : _ × Fin r) := a i.1 + P.natDegree * i.2
  let Φ := frobeniusAlgEquivOfAlgebraic k N
  let χ a := AlgHom.liftEquiv k k' L N (.comp ↑(Φ ^ a)⁻¹ ψ)
  have I i t : χ 0 (Algebra.TensorProduct.map (F ^ n i).toAlgHom (.id ..) t) = (Φ ^ n i) (χ (a i.1)
    t) := by induction t <;> simp [*]; simp +zetaDelta [smul_def', mul_pow, ← map_pow, ← hn]
  have b := Surjective.bijective_of_nat_card_le (f := (F ^ n ·))
    ((bijective_frobeniusAlgEquivOfAlgebraic_pow ..).2.forall.2 fun u ↦ (c (x ^ .card k ^ u.1) (by
    simpa [hx] using P.aeval_algHom_apply (frobeniusAlgHom .. ^ u.1) x)).elim fun j ⟨v, l, p, t⟩ ↦
    ⟨(j, ⟨_, Nat.div_lt_of_lt_mul (by nlinarith [u.2])⟩), .trans congr(F ^ $(Nat.mod_eq_of_modEq (by
    simpa only [root_pow_card_pow_eq_iff_modEq hP hx, Q, ← pow_mul, ← pow_add] using
      t) p ▸ Nat.mod_add_div ..))
    (by ext; simp [F])⟩) (by simp [↓card_aut_eq_finrank]; nlinarith [hP.natDegree_pos])
  let e := equivFinsuppOfBasisLeft (N := L) (finBasis k k').traceDual
  let π := AlgHom.pi (χ <| a ·)
  let E := π.toLinearMap.linearEquivOfInjective (fun t u h ↦ e.injective (by
    ext; exact ψ.injective (by simp_all [π, fun t i ↦ (by induction t <;> simp [*, e, add_mul,
      χ, ← sum_smul, -map_mul] : ψ (e t i) = ∑ τ : Gal(k'/k), χ 0 (map τ.toAlgHom
      (.id k L) (t * finBasis k k' i ⊗ₜ 1))), ← b.sum_comp]))) (by simp [*])
  peel 3 exists_torus_induced_descendsTo _ _ _ hn (N.val.comp (χ 0))
  refine this _ fun B ↦ .trans (by simp; ac_rfl) ((H B).trans (finMean_equiv ((mapEquiv ⟨E.toEquiv,
    map_mul π⟩).trans .piUnits) fun t ↦
    .symm congr($(?_) * B $(simClassOf_eq_of_equiv E (map_mul π _)))))
  simp_rw [← b.prod_comp, map_prod, AlgHom.comp_apply, I, Fintype.prod_prod_type]; congr!
  erw [thetaChar_eq_apply_norm_pow T q X Finite.one_lt_card (by rw [← pow_mul, ← hr]; simp) rfl
    (algebraMap_pow_card_pred_eq_one _)]
  simp [n, Φ, prod_range, prod_pow]; rfl
  have R := by simpa [s] using map_dvd (aeval z) h
  obtain ⟨d, ⟨e, w, rfl⟩, b, y, ⟨f, rfl⟩, H⟩ := by simpa [← G, Nat.dvd_right_iff_eq] using D i s R,
    exists_pow_card_pow_eq_of_root hP hx R, ih (.trans (by simp) h)
  use b + 1, cons e y, by simp [-Nat.card_eq_fintype_card]; grind [exists_pow_card_pow_eq_of_root],
    fun B ↦ ?_
  rw [pow_add, map_mul, labelChar_eq_greenTau T i m, rankInner_mul_eq_rankInner_skew
    greenTau_eq_zero_of_dim_ne, d, (funext fun a ↦ .trans ?_ congr((-1) ^
    finrank k' N * $(rankInner_greenCuspidal_mulMu _ N.val (B <| simClassOf <| ·.out.2.prodMap
    a.out.2)) * _) : skew _ _ _ = _), mul_assoc, H, finMean_equiv (consEquiv _) (by tauto)]
  simp [↓finMean_prod, finMean, prod_univ_succ, mul_sum, ↓sum_div, sum_comm (α := _ˣ)]; congr! 2
  simpa [field, ← pow_mul] using .inl (congrArg B ((exists_equiv_simClassOf_out _).rec fun f _ ↦
    (exists_equiv_simClassOf_out _).rec
    fun e _ ↦ simClassOf_eq_of_equiv (f.prodCongr e ≪≫ₗ consLinearEquiv _ fun _ ↦ _)))
  simp [mul_comm (finMean _), greenTau_eq i o s, d]; ac_rfl
```
