---
type: lemma
title: "Existence of a Hermitian space for $Y_j$ with a prescribed finite adelic frame"
status: draft
source:
  kind: note
depends_on: [grh_exists_frame_graded_gram, grh_data_n_prime, grh_card_neg_grid_signs, grh_exists_orthonormal_ud4, grh_is_unimodular_graded_lattice_basis_gram, grh_pi_idele_spec, grh_reduce_family_lift_residue, grh_is_std_signed_space, grh_grid_signs_eq_one, grh_is_primitive_root_zeta, grh_card_chosen_place, grh_q_eq_g, grh_is_chosen_star_iff]
uses_definitions: [grh_space_2, grh_data_e, grh_signs_y, grh_space_is_std, grh_graded_gram, grh_index_equiv_y, grh_data_n_2, grh_data_chosen, grh_graded_lattice_basis, grh_idele_a, grh_pi_idele, grh_lattice_scale, grh_data_phi, grh_mk_adelic_gl, grh_lift_residue, grh_parameters_2, grh_data_2, grh_data_y, grh_grid_block_equiv, grh_grid_signs, grh_signed_space, grh_stably_unram, grh_int_gl_map, grh_reduce_at_2, grh_chosen_idele]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.exists_spaceY"
  module: "New.Trace.GoodIdempotent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Trace/GoodIdempotent.lean"
  lines: "80-91"
  statement_hash: "dc30e5189de4"
  proof_hash: "87bf9cd1c0ea"
---

## Statement

Let $`P`$ be [admissible parameters](../definitions/grh_parameters_2.md), let $`D`$ be [admissible data](../definitions/grh_data_2.md) for $`P`$, and let $`j\in\mathbb N`$. Write $`E`$ for the [CM field](../definitions/grh_data_e.md) of $`D`$, $`m`$ for its parameter $`m`$, $`N`$ for its [chosen prime level](../definitions/grh_data_n_2.md), and $`I=I_{Y_j}`$ for the [block index set](../definitions/grh_data_y.md) at stage $`j`$. The index set $`I`$ consists of the base block $`I_Y`$ followed by $`j`$ blocks of size $`t`$. Let $`\varepsilon=\epsilon_{Y_j}`$ be the prescribed [sign function](../definitions/grh_signs_y.md) on $`I`$. Let $`\beta=\beta_{\mathrm{false},0,j}`$ be the chosen [grid numbering](../definitions/grh_grid_block_equiv.md), let $`r`$ be the row rank, and put $`k=\max(r+1-m,0)`$. If $`\beta(x)`$ is the base label $`\iota_L(\iota_L(q))`$ with $`0\le q< r`$, then $`\varepsilon(x)=(-1)^{a_q+\min(a_q,j)}`$, where $`a_q=\max(q+1-k,0)`$. If $`\beta(x)`$ lies in the right summand $`\mathrm{Fin}(j)\times\mathrm{Fin}(t)`$, then $`\varepsilon(x)=+1`$. For $`j>0`$ the numbering is chosen by cardinality alone.

There exists a [space](../definitions/grh_space_2.md) $`V=(J,x)`$ with these signs, where $`J`$ is an $`I\times I`$ matrix over $`E`$ and $`x\in\mathrm{GL}_I(\mathbb A_E)`$. At every infinite place $`v`$, using the chosen embedding $`\Phi_v:E\to\mathbb C`$, its Gram identity is $`x_v^*\Phi_v(J)x_v=\mathrm{diag}(\varepsilon)`$. Its finite Gram identity is $`x_f^*J_fx_f=1`$, where $`J_f`$ is the entrywise image of $`J`$ in the finite adeles and $`*`$ denotes conjugate transpose. The same $`V`$ satisfies both of the following conditions.

- If $`m\le j`$, then $`V`$ is [standard](../definitions/grh_space_is_std.md), meaning that $`\varepsilon`$ is everywhere $`+1`$ and $`x=1`$.
- If $`j< m`$, let $`\sigma_j`$ be the specified [bijection](../definitions/grh_index_equiv_y.md) from $`X_j\sqcup\{0,\dots,\ell-1\}`$ to $`I`$, where $`\ell=\max(2\varrho+1-j,0)`$ and $`\varrho=\max(\lfloor m/2\rfloor-1,0)`$. Then $`J=J_{\sigma_j,N}`$, the [graded Gram matrix](../definitions/grh_graded_gram.md), with $`N`$ viewed in $`E`$, and there exists $`\kappa\in\mathrm{GL}_I(\widehat{\mathcal O}_E)`$ such that

  $`\displaystyle \mathrm{red}_w(\kappa)=1\quad\text{for every }i\in\{0,1\}\text{ and every finite place }w\text{ dividing both }g_i\text{ and }\overline{\pi_G}, \qquad x_f=B\kappa.`$

  Here $`\widehat{\mathcal O}_E`$ is the ring of finite adeles integral at every finite place, and $`\mathrm{red}_w`$ is entrywise reduction in the residue field of $`E_w`$. The equality for $`x_f`$ is an equality of matrices over the finite adeles. The matrix $`B`$ is the [graded lattice basis matrix](../definitions/grh_graded_lattice_basis.md) $`\mathbf B_{\sigma_j}(\alpha_G,\pi,u)`$, where $`\alpha_G`$ is the [finite idele](../definitions/grh_idele_a.md) obtained by dividing the Weil idele by the conjugate of the [chosen modulus idele](../definitions/grh_chosen_idele.md) for $`(\overline{\pi_G})`$, $`\pi`$ is the [principal finite idele](../definitions/grh_pi_idele.md) of the chosen integer $`p\in\mathcal O_E`$ satisfying $`p\bar p=N`$, and $`u=u_j=(\alpha_G/\overline{\alpha_G})^{\lfloor(m-j+1)/2\rfloor}`$ is the [unitary lattice scale](../definitions/grh_lattice_scale.md) in this branch.

In the coordinates given by $`\sigma_j`$, the graded Gram matrix has the identity on $`X_j`$, zero cross blocks, and zero string entries except at pairs $`(b,c)`$ with $`b+c=\ell-1`$. Those entries are $`1`$ when $`b\ne c`$ and $`-N`$ when $`b=c`$. The matrix $`B`$ acts as the identity on the $`X_j`$ basis vectors except for the distinguished last vector when $`\ell`$ is odd. For odd $`\ell`$, it sends that vector to $`\bar\pi^{-1}`$ times itself plus $`u(\bar\pi\pi)^{-1}`$ times the middle string vector, and it multiplies every string vector by $`u`$. For even $`\ell`$, its string diagonal is $`u\alpha_G^{-1}`$ on the first half and $`u\overline{\alpha_G}`$ on the second half.

## Proof

Let $`s`$ be the exponent of $`D`$ and $`N_1`$ its cyclotomic order. Since $`18480\mid N_0`$ and $`N_1/N_0=3^{\lfloor\log_3 s\rfloor+5}2^s`$ is divisible by $`3`$, we have $`5040\mid 3\cdot18480\mid N_1`$. For the [primitive](grh_is_primitive_root_zeta.md) $`N_1`$th root $`\zeta`$ in $`E`$, the power $`\zeta^{N_1/5040}`$ therefore has order $`5040`$. This gives the root required for the signed space and for finite adelic orthonormalization.

Suppose first that $`m\le j`$. The signs are the [grid signs](../definitions/grh_grid_signs.md) $`\epsilon^{0}_{\mathrm{false},0,j}`$, so [all grid signs at offset zero](grh_grid_signs_eq_one.md) are $`+1`$ when the column index is at least $`m`$. Take $`V`$ to be the [signed diagonal space](../definitions/grh_signed_space.md) $`I_\varepsilon`$ for those signs. Since [the signed space with all signs equal to one is standard](grh_is_std_signed_space.md), it is standard. Its defining diagonal matrices are both identities in this case. The condition for $`j< m`$ is vacuous.

Now suppose $`j< m`$. Write $`J=J_{\sigma_j,N}`$ and $`S=\mathrm{diag}(\varepsilon)`$. By the power condition on $`m`$ in the definition of admissible data, $`m`$ is a power of two with exponent at least one. Thus $`m`$ is even and at least two, $`\varrho=m/2-1`$, and $`\ell=m-1-j\ge 0`$. Applying [the count of negative signs at a grid node with zero offset](grh_card_neg_grid_signs.md) with Boolean parameter false, offset zero, and first grid coordinate zero gives

```math
\#\{i\in I:\varepsilon(i)=-1\}=\left\lfloor\frac{m-j}{2}\right\rfloor=\left\lfloor\frac{\ell+1}{2}\right\rfloor.
```

Also $`N>0`$ by [the primality of the level](grh_data_n_prime.md). Therefore [the existence of a complex frame for the graded Gram matrix with prescribed signs](grh_exists_frame_graded_gram.md), applied with the embedding $`\Phi_v`$ at each infinite place $`v`$, gives a complex matrix $`A_v`$ with $`A_v^*\Phi_v(J)A_v=S`$. Since $`S^2=1`$, the matrix $`SA_v^*\Phi_v(J)`$ is a left inverse for $`A_v`$. The matrices are square over $`\mathbb C`$, so $`A_v`$ is invertible.

At the finite places, [the split squarefree property of the principal finite idele](grh_pi_idele_spec.md) gives $`N=\pi\bar\pi`$ in the finite adeles. By [the unimodularity of the Gram matrix in the graded lattice basis](grh_is_unimodular_graded_lattice_basis_gram.md), the matrix $`B^*J_fB`$ is Hermitian and invertible over $`\widehat{\mathcal O}_E`$. The field $`E`$ is [stably unramified](../definitions/grh_stably_unram.md), so [the orthonormalization of unimodular Hermitian matrices over the integral finite adeles](grh_exists_orthonormal_ud4.md) gives $`L\in\mathrm{GL}_I(\widehat{\mathcal O}_E)`$ with

```math
L^*(B^*J_fB)L=1.
```

By the Gram matrix of a matrix product, $`(BL)^*J_f(BL)=1`$. In particular, $`(BL)^*J_f`$ is a left inverse for $`BL`$. Over the commutative ring $`\mathbb A_{E,f}`$, taking determinants shows that a square matrix with a left inverse has unit determinant. The adjugate then gives a two-sided inverse, so $`BL\in\mathrm{GL}_I(\mathbb A_{E,f})`$.

For each pair $`(i,w)`$ in the chosen-place family, prescribe the residue $`\mathrm{red}_w(L)^{-1}`$. Each of the two primes has [finitely many chosen places](grh_card_chosen_place.md). For a pair $`(i,w)`$, the place $`w`$ lies over $`g_i`$, so [its residue field has order](grh_q_eq_g.md) $`g_i`$. Since $`g_0\ne g_1`$, $`w`$ determines $`i`$. Moreover, $`w`$ divides $`\overline{\pi_G}`$, so [its conjugate is unchosen](grh_is_chosen_star_iff.md). Thus the [chosen lift](../definitions/grh_lift_residue.md) and [the reduction of the chosen residue lift](grh_reduce_family_lift_residue.md) give an integral finite adelic unitary matrix $`C`$ whose reduction at each chosen place $`w`$ is $`\mathrm{red}_w(L)^{-1}`$. Here the reduction on the integral unitary subgroup is the same entrywise reduction as on $`\mathrm{GL}_I(\widehat{\mathcal O}_E)`$. Set $`\kappa=LC`$. Because reduction is a group homomorphism, $`\mathrm{red}_w(\kappa)=\mathrm{red}_w(L)\mathrm{red}_w(L)^{-1}=1`$ at every chosen place. Since $`C^*C=1`$, the same Gram identity now gives

```math
(BLC)^*J_f(BLC)=C^*(BL)^*J_f(BL)C=C^*C=1.
```

Combine the infinite components $`A_v`$ with the finite component $`(BL)C`$ into the [adelic matrix](../definitions/grh_mk_adelic_gl.md) $`x=((A_v)_v,(BL)C)`$. It satisfies the defining Gram identity for $`V=(J,x)`$ by assembling archimedean and finite adelic Gram identities. Its finite component is $`(BL)C=B(LC)=B\kappa`$, as required. The implication from $`m\le j`$ is vacuous in this branch.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Trace/GoodIdempotent.lean#L80-L91)

```lean
/-- There is a space with the signs of Y_j that has J = 1 and x = 1 if j ≥ m, and for j < m has
Gram matrix `gradedGram` and finite frame `gradedLatticeBasis`·k, with k integral and ≡ 1 at the
chosen places above g. -/
lemma exists_spaceY : ∃ V : Space D.E _ (D.signsY j), (D.m ≤ j → V.IsStd) ∧ ∀ h, V.J = gradedGram
  (D.indexEquivY j h) ↑D.N ∧ ∃ k, (∀ x, intGL.map (reduceAt (D.chosen x)) k = 1) ∧ V.xFin.1 =
  gradedLatticeBasis (D.indexEquivY j h) D.ideleA D.piIdele (D.latticeScale j) * k.1.1 := if a :
  j < D.m then have (w : D.Φ) := (exists_frame_gradedGram (D.indexEquivY j a) _ D.N_prime.pos
    (D.card_neg_gridSigns .. ▸ by grind)).choose_spec.1
  (exists_orthonormal_Ô (isUnimodular_gradedLatticeBasis_gram _ D.piIdele_spec.1)).elim fun l
    h ↦ have H := (gram_mul ..).trans h.2
    ⟨⟨_, mkAdelicGL ((.mkOfMulEqOne _ _ <| (mul_assoc ..).trans <|
      this · ▸ signMatrix_mul_self _)⁻¹, (Units.mkOfMulEqOne _ _ H)⁻¹ * _),
      gram_mkAdelicGL this (gram_mul_of_gram_eq H (liftResidue ..).1.2)⟩, by lia, fun _ ↦ ⟨rfl,
      ⟨l, h.1⟩ * _, by simpa [mul_eq_one_iff_eq_inv'] using! congrFun (reduceFamily_liftResidue
      _), by apply mul_assoc⟩⟩ else ⟨_, isStd_signedSpace ∘ gridSigns_eq_one _, by lia⟩
```
