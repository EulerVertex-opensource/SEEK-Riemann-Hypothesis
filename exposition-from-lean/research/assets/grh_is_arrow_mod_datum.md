---
type: lemma
title: "Forward and reverse theta lifts for a modulus datum along an edge"
status: draft
source:
  kind: note
depends_on: [grh_vac_elem_mem_finite_part, grh_name_mem_finite_part, grh_exists_level_pair_weil, grh_pair_weil_integrated_fin, grh_pair_weil_integrated, grh_gap_mem_rapid_functions, grh_lift_mul_right]
uses_definitions: [grh_pair_theta_ker, grh_mod_datum, grh_poly_vector, grh_is_arrow, grh_weil_data, grh_is_edge_family, grh_has_weight, grh_is_edge_2, grh_real_pair_weil, grh_theta_kernel_swap, grh_modulus_lift_fn, grh_vec_to_mat, grh_name, grh_vac_elem, grh_integrated]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsEdgeFamily.isArrow_modDatum"
  module: "Lib.SiegelWeil.RallisInner.SharpData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/RallisInner/SharpData.lean"
  lines: "418-421"
  statement_hash: "8ecf6af0a95a"
  proof_hash: "7daadac64160"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with fixed [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`N,N'`$ be finite index sets, let $`s:N\to\{\pm1\}`$ and $`s':N'\to\{\pm1\}`$, and let $`S,T`$ be the corresponding Hermitian spaces with adelic frames. In these frames their Gram matrices become $`\mathrm{diag}(s)`$ and $`\mathrm{diag}(s')`$ at each infinite place and the identity at the finite places. Write $`V_E^\infty`$ for the set of infinite places of $`E`$ and $`G_\infty(E,s)=\prod_{w\in V_E^\infty}U(\mathrm{diag}(s))(\mathbb C)`$, with the analogous notation for $`s'`$.

Fix a nonzero ideal $`\mathfrak m\subseteq\mathcal O_E`$ coprime to its complex conjugate, an arbitrary function $`\Psi:\mathrm{Mat}_{N'\times N}(\mathcal O_E/\mathfrak m)\to\mathbb C`$, and a complex polynomial $`P`$ with variables indexed by $`V_E^\infty\times(N'\times N)`$. Let $`I`$ be any index set and let $`a(i,J)`$ be an automorphic character for each $`i\in I`$ and each finite index set $`J`$. Here an automorphic character is a continuous circle-valued character of the norm-one adeles of $`E`$ that is trivial on rational points. Let $`k`$ and $`k'`$ be Boolean-indexed families of complex-valued functions on $`G_\infty(E,s)`$ and $`G_\infty(E,s')`$, respectively, and fix a Boolean $`d`$.

Suppose that $`(a,k,k',d,P)`$ is an [edge family](../definitions/grh_is_edge_family.md). This means that for every Boolean $`b`$, both $`k(b)`$ and $`k'(b)`$ are cusp kernels of order zero and $`k(\neg b)=\overline{k(b)}`$, $`k'(\neg b)=\overline{k'(b)}`$ pointwise. It also means that there exist weights $`\gamma,\gamma':V_E^\infty\to\mathbb Z`$ and a family of tame parts $`\psi_i=(\psi_{i,w})_{w\text{ finite}}`$ such that every $`a(i,N)`$ [has weight](../definitions/grh_has_weight.md) $`\gamma`$ with tame part $`\psi_i`$ and every $`a(i,N')`$ has weight $`\gamma'`$ with tame part $`\psi_i`$. Each $`\psi_{i,w}`$ is a complex-valued multiplicative character of the residue field at $`w`$. For these weights, $`v_P`$ is an [edge](../definitions/grh_is_edge_2.md) from $`k(d)`$ to $`k'(d)`$ for the [real pair Weil representation](../definitions/grh_real_pair_weil.md) $`\omega^\infty_{\gamma,\gamma'}`$. The [Fock vector](../definitions/grh_poly_vector.md) $`v_P`$ is $`P(\zeta(x))e^{-\sum_c |x_c|^2/2}`$, where at $`c=(w,r,j)`$ the coordinate $`\zeta(x)_c`$ equals $`\overline{x_c}`$ if $`s'(r)s(j)=1`$ and $`x_c`$ if $`s'(r)s(j)=-1`$.

Then for every $`i\in I`$, let $`K=\mathcal K^{S,T}_{a(i,N),a(i,N')}`$ be the [theta kernel](../definitions/grh_pair_theta_ker.md) and $`\phi=v_P\otimes\Psi\otimes\varphi^\circ`$ the [modulus datum](../definitions/grh_mod_datum.md) for $`S,T,\mathfrak m`$. The following both hold:

- Every form of type $`k(d)`$ on $`S`$ belongs to $`S`$'s space of rapidly decreasing automorphic functions, and its theta lift by $`K`$ with datum $`\phi`$ is a form of type $`k'(d)`$ on $`T`$.
- Every form of type $`k'(\neg d)`$ on $`T`$ belongs to $`T`$'s space of rapidly decreasing automorphic functions, and its theta lift by the [swapped kernel](../definitions/grh_theta_kernel_swap.md) $`K^{\mathrm{swap}}`$ with the same datum $`\phi`$ is a form of type $`k(\neg d)`$ on $`S`$. The swapped kernel exchanges the two group arguments and retains the theta functional.

## Proof

Choose $`\gamma,\gamma',\psi`$ and the real edge supplied by the edge-family hypothesis. Fix $`i\in I`$. The weight assertions for this $`i`$ say that $`a(i,N)`$ has weight $`\gamma`$ with tame part $`\psi_i`$, and $`a(i,N')`$ has weight $`\gamma'`$ with tame part $`\psi_i`$.

Put $`V=\mathrm{Hom}(S,T)`$ and let $`D`$ be the set of finite places dividing $`\mathfrak m`$. Let $`F=\mathrm{infl}_{\mathfrak m}(\Psi\circ\mathrm{vec}^{-1})`$, the [inflation](../definitions/grh_modulus_lift_fn.md) of $`\Psi`$ composed with the [reshaping of index-pair functions into matrices](../definitions/grh_vec_to_mat.md). This function on finite adelic vectors evaluates $`\Psi`$ on the matrix of reduced coordinates when every coordinate is integral at the places in $`D`$, and is zero otherwise. Let $`f=\mathcal N_D(F)\varphi^\circ_V`$, where $`\mathcal N_D`$ is the [naming map](../definitions/grh_name.md) of $`V`$ and $`\varphi^\circ_V`$ is the [vacuum element](../definitions/grh_vac_elem.md). Since [the vacuum element lies in the finite part](grh_vac_elem_mem_finite_part.md), it belongs to $`V`$'s finite part, the span of its finite Heisenberg translates. Since [the naming operator preserves the finite part](grh_name_mem_finite_part.md), $`f`$ belongs to it as well. The definition of the modulus datum gives

```math
\phi=I_V(v_P)f,
```

where $`I_V`$ is the [integrated Heisenberg action](../definitions/grh_integrated.md). We now prove that

```math
\phi\text{ is an arrow from }k(d)\text{ to }k'(d)\text{ for }K
\quad\text{and}\quad
\phi\text{ is an arrow from }\overline{k'(d)}\text{ to }\overline{k(d)}\text{ for }K^{\mathrm{swap}}.
```

Since $`f`$ belongs to $`V`$'s finite part, [open-subgroup invariance of finite-part vectors in the dual-pair Weil representation](grh_exists_level_pair_weil.md) for the characters $`a(i,N)`$ and $`a(i,N')`$ yields open subgroups $`L_S`$ and $`L_T`$ of the finite adelic unitary groups of $`S`$ and $`T`$, respectively, such that $`\omega_K((1,u),(1,u'))f=f`$ for all $`u\in L_S`$ and $`u'\in L_T`$, where $`\omega_K=\omega_{a(i,N),a(i,N')}`$ is the representation of $`K`$. Since [finite adelic Weil operators commute with archimedean integration](grh_pair_weil_integrated_fin.md), it follows that

```math
\omega_K\bigl((1,u),(1,u')\bigr)\phi
=I_V(v_P)\bigl(\omega_K\bigl((1,u),(1,u')\bigr)f\bigr)
=I_V(v_P)f
=\phi
```

for all $`u\in L_S`$ and $`u'\in L_T`$. Taking $`u=1\in L_S`$ gives $`\omega_K(1,(1,u'))\phi=\phi`$ for every $`u'\in L_T`$, and taking $`u'=1\in L_T`$ gives $`\omega_{K^{\mathrm{swap}}}(1,(1,u))\phi=\omega_K((1,u),1)\phi=\phi`$ for every $`u\in L_S`$.

Furthermore, because $`a(i,N)`$ has weight $`\gamma`$ with tame part $`\psi_i`$ and $`a(i,N')`$ has weight $`\gamma'`$ with tame part $`\psi_i`$, the [archimedean action of the adelic Weil representation on integrated vectors](grh_pair_weil_integrated.md) shows that

```math
\omega_K\bigl((x,1),(x',1)\bigr)\bigl(I_V(v)f_0\bigr)
=I_V\bigl(\omega^\infty_{\gamma,\gamma'}(x,x')v\bigr)f_0
```

for all $`x\in G_\infty(E,s)`$, $`x'\in G_\infty(E,s')`$, every vector $`v`$ in the archimedean Fock space of $`V`$, and every $`f_0\in\mathcal S(V)`$. By the definition of the [swapped kernel](../definitions/grh_theta_kernel_swap.md), $`\omega_{K^{\mathrm{swap}}}((x',1),(x,1))=\omega_K((x,1),(x',1))`$, so the same identity holds for $`K^{\mathrm{swap}}`$ with the swapped archimedean action $`(\omega^\infty_{\gamma,\gamma'})^{\mathrm{sw}}(x',x)=\omega^\infty_{\gamma,\gamma'}(x,x')`$.

For the forward arrow, let $`y`$ be a form of type $`k(d)`$ on $`S`$. By the first clause of the forward half-edge condition in the definition of an [edge](../definitions/grh_is_edge_2.md), $`k(d)`$ is a cusp kernel of order $`0`$, so [forms of a cusp-kernel type are rapidly decreasing](grh_gap_mem_rapid_functions.md) implies that $`y`$ lies in $`S`$'s space of rapidly decreasing automorphic functions. Let $`F=\Theta_K(\phi,y)`$ be the theta lift of $`y`$ by $`K`$ with datum $`\phi`$. For every element $`h`$ of the adelic unitary group of $`T`$ and every $`u'\in L_T`$, [right translation of the theta lift](grh_lift_mul_right.md) gives

```math
F\bigl(h(1,u')\bigr)
=\Theta_K\bigl(\omega_K\bigl(1,(1,u')\bigr)\phi,\,y\bigr)(h)
=\Theta_K(\phi,y)(h)
=F(h),
```

so $`F`$ is right invariant under the open subgroup $`L_T`$. Applying the third clause of the forward half-edge condition (instantiated at the zero polynomial vector) to $`V`$, $`S`$, $`T`$, $`K`$, $`f`$, and $`y`$ using the archimedean intertwining identity above and the $`L_T`$-invariance of $`F`$, we conclude that $`F`$ is a form of type $`k'(d)`$ on $`T`$. Hence $`\phi`$ is an [arrow](../definitions/grh_is_arrow.md) from $`k(d)`$ to $`k'(d)`$ for $`K`$.

For the reverse arrow, let $`z`$ be a form of type $`\overline{k'(d)}`$ on $`T`$. By the first clause of the swapped half-edge condition in the definition of an [edge](../definitions/grh_is_edge_2.md), $`\overline{k'(d)}`$ is a cusp kernel of order $`0`$, so [forms of a cusp-kernel type are rapidly decreasing](grh_gap_mem_rapid_functions.md) shows that $`z`$ lies in $`T`$'s space of rapidly decreasing automorphic functions. For the theta lift $`F'=\Theta_{K^{\mathrm{swap}}}(\phi,z)`$, [right translation of the theta lift](grh_lift_mul_right.md) gives

```math
F'\bigl(g(1,u)\bigr)
=\Theta_{K^{\mathrm{swap}}}\bigl(\omega_{K^{\mathrm{swap}}}\bigl(1,(1,u)\bigr)\phi,\,z\bigr)(g)
=\Theta_{K^{\mathrm{swap}}}(\phi,z)(g)
=F'(g)
```

for every element $`g`$ of the adelic unitary group of $`S`$ and every $`u\in L_S`$, so $`F'`$ is right invariant under the open subgroup $`L_S`$. Applying the third clause of the swapped half-edge condition (again at the zero polynomial vector) to $`V`$, $`T`$, $`S`$, $`K^{\mathrm{swap}}`$, $`f`$, and $`z`$ using the swapped archimedean intertwining identity and the $`L_S`$-invariance of $`F'`$, we conclude that $`F'`$ is a form of type $`\overline{k(d)}`$ on $`S`$. Hence $`\phi`$ is an [arrow](../definitions/grh_is_arrow.md) from $`\overline{k'(d)}`$ to $`\overline{k(d)}`$ for $`K^{\mathrm{swap}}`$.

The conjugate-pair identities at $`d`$ identify the two types in the second arrow with $`k'(\neg d)`$ and $`k(\neg d)`$, in that order. By the definition of an [arrow](../definitions/grh_is_arrow.md), each arrow asserts rapid decay for every form of its source type and membership of its lift in the target form type. This gives both conclusions for the arbitrary index $`i`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/RallisInner/SharpData.lean#L418-L421)

```lean
/-- Along an edge, the datum with real part v_P and any finite part Ψ mod 𝔪 lifts forms of type
k d on S to forms of type k′ d on T, and descends forms of the conjugate types from T to S
(`IsArrow`). -/
lemma IsEdgeFamily.isArrow_modDatum : let K := pairThetaKer S T (a i n) (a i
    n'); let φ := modDatum S T 𝔪 Ψ (polyVector _ P)
    IsArrow K (k d) (k' d) φ ∧ IsArrow K.swap (k' !d) (k !d) φ := have ⟨A, B, _, _, _, _, _, v⟩ := h
  by simp [A d, B d, modDatum, v.isArrow, name_mem_finitePart]
```
