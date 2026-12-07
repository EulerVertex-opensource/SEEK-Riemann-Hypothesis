---
type: lemma
title: "Upper bound for the bad share of the regular representation"
status: draft
source:
  kind: note
depends_on: [grh_label_char_degree_bounds, lib_witt_vectors_char_p_components, lib_teichmuller_multiplicative, lib_irreducible_divides_x_qn_minus_x]
uses_definitions: [grh_good_tuples, grh_is_primitive_label, grh_label_char, grh_faithful_char, grh_label_idem, grh_tuple_idem, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "bad_share_le"
  module: "New.Trace.BadShare"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Trace/BadShare.lean"
  lines: "92-136"
  statement_hash: "3fdaab3038b6"
  proof_hash: "7ee3259bd689"
---

## Statement

Let $`n`$ and $`\iota`$ be finite sets, and let $`(k_w)_{w\in\iota}`$ be a family of finite fields. Let $`q,M,r,f\in\mathbb N`$ with $`M\ne0`$, and let $`\varepsilon,L\in\mathbb R`$. Assume that $`|k_w|=q`$ for every $`w\in\iota`$, that $`|n|=r`$ and $`|\iota|=f`$, and that

```math
1< r< q,\qquad \varepsilon\le1,\qquad \frac{1+M+2r}{q}\le\varepsilon,\qquad 2r(2r\log q+1)L\le f.
```

Let $`\mathcal G=\mathrm{Lab}^{\mathrm{good}}_{r,M}`$ be the finite set of [allowed polynomial tuples with a primitive label](../definitions/grh_good_tuples.md). A tuple $`\mathbf c=(c_w)_{w\in\iota}`$ belongs to $`\mathcal G`$ if every $`c_w\in k_w[X]`$ is monic and squarefree of degree $`r`$ with nonzero constant term, and for every $`w`$ and every $`x\in k_w`$ with $`x^M=1`$ one has $`c_w(x)\ne0`$. In addition, at least one $`c_w`$ is irreducible and has a root of multiplicative order $`q^r-1`$ in the algebraic closure of $`k_w`$.

Write $`G_w=\mathrm{GL}_n(k_w)`$ for the group of invertible matrices with rows and columns indexed by $`n`$, and put $`G=\prod_wG_w`$. For $`\mathbf c\in\mathcal G`$, let $`e_{\mathbf c}\in\mathbb C[G]`$ be the tuple idempotent. This is the tensor product of the local label idempotents $`e_{c_w}`$. If $`\Xi_{w,c_w}`$ is the [label character](../definitions/grh_label_char.md) $`\Xi_{c_w}`$ formed with the [chosen faithful multiplicative character](../definitions/grh_faithful_char.md) $`\omega_{k_w}`$ and evaluated on $`G_w`$, then its tensor product coefficient is

```math
\mathrm{coeff}_{(g_w)_w}(e_{\mathbf c})=
\prod_{w\in\iota}\frac{\Xi_{w,c_w}(1)}{|G_w|}\,\overline{\Xi_{w,c_w}(g_w)}.
```

At the identity of $`G`$ one has

```math
\mathrm{Re}\!\left(\mathrm{coeff}_1\!\left(1-\sum_{\mathbf c\in\mathcal G}e_{\mathbf c}\right)\right)
\le f\varepsilon+\exp(-L).
```

## Proof

Set $`Q=q^r`$, $`D=2r(2r\log q+1)`$, and $`m=(1-r/q)/Q`$. Since $`1< r< q`$, we have $`D>1`$ and $`0< m\le1/Q`$. The hypothesis on $`L`$ gives $`L\le f/D`$. If $`f=0`$, the existence condition in the definition of $`\mathcal G`$ makes $`\mathcal G`$ empty. The left-hand side is then $`1`$, and $`L\le0`$ gives $`1\le\exp(-L)`$. Henceforth take $`f>0`$.

For each $`w`$, let $`\mathcal A_w`$ consist of the monic degree-$`r`$ polynomials over $`k_w`$ that are squarefree, have nonzero constant term, and have no root $`x\in k_w`$ with $`x^M=1`$. There are $`Q`$ monic polynomials of degree $`r`$, since their $`r`$ coefficients below the leading term can be chosen freely. The set consisting of zero and the roots of $`X^M-1`$ in $`k_w`$ has at most $`1+M`$ elements by the polynomial root bound. For each such element $`a`$, a monic degree-$`r`$ polynomial vanishes at $`a`$ precisely when it is $`(X-a)B`$ for a monic polynomial $`B`$ of degree $`r-1`$, of which there are $`q^{r-1}`$.

A monic polynomial that fails squarefreeness has a repeated monic irreducible factor and can therefore be written as $`A^2B`$ with $`A`$ monic of positive degree and $`B`$ monic. If $`d=\deg B`$, then $`0\le d< r`$ and $`\deg A=\lfloor(r-d)/2\rfloor`$. For each $`d`$ in this range, the number of polynomials covered by these products is at most the number of pairs, namely $`q^{\lfloor(r-d)/2\rfloor+d}\le q^{r-1}`$. Indeed, the exponent is $`\lfloor(r+d)/2\rfloor\le r-1`$. Counting over the $`r`$ values of $`d`$ and adding the bound for the forbidden roots gives $`|\mathcal A_w|\ge Q-(1+M+r)q^{r-1}`$. Consequently,

```math
m|\mathcal A_w|\ge \left(1-\frac rq\right)\left(1-\frac{1+M+r}{q}\right)
\ge 1-\frac{1+M+2r}{q}\ge 1-\varepsilon.
```

The middle inequality follows by expanding the product and retaining its nonnegative cross term.

Let $`\mathcal P_w`$ be the set of primitive labels of degree $`r`$ over $`k_w`$, in the sense of [primitive labels](../definitions/grh_is_primitive_label.md), and let $`\mathcal B_w`$ be its complement among all monic degree-$`r`$ polynomials over $`k_w`$. Put $`N=Q-1`$. The algebraic closure of $`k_w`$ contains exactly $`\varphi(N)`$ elements of order $`N`$. To see this, if $`p`$ is the characteristic of $`k_w`$, then $`q`$ is a power of $`p`$ and $`X^Q-X`$ splits with derivative $`-1`$, so it has $`Q`$ distinct roots. Its $`N`$ nonzero roots are the roots of $`X^N-1`$ and form a multiplicative group of order $`N`$. This group is cyclic. Its exponent $`b`$ divides $`N`$ by Lagrange's theorem, and all its elements are roots of $`X^b-1`$, so the root bound gives $`N\le b`$. A finite abelian group has an element of order its exponent, obtained by multiplying elements of the maximal prime-power orders for the different primes dividing the exponent. Thus the group has a generator of order $`N`$, and exactly $`\varphi(N)`$ of its elements are generators.

For any element $`\xi`$ of order $`N`$, let $`P`$ be its monic minimal polynomial over $`k_w`$ and write $`d=\deg P`$. Since $`\xi^{q^r}=\xi`$, the [Frobenius criterion for roots of irreducible polynomials over a finite field](../library/lidl_finite_fields/assets/lib_irreducible_divides_x_qn_minus_x.md), applied to the minimal polynomial $`P`$ of $`\xi`$ over the field of $`q`$ elements, gives $`d\mid r`$. Applied with exponent index $`d`$, the same criterion gives $`\xi^{q^d}=\xi`$. Hence $`N\mid q^d-1`$. The degree $`d`$ is positive, so $`q^d-1>0`$ and $`q^d-1\ge q^r-1`$. As $`q>1`$ this gives $`d\ge r`$, and $`d\mid r`$ now gives $`d=r`$. The minimal polynomial is irreducible and thus squarefree. Its constant term is nonzero, since a vanishing constant term would make $`X`$ a factor of an irreducible polynomial of degree $`r>1`$. Therefore $`P`$ is a primitive label. Each fiber of the map $`\xi\mapsto P`$ contains at most $`r`$ elements by the root bound over the algebraic closure. It follows that $`|\mathcal P_w|\ge\varphi(N)/r`$.

List the distinct prime divisors of $`N>0`$ as $`p_1<\cdots< p_h`$. Since $`p_i\ge i+1`$, Euler's product for the totient gives

```math
\frac{N}{\varphi(N)}
=\prod_{i=1}^h\left(1+\frac{1}{p_i-1}\right)
\le\prod_{i=1}^h\frac{i+1}{i}=h+1.
```

Their product divides $`N`$, so $`2^h\le\prod_{i=1}^h p_i\le N`$. Taking logarithms and using $`\log 2\ge 1/2`$ gives $`h\le 2\log N`$, hence $`N\le\varphi(N)(2\log N+1)`$. Using $`Q\le2N`$ and $`\log N\le\log Q=r\log q`$, we obtain

```math
\frac{|\mathcal P_w|}{Q}\ge\frac{\varphi(N)}{rQ}
\ge\frac{N}{rQ(2\log N+1)}\ge\frac1D.
```

It follows that $`m|\mathcal B_w|\le |\mathcal B_w|/Q\le1-1/D`$. Every tuple in $`\prod_w\mathcal A_w`$ either belongs to $`\mathcal G`$ or has all its coordinates in the sets $`\mathcal B_w`$. Thus $`|\prod_w\mathcal A_w|\le |\mathcal G|+|\prod_w\mathcal B_w|`$. Multiplying by $`m^f`$ and using the local bounds gives

```math
m^f|\mathcal G|\ge (1-\varepsilon)^f-(1-1/D)^f\ge 1-f\varepsilon-\exp(-L).
```

Here the product of the lower bounds is valid since $`1-\varepsilon\ge0`$. Bernoulli's inequality gives $`(1-\varepsilon)^f\ge1-f\varepsilon`$. In the induction proof, multiplication of $`1-j\varepsilon`$ by $`1-\varepsilon`$ gives $`1-(j+1)\varepsilon+j\varepsilon^2`$. For the other term, $`1-1/D\le\exp(-1/D)`$, so $`(1-1/D)^f\le\exp(-f/D)\le\exp(-L)`$.

For any $`\mathbf c\in\mathcal G`$, the local identity coefficient of $`e_{c_w}`$ is the real number $`|\Xi_{w,c_w}(1)|^2/|G_w|`$. To verify injectivity of the chosen character, fix $`w`$, put $`K=\overline{k_w}`$, and let $`p`$ be the characteristic of $`k_w`$. The inclusion $`\mathbb F_p\hookrightarrow K`$ induces an injection $`\mathbb Z_p=W(\mathbb F_p)\hookrightarrow W(K)`$ by parts 2 and 5 of the [componentwise description of Witt vectors](../library/serre_local_fields/assets/lib_witt_vectors_char_p_components.md), so $`W(K)`$ has characteristic zero. The [Teichmüller representatives](../library/serre_local_fields/assets/lib_teichmuller_multiplicative.md) in the $`p`$-typical Witt ring of $`K`$ give a multiplicative map $`x\mapsto[x]=(x,0,\ldots)`$ preserving zero and one. Moreover, $`W(K)`$ is an integral domain: since $`W(K)`$ has characteristic zero, $`1\ne0`$, and $`K`$ is algebraically closed of characteristic $`p`$, hence perfect. By parts 3 and 4 of the componentwise description, the Witt-vector Frobenius $`F`$ is an automorphism, Verschiebung $`V`$ is injective, and multiplication by $`p`$ on $`W(K)`$ equals $`VF`$ and is therefore injective. Given nonzero $`x,y\in W(K)`$, let $`a`$ and $`b`$ be the least indices with $`x_a\ne0`$ and $`y_b\ne0`$. By part 4, for each nonnegative integer $`j`$ the ideal $`p^jW(K)`$ consists of Witt vectors whose first $`j`$ coordinates vanish. Thus we can write $`x=p^au`$ and $`y=p^bv`$ with $`u,v\in W(K)`$; here $`u_0\ne0`$, since $`u_0=0`$ would give $`u\in pW(K)`$ and hence $`x\in p^{a+1}W(K)`$, contradicting $`x_a\ne0`$, and similarly $`v_0\ne0`$. By part 1, the zeroth coordinate of a product depends only on the zeroth coordinates of the factors, so $`(uv)_0=([u_0][v_0])_0=([u_0v_0])_0=u_0v_0\ne0`$. Thus $`uv\ne0`$, and injectivity of multiplication by $`p`$ yields $`xy=p^{a+b}uv\ne0`$.

Each $`x\in K`$ is algebraic over the finite field $`k_w`$, so $`k_w[x]`$ is finite. The integral monoid algebra of its multiplicative monoid is finite free over $`\mathbb Z`$. Its basis element indexed by $`x`$ is therefore integral over $`\mathbb Z`$, and its image $`[x]`$ under the ring homomorphism induced by Teichmüller evaluation is integral as well. Let $`A`$ be the integral closure of $`\mathbb Z`$ in $`W(K)`$, which is a subring of $`W(K)`$ containing $`\mathbb Z`$ and hence a domain. Since $`A`$ is integral over $`\mathbb Z`$, every element of its fraction field $`\mathrm{Frac}(A)`$ is algebraic over $`\mathbb Q`$. Because $`\mathbb C`$ is algebraically closed, the inclusion $`\mathbb Q\hookrightarrow\mathbb C`$ extends to a field homomorphism $`\mathrm{Frac}(A)\to\mathbb C`$, restricting to a homomorphism $`A\to\mathbb C`$ extending $`\mathbb Z\hookrightarrow\mathbb C`$. Its kernel is zero (as the restriction of a field homomorphism, and also by incomparability since it is a prime ideal of the domain $`A`$ lying over $`(0)`$ above the prime ideal $`(0)\subset A`$). Composing this embedding with $`x\mapsto[x]`$ gives an injective complex multiplicative character of $`K`$, since the zeroth Witt coordinate of $`[x]`$ is $`x`$. This witness makes the [chosen character](../definitions/grh_faithful_char.md) $`\omega_{k_w}`$ injective by item 21 of the [total-function conventions](../definitions/grh_formalization_conventions.md). Thus the [bounds for the label character at the identity](grh_label_char_degree_bounds.md) apply over the algebraically closed field $`K`$, since $`c_w`$ is a label of degree $`|n|=r`$. Its lower bound for this coefficient is exactly $`m`$. By the coefficient formula for the [tuple idempotent](../definitions/grh_tuple_idem.md), the identity coefficient of $`e_{\mathbf c}`$ is the product of these nonnegative real coefficients, hence is at least $`m^f`$. Summing gives a real part of at least $`m^f|\mathcal G|\ge1-f\varepsilon-\exp(-L)`$ for the identity coefficient of the sum. The identity coefficient of the group algebra unit is $`1`$. Subtracting the lower bound from $`1`$ proves the claim.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Trace/BadShare.lean#L92-L136)

```lean
/-- Bad share: take f fields of order q, 1 < r = |n| < q, M ≥ 1, (1+M+2r)/q ≤ ε ≤ 1, 2r(2r log
q + 1)L ≤ f. For e the sum of `tupleIdem` over `goodTuples` M r, Re (1 − e)(1) ≤ fε + exp(−L).

Bad types have small share in the regular representation. -/
lemma bad_share_le {n ι} [Fintype n] [Fintype ι] {k : ι → _}
    [∀ w, Field (k w)] [∀ w, Finite (k w)] {q M r f : ℕ} [NeZero M] (ε L : ℝ) (hq : ∀ w, .card (k w)
    = q) (hr : card n = r) (hf : card ι = f) (hn : 1 < r) (h2 : r < q) (hε : ε ≤ 1)
    (hs : (1 + M + 2 * r) / q ≤ ε) (hL : 2 * r * (2 * (r * .log q) + 1) * L ≤ f) :
    ((1 - ∑ c ∈ goodTuples M r, tupleIdem (k := k) n c).coeff 1).re ≤ f * ε + exp (-L) := by
  rw [← le_div_iff₀' (by positivity)] at hL; let m : ℝ := (1 - r / q) / q ^ r
  have h1 := hn.trans h2
  obtain ⟨_ : 0 ≤ m, _⟩ := by simp [field, h2.le], one_lt_pow hn.ne_bot h1
  have B w : #{c ∈ monicsOfDegree (k w) r | ¬IsPrimitiveLabel r c} • m ≤ 1 - L / f := by
    grw [hL, div_right_comm, div_self_le_one, (by simp [field] : m ≤ 1 / ↑(q ^ r)), nsmul_eq_mul,
      filter_not, cast_card_sdiff (by simp), sub_mul]
    gcongr; simp_all [monicsOfDegree, ofEquiv_card, field]; field
    grw [(by lia : q ^ r ≤ (q ^ r - 1) * 2), cast_mul, le_totient_mul_log, ←
      (@hasEnoughRootsOfUnity (k w) _ _ ⟨by simp [Ne.pos, hn.ne_zero, ← hq
      w]⟩).1.choose_spec.card_primitiveRoots, sub_le] <;> simp [field, ← cast_mul, *]
    apply card_le_mul_card_image_of_maps_to (f := minpoly _) <;>
      simp_intro ξ g [monicsOfDegree, IsPrimitiveLabel, IsLabel, *]
    obtain ⟨⟨⟩, ⟨_, d⟩, i⟩ := hq w, (pow_pred_eq_one_iff ‹_›).1 g.1, (isAlgebraic _).isIntegral.1 ξ
    have := (g.2 _ (root_pow_card_pow_pred_eq_one (irreducible i) (by aesop) (by simp)).1).antisymm
      (pow_sub_one_dvd_pow_sub_one _
      ((root_pow_card_pow_eq_self_iff (irreducible i) (by simp)).1 d))
    simp_all [monic, irreducible]; use Nat.pow_right_injective h1 (by lia), ξ, by simp
    grw [card_le_degree_of_subset_roots (p := ξ.map (algebraMap ..)) fun _ ↦ _] <;> aesop
  refine' (_ : _ → _) (prod_le_prod₀ (by grind) fun w _ ↦ show 1 -
    ε ≤ #(monicsOfDegree _ r \ ((insert 0 (nthRoots M (1 : k w)).toFinset).image₂ ((X - C ·) · * ·)
    (monicsOfDegree _ (r - 1)) ∪ (range r).biUnion fun d ↦
    (monicsOfDegree _ ((r - d) / 2)).image₂ (· ^ 2 * ·) (monicsOfDegree _ d))) • m by
    grw [← hs, nsmul_eq_mul, ← sdiff_inter_self_left, cast_card_sdiff, inter_subset_right,
      card_union_le, card_image₂_le, card_insert_le, Multiset.toFinset_card_le, card_nthRoots,
      card_biUnion_le, card_image₂_le,
      sum_le_card_nsmul _ _ (q ^ (r - 1))] <;> simp [monicsOfDegree,
      ofEquiv_card, ← hq w, pow_sub₀, hn.le, field, ← pow_add, pow_le_pow_iff_right₀ one_lt_card]
    nlinarith; lia)
  grw [prod_smul, ← card_piFinset, card_le_card_sdiff_add_card, add_smul, card_piFinset,
    ← prod_smul, B, card_le_card, card_nsmul_le_sum (goodTuples M r) (tupleIdem n · |>.coeff 1
    |>.re) _ fun c g ↦ mod_cast (prod_le_prod₀ (by simp_all) fun w _ ↦ show (m : ℂ) ≤ _ by
    obtain ⟨⟨⟩, l, _⟩ := hr, (mem_filter.1 g).2.1 w
    simpa [labelIdem, m, ← hq w, l] using (labelChar_degree_bounds _ l).2).1] <;>
    simp_all [goodTuples, sq, monicsOfDegree, NeZero.pos, subset_iff, ↓← dvd_iff_isRoot]
  grind [one_add_mul_sub_le_pow, @one_sub_div_pow_le_exp_neg f _ (hL.trans (by bound))]
  refine' fun c g _ _ w ↦ ⟨⟨_, fun Q q ↦ by_contra
    (let ⟨_, _, _, h⟩ := Q.exists_monic_irreducible_factor ·
    ((mul_dvd_mul h h).trans q).rec _), _⟩, _⟩ <;> grind [Irreducible.natDegree_pos,
    Monic.natDegree_mul, monic_X_sub_C, natDegree_X_sub_C, =_ X_dvd_iff, monic_X, natDegree_X,
    dvd_def, Monic.mul, → Monic.of_mul_monic_left]
```
