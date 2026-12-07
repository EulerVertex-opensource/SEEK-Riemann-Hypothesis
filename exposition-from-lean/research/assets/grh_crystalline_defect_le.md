---
type: lemma
title: "A local length bound for the crystalline cup-product defect"
status: draft
source:
  kind: note
depends_on: [grh_norm_length_defect_le, grh_in_class_is_pot_crys, grh_mem_cup_orthogonal_of_scaled_cup_bounds, grh_few_low_jumps, grh_gap_scaled_cup_bounds_sparse_thick, grh_gap_scaled_cup_bounds_two_sizes]
uses_definitions: [lib_amax_bmax, grh_the_prime, grh_group_over_gp, grh_coeff_ring, grh_is_in_jump_window, grh_in_class, grh_jump, grh_kummer_chart, grh_kummer_chart_is_unramified, grh_norm_length, grh_crys_cocycles, grh_cup_orthogonal, grh_letter_teich, grh_letter_jumps, grh_letter_frob, grh_different_exp, grh_lift_pairing, grh_cup_bounds, grh_zmod_pow_to_units, grh_universal_side, grh_no_multiple_near]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "crystalline_defect_le"
  module: "New.Selmer.CrystallineBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/CrystallineBound.lean"
  lines: "17-74"
  statement_hash: "7dbb81895626"
  proof_hash: "dbff26155bcb"
---

## Statement

Let $`\ell`$ be prime, let $`G_\ell=\mathrm{Gal}(\overline{\mathbb Q}_\ell/\mathbb Q_\ell)`$, and let $`\Gamma`$ be a group equipped with a topology and a homomorphism $`j\colon\Gamma\to G_\ell`$ with open image. Let $`O`$ be the ring of integers of a finite Galois extension of $`\mathbb Q_\ell`$ inside $`\overline{\mathbb Q}_\ell`$. Let $`L`$ be a finite free $`O`$-module with an $`O`$-linear representation $`\rho`$ of $`\Gamma`$ and the compatible $`\mathbb Z_\ell`$-module structure. Write $`r=\mathrm{rank}_O L`$ and $`\mathcal E=\mathrm{Hom}_{\mathbb Z_\ell\text{-alg}}(O,\mathbb C_\ell)`$.

Take $`Q,m,h,\mu,G,b,\delta_0,\eta,W\in\mathbb N`$, a predicate $`\mathrm{th}`$ on $`\mathcal E`$, a map $`\varepsilon\colon\mathcal E\to\mathbb Z^\times=\{1,-1\}`$, and two families $`U,U'`$ of finite sets of integers indexed by $`\mathcal E`$. Assume

```math
\begin{gathered}
0< Q,\qquad 99\bigl(Q^2+(W+1)Q+Q+W+m\bigr)\le h,\\
99h^3\le G,\qquad 99(Gh^3+G)\le b,\qquad 2\log(4b)< m,\\
\delta_0<\eta,\qquad 99\bigl((\eta+W)Q+\eta+h\bigr)\le h^3.
\end{gathered}
```

Here $`\log`$ is the real natural logarithm. Let $`B_g=b+\delta_0`$ if $`\mathrm{th}(g)`$ and $`B_g=G+\delta_0`$ otherwise. For every $`g\in\mathcal E`$ assume

```math
U(g)\subseteq[-\eta,\eta]_{\mathbb Z}\cup(-\varepsilon(g))[B_g,B_g+W]_{\mathbb Z},\qquad
U'(g)\subseteq[-\eta,\eta]_{\mathbb Z}\cup\varepsilon(g)[B_g,B_g+W]_{\mathbb Z}.
```

For a family $`V`$, write $`\mathcal A(V)`$ for the set of lattices that [lie in the class](../definitions/grh_in_class.md) $`(\top,\bot,V)`$, with the top filter and the bottom polynomial predicate. A lattice $`Y`$ belongs to this class if the $`\Gamma`$-fixed periods span $`B_{\mathrm{cris}}\otimes_{\mathbb Z_\ell}Y`$ over the [crystalline period ring](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) $`B_{\mathrm{cris}}`$ and every jump of nonzero multiplicity at $`g`$ belongs to $`V(g)`$. The action on this tensor product uses $`j`$ on $`B_{\mathrm{cris}}`$ and the representation on $`Y`$. The bottom polynomial predicate imposes no further restriction. The [jump multiplicity](../definitions/grh_jump.md) $`\dim_{\overline{\mathbb Q}_\ell}\mathrm{HT}_u(\rho_Y,g)`$ is the $`\overline{\mathbb Q}_\ell`$-dimension, taken to be zero in infinite dimension, of the space of $`g`$-semilinear maps $`F\colon Y\to\mathbb C_\ell`$ such that for every $`x\in Y`$ one has $`F(\rho_Y(\gamma)x)=\chi(j(\gamma))^{-u}j(\gamma)F(x)`$ for $`\gamma`$ sufficiently near the identity in the filter pulled back along $`j`$.

Assume $`L\in\mathcal A(U')`$ and assume at least one of the following two conditions holds.

1. For every $`g\in\mathcal E`$, each negative integer $`u\in U(g)\cup U'(g)`$ satisfies $`2u\le-h`$, and $`\sum_{u\in[-\eta,\eta]_{\mathbb Z}}\dim\mathrm{HT}_u(\rho,g)\le\mu`$.
2. For every $`g\in\mathcal E`$, $`U'(g)\subseteq[-\eta,0]_{\mathbb Z}`$.

Set

```math
\Lambda=\mathrm{loss}_\lambda(h,b,\ell)=v_\ell\!\left((2b)!\left(\prod_{\substack{t\in\mathbb N\\ \max(b-30h^3,0)< t\le b+30h^3}}t\right)^{h^3}\right).
```

Let $`y\in\mathbb R_{\ge0}`$ satisfy

```math
10^5\left(r\left\lfloor\frac{2\Lambda}{Q}\right\rfloor m+\mu\Lambda\right)\le y.
```

Take a [Kummer chart](../definitions/grh_kummer_chart.md) $`k`$ for $`\Gamma`$, with chart indices $`e\in\mathbb N`$ and $`f\in\mathbb N_{>0}`$, and take $`\zeta\in O`$ satisfying $`\zeta^{\ell^f-1}=1`$. Take a predicate $`T`$ on $`\mathbb C_\ell`$ and a map $`s\colon\mathbb C_\ell\to\mathbb Z^\times`$. Assume that $`j`$ is an open embedding, that $`ef=[G_\ell:j(\Gamma)]`$, and that $`e\le h`$. For every $`g\in\mathcal E`$ satisfying $`\mathrm{th}(g)`$ or $`Q<\ell`$, require

```math
\mathrm{th}(g)=T(g(\zeta)),\qquad \varepsilon(g)=s(g(\zeta)).
```

Assume either that $`k`$ is [unramified](../definitions/grh_kummer_chart_is_unramified.md) and $`7\le\ell`$, or that $`\ell\le Q`$ and $`s(z)=s(z')`$ for all $`z,z'\in\mathbb C_\ell`$. Here unramified means $`E_k=z_k+\ell`$, $`e=1`$, and $`\delta_k=0`$ in the notation of the chart, where the [different exponent](../definitions/grh_different_exp.md) is $`\delta_k=0`$ for $`e=1`$ and $`\delta_k=v_\ell(e)+1`$ otherwise. If $`\ell\le Q`$, assume also that for every $`z\in\mathbb C_\ell`$, every $`a\in[1,\lfloor\log_\ell(h^3)\rfloor]_{\mathbb Z}`$, and every $`d\in[1,\lfloor\log_\ell(h^3)\rfloor]_{\mathbb Z}`$, in that order,

```math
T(z)\ \Longrightarrow\ T(z^{\ell^a})\ \Longrightarrow\ \neg T(z^{\ell^{a+d}}).
```

The two interval indices are natural numbers, and $`\lfloor\log_\ell N\rfloor`$ denotes the natural-number logarithm, the largest $`J`$ with $`\ell^J\le N`$ for $`N\ge1`$ and $`0`$ for $`N=0`$.

Let $`Z^1_f(Y)`$ denote the $`O`$-module of [crystalline cocycles](../definitions/grh_crys_cocycles.md), the maps $`c\colon\Gamma\to Y`$ for which some $`w\in B_{\mathrm{cris}}\otimes_{\mathbb Z_\ell}Y`$ satisfies $`1\otimes c(\gamma)=\gamma w-w`$ for every $`\gamma\in\Gamma`$. Let $`D=L^{\perp_{\mathcal A(U)}}`$ be the [cup-orthogonal submodule](../definitions/grh_cup_orthogonal.md). This is the submodule of maps $`c\colon\Gamma\to L`$ such that for every lattice $`Y`$, every [pairing](../definitions/grh_lift_pairing.md) $`P`$ of $`Y`$ and $`L`$, and every $`a\in Z^1_f(Y)`$, if $`Y\in\mathcal A(U)`$ then the [cup product](../definitions/grh_cup_bounds.md) of $`a`$ and $`c`$ under $`P`$ is a continuous coboundary. This last condition says that the cup cochain $`(\gamma,\tau)\mapsto b_P(a(\gamma),\rho(\gamma)c(\tau))`$, with the reduced pairing values sent to $`\overline{\mathbb Q}_\ell^\times`$ by the [exponential into roots of unity](../definitions/grh_zmod_pow_to_units.md) $`a\mapsto\zeta_{\ell^{n_P}}^{a}`$, is the coboundary of a continuous one-cochain. The reduced pairing $`b_P`$ applies the $`\mathbb Z_\ell`$-linear functional of $`P`$ to its integral Tate form and reduces modulo the power $`\ell^{n_P}`$ specified by $`P`$.

Then

```math
\lambda_O\!\left(\mathrm{length}_O\frac{Z^1_f(L)}{Z^1_f(L)\cap D}\right)
\le [G_\ell:j(\Gamma)]\,y,
```

where $`\lambda_O`$ is the [normalized length](../definitions/grh_norm_length.md). The length may take the value $`\infty`$. Its normalization is the additive map that multiplies finite lengths by the valuation of a uniformizer, with $`v_\ell(\ell)=1`$, and sends $`\infty`$ to $`\infty`$. In particular $`O/\ell O`$ has normalized length $`1`$.

## Proof

Put $`H=h^3`$, $`v=\Lambda`$, $`K=\lfloor2v/Q\rfloor`$, $`B_+=b+\delta_0`$, $`B_-=G+\delta_0`$, and $`I=[G_\ell:j(\Gamma)]`$. Write $`\Delta`$ for the normalized length in the conclusion. The size assumptions give $`h\ge297`$, $`3m\le h`$, $`Q\le H`$, $`W+\eta\le H/99`$, and $`G\ge99H`$. In particular $`\eta\ge1`$, $`\delta_0+W\le G`$, $`B_-\le B_+`$, $`B_-\le2G`$, $`B_+\le2b`$, and $`H,h\le4b`$.

For every natural number $`N\le4b`$ one has $`\lfloor\log_\ell N\rfloor< m`$. For $`N\ge1`$, the natural-number logarithm is at most $`\log(N)/\log(\ell)`$. Since $`\ell\ge2`$ and $`\log 2\ge1/2`$ by integrating $`1/t`$ on $`[1,2]`$, this is at most $`2\log(4b)< m`$. At $`N=0`$, the natural-number logarithm is zero and the same conclusion follows from $`m>0`$. We use this logarithm bound below.

The defining product for $`v`$ has positive factors. Counting the multiples of $`\ell`$ among the factors of $`(2b)!`$ gives $`v\ge\lfloor 2b/\ell\rfloor`$. Moreover, if any factor in the interval product is divisible by $`\ell`$, the $`H`$-th power in the definition contributes valuation at least $`H`$. Thus

```math
2b<\ell(v+1),\qquad 2v<(K+1)Q,
```

and $`v\ge H`$ whenever the interval product contains a multiple of $`\ell`$. The second strict inequality is the quotient bound for natural division by $`Q>0`$.

For a chart letter $`i\in\mathbb F_{\ell^f}^{\times}`$ write $`z_i=\theta([i])`$, viewed in $`\mathbb C_\ell`$, where $`[i]`$ is the [Teichmüller lift of the letter](../definitions/grh_letter_teich.md). Set $`T_i=T(z_i)`$, $`s_i=s(z_i)`$ and $`\beta_i=B_+`$ if $`T_i`$, or $`B_-`$ otherwise. For $`V=U,U'`$, the [jump set of the letter](../definitions/grh_letter_jumps.md) $`V_i`$ is the union of $`\{0\}`$ and the sets $`V(g)`$ with $`g(\zeta)=z_i`$. These two letter jump sets lie in the opposite signed windows of width $`W`$ at $`\beta_i`$ and common low radius $`\eta_*`$, where $`\eta_*=2G`$ if $`\ell\le Q`$ and $`\eta_*=\eta`$ otherwise. Indeed, when $`Q<\ell`$ or $`\mathrm{th}(g)`$ holds, the identities for $`T`$ and $`s`$ identify the far window and its sign, and the original low window is contained in the new one. In the remaining case the original far window is at $`B_-`$, whose upper endpoint $`B_-+W`$ is at most $`2G`$. Both signs of that window then lie entirely in the low window of radius $`2G`$, regardless of $`T_i`$ and $`s_i`$. The inserted zero belongs to the low window as well.

We first record how the scaled cup bounds give the desired length inequality. Suppose that for some natural number $`x\le m`$, every pairing between the universal sides of $`Y\in\mathcal A(U)`$ and $`L\in\mathcal A(U')`$ satisfies the scaled cup bounds at exponent $`n=10^4Kx`$ for all pairs of side elements. In the [universal side](../definitions/grh_universal_side.md), the auxiliary lattice has carrier $`Z^1_f(Y)`$ or $`Z^1_f(L)`$, the map to crystalline cocycles is the identity, and the letter jump sets are exactly those just verified. Apply [the passage from scaled cup coboundary bounds to cup orthogonality](grh_mem_cup_orthogonal_of_scaled_cup_bounds.md) with the top filter and with the testing class equal to $`\mathcal A(U)`$. The chart subgroup's mapped filter is below the top filter, and the assumed open embedding supplies the required topology hypothesis. The result is $`\ell^n Z^1_f(L)\subseteq D`$. The hypothesis on $`L`$ implies [potential crystallinity](grh_in_class_is_pot_crys.md). The numerical hypothesis of [the normalized length bound for a quotient of crystalline cocycles](grh_norm_length_defect_le.md) holds because

```math
2rn=2\cdot10^4 rKx\le10^5(rKm+\mu v)\le y.
```

That lemma gives $`\Delta\le I y`$.

Suppose first that $`\ell\le Q`$. Let $`J=\lfloor\log_\ell H\rfloor`$. We have $`\ell^J\le H<\ell^{J+1}`$ by the defining bounds for the natural logarithm at the positive integer $`H`$. The two strict division inequalities above give

```math
4b<2\ell(v+1)\le Q(2v+2)\le (K+1)Q^2+Q.
```

If $`K=0`$, this would imply $`4b< Q^2+Q\le h/99`$, contrary to $`b\ge99G(H+1)`$ and $`G\ge99H`$. Thus $`K\ge1`$, and using $`\delta_0\le b`$ gives

```math
2B_+\le4b<(K+1)Q^2+Q\le (2Q^2+Q)K\le\frac{2hK}{99}< h^2K.
```

Apply [the sparse-thick scaled cup bound for side pairings](grh_gap_scaled_cup_bounds_sparse_thick.md) to each universal-side pairing, with low radius $`2G`$, original width $`W`$, enlarged width $`9G`$, thick and thin bases $`B_+,B_-`$, and exponent parameters $`X=K`$ and $`J`$. The width and thin-window conditions follow from $`W\le G`$ and $`B_-+W\le2G`$. Since $`e\le h`$, we have $`e(2B_+)< HK<\ell^{J+1}K`$ and $`8e\le8h\le H<\ell^{J+1}`$. The other size condition on the thick base is

```math
11(\ell^J+1)\,9G\le99(H+1)G\le B_+.
```

The alternative on the chart and signs gives the lemma's alternative of an unramified chart with $`\ell\ge7`$ or constant letter signs. For the sparsity hypothesis, if $`\sigma`$ is the [Frobenius on letters](../definitions/grh_letter_frob.md) $`i\mapsto i^\ell`$, then $`z_{\sigma^a i}=z_i^{\ell^a}`$ by the definition of letter Frobenius and multiplicativity of the Teichmüller map and $`\theta`$. The assumed condition on $`T`$ therefore gives exactly the required prohibition on three thick letters at steps $`0,a,a+d`$ with $`1\le a,d\le J`$.

For the final numerical hypothesis of the sparse-thick estimate, $`\delta_k\le \lfloor\log_\ell e\rfloor+1`$, using $`v_\ell(e)\le\lfloor\log_\ell e\rfloor`$ in the branch $`e\ne1`$. The logarithm bound at $`H,e,2B_+`$ gives $`J+1+\delta_k+\lfloor\log_\ell(2B_+)\rfloor\le3m\le h`$. Hence

```math
4\bigl(J+1+\delta_k+\lfloor\log_\ell(2B_+)\rfloor\bigr)\,9G\le36hG< K.
```

The last inequality follows from $`h^2K>2B_+\ge2b\ge198G(H+1)`$ and $`H=h^3`$. The estimate supplies the scaled bound at exponent $`10^4K(J+1)`$. Taking $`x=J+1\le m`$ in the length argument proves $`\Delta\le I y`$.

Now suppose $`Q<\ell`$. The chart is unramified and $`\ell\ge7`$. First consider $`v\ge H`$. Apply [the two-size scaled cup bound for side pairings](grh_gap_scaled_cup_bounds_two_sizes.md) with low radius $`\eta`$, original width $`W`$, enlarged width $`W_*=W+4\eta`$, bases $`B_+,B_-`$, and parameter $`K`$. The widths satisfy $`5W_*\le20(W+\eta)\le G\le B_-`$, and the bases satisfy $`B_-\le B_+`$. Since $`v\ge H\ge Q`$, natural division gives $`KQ\ge2v-Q+1\ge v+1`$, so $`K>0`$. The remaining three conditions follow from

```math
\begin{aligned}
B_+&\le2b<\ell(v+1)\le\ell KQ< K\ell^2,\\
2B_-Q&\le4GQ\le4GH\le2b<\ell(v+1)\le\ell KQ,\\
W_*Q&\le4(\eta+W)Q\le 4H/99\le v+1\le KQ.
\end{aligned}
```

Here the last line uses the size hypothesis on $`\eta`$. Dividing the last two comparisons by $`Q>0`$ gives $`2B_-< K\ell`$ and $`W_*\le K`$. The two-size estimate supplies the scaled bound at exponent $`10^4K(\lfloor\log_\ell(2B_+)\rfloor+1)`$, and $`2B_+\le4b`$ puts its logarithmic factor at most $`m`$. The length argument again yields $`\Delta\le I y`$.

It remains to treat $`Q<\ell`$ and $`v< H`$. Put $`a=2(v+1)`$ and $`R=6(a+\eta+W)`$. Then $`a\le2H`$, $`R<13H`$, and $`R< G\le\beta_i`$ for every letter. Also $`2b<\ell H`$ and $`b\ge99G(H+1)`$ imply $`\ell>198G`$. For every letter,

```math
\beta_i+W+\eta+3a\le b+2(\eta+W)+6H\le2b<\ell a.
```

The middle inequality follows from $`\eta+W\le H/99`$ and $`b\ge99G(H+1)`$. This proves $`\beta_i+W+\eta\le(\ell-3)a`$ with the truncated subtraction used in [the cup orthogonality and length bound with few low jumps](grh_few_low_jumps.md).

We verify that same lemma's condition that [no nonzero multiple](../definitions/grh_no_multiple_near.md) of $`\ell`$ lies near $`0,\pm\beta_i`$ at radius $`R`$. An integer within $`R`$ of zero has absolute value less than $`\ell`$. An integer within $`R`$ of either sign of $`B_-`$ has absolute value at most $`G+\delta_0+R<2G<\ell`$. In either situation a multiple of $`\ell`$ must be zero. If instead an integer $`n`$ lies within $`R`$ of either sign of $`B_+`$, then $`|n|>0`$, since $`R< G\le B_+`$. Moreover $`\bigl||n|-b\bigr|\le R+\delta_0<30H`$. Thus $`|n|`$ is among the natural-number factors of the interval product defining $`v`$. If $`\ell\mid n`$, this would give $`v\ge H`$, a contradiction. This verifies the condition for all letters.

Apply the few-low-jumps lemma with separation parameter $`a`$, low radius $`\eta`$, width $`W`$, letter bases $`\beta_i`$, and signs $`s_i`$. The unramified chart, open embedding, $`\ell\ge7`$, $`\eta\ge1`$, the letter windows, and the preceding inequalities supply its hypotheses. Its first conclusion gives $`Z^1_f(L)\subseteq D`$ if either all the allowed jump sets avoid $`[-a,0)_{\mathbb Z}`$, or all $`U'(g)`$ lie in $`[-\eta,0]_{\mathbb Z}`$. Its second conclusion gives the following ordinary length bound whenever the low jump multiplicities of $`L`$ are at most $`\mu`$ at every embedding:

```math
\mathrm{length}_O\frac{Z^1_f(L)}{Z^1_f(L)\cap D}
\le 11f\bigl(\mu(a+1)+r(W+1)\bigr)\,\mathrm{length}_O(O/\ell O).
```

If $`U'(g)\subseteq[-\eta,0]_{\mathbb Z}`$ at every embedding, the first conclusion applies immediately. Otherwise the first alternative in the theorem's jump hypothesis holds. In that alternative, if $`v<\lfloor h/5\rfloor`$, then $`v+1\le\lfloor h/5\rfloor`$ and $`2a=4(v+1)< h`$. An integer $`u\in[-a,0)_{\mathbb Z}`$ satisfies $`2u\ge-2a>-h`$, so no negative allowed jump can lie in that interval. The first conclusion applies here as well. In both situations the vanishing of relative length for an inclusion of submodules gives length zero, and hence $`\Delta\le I y`$.

In the remaining situation we have the multiplicity bound and $`v\ge\lfloor h/5\rfloor`$. The size bound on $`h`$ gives $`h\ge5(W+1)Q`$, so $`v\ge (W+1)Q\ge1`$. Consequently $`W+1\le K`$, and $`a+1=2v+3\le5v`$. The chart is unramified, so $`e=1`$ and $`f=I`$. Since $`O`$ is a discrete valuation ring (being finite over $`\mathbb Z_\ell`$, hence Noetherian, with divisibility given by the $`\overline{\mathbb Q}_\ell`$-norm inequality, and not a field), let $`\varpi\in O`$ be the uniformizer used to define $`\lambda_O`$, and since $`\ell\ne0`$ in $`O`$, write $`\ell=u\varpi^{e_O}`$ for a unit $`u\in O^\times`$ and $`e_O\in\mathbb N`$. The $`\varpi`$-power filtration of $`O/\ell O=O/\varpi^{e_O}O`$ has $`e_O`$ consecutive quotients isomorphic to the simple $`O`$-module $`O/\varpi O`$, so the ordinary $`O`$-length of $`O/\ell O`$ is $`e_O`$. Because $`\|u\|=1`$ and $`0<\|\varpi\|\le1`$, we have $`-\log_\ell\|\varpi\|\ge0`$ and $`\|\ell\|=\|\varpi\|^{e_O}`$ by multiplicativity of the $`\overline{\mathbb Q}_\ell`$-norm; hence the [normalized length](../definitions/grh_norm_length.md) of $`O/\ell O`$ is $`\lambda_O(e_O)=e_O(-\log_\ell\|\varpi\|)=-\log_\ell\|\ell\|=v_\ell(\ell)=1`$, since $`\|\ell\|=\ell^{-1}`$. Since $`\lambda_O`$ is an additive monoid homomorphism $`\mathbb N\cup\{\infty\}\to[0,\infty]`$, it is monotone and commutes with multiplication by natural numbers. Applying $`\lambda_O`$ to the ordinary length bound, substituting $`f=I`$ and $`\lambda_O(\mathrm{length}_O(O/\ell O))=1`$, and using $`m\ge1`$, now yields

```math
\Delta\le I\,11\bigl(\mu(a+1)+r(W+1)\bigr)
\le I\,10^5(\mu v+rKm)\le I y.
```

This covers all cases.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/CrystallineBound.lean#L17-L74)

```lean
/-- Local loss, crystalline case. Let L be crystalline with jumps in U'; let U, U' lie in
opposite windows `Lift.IsInJumpWindow` at b + δ (thick) or G + δ (thin), with the listed conditions
on sizes and on a Kummer chart. Assume U' lies in [−η, 0], or negative members of U' and
negative members of U are ≤ −h/2 with ≤ μ jumps per embedding in [−η, η]. Then Z_f(L) modulo
`Lift.cupOrthogonal` for crystalline lattices with jumps in U has normalised length ≤ [G_ℓ :
j(Γ)]·y if y ≥ 10⁵(rk L·⌊2λ/Q⌋·m + μλ), λ = `lambdaLoss`. -/
lemma crystalline_defect_le {ℓ} [hp : ThePrime ℓ] [Γ : GroupOverGp ℓ] [TopologicalSpace Γ]
    {O : CoeffRing ℓ} {L : GalLattice O Γ} (Q m h μ : ℕ) {G b δ η W} {th ε : _ →
  _} {U U'} (Q₀ : 0 < Q) (hQ : 99 * (Q * Q + (W + 1) * Q + Q + W + m) ≤ h) (hG : 99 * h ^ 3 ≤
  G) (hb : 99 * (G * h ^ 3 + G) ≤ b) (hm : 2 * (4 * b : ℝ).log < m) (hδ : δ < η) (hη : 99 *
  ((η + W) * Q + η + h) ≤ h ^ 3) (hU : ∀ g, IsInJumpWindow η (-ε g) (ite (th g) b G + δ) W (U g))
  (hU' : ∀ g, IsInJumpWindow η (ε g) (ite (th g) b G + δ) W (U' g)) (hL : InClass ⊤ ⊥ U' L) (c :
  (∀ g, (∀ u < 0, u ∈ U g ∨ u ∈ U' g → 2 * u ≤ -h) ∧ ∑ u ∈ Icc (-↑η) ↑η, jump L.ρ g u ≤ μ) ∨ ∀ g,
  U' g ⊆ Icc (-η) 0) {y : NNReal} (hy : (10 ^ 5 * (finrank O L * (2 * lambdaLoss h b ℓ / Q * m) +
  μ * lambdaLoss h b ℓ) : ℕ) ≤ y) (k : KummerChart Γ) (ζ : k.LetterRoot O) (T s : _ → _) (hj :
  Topology.IsOpenEmbedding Γ.overGp.toGp) (hf : k.e * k.f = Γ.overGp.toGp.range.index) (he : k.e ≤
  h) (hs : ∀ g, th g ∨ Q < ℓ → th g = T (g ζ) ∧ ε g = s (g ζ)) (hu : k.IsUnramified ∧ 7 ≤ ℓ ∨ ℓ ≤
  Q ∧ ∀ z z', s z = s z') (hT : ℓ ≤ Q → ∀ᵉ (z) (a ∈ Icc 1 (ℓ.log (h ^ 3)))
  (b ∈ Icc 1 (ℓ.log (h ^ 3))), T z → T (z ^ ℓ ^ a) → ¬T (z ^ ℓ ^ (a + b))) : O.normLength (relLength
  (crysCocycles L.ρ) (cupOrthogonal (InClass ⊤ ⊥ U) L)) ≤ Γ.overGp.toGp.range.index * y := by
  have M {H} (h : H ≤ 4 * b := by omega) : ℓ.log H < m := by grw [← @cast_lt ℝ, ← hm, h,
    natLog_le_logb, logb, ← hp.out.two_le, ← one_sub_inv_le_log_of_pos] <;> norm_num; linarith
  have N {n} :=
    (lambdaLoss.eq_1 h b ℓ ▸ padicValNat_dvd_iff_le (n := n) (by simp [prod_eq_zero_iff])).1
  have A := (2 * lambdaLoss h b ℓ).lt_div_mul_add Q₀
  generalize lambdaLoss .. = v, _ / Q = K at *
  have Λ : 2 * b < ℓ * (v + 1) := (lt_mul_div_succ _ hp.out.pos).trans_le (by grw [← N (.mul_right
    pow_padicValNat_dvd _), ← padicValNat_mul_div_factorial, padicValNat_factorial_mul]; lia)
  have hv i : let z := ↑(theta (k.letterTeich i)); let w :=
        (IsInJumpWindow (ite (ℓ ≤ Q) (2 * G) η) · (ite (T z)
        (b + δ) (G + δ)) W); w (-s z) (k.letterJumps ζ U i) ∧ w (s z) (k.letterJumps ζ U' i) := by
    clear * - hs hU hU' hδ hη hG hQ
    simp [← ite_add, KummerChart.letterJumps, IsInJumpWindow, -cast_ite] at *
    generalize theta _ = z; grind
  have ex {x} (e : x ≤ m) := normLength_defect_le hL.isPotCrys (k := 10 ^ 4 * (K * x))
    (hy.trans' (mod_cast by grw [e]; ring; omega)) ∘ forall₂_imp
    (k.mem_cupOrthogonal_of_scaledCupBounds ζ hj le_top le_rfl hL (U := U) _ ⟨·, ·⟩)
  split_ifs at hv with hl <;> simp [hl] at hu
  · have D : 2 * (b + δ) < h ^ 2 * K := by
      nlinarith only [A, Λ, hl, hQ, h.le_mul_self, (by omega : h + δ ≤ b)]
    have := (lt_pow_succ_log_self hp.out.one_lt (h ^ 3)).le
    refine ex M fun _ _ _ _ P _ ↦ P.scaledCupBounds_sparse_thick (by omega : _ ≤ 9 * G) hv (by
      grw [← this, D, he]; linarith) (this.trans' (by omega)) (by omega) rfl
      (by clear * - hu; tauto) (by omega) (by grw [pow_log_le_self]; linarith; omega) (by
      simpa [(k.letterFrob.coe_pow · |>.trans (pow_iterate ..))] using hT hl <| theta <|
        k.letterTeich ·) ?_ ..
    grw [KummerChart.differentExp, ite_le_sup, padicValNat_le_nat_log, M, M, M,
      (by omega : _ + m ≤ h)]
    nlinarith only [D, hb]
  -- If `h³ ≤ v`, then `v` pays for the general bound. If not, `ℓ` is at least `9 G` and divides no
  -- integer near `b`, so it divides no nonzero integer near `0`, `± G` or `± b`.
  by_cases Z : h ^ 3 ≤ v
  · refine ex M fun _ _ _ _ P _ ↦ P.scaledCupBounds_two_sizes le_rfl hv ?_ rfl hu.1 hu.2 ?_ ?_ (by
      and_intros <;> nlinarith only [Λ, hl, hb, hη, hδ, Z, A, (by omega : Q ≤ h ^ 3)]) .. <;> omega
  obtain ⟨F, B⟩ := k.few_low_jumps ζ hj hu.1 (by omega) (a := 2 * (v + 1)) (by
    intro; grw [ite_le_sup, mul_left_comm, tsub_mul]; omega) (by omega) (by
    intro; split <;> omega) (fun _ y A d ↦ by_contra fun o ↦ Z (N (by
    obtain _ := Int.natAbs_le_of_dvd_ne_zero d o, (by nlinarith only [Λ, Z, hb] : 9 * G ≤ ℓ)
    grw [← dvd_prod_of_mem (a := y.natAbs), ← Int.natCast_dvd.1 d] <;> simp at A ⊢; omega))) hL hv
  exact if n : h / 5 ≤ v ∧ _ then by
    grw [B μ n.2, O.normLength_natCast_mul, ← hy, ← hf, (by omega : _ + 1 ≤ 6 * v),
      ← (M bot_le).succ_le, @Nat.le_of_mul_le_mul_right (W + 1) K _ (by omega) Q₀]
    simp [hu.1.2]; norm_cast; ring; omega
  else by simp [relLength_eq_zero.2 (F (by clear * - n c; grind))]
```
