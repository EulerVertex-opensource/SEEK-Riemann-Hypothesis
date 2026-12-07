---
type: lemma
title: "Admissible expansion of the reduced vacuum into pure tensors"
status: draft
source:
  kind: note
depends_on: [grh_is_admissible_comb_pure, grh_card_x, grh_card_pi_places, grh_le_of_has_log_bound, grh_n_mono, grh_fin_heis_op_fin_heis_op, grh_is_split_level_pi_places, grh_data_n_prime]
uses_definitions: [grh_admissible_translations, grh_is_admissible_comb, grh_tensor_chain_pure, grh_translate_datum, grh_data_n_2, grh_data_u3f1, grh_data_f, grh_data_n, grh_reduced_vacuum, grh_data_x, grh_heis_fin_part, grh_pair_translates, grh_translate_sum, grh_parameters_2, grh_data_2, grh_data_e, grh_int_vacuum, grh_pi_places, grh_residue_over_n, grh_trace_one, grh_std_lattice_psi0]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.isAdmissibleComb_reducedVacuum"
  module: "New.Seesaw.GoodDatumExists"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/GoodDatumExists.lean"
  lines: "101-113"
  statement_hash: "af1bc0890191"
  proof_hash: "5109e84d583a"
---

## Statement

Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md), let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) over $`P`$, let $`q\in\mathbb N`$, and let $`p`$ be an arbitrary proposition. Let $`E`$ be the [CM field](../definitions/grh_data_e.md) of $`D`$, $`N`$ the [chosen prime level](../definitions/grh_data_n_2.md), $`m`$ the number of theta lifts, $`f`$ the [number of infinite places](../definitions/grh_data_f.md) of $`E`$, $`n_j`$ the [rank](../definitions/grh_data_n.md) at stage $`j`$, and $`L=\varrho+1`$, where $`\varrho=\max(\lfloor m/2\rfloor-1,0)`$ is the [truncated half-count of lifts](../definitions/grh_data_u3f1.md). For each $`j\in\mathbb N`$, the [basis index set](../definitions/grh_data_x.md) $`I_{X_j}`$ consists of $`\max(n_j-1,0)`$ indices and a distinguished last index. Let $`V_j`$ be the Hermitian Hom space from the standard definite space on $`I_{X_j}`$ to that on $`I_{X_{j+1}}`$, and let $`W_j=\mathcal W_f(V_j)`$ be the finite part of its Weil model. For a translation tuple $`x=(x_j)_{j\in\mathbb N}`$, with $`x_j`$ a matrix over the finite adeles $`\mathbb A_{E,f}`$ with rows $`I_{X_{j+1}}`$ and columns $`I_{X_j}`$, write $`U_j(x_j)`$ for the [finite Heisenberg translate](../definitions/grh_translate_datum.md) by $`x_j`$ of the [scaled vacuum](../definitions/grh_int_vacuum.md) $`\theta^{\mathrm{vac}}_{V_j}`$ of $`V_j`$.

For $`h\in\mathbb N`$, write $`\mathrm{Adm}_D(h)`$ for the set of [admissible translation families](../definitions/grh_admissible_translations.md): the translation tuples $`x`$ such that every entry of $`\pi_G x_j`$ is integral at every finite place $`w`$ with $`h\notin w`$, for every $`j`$. Here $`w`$ is viewed as a prime ideal of $`\mathcal O_E`$, and $`\pi_G`$ is viewed in $`\mathcal O_E`$, equivalently as the conjugate of $`\overline{\pi_G}`$. Let $`t`$ be a translation tuple and assume $`t\in\mathrm{Adm}_D(q)`$.

In the complex algebraic tensor chain with $`i`$th factor $`W_{2i}\otimes_{\mathbb C}W_{2i+1}`$, write $`F^{\otimes}_{< L}`$ for the [pure tensor](../definitions/grh_tensor_chain_pure.md) $`F_{L-1}\otimes\cdots\otimes F_0\otimes1`$ of length $`L`$ of a family $`F=(F_i)_i`$. It places factor $`L-1`$ on the left and factor $`0`$ on the right, with the terminal scalar $`1\in\mathbb C`$. For a translation tuple $`x`$ put $`F(x)_i=U_{2i}(x_{2i})\otimes U_{2i+1}(x_{2i+1})`$. There exists a finitely supported complex coefficient function $`c`$ on the translation tuples with $`\mathrm{supp}c\subseteq \mathrm{Adm}_D(qN)`$ such that
```math
v^{\mathrm{red}}(t)=\sum_{x\in\mathrm{supp}c}c(x)\,F(x)^{\otimes}_{< L}.
```
Here the [reduced vacuum](../definitions/grh_reduced_vacuum.md) $`v^{\mathrm{red}}(t)`$ is the length-$`L`$ pure tensor obtained by applying the [translation sum](../definitions/grh_translate_sum.md) $`\tau_N`$ at the places of $`\mathcal P_\pi`$ and level $`N`$ to each pair $`U_{2i}(t_{2i})\otimes U_{2i+1}(t_{2i+1})`$. The denominator parameter is $`1^L=1`$. For every tuple $`x`$, every rational prime $`\ell`$ coprime to $`q`$, and every ring homomorphism $`\iota:\mathbb C\to\mathbb C_\ell`$, one has $`\lVert\iota(c(x))\rVert_\ell\le1`$. If $`p`$ holds, then for every field automorphism $`\sigma`$ of $`\mathbb C`$ one has
```math
\sum_{x\in\mathrm{supp}c}|\sigma(c(x))|\le \big|\big(N^{f n_m}\big)_{\mathbb R}\big|^L,
```
where the natural power inside the absolute value is viewed in $`\mathbb R`$. The integer $`q`$ may be zero, in which case the place condition defining $`\mathrm{Adm}_D(q)`$ and the coefficient integrality condition are vacuous. In other words, $`v^{\mathrm{red}}(t)`$ is an [admissible combination](../definitions/grh_is_admissible_comb.md) of the pure tensors $`F(x)^{\otimes}_{< L}`$.

## Proof

Put $`S=\mathcal P_\pi`$, the [set of finite places dividing](../definitions/grh_pi_places.md) $`\pi`$. For $`\eta:S\to\mathbb Z/N\mathbb Z`$, let $`a(\eta)`$ be the [finite adele](../definitions/grh_residue_over_n.md) whose component at $`w\in S`$ is the least nonnegative representative of $`\eta(w)`$ divided by $`N`$ in $`E_w`$, and whose component is zero outside $`S`$. The chosen level $`N`$ is prime by [primality of the level](grh_data_n_prime.md), so each residue has such a representative and the local division is by a nonzero element.

For each $`0\le i< L`$, put $`Y_i=\{y:I_{X_{2i+1}}\to(S\to\mathbb Z/N\mathbb Z)\}`$. For $`y\in Y_i`$, define the matrix $`A_i(y)`$ on $`I_{X_{2i+1}}\times I_{X_{2i}}`$ to have entry $`-a(y(u))`$ at $`(u,v)`$ when $`v`$ is the last column index and zero otherwise. Define $`B_i(y)`$ on $`I_{X_{2i+2}}\times I_{X_{2i+1}}`$ to have entry $`-\overline{a(y(v))}`$ at $`(u,v)`$ when $`u`$ is the last row index and zero otherwise. Write $`H_j(u)=\varrho_f(u)|_{\mathcal W_f(V_j)}`$ for the [finite Heisenberg operator restricted to the finite part](../definitions/grh_heis_fin_part.md) $`W_j`$ at the finite adelic matrix $`u`$. The definitions of the [pair translate sum](../definitions/grh_pair_translates.md) $`\mathrm{Pair}_D`$ and of $`\tau_N`$, together with the action of a tensor product of linear maps on pure tensors, give the $`i`$th factor of the reduced vacuum as
```math
\sum_{y\in Y_i}H_{2i}(A_i(y))U_{2i}(t_{2i})\otimes H_{2i+1}(B_i(y))U_{2i+1}(t_{2i+1}).
```

The [composition law for finite adelic Heisenberg operators](grh_fin_heis_op_fin_heis_op.md) restricts to $`W_j`$ because the operators preserve the finite part. Applied to the scaled vacuum defining $`U_j`$, it gives
```math
H_j(u)U_j(v)=\psi_0\!\left(\overline{\tau_{\mathcal W}}\sum_e\overline{v_e}u_e\right)U_j(u+v),
```
where $`e`$ ranges over the matrix entries, $`\tau_{\mathcal W}`$ is the [trace-one element](../definitions/grh_trace_one.md) of the Weil data viewed as a finite adele, and $`\psi_0`$ is the [additive character attached to the Weil data](../definitions/grh_std_lattice_psi0.md). By its definition, $`\psi_0(z)`$ is the complex value of $`\psi_f(\jmath\alpha\overline\alpha z)`$ for the Weil data $`\jmath`$ and $`\alpha`$. Thus the finite order of the values of $`\psi_f`$ makes each scalar in the composition identity a root of unity. Moving the two scalars out of the tensor product shows that the summand at $`y`$ is a root of unity times the tensor of the vacua translated by $`t_{2i}+A_i(y)`$ and $`t_{2i+1}+B_i(y)`$.

Expand the length-$`L`$ tensor by multilinearity. It is now a sum over $`\mathbf y=(y_i)_{0\le i< L}\in\prod_{i=0}^{L-1}Y_i`$. The summand for $`\mathbf y`$ is the pure tensor in the statement for the tuple $`x(\mathbf y)`$ given by
```math
x_{2i}(\mathbf y)=t_{2i}+A_i(y_i),\qquad x_{2i+1}(\mathbf y)=t_{2i+1}+B_i(y_i)\quad(0\le i< L),
```
with $`x_j(\mathbf y)=t_j`$ for all $`j\ge 2L`$. Its scalar $`\zeta(\mathbf y)`$ is the product of the local roots of unity and is itself a root of unity.

To check that $`x(\mathbf y)\in\mathrm{Adm}_D(qN)`$, fix a finite place $`w`$ with $`qN\notin w`$. Primality of $`w`$ gives $`q\notin w`$ and $`N\notin w`$. Since [the set of primes dividing](grh_is_split_level_pi_places.md) $`\pi`$ is a split level at $`N`$, neither $`w`$ nor its conjugate belongs to $`S`$. Every entry of $`A_i(y_i)`$ therefore has zero component at $`w`$. Conjugation of finite adeles transports the component at the conjugate place to $`w`$ by the induced isomorphism of completions. Since that component of $`a(y_i(v))`$ is zero, every entry of $`B_i(y_i)`$ also has zero component at $`w`$. Thus $`x_j(\mathbf y)`$ and $`t_j`$ have identical components at $`w`$ for every $`j`$. The hypothesis $`t\in\mathrm{Adm}_D(q)`$ gives the required integrality after multiplication by $`\pi_G`$.

For each tuple $`x`$, define $`c(x)`$ as the sum of $`\zeta(\mathbf y)`$ over the choices with $`x(\mathbf y)=x`$, using zero for an empty sum. Grouping the tensor expansion gives the asserted equality, and the preceding place check gives the support condition. For any prime $`\ell`$ coprime to $`q`$ and any ring homomorphism $`\iota:\mathbb C\to\mathbb C_\ell`$, the image of a root of unity has $`\ell`$-adic norm one, since some positive power of it is one. The ultrametric inequality gives $`\lVert\iota(c(x))\rVert_\ell\le1`$ for every $`x`$, including those with zero coefficient. Likewise, every automorphism $`\sigma`$ of $`\mathbb C`$ sends roots of unity to roots of unity, so the ordinary triangle inequality bounds the sum of $`|\sigma(c(x))|`$ by the total number of choices $`\mathbf y`$.

By [the equality of the number of primes dividing](grh_card_pi_places.md) $`\pi`$ with the number of infinite places and the [cardinality of the basis index set](grh_card_x.md), each $`Y_i`$ has cardinality $`N^{f n_{2i+1}}`$. The requirement $`m=2^{e+1}`$ on $`D`$ gives $`m\ge2`$, so $`L=\lfloor m/2\rfloor`$. For $`i< L`$ one has $`2i+1\le 2L-1\le m-1`$, hence $`n_{2i+1}\le n_m`$ by [monotonicity of the rank sequence](grh_n_mono.md). As $`N\ge2`$, each factor $`|Y_i|`$ is at most $`N^{f n_m}`$. The product of these $`L`$ bounds is $`\big|\big(N^{f n_m}\big)_{\mathbb R}\big|^L`$. This proves the required size bound whenever $`p`$ holds.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/GoodDatumExists.lean#L101-L113)

```lean
/-- For t admissible for q, `Data.reducedVacuum` t is an admissible combination of pure tensors of
translated vacua (translations admissible for qN, denominator 1, under p size ≤ N^(f·n_m·(ϱ+1))). -/
lemma isAdmissibleComb_reducedVacuum {q p} ⦃t⦄ (ht : t ∈ D.admissibleTranslations q) :
  IsAdmissibleComb (fun x ↦ pure (fun _ ↦ D.translateDatum x _ ⊗ₜ D.translateDatum x _) _)
  (D.admissibleTranslations (q * D.N)) q (1 ^ D.ϱ.succ) p (|↑(D.N ^ (D.f * D.n D.m))| ^ D.ϱ.succ)
  (D.reducedVacuum t) := by
  apply IsAdmissibleComb.pure (α := (D.X ·.succ × _ → _)) (v := fun i x ↦
    heisFinPart _ x.1 _ ⊗ₜ heisFinPart _ x.2 _)
  simp_intro .. [pairTranslates, translateSum]
  refine .of_eq_isOfFinOrder_smul (congr(∑ _, $(one_smul ..)).subst (.of_sum (by simp) (by
    simp_intro .. [↓card_X, ← pow_mul, card_piPlaces]; gcongr; exacts [D.le_of_hasLogBound,
      D.n_mono (by grind)]))) fun y _ ↦ ⟨_, (isOfFinOrder_ψf _).mul (isOfFinOrder_ψf _), (_, _), ?_,
    .trans (by apply congrArg₂ <;> ext1 <;> apply finHeisOp_finHeisOp) (smul_tmul_smul ..)⟩
  constructor <;> intro i w <;> simp_intro e [w.2.mul_mem_iff_mem_or_mem,
    D.isSplitLevel_piPlaces.natCast_mem_iff] <;> simpa [e, apply_ite, ite_apply] using ht _ i w e.1
```
