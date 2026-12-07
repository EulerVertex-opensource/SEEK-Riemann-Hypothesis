---
type: lemma
title: "Class membership under Tate duality"
status: draft
source:
  kind: note
depends_on: [grh_in_class_is_pot_crys, grh_exists_tate_twist_unit, grh_is_admissible_exists_basis, grh_is_admissible_of_jointly_injective, grh_jump_eq_of_pairing, grh_linear_frob_apply, grh_base_change_linear_frob]
uses_definitions: [lib_amax_bmax, grh_in_class, grh_jump, grh_is_killed_by, grh_linear_frob, grh_is_admissible_2, grh_is_pot_crys, grh_dpcris, grh_fixed_periods]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.InClass.dual"
  module: "Lib.PadicHodge.Crystalline.PairingDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Crystalline/PairingDefs.lean"
  lines: "43-45"
  statement_hash: "cde7efc04825"
  proof_hash: "a6bc4ec0354d"
---

## Statement

Let $`p`$ be a prime and let $`O`$ be a commutative $`\mathbb Z_p`$-algebra that is finite as a $`\mathbb Z_p`$-module. Let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image. Let $`F`$ be a filter on $`\Gamma`$, let $`K(s,Q)`$ be a predicate on $`\Gamma\times O[X]`$, and let $`U`$ assign a finite subset of $`\mathbb Z`$ to each $`\mathbb Z_p`$-algebra homomorphism $`\gamma\colon O\to\mathbb C_p`$. Let $`Y`$ be a Galois lattice, meaning a finite free $`O`$-module with a compatible $`\mathbb Z_p`$-module structure and an $`O`$-linear representation of $`\Gamma`$.

Write $`N=\mathcal N_\Gamma=j^*\mathcal N_{G_p}(1)`$ for the comap of the identity neighborhood filter, $`B=B_{\mathrm{cris}}`$ for [Colmez’s period ring](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) $`B_{\max}`$, and $`\chi\colon\Gamma\to\mathbb Z_p^\times`$ for the cyclotomic character pulled back along $`j`$. For a Galois lattice $`T`$ with representation $`\rho_T`$, we say that $`T`$ [lies in the class](../definitions/grh_in_class.md) $`(F,K,U)`$ when all three conditions hold.

1. The elements of $`B\otimes_{\mathbb Z_p}T`$ fixed by $`j(g)\otimes\rho_T(g)`$ for $`(N\vee F)`$-almost every $`g`$ span $`B\otimes_{\mathbb Z_p}T`$ over $`B`$.
2. For every $`\mathbb Z_p`$-algebra homomorphism $`\gamma\colon O\to\mathbb C_p`$ and every $`u\in\mathbb Z`$, if $`\dim_{\overline{\mathbb Q}_p}\mathrm{HT}_u(\rho_T,\gamma)\ne0`$, then $`u\in U(\gamma)`$. This [jump multiplicity](../definitions/grh_jump.md) is the $`\overline{\mathbb Q}_p`$-dimension, recorded as zero if infinite, of the space $`\mathrm{HT}_u(\rho_T,\gamma)`$ of $`\gamma`$-semilinear maps $`f\colon T\to\mathbb C_p`$ such that, for each $`x\in T`$, the equality $`f(\rho_T(g)x)=\chi(g)^{-u}j(g)(f(x))`$ holds for $`N`$-almost every $`g`$.
3. For every $`s\in\Gamma`$ and every $`Q\in O[X]`$, if $`K(s,Q)`$ holds and $`j(s)`$ lies in inertia, then $`Q`$ [kills](../definitions/grh_is_killed_by.md) $`\beta^{\rho_T}_{s,0}`$ on $`\rho_T`$. This requires the spanning condition in item 1 with $`N`$ in place of $`N\vee F`$, together with the vanishing of $`Q`$ evaluated at the [chosen](../definitions/grh_linear_frob.md) $`B`$-linear endomorphism $`\beta^{\rho_T}_{s,0}`$ of $`B\otimes_{\mathbb Z_p}T`$, with each coefficient $`a\in O`$ acting on the $`T`$ factor by multiplication by $`a`$.

Suppose $`Y`$ lies in the class $`(F,K,U)`$. Then its Tate dual $`Y^\vee(1)=\mathrm{Hom}_O(Y,O(1))`$ lies in the class $`(F,K^\vee,U^\vee)`$, where $`O(1)`$ is the $`O`$-module $`O`$ with $`\Gamma`$ acting by $`\chi`$ through the algebra map $`\mathbb Z_p\to O`$, and

```math
K^\vee(s,Q)\iff K(s^{-1},Q),\qquad U^\vee(\gamma)=\{-v-1\mid v\in U(\gamma)\}.
```

## Proof

Put $`F_*=N\vee F`$, write $`\rho=\rho_Y`$, and let $`\sigma=\rho_{Y^\vee(1)}`$ be the representation on $`Y^\vee(1)`$. The first condition on $`Y`$ says that $`\rho`$ is admissible along $`F_*`$, and $`N\le F_*`$ in the filter order because $`F_*`$ is the join. Since $`O(1)`$ has underlying $`O`$-module $`O`$, the identity on the underlying linear maps gives an $`O`$-linear isomorphism $`b\colon Y^\vee(1)\to\mathrm{Hom}_O(Y,O)`$. The action on the Hom module is given by $`(\sigma(g)f)(x)=\chi(g)f(\rho(g^{-1})x)`$, with $`\chi(g)`$ acting through $`\mathbb Z_p\to O`$. Since $`\rho(g^{-1})\rho(g)`$ is the identity, for every $`g\in\Gamma`$, $`f\in Y^\vee(1)`$, and $`y\in Y`$ we have

```math
b(\sigma(g)f)(\rho(g)y)=\chi(g)b(f)(y).
```

Since $`Y`$ is finite free over $`O`$, choose a finite $`O`$-basis $`(e_l)_{l\in I}`$ of $`Y`$; its dual family in $`\mathrm{Hom}_O(Y,O)`$ shows that $`Y^\vee(1)`$ is again a finite free $`O`$-module with compatible $`\mathbb Z_p`$-module structure through $`\mathbb Z_p\to O`$. Let $`\tau_\chi`$ denote the $`O`$-linear representation of $`\Gamma`$ on $`O(1)`$ given by $`\tau_\chi(g)(r)=\chi(g)r`$. Recall that $`N\le F_*`$ means every member of $`F_*`$ belongs to $`N`$, hence contains $`j^{-1}(V)`$ for some neighborhood $`V`$ of $`1`$ in $`G_p`$. Also $`p`$ is a unit in $`B=B^+[1/\mu]`$ (since $`B^+=A_{\max}[1/p]`$), and each $`j(g)`$ acts on $`B`$ by a $`\mathbb Z_p`$-linear unital ring automorphism.

Applying [a unit period trivializing a cyclotomic twist](grh_exists_tate_twist_unit.md) to the trivial representation $`\mathrm{id}_O`$ and its twist $`\tau_\chi(g)=\chi(g)^1\mathrm{id}_O`$ on $`O`$ (with exponent $`1`$) yields a unit $`u_{\mathrm{cyc}}\in B^\times`$ such that for $`n=0`$, every $`g\in\Gamma`$, and every $`w\in B\otimes_{\mathbb Z_p}O`$, $`(j(g)\otimes\tau_\chi(g))(u_{\mathrm{cyc}}w)=u_{\mathrm{cyc}}(j(g)\otimes\mathrm{id}_O)(w)`$. Taking $`w=1\otimes r`$ with $`r\in O`$ gives

```math
(j(g)\otimes\tau_\chi(g))(u_{\mathrm{cyc}}\otimes r)=u_{\mathrm{cyc}}\otimes r\qquad\text{for all }g\in\Gamma,\ r\in O.
```

Because $`u_{\mathrm{cyc}}\in B^\times`$, we have $`1\otimes r=u_{\mathrm{cyc}}^{-1}(u_{\mathrm{cyc}}\otimes r)`$, so the elements fixed by all of $`\Gamma`$ span $`B\otimes_{\mathbb Z_p}O`$ over $`B`$; in particular, $`\tau_\chi`$ is [potentially crystalline](../definitions/grh_is_pot_crys.md).

**Condition 1 (admissibility along $`F_*`$).** We verify that $`\sigma`$ is [admissible along](../definitions/grh_is_admissible_2.md) $`F_*`$. If $`1_B=0_B`$ in $`B`$, then $`B\otimes_{\mathbb Z_p}Y^\vee(1)=0`$ and the claim is trivial; assume $`1_B\ne0_B`$ for the rest of this step.

Since $`O`$ is finitely generated over the principal ideal domain (and discrete valuation ring) $`\mathbb Z_p`$, its $`\mathbb Z_p`$-torsion submodule $`O_{\mathrm{tors}}`$ is finitely generated and hence annihilated by $`p^{e_O}`$ for some $`e_O\in\mathbb N`$, while $`O/O_{\mathrm{tors}}`$ is finite free over $`\mathbb Z_p`$. Choosing a splitting gives $`O=O_{\mathrm{free}}\oplus O_{\mathrm{tors}}`$ with a finite $`\mathbb Z_p`$-basis $`(o_1,\dots,o_m)`$ of $`O_{\mathrm{free}}`$ ($`m\ge0`$). Because $`p`$ is a unit in $`B`$, we have $`B\otimes_{\mathbb Z_p}O_{\mathrm{tors}}=0`$, so $`(1\otimes o_1,\dots,1\otimes o_m)`$ is a $`B`$-basis of $`B\otimes_{\mathbb Z_p}O`$, and multiplying by the unit $`u_{\mathrm{cyc}}\in B^\times`$ gives a $`B`$-basis $`(u_{\mathrm{cyc}}\otimes o_1,\dots,u_{\mathrm{cyc}}\otimes o_m)`$ of $`B\otimes_{\mathbb Z_p}O`$ fixed by $`j(g)\otimes\tau_\chi(g)`$ for every $`g\in\Gamma`$. Likewise, since $`Y`$ is finite free over $`O`$ and $`O`$ is finite over $`\mathbb Z_p`$, $`Y`$ is finitely generated over $`\mathbb Z_p`$ and decomposes as $`Y=Y_{\mathrm{free}}\oplus Y_{\mathrm{tors}}`$, where $`Y_{\mathrm{free}}`$ has a finite $`\mathbb Z_p`$-basis $`(y_1,\dots,y_n)`$ ($`n\ge0`$) and $`p^{e_Y}Y_{\mathrm{tors}}=0`$ for some $`e_Y\in\mathbb N`$. Again $`B\otimes_{\mathbb Z_p}Y_{\mathrm{tors}}=0`$, so $`(1\otimes y_1,\dots,1\otimes y_n)`$ is a $`B`$-basis of $`B\otimes_{\mathbb Z_p}Y`$.

By [the fixed-period basis lemma](grh_is_admissible_exists_basis.md) applied to $`\rho`$ and $`F_*`$ (which is coarser than $`N`$), there is a $`B`$-basis $`(d_i)_{i\in S}`$ of $`B\otimes_{\mathbb Z_p}Y`$ whose elements lie in the [set of periods fixed along](../definitions/grh_fixed_periods.md) $`F_*`$, $`(B\otimes_{\mathbb Z_p}Y)^{F_*}`$. Each of the finitely many elements $`1\otimes y_1,\dots,1\otimes y_n`$ is a finite $`B`$-linear combination of $`(d_i)_{i\in S}`$; let $`S_0\subseteq S`$ be the finite union of their supports (empty if $`n=0`$). Then $`\{d_i:i\in S_0\}`$ spans $`B\otimes_{\mathbb Z_p}Y`$ over $`B`$. If $`i\in S\setminus S_0`$, writing $`d_i`$ as a $`B`$-linear combination of $`\{d_{i'}:i'\in S_0\}`$ contradicts $`B`$-linear independence of $`(d_i)_{i\in S}`$ (as $`1_B\ne0_B`$). Hence $`S=S_0`$ is finite.

Let $`M=\mathrm{Hom}_{\mathbb Z_p}(Y,O)`$, with the $`\mathbb Z_p`$-linear representation $`\tau`$ of $`\Gamma`$ defined by $`(\tau(g)f)(y)=\chi(g)f(\rho(g^{-1})y)`$. Define a $`B`$-linear map

```math
\Psi\colon B\otimes_{\mathbb Z_p}M\longrightarrow\mathrm{Hom}_B(B\otimes_{\mathbb Z_p}Y,\,B\otimes_{\mathbb Z_p}O),\qquad\Psi(c\otimes f)(c'\otimes y)=(cc')\otimes f(y).
```

Evaluation on $`(y_1,\dots,y_n)`$ yields a split surjection $`\mathrm{ev}\colon M\to O^n`$ (split by extending maps on $`Y_{\mathrm{free}}`$ by $`0`$ on $`Y_{\mathrm{tors}}`$) whose kernel $`\mathrm{Hom}_{\mathbb Z_p}(Y_{\mathrm{tors}},O)`$ is killed by $`p^{e_Y}`$. Since tensoring with $`B`$ preserves direct sums and kills $`p^{e_Y}`$-torsion, $`1\otimes\mathrm{ev}`$ induces a $`B`$-linear isomorphism $`B\otimes_{\mathbb Z_p}M\xrightarrow{\sim}(B\otimes_{\mathbb Z_p}O)^n`$. Evaluation on the $`B`$-basis $`(1\otimes y_1,\dots,1\otimes y_n)`$ of $`B\otimes_{\mathbb Z_p}Y`$ is a $`B`$-linear isomorphism $`\mathrm{ev}_B\colon\mathrm{Hom}_B(B\otimes_{\mathbb Z_p}Y,B\otimes_{\mathbb Z_p}O)\xrightarrow{\sim}(B\otimes_{\mathbb Z_p}O)^n`$ satisfying $`\mathrm{ev}_B\circ\Psi=1\otimes\mathrm{ev}`$ (checked on pure tensors). Hence $`\Psi`$ is a $`B`$-linear isomorphism. Moreover, for all $`g\in\Gamma`$, $`z\in B\otimes_{\mathbb Z_p}M`$, and $`w\in B\otimes_{\mathbb Z_p}Y`$,

```math
\Psi\bigl((j(g)\otimes\tau(g))(z)\bigr)\bigl((j(g)\otimes\rho(g))(w)\bigr)=(j(g)\otimes\tau_\chi(g))\bigl(\Psi(z)(w)\bigr),
```

as both sides are bi-additive and agree on pure tensors $`z=c\otimes f`$, $`w=c'\otimes y`$ because $`j(g)`$ is multiplicative on $`B`$ and $`(\tau(g)f)(\rho(g)y)=\chi(g)f(y)`$.

Since $`(d_i)_{i\in S}`$ and $`(u_{\mathrm{cyc}}\otimes o_r)_{r=1}^m`$ are finite $`B`$-bases of $`B\otimes_{\mathbb Z_p}Y`$ and $`B\otimes_{\mathbb Z_p}O`$, the maps $`E_{i,r}\in\mathrm{Hom}_B(B\otimes_{\mathbb Z_p}Y,B\otimes_{\mathbb Z_p}O)`$ defined by $`E_{i,r}(d_{i'})=\delta_{i,i'}(u_{\mathrm{cyc}}\otimes o_r)`$ form a $`B`$-basis of $`\mathrm{Hom}_B(B\otimes_{\mathbb Z_p}Y,B\otimes_{\mathbb Z_p}O)`$, so $`z_{i,r}=\Psi^{-1}(E_{i,r})`$ ($`i\in S`$, $`1\le r\le m`$) form a $`B`$-basis of $`B\otimes_{\mathbb Z_p}M`$. Because $`S`$ is finite and each $`d_i`$ is fixed along $`F_*`$, the set $`G_0=\{g\in\Gamma:\forall i\in S,\ (j(g)\otimes\rho(g))(d_i)=d_i\}`$ belongs to $`F_*`$ (with $`G_0=\Gamma`$ if $`S=\emptyset`$). For every $`g\in G_0`$ and $`i'\in S`$,

```math
\Psi\bigl((j(g)\otimes\tau(g))(z_{i,r})\bigr)(d_{i'})=(j(g)\otimes\tau_\chi(g))\bigl(E_{i,r}(d_{i'})\bigr)=\delta_{i,i'}(j(g)\otimes\tau_\chi(g))(u_{\mathrm{cyc}}\otimes o_r)=E_{i,r}(d_{i'}).
```

By $`B`$-linearity on the basis $`(d_{i'})_{i'\in S}`$ and injectivity of $`\Psi`$, $`(j(g)\otimes\tau(g))(z_{i,r})=z_{i,r}`$ for all $`g\in G_0\in F_*`$. Thus every $`z_{i,r}`$ lies in $`(B\otimes_{\mathbb Z_p}M)^{F_*}`$, so $`\tau`$ is admissible along $`F_*`$.

Now consider the canonical inclusion $`\iota\colon Y^\vee(1)\hookrightarrow M`$ forgetting $`O`$-linearity (viewing $`f\in\mathrm{Hom}_O(Y,O(1))`$ as a $`\mathbb Z_p`$-linear map $`Y\to O`$). It is $`\mathbb Z_p`$-linear, injective, and satisfies $`\iota(\sigma(g)f)=\tau(g)(\iota(f))`$ for all $`g\in\Gamma`$ and $`f\in Y^\vee(1)`$. Applying [admissibility from a finite jointly injective family of equivariant maps](grh_is_admissible_of_jointly_injective.md) to the singleton family $`\{\iota\}`$ (with filter $`F_*`$, which is coarser than $`N`$) shows that $`\sigma`$ is admissible along $`F_*=N\vee F`$. This proves Condition 1. In addition, since $`N\le F_*`$, every element of $`(B\otimes_{\mathbb Z_p}Y^\vee(1))^{F_*}`$ lies in the set $`D_{\mathrm{pcris}}(\sigma)`$ of [potentially crystalline periods](../definitions/grh_dpcris.md), so $`\sigma`$ is [potentially crystalline](../definitions/grh_is_pot_crys.md).

**Condition 2 (Hodge–Tate jumps).** By [potential crystallinity of a lattice in the class](grh_in_class_is_pot_crys.md), $`\rho`$ is potentially crystalline. Since $`O`$ is finitely generated as a $`\mathbb Z_p`$-module, choosing a finite generating set $`g_1,\dots,g_q`$ containing $`1_O`$ and writing $`a g_i=\sum_{j=1}^q c_{ij}g_j`$ ($`c_{ij}\in\mathbb Z_p`$) for any $`a\in O`$ gives, via the adjugate of $`aI_q-(c_{ij})`$, that the monic polynomial $`\det(XI_q-(c_{ij}))\in\mathbb Z_p[X]`$ annihilates each $`g_i`$ and hence $`1_O`$; since $`\mathbb Z_p`$ is nonzero, this monic polynomial is nonzero, so $`O`$ is algebraic over $`\mathbb Z_p`$.

Fix a $`\mathbb Z_p`$-algebra homomorphism $`\gamma\colon O\to\mathbb C_p`$ and $`u\in\mathbb Z`$ with $`\dim_{\overline{\mathbb Q}_p}\mathrm{HT}_u(\sigma,\gamma)\ne0`$. Applying [Hodge–Tate jumps of a representation in perfect duality with a twist](grh_jump_eq_of_pairing.md) to $`\rho`$, $`\sigma`$, $`b\colon Y^\vee(1)\xrightarrow{\sim}\mathrm{Hom}_O(Y,O)`$, and exponent $`1`$ gives

```math
\dim_{\overline{\mathbb Q}_p}\mathrm{HT}_u(\sigma,\gamma)=\dim_{\overline{\mathbb Q}_p}\mathrm{HT}_{-u-1}(\rho,\gamma).
```

Hence $`\dim_{\overline{\mathbb Q}_p}\mathrm{HT}_{-u-1}(\rho,\gamma)\ne0`$, so Condition 2 for $`Y`$ puts $`v=-u-1\in U(\gamma)`$. Since $`-v-1=u`$, this gives $`u\in U^\vee(\gamma)`$.

**Condition 3 (inertia annihilators).** Fix $`s\in\Gamma`$ and $`Q(X)=\sum_{k=0}^d a_kX^k\in O[X]`$ such that $`K^\vee(s,Q)`$ holds and $`j(s)`$ lies in inertia (that is, $`(j(s),0)`$ is a Weil pair). By definition of $`K^\vee`$, $`K(s^{-1},Q)`$ holds. Because the inertia group of the valuation ring of $`\overline{\mathbb Q}_p`$ is a subgroup of $`G_p`$ and $`j`$ is a group homomorphism, $`j^{-1}`$ of that inertia group is a subgroup of $`\Gamma`$; in particular, $`(j(1),0)`$ and $`(j(s^{-1}),0)`$ are Weil pairs, and products of elements with image in inertia again have image in inertia. Condition 3 for $`Y`$ therefore gives that $`Q`$ kills $`\beta^{\rho}_{s^{-1},0}`$ on $`\rho`$:

```math
\sum_{k=0}^d L^\rho_{a_k}\circ(\beta^{\rho}_{s^{-1},0})^k=0\qquad\text{in }\mathrm{End}_B(B\otimes_{\mathbb Z_p}Y),
```

where for $`a\in O`$ we write $`L^\rho_a(c\otimes y)=c\otimes(ay)`$ on $`B\otimes_{\mathbb Z_p}Y`$ and $`L^\sigma_a(c\otimes f)=c\otimes(af)`$ on $`B\otimes_{\mathbb Z_p}Y^\vee(1)`$. Since $`\sigma`$ is already known to be potentially crystalline, it remains to show $`\sum_{k=0}^d L^\sigma_{a_k}\circ(\beta^{\sigma}_{s,0})^k=0`$.

Define the $`B`$-bilinear pairing $`\widetilde B\colon (B\otimes_{\mathbb Z_p}Y^\vee(1))\times(B\otimes_{\mathbb Z_p}Y)\to B\otimes_{\mathbb Z_p}O`$ by $`\widetilde B(c\otimes f,c'\otimes y)=(cc')\otimes b(f)(y)`$ (equivalently $`\widetilde B(z,w)=\Psi((1\otimes\iota)(z))(w)`$). We record five properties.

1. *Testing vanishing on the basis $`(e_l)_{l\in I}`$.* The map $`Y^\vee(1)\to O^I`$, $`f\mapsto(b(f)(e_l))_{l\in I}`$, is an $`O`$-linear (hence $`\mathbb Z_p`$-linear) isomorphism. Base-changing to $`B`$ yields a $`B`$-linear isomorphism $`J\colon B\otimes_{\mathbb Z_p}Y^\vee(1)\xrightarrow{\sim}\prod_{l\in I}(B\otimes_{\mathbb Z_p}O)`$ with $`l`$-th component $`J(z)_l=\widetilde B(z,1\otimes e_l)`$ (verified on pure tensors). Hence $`z=0`$ if and only if $`\widetilde B(z,1\otimes e_l)=0`$ for every $`l\in I`$.
2. *$`O`$-balance.* For all $`a\in O`$, $`z\in B\otimes_{\mathbb Z_p}Y^\vee(1)`$, and $`w\in B\otimes_{\mathbb Z_p}Y`$, $`\widetilde B(L^\sigma_a(z),w)=\widetilde B(z,L^\rho_a(w))`$. Indeed, both sides are $`B`$-bilinear and agree on pure tensors $`z=c\otimes f`$, $`w=c'\otimes y`$ because $`b(f)\in\mathrm{Hom}_O(Y,O)`$ is $`O`$-linear: $`(cc')\otimes(a\,b(f))(y)=(cc')\otimes b(f)(ay)`$.
3. *Multiplicativity of $`\beta^\sigma_{\cdot,0}`$ on inertia.* For any $`g_1,g_2\in\Gamma`$ with $`j(g_1),j(g_2)`$ in inertia, we claim $`\beta^\sigma_{1,0}=\mathrm{id}`$ and $`\beta^\sigma_{g_1g_2,0}=\beta^\sigma_{g_1,0}\circ\beta^\sigma_{g_2,0}`$. Both sides are $`B`$-linear and $`D_{\mathrm{pcris}}(\sigma)`$ spans $`B\otimes_{\mathbb Z_p}Y^\vee(1)`$ over $`B`$, so it suffices to check equality on $`x_0\in D_{\mathrm{pcris}}(\sigma)`$. By [the linear Frobenius on periods](grh_linear_frob_apply.md), $`\beta^\sigma_{1,0}(x_0)=(j(1)\otimes\sigma(1))(x_0)=x_0`$. For $`g_1,g_2`$, choose a neighborhood $`V`$ of $`1`$ in $`G_p`$ fixing $`x_0`$. Since conjugation by $`j(g_2)`$ is a homeomorphism of the topological group $`G_p`$ fixing $`1`$, $`V'=j(g_2)Vj(g_2)^{-1}`$ is a neighborhood of $`1`$ in $`G_p`$; for every $`h\in\Gamma`$ with $`j(h)\in V'`$, we have $`j(g_2^{-1}hg_2)\in V`$, so $`(j(h)\otimes\sigma(h))((j(g_2)\otimes\sigma(g_2))(x_0))=(j(g_2)\otimes\sigma(g_2))((j(g_2^{-1}hg_2)\otimes\sigma(g_2^{-1}hg_2))(x_0))=(j(g_2)\otimes\sigma(g_2))(x_0)`$. Thus $`x_0'=(j(g_2)\otimes\sigma(g_2))(x_0)`$ lies in $`D_{\mathrm{pcris}}(\sigma)`$. Three applications of [the linear Frobenius on periods](grh_linear_frob_apply.md) then give $`\beta^\sigma_{g_1,0}(\beta^\sigma_{g_2,0}(x_0))=\beta^\sigma_{g_1,0}(x_0')=(j(g_1)\otimes\sigma(g_1))(x_0')=(j(g_1g_2)\otimes\sigma(g_1g_2))(x_0)=\beta^\sigma_{g_1g_2,0}(x_0)`$. In particular, $`\beta^\sigma_{s^{-1},0}\circ\beta^\sigma_{s,0}=\beta^\sigma_{1,0}=\mathrm{id}`$.
4. *Invariance of $`\widetilde B`$ and adjunction.* For every $`g\in\Gamma`$ with $`j(g)`$ in inertia, $`\beta^{\tau_\chi}_{g,0}=\mathrm{id}_{B\otimes_{\mathbb Z_p}O}`$: each $`u_{\mathrm{cyc}}\otimes r`$ ($`r\in O`$) is fixed by all of $`\Gamma`$, hence lies in $`D_{\mathrm{pcris}}(\tau_\chi)`$ and is fixed by $`j(g)\otimes\tau_\chi(g)`$, so [the linear Frobenius on periods](grh_linear_frob_apply.md) gives $`\beta^{\tau_\chi}_{g,0}(u_{\mathrm{cyc}}\otimes r)=u_{\mathrm{cyc}}\otimes r`$, and these elements span $`B\otimes_{\mathbb Z_p}O`$ over $`B`$ because $`u_{\mathrm{cyc}}\in B^\times`$. Next, for all $`z\in B\otimes_{\mathbb Z_p}Y^\vee(1)`$ and $`w\in B\otimes_{\mathbb Z_p}Y`$, we have $`\widetilde B(\beta^\sigma_{g,0}(z),\beta^\rho_{g,0}(w))=\widetilde B(z,w)`$. Both sides are $`B`$-bilinear, so it suffices to check $`z\in D_{\mathrm{pcris}}(\sigma)`$ and $`w\in D_{\mathrm{pcris}}(\rho)`$. Intersecting neighborhoods of $`1`$ in $`G_p`$ fixing $`z`$ and $`w`$, the equivariance identity $`\widetilde B((j(h)\otimes\sigma(h))(z),(j(h)\otimes\rho(h))(w))=(j(h)\otimes\tau_\chi(h))(\widetilde B(z,w))`$ (verified on pure tensors from the pairing identity for $`b`$) shows that $`\widetilde B(z,w)\in D_{\mathrm{pcris}}(\tau_\chi)`$. Applying [the linear Frobenius on periods](grh_linear_frob_apply.md) to $`\sigma`$, $`\rho`$, and $`\tau_\chi`$ gives

   $`\displaystyle \widetilde B\bigl(\beta^\sigma_{g,0}(z),\,\beta^\rho_{g,0}(w)\bigr)=(j(g)\otimes\tau_\chi(g))\bigl(\widetilde B(z,w)\bigr)=\beta^{\tau_\chi}_{g,0}\bigl(\widetilde B(z,w)\bigr)=\widetilde B(z,w).`$

   Setting $`g=s^{-1}`$, replacing $`z`$ by $`\beta^\sigma_{s,0}(z)`$, and using $`\beta^\sigma_{s^{-1},0}\circ\beta^\sigma_{s,0}=\mathrm{id}`$ gives $`\widetilde B(\beta^\sigma_{s,0}(z),w)=\widetilde B(z,\beta^\rho_{s^{-1},0}(w))`$, and by induction on $`k\in\mathbb N`$,

   $`\displaystyle \widetilde B\bigl((\beta^\sigma_{s,0})^k(z),\,w\bigr)=\widetilde B\bigl(z,\,(\beta^\rho_{s^{-1},0})^k(w)\bigr).`$

5. *Commutation with $`O`$-scalars.* For every $`a\in O`$, multiplication by $`a`$ on $`Y`$ is a $`\mathbb Z_p`$-linear endomorphism commuting with $`\rho(g)`$ for all $`g\in\Gamma`$, whose base change to $`B`$ is $`L^\rho_a`$. By [intertwining of linear Frobenius by equivariant maps](grh_base_change_linear_frob.md) applied to $`\rho`$ and $`(j(s^{-1}),0)`$, $`L^\rho_a`$ commutes with $`\beta^\rho_{s^{-1},0}`$, and hence with $`(\beta^\rho_{s^{-1},0})^k`$ for every $`k\in\mathbb N`$.

Now fix $`z\in B\otimes_{\mathbb Z_p}Y^\vee(1)`$ and $`l\in I`$. Combining $`B`$-bilinearity of $`\widetilde B`$ with properties 2, 4, and 5 gives

```math
\begin{aligned}
\widetilde B\biggl(\sum_{k=0}^d\bigl(L^\sigma_{a_k}\circ(\beta^\sigma_{s,0})^k\bigr)(z),\,1\otimes e_l\biggr)
&=\sum_{k=0}^d\widetilde B\Bigl(z,\,\bigl((\beta^\rho_{s^{-1},0})^k\circ L^\rho_{a_k}\bigr)(1\otimes e_l)\Bigr)\\
&=\widetilde B\biggl(z,\,\sum_{k=0}^d\bigl(L^\rho_{a_k}\circ(\beta^\rho_{s^{-1},0})^k\bigr)(1\otimes e_l)\biggr)
=\widetilde B(z,0)=0.
\end{aligned}
```

By property 1, $`\sum_{k=0}^d(L^\sigma_{a_k}\circ(\beta^\sigma_{s,0})^k)(z)=0`$ for every $`z\in B\otimes_{\mathbb Z_p}Y^\vee(1)`$. Therefore $`Q`$ kills $`\beta^\sigma_{s,0}`$ on $`\sigma`$, completing the proof.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Crystalline/PairingDefs.lean#L43-L45)

```lean
lemma InClass.dual : InClass F (K ·⁻¹) (U · |>.image (-· - 1)) Y.tateDual :=
  (h.1.of_pairing (by simp) 1 1 (by simp)).imp_right (by grind [InClass, jump_tateDual, isPotCrys,
  inv, inv_inv])
```
