---
type: lemma
title: "The split-level translation sum as a sum of names at a second choice of places"
status: draft
source:
  kind: note
depends_on: [grh_name_schrodinger_act_box_indicator, grh_disjoint_star, grh_exists_sub_residue_over_n_mem_iff, grh_psi0_congr, grh_reduction_eq_iff_idem_mul_mem]
uses_definitions: [grh_is_split_level, grh_translate_sum, grh_proj_on_fin_part, grh_is_split_level_name, grh_last_col_datum, grh_is_split_level_diag_n, grh_char_datum, grh_residue_over_n, grh_name, grh_schrodinger_act, grh_proj_on, grh_fin_heis_op, grh_semichar, grh_vec_to_mat, grh_is_split_level_reduction, grh_weil_data, grh_space_finite_part, grh_std_lattice_psi0, grh_fin_vec_2, grh_af, grh_eval_places]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsSplitLevel.translateSum_eq_sum_name"
  module: "New.Seesaw.NamesAtSplitLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/NamesAtSplitLevel.lean"
  lines: "479-521"
  statement_hash: "8c984523dd6b"
  proof_hash: "e86c38766a0d"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n,n',m`$ be finite index sets and put $`n_+=n\sqcup\{*\}`$ and $`m_+=m\sqcup\{*\}`$. Let $`N\in\mathbb N`$ be prime. Let $`P,S`$ be finite sets of finite places of $`E`$, each a [split level](../definitions/grh_is_split_level.md) of norm $`N`$. For each of these sets $`A`$, this means that $`A\cap\bar A=\varnothing`$, that every $`w\in A`$ has residue field of order $`N`$ and has $`N`$ as a uniformizer in $`E_w`$, and that a finite prime ideal contains the image of $`N`$ in $`\mathcal O_E`$ exactly when its place lies in $`A\cup\bar A`$. Bars denote CM conjugation.

Write $`I_J`$ for the standard definite Hermitian space indexed by $`J`$, with identity Gram matrix and identity adelic frame. Set

```math
V=\mathrm{Hom}(I_{n_+},I_{n'}),\qquad V'=\mathrm{Hom}(I_{n'},I_{m_+}),
```

using the induced Hermitian Hom spaces. For such a space $`U`$, let $`\mathcal W_f(U)`$ be the [finite part](../definitions/grh_space_finite_part.md), the complex span in $`\mathcal S(U)`$ of the finite Heisenberg translates of its vacuum. Write $`H_U(a)`$ for the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md) $`\varrho_f(a)`$ with parameter $`a`$ restricted to $`\mathcal W_f(U)`$, and $`P^A_U`$ for the [finite-place averaging operator](../definitions/grh_proj_on.md) at $`A`$; we use the same symbol for its restriction to $`\mathcal W_f(U)`$.

Put $`R_A=(\mathbb Z/N\mathbb Z)^A`$. For $`c\in R_A`$, write $`a_A(c)`$ for the [finite adele](../definitions/grh_residue_over_n.md) with component $`\widetilde c_w/N`$ in $`E_w`$ at $`w\in A`$, where $`\widetilde c_w`$ is the least nonnegative representative, and with zero components elsewhere. For $`y\colon n'\to R_S`$, let $`A_y`$ be the $`n'\times n_+`$ finite adelic matrix with last column $`(-a_S(y_i))_{i\in n'}`$ and all other entries zero. Let $`B_y`$ be the $`m_+\times n'`$ matrix with last row $`(-\overline{a_S(y_i)})_{i\in n'}`$ and all other entries zero. The [translation sum](../definitions/grh_translate_sum.md) $`\tau_N`$ for the set $`S`$ is the operator on $`\mathcal W_f(V)\otimes_{\mathbb C}\mathcal W_f(V')`$ given by

```math
\tau_N=\sum_{y\colon n'\to R_S} H_V(A_y)\otimes H_{V'}(B_y).
```

Write $`E_P=\prod_{w\in P}E_w`$ and $`\mathcal O_P=\prod_{w\in P}\mathcal O_w`$. Use $`\mathrm{red}_P\colon\mathcal O_P\to R_P`$ for the [componentwise residue reduction](../definitions/grh_is_split_level_reduction.md) for the split level $`P`$, with each residue field identified with $`\mathbb Z/N\mathbb Z`$. For $`z\colon n'\to R_P`$, let $`b_z=\mathbf 1^{\mathrm{col}}_z`$ be the [indicator](../definitions/grh_last_col_datum.md) on $`n'\times n_+`$ matrices over $`E_P`$ of integral matrices with last column reducing to $`z`$. On an integral $`m_+\times n'`$ matrix $`Y`$, set $`c_z(Y)=\psi_0(-a_P(\sum_{i\in n'}\mathrm{red}_P(Y_{*,i})z_i))`$, and set $`c_z(Y)=0`$ on nonintegral matrices. Here $`\psi_0(u)=\psi_f(\jmath\alpha\bar\alpha u)`$ is the [complex-valued additive character](../definitions/grh_std_lattice_psi0.md) attached to the Weil datum. Integrality of a matrix means that all its entries belong to $`\mathcal O_P`$.

Let $`D=\mathrm{diag}(1_n,N_S)`$ be the [diagonal matrix](../definitions/grh_is_split_level_diag_n.md) indexed by $`n_+`$ that equals the identity at $`w\in P\setminus S`$, and at $`w\in P\cap S`$ has diagonal entries $`1`$ on $`n`$ and $`N`$ at $`*`$. Let $`D'=\mathrm{diag}(1_m,N_{P\setminus S})`$ be the diagonal matrix indexed by $`m_+`$ that has the analogous entry $`N`$ at $`*`$ at $`w\in P\setminus S`$ and equals the identity at $`w\in P\cap S`$. For a local matrix function $`F`$, write $`\mathcal N_P(F)`$ for the [split-level naming map](../definitions/grh_is_split_level_name.md). It pulls $`F`$ back by entrywise restriction of finite adelic matrices to $`P`$, applies the [naming operator](../definitions/grh_name.md) $`\mathcal N_{U,P}`$ at $`P`$, and restricts the resulting operator to the finite part of the corresponding Hom space.

Then for every $`v\in\mathcal W_f(V)`$ and every $`v'\in\mathcal W_f(V')`$,

```math
\tau_N\bigl(P^S_Vv\otimes P^S_{V'}v'\bigr)
=\sum_{z\colon n'\to R_P}\mathcal N_P\bigl(X\mapsto b_z(XD)\bigr)v
\otimes\mathcal N_P\bigl(Y\mapsto c_z(D'Y)\bigr)v'.
```

## Proof

Let $`C=P\cup\bar P=S\cup\bar S`$. The equality follows because both unions are the set of places whose prime ideals contain $`N`$. Write $`e_A`$ for the finite adelic idempotent of a set of places $`A`$, and put $`j_P=e_P`$ and $`\epsilon=e_S`$. Disjointness from the conjugate gives

```math
e_C=j_P+\bar j_P=\epsilon+\bar\epsilon,\qquad j_P\bar j_P=\epsilon\bar\epsilon=0.
```

Write $`\widehat{\mathcal O}_E`$ for the subring of finite adeles integral at every finite place. On finite adelic matrices of either shape, let $`\mathbf 1_P`$ be the indicator of matrices integral at every place of $`P`$. For each $`y\colon n'\to R_S`$, put $`f_y=\sigma_P(A_y)\mathbf 1_P`$ and $`g_y=\sigma_P(B_y)\mathbf 1_P`$, where $`\sigma_P`$ is the [Schrödinger translation operator](../definitions/grh_schrodinger_act.md) above $`P`$. Also put $`F_z(T)=b_z((T|_P)D)`$ and $`G_z(R)=c_z(D'(R|_P))`$, where restriction to $`P`$ is entrywise.

The averaging operators at $`P`$ and $`S`$ coincide on each of the two spaces. Their defining strong integrals use the same Haar measure on the standard lattice and the same idempotent $`e_C`$ on the Heisenberg parameters. For $`x_i=a_S(y_i)`$, the adeles $`x_i`$ and $`\bar x_i`$ are supported on $`S`$ and $`\bar S`$ respectively. In particular, $`\bar x_i x_i=0`$, and $`e_C`$ fixes both. The semicharacter in the finite Heisenberg operator $`\varrho_f`$ is thus $`1`$ for both $`A_y`$ and $`B_y`$, since its argument is a multiple of the sum of the products of each entry with its conjugate. By the [formula for the operator attached to a Schrödinger translate of the box indicator](grh_name_schrodinger_act_box_indicator.md), applying the naming operator $`\mathcal N_{V,P}`$ to $`f_y`$ and evaluating on $`v`$ gives $`\varrho_V(\lambda_f(A_y))P^P_Vv`$ in $`\mathcal S(V)`$, where $`\lambda_f`$ is the [finite-place vector embedding](../definitions/grh_fin_vec_2.md) and $`P^P_V`$ is here the unrestricted averaging operator. This is the image of $`H_V(A_y)P^S_Vv`$. Applying the same lemma to $`g_y`$ gives the image of $`H_{V'}(B_y)P^S_{V'}v'`$.

The tensor product of the two finite-part inclusions is injective, since both inclusions are linear embeddings over $`\mathbb C`$. By the preceding identities and the definition of $`\mathcal N_P`$, it therefore suffices to prove $`\sum_y f_y\otimes g_y=\sum_z F_z\otimes G_z`$ in the tensor product of the two spaces of complex-valued matrix functions. Indeed, apply to the two factors the linear maps that take the naming operator at $`P`$ and then evaluate the resulting operators on $`v`$ and $`v'`$, respectively. Point evaluations separate functions. Applying the detection of zero tensors by separating linear forms to evaluation in the first factor and then evaluating the resulting function in the second factor shows that it suffices to prove

```math
\sum_y f_y(T)g_y(R)=\sum_z F_z(T)G_z(R)
```

for every pair of finite adelic matrices $`T,R`$ of the respective shapes.

Fix $`T,R`$ and put $`t_i=T_{i,*}`$ and $`s_i=R_{*,i}`$. If an entry outside the last column of $`T`$ or outside the last row of $`R`$ fails to be integral at some place of $`P`$, every summand on both sides vanishes. Those entries are unchanged by the shifts in the Schrödinger actions and by the diagonal matrices. Assume all those entries are integral at $`P`$. Unfolding the definition of $`\sigma_P`$ and the membership criterion for the integral box, the summand on the left for $`y`$ vanishes unless

```math
j_P(t_i-x_i)\in\widehat{\mathcal O}_E\quad\text{and}\quad j_P(s_i-\bar x_i)\in\widehat{\mathcal O}_E\qquad(i\in n'),
```

where $`x_i=a_S(y_i)`$. When these conditions hold the two indicators are $`1`$, and the product of the phases is

```math
\psi_0\left(-j_P\sum_{i\in n'}(\bar x_i t_i+x_i s_i)\right).
```

In fact, the first Schrödinger phase has argument $`\tfrac12 j_P\sum_i(-\bar x_i)(2t_i-x_i)=-j_P\sum_i\bar x_i t_i`$. The second has argument $`\tfrac12 j_P\sum_i(-x_i)(2s_i-\bar x_i)=-j_P\sum_i x_i s_i`$. The quadratic terms vanish by $`x_i\bar x_i=0`$, and additivity of the character combines the two arguments.

Define the finite adeles $`\lambda=1+\epsilon(N-1)`$ and $`\lambda'=N+1-\lambda`$. The first is $`N`$ on $`S`$ and $`1`$ elsewhere, and the second is $`1`$ on $`S`$ and $`N`$ elsewhere. Thus $`\lambda\lambda'=N`$ and $`\bar\lambda=\lambda'`$ on $`C`$. For any finite adele $`\xi`$, the pair of conditions $`j_P\xi,j_P\bar\xi\in\widehat{\mathcal O}_E`$ is equivalent to $`\epsilon\xi,\epsilon\bar\xi\in\widehat{\mathcal O}_E`$. By the integrality criterion for the product with an idempotent and the local valuations of conjugated finite adeles, either pair says exactly that $`\xi`$ is integral at every place of $`C`$.

For arbitrary finite adeles $`t,s`$, set $`d=j_Pt+\overline{j_Ps}`$. For $`\eta\in R_S`$, the two conditions $`j_P(t-a_S(\eta)),j_P(s-\overline{a_S(\eta)})\in\widehat{\mathcal O}_E`$ are the two integrality conditions just discussed for $`\xi=d-a_S(\eta)`$ at $`P`$. Indeed, $`j_Pd=j_Pt`$ and $`j_P\bar d=j_Ps`$ by $`j_P\bar j_P=0`$. Transferring to $`S`$ gives $`\epsilon(d-a_S(\eta))\in\widehat{\mathcal O}_E`$ and $`\epsilon\bar d\in\widehat{\mathcal O}_E`$, because $`\overline{a_S(\eta)}`$ is supported on $`\bar S`$. Applied at $`S`$ to $`d`$, the [local integrality criterion after subtracting a residue lift divided](grh_exists_sub_residue_over_n_mem_iff.md) by $`N`$ gives a single $`b\in R_S`$ such that, for every $`\eta\in R_S`$, the first condition is equivalent to $`\epsilon Nd\in\widehat{\mathcal O}_E`$ and $`\eta=b`$.

On $`S`$, $`\lambda=N`$ and $`\bar\lambda=1`$. Consequently the conditions on $`\epsilon Nd`$ and $`\epsilon\bar d`$ are the conditions on $`\epsilon(\lambda d)`$ and $`\epsilon\overline{\lambda d}`$. Transferring these back to $`P`$ gives the conditions on $`j_P\lambda t`$ and $`j_P\lambda' s`$, using $`j_Pd=j_Pt`$, $`j_P\bar d=j_Ps`$, and $`\bar\lambda=\lambda'`$ on $`P`$. Thus the original pair of shift conditions for $`t,s`$ holds exactly when $`j_P\lambda t,j_P\lambda's\in\widehat{\mathcal O}_E`$ and $`\eta=b`$.

Apply this equivalence to every $`(t_i,s_i)`$. Right multiplication by $`D`$ multiplies the last column at $`P`$ by $`\lambda|_P`$, and left multiplication by $`D'`$ multiplies the last row at $`P`$ by $`\lambda'|_P`$. Hence if either scaled local matrix is nonintegral, both sums vanish. If both are integral, exactly one tuple $`y`$ satisfies the shift conditions. On the right, the last-column indicator selects exactly one $`z`$, with $`z_i=\mathrm{red}_P((\lambda t_i)|_P)`$.

In the integral case set $`u=\sum_i s_i t_i`$. Since $`\lambda\lambda'=N`$, the sum of products of the corresponding scaled row and column entries is $`(Nu)|_P`$, which is integral. The residue map is a ring homomorphism, so the residue entering $`c_z`$ is

```math
c=\sum_i\mathrm{red}_P((\lambda' s_i)|_P)z_i=\mathrm{red}_P((Nu)|_P).
```

By the [description of split-level reduction as an adelic integrality condition](grh_reduction_eq_iff_idem_mul_mem.md), this equality gives $`j_P(u-a_P(c))\in\widehat{\mathcal O}_E`$. For the selected $`y`$, both $`j_P(t_i-x_i)`$ and $`j_P(s_i-\bar x_i)`$ are integral. Since $`j_P`$ is idempotent, their product is $`j_P(t_i-x_i)(s_i-\bar x_i)`$. Using $`x_i\bar x_i=0`$ and $`j_Pa_P(c)=a_P(c)`$, the difference of the two character arguments is therefore integral:

```math
-j_P\sum_i(\bar x_i t_i+x_i s_i)+a_P(c)
=j_P\sum_i(t_i-x_i)(s_i-\bar x_i)-j_P(u-a_P(c))\in\widehat{\mathcal O}_E.
```

The [invariance of the finite adelic character under integral adeles and conjugate sums](grh_psi0_congr.md), with its conjugate-sum parameter set to zero, gives equality of the character values. This proves equality at every $`T,R`$, and applying the two name-and-evaluation maps and the injectivity above yields the claimed identity.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/NamesAtSplitLevel.lean#L479-L521)

```lean
/-- Let P, S satisfy `IsSplitLevel` for N with P ∪ P̄ = S ∪ S̄, and u, u' be the projections
`Space.projOn` S of v, v'. Then τ_N(u ⊗ u') at S is ∑_z (𝐛_z(·D) ⊗ v) ⊗ (𝐜_z(D'·) ⊗ v'),
names at P, with D, D' = diag(1, …, 1, N) on P ∩ S, P ∖ S. -/
lemma translateSum_eq_sum_name (h' : IsSplitLevel S N) v v' :
  translateSum n n' S N m (projOnFinPart _ S v ⊗ₜ projOnFinPart _ S v') = ∑ z, h.name (lastColDatum
  z <| · * (h.diagN n S).1) v ⊗ₜ h.name (charDatum z <| (h.diagN m (P \ S)).1 * ·) v' := by
  let j : 𝔸f E := idem P; let ε : 𝔸f E := idem S
  have a : ε * star ε = 0 ∧ j + star j = ε + star ε := by
    simp [j, ε, DFunLike.ext_iff]; grind [IsSplitLevel]
  have r (y : S → ZMod N) : let x := residueOverN y; (ε + star ε) * x = x ∧ (ε + star ε) * star x =
      star x ∧ star x * x = 0 := by grind
  apply Module.Flat.tensorProduct_mapIncl_injective_of_left
  refine .trans ?_ (.trans (congrArg (TensorProduct.map ((apply ℂ _ v.1).1 ∘ₗ Space.name _ P)
    ((apply ℂ _ v'.1).1 ∘ₗ Space.name _ P)) (?_ : ∑ y : n' → S → ZMod N, schrodingerAct P (fun p ↦
    ite p.2.isRight (-residueOverN (y p.1)) 0) (boxIndicator _ P) ⊗ₜ schrodingerAct P (fun p ↦
    ite p.1.isRight (-star (residueOverN
    (y p.2))) 0) (boxIndicator _ P) = ∑ z, _ ⊗ₜ _)) (by simp_rw [map_sum]; rfl))
  · simp [j, ε, translateSum, *, mul_comm (residueOverN _), projOn, finHeisOp, semichar,
      idem_conjClosure_eq_add_star,
      name_schrodingerAct_boxIndicator, ↓disjoint_star (N := N), Pi.smul_def, apply_ite]
  refine sub_eq_zero.1 (tensor_eq_zero_of_separating (f := .proj) funext _ fun T ↦
    funext fun R ↦ ?_)
  simp
  let p := 1 + ε * (N - 1)
  have k x : j * x ∈ Ô E ∧ j * star x ∈ Ô E ↔ ε * x ∈ Ô E ∧ ε * star x ∈ Ô E := by
    grind [IsSplitLevel, star_star, idem_mul_mem_Ô, v_star_apply]
  have e t s : ∃ b, ∀ y : S → ZMod N, j * (t - residueOverN y) ∈ Ô E ∧ j * (s - star
    (residueOverN y)) ∈ Ô E ↔ (j * (t * p) ∈ Ô E ∧ j * ((N + 1 - p) * s) ∈ Ô E) ∧ b = y := by
    let z := j * t + star (j * s); peel h'.exists_sub_residueOverN_mem_iff z with b y _
    obtain ⟨c, d⟩ := k (z - residueOverN y), k (p * z); simp [z, p] at c d
    grind [idem_mul_star h.disjoint_star]
  choose b e using fun i ↦ e (T (i, .inr ())) (R (.inr (), i))
  have : (diagN n S).1 = diagonal (evalPlaces P <| ite ·.isLeft 1 p) ∧ (diagN m (P \ S)).1 =
    diagonal (evalPlaces P <|
    ite ·.isLeft 1 (N + 1 - p)) := by simp +contextual [diagN, funext_iff, apply_ite, p, ε]
  simp [this, show ∀ x, evalPlaces P x ∈ O ↔ j * x ∈ Ô E by simp [j], ← map_mul, vecToMat,
    schrodingerAct, ← ite_and, mem_integralBox, -idem_mul_mem_Ô, ← AddChar.map_add_eq_mul,
    liftFn_apply, ← map_sum, sum_prod_type]
  clear * - h r e; rw [Fintype.sum_eq_single b fun y ↦ by have e i := e i (y i); grind]
  replace e i := e i (b i); repeat split
  generalize k : h.reduction _ = c
  apply psi₀_congr 0 (sub_mem (sum_mem (t := univ) fun i _ ↦ ((e i).2 (by simp [*])).elim mul_mem)
    ((reduction_eq_iff_idem_mul_mem (u := ∑ i,
    R (.inr (), i) * T (i, .inr ())) (by simp [-map_mul]; grind)).1 k))
  simp [← sum_add_distrib, ← sum_neg_distrib, ← sum_sub_distrib, ← sub_add, mul_sub]
  all_goals grind
```
