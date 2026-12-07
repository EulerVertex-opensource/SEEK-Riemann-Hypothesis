---
type: lemma
title: "Linear factorization for matching Schwartz–Bruhat pairs"
status: draft
source:
  kind: note
depends_on: [grh_gap_hermite, grh_exists_first_cols_eq_mul, grh_std_col_datum_mem_schwartz_bruhat, grh_is_primitive_matrix_of_std_col_datum_ne_zero]
uses_definitions: [grh_local_section, grh_semilocal_field, grh_matching_pairs, grh_is_valuation_pair, grh_std_col_datum]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "matchingPairs.exists_linear_factor"
  module: "New.Exchange.BlockPartners"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/BlockPartners.lean"
  lines: "70-89"
  statement_hash: "4dd8fa9c7536"
  proof_hash: "6180aed45bdb"
---

## Statement

Let $`F`$ be a [semilocal field](../definitions/grh_semilocal_field.md), with distinguished subring $`O`$. Let $`a,b,n`$ be finite index sets and let $`e:b\sqcup a\simeq n`$ be a bijection. Let $`\chi:F\to\mathbb C`$ be a multiplicative character that is tame. For any set $`X`$, let
```math
\Lambda:(\mathrm{Mat}_{a,n}(F)\to\mathbb C)\longrightarrow(X\to\mathbb C)
```
be complex-linear, with pointwise operations on both function spaces. Assume that for every $`g\in\mathrm{GL}_a(F)`$ and every locally constant, compactly supported $`\Phi:\mathrm{Mat}_{a,n}(F)\to\mathbb C`$ vanishing outside the locus where $`x^{\mathsf T}`$ has a left inverse over $`F`$,
```math
\chi(\det g)\,\Lambda(x\mapsto\Phi(gx))=\Lambda(\Phi).
```
Then there exists a complex-linear map
```math
T:(\mathrm{Mat}_{n,b}(F)\to\mathbb C)\longrightarrow(X\to\mathbb C)
```
such that $`T(\Psi)=\Lambda(\Phi)`$ for every pair $`(\Phi,\Psi)`$ in the space $`\mathcal M_{\chi,e}`$ of [matching Schwartz–Bruhat pairs](../definitions/grh_matching_pairs.md).

Membership in $`\mathcal M_{\chi,e}`$ means that $`\Phi`$ has the regularity and vanishing properties above, that $`\Psi`$ is locally constant and compactly supported and vanishes outside the matrices with a left inverse over $`F`$, and that for every $`k\in\mathrm{GL}_n(F)`$,
```math
\mathsf L_{\chi,x_k^{\mathsf T}}(Y\mapsto\Phi(Y^{\mathsf T}))
=\chi(\det k)\,\mathsf L_{\chi,y_k}(\Psi).
```
Here $`x_k=k^{-1}[a,\ast]`$ is the submatrix of $`k^{-1}`$ formed by the rows indexed by the $`a`$ summand via $`e`$, and $`y_k=k[\ast,b]`$ is the column submatrix of $`k`$ formed by the columns indexed by the $`b`$ summand via $`e`$. For $`Y_0\in\mathrm{Mat}_{n,d}(F)`$, the [local section](../definitions/grh_local_section.md) $`\mathsf L_{\chi,Y_0}(f)`$ applies the fixed linear functional from the common coset representatives for primitive matrix products for $`d,n`$ to $`g\mapsto\chi(\det g)f(Y_0g)`$. Whenever this function is nonzero at only finitely many of the chosen representatives, the functional equals the sum of its values at those representatives.

## Proof

Call a matrix $`O`$-primitive if its entries lie in $`O`$ and it has a left inverse with entries in $`O`$. Put $`P=\{x\in\mathrm{Mat}_{a,n}(F):x^{\mathsf T}\text{ is }O\text{-primitive}\}`$. For $`x\in P`$, write $`Y=x^{\mathsf T}`$ and choose an integral left inverse $`L`$ of $`Y`$. Let $`\iota:a\hookrightarrow n`$ be the inclusion of the $`a`$ summand via $`e`$. Since $`O\subseteq F`$ is a [valuation pair](../definitions/grh_is_valuation_pair.md) and the index sets are finite, [Hermite normal form](grh_gap_hermite.md) for $`Y`$ and $`\iota`$ gives $`Y=U_\iota D`$, where $`U\in\mathrm{GL}_n(O)`$, $`U_\iota`$ consists of its columns at $`\iota`$, and $`D`$ is square of size $`a`$. The same form identifies $`D`$ with the rows of $`U^{-1}`$ at $`\iota`$ multiplied by $`Y`$, so $`D`$ is integral. Moreover, $`(LU_\iota)D=LY=I_a`$, so $`D`$ has an integral left inverse. Taking determinants shows that $`\det D`$ is a unit of $`O`$, hence $`D\in\mathrm{GL}_a(O)`$. Apply the [change of selected columns](grh_exists_first_cols_eq_mul.md) to $`U`$ with the swapped splitting $`a\sqcup b\simeq n`$, using $`D`$ on $`a`$ and $`I_b`$ on $`b`$. Both factors are invertible over $`O`$, so this gives $`J\in\mathrm{GL}_n(O)`$ with $`J_\iota=U_\iota D=Y`$. Take $`k_x=(J^{-1})^{\mathsf T}\in\mathrm{GL}_n(O)`$. The rows of $`k_x^{-1}=J^{\mathsf T}`$ at $`\iota`$ are $`Y^{\mathsf T}=x`$, as required. We view $`\mathrm{GL}_n(O)`$ inside $`\mathrm{GL}_n(F)`$ via the inclusion of $`O`$ into $`F`$.

For an arbitrary function $`\Psi:\mathrm{Mat}_{n,b}(F)\to\mathbb C`$, set
```math
(A\Psi)(x)=\begin{cases}
\chi(\det k_x)\,\mathsf L_{\chi,y_{k_x}}(\Psi),&x\in P,\\
0,&x\notin P.
\end{cases}
```
At each $`x`$ this is a linear functional of $`\Psi`$, so $`A`$ is linear on the full function space. Define $`T=\Lambda\circ A`$.

Fix a matching pair $`(\Phi,\Psi)`$. Use the functional $`\ell`$ and the representatives $`r_q`$ from the choice defining $`\mathsf L_{\chi,\cdot}`$ for $`a,n`$, with $`q`$ ranging over $`\mathrm{GL}_a(F)/\mathrm{GL}_a(O)`$. For each $`q`$, define
```math
E_q=\{z\in\mathrm{Mat}_{a,n}(F):z^{\mathsf T}r_q^{-1}\text{ is }O\text{-primitive}\},
\qquad \Phi_q=\mathbf 1_{E_q}\Phi.
```
The $`O`$-primitive locus in $`\mathrm{Mat}_{n,a}(F)`$ is the image of $`\mathrm{GL}_n(O)`$ under the continuous map selecting its columns at $`\iota`$. The completion above gives one inclusion, and the rows of the inverse at $`\iota`$ give an integral left inverse for any such column block. Since $`O`$ is compact and $`F`$ is Hausdorff, the pairs $`(J,H)`$ satisfying $`JH=HJ=I_n`$ form a closed subset of the compact space $`\mathrm{Mat}_{n,n}(O)^2`$. Projecting these pairs to the selected columns of $`J`$ gives a compact, hence closed, locus. For openness, fix a primitive $`Y`$ and an integral $`s`$ with $`sY=I_a`$. Its [standard column datum](../definitions/grh_std_col_datum.md) takes the value $`1`$ at $`Y`$, since $`Y`$ is integral and $`\det(sY)=1`$. As $`\chi`$ is tame and $`s`$ is integral, the datum is [locally constant](grh_std_col_datum_mem_schwartz_bruhat.md). Its nonzero set is therefore an open neighborhood of $`Y`$ contained in the primitive locus by [primitivity from a nonzero standard column datum](grh_is_primitive_matrix_of_std_col_datum_ne_zero.md). Thus the primitive locus is clopen, and so is its preimage $`E_q`$ under the continuous map $`z\mapsto z^{\mathsf T}r_q^{-1}`$. Thus $`\Phi_q`$ is locally constant. Its nonzero set is contained in that of $`\Phi`$, so its topological support is a closed subset of the compact topological support of $`\Phi`$. It also vanishes wherever $`\Phi`$ does. Hence $`\Phi_q`$ lies in the Schwartz–Bruhat submodule in the hypothesis on $`\Lambda`$.

For every $`z`$ with $`\Phi(z)\ne0`$, the matrix $`z^{\mathsf T}`$ has a left inverse over $`F`$. The inverse-representative clause of the common coset representatives gives exactly one $`q`$ such that $`z^{\mathsf T}r_q^{-1}`$ is $`O`$-primitive. At this index $`\Phi_q(z)=\Phi(z)`$, and at all other indices $`\Phi_q(z)=0`$. The nonzero set of $`\Phi`$ is closed by local constancy, so it equals the compact topological support of $`\Phi`$. The nonzero sets of the $`\Phi_q`$ are open and cover that support. Choose a finite subcover indexed by $`t`$. For every $`z`$ in the support, the unique index with $`\Phi_q(z)\ne0`$ belongs to $`t`$. Outside the support every $`\Phi_q`$ vanishes. Therefore
```math
\Phi=\sum_{q\in t}\Phi_q,\qquad \Phi_q\equiv 0\quad(q\notin t).
```

Apply the hypothesis on $`\Lambda`$ to each $`\Phi_q`$ for $`q\in t`$ and to the invertible matrix $`r_q^{\mathsf T}`$. Transposition preserves the determinant, so summing the resulting identities and using linearity gives
```math
\Lambda(B)=\Lambda(\Phi),\qquad
B(x)=\sum_{q\in t}\chi(\det r_q)\,\Phi_q(r_q^{\mathsf T}x).
```
Since $`(r_q^{\mathsf T}x)^{\mathsf T}r_q^{-1}=x^{\mathsf T}`$, we have $`\Phi_q(r_q^{\mathsf T}x)=\mathbf 1_P(x)\Phi(r_q^{\mathsf T}x)`$. In particular, $`B`$ and $`A\Psi`$ vanish off $`P`$. For $`x\in P`$ and $`q\notin t`$, the same identity and $`\Phi_q\equiv0`$ give $`\Phi(r_q^{\mathsf T}x)=0`$. Thus every nonzero representative value of $`g\mapsto\chi(\det g)\Phi(g^{\mathsf T}x)`$ is indexed by $`t`$. The finite-sum property of $`\ell`$ and the identity $`(x^{\mathsf T}g)^{\mathsf T}=g^{\mathsf T}x`$ give, for $`x\in P`$,
```math
B(x)=\mathsf L_{\chi,x^{\mathsf T}}(Y\mapsto\Phi(Y^{\mathsf T})).
```
The matching identity at $`k_x`$ identifies this with $`(A\Psi)(x)`$ because $`x_{k_x}=x`$. Hence $`B=A\Psi`$ on the entire matrix space, and $`T(\Psi)=\Lambda(B)=\Lambda(\Phi)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/BlockPartners.lean#L70-L89)

```lean
/-- Let χ be tame and Λ linear with χ(det g)Λ(Φ(g·)) = Λ(Φ) for all g in GL_a(F) and
Schwartz–Bruhat Φ supported on surjective matrices. Then some linear T has T(Ψ) = Λ(Φ) for
all pairs (Φ,Ψ) in `matchingPairs`. -/
lemma matchingPairs.exists_linear_factor {X} (hχ : TameLocalChar χ) (Λ : _ →ₗ[ℂ] X → ℂ) (hΛ :
  ∀ g : GL a F, ∀ Φ ∈ schwartzBruhat (HasLeftInv ·ᵀ), χ g.1.det • Λ (Φ <| g.1 * ·) = Λ Φ) : ∃ T :
  _ →ₗ[ℂ] _, ∀ p ∈ matchingPairs χ e, T p.2 = Λ p.1 := by
  choose! k _ K using
    (exists_invLastRows_iff_transpose e (x := ·).2 ∘ ((@valPair F _).exists_firstCols_iff _).2)
  use Λ ∘ₗ .pi fun x ↦
    ite (IsPrimitiveMatrix O xᵀ) (χ (k x).det) 0 • localSection χ (firstCols e (k x))
  rintro _ ⟨⟨m⟩, h⟩
  choose r S R using (@exists_common_coset_reps F _ a n).choose_spec
  have o q : _ ∈ schwartzBruhat _ :=
    ⟨(LocallyConstant.indicator ⟨_, m.1⟩ ((hχ.isClopen_primitive _ e).preimage
    (f := (·ᵀ * (r q).2)) (by fun_prop))).2, m.2.imp (·.mono (by simp)) (.trans (by simp))⟩
  choose! _ p _ U using (R _ ∘ @m.2.2 ·)
  let ⟨t, ht⟩ := ((m.1 {0}).isClosed_compl.closure_eq.subst m.2.1).elim_finite_subcover _
    (o · |>.1 {0}ᶜ) fun _ ↦ by simp; tauto
  convert congr(∑ q ∈ t, $(hΛ (transposeGL (r q)) _ (o q))) <;> simp only [← map_smul, ← map_sum,
    Λ.comp_apply] <;> congr with x <;> simp [-ite_smul, Set.indicator, Set.subset_def] at ht U ⊢
  split
  apply (sub_eq_zero.1 congr($h _) ▸ S t ..).trans <;> simp [← K _ ‹_›]
  repeat grind [t.sum_eq_single (p x), fun q _ ↦ (U ((r q).1ᵀ * x) · q (by simpa))]
```
