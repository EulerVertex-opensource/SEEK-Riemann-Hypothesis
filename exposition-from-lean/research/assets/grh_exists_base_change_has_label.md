---
type: lemma
title: "Existence of a weak base-change eigenform with the prescribed Shintani lift"
status: draft
source:
  kind: note
depends_on: [grh_is_local_matching_shintani, grh_exists_is_weak_base_change_of_matching, grh_exists_rep_inflate_conj, grh_group_alg_elem_eq_zero_iff, grh_irreducible_criteria_of_is_class_function, grh_gap_group_alg_elem_eq_zero, grh_as_algebra_hom_eq_sum]
uses_definitions: [grh_stably_unram, grh_lift_2, grh_has_label_2, grh_is_weak_base_change, grh_class_inner, grh_fin_mean, grh_is_step, grh_space_forms, grh_std_space_2, grh_weyl_index, grh_weight_rep, grh_hecke_split, grh_is_step_unramified_at, grh_is_matched_2, grh_inflate_conj, grh_is_char_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_baseChange_hasLabel"
  module: "Lib.GaloisRep.BaseChange.BaseChangeLabel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/BaseChange/BaseChangeLabel.lean"
  lines: "93-110"
  statement_hash: "87caebde3ee7"
  proof_hash: "4409753bd7f5"
---

## Statement

Let $`E`$ be a CM number field with a chosen CM type, and let $`E'`$ be a field with a specified $`E`$-algebra structure and a CM type compatible with that of $`E`$. Thus a complex embedding of $`E'`$ is the chosen embedding at its infinite place exactly when its restriction to $`E`$ is the chosen embedding at the place below. Let $`n`$ be a finite matrix index set and put $`N=|n|`$. Take finite places $`w`$ of $`E`$ and $`u`$ of $`E'`$, and a homomorphism $`\mu:\mathbb A_{E,f}^{\times}\to\mathbb C^{\times}`$ for which $`(E',\mu)`$ is a [step](../definitions/grh_is_step.md) over $`E`$. This means that $`E`$ contains a primitive $`5040`$th root of unity, $`E'/E`$ is Galois of prime degree, some $`c\in\mathcal O_{E'}`$ has $`\mathrm{Tr}_{E'/E}(c)=1`$, and $`\mu`$ has open kernel and is trivial on principal ideles. It also means that for each finite idele $`z`$ of $`E`$, $`\mu(z\overline z)=1`$ exactly when $`z`$ is the product of a principal idele and the norm of a finite idele of $`E'`$.

Assume $`\overline w\ne w`$ and $`\overline u\ne u`$. For every finite place $`v`$ of $`E'`$, assume that the place below $`v`$ is $`w`$ if and only if $`v=u`$. Assume $`\mu([x]_w)=1`$ for every $`x\in E_w^\times`$, where the local idele $`[x]_w`$ has component $`x`$ at $`w`$ and $`1`$ elsewhere. Write $`k=k_w`$ and $`k'=k_u`$ for the residue fields of the completions. Equip $`k'`$ with a $`k`$-algebra structure such that the maps $`\mathcal O_E\to k\to k'`$ and $`\mathcal O_E\to\mathcal O_{E'}\to k'`$ agree, and assume $`[k':k]=[E':E]`$.

Let $`\Xi\in\mathrm{Hall}(k)`$, where $`\mathrm{Hall}(k)`$ is the space of complex-valued functions on similarity classes of square matrices of all sizes over $`k`$. Assume that $`E'`$ also contains a primitive $`5040`$th root of unity. Let $`\kappa=(a,e)`$ be a weight on $`E`$, with $`a`$ assigning a function $`\mathbb N\to\mathbb N`$ to each infinite place and $`e`$ assigning an integer to each infinite place. Let $`f\in\mathcal A_\kappa(I_n)`$ be an [algebraic modular form](../definitions/grh_space_forms.md) of weight $`\kappa`$ on the [standard definite unitary space](../definitions/grh_std_space_2.md) $`I_n`$ over $`E`$, whose Gram matrix and adelic point are both the identity. Thus $`f`$ is a function $`G_f(E,n)\to(I_{n,a}\to\mathbb C)`$, with $`I_{n,a}`$ the [Weyl index set](../definitions/grh_weyl_index.md), with open right stabilizer and the prescribed left equivariance under the rational unitary group for the [weight representation](../definitions/grh_weight_rep.md) $`\rho^{I_n}_{\kappa}`$. Here $`G_f(E,n)`$ is the finite adelic unitary group of the identity form. Assume that the function $`\chi(g)=\Xi(g)`$ on $`\mathrm{GL}_n(k)`$ is a character of a finite-dimensional complex representation. Here $`\Xi(g)`$ is the value of the Hall function on the similarity class of the underlying invertible matrix.

Let $`\Xi'\in\mathrm{Hall}(k')`$, and assume that $`\Xi`$ [lifts to](../definitions/grh_lift_2.md) $`\Xi'`$ over $`\mathbb N`$. Explicitly, for each $`m\in\mathbb N`$ there is a single finite nonnegative integral combination of characters $`S_m`$ of $`\mathrm{GL}_m(k')\rtimes\mathrm{Gal}(k'/k)`$ that descends to both labels. The Galois group acts entrywise. For either pair $`(k_0,F)=(k,\Xi)`$ or $`(k',\Xi')`$, descent means that for every $`\sigma`$ whose fixed field is the image of $`k_0`$, every $`s`$ projecting to $`\sigma`$, and every $`\gamma\in\mathrm{GL}_m(k_0)`$ with $`s^{\mathrm{ord}(\sigma)}=\iota(\gamma)`$, one has $`S_m(s)=F(\gamma)`$. Here $`\iota`$ is entrywise scalar extension followed by inclusion in the semidirect product.

Assume $`f`$ [has label](../definitions/grh_has_label_2.md) $`\chi`$ at $`w`$. At a split place $`v`$, having label $`\eta`$ means that the kernel of $`\mathrm{GL}_n(\mathcal O_v)\to\mathrm{GL}_n(k_v)`$ fixes the form by right translation through the split-place embedding $`\iota_v`$, and that $`\sum_{x\in\mathrm{GL}_n(k_v)}\overline{\eta(x)}\,x`$ acts nontrivially on it. The action of each $`x`$ is defined by any integral lift, since the reduction kernel fixes the form.

Then there exists an algebraic modular form $`f'`$ on the standard definite unitary space over $`E'`$ of weight $`\kappa^{\mathrm{BC}}`$, obtained by pulling back both components of $`\kappa`$ along the map on infinite places. There exists a system $`P:\Sigma_f(E')\to\mathbb C[X]`$ on the finite places of $`E'`$ such that $`f'`$ is an eigenform for the Hecke polynomials $`P`$, is a [weak base change](../definitions/grh_is_weak_base_change.md) of $`f`$ for $`\mu`$ outside $`\{w\}`$, and has label $`\Xi'`$ at $`u`$, viewed as a function on $`\mathrm{GL}_n(k')`$.

Being an eigenform for $`P`$ means that $`f'\ne0`$ and, for all but finitely many finite places $`v`$ of prime absolute norm, $`v`$ is split over the maximal real subfield and $`f'`$ has Hecke polynomial $`P(v)`$ there. Having Hecke polynomial $`Q`$ at a split place $`v`$ means the form is fixed by the integral subgroup $`K_v`$ supported at $`v`$ and its conjugate and there are scalars $`t_j`$ for all $`j\in\mathbb N`$ such that $`T_{v,j}`$ acts on the form by $`t_j`$ and $`Q=\sum_{j=0}^{N}(-1)^j q_v^{\binom j2}t_jX^{N-j}`$, where $`q_v=|k_v|`$ and $`T_{v,j}`$ is the [split Hecke operator](../definitions/grh_hecke_split.md). Weak base change with exceptional set $`\{w\}`$ means that for every finite place $`v`$ of $`E`$ outside $`\{w,\overline w\}`$ and every $`v'`$ above it, two implications hold. If the [step is unramified](../definitions/grh_is_step_unramified_at.md) at $`v`$ and $`f`$ is spherical there, then $`f'`$ is spherical at $`v'`$. If $`v`$ is [matched](../definitions/grh_is_matched_2.md), then every Hecke polynomial of $`f`$ at $`v`$ is a Hecke polynomial of $`f'`$ at $`v'`$ with a splitness witness for $`v'`$.

## Proof

Put $`G=\mathrm{GL}_n(k)`$, $`G'=\mathrm{GL}_n(k')`$, and $`D=G'\rtimes\mathrm{Gal}(k'/k)`$. By the common character lift for every finite matrix index set, the lift hypothesis gives a function $`S`$ on $`D`$ in the $`\mathbb N`$-span of characters that descends to both $`\Xi`$ and $`\Xi'`$. Since natural linear combinations of characters are characters, $`S`$ is a character, so it is a class function because every character is a class function. Apply the [local matching of inflated Shintani functions at principal congruence level](grh_is_local_matching_shintani.md) with the splitness, unique-place, local triviality, residue compatibility, and degree hypotheses. It gives $`\phi\in\mathrm{Gal}(k'/k)`$ and matching local test functions for the exceptional set $`\{w\}`$. The source function is the [inflation](../definitions/grh_inflate_conj.md) $`\mathrm{Inf}_w\overline\chi`$, and the target function is the inflation $`\mathrm{Inf}_u\overline{S(\cdot,\phi)}`$ of $`x\mapsto S(x,\phi)`$. Each is the complex conjugate of the corresponding residue-field function on integral matrices and zero outside that subgroup. The levels are the first principal congruence subgroups $`L_w`$ and $`L_u`$, which are the kernels of reduction. The local actions are by right translation through the split-place maps on the two spaces of forms.

Write $`A`$ and $`A'`$ for the Hecke operators of these test functions at those levels. Apply [weak base change of eigenforms from matching local Hecke data](grh_exists_is_weak_base_change_of_matching.md) to the form $`f`$, using a singleton set of test-function indices, its sole member as the distinguished index, and an empty family of auxiliary eigenvalue conditions. The commutation condition holds because on each side the only operator commutes with itself. The condition on products involving auxiliary indices is vacuous. The remaining hypothesis requires that for every local subrepresentation $`W`$ containing $`f`$, if the intersection $`U=W\cap\mathrm{Fix}(L_w)`$ is finite-dimensional and $`A`$ preserves $`U`$, then the trace of $`A|_U`$ is nonzero. The empty auxiliary family gives exactly this intersection.

Fix such a $`W`$ and suppose $`U`$ is finite-dimensional and $`A`$ preserves it. The first part of the label hypothesis says that $`f\in U`$. By [the residue-field action and the inflated Hecke operator at a split place](grh_exists_rep_inflate_conj.md) there is a representation $`\rho`$ of $`G`$ on $`U`$ for which the restriction of $`A`$ is the action of the group-algebra element $`\sum_{x\in G}\overline{\chi(x)}x`$. The same result identifies the label condition on $`f`$ with nonvanishing of this action on $`f`$. Since a group-algebra element acts as the coefficient-weighted sum of the group operators, and by linearity of trace, writing $`\chi_\rho(x)=\mathrm{tr}(\rho(x))`$, we obtain

```math
\mathrm{tr}(A|_U)=\sum_{x\in G}\overline{\chi(x)}\chi_\rho(x)=|G|\langle\chi,\chi_\rho\rangle_G,
```

where $`\langle\cdot,\cdot\rangle_G`$ is the normalized [character pairing](../definitions/grh_class_inner.md). If this trace were zero, the pairing would vanish because $`G`$ is a nonempty finite group. Since $`\chi`$ is a character, the [vanishing criterion for a character-weighted group algebra operator](grh_group_alg_elem_eq_zero_iff.md) would force the group-algebra element to act by zero on $`U`$, contradicting its nonzero action on $`f`$. This proves the trace hypothesis.

The matching theorem now gives $`f'`$ in the target space of forms and a system $`P`$ with the claimed eigenform and weak base-change properties. It also puts $`f'`$ in $`\mathrm{Fix}(L_u)`$ and in the image of $`A'`$ on that space. Take $`v\in\mathrm{Fix}(L_u)`$ with $`f'=A'v`$. Apply the same result on the target with the entire local representation as subrepresentation. It gives an action $`\rho'`$ of $`G'`$ on $`\mathrm{Fix}(L_u)`$, with group-algebra action denoted $`R'`$. For the elements

```math
a=\sum_{x\in G'}\overline{S(x,\phi)}x,\qquad b=\sum_{x\in G'}\overline{S(x,1)}x,
```

we have $`f'=R'(a)v`$. Also, since descent to the coefficient field is equivalent to equality on the general linear subgroup, $`S(x,1)=\Xi'(x)`$. Hence the same representation lemma reduces the required target label to $`R'(b)f'\ne0`$.

To see this nonvanishing, take any finite-dimensional complex representation $`\tau`$ of $`G'`$ whose group-algebra action kills $`b`$. The function $`x\mapsto S(x,1)`$ is a character by pullback of a character along a group homomorphism, applied to the inclusion $`\mathrm{inl}:G'\to D`$. Thus the vanishing criterion for a character-weighted group algebra operator gives

```math
\frac{1}{|G'|}\sum_{x\in G'}\overline{S(x,1)}\mathrm{tr}(\tau(x))=0.
```

The complex conjugate of $`S`$ is a character because complex conjugation preserves characters of finite groups. Apply [the vanishing criterion for character-weighted group algebra elements along a group homomorphism](grh_gap_group_alg_elem_eq_zero.md) to that character on $`D`$, the homomorphism $`\mathrm{inl}`$, the representation $`\tau`$, and the element $`\mathrm{inr}(\phi)`$. Its vanishing-average hypothesis is precisely the displayed equation. Since $`\mathrm{inl}(x)\mathrm{inr}(\phi)=(x,\phi)`$, the conclusion is that the group-algebra action of $`\tau`$ kills $`a`$ as well.

The group-algebra clause of the [three criteria for class functions on a finite group](grh_irreducible_criteria_of_is_class_function.md), with coefficient ring $`\mathbb Z`$, applies to the class function $`x\mapsto\overline{S(x,1)}`$. Its group-algebra element is $`b`$, and the implication just proved supplies the hypothesis for every finite-dimensional representation. It yields an element $`d\in\mathbb C[G']`$ with $`a=dba`$. This identity holds in the group algebra itself, so it applies on the whole target fixed space. If $`R'(b)f'=0`$, then

```math
f'=R'(a)v=R'(d)R'(b)R'(a)v=R'(d)R'(b)f'=0,
```

contrary to the nonzero clause in the definition of an eigenform. Therefore $`R'(b)f'\ne0`$, which proves the label condition at $`u`$ and completes the proof.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/BaseChange/BaseChangeLabel.lean#L93-L110)

```lean
/-- Take a step E'/E, w split with μ_w = 1, u split the only place above w, of residue degree
[E':E]. If f has as label a character Ξ with lift Ξ' (`Lift` over ℕ), some eigenform
over E', a weak base change of f off w, has label Ξ' at u. -/
lemma exists_baseChange_hasLabel [StablyUnram E'] {κ f} (hf : f ∈ (stdSpace E n).forms κ) (hΞ :
  IsChar (Ξ.evalGL (n := n))) {Ξ'} (hsh : Lift ℕ Ξ Ξ') (hl : HasLabel f hw Ξ.evalGL) :
  ∃ f' ∈ (stdSpace E' n).forms κ.baseChange, ∃ P, IsEigenform f' P ∧ IsWeakBaseChange μ {w} f f' ∧
  HasLabel f' hu Ξ'.evalGL := have ⟨_, c, L, K⟩ := hsh.exists_descendsTo n
  have C := isChar_of_mem_virtualChars c
  (isLocalMatching_shintani hw hu h hD hR hq C.isClassFunction L).elim fun φ M ↦
    (exists_isWeakBaseChange_of_matching ⟨_,
    hf⟩ M ![] 0 _ rfl (by simp) nofun (by rw [iInf_of_empty, inf_top_eq]; exact (fun V hV _ h H ↦
    (exists_rep_inflateConj _ V).rec fun ρ hρ ↦ (hρ _ ⟨_, by simpa [Subtype.ext_iff] using hl.1,
    hV⟩).2.1 hl congr($(hΞ.groupAlgElem_eq_zero_iff.2
    (by simpa [classInner, character, asAlgebraHom_eq_sum, finMean] using (congrArg _ (LinearMap.ext
    (Subtype.ext <| hρ _ · |>.1.symm))).trans H)) _)))).elim fun f' ⟨_, a, b, _, ⟨v, hv, e⟩, _⟩ ↦
    (exists_rep_inflateConj hu ⊤).rec fun ρ hρ ↦ have E := e.symm.trans (hρ _ ⟨v, hv, ⟨⟩⟩).1
    ⟨_, f'.2, _, a, b, E ▸ (hρ ..).2.2 (DescendsTo.iff_comp_inl_eq_evalGL.1 K ▸ fun H ↦
      a.1 (by simpa [*, ← mk_eq_inl_mul_inr] using (congr(ρ.asAlgebraHom
      $(((irreducible_criteria_of_isClassFunction ℤ (C.comp inl).star.isClassFunction).2.2 _ fun _ ↦
      C.star.groupAlgElem_eq_zero _ (inr φ) ∘ (C.comp inl).groupAlgElem_eq_zero_iff.1).choose_spec)
      ⟨v, hv, ⟨⟩⟩))))⟩
```
