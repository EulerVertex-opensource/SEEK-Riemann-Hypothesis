---
type: lemma
title: "A p-adic gauge bound for a chain of modified theta lifts"
status: draft
source:
  kind: note
depends_on: [grh_exists_chain_eq_sum, grh_weyl_gauge_sum_le, grh_map_pure, grh_weyl_gauge_smul]
uses_definitions: [grh_is_good_datum, grh_column_level, grh_data_lift_kernel, grh_translate_datum, grh_column, grh_gauge_le, grh_chain_comb, grh_tensor_chain_map, grh_weyl_gauge, grh_last_entry, grh_parameters_2, grh_data_2, grh_data_translations, grh_hom_x, grh_weyl_index, grh_raises, grh_integral_away]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.IsGoodDatum.gaugeLe_chain"
  module: "New.Columns.ChainValuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/ChainValuation.lean"
  lines: "324-335"
  statement_hash: "36ef7fa4a72b"
  proof_hash: "405d9be0c534"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md) and $`D`$ an [admissible datum](../definitions/grh_data_2.md) for $`P`$. Let $`E`$ be the CM field of $`D`$, $`m`$ its number of theta lifts, $`\kappa`$ its column-multiplicity datum, and $`X_j`$ its basis index set at stage $`j`$. Write $`G_j=G_f(E,X_j)`$ for the finite adelic unitary group of the standard Hermitian space on $`X_j`$, and $`K_j=K^{\mathrm{col}}_j\le G_j`$ for the [column congruence subgroup](../definitions/grh_column_level.md) at stage $`j`$. Let $`p`$ be a natural prime and fix a ring homomorphism $`\iota_p\colon\mathbb C\to\mathbb C_p`$ giving the chosen $`p`$-adic place. Let $`\vartheta`$ be a twist of $`D`$ and let $`\Psi\colon \mathrm{Translations}\to\mathbb C`$ be finitely supported on the set of [translation families](../definitions/grh_data_translations.md). Here a translation tuple $`x`$ has a finite adelic matrix $`x_j`$ with rows indexed by $`X_{j+1}`$ and columns indexed by $`X_j`$ for every $`j\in\mathbb N`$. Assume that $`\Psi`$ [is a good datum](../definitions/grh_is_good_datum.md) for $`\vartheta`$ and that $`\gcd(p,\mathrm N(\vartheta))=1`$, where $`\mathrm N(\vartheta)=\prod_{w\in Q}\mathrm Nw`$ is the product of the norms of the places in the finite set $`Q`$ of tame level places of $`\vartheta`$.

For each $`j\in\mathbb N`$, let $`S_j`$ be the finite part of the Weil model of the [Hermitian Hom space](../definitions/grh_hom_x.md) $`\mathrm{Hom}(X_j,X_{j+1})`$ and let $`k_j=\mathcal K^X_{\vartheta,j}`$ be the [theta kernel for the lift from stage](../definitions/grh_data_lift_kernel.md) $`j`$ to stage $`j+1`$, built from the underlying tame character $`\vartheta^{\mathrm{tame}}`$. Write $`\omega_j`$ and $`J_j`$ for its representation on $`S_j`$ and its jet map, respectively. Put $`v_{x,j}=x\cdot\Upsilon_j\in S_j`$, the [finite Heisenberg translate of the normalized vacuum](../definitions/grh_translate_datum.md) by $`x_j`$. Let $`W_j=\mathbb C^{I_{X_j,\kappa}}`$, where $`I_{X_j,\kappa}`$ is the [Weyl index set](../definitions/grh_weyl_index.md), and let $`e_j`$ be the [determinant exponent](../definitions/grh_last_entry.md) at stage $`j`$. Write $`\mathcal G_j(u,\xi)=\lVert\xi\rVert^{e_j}_{\iota_p,u}`$ for the [Weyl gauge](../definitions/grh_weyl_gauge.md) of $`\xi\in W_j`$ at $`u\in G_j`$ for the weight $`(\kappa,e_j)`$ and the chosen $`p`$-adic place. This is the supremum norm of the coordinate vector obtained by applying $`\iota_p`$ to its entries and acting by $`u^{-1}`$ in that weight via the local embeddings for the infinite places.

Let $`t_j\in\mathrm{End}_{\mathbb C}(S_j)`$ for every $`j\in\mathbb N`$. Assume that for every $`j\in\mathbb N`$, every $`x\in\mathrm{supp}\Psi`$, every $`a\in K_j`$, and every $`b\in K_{j+1}`$,
```math
\omega_j(a,b)t_j(v_{x,j})=t_j\bigl(\omega_j(a,b)v_{x,j}\bigr).
```
Let $`d_j\in G_j`$ for every $`j\in\mathbb N`$ and let $`r\colon\mathbb N\to\mathbb R`$. Set $`F_{x,j}=t_j(v_{x,j})`$. Assume that for each $`x\in\mathrm{supp}\Psi`$ and each $`j< m`$, the datum $`F_{x,j}`$ belongs to the set $`S^{\le p^{r(j)}}_{k_j}(d_j,d_{j+1})`$ of [kernel data raising the gauge by at most](../definitions/grh_raises.md) $`p^{r(j)}`$. Explicitly, for all $`g\in G_j`$, $`h\in G_{j+1}`$, and $`\xi\in W_j`$,
```math
\mathcal G_{j+1}\bigl(hd_{j+1},J_j(\omega_j(g,h)F_{x,j})\xi\bigr)
\le \max\{p^{r(j)},0\}\,\mathcal G_j(gd_j,\xi).
```
The powers of $`p`$ here and below are real powers of the positive real number represented by $`p`$.

For every column $`\phi\in\mathcal C_D`$, meaning a stage-zero algebraic form of weight $`(\kappa,e_0)`$ fixed under right translation by $`K_0`$ (an element of the [space of level-invariant columns](../definitions/grh_column.md)), assume $`\mathcal G_0(gd_0,\phi(g))\le 1`$ for every $`g\in G_0`$. Then the stage-$`m`$ algebraic form $`f=\Theta^{\Psi,F}_{\vartheta,m}(\phi)`$, given by the [finite linear combination of theta-lift chains](../definitions/grh_chain_comb.md) with the tame character $`\vartheta^{\mathrm{tame}}`$, satisfies, for every $`g\in G_m`$,
```math
\mathcal G_m(gd_m,f(g))\le p^{\sum_{j=0}^{m-1}r(j)}.
```
The map $`\Theta^{\Psi,F}_{\vartheta,m}`$ is the sum over $`x\in\mathrm{supp}\Psi`$ of $`\Psi(x)`$ times the composite of the $`m`$ successive theta lifts with data $`F_{x,0},\ldots,F_{x,m-1}`$, in order from stage $`0`$ to stage $`m`$. An empty composite is the identity, and an empty sum of exponents is zero.

## Proof

Put $`A=\mathrm{supp}\Psi`$. For a family $`u=(u_j)`$ with $`u_j\in S_j`$, write $`\mathbf u=u_{m-1}\otimes\cdots\otimes u_0`$ in the complex tensor product $`T=S_{m-1}\otimes\cdots\otimes S_0`$. At $`m=0`$, take $`T=\mathbb C`$ and $`\mathbf u=1`$. Let $`U=t^{\otimes}_{< m}\colon T\to T`$ be the [endomorphism induced on the tensor chain](../definitions/grh_tensor_chain_map.md) by the family $`(t_j)`$ at length $`m`$. Since [componentwise linear maps preserve pure tensors](grh_map_pure.md), $`U\mathbf v_x=\mathbf F_x`$.

To verify joint invariance for $`F`$, take any sequence $`a_j\in K_j`$ with $`a_j=1`$ for $`j\ge m`$ and any complex-linear map $`\beta\colon T\to W_m`$. Write $`a\cdot u`$ for the family with entries $`\omega_j(a_j,a_{j+1})u_j`$. For each $`x\in A`$, the commutation hypothesis and the preservation of pure tensors give $`\mathbf{(a\cdot F_x)}=U\mathbf{(a\cdot v_x)}`$. The joint invariance condition in the goodness hypothesis, applied to the original data with test map $`\beta\circ U`$, therefore gives
```math
\begin{aligned}
\sum_{x\in A}\Psi(x)\,\beta\bigl(\mathbf{(a\cdot F_x)}\bigr)
&=\sum_{x\in A}\Psi(x)(\beta\circ U)\bigl(\mathbf{(a\cdot v_x)}\bigr)\\
&=\sum_{x\in A}\Psi(x)(\beta\circ U)(\mathbf v_x)\\
&=\sum_{x\in A}\Psi(x)\,\beta(\mathbf F_x).
\end{aligned}
```
This is the defining joint invariance identity for the modified data with coefficient maps $`\Psi(x)\,\mathrm{id}_{W_m}`$.

Set $`N_j(g,\xi)=\mathcal G_j(gd_j,\xi)`$ and $`q_j=p^{r(j)}`$. Since $`p>0`$, all $`q_j`$ are positive. The assumed memberships $`F_{x,j}\in S^{\le q_j}_{k_j}(d_j,d_{j+1})`$ thus bound the output $`N_{j+1}`$ of the jet map by $`q_j`$ times the input $`N_j`$. The hypothesis on $`\phi`$ gives the initial bound $`N_0(g,\phi(g))\le 1`$ for every $`g\in G_0`$. Apply the [finite sum decomposition with bounds for a jointly invariant theta-lift chain](grh_exists_chain_eq_sum.md) with the joint invariance just proved, these gauges, factors $`q_j`$, and initial bound $`1`$. For any fixed $`g\in G_m`$, it gives a finite family of complex-linear maps $`\beta_i\colon T\to W_m`$, indexed by $`i\in\{0,1,\ldots,M-1\}`$ with $`M=\prod_{j=0}^{m-1}\#(\Gamma_{X_j,f}\backslash G_j/K_j)`$, where $`\Gamma_{X_j,f}\backslash G_j/K_j`$ is the set of double cosets by the rational points on the left and $`K_j`$ on the right, and $`\#`$ is the cardinality of a finite set and $`0`$ for an infinite set. The lemma gives both
```math
f(g)=\sum_i\sum_{x\in A}\Psi(x)\,\beta_i(\mathbf F_x)
\quad\text{and}\quad
N_m\bigl(g,\beta_i(\mathbf F_x)\bigr)\le \prod_{j=0}^{m-1}q_j\qquad(i,\ x\in A).
```

The integrality condition in the admissibility of the coefficients, part of the goodness hypothesis, has scale $`1`$, so $`\Psi(x)`$ belongs to the [subring](../definitions/grh_integral_away.md) $`\mathbb C^{\mathrm{int},\mathrm N(\vartheta)}`$ of complex numbers integral away from $`\mathrm N(\vartheta)`$ for every $`x`$. By the definition of this subring and the coprimality hypothesis, $`\|\iota_p(\Psi(x))\|_p\le 1`$. Thus the [homogeneity of the Weyl gauge in the vector argument](grh_weyl_gauge_smul.md) gives for every summand
```math
N_m\bigl(g,\Psi(x)\,\beta_i(\mathbf F_x)\bigr)
=\|\iota_p(\Psi(x))\|_p\,N_m\bigl(g,\beta_i(\mathbf F_x)\bigr)
\le \prod_{j=0}^{m-1}q_j.
```
Apply the [ultrametric bound for the Weyl gauge of a finite sum](grh_weyl_gauge_sum_le.md) first over $`x`$ and then over $`i`$. The common bound is nonnegative, so both applications also cover empty sums. It follows that $`N_m(g,f(g))\le\prod_{j=0}^{m-1}q_j`$. For the positive base $`p`$, this product equals $`p^{\sum_{j=0}^{m-1}r(j)}`$. Since $`g`$ was arbitrary, this proves the claimed gauge bound.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/ChainValuation.lean#L324-L335)

```lean
/-- Let Ψ be good, twist primes prime to p, and t_j operators commuting with the levels on the
data. If each modified datum multiplies gauges by at most p^{r_j} from d_j to d_{j+1}, the
modified chain sends columns integral at d_0 to forms of gauge ≤ p^{∑r_j} at d_m. -/
lemma IsGoodDatum.gaugeLe_chain (H : IsGoodDatum ϑ Ψ) (hQ : p.Coprime ϑ.levelNorm) (t : ∀ _,
  End ℂ _) (ht : ∀ᵉ (j) (x ∈ Ψ.support) (a : D.columnLevel j) (b ∈ D.columnLevel _),
  (D.liftKernel ϑ j).ω (a, b) (t j (translateDatum x j)) = t j ((D.liftKernel ϑ j).ω (a,
  b) (translateDatum x j))) (d : ∀ _, _) {r : ℕ → ℝ} (h : ∀ᵉ (x ∈ Ψ.support) (j < D.m),
  t j (translateDatum x j) ∈ (D.liftKernel ϑ j).raises (d j) (d _) (p ^ r j)) {φ : D.Column} (hφ :
  GaugeLe (d 0) 1 φ.1) : GaugeLe (d _) (p ^ ∑ j ∈ .range D.m,
  r j) (chainComb ϑ Ψ (fun x j ↦ t j (translateDatum x j)) D.m φ) := (exists_chain_eq_sum
  (by simpa +contextual [*] using H.joint_invariant · · <| · ∘ₗ TensorChain.map ..)
  (fun j g ↦ weylGauge _ (D.lastEntry j) (g * d j)) (by simp) h hφ · |>.rec fun _ b ↦ b.2 ▸ by
    repeat grw [weylGauge_sum_le]; bound; intros
    grw [weylGauge_smul, b.1, ← one_nsmul (Ψ _), nsmul_eq_mul, H.integral _ _ hQ] <;>
      simp [Real.rpow_nonneg, Real.rpow_sum_of_pos, NeZero.pos, *])
```
