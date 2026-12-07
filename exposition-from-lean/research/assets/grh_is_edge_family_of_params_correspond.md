---
type: lemma
title: "Corresponding parameters give an edge family of cuspidal kernels"
status: draft
source:
  kind: note
depends_on: [grh_is_conj_kernel_pair_kernel_pair, grh_is_edge_joint_harmonic, grh_has_gap_neg]
uses_definitions: [grh_params_correspond, grh_is_edge_family, grh_kernel_pair, grh_joint_harmonic, grh_weil_data, grh_has_weight, grh_is_match_2, grh_type_kernel, grh_ds_kernel, grh_is_joint_harmonic, grh_poly_vector, grh_is_edge_2, grh_real_pair_weil, grh_is_half_edge, grh_has_large_gap, grh_is_conj_kernel_pair]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isEdgeFamily_of_paramsCorrespond"
  module: "Lib.SiegelWeil.RallisInner.SharpData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/RallisInner/SharpData.lean"
  lines: "400-405"
  statement_hash: "f4996a65ea7e"
  proof_hash: "a96f6a806146"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type and [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`V_E^\infty`$ for its set of infinite places. Let $`n,n'`$ be finite index sets, let $`s:n\to\{\pm1\}`$ and $`s':n'\to\{\pm1\}`$ be sign vectors, and let $`l:V_E^\infty\to\mathbb Z^n`$ and $`l':V_E^\infty\to\mathbb Z^{n'}`$ be integer parameter families. For an arbitrary index set $`I`$, let $`a_{i,N}`$ be an automorphic character for each $`i\in I`$ and each finite index set $`N`$. Here an automorphic character is a continuous circle-valued character of the norm-one adeles of $`E`$ that is trivial on the rational points.

Assume $`n`$ and $`n'`$ are nonempty. For each finite index set $`N`$, let $`\gamma_N:V_E^\infty\to\mathbb Z`$. For each $`i\in I`$ and each finite place $`q`$ of $`E`$, let $`\psi_{i,q}`$ be a complex-valued multiplicative character of the residue field at $`q`$. Fix a Boolean $`d`$, and assume that for every $`i\in I`$ and every such $`N`$, $`a_{i,N}`$ [has weight](../definitions/grh_has_weight.md) $`\gamma_N`$ with tame part $`\psi_i=(\psi_{i,q})_q`$. This means that only finitely many $`\psi_{i,q}`$ differ from the trivial character and that, for every norm-one adele $`u`$ with integral finite part $`u_f`$,
```math
a_{i,N}(u)=\left(\prod_{w\in V_E^\infty}u_w^{\gamma_N(w)}\right)\prod_{q}\psi_{i,q}(\mathrm{red}_q(u_f)),
```
where $`q`$ ranges over the finite places, $`\mathrm{red}_q`$ is the reduction modulo $`q`$, and the product over $`q`$ is the product of the finitely many factors different from $`1`$.

For any Boolean $`b`$, put $`l_b=l`$ if $`b`$ is false and $`l_b=-l`$ if $`b`$ is true, with the same convention for $`l'_b`$. Assume that at every $`w\in V_E^\infty`$, the parameters $`(l'_d(w),-l_d(w))`$ are [matched](../definitions/grh_is_match_2.md), in that order, for the standard Fock dual-pair data with row signs $`s'`$, column signs $`s`$, sign $`+1`$, integer entries $`\gamma_n(w)`$ and $`-\gamma_{n'}(w)+|n'|`$, and variables indexed by $`n'\times n`$ via the identity bijection.

On $`G_\infty(E,s)=\prod_{w\in V_E^\infty}U(\mathrm{diag}s)`$ put $`k_b=e_{l_b,s}`$, where the [type kernel](../definitions/grh_type_kernel.md) $`e_{l_b,s}`$ is the product of the local [discrete-series kernels](../definitions/grh_ds_kernel.md) with parameters $`l_b(w)`$. Define $`k'_b=e_{l'_b,s'}`$ on $`G_\infty(E,s')`$ in the same way. Let $`P=P^{\mathrm{harm}}_{l_d,l'_d}`$ be the [joint harmonic polynomial](../definitions/grh_joint_harmonic.md) for the matching data above. It is the product over $`w`$ of the chosen local polynomials that are [jointly harmonic](../definitions/grh_is_joint_harmonic.md) for the local data, with the variables at $`w`$ relabeled by $`V_E^\infty\times(n'\times n)`$ using $`(r,c)\mapsto(w,(r,c))`$. The defining choice uses an arbitrary polynomial at a place where no such polynomial exists.

Then $`(a,k,k',d,P)`$ is an [edge family](../definitions/grh_is_edge_family.md). Explicitly, for each Boolean $`b`$, both $`k_b`$ and $`k'_b`$ are cusp kernels of order zero, and $`k_{\neg b}=\overline{k_b}`$ and $`k'_{\neg b}=\overline{k'_b}`$ pointwise. There exist two weight functions $`\eta,\eta':V_E^\infty\to\mathbb Z`$ and a family of residue-field characters $`\chi=(\chi_i)_{i\in I}`$ such that every $`a_{i,n}`$ has weight $`\eta`$ and tame part $`\chi_i`$, every $`a_{i,n'}`$ has weight $`\eta'`$ and the same tame part $`\chi_i`$, and the [polynomial vector](../definitions/grh_poly_vector.md) $`v_P`$ is an [edge](../definitions/grh_is_edge_2.md) for $`\omega^\infty_{\eta,\eta'}`$ from $`k_d`$ to $`k'_d`$, where $`\omega^\infty_{\eta,\eta'}`$ is the [real pair Weil representation](../definitions/grh_real_pair_weil.md). The polynomial vector uses the coordinate signs $`s'(r)s(c)`$ at $`(w,(r,c))`$. The edge condition says that $`v_P`$ is a [half edge](../definitions/grh_is_half_edge.md) for that representation from $`k_d`$ to $`k'_d`$, and that it is also a half edge for the representation with the two group factors exchanged, from $`\overline{k'_d}`$ to $`\overline{k_d}`$.

## Proof

Fix an infinite place $`w`$. By the assumed matching of $`(l'_d(w),-l_d(w))`$ for the standard Fock dual pair with row index set $`n'`$ (signs $`s'`$) and column index set $`n`$ (signs $`s`$), the row-gap clause states that $`l'_d(w)`$ is injective, $`l'_d(w)(r)+|n'|-1`$ is even for every $`r\in n'`$, and $`|l'_d(w)(r_1)-l'_d(w)(r_2)|\ge 2\cdot 500(|n'|+|n|)^3=1000(|n'|+|n|)^3`$ whenever $`s'(r_1)\ne s'(r_2)`$. Since $`|n|\ge 0`$, we have $`1000(|n'|+|n|)^3\ge 1000|n'|^3=2(500|n'|^3+0)`$, so $`l'_d(w)`$ has a [large gap](../definitions/grh_has_large_gap.md) with offset zero for the signs $`s'`$. Likewise, the column-gap clause states that $`-l_d(w)`$ is injective, $`(-l_d(w))(c)+|n|-1`$ is even for every $`c\in n`$, and $`|(-l_d(w))(c_1)-(-l_d(w))(c_2)|\ge 2\cdot 500(|n|+|n'|)^3=1000(|n|+|n'|)^3`$ whenever $`s(c_1)\ne s(c_2)`$. Since $`|n'|\ge 0`$, this bound dominates $`1000|n|^3=2(500|n|^3+0)`$, so $`-l_d(w)`$ has a large gap with offset zero for the signs $`s`$. Because [negating](grh_has_gap_neg.md) $`-l_d(w)`$ preserves this gap (preserving injectivity, parity modulo $`2`$, and absolute differences), $`l_d(w)`$ also has a large gap with offset zero for the signs $`s`$.

These gap conclusions hold for every $`w\in V_E^\infty`$. Apply the result that [large-gap parameters give a conjugate pair of archimedean cusp kernels](grh_is_conj_kernel_pair_kernel_pair.md) with the Boolean $`d`$ first to $`l,s`$ and then to $`l',s'`$, using the nonemptiness of the respective index sets. The resulting statements that $`k`$ and $`k'`$ are [conjugate kernel pairs](../definitions/grh_is_conj_kernel_pair.md) give the order-zero cusp property and the pointwise conjugation identity for both members of each pair.

For the existential witnesses in the definition of an edge family, take $`\eta=\gamma_n`$, $`\eta'=\gamma_{n'}`$, and $`\chi_i=\psi_i`$ for every $`i`$. The weight hypothesis specialized at $`N=n`$ and $`N=n'`$ gives both required weight assertions with this common tame part. Finally, apply the fact that [the product of local joint harmonics gives an edge for the real Weil representation](grh_is_edge_joint_harmonic.md) to the assumed [correspondence](../definitions/grh_params_correspond.md), with parameters $`l_d,l'_d`$ and weights $`\gamma_n,\gamma_{n'}`$. It says that $`v_P`$ is an edge for $`\omega^\infty_{\gamma_n,\gamma_{n'}}`$ from $`e_{l_d,s}`$ to $`e_{l'_d,s'}`$. By the definition of the [kernel pair](../definitions/grh_kernel_pair.md), these kernels are exactly $`k_d`$ and $`k'_d`$. The two conjugate-kernel conditions, the weight and tame-part witnesses, and this edge condition give all the conjuncts of the definition of an edge family.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/RallisInner/SharpData.lean#L400-L405)

```lean
lemma isEdgeFamily_of_paramsCorrespond [Nonempty n] [Nonempty n'] {γ : ∀ n [Fintype n], _} {ψ : _ →
  _} d [H : ∀ i n [Fintype n], (a i n).HasWeight (γ n) (ψ i)] (h : ParamsCorrespond (γ n) (γ n')
  (negIf d l) (negIf d l') s s') : IsEdgeFamily a (kernelPair l s) (kernelPair l' s') d
  (jointHarmonic (γ n) (γ n') (negIf d l) (negIf d l') s s') := ⟨isConjKernelPair_kernelPair
  (by simpa using h · |>.swap.hasLargeGap.neg), isConjKernelPair_kernelPair (h · |>.hasLargeGap), _,
  _, _, (H · _), (H · _), h.isEdge_jointHarmonic⟩
```
