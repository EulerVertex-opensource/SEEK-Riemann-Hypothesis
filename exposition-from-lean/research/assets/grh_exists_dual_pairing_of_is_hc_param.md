---
type: lemma
title: "An invariant integral pairing for weights with opposite Harish-Chandra parameters"
status: draft
source:
  kind: note
depends_on: [grh_exists_decr_position_eq, grh_eq_hc_parameter, grh_exists_dual_isometry, grh_star_highest_vector, grh_weyl_gram_is_symm, grh_weyl_gram_mul_fock_pairing, grh_weyl_gram_mul_schur, grh_diagram_weight_apply, grh_gram_form_apply]
uses_definitions: [lib_fischer_pairing, grh_cm_type_2, grh_is_hc_param_2, grh_weyl_rep, grh_alg_form, grh_of_alg_form, grh_conj_weyl_rep, grh_highest_vector, grh_hook_number, grh_rank_at, grh_weyl_norm_sq, grh_gram_form, grh_hc_parameter, grh_weyl_gram, grh_weyl_index, grh_schur_2, grh_weight_rep, grh_nabla_basis]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_dual_pairing_of_isHCParam"
  module: "Lib.GLn.Dual.DualWeights"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/Dual/DualWeights.lean"
  lines: "14-40"
  statement_hash: "c6e2ea64698a"
  proof_hash: "bbf353505dc7"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Write $`W`$ for its set of infinite places. Let $`n`$ be a nonempty finite index set and $`N=|n|`$. Take $`\kappa,\kappa'\colon W\to(\mathbb N\to\mathbb N)`$, $`e,e'\colon W\to\mathbb Z`$, and $`l\colon W\to(n\to\mathbb Z)`$. For a weight $`(\mu,d)`$, let

```math
l_{\mu,d}(w,p)=2\left(d(w)+\sum_{p< h< N}\mu(w,h)\right)+N-1-2p
```

be the integer Harish–Chandra parameter, where $`p,h\in\mathbb N`$ and the arithmetic outside the sum is in $`\mathbb Z`$. Assume that $`l`$ is [twice the Harish–Chandra parameter](../definitions/grh_is_hc_param_2.md) of $`(\kappa,e)`$ and that $`-l`$ is twice the Harish–Chandra parameter of $`(\kappa',e')`$. Explicitly, at each $`w\in W`$, the functions $`l(w,\cdot)`$ and $`-l(w,\cdot)`$ are injective, and for each $`a\in n`$ there is a $`p< N`$ with $`l(w,a)=l_{\kappa,e}(w,p)`$ and a $`q< N`$ with $`-l(w,a)=l_{\kappa',e'}(w,q)`$.

For a column-count family $`\mu`$, let $`I_{n,\mu}`$ be the [Weyl index set](../definitions/grh_weyl_index.md), the product over $`W`$ of the chosen standard filling sets with rows $`n`$ and column counts $`\mu(w,h)`$ for $`h< N`$, and set $`V_\mu(R)=R^{I_{n,\mu}}`$. Write $`G_{n,\mu}`$ for the integer [Weyl Gram matrix](../definitions/grh_weyl_gram.md). A subscript $`R`$ on an integer matrix denotes entrywise scalar extension to $`R`$. On $`V_\mu(\mathbb C)`$ write

```math
\langle z,u\rangle_{G_{n,\mu}}=\overline z^{\mathsf T}G_{n,\mu,\mathbb C}u,
\qquad \|z\|_{G_{n,\mu}}^2=\mathrm{Re}\langle z,z\rangle_{G_{n,\mu}}.
```

Here $`\langle\cdot,\cdot\rangle_{G_{n,\mu}}`$ is the [Gram pairing](../definitions/grh_gram_form.md) and $`\|\cdot\|_{G_{n,\mu}}^2`$ is the [Weyl squared norm](../definitions/grh_weyl_norm_sq.md). For a ring $`R`$, write $`\rho_{\mu,d}`$ for the [determinant-twisted Weyl representation](../definitions/grh_weyl_rep.md) over $`R`$, the [Schur matrix](../definitions/grh_schur_2.md) multiplied by $`\prod_{w\in W}\det(g_w)^{d(w)}`$. Write $`v^+_{\mu,m}`$ for the [highest weight coordinate vector](../definitions/grh_highest_vector.md), the Weyl evaluation vector at the array whose row $`(w,a)`$ has a $`1`$ in column $`\#\{b\in n:m(w,b)>m(w,a)\}`$ and zero elsewhere. Let $`H'=H_{\kappa',N}`$ be the [hook number](../definitions/grh_hook_number.md) for the constant rank family $`w\mapsto N=|n|`$. It is $`f(\partial)f(0)\in\mathbb Z`$, where $`f`$ is the product, over $`w\in W`$ and $`0\le h< N`$, of the leading principal $`h\times h`$ minors of the corresponding variable blocks raised to $`\kappa'(w,h)`$, with the empty minor equal to $`1`$.

There exists an integer matrix $`A`$ with rows indexed by $`I_{n,\kappa'}`$ and columns indexed by $`I_{n,\kappa}`$ satisfying all four properties below.

1. For every field $`R`$ of characteristic zero, every $`g\in\prod_{w\in W}\mathrm{GL}_n(R)`$, and all $`v'\in V_{\kappa'}(R)`$ and $`v\in V_\kappa(R)`$, with $`\rho_{\kappa',e'}`$ and $`\rho_{\kappa,e}`$ taken over $`R`$,

   $`\displaystyle (\rho_{\kappa',e'}(g)v')^{\mathsf T}A_R\,\rho_{\kappa,e}(g)v =(v')^{\mathsf T}A_Rv.`$

2. For every $`s\colon n\to\mathbb Z^\times`$, every $`\eta\in\mathcal A^{\mathrm{sm}}_{\kappa',e'}(n)`$, every $`x\in G_\infty(E,s)=\prod_{w\in W}U(\mathrm{diag}s)(\mathbb C)`$, and every $`g\in G_f(E,n)=U(I_n)(\mathbb A_{E,f})`$,

   $`\displaystyle F_\eta(x,g) =\eta(g)^{\mathsf T}A_{\mathbb C}\,\overline\rho_{\kappa,e}(x)\,v^+_{\kappa,l}.`$

   Here $`F_\eta`$ is the [highest-vector coefficient](../definitions/grh_of_alg_form.md) of $`\eta`$ for the parameter $`-l`$ and the signs $`s`$, and $`\overline\rho_{\mu,d}`$ is the [complex-conjugate Weyl representation](../definitions/grh_conj_weyl_rep.md) for the signs $`s`$, acting by $`\rho_{\mu,d}`$ over $`\mathbb C`$ on the entrywise conjugates of the matrices of $`x`$. The space $`\mathcal A^{\mathrm{sm}}_{\kappa',e'}(n)`$ consists of the [algebraic forms](../definitions/grh_alg_form.md) of the standard definite space $`I_n`$, with open right stabilizer and left equivariance for the rational unitary group through the [weight representation](../definitions/grh_weight_rep.md) $`\rho^{I_n}_{\kappa',e'}`$. Evaluation $`\eta(g)`$ is evaluation of the underlying $`V_{\kappa'}(\mathbb C)`$-valued function. The transpose in this identity is the ordinary transpose.

3. There exists an integer matrix $`C`$ with rows indexed by $`I_{n,\kappa}`$ and columns indexed by $`I_{n,\kappa'}`$ such that for every $`v\in V_\kappa(\mathbb C)`$,

   $`\displaystyle C_{\mathbb C}A_{\mathbb C}v=H'v,`$

   where $`H'`$ is viewed in $`\mathbb C`$.

4. For every $`v\in V_\kappa(\mathbb C)`$ there exists $`v'\in V_{\kappa'}(\mathbb C)`$ with $`\|v'\|_{G_{n,\kappa'}}^2=\|v\|_{G_{n,\kappa}}^2`$ and, for every $`u\in V_{\kappa'}(\mathbb C)`$,

```math
u^{\mathsf T}A_{\mathbb C}v=\langle v',u\rangle_{G_{n,\kappa'}}.
```

## Proof

For each $`w`$, let $`p_w(a)`$ be the decreasing position of $`l(w,a)`$ and $`p'_w(a)`$ that of $`-l(w,a)`$. By injectivity and the decreasing ranks of an injective integer-valued function and its negation, these positions are bijections from $`n`$ to $`\{0,\ldots,N-1\}`$ and $`p'_w(a)=N-1-p_w(a)`$. Applying the [Harish–Chandra parameter at the decreasing position](grh_eq_hc_parameter.md) to the two hypotheses at the unique $`a`$ with $`p_w(a)=j`$ gives, for $`0\le j< N`$,

```math
l_{\kappa,e}(w,j)=-l_{\kappa',e'}(w,N-1-j).
```

For $`1\le j< N`$, subtract the equation at $`j`$ from the equation at $`j-1`$. The difference on the unprimed side is $`2\kappa(w,j)+2`$. The difference on the primed side is $`l_{\kappa',e'}(w,N-1-j)-l_{\kappa',e'}(w,N-j)=2\kappa'(w,N-j)+2`$. Hence $`\kappa(w,j)=\kappa'(w,N-j)`$ throughout this range. Also, if $`m'(w)=\sum_{1\le h< N}\kappa'(w,h)`$, the equation at $`j=N-1`$ reads

```math
(2e(w)-N+1)+(2(e'(w)+m'(w))+N-1)=0.
```

Thus $`e'=-m'-e`$. The endpoint exists because $`N\ge1`$, and when $`N=1`$ the column-reversal condition is vacuous and $`m'=0`$.

Apply the [integral Gram isometry for complementary Weyl data](grh_exists_dual_isometry.md) with $`\kappa'`$ in its first shape slot, $`\kappa`$ in its second, and the bijections $`p_w,p'_w`$ in that order. The reversal of the bijections and the column-count identities just proved are its hypotheses. Write $`G'=G_{n,\kappa'}`$ and $`G=G_{n,\kappa}`$. The theorem gives integer matrices $`J`$ from the unprimed to the primed coordinates and $`K`$ in the opposite direction, with

```math
JK=\mathbf 1_{I_{n,\kappa'}},\qquad KJ=\mathbf 1_{I_{n,\kappa}},\qquad J^{\mathsf T}G'J=G,
```

where $`\mathbf 1`$ denotes an identity matrix. Its evaluation identity over $`\mathbb C`$ gives $`J_{\mathbb C}v^+_{\kappa,l}=v^+_{\kappa',-l}`$, since these are the evaluations at the permutation arrays of $`p_w`$ and $`p'_w`$, respectively. Its matrix identity over any characteristic-zero field $`R`$ is

```math
S_{\kappa'}((g^{-1})^{\mathsf T})J_R=J_R\,\rho_{\kappa,-m'}(g),
```

where $`S_\mu`$ denotes the Schur matrix, $`\rho_{\kappa,-m'}`$ is taken over $`R`$, and the operations on the tuple $`g`$ are componentwise. Set $`A=G'J`$.

To prove invariance, fix $`R`$ and $`g`$ as in the first property. Write $`\rho=\rho_{\kappa,e}`$ and $`\rho'=\rho_{\kappa',e'}`$ over $`R`$, and $`\delta_d(g)=\prod_w\det(g_w)^{d(w)}`$. Since $`-m'=e+e'`$, the right hand side of the matrix identity is $`\delta_{e'}(g)J_R\rho(g)`$. Applying the [adjointness of Schur matrices for the Weyl Gram form](grh_weyl_gram_mul_schur.md) for $`\kappa'`$ to $`(g^{-1})^{\mathsf T}`$ gives

```math
S_{\kappa'}(g^{-1})^{\mathsf T}G'_R=G'_R S_{\kappa'}((g^{-1})^{\mathsf T}).
```

Consequently,

```math
\begin{aligned}
\rho'(g^{-1})^{\mathsf T}A_R
&=\delta_{e'}(g)^{-1}G'_R S_{\kappa'}((g^{-1})^{\mathsf T})J_R\\
&=G'_R J_R\rho(g)=A_R\rho(g).
\end{aligned}
```

All determinant factors are units. Since $`\rho_{\kappa',e'}`$ is a monoid homomorphism, $`\rho'(g^{-1})`$ is the inverse of $`\rho'(g)`$. Multiplication on the left by $`\rho'(g)^{\mathsf T}`$ gives $`\rho'(g)^{\mathsf T}A_R\rho(g)=A_R`$. Evaluating against $`(v')^{\mathsf T}`$ on the left and $`v`$ on the right proves the first property.

For the coefficient identity, put $`a=v^+_{\kappa,l}`$, $`a'=v^+_{\kappa',-l}`$, and $`y=\overline\rho_{\kappa',e'}(x^{-1})\eta(g)`$. Expanding the definition of $`F_\eta`$ expresses its value at $`(x,g)`$ as $`\langle a',y\rangle_{G_{n,\kappa'}}`$. The vector $`a'`$ is fixed by conjugation, since [the highest vector is fixed by complex conjugation](grh_star_highest_vector.md). Using $`a'=J_{\mathbb C}a`$ and the [symmetry of the integer Weyl Gram matrix](grh_weyl_gram_is_symm.md) gives

```math
\langle a',y\rangle_{G_{n,\kappa'}}=(a')^{\mathsf T}G'_{\mathbb C}y=y^{\mathsf T}A_{\mathbb C}a.
```

Apply the first property over $`\mathbb C`$ to the tuple of entrywise conjugates of $`x`$, with primed input $`y`$ and unprimed input $`a`$. The primed output is $`\eta(g)`$ because $`\overline\rho_{\kappa',e'}(x)`$ and $`\overline\rho_{\kappa',e'}(x^{-1})`$ are inverse operators. The unprimed output is $`\overline\rho_{\kappa,e}(x)a`$, yielding the second property.

Let $`B`$ be the integer matrix with entry $`B_{ij}=\langle b_i,b_j\rangle_F`$, the [Fock pairing](../library/bargmann_hilbert_space_analytic/definitions/lib_fischer_pairing.md) over $`\mathbb Z`$ of the primed [basis minor products](../definitions/grh_nabla_basis.md) $`b_i=b_i^{\mathbb Z,n,\kappa'}`$. Since the [Gram matrix times the Fock pairing matrix equals the hook number times the identity](grh_weyl_gram_mul_fock_pairing.md), $`G'B=H'\mathbf 1_{I_{n,\kappa'}}`$. Transpose this equality and use the symmetry of $`G'`$ to obtain $`B^{\mathsf T}G'=H'\mathbf 1_{I_{n,\kappa'}}`$. With $`C=KB^{\mathsf T}`$, this gives $`CA=KB^{\mathsf T}G'J=H'KJ=H'\mathbf 1_{I_{n,\kappa}}`$ over $`\mathbb Z`$. Scalar extension to $`\mathbb C`$ and application to $`v`$ prove the third property.

Finally, take $`v\in V_\kappa(\mathbb C)`$, set $`t=J_{\mathbb C}v`$, and choose $`v'=\overline t`$. For every primed vector $`u`$, symmetry gives

```math
\langle v',u\rangle_{G_{n,\kappa'}}=t^{\mathsf T}G'_{\mathbb C}u=u^{\mathsf T}G'_{\mathbb C}t=u^{\mathsf T}A_{\mathbb C}v.
```

Since $`J`$ is integral, $`\overline t=J_{\mathbb C}\overline v`$. Applying symmetry once more and then the isometry identity gives

```math
\begin{aligned}
\|v'\|_{G_{n,\kappa'}}^2
&=\mathrm{Re}(t^{\mathsf T}G'_{\mathbb C}\overline t)
 =\mathrm{Re}(\overline t^{\mathsf T}G'_{\mathbb C}t)\\
&=\mathrm{Re}(\overline v^{\mathsf T}J_{\mathbb C}^{\mathsf T}G'_{\mathbb C}J_{\mathbb C}v)
 =\mathrm{Re}(\overline v^{\mathsf T}G_{\mathbb C}v)=\|v\|_{G_{n,\kappa}}^2.
\end{aligned}
```

This proves the fourth property for the same $`A`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/Dual/DualWeights.lean#L14-L40)

```lean
/-- For weights with parameters l and −l there is an invariant integer bilinear pairing A with:
F_η(x, g) = A(η(g), ρ(x)v⁺) for algebraic forms η of the second weight; CA = `hookNumber` κ'
for an integer matrix C; each A(·, v) = ⟨v', ·⟩ with ‖v'‖ = ‖v‖. -/
lemma exists_dual_pairing_of_isHCParam {E n} [Field E] [CMType E] [Fintype n] {κ κ' : InfinitePlace
  E → _} {e e' l} [Nonempty n] (h : IsHCParam κ e l) (h' : IsHCParam κ' e' (-l)) : ∃ A : Matrix _
  _ ℤ, (∀ R [Field R] [CharZero R] g v' (v : _ → R), weylRep _ e' g *ᵥ v' ⬝ᵥ A.map (↑) *ᵥ weylRep κ
  e g *ᵥ v = v' ⬝ᵥ A.map (↑) *ᵥ v) ∧ (∀ s (η : AlgForm n κ' e') x g, ofAlgForm (-l) s η (x, g) =
  (dotProductBilin ℂ ℂ).compl₂ (A.map (↑)).mulVecLin (η.1 g) (conjWeylRep κ e x (highestVector κ
  l))) ∧ (∃ C : Matrix _ _ ℤ, ∀ v : _ → ℂ, C.map (↑) *ᵥ A.map (↑) *ᵥ v = (hookNumber κ' (rankAt n) :
  ℂ) • v) ∧ ∀ v, ∃ v', weylNormSq v' = weylNormSq v ∧ ∀ u, u ⬝ᵥ A.map (↑) *ᵥ v = gramForm v' u := by
  choose p q using (exists_equiv_decrPosition <| h · |>.1)
  obtain ⟨N, Q⟩ := h.exists_decrPosition_eq, by simpa using h'.eq_hcParameter
  obtain ⟨J, K, -, b, hJ, H⟩ := exists_dual_isometry (κ := κ') (κ' := κ) p _ rfl fun w j _ ↦ by
    grind [hcParameter, @N w j (by grind), @N w (j - 1) (by grind)]
  refine have L R [Field R] [CharZero R] g := ?_; have s v u := ?_; ⟨weylGram n κ' * J, L,
    fun _ _ _ _ ↦ .trans (by rw [algFormCoeff_apply, ← star_highestVector]; simp [*, highestVector])
        ((L ..).symm.trans congr($((conjWeylRep ..).self_inv_apply ..) ⬝ᵥ _)),
        ⟨_, fun v ↦ by simpa [↓← map_intCast_mul_mulVec, b, ↓Jᵀ.mul_smul,
        weylGram_isSymm.eq, ← Matrix.mul_assoc, ← diagonal_intCast] using
        (congr((Jᵀ * $(weylGram_mul_fockPairing (n := n) (κ := κ')) * Kᵀ)ᵀ.map (↑) *ᵥ v))⟩,
    fun v ↦ ⟨star (J.map (↑) *ᵥ v), congrArg _ ((s ..).symm.trans ?_), s v⟩⟩
  simp [-smul_mulVec, ↓map_intCast_mul_mulVec, weylRep, weylGram_mul_schur, dotProduct_mulVec,
    vecMul_mulVec, ← transpose_mul, ← by simpa [weylRep, ← inv_smul_eq_iff, mul_smul,
    _root_.zpow_add] using (((H R).2 g).trans congr(_ * weylRep κ $(funext fun τ ↦ show _ =
    e' τ + e τ by grind [Ico_self, hcParameter, diagramWeight_apply,
    N τ (Nat.sub_one_lt card_ne_zero), _=_ Ico_add_one_left_eq_Ioo]) g)), ← Matrix.mul_assoc]
  rw [map_intCast_mul_mulVec, gramForm_apply, star_star, ← dotProduct_transpose_mulVec,
    weylGram_isSymm.map]
  simp [← hJ, ↓map_intCast_mul_mulVec, star_mulVec_dotProduct, conjTranspose, transpose_map,
    Function.comp_def]
```
