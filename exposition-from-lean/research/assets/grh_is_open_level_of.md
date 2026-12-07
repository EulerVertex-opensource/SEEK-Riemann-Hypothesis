---
type: lemma
title: "Openness of a level subgroup defined by finitely many reductions"
status: draft
source:
  kind: note
depends_on: [grh_principal_level_le_level_of, lib_integral_finite_adeles_compact_open]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_level_of_2, grh_principal_level]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "isOpen_levelOf"
  module: "Lib.Adelic.Unitary.CongruenceLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/CongruenceLevel.lean"
  lines: "138-140"
  statement_hash: "cfdcac2d6fa1"
  proof_hash: "ea83a618a7f4"
---

## Statement

Let $`E`$ be a CM number field, let $`n`$ be a finite matrix index set, and let $`\iota`$ be a finite set. For every family $`\mathbf w=(w_i)_{i\in\iota}`$ in the set of finite places $`\Sigma_f`$ of $`E`$ and every subgroup
```math
H\leq\prod_{i\in\iota}\mathrm{GL}_{n}(k_{w_i}),
```
where $`k_{w_i}`$ is the residue field at $`w_i`$, the [congruence level](../definitions/grh_level_of_2.md)
```math
K(\mathbf w,H)
=\{g\in K_0(E,n): (\mathrm{red}_{w_i}(g))_{i\in\iota}\in H\},
```
viewed through the inclusion $`K_0(E,n)\hookrightarrow G_f(E,n)`$ of the [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md), is open in the finite adelic unitary group $`G_f(E,n)`$ for the identity Hermitian form, with the topology induced from $`\mathrm{GL}_n(\mathbb A_{E,f})`$. The ambient group and its integral subgroup are
```math
G_f(E,n)=\{g\in\mathrm{GL}_n(\mathbb A_{E,f}): g^*g=I_n\},
\qquad
K_0(E,n)=G_f(E,n)\cap\mathrm{GL}_n(\widehat{\mathcal O}_E).
```
In these formulas, $`\mathbb A_{E,f}`$ is the ring of finite adeles, $`\widehat{\mathcal O}_E`$ is its subring of adeles integral at all finite places, and $`g^*`$ is the conjugate transpose for the CM involution. Here $`\mathrm{red}_{w_i}`$ is the reduction modulo $`w_i`$. No injectivity or conjugacy-separation condition is imposed on $`\mathbf w`$, and neither finite index set is required to be nonempty.

## Proof

Write $`\mathcal O=\mathcal O_E`$, let $`\mathfrak p_{w_i}`$ be the prime ideal underlying $`w_i`$, and set
```math
I=\bigcap_{i\in\iota}\mathfrak p_{w_i}.
```
The canonical map
```math
\mathcal O/I\longrightarrow \prod_{i\in\iota}\mathcal O/\mathfrak p_{w_i},
\qquad x+I\longmapsto (x+\mathfrak p_{w_i})_{i\in\iota},
```
is injective because equality in every component means that the difference of representatives belongs to $`I`$. The target is a finite product of finite residue fields, so $`\mathcal O/I`$ is finite. Let $`N=\mathrm N(I)=|\mathcal O/I|`$. The quotient contains its zero class, so $`N>0`$ and $`a=N\cdot 1`$ is nonzero in the characteristic-zero ring $`\mathcal O`$. The absolute norm of an ideal of finite index, viewed in $`\mathcal O`$, belongs to that ideal. Thus $`a\in I`$ and hence $`a\in\mathfrak p_{w_i}`$ for every $`i`$. For empty $`\iota`$, the intersection is $`\mathcal O`$, so $`N=1`$ and $`a=1`$.

Elements of the [principal level](../definitions/grh_principal_level.md) $`K(a)`$ reduce to the identity at every $`w_i`$, so $`K(a)\le K(\mathbf w,H)`$ by the [principal level containment lemma](grh_principal_level_le_level_of.md). Since $`E`$ is a number field, $`\widehat{\mathcal O}_E`$ is open in the restricted product $`\mathbb A_{E,f}`$ by part 1 of the [result on integral finite adeles](../library/cassels_global_fields/assets/lib_integral_finite_adeles_compact_open.md). Multiplication by the diagonal image of $`a\ne 0`$ is a homeomorphism with inverse multiplication by the diagonal image of $`a^{-1}\in E`$, so $`a\widehat{\mathcal O}_E`$ is open as well. Within $`G_f(E,n)`$, membership in $`K_0(E,n)`$ requires all entries of $`g`$ and $`g^{-1}`$ to lie in $`\widehat{\mathcal O}_E`$. These finitely many conditions are open by continuity of inversion and of the matrix entries. Intersecting $`K_0(E,n)`$ with the preimages of $`a\widehat{\mathcal O}_E`$ under the finitely many continuous maps $`g\mapsto(g-I_n)_{ij}`$ gives $`K(a)`$, so $`K(a)`$ is open in $`G_f(E,n)`$. Hence $`K(\mathbf w,H)`$ is open, since it is a union of cosets of $`K(a)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/CongruenceLevel.lean#L138-L140)

```lean
lemma isOpen_levelOf : (levelOf w H).IsOpen :=
  isOpen_mono (principalLevel_le_levelOf (mem_iInf.1 (absNorm_mem _))) (isOpen_principalLevel
  (mod_cast (Finite.of_injective _ (quotientInfToPiQuotient_inj _)).card_pos.ne'))
```
