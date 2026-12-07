---
type: lemma
title: "Joint continuity of the determinant-twisted Weil representation of a unitary pair"
status: draft
source:
  kind: note
depends_on: [lib_bochner_integral_basic]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_space_2, grh_aut_char, grh_g, grh_space_hom, grh_pair_weil, grh_g_inf_2, grh_g_mat, grh_to_unitary, grh_hom_signs, grh_std_form_2, grh_pair_char, grh_space_omega, grh_weil_rep, grh_adelic_action, grh_heis_rep, grh_u1d4ae]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "continuous_pairWeil"
  module: "Lib.Weil.DualPair.PairSplitting"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/PairSplitting.lean"
  lines: "165-166"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding for each infinite place](../definitions/grh_cm_type_2.md) and a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n,n'`$ be finite index sets and $`S`$, $`T`$ [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) of signs $`s`$ on $`n`$ and $`s'`$ on $`n'`$. Let $`a,b\in\widehat{[U(1)]}`$ be [automorphic characters](../definitions/grh_aut_char.md), let $`G(E,s)`$, $`G(E,s')`$ be the [adelic unitary groups](../definitions/grh_g.md), and let $`\mathcal S(\mathrm{Hom}(S,T))`$ be the vacuum model of the [Hom space](../definitions/grh_space_hom.md), with its norm topology. Then the map

```math
G(E,s)\times G(E,s')\times\mathcal S(\mathrm{Hom}(S,T))\longrightarrow\mathcal S(\mathrm{Hom}(S,T)),\qquad \bigl((g,h),f\bigr)\longmapsto\omega_{a,b}(g,h)f,
```

is continuous, where $`\omega_{a,b}`$ is the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md) of the pair.

## Proof

**Step 0 (topologies and notation).** For a topological ring $`R`$ and a finite set $`m`$, $`\mathrm{Mat}_m(R)=R^{m\times m}`$ has the product topology and $`\mathrm{GL}_m(R)`$ the units topology, the initial topology of $`g\mapsto(g,g^{-1})\in\mathrm{Mat}_m(R)^2`$. A unitary group $`U(J)\subseteq\mathrm{GL}_m(R)`$ carries the subspace topology. For a sign function $`t`$ on a finite set $`m`$, the [archimedean factor](../definitions/grh_g_inf_2.md) $`G_\infty(E,t)=U(\mathrm{diag}t)^{V_E^\infty}`$, with $`U(\mathrm{diag}t)\subseteq\mathrm{GL}_m(\mathbb C)`$, has the product topology. The finite factor $`G_f\subseteq\mathrm{GL}_m(\mathbb A_{E,f})`$ has the subspace topology, and $`G(E,t)`$ [↗](../definitions/grh_g.md) $`=G_\infty\times G_f`$ has the product topology. The ring $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$ has the product topology and is a topological ring. The norm-one group $`U(1)(\mathbb A_E)`$ carries the subspace topology of $`\mathbb A_E`$, the circle $`S^1\subseteq\mathbb C`$ the subspace topology, and $`\mathcal S(H)`$ the topology of its norm $`\|c\|=\int|c|\,d\mu_{\mathbb A}`$.

For $`g\in G(E,t)`$ write $`g_w\in U(\mathrm{diag}t)`$ for its component at an infinite place $`w`$ and $`g_f\in G_f`$ for its finite component. The group law is componentwise, so $`(g^{-1})_w=g_w^{-1}`$ and $`(g^{-1})_f=g_f^{-1}`$. The [adelic matrix](../definitions/grh_g_mat.md) $`\mathrm{mat}(g)\in\mathrm{Mat}_m(\mathbb A_E)`$, the image under the [identification](../definitions/grh_to_unitary.md) $`G\cong U(J_{t,\mathbb A})`$, has $`(i,j)`$ entry $`\bigl(((g_w)_{ij})_w,(g_f)_{ij}\bigr)`$.

Put $`H=\mathrm{Hom}(S,T)`$, the [Hom space](../definitions/grh_space_hom.md), with index set $`n'\times n`$ and [signs](../definitions/grh_hom_signs.md) $`t=s'\otimes s`$. Put $`W=\mathbb A_E^{\,n'\times n}`$ and $`\mu=\mu_{\mathbb A}`$. Write $`\beta`$ for the bicharacter, $`e`$ for the vacuum vector of the [vacuum model](../definitions/grh_u1d4ae.md) $`M=\mathcal S(H)`$, and $`\varrho=\varrho_H`$ for its [Heisenberg representation](../definitions/grh_heis_rep.md). By the definitions of the [twisted Weil representation](../definitions/grh_pair_weil.md) and of the [determinant character](../definitions/grh_pair_char.md), for $`(g,h)\in G(E,s)\times G(E,s')`$ and $`f\in M`$,

```math
\omega_{a,b}(g,h)f=\chi_{a,b}(g,h)\,\omega_H\bigl(\rho_{\mathrm{Hom}}(g,h)\bigr)f,\qquad \chi_{a,b}(g,h)=a(\det h)\,b(\det g)^{-1}.
```

Here $`\omega_H`$ is the [adelic Weil representation](../definitions/grh_space_omega.md) of $`G(E,t)`$ on $`M`$. It is the [Weil representation](../definitions/grh_weil_rep.md) of the [adelic multiplier action](../definitions/grh_adelic_action.md) $`\mathcal A_t`$, so for $`k\in G(E,t)`$ and $`v\in M`$,

```math
\omega_H(k)v=\Delta(k)\int_Wv(y)\,\varrho(k\cdot y)e\,d\mu(y),\qquad k\cdot y=\mathrm{mat}(k)\,y,
```

a Bochner integral in $`M`$.

**Claim 1 (continuity into $`G`$).** Let $`X`$ be a topological space and $`F\colon X\to G(E,t)`$ a map. Then $`F`$ is continuous if and only if, for every infinite place $`w`$, the maps $`x\mapsto F(x)_w`$ and $`x\mapsto F(x)_w^{-1}`$ are continuous into $`\mathrm{Mat}_m(\mathbb C)`$, and $`x\mapsto F(x)_f`$ and $`x\mapsto F(x)_f^{-1}`$ are continuous into $`\mathrm{Mat}_m(\mathbb A_{E,f})`$. Consequently the maps $`g\mapsto g_w`$, $`g\mapsto g_w^{-1}`$, $`g\mapsto g_f`$, $`g\mapsto g_f^{-1}`$, inversion $`g\mapsto g^{-1}`$ on $`G(E,t)`$, and $`g\mapsto\mathrm{mat}(g)\in\mathrm{Mat}_m(\mathbb A_E)`$ are continuous.

*Proof.* A map into a product is continuous iff its components are, and the set $`V_E^\infty`$ is finite. A map into a subspace is continuous iff it is continuous into the ambient space. A map into $`\mathrm{GL}_m(R)`$ with its initial topology is continuous iff $`x\mapsto F(x)`$ and $`x\mapsto F(x)^{-1}`$ are continuous into $`\mathrm{Mat}_m(R)`$. This gives the criterion. Applied to $`F=\mathrm{id}`$, it gives continuity of the four component maps. Applied to $`F(g)=g^{-1}`$, whose components are $`g_w^{-1}`$ and $`g_f^{-1}`$ with inverses $`g_w`$ and $`g_f`$, it gives continuity of inversion. Each entry of $`\mathrm{mat}(g)`$ is the pair formed by the entries $`((g_w)_{ij})_w\in\mathbb C^{V_E^\infty}`$ and $`(g_f)_{ij}\in\mathbb A_{E,f}`$, which depend continuously on $`g`$. Since $`\mathbb A_E`$ has the product topology, $`\mathrm{mat}`$ is continuous. $`\square`$

**Claim 2 (the Hom action is continuous).** The map $`\rho_{\mathrm{Hom}}\colon G(E,s)\times G(E,s')\to G(E,t)`$ is continuous.

*Proof.* By the definition of $`\omega_{a,b}`$, $`\rho_{\mathrm{Hom}}(g,h)`$ is represented by $`\mathrm{mat}(h)\otimes(\mathrm{mat}(g^{-1}))^{\mathsf T}`$. Its component at $`w`$ is $`P_w=h_w\otimes(g_w^{-1})^{\mathsf T}`$ and its finite component is $`P_f=h_f\otimes(g_f^{-1})^{\mathsf T}`$, where $`(A\otimes B)_{(i,j),(k,\ell)}=A_{ik}B_{j\ell}`$. The mixed-product rule $`(A\otimes B)(C\otimes D)=AC\otimes BD`$ and $`(g^{-1})^{\mathsf T}g^{\mathsf T}=(gg^{-1})^{\mathsf T}=1`$ give

```math
P_w^{-1}=h_w^{-1}\otimes g_w^{\mathsf T},\qquad P_f^{-1}=h_f^{-1}\otimes g_f^{\mathsf T}.
```

Each entry of $`P_w`$, $`P_w^{-1}`$, $`P_f`$ and $`P_f^{-1}`$ is a product of an entry of $`h_w^{\pm1}`$ (resp. $`h_f^{\pm1}`$) and an entry of $`g_w^{\mp1}`$ (resp. $`g_f^{\mp1}`$). By Claim 1 these entries depend continuously on $`(g,h)`$, and multiplication in $`\mathbb C`$ and in $`\mathbb A_{E,f}`$ is continuous. So the criterion of Claim 1 holds and $`\rho_{\mathrm{Hom}}`$ is continuous. $`\square`$

**Claim 3 (the determinant and the character are continuous).** The map $`\det\colon G(E,t)\to U(1)(\mathbb A_E)`$ is continuous for every sign function $`t`$, and $`\chi_{a,b}\colon G(E,s)\times G(E,s')\to\mathbb C`$ is continuous.

*Proof.* We have $`\det g=\det\mathrm{mat}(g)`$. This is a polynomial with integer coefficients in the entries of $`\mathrm{mat}(g)`$, so it is continuous into the topological ring $`\mathbb A_E`$ by Claim 1. Its values lie in $`U(1)(\mathbb A_E)`$, which carries the subspace topology, so $`\det`$ is continuous into $`U(1)(\mathbb A_E)`$. The characters $`a,b\colon U(1)(\mathbb A_E)\to S^1`$ are continuous by the definition of $`\widehat{[U(1)]}`$ [↗](../definitions/grh_aut_char.md). Inversion on $`S^1`$, multiplication in $`\mathbb C`$, the inclusion $`S^1\subseteq\mathbb C`$ and the projections from $`G(E,s)\times G(E,s')`$ are continuous. Therefore $`(g,h)\mapsto a(\det h)\,b(\det g)^{-1}`$ is continuous. $`\square`$

**Claim 4 (first countability).** $`G(E,t)`$ is metrizable, hence first countable.

*Proof.* The map $`g\mapsto(g,g^{-1})`$ is a homeomorphism of $`\mathrm{GL}_m(\mathbb C)`$ onto a subspace of $`\mathrm{Mat}_m(\mathbb C)^2\cong\mathbb C^{2m^2}`$, by the definition of the units topology. So $`U(\mathrm{diag}t)`$ and the finite product $`G_\infty`$ are subspaces of a finite-dimensional normed space, hence metrizable. By the [definition](../definitions/grh_g.md) of $`G`$, $`G_f`$ is a Polish space, hence metrizable. A product of two metrizable spaces is metrizable, and metrizable spaces are first countable. $`\square`$

**Claim 5 (continuity of the action).** The map $`G(E,t)\times W\to W`$, $`(k,y)\mapsto k\cdot y=\mathrm{mat}(k)y`$, is continuous.

*Proof.* The coordinates of $`\mathrm{mat}(k)y`$ are finite sums of products of entries of $`\mathrm{mat}(k)`$ and coordinates of $`y`$. The entries of $`\mathrm{mat}(k)`$ depend continuously on $`k`$ by Claim 1, and $`\mathbb A_E`$ is a topological ring. $`\square`$

**Claim 6 (the integral operator is defined and uniformly Lipschitz).** Let $`k\in G(E,t)`$ and $`v\in M`$, and put $`\Phi_{k,v}(y)=v(y)\,\varrho(k\cdot y)e`$ for $`y\in W`$. Then $`\Phi_{k,v}`$ is Bochner integrable with $`\|\Phi_{k,v}(y)\|=|v(y)|\,\|e\|`$. The map $`I(k)\colon v\mapsto\int_W\Phi_{k,v}\,d\mu`$ is complex linear on $`M`$, and

```math
\|I(k)v\|\le\|e\|\,\|v\|,\qquad \|I(k)v-I(k)v'\|\le\|e\|\,\|v-v'\|\qquad(v,v'\in M).
```

*Proof.* The definition of the [adelic Heisenberg representation](../definitions/grh_heis_rep.md) gives that $`(z,u)\mapsto\varrho(z)u`$ is jointly continuous $`W\times M\to M`$, and that every $`\varrho(z)`$ is an isometry. Combined with Claim 5, $`y\mapsto\varrho(k\cdot y)e`$ is continuous $`W\to M`$. The group $`W`$ is second countable (a standing hypothesis of the [Weil representation](../definitions/grh_weil_rep.md) applied to $`\mathcal A_t`$), with its Borel $`\sigma`$-algebra. So this map is strongly $`\mu`$-measurable by part 1 of [the basic properties of the Bochner integral](../library/diestel_uhl_vector_measures/assets/lib_bochner_integral_basic.md). The scalar function $`v`$ is $`\mu`$-integrable, hence strongly $`\mu`$-measurable, so by the same part $`\Phi_{k,v}`$ is strongly $`\mu`$-measurable. By the isometry property, $`\|\Phi_{k,v}(y)\|=|v(y)|\,\|\varrho(k\cdot y)e\|=|v(y)|\,\|e\|`$. Hence $`\int\|\Phi_{k,v}\|\,d\mu=\|e\|\,\|v\|<\infty`$, so $`\Phi_{k,v}`$ is Bochner integrable by part 2. In particular the integral defining $`\omega_H(k)v`$ is that of an integrable function, so the convention "nonintegrable gives zero" does not intervene, and $`\omega_H(k)v=\Delta(k)I(k)v`$. The map $`v\mapsto\Phi_{k,v}`$ is complex linear, and the integral is linear on Bochner integrable functions (part 2), so $`I(k)`$ is linear. The norm inequality of part 2 gives $`\|I(k)v\|\le\int\|\Phi_{k,v}\|\,d\mu=\|e\|\,\|v\|`$. Applying this to $`v-v'`$ and using linearity gives the second inequality. $`\square`$

**Claim 7 (continuity in the group variable).** For each fixed $`v\in M`$, the map $`k\mapsto I(k)v`$ is continuous $`G(E,t)\to M`$.

*Proof.* By Claim 4 it suffices to show sequential continuity. Let $`k_j\to k`$ in $`G(E,t)`$. For every $`y\in W`$, $`k_j\cdot y\to k\cdot y`$ by Claim 5, hence $`\Phi_{k_j,v}(y)=v(y)\varrho(k_j\cdot y)e\to v(y)\varrho(k\cdot y)e=\Phi_{k,v}(y)`$ in $`M`$, by the continuity of $`z\mapsto\varrho(z)e`$ (Claim 6). Moreover $`\|\Phi_{k_j,v}(y)\|=|v(y)|\,\|e\|`$ for all $`j`$ and $`y`$, and $`|v|\,\|e\|`$ is $`\mu`$-integrable. Each $`\Phi_{k_j,v}`$ is strongly measurable by Claim 6. Dominated convergence for Bochner integrals (part 3 of [the basic properties of the Bochner integral](../library/diestel_uhl_vector_measures/assets/lib_bochner_integral_basic.md)) gives $`I(k_j)v=\int\Phi_{k_j,v}\,d\mu\to\int\Phi_{k,v}\,d\mu=I(k)v`$ in $`M`$. $`\square`$

**Claim 8 (joint continuity of the Weil representation).** The map $`G(E,t)\times M\to M`$, $`(k,v)\mapsto\omega_H(k)v`$, is continuous.

*Proof.* First, $`(k,v)\mapsto I(k)v`$ is continuous. Fix $`(k_0,v_0)`$ and $`\varepsilon>0`$. By Claim 7 there is a neighbourhood $`N`$ of $`k_0`$ with $`\|I(k)v_0-I(k_0)v_0\|<\varepsilon/2`$ for $`k\in N`$. For $`k\in N`$ and $`\|v-v_0\|<\varepsilon/(2\|e\|+1)`$, Claim 6 gives

```math
\|I(k)v-I(k_0)v_0\|\le\|I(k)v-I(k)v_0\|+\|I(k)v_0-I(k_0)v_0\|<\|e\|\,\frac{\varepsilon}{2\|e\|+1}+\frac{\varepsilon}{2}<\varepsilon .
```

Second, the multiplier $`\Delta\colon G(E,t)\to\mathbb C`$ is continuous; this is one of the requirements in the definition of the [adelic multiplier action](../definitions/grh_adelic_action.md) $`\mathcal A_t`$. Scalar multiplication $`\mathbb C\times M\to M`$ is continuous in the normed space $`M`$. Hence $`(k,v)\mapsto\Delta(k)\,I(k)v=\omega_H(k)v`$ (Claim 6) is continuous. $`\square`$

**Step 9 (assembly).** Write a point of the domain as $`((g,h),f)`$. The map $`((g,h),f)\mapsto(\rho_{\mathrm{Hom}}(g,h),f)`$ is continuous $`G(E,s)\times G(E,s')\times M\to G(E,t)\times M`$ by Claim 2. Composing with Claim 8, $`((g,h),f)\mapsto\omega_H(\rho_{\mathrm{Hom}}(g,h))f`$ is continuous. The scalar $`((g,h),f)\mapsto\chi_{a,b}(g,h)`$ is continuous by Claim 3. Scalar multiplication $`\mathbb C\times M\to M`$ is continuous. By Step 0,

```math
((g,h),f)\longmapsto\chi_{a,b}(g,h)\,\omega_H\bigl(\rho_{\mathrm{Hom}}(g,h)\bigr)f=\omega_{a,b}(g,h)f
```

is therefore continuous, which is the statement. $`\blacksquare`$

## Formalization

```lean
@[fun_prop] lemma continuous_pairWeil : Continuous fun q ↦ pairWeil S T a b (Prod.fst q) q.2 := by
  simp [pairChar, -circleChar_inv_apply]; fun_prop
```
