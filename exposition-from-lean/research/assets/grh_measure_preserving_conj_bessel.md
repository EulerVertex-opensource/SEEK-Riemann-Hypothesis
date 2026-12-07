---
type: lemma
title: "Bessel conjugation preserves Haar measure on subgroups defined by matrix entries"
status: draft
source:
  kind: note
depends_on: [grh_exists_bessel_u_mul_to_bessel_h, grh_mem_unitri_group_of_mem_bessel_u, grh_mem_unitri_group_of_mem_floor_group, grh_norm_embed_h_mul, grh_to_bessel_h_mem]
uses_definitions: [grh_fi_level, grh_bessel_u]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "measurePreserving_conj_bessel"
  module: "Lib.DiscreteSeries.Bessel.RealMeasures"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bessel/RealMeasures.lean"
  lines: "54-73"
  statement_hash: "9a5ca3d3d0a1"
  proof_hash: "d66b81140ae0"
---

## Statement

Fix a shape $`\mathfrak s=(\varrho,\kappa,k_0)`$, where $`\varrho`$ is a natural number, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Let $`I=\{0,\ldots,\varrho-1\}\sqcup(\kappa\sqcup\{z\})\sqcup\{0,\ldots,\varrho-1\}`$ be the basis index set. Let $`G_1`$ be the complex unitary group for the Hermitian form with $`\varrho`$ hyperbolic pairs $`(e_a,e_a^*)`$, the identity form on $`X_0=\mathbb C^\kappa`$, and Gram entry $`-1`$ at $`z`$. Write $`\mathsf S`$ for the Bessel subgroup of $`G_1`$, acting upper unitriangularly on the ordered frame $`(e_1,\ldots,e_\varrho,z)`$.

Let $`L\le G_1`$ and let $`P`$ be a predicate on $`I\times I`$ such that, for every $`u\in G_1`$,

```math
u\in L\quad\Longleftrightarrow\quad\forall i,j\in I,\ P(i,j)\implies u_{ij}=\delta_{ij}.
```

For any Haar measure $`\mu`$ on $`L`$ and any $`s\in G_1`$, if $`\mathsf S\le N_{G_1}(L)`$ and $`s\in\mathsf S`$, then the map $`C_s:L\to L`$ given by $`C_s(u)=sus^{-1}`$ is measurable and satisfies $`(C_s)_*\mu=\mu`$.

## Proof

Let $`J`$ be the Gram matrix of the Hermitian form on $`\mathbb C^I`$ and write $`\mathbf 1`$ for the identity matrix. Since $`J^*=J`$ and $`J^2=\mathbf 1`$, $`J`$ is a Hermitian involution and hence unitary for the standard inner product. Every matrix $`g`$ with $`g^*Jg=J`$ satisfies $`|\det g|^2\det J=\det J\ne0`$ and is therefore invertible, so $`G_1=\{g\in M_I(\mathbb C):g^*Jg=J\}`$ is closed in the finite-dimensional matrix space $`M_I(\mathbb C)`$. The defining entry conditions of $`L`$ are closed, so $`L`$ is closed in $`G_1`$ and hence locally compact Hausdorff. For each $`a\in N_{G_1}(L)`$, conjugation $`C_a:L\to L`$ is a topological group automorphism with continuous inverse $`C_{a^{-1}}`$, so $`E\mapsto\mu(C_a E)`$ is again a Haar measure on $`L`$. By uniqueness of Haar measure, there is a unique positive real scalar $`\chi(a)`$ such that $`\mu(C_a E)=\chi(a)\mu(E)`$ for every Borel set $`E\subseteq L`$. Because $`C_{ab}=C_a\circ C_b`$, evaluating on a Borel set of finite positive measure gives $`\chi(ab)=\chi(a)\chi(b)`$ for all $`a,b\in N_{G_1}(L)`$.

Write $`B_R=\{y\in L:\|y\|\le R\}`$ for the sublevel set of the Euclidean operator norm. We bound $`\chi(t)\mu(B_2)`$ uniformly over $`t\in\mathsf S`$. By the [middle-block factorization](grh_exists_bessel_u_mul_to_bessel_h.md), write $`t=uh`$ with $`u`$ in the [Bessel unipotent subgroup](../definitions/grh_bessel_u.md) $`\mathsf U`$ and $`h`$ an embedded unitary on $`X_0`$. The factorization applies over $`\mathbb C`$ with trace-one element $`1/2`$, unit parameter $`1`$, and invertible Hermitian Gram matrix. Both factors normalize $`L`$ because both belong to $`\mathsf S`$. Indeed, at the frame length $`\varrho+1`$, the [unipotent inclusion](grh_mem_unitri_group_of_mem_bessel_u.md) gives this membership for $`u`$, while $`h`$ [belongs to the floor subgroup](grh_to_bessel_h_mem.md) and hence lies in $`\mathsf S`$ by the [floor subgroup inclusion](grh_mem_unitri_group_of_mem_floor_group.md).

For every $`g\in G_1`$, the relation $`g^*Jg=J`$ with $`J^2=\mathbf 1`$ gives $`g^{-1}=Jg^*J`$; since $`J`$ is unitary and taking the adjoint preserves the Euclidean operator norm, $`\|g^{-1}\|=\|g\|`$. The index set $`I`$ is nonempty (it contains $`z`$), so $`\|\mathbf 1\|=1`$, and hence $`1=\|u^{-1}u\|\le\|u^{-1}\|\|u\|=\|u\|^2`$, giving $`T=\|u\|\ge1`$. Put $`r=|I|`$, and recall the [level](../definitions/grh_fi_level.md) $`\ell:I\to\mathbb N`$, which assigns $`a`$ to index $`a`$ of the first block, $`\varrho`$ to every index of the middle block $`\kappa\sqcup\{z\}`$, and $`2\varrho-a`$ to index $`a`$ of the last block. Let $`d`$ be the real diagonal matrix with entries $`d_{ii}=T^{\varrho-\ell(i)}>0`$. Since $`d`$ is real diagonal, $`(d^*Jd)_{ij}=d_{ii}J_{ij}d_{jj}`$. The entry $`J_{ij}`$ is nonzero only when $`i=j\in\kappa\sqcup\{z\}`$, where $`\ell(i)=\varrho`$ and $`d_{ii}=1`$, or when $`i`$ and $`j`$ are paired outer indices for the same $`a\in\{0,\ldots,\varrho-1\}`$, where $`\ell(i)+\ell(j)=a+(2\varrho-a)=2\varrho`$ and $`d_{ii}d_{jj}=T^{2\varrho-2\varrho}=1`$. Thus $`d^*Jd=J`$, so $`d\in G_1`$. For every $`v\in G_1`$ and all $`i,j\in I`$,

```math
(d^{-1}vd)_{ij}=d_{ii}^{-1}v_{ij}d_{jj}=T^{\ell(i)-\ell(j)}v_{ij}.
```

Write $`A=d^{-1}ud-\mathbf 1`$, so $`A_{ij}=T^{\ell(i)-\ell(j)}u_{ij}-\delta_{ij}`$. If $`\ell(j)\le\ell(i)`$, then $`u_{ij}=\delta_{ij}`$ because $`u\in\mathsf U`$, and when $`i=j`$ the exponent is $`0`$, so $`A_{ij}=0`$. If $`\ell(i)<\ell(j)`$, then $`i\ne j`$ (so $`\delta_{ij}=0`$) and $`\ell(i)-\ell(j)\le-1`$; since $`T\ge1`$ and applying $`u`$ to the $`j`$-th standard basis vector of $`\mathbb C^I`$ gives $`|u_{ij}|\le\|u\|`$, we have

```math
|A_{ij}|=T^{\ell(i)-\ell(j)}|u_{ij}|\le\frac{\|u\|}{T}=1.
```

Expanding $`A=\sum_{i,j\in I}A_{ij}E_{ij}`$ in the matrix units $`E_{ij}`$ (each of Euclidean operator norm $`1`$), the triangle inequality yields $`\|A\|\le\sum_{i,j\in I}|A_{ij}|\le r^2\|u\|/T=r^2`$, and hence

```math
\|d^{-1}ud\|=\|\mathbf 1+A\|\le1+\|A\|\le1+r^2\frac{\|u\|}{T}=1+r^2.
```

Moreover, for any $`v\in G_1`$, the conjugation formula $`(d^{-1}vd)_{ij}=T^{\ell(i)-\ell(j)}v_{ij}`$ fixes diagonal entries (where $`\ell(i)-\ell(j)=0`$) and rescales each off-diagonal entry by the nonzero factor $`T^{\ell(i)-\ell(j)}>0`$, so $`(d^{-1}vd)_{ij}=\delta_{ij}`$ if and only if $`v_{ij}=\delta_{ij}`$. Thus $`d^{-1}vd\in L\iff v\in L`$, which means $`d\in N_{G_1}(L)`$. Setting $`q=h(d^{-1}ud)\in N_{G_1}(L)`$, multiplicativity of $`\chi`$ into the abelian group $`(0,\infty)`$ gives $`\chi(q)=\chi(h)\chi(d)^{-1}\chi(u)\chi(d)=\chi(u)\chi(h)=\chi(t)`$. Since $`h`$ is an embedded middle-block unitary, [left multiplication](grh_norm_embed_h_mul.md) by $`h`$ preserves the norm, giving $`\|q\|=\|d^{-1}ud\|\le1+r^2`$, and hence $`\|q^{-1}\|=\|q\|\le1+r^2`$. By submultiplicativity, every $`y\in B_2`$ satisfies $`\|C_q(y)\|=\|qyq^{-1}\|\le\|q\|\|y\|\|q^{-1}\|\le2(1+r^2)^2`$, so $`C_q(B_2)\subseteq B_{2(1+r^2)^2}`$. Since $`B_2`$ is closed in $`L`$, it is Borel, and therefore

```math
\chi(t)\mu(B_2)=\chi(q)\mu(B_2)=\mu(C_q(B_2))\le\mu(B_{2(1+r^2)^2}).
```

Let $`M=\sup_{t\in\mathsf S}\chi(t)\mu(B_2)`$. Because $`G_1`$ is closed in $`M_I(\mathbb C)`$, every norm sublevel set $`\{g\in G_1:\|g\|\le R\}`$ is closed and bounded in $`M_I(\mathbb C)`$ and hence compact; intersecting with the closed subgroup $`L`$ shows that $`B_{2(1+r^2)^2}`$ is compact in $`L`$, so $`M\le\mu(B_{2(1+r^2)^2})<\infty`$. Also $`M\ge\chi(\mathbf 1)\mu(B_2)=\mu(B_2)>0`$, since $`B_2`$ contains the open neighborhood $`\{y\in L:\|y\|<2\}`$ of $`\mathbf 1\in L`$ (as $`\|\mathbf 1\|=1<2`$). For $`s\in\mathsf S`$, since $`\chi(s)>0`$ and left multiplication by $`s`$ permutes $`\mathsf S`$,

```math
\chi(s)M=\sup_{t\in\mathsf S}\chi(s)\chi(t)\mu(B_2)=\sup_{t\in\mathsf S}\chi(st)\mu(B_2)=M.
```

Cancelling the finite positive number $`M`$ yields $`\chi(s)=1`$. Therefore the continuous map $`C_s`$ is Borel measurable, and for every Borel set $`E\subseteq L`$ we have $`\mu(E)=\mu(C_s(C_s^{-1}(E)))=\chi(s)\mu(C_s^{-1}(E))=((C_s)_*\mu)(E)`$, so $`(C_s)_*\mu=\mu`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bessel/RealMeasures.lean#L54-L73)

```lean
/-- Let S be the subgroup of G₁ of elements that agree with the identity matrix at a given set
of positions, normalised by the Bessel subgroup `besselS`. Then conjugation by any s in the
Bessel subgroup preserves every Haar measure μ on S. -/
lemma measurePreserving_conj_bessel {μ s} [IsHaarMeasure μ] (n : besselS ≤ normalizer S) (h :
  s ∈ besselS) : MeasurePreserving (fun u : S ↦ ⟨s * u.1 * s⁻¹, (n h u).1 u.2⟩) μ μ := by
  have := isClosed_of_entries_eq_one hS
  let c s : S ≃ₜ* S := by use S.normalizerMonoidHom s <;> exact .subtype_mk (by fun_prop) _
  let χ := MonoidHom.mk' (fun s ↦ Units.mk0 _ (mulEquivHaarChar_pos (c s)).ne')
    fun _ _ ↦ .trans (by ext; simp [← mulEquivHaarChar_trans, c]; rfl) (mul_comm ..)
  use by fun_prop, (one_smul ℝ≥0∞ _).symm.trans ((ENNReal.mul_eq_right (a := χ (inclusion n
    ⟨s, h⟩)) (b := ⨆ t, χ (inclusion n t) * μ {y | ‖y.1.1.1‖ ≤ 2})
    (by simpa using measure_sublevel_ne_zero _) (ne_top_of_le_ne_top
    ((isCompact_U_norm_le _).preimage_val.measure_ne_top (μ := μ)) (iSup_le fun ⟨t, m⟩ ↦ by
    obtain ⟨u, h, w, rfl⟩ := exists_besselU_mul_toBesselH m
    refine (exists_dilation (U.one_le_norm u)).elim fun d ⟨_, a, b⟩ ↦
      (mulEquivHaarChar_smul_preimage ..
      ).le.trans' (mul_le_mul' (mod_cast (fun v w d ↦ show χ (v * w) ≤ χ (w * (d⁻¹ * v * d)) by
      simp [mul_comm (χ v)]) ⟨_, n (mem_unitriGroup_of_mem_besselU h)⟩ ⟨_,
      n (mem_unitriGroup_of_mem_floorGroup (toBesselH_mem w))⟩ ⟨d, mem_normalizer_iff''.2 fun v ↦ by
     simp_rw [hS, a, one_apply]; congr! 3; split <;> simp [*, zpow_ne_zero]⟩) (μ.mono fun y k ↦ ?_))
    specialize b _ h; grw [div_self_le_one, ← norm_embedH_mul] at b
    exact norm_mul_le_of_le (norm_mul_le_of_le b k) ((U.norm_inv _).trans_le b)))).1 (.trans (by
    simp [mul_iSup]) (Equiv.mulLeft ⟨s, h⟩).iSup_comp) ▸ mulEquivHaarChar_smul_map ..)
```
