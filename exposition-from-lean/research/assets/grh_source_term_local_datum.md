---
type: lemma
title: "Source term of a local datum for a base-adapted splitting"
status: draft
source:
  kind: note
depends_on: [grh_is_adapted_hom_source, grh_source_term_eq_adapted_mixed_term, grh_mixed_term_local_datum, grh_has_integral_conductor_psi, grh_reads_at_star, grh_frame_at_hom_source, grh_blocks_spec]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_space_2, grh_splitting, grh_semilocal_field, grh_reads_at_2, grh_is_base_adapted, grh_adapted_frame, grh_scale_idele, grh_local_datum, grh_vacuum_factor, grh_real_slice, grh_mat_to_vec, grh_vec_to_mat, grh_reads_at_psi, grh_std_form_2, grh_std_datum, grh_pair_fock, grh_adapted_hom_basis, grh_af]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "ReadsAt.sourceTerm_localDatum"
  module: "Lib.Weil.MixedModel.EquivariantCoefficients"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/EquivariantCoefficients.lean"
  lines: "127-149"
  statement_hash: "7c010e86810b"
  proof_hash: "4197f1ffc11e"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n,a,b,m`$ be finite index sets, with sign functions $`s:n\to\mathbb Z^\times`$, $`t:a\to\mathbb Z^\times`$, and $`r:m\to\mathbb Z^\times`$. Let $`X`$, $`W_1`$, and $`V`$ be the [framed Hermitian spaces](../definitions/grh_space_2.md) of types $`(m,r)`$, $`(n,s)`$, and $`(a,t)`$, respectively. Let $`D`$ be a [splitting](../definitions/grh_splitting.md) of $`X`$ over $`W_1`$ with hyperbolic index set $`b`$. Assume that $`D`$ is [base-adapted](../definitions/grh_is_base_adapted.md), so its adelic frame has orthonormal columns at every infinite place and integral entries at every finite place.

Let $`F`$ be a [semilocal field](../definitions/grh_semilocal_field.md), with distinguished compact open subring $`O`$ of Haar volume one. Let $`S`$ be a set of finite places of $`E`$, and let $`\pi:\mathbb A_{E,f}\to F`$ be a ring homomorphism that [reads the components](../definitions/grh_reads_at_2.md) at $`S`$. This means that $`S`$ is disjoint from its conjugate, $`\pi`$ is continuous, and there is a continuous additive section $`\sigma`$ with $`\sigma(\pi u)=e_Su`$ for every finite adele $`u`$, where $`e_S`$ is the finite adelic idempotent supported on $`S`$. It also means that $`\pi(u)\in O`$ if and only if $`e_Su\in\widehat{\mathcal O}_E`$, where $`\widehat{\mathcal O}_E`$ is the ring of finite adeles integral at every finite place. Write $`(K,I,L)`$ for the column blocks of the [integral frame](../definitions/grh_adapted_frame.md) $`\mathrm{fr}^\pi_D`$ of the adapted splitting $`D`$, with column sets $`b,n,b`$, respectively. Write $`[A\mid B]`$ for horizontal concatenation of matrices and $`\mathbf 1_{\mathrm{Mat}_{i,j}(R)}`$ for the indicator that every entry of an $`i`$-by-$`j`$ matrix lies in $`R`$.

Let $`G:\mathrm{Mat}_{a,b\sqcup n}(F)\to\mathbb C`$ and $`\Phi:\mathrm{Mat}_{a,m}(F)\to\mathbb C`$. Let $`U\subseteq\mathrm{Mat}_{a,m}(F)`$ and assume $`\Phi`$ is locally constant, compactly supported, and vanishes outside $`U`$. For every $`x\in\mathrm{Mat}_{a,b}(\mathbb A_E)`$ and every $`v\in\mathcal F_{r,t}`$, put $`y=x_f`$, the entrywise finite component of $`x`$, and put $`q=\pi(y)`$, with $`\pi`$ applied entrywise. The [Fock space](../definitions/grh_pair_fock.md) $`\mathcal F_{r,t}`$ here is the archimedean Heisenberg vacuum model with sign $`t_i r_j`$ at coordinate $`(\tau,i,j)`$ for every infinite place $`\tau`$. Suppose that for every $`w\in\mathrm{Mat}_{a,m}(F)`$ with $`wK=q`$,
```math
\Phi(w)=\mathbf 1_{\mathrm{Mat}_{a,m}(O)}(w)\,G([wK\mid wI]).
```
Let $`\xi_{\mathcal W}`$ be the [scaling idele](../definitions/grh_scale_idele.md) of the Weil data. Let $`\mathrm{Hom}(D,V)`$ be the induced splitting of $`\mathrm{Hom}(X,V)`$ over $`\mathrm{Hom}(W_1,V)`$, let $`B_V`$ be the [adapted adelic basis](../definitions/grh_adapted_hom_basis.md) of the Hom space, and let $`c=c_{\mathrm{Hom}(D,V)}\in\mathbb C^\times`$ be the [vacuum factor](../definitions/grh_vacuum_factor.md) for the adapted splitting $`\mathrm{Hom}(D,V)`$ with basis $`B_V`$. For $`z\in\mathrm{Mat}_{a,n}(F)`$, set $`\Psi(z)=\mathbf 1_{\mathrm{Mat}_{a,n}(O)}(z)\,G([q\mid z])`$. Write $`f[\,\cdot\,]_{D,V}`$ for the source term, the mixed-model term along the source splitting $`\mathrm{Hom}(D,V)`$. Let $`\varphi_{v,\Phi}\in\mathcal S(\mathrm{Hom}(X,V))`$ and $`\varphi_{S_{D,V}(x)v,\Psi}\in\mathcal S(\mathrm{Hom}(W_1,V))`$ be the [local data](../definitions/grh_local_datum.md), where $`S_{D,V}`$ is the [archimedean slice operator](../definitions/grh_real_slice.md). Then in the adelic vacuum model $`\mathcal S(\mathrm{Hom}(W_1,V))`$,
```math
\varphi_{v,\Phi}[\xi_{\mathcal W}x]_{D,V}
=\bigl(c\,\mathbf 1_{\mathrm{Mat}_{a,b}(\widehat{\mathcal O}_E)}(y)\bigr)\cdot
\varphi_{S_{D,V}(x)v,\Psi}.
```
Here $`\xi_{\mathcal W}x`$ is entrywise scaling. The local datum combines the indicated archimedean vector with the finite function read through $`\pi`$ on $`S`$ and the vacuum at the other finite places. The real slice uses the array $`(x_{ij,\tau})_{\tau,i,j}`$ of archimedean components of $`x`$ in the adapted mixed Schrödinger–Fock model.

## Proof

Put $`p=a\times b`$ and write $`\mathrm{vec}(x)`$ for the vector with entries $`x_{ij}`$ indexed by $`p`$. Let $`H=\mathrm{Hom}(D,V)`$ and $`B=B_V`$. By [adaptedness of the splitting induced on the source of a Hom space](grh_is_adapted_hom_source.md), $`H`$ is adapted at the identity with basis $`B`$. Since [the source term equals the mixed term in adapted Hom coordinates](grh_source_term_eq_adapted_mixed_term.md), the source term at $`\xi_{\mathcal W}x`$ is the mixed term for $`H`$ at $`(B^{-1})^*\mathrm{vec}(\xi_{\mathcal W}x)`$. Since vectorization commutes with entrywise scalar multiplication, this is the parameter $`(B^{-1})^*(\xi_{\mathcal W}\mathrm{vec}(x))`$ in [the mixed-model slice formula for a local datum](grh_mixed_term_local_datum.md) with input vector $`\mathrm{vec}(x)`$.

Write $`P=[K\mid I\mid L]`$ and let $`Q`$ be the matrix formed by stacking the row blocks $`K',I',L'`$ of the adapted inverse frame in that order. By the defining properties of an integral frame, both matrices are integral over $`O`$ and $`PQ=1`$, $`QP=1`$. For $`z\in\mathrm{Mat}_{a,n}(F)`$ and $`\lambda\in F^p`$, let $`\Lambda`$ be the matrix with entries $`\lambda_{ij}`$. The finite frame in the mixed-model slice formula, applied to the ordered blocks $`\mathrm{vec}(q),\lambda,\mathrm{vec}(z)`$ and reshaped as a matrix, gives
```math
w=qK'+\Lambda L'+zI'.
```
Indeed, [the description of the adelic frame of the induced Hom splitting](grh_frame_at_hom_source.md) identifies the three adelic column blocks of that frame with $`1_a\otimes(\tilde k^{\vee}_D)^{\mathsf T}`$, $`J_{t,\mathbb A}\otimes(\tilde\ell^{\vee}_D)^{\mathsf T}`$, and $`1_a\otimes(\tilde\iota^{\vee}_D)^{\mathsf T}`$, where $`\tilde k^{\vee}_D,\tilde\ell^{\vee}_D,\tilde\iota^{\vee}_D`$ are the $`k`$-, $`l`$- and complement coordinate matrices of $`D`$ and $`J_{t,\mathbb A}`$ is the [standard adelic form](../definitions/grh_std_form_2.md). On taking finite components and applying $`\pi`$, the standard form becomes $`1_a`$, and the three coordinate matrices become $`K',L',I'`$ by the definition of the adapted frame. For a row index $`i\in a`$ and column index $`j\in m`$, the $`1_a`$ in each Kronecker block forces the input row index to be $`i`$. The remaining sums are $`\sum_{k\in b}q_{ik}K'_{kj}`$, $`\sum_{k\in b}\Lambda_{ik}L'_{kj}`$, and $`\sum_{k\in n}z_{ik}I'_{kj}`$. These are the entries of the asserted matrix.

Equivalently $`w=[q\mid z\mid\Lambda]Q`$, so $`wP=[q\mid z\mid\Lambda]`$. In particular, $`wK=q`$ and $`wI=z`$. Multiplying by the integral matrix $`P`$ shows that integrality of $`w`$ implies integrality of the three blocks $`q,z,\Lambda`$. Conversely, multiplying the concatenation of three integral blocks by the integral matrix $`Q`$ shows that $`w`$ is integral. Both implications use the integrality of products of integral matrices, which holds because each product entry is a finite sum of products in $`O`$. Apply the assumed formula for $`\Phi`$ at this $`w`$. With $`f_{ij}:F\to\mathbb C`$ the constant function $`f_{ij}(u)=\mathbf 1_O(q_{ij})`$, it gives
```math
\Phi(w)=\left(\prod_{(i,j)\in p}\mathbf 1_O(\lambda_{ij}) f_{ij}(\lambda_{ij})\right)\Psi(z).
```
In fact the product is the indicator that $`\Lambda`$ and $`q`$ are integral, while $`\Psi(z)`$ contributes the indicator for $`z`$ and the value $`G([q\mid z])`$. Thus this identity holds for every $`z`$ and $`\lambda`$, as required by the mixed-model slice formula.

Let $`\bar S`$ denote the inverse image of $`S`$ under conjugation of finite places, and let $`C`$ be the complement of $`S\cup\bar S`$ among the finite places. Apply the mixed-model slice formula with the functions just chosen. Its output vector is $`\varphi_{S_{D,V}(x)v,\Psi}`$, since its real slice uses the unscaled archimedean components of $`\mathrm{vec}(x)`$ in the mixed model for the same adapted splitting. Its scalar is
```math
c\,\mathbf 1_{\{\forall (i,j)\in p,\ e_Cy_{ij}\in\widehat{\mathcal O}_E\}}
\prod_{(i,j)\in p}\int_O \psi_\pi\bigl(\pi(\overline{y_{ij}})u\bigr) f_{ij}(u)\,du,
```
where $`\psi_\pi`$ is the [additive character induced](../definitions/grh_reads_at_psi.md) by $`\pi`$, the bar on $`y_{ij}`$ is the finite adelic involution, and $`du`$ is the Haar measure of the semilocal-field structure.

For any $`d\in F`$, the function $`u\mapsto\psi_\pi(du)`$ is an additive character in the multiplicative convention, since multiplication by $`d`$ is additive and $`\psi_\pi`$ sends sums to products. By the orthogonality of characters on an open additive subgroup, applied to $`O`$, its integral over $`O`$ is the real Haar volume of $`O`$ if the character is identically one on $`O`$, and zero otherwise. The volume is one. By [the integral conductor](grh_has_integral_conductor_psi.md) of $`\psi_\pi`$, triviality on $`O`$ of this character is equivalent to $`d\in O`$. Taking the constant $`f_{ij}`$ out of the integral therefore gives
```math
\int_O \psi_\pi\bigl(\pi(\overline{y_{ij}})u\bigr) f_{ij}(u)\,du
=\mathbf 1_O\bigl(\pi(\overline{y_{ij}})\bigr)\,\mathbf 1_O\bigl(\pi(y_{ij})\bigr).
```

By the integrality condition in the definition of reading the components at $`S`$ and the integrality of the product of a finite adele with an idempotent, the last indicator tests integrality of $`y_{ij}`$ at every place of $`S`$. Applying the same facts to the map $`u\mapsto\pi(\overline u)`$, which [reads the components](grh_reads_at_star.md) at $`\bar S`$, shows that the first indicator tests integrality of $`y_{ij}`$ at every place of $`\bar S`$. The separate condition $`e_Cy_{ij}\in\widehat{\mathcal O}_E`$ tests integrality at every place of $`C`$. Since these sets together cover the finite places, the product of all the indicators is one exactly when every entry of $`y`$ is integral at every finite place, and zero otherwise. This is $`\mathbf 1_{\mathrm{Mat}_{a,b}(\widehat{\mathcal O}_E)}(y)`$ by the valuative description of $`\widehat{\mathcal O}_E`$ and the definition of having entries in a subring. The same computation allows empty index sets, with empty products equal to one and vacuous integrality conditions. Substituting the resulting scalar gives the stated identity.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/EquivariantCoefficients.lean#L127-L149)

```lean
/-- Let D be adapted, y = x_f, Φ Schwartz–Bruhat, Φ(w) = 1_O(w)G(wk | wι) whenever wk = πy. The
slice of v ⊗ Φ at κx vanishes unless y is integral; then, with c = `vacuumFactor`,
it is c·(real slice of v) ⊗ (z ↦
1_O(z)G(πy | z)). -/
lemma ReadsAt.sourceTerm_localDatum {E} [Field E] [CMType E] [WeilData E] {n a b m} [Fintype n]
  [Fintype a] [Fintype b] [Fintype m] {s t r} {X : Space E m r} {W₁ : Space E n s} (D :
  X.Splitting W₁ b) (V : Space E a t) {F} [SemilocalField F] {S} {π : 𝔸f E →+* F} (h : ReadsAt S π)
  [IsBaseAdapted D] {G Φ U} (k : Φ ∈ schwartzBruhat U) x v : let y := x.map (RingHom.snd ..)
  (∀ w : Matrix .., w * (adaptedFrame h D).K = y.map π → Φ w = (adaptedFrame h D).stdDatum G w) →
    D.sourceTerm V (WeilData.scaleIdele E • x) (localDatum X V v Φ h) = ite (IsIntMatrix (Ô E) y)
    (vacuumFactor (isAdapted_homSource D V)).1 0 • localDatum _ V (realSlice D V x
    v) (fun z ↦ ite (IsIntMatrix O z) (G (fromCols (y.map π) z)) 0) h := by
  intro y e
  set A := adaptedFrame h D
  erw [sourceTerm_eq_adapted_mixedTerm,
    mixedTerm_localDatum h (isAdapted_homSource ..) k _ v (fun i _ ↦ ite (π (matToVec y i) ∈ O) 1 0)
    fun w z ↦ .trans (b := Φ (y.map π * A.K' + vecToMat z * A.L' + w * A.I')) ?_ ?_] <;> congr
  simp [↓integral_mul_const, volume_O, Measure.real, mul_add, h.ψ.map_add_eq_mul,
    h.hasIntegralConductor_psi.2, mem_Ô, by simpa using (@setIntegral_char F _ _ volume _
    O.toAddSubgroup _ _ _ isOpen_O ·), IsIntMatrix, h.2, prod_ite_zero, matToVec,
    y, ↓idem_mul_mem_Ô, ↓show ∀ x, π (Star.star x) ∈ O ↔ _ from h.star.2]; grind
  ext; simp [frameAt_homSource, stdForm, entrywise, vecToMat, sum_prod_type, diagonal,
    apply_ite]; ac_rfl
  simp [e, stdDatum, blocks_spec, ↓mul_fromCols, forall_and, prod_ite_zero, fun z ↦
    (⟨(·.mul A.spec.1), (by simpa [-mul_fromCols, A.spec] using IsIntMatrix.mul · A.spec.2.1)⟩ :
    IsIntMatrix O z ↔ ∀ i : a, _)]
  split_ifs <;> tauto
```
