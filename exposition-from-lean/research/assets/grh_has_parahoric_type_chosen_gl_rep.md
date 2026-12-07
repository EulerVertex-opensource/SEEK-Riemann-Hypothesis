---
type: lemma
title: "Parahoric type of the chosen general linear action at a split place"
status: draft
source:
  kind: note
depends_on: [grh_smul_chosen_gl_rep_eq, grh_reduce_family_at_split]
uses_definitions: [grh_data_2, grh_aux_pair_2, grh_data_e, grh_weyl_index, grh_aux_pair_kappa, grh_has_parahoric_type, grh_chosen_gl_rep, grh_level_of_2, grh_place_at, grh_aux_level, grh_level_char]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.hasParahoricType_chosenGLRep"
  module: "New.Trace.LabelRigidity"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Trace/LabelRigidity.lean"
  lines: "15-25"
  statement_hash: "16ea1e9898ea"
  proof_hash: "adf27667a05b"
---

## Statement

Let $`P`$ be a parameter datum, let $`D`$ be [admissible data](../definitions/grh_data_2.md) for $`P`$, and let $`E`$ be the [CM field](../definitions/grh_data_e.md) of $`D`$. Let $`n`$ and $`r`$ be finite index sets and let $`O`$ be an [auxiliary pair](../definitions/grh_aux_pair_2.md) for $`(E,r,n)`$. Write $`u_O\colon r\hookrightarrow n`$ for its injection, $`I=u_O(r)`$, and $`\psi_t=\psi^O_t`$ for the residue-field character of $`O`$ at a finite place $`t`$. Write $`E_t`$, $`\mathcal O_t`$, and $`\mathbf k_t`$ for the completion, its ring of integers, and its residue field. Let $`G=G_f(E,n)`$ be the finite adelic unitary group of the identity form, let $`T=I_{n,\kappa_O}`$ be the [set of families of chosen standard fillings](../definitions/grh_weyl_index.md) for the [mixed weight](../definitions/grh_aux_pair_kappa.md) $`\kappa_O`$, and let $`A`$ be the complex vector space of functions $`G\to(T\to\mathbb C)`$. Write $`R=\rho_{\mathrm{reg}}`$ for the right regular action on $`A`$, so that $`(R(a)f)(h)=f(ha)`$.

Let $`S\subseteq A`$ be a complex subspace and let $`\pi`$ be a complex linear representation of $`G`$ on $`S`$. Let $`K`$ be the [congruence level subgroup](../definitions/grh_level_of_2.md) attached to the family $`(w_j)_j`$ of [level places](../definitions/grh_place_at.md) of $`O`$ and the [auxiliary residue level subgroup](../definitions/grh_aux_level.md) $`\bar K_O`$ for $`u_O`$, and let $`\chi=\chi_O`$ be the [level character](../definitions/grh_level_char.md) of $`O`$. Thus $`K`$ consists of the integral adelic elements whose reductions fix every coordinate vector indexed by $`I`$ at each chosen place and preserve the complementary coordinate span at each twist place. The character $`\chi`$ is the product over the twist indices of $`\psi_t^{-1}`$ evaluated on the determinant of the $`I\times I`$ block of the reduction at the corresponding place $`t`$. Let $`u`$ lie in the level subspace of $`S`$ defined by $`\pi(h)u=\chi(h)u`$ for every $`h\in K`$.

Let $`i`$ be a chosen index of $`O`$, put $`w=w^{\mathrm{ch}}_i`$, and assume that $`\bar w\ne w`$, where $`\bar w`$ is the conjugate place. Write $`\iota_w\colon\mathrm{GL}_n(E_w)\to G`$ for the split-place embedding, whose component at $`w`$ is the given matrix and whose components away from $`w`$ and $`\bar w`$ are the identity. Let $`f\in A`$ and assume that for every $`k\in\mathrm{GL}_n(E_w)`$,

```math
\pi(\iota_w(k))u=R(\iota_w(k))f
```

as elements of $`A`$. For $`x\in\mathrm{GL}_r(\mathbf k_w)`$, let $`x^{(i)}`$ be the family on the chosen indices with component $`x`$ at $`i`$ and identity elsewhere, and set $`F(x)=\rho_{O,\pi}(x^{(i)})u`$, viewed as an element of $`A`$, where $`\rho_{O,\pi}`$ is the [determinant-twisted action of the chosen residue groups](../definitions/grh_chosen_gl_rep.md).

Then $`f`$ has [parahoric type](../definitions/grh_has_parahoric_type.md) at $`w`$ for the embedding $`u_O`$, the block labels $`b\colon n\to\{0,1\}`$ given by $`b(a)=0`$ on $`I`$ and $`b(a)=1`$ elsewhere, the character $`\psi_w^{-1}`$ on block $`0`$, the trivial character on block $`1`$, and the family $`F`$. Explicitly, $`b(a)=0`$ if and only if $`a\in I`$. For every $`k\in\mathrm{GL}_n(\mathcal O_w)`$ and every $`x\in\mathrm{GL}_r(\mathbf k_w)`$, if the reduction $`\bar k`$ is block upper triangular in the block order $`I,n\setminus I`$ and its submatrix with rows and columns indexed by $`u_O`$ is the matrix underlying $`x`$, then

```math
R(\iota_w(k))f=\psi_w(\det x)^{-1}F(x).
```

## Proof

The block-label equivalence follows from the definition of $`b`$. Fix $`k`$ and $`x`$ satisfying the block conditions. Let $`J`$ be the disjoint union of the chosen and twist index sets, let $`w_j`$ be the level place of $`O`$ at $`j`$, and let $`j_0`$ be the chosen summand's copy of $`i`$. The element $`\iota_w(k)`$ lies in the integral adelic subgroup $`K_f`$. By [the reduction of a split-place insertion along a family of finite places](grh_reduce_family_at_split.md), its reduction family $`\tau`$ on $`J`$ equals $`\bar k`$ at $`j_0`$ and the identity elsewhere. This reduction fact applies because the combined place family of $`O`$ is injective and disjoint from its conjugate.

Define a family $`s_j\in\mathrm{GL}_r(\mathbf k_{w_j})`$ by $`s_{j_0}=x`$ and $`s_j=1`$ elsewhere. Let $`C_j`$ be the inclusion matrix over $`\mathbf k_{w_j}`$ with column $`q`$ equal to the coordinate vector indexed by $`u_O(q)`$. At every chosen index $`j\ne j_0`$ one has $`\tau_j C_j=C_j s_j`$ because both group components are identities. At every twist index $`j`$ the same reasoning gives $`\tau_j^{\mathsf T}C_j=C_j s_j^{\mathsf T}`$. At $`j_0`$, the entry of $`\bar k C_{j_0}`$ in row $`a`$ and column $`q`$ is $`\bar k_{a,u_O(q)}`$. This is zero for $`a\notin I`$ by block upper triangularity. For $`a=u_O(p)`$ it is $`x_{p,q}`$ by the submatrix hypothesis. These are exactly the entries of $`C_{j_0}x`$. This proves the required relation at $`j_0`$ and hence verifies all the matrix hypotheses of [the action of an integral adelic element through its chosen residue blocks](grh_smul_chosen_gl_rep_eq.md).

Applying that identity to $`u`$ and viewing its equality in $`A`$ gives

```math
\pi(\iota_w(k))u=\left(\prod_{j\in J}(\psi_{w_j}^{-1})(\det s_j)\right)F(x),
```

since the restriction of $`s`$ to the chosen indices is $`x^{(i)}`$. At each $`j\ne j_0`$, the determinant is $`1`$ and the character factor is $`1`$. At $`j_0`$, the determinant of $`x`$ is a unit, so the inverse character takes the value $`\psi_w(\det x)^{-1}`$. These computations also apply if $`r`$ is empty, with the empty matrix determinant equal to $`1`$. The assumed equality for all local matrices applies to the image of $`k`$ in $`\mathrm{GL}_n(E_w)`$ and replaces the left-hand side by $`R(\iota_w(k))f`$. Finally, the block-$`1`$ determinant is a unit because the diagonal block $`g_{11}`$ of a block upper triangular invertible matrix lies in a general linear group. The trivial multiplicative character therefore contributes $`1`$, giving precisely the action required by the definition of parahoric type.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Trace/LabelRigidity.lean#L15-L25)

```lean
/-- Let w in M be split, u of level `AuxPair.levelGroup` and character `AuxPair.auxLevelChar`,
π(k)u = kf for k in GL_n(E_w), F(g) = `AuxPair.chosenGLRep`(g at w)u. Then `HasParahoricType` holds:
integral k preserving the ι-span mod w, with ι-block x, give kf = ψ_w(det x)⁻¹F(x). -/
lemma Data.hasParahoricType_chosenGLRep {P} (D : Data P) {n} [Fintype n] {r} [Fintype r] {O :
  AuxPair D.E r n} {S : Submodule ℂ (_ → WeylIndex n O.κ → ℂ)} {π : Representation ℂ _ S} {u i v f}
  (e : ∀ k, (π (atSplit v k) u.1).1 = rightRegular ℂ _ _ (atSplit v k) f) :
  HasParahoricType f v O.incl (if · ∈ Set.range O.incl then 0 else 1) (O.ψ _)⁻¹ (s := 1) 1 fun g ↦
  (O.chosenGLRep π (Pi.mulSingle i g) u).1.1 := by
  use by simp, fun k g a b ↦ e _ ▸ congr($(O.smul_chosenGLRep_eq u (Sum.rec (Pi.mulSingle i g) 1)
    (reduceFamily_atSplit (.inl i) k) (Sum.rec (fun j ↦ ?_) (by simp))).1).symm.trans (by
    simp +contextual [Finset.prod_eq_single i, -Matrix.GeneralLinearGroup.val_det_apply]; rfl)
  obtain rfl | _ := eq_or_ne j i <;> simp [*]
  erw [← b, mul_inclMatrix, eq_inclMatrix_mul_iff]
  aesop
```
