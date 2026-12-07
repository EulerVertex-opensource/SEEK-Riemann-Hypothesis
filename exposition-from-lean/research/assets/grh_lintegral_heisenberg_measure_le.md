---
type: lemma
title: "A gauge bound for the lower integral against Heisenberg measure"
status: draft
source:
  kind: note
depends_on: [grh_card_succ_le_floor_of, grh_mem_vecs_of_size_of_heisenberg_elem, grh_heisenberg_elem_inv, grh_skew_measure_le_of_sub_mem, grh_sub_mem_of_size, grh_mem_of_size_mono, grh_measurable_set_vecs_of_size]
uses_definitions: [grh_floor_volume, grh_heisenberg_elem, grh_e_star, grh_floor_modulus, grh_heisenberg_measure, grh_place_2, grh_bessel_index, grh_split_gram, grh_level_2, grh_gauge, grh_floor_of, grh_incl_matrix]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Gauge.lintegral_heisenbergMeasure_le"
  module: "New.RealPlace.FlatCharts"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/FlatCharts.lean"
  lines: "153-173"
  statement_hash: "b1ab020bf55d"
  proof_hash: "13f5a7beda21"
---

## Statement

Let $`A`$ be a commutative ring with involution, a topology, a measure-space structure, and a [place structure](../definitions/grh_place_2.md) $`P`$. Let $`\iota`$ be a finite set and $`\mathfrak s`$ a shape of hyperbolic rank $`\varrho`$ with middle index set $`\kappa\sqcup\{z\}`$. Write $`I=I_{\mathrm{Bessel}}`$ for the full basis index set, the [Bessel index set](../definitions/grh_bessel_index.md), and $`V=A^I`$. Let $`T`$ be a matrix over $`A`$ indexed by the middle index set such that the [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is Hermitian and invertible, and put $`G=U(J_T)=\{g\in\mathrm{GL}_I(A):g^*J_Tg=J_T\}`$. Fix $`m,j\in\mathbb N`$, $`a\in\{0,\ldots,\varrho-1\}`$, a [level](../definitions/grh_level_2.md) $`F\in\mathcal L(\iota,T,m)`$, a [gauge](../definitions/grh_gauge.md) $`\Gamma`$ for $`F`$, and $`C,K,M\in[0,\infty]`$.

Let $`I_a=\{i\in I:a+1\le\mathrm{fl}(i)\}`$, where $`\mathrm{fl}`$ is the [floor of a basis index](../definitions/grh_floor_of.md), and let $`E_a:A^{I_a}\to V`$ be extension by zero. The indices of $`e_{r+1}`$ and $`e^*_{r+1}`$ have floor $`r`$, the index of $`z`$ has floor $`\varrho`$, and the indices in $`\kappa`$ have floor $`\varrho+1`$. Write $`A^-=\{\beta\in A:\bar\beta=-\beta\}`$, let $`\lambda`$ be the product volume on $`A^{I_a}`$, and let $`\mathrm{vol}_{A^-}`$ be the skew Haar measure of the place. For $`t=(w,\beta)\in A^{I_a}\times A^-`$, let $`\nu_a(w,\beta)\in G`$ be the [Heisenberg element](../definitions/grh_heisenberg_elem.md). In terms of $`v=E_aw`$, $`H(x,y)=x^*J_Ty`$, and the trace-one element $`\tau`$ of the place, its action on $`y\in V`$ is

```math
\nu_a(w,\beta)y=y-H(v,y)e_{a+1}+H(e_{a+1},y)\bigl(v+(\beta-\tau H(v,v))e_{a+1}\bigr).
```

The [Heisenberg measure](../definitions/grh_heisenberg_measure.md) $`\eta_a`$ is $`(\nu_a)_*(\lambda\otimes\mathrm{vol}_{A^-})`$, and the [floor volume](../definitions/grh_floor_volume.md) $`\mathrm{vol}_{\ge a+1}`$ is $`(E_a)_*\lambda`$. Write $`B_j`$ for the size sets of $`\Gamma`$, $`B_j^I=\{x\in V:\forall i\in I,\ x_i\in B_j\}`$ for the vectors of size $`j`$, and $`\Lambda`$ for the constant of $`\Gamma`$. Let $`\mathcal N_{< a}`$ be the subgroup of $`G`$ that is block upper triangular with identity diagonal blocks in the order $`e_1,\ldots,e_a,E_a(A^{I_a})\oplus Ae_{a+1}\oplus Ae^*_{a+1},e_a^*,\ldots,e_1^*`$, with the middle summands taken as a single block. Put $`d=|\kappa|+1+2(\varrho-(a+1))`$. For $`u\in A^\times`$, write $`D=\mathrm{mod}_A(u)`$ and let $`\mathrm{mod}^{(a)}(u)=D^dD^{1/2}`$ be the [floor modulus](../definitions/grh_floor_modulus.md). The subtraction in $`d`$ is natural-number subtraction, with $`a+1\le\varrho`$.

Let $`\Phi:G\to[0,\infty]`$ and $`\Psi:V\to[0,\infty]`$, and fix $`u\in A^\times`$. Suppose

```math
\int_{B_j^I}^-\Psi(x)\,d\mathrm{vol}_{\ge a+1}(x)\le M.
```

Suppose that for every $`t=(w,\beta)\in A^{I_a}\times A^-`$, if $`\Phi(\nu_a(w,\beta))\ne0`$, then both

```math
\exists\xi\in\mathcal N_{< a}\quad u^{-1}\bigl(\xi\,\nu_a(w,\beta)^{-1}-\mathrm{Id}\bigr)e^*_{a+1}\in B_j^I
```

and

```math
\Phi(\nu_a(w,\beta))\le C\,\Psi(u^{-1}E_aw)
```

hold, where the column in the first condition is formed using the underlying matrices. Finally, assume $`\mathrm{mod}^{(a)}(u)\Lambda^{j+2}M\le K`$ and that $`\Psi`$ is measurable. Then

```math
\int_G^-\Phi(n)\,d\eta_a(n)\le CK.
```

Here $`\int^-`$ denotes the lower integral, defined for arbitrary extended nonnegative functions. In products of extended nonnegative numbers, $`0\cdot\infty=0`$.

## Proof

Put $`f(w,\beta)=\Phi(\nu_a(w,\beta))`$. For fixed $`w\in A^{I_a}`$, let $`U_w=\{\beta\in A^-:f(w,\beta)\ne0\}`$. Write $`v=E_aw`$, $`Q=H(v,v)`$, and $`s(x)=x-\bar x`$. By [the inverse of a Heisenberg element](grh_heisenberg_elem_inv.md), the parameters of $`\nu_a(w,\beta)^{-1}`$ are $`(-w,s(\tau Q)-\beta)`$. For each $`\beta\in U_w`$, apply [the recovery of the size of Heisenberg parameters from a scaled column](grh_mem_vecs_of_size_of_heisenberg_elem.md) to these inverse parameters and the witness $`\xi`$ from the column hypothesis. Since $`H(-v,-v)=Q`$, the lemma gives

```math
-u^{-1}v\in B_j^I,\qquad u^{-1}\bigl(s(\tau Q)-\beta-\tau Q\bigr)\in B_j.
```

Stability of $`B_j`$ under negation gives $`u^{-1}v\in B_j^I`$. For any $`\beta,\beta'\in U_w`$, subtracting the scalar membership expressions in the order indexed by $`\beta'`$, then $`\beta`$, and using that [subtraction raises the size bound by one](grh_sub_mem_of_size.md) gives $`u^{-1}(\beta-\beta')\in B_{j+1}`$.

Let $`\delta`$ be the skew unit of the place. By the data condition of the gauge, $`\tau\delta^{-1}\in B_1`$. Thus, for $`p,q\in U_w\times U_w`$, the first term in the following sum lies in $`B_{j+2}`$ by multiplicativity of the size sets, and the second lies in $`B_{j+1}\subseteq B_{j+2}`$ by the difference bound and [monotonicity of the size sets](grh_mem_of_size_mono.md):

```math
u^{-1}\bigl(\tau\delta^{-1}(p_1-q_1)+(p_2-q_2)\bigr)=(\tau\delta^{-1})u^{-1}(p_1-q_1)+u^{-1}(p_2-q_2).
```

Subtracting the negative of the second term from the first puts the sum in $`B_{j+3}`$ by negation stability and the subtraction bound. Apply [the bound on skew Haar measure from pairwise differences](grh_skew_measure_le_of_sub_mem.md) with unit $`u^{-1}`$, skew set $`U_w`$, and scalar set $`B_{j+3}`$. Its volume hypothesis holds with $`L=D^{1/2}\Lambda^{j+2}`$ because $`\mathrm{mod}_A(u^{-1})=D^{-1}`$ with $`D\ne0,\infty`$, and the volume condition of the gauge gives

```math
\mathrm{mod}_A(u^{-1})^{-1}\mathrm{vol}(B_{j+3})\le D\Lambda^{j+4}\le D\Lambda^{2(j+2)}=L^2.
```

Here $`j+4\le 2(j+2)`$ and $`\Lambda\ge1`$. Hence $`\mathrm{vol}_{A^-}(U_w)\le L`$ for every $`w`$, including the case where $`U_w`$ is empty. The fiber estimate applies to an arbitrary set $`U_w`$, not necessarily measurable.

Let $`g=\mathbf 1_{B_j^I}\Psi`$, meaning $`g(x)=\Psi(x)`$ on $`B_j^I`$ and $`g(x)=0`$ off $`B_j^I`$. It is measurable by [the measurability of vectors of a given gauge size](grh_measurable_set_vecs_of_size.md) and the assumption on $`\Psi`$. The pointwise majorization and the vector membership proved above give $`f(w,\beta)\le \mathbf 1_{U_w}(\beta)\,C g(u^{-1}E_aw)`$. Since $`f`$ vanishes off $`U_w`$, its lower integral in $`\beta`$ is its lower integral against the restriction of $`\mathrm{vol}_{A^-}`$ to $`U_w`$. Monotonicity and the lower integral of a constant against that restriction yield

```math
\int_{A^-}^- f(w,\beta)\,d\mathrm{vol}_{A^-}(\beta)\le C g(u^{-1}E_aw)\,\mathrm{vol}_{A^-}(U_w)\le CL g(u^{-1}E_aw).
```

The map $`\nu_a`$ is measurable, since it is continuous and the place setting uses Borel structures. The lower-integral pushforward inequality bounds the integral against $`\eta_a`$ by the integral of $`f`$ against $`\lambda\otimes\mathrm{vol}_{A^-}`$. The product lower-integral bound then bounds this by the iterated lower integral, with the skew variable integrated first. This inequality applies to arbitrary $`f`$: Tonelli's identity for each measurable nonnegative minorant of $`f`$, followed by monotonicity and the supremum over those minorants, gives the stated direction. Using the fiber estimate and taking the constant out of the lower integral of the measurable function $`w\mapsto g(u^{-1}E_aw)`$, we obtain

```math
\int_G^-\Phi\,d\eta_a\le CL\int_{A^{I_a}}^-g(u^{-1}E_aw)\,d\lambda(w).
```

By [the count of basis indices of floor at least](grh_card_succ_le_floor_of.md) $`a+1`$, $`|I_a|=d`$. The coordinate dilation $`w\mapsto u^{-1}w`$ has a diagonal matrix with every diagonal entry equal to the dilation factor, so its determinant is the unit $`u^{-d}`$. By the scaling property of the volume in the place structure, its pushforward of $`\lambda`$ is $`\mathrm{mod}_A(u^{-d})^{-1}\lambda=D^d\lambda`$. Extension by zero commutes with this dilation. The measurable pushforward integral identities for the dilation and the extension, followed by the indicator identity, give

```math
\int_{A^{I_a}}^-g(u^{-1}E_aw)\,d\lambda(w)=D^d\int_V^-g\,d\mathrm{vol}_{\ge a+1}=D^d\int_{B_j^I}^-\Psi\,d\mathrm{vol}_{\ge a+1}\le D^d M.
```

Combining the bounds gives $`\int_G^-\Phi\,d\eta_a\le CLD^d M=C\,\mathrm{mod}^{(a)}(u)\Lambda^{j+2}M\le CK`$, as required.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/FlatCharts.lean#L153-L173)

```lean
/-- For a unit u and measurable Ψ, suppose Φ(ν(v,β)) ≠ 0, v ∈ V_{a+1}, forces Φ(ν(v,β)) ≤ Ψ(v/u)
and column e*_{a+1} of (ν'ν(v,β)⁻¹−1)/u of size j for some ν' ∈ 𝒩_{<a}. Then ∫Φ dη_a ≤
fl_a(u)Λ^{j+2}∫_{size j}Ψ dv. -/
lemma lintegral_heisenbergMeasure_le {Φ Ψ : _ → _} (u : Aˣ) (k : ∫⁻ x in Γ.vecsOfSize j,
  Ψ x ∂floorVolume a.succ ≤ M) (h : ∀ t, let n := heisenbergElem a t; Φ n ≠ 0 →
    (∃ ν ∈ T.unipotentBelow a, u⁻¹.1 • (((ν * n⁻¹).1.1 - 1) · (eStar a)) ∈ Γ.vecsOfSize j) ∧
  Φ n ≤ C * Ψ (u⁻¹.1 • inclMatrix A (·.1) *ᵥ t.1)) (e : F.floorModulus a u * (Γ.Λ ^ (j + 2) * M) ≤
  K := by simp [floorModulus]; ring_nf; gcongr <;> simp) (m : Measurable Ψ := by fun_prop) : ∫⁻ n,
  Φ n ∂heisenbergMeasure a ≤ C * K := by
  grw [← e, mul_rotate', mul_rotate, floorModulus, mul_mul_mul_comm, mul_assoc, heisenbergMeasure,
    dite_eq_left, ← k, ← lintegral_mul_const, setLIntegral_map, ← lintegral_indicator_le,
    lintegral_map_le, ← lintegral_mul_const', lintegral_prod_le,
    lintegral_eq_mul_lintegral_map (map_mulVec_volume _ (u.1 • 1) _), lintegral_map_le]
  gcongr; simp [↓card_succ_le_floorOf]
  choose V E using fun {t} n ↦
    mem_vecsOfSize_of_heisenbergElem (heisenbergElem_inv (T := T) ▸ (h t n).1)
  grw [← setLIntegral_eq_of_support_subset .rfl, setLIntegral_mono _ fun t n ↦ ?_,
    setLIntegral_const, skewMeasure_le_of_sub_mem u⁻¹ fun z h y k ↦ Eq.subst (by simp; ring)
    (sub_mem_ofSize (Γ.mul_mem_ofSize Γ.data_mem_ofSize.2.2 (sub_mem_ofSize (E k.1) (E h.1)))
    (mem_ofSize_mono (sub_mem_ofSize (E h.2) (E k.2))))]
  any_goals grw [(h _ n).2, mul_comm, indicator_of_mem (by simpa [mulVec_neg] using V n)]
  repeat' first | fun_prop | simp [one_le_c_and_ne_top, ↓measurableSet_vecsOfSize, smul_smul,
    mul_pow, ← pow_mul, ← rpow_mul_natCast]
  grw [volume_le]; bound
```
