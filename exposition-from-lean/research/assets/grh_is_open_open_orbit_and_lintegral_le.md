---
type: lemma
title: "Relative openness of triangular orbits and a Haar integral bound"
status: draft
source:
  kind: note
depends_on: [grh_lower_lie_part_mem_unitary_lie, grh_abs_det_lower_lie_part, grh_compact_dual_haar_measure, grh_is_haar_measure_haar_u]
uses_definitions: [grh_lower_lie_part, grh_exp_u_2, grh_cayley_chart, grh_haar_u, grh_skew_of_real, grh_skew_coords, grh_cayley_density, grh_u_sign]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isOpen_openOrbit_and_lintegral_le"
  module: "Lib.DiscreteSeries.Character.SectorBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Character/SectorBound.lean"
  lines: "50-88"
  statement_hash: "5d205bd8f713"
  proof_hash: "90c9659f669f"
---

## Statement

Let $`n`$ be a finite index set, let $`o:n\to\mathbb Z`$ be injective, and let $`\varepsilon,\varepsilon':n\to\{-1,1\}`$ be sign vectors. For a sign vector $`a`$, let $`J_a=\mathrm{diag}(a_i)`$ be the diagonal matrix of signs and $`U(J_a)=\{g\in\mathrm{GL}_n(\mathbb C):g^*J_ag=J_a\}`$ the indefinite unitary group. Let $`\mathsf B_o`$ be the group of invertible $`o`$-upper triangular complex matrices $`b`$, those with $`b_{ij}=0`$ whenever $`o(j)< o(i)`$, and consider the orbit $`U(J_a)\mathsf B_o\subseteq M_n(\mathbb C)`$. Let $`2\rho_\top(i)=\#\{j:o(j)< o(i)\}-\#\{j:o(i)< o(j)\}`$ be the count difference for the full relation $`\top`$ and level $`o`$, and define, using the diagonal character,
```math
m(b)=\left|\mathrm{diag}(b)^{2\rho_\top}\right|^2=\left|\prod_{i\in n} b_{ii}^{2\rho_\top(i)}\right|^2\qquad(b\in \mathsf B_o).
```

Use the [compact-dual Haar measure](../definitions/grh_haar_u.md) $`\mu_{J_a}`$ on $`U(J_a)`$ with the following normalization. For $`J=J_a`$ and $`p\in M_n(\mathbb R)`$, let $`\mathrm{sk}(p)`$ be the [skew-Hermitian matrix](../definitions/grh_skew_of_real.md) with diagonal entries $`\mathrm i p_{ii}`$ and off-diagonal entries $`((1+\mathrm i)p_{ij}-(1-\mathrm i)p_{ji})/\sqrt 2`$. Put $`B_J(p)=I-\tfrac12 J^{-1}\mathrm{sk}(p)`$ and $`\Omega_J=\{p:\det B_J(p)\ne0\}`$. Then $`\mu_{J_a}`$ is the pushforward by the [Cayley chart](../definitions/grh_cayley_chart.md) $`C_J(p)=2B_J(p)^{-1}-I`$ of Lebesgue measure on $`\Omega_J`$ with density
```math
\frac{\bigl(|\det J|\,|\det B_J(p)|^2\bigr)^{-|n|}}{V_{|n|}},\qquad V_k=\prod_{r=0}^{k-1}\frac{2\pi^{r+1}}{r!}.
```
Empty products equal $`1`$.

The set $`U(J_{\varepsilon'})\cap U(J_\varepsilon)\mathsf B_o`$ is open in $`U(J_{\varepsilon'})`$. Moreover, for every function $`f:M_n(\mathbb C)\to\mathbb R`$ satisfying
```math
f(yb)=m(b)f(y)\qquad\text{for every }y\in\mathrm{GL}_n(\mathbb C)\text{ and }b\in \mathsf B_o,
```
one has
```math
\int_{U(J_{\varepsilon'})\cap U(J_\varepsilon)\mathsf B_o}^{-} f^+(g)\,d\mu_{J_{\varepsilon'}}(g)
\;\le\;
\int_{U(J_\varepsilon)\cap U(J_{\varepsilon'})\mathsf B_o}^{-} f^+(g)\,d\mu_{J_\varepsilon}(g).
```
Here $`f^+=\max(f,0)`$ is viewed as extended nonnegative real-valued. Each integral is the lower Lebesgue integral on the corresponding group of the function equal to $`f^+`$ on the indicated set and zero elsewhere. The quantifier over $`f`$ includes arbitrary functions satisfying the displayed identity.

## Proof

Write $`J=J_\varepsilon`$ and $`J'=J_{\varepsilon'}`$. First, every $`x\in U(J)\mathsf B_o`$ has a factorization $`x=gb`$ with $`g\in U(J)`$ and $`b\in \mathsf B_o`$ having strictly positive real diagonal entries. Indeed, start with $`x=g_0b_0`$. The determinant of $`b_0`$ is the product of its diagonal entries in the order induced by $`o`$, so each entry on the diagonal is nonzero. The diagonal matrix $`t`$ with entries $`|(b_0)_{ii}|/(b_0)_{ii}`$ belongs to $`U(J)`$, since each entry has modulus one. Set $`g=g_0t^{-1}`$ and $`b=tb_0`$. If $`gb=\widetilde g\widetilde b`$, put $`T=\widetilde g^{-1}g=\widetilde b b^{-1}`$. Both $`T`$ and $`T^{-1}=b\widetilde b^{-1}`$ are $`o`$-upper triangular. Since $`T\in U(J)`$ and $`J^2=I`$, we have $`T^{-1}=JT^*J`$, which is $`o`$-lower triangular because $`J`$ is diagonal. Injectivity of $`o`$ now forces $`T^{-1}`$, and hence $`T`$, to be diagonal. The diagonal equations in $`T^*JT=J`$ give $`|T_{ii}|=1`$. As $`T_{ii}=\widetilde b_{ii}/b_{ii}`$, positive real diagonal ratios force every $`T_{ii}=1`$. Thus $`T=I`$, so $`g=\widetilde g`$ and $`b=\widetilde b`$. Denote the factors by $`P(x)`$ and $`b(x)`$, respectively, and extend $`P`$ by the identity outside $`U(J)\mathsf B_o`$.

Let $`L=L_{\varepsilon,\mathbf 1,o}`$ be the real-linear [lower Lie part](../definitions/grh_lower_lie_part.md) for the all-ones sign vector $`\mathbf 1`$. Explicitly, if $`N(Z)`$ is the strictly lower triangular part in the order $`o`$, plus half the diagonal of $`Z`$, then $`L(Z)=N(Z)-JN(Z)^*J`$. The strictly lower entries of $`L(Z)`$ agree with those of $`Z`$, because conjugation by the diagonal matrix $`J`$ preserves the upper triangular support of $`N(Z)^*`$. Its $`i`$th diagonal entry is $`(Z_{ii}-\overline{Z_{ii}})/2`$. By [the lower Lie part lies in the unitary Lie algebra](grh_lower_lie_part_mem_unitary_lie.md) with second sign vector $`\mathbf 1`$ and diagonal coefficient $`1/2`$, we have $`L(Z)^*J+JL(Z)=0`$, so $`\exp(L(Z))\in U(J)`$ by the [matrix exponential](../definitions/grh_exp_u_2.md) into $`U(J)`$.

On the real vector space of complex matrices consider the smooth map
```math
H\longmapsto \exp(LH)\bigl(I+(\mathrm{id}-L)H\bigr).
```
It takes $`0`$ to $`I`$. Both factors equal $`I`$ at $`0`$, and the derivative of the exponential there is the identity, so the product rule gives derivative $`L+(\mathrm{id}-L)=\mathrm{id}`$. Since $`L`$ agrees with its argument on strictly lower entries, the second factor is $`o`$-upper triangular, and it is invertible near $`0`$ by continuity of its determinant. The real inverse function theorem gives a smooth local inverse $`\psi`$ with $`\psi(I)=0`$ and $`d\psi_I=\mathrm{id}`$ such that, for all $`z`$ in a neighborhood of $`I`$,
```math
z=\exp(L\psi(z))R(z),\qquad R(z)=I+(\mathrm{id}-L)\psi(z)\in \mathsf B_o.
```
The diagonal entries of $`R(z)`$ are real by the formula for the diagonal of $`L`$. Since $`\psi`$ is continuous at $`I`$ and $`R(I)=I`$, these entries are all strictly positive after shrinking the neighborhood, using finiteness of $`n`$.

Fix $`x_0=g_0b_0\in U(J)\mathsf B_o`$ with its normalized factors. The map $`A(x)=g_0^{-1}xb_0^{-1}`$ is continuous and takes $`x_0`$ to $`I`$. For all $`x`$ near $`x_0`$, the chart gives
```math
x=\bigl(g_0\exp(L\psi(A(x)))\bigr)\bigl(R(A(x))b_0\bigr).
```
The first factor belongs to $`U(J)`$. The second belongs to $`\mathsf B_o`$, and its diagonal consists of products of positive real entries, since the diagonal of a product of $`o`$-upper triangular matrices is the product of their diagonals. This proves that $`U(J)\mathsf B_o`$ is open in the ambient matrix space. Its preimage under the continuous matrix inclusion from $`U(J')`$ is therefore open. The uniqueness of normalized factors also identifies the first factor in the display with $`P(x)`$ near $`x_0`$. Differentiating this local formula using the derivatives of $`\psi`$ and the exponential at their base points gives
```math
dP_{x_0}(H)=g_0 L(g_0^{-1}H b_0^{-1}).
```

For the measure comparison, let $`C=C_{J'}`$ be the full Cayley chart and put $`E=\Omega_{J'}\cap C^{-1}(U(J')\cap U(J)\mathsf B_o)`$. Since $`J'`$ is a Hermitian involution, [parts 4 and 5 of the Cayley-chart facts](grh_compact_dual_haar_measure.md) give measurability of $`C`$ and continuity of $`p\mapsto B_{J'}(p)`$. The determinant is continuous, and $`C(p)=2B_{J'}(p)^{-1}-I`$ is smooth on $`\Omega_{J'}`$, where inversion is smooth. Thus $`E`$ is open and hence measurable. Define $`\Phi=P\circ C`$. If $`p,q\in E`$ have $`\Phi(p)=\Phi(q)`$, write $`C(p)=g b_p`$ and $`C(q)=g b_q`$ for the normalized factorizations with that common first factor. Then $`C(p)b_p^{-1}=C(q)b_q^{-1}`$. The inverses belong to $`\mathsf B_o`$, and their diagonal entries are positive real by the diagonal entries of the inverse of a Borel matrix. Applying the diagonal-ratio argument with $`J'`$ to the two factorizations of $`g`$ gives $`C(p)=C(q)`$. For either sign matrix $`K`$, the Cayley chart on $`\Omega_K`$ has smooth inverse
```math
Q_K(h)=\mathrm{sc}\bigl(2K(I-2(h+I)^{-1})\bigr),\qquad \det(h+I)\ne0,
```
where $`\mathrm{sc}`$ takes real skew-Hermitian coordinates. Indeed, $`h=C_K(p)`$ gives $`h+I=2B_K(p)^{-1}`$, recovering $`\mathrm{sk}(p)`$ inside the parentheses of $`\mathrm{sc}`$. Conversely, for $`h\in U(K)`$ with $`h+I`$ invertible, $`2K(h-I)(h+I)^{-1}`$ is skew-Hermitian, since multiplying the sum with its adjoint on the left by $`(h+I)^*`$ and on the right by $`h+I`$ gives $`4(h^*Kh-K)=0`$. Its Cayley denominator is $`2(h+I)^{-1}`$, so its coordinates map back to $`h`$. In particular $`C(p)=C(q)`$ gives $`p=q`$.

For a differentiable matrix-valued map $`F`$ into $`U(K)`$, write $`\mathrm{dlog}_K F_p=K F(p)^{-1}dF_p`$ for its logarithmic derivative; this agrees with $`F(p)^*K\,dF_p`$, since $`F(p)^*K=K F(p)^{-1}`$. Fix $`p\in E`$ and write $`y=C(p)=gb`$ with $`g=P(y)`$ and $`b=b(y)`$. For either sign matrix $`K`$, write $`B=B_K(p)`$ at a point of $`\Omega_K`$. Differentiating $`C_K=2B^{-1}-I`$ gives $`dC_K(v)=B^{-1}K^{-1}\mathrm{sk}(v)B^{-1}`$. Since $`B^*K=K(2I-B)`$ and $`C_K B=2I-B`$, we have $`B^*C_K^*K=KB`$. Hence
```math
\mathrm{dlog}_K C_{K,p}(v)=(B^{-1})^*\mathrm{sk}(v)B^{-1}.
```
For a real matrix direction $`v`$, set $`X=\mathrm{dlog}_{J'}C_p(v)`$. Since $`(J')^2=I`$, we have $`dC_p(v)=yJ'X`$. The chain rule and the formula for $`dP_y`$ give
```math
\mathrm{dlog}_J\Phi_p(v)=J L(bJ'Xb^{-1}).
```
By the skew-Hermitian property of the logarithmic derivative, $`X`$ is skew-Hermitian, so the reconstruction of a skew-Hermitian matrix from its real coordinates gives $`X=\mathrm{sk}(\mathrm{sc}X)`$, where $`\mathrm{sc}`$ is the [real coordinate map](../definitions/grh_skew_coords.md). Consequently the real coordinate map $`\mathrm{sc}\circ\mathrm{dlog}_J\Phi_p`$ is the composition of $`\mathrm{sc}\circ\mathrm{dlog}_{J'}C_p`$ with the real-linear map
```math
u\longmapsto\mathrm{sc}\bigl(J L(bJ'\mathrm{sk}(u)b^{-1})\bigr).
```
The absolute determinant of the latter map is $`m(b)`$ by [the absolute determinant of the lower Lie part after triangular conjugation](grh_abs_det_lower_lie_part.md). To compute the determinant of the former, take $`B=B_{J'}(p)`$ and a singular value decomposition of $`B^{-1}`$. Unitary congruences are orthogonal on skew-Hermitian matrices for the real Hilbert–Schmidt inner product. For the diagonal matrix of singular values $`s_i`$, congruence scales the imaginary diagonal coordinate $`i`$ by $`s_i^2`$ and the two real coordinates of each off-diagonal pair $`i,j`$ by $`s_i s_j`$. The absolute determinant is therefore $`(\prod_i s_i)^{2|n|}=|\det B|^{-2|n|}`$. As $`|\det J'|=1`$, this equals the [Cayley density](../definitions/grh_cayley_density.md) $`D_{J'}(p)`$. The same computation holds for $`J`$. Multiplicativity of the determinant therefore gives the absolute determinant $`W(p)=m(b(C(p)))D_{J'}(p)`$ for $`\mathrm{sc}\circ\mathrm{dlog}_J\Phi_p`$.

For $`s_t=e^{\mathrm i t}I`$, let $`E_t=\{p\in E:\det(s_t\Phi(p)+I)\ne0\}`$. The local factorization formula makes $`P`$ smooth on the orbit, so $`\Phi`$ is smooth on $`E`$ and $`E_t`$ is open. For fixed $`p`$, an excluded phase $`e^{\mathrm i t}`$ must be an eigenvalue of $`-\Phi(p)^{-1}`$. There are finitely many such phases, each with countably many real preimages. Fubini's theorem applied to the measurable exceptional set of pairs $`(p,t)`$ gives a $`t`$ for which $`E\setminus E_t`$ is Lebesgue-null. Fix this $`t`$ and write $`s=s_t`$.

On $`E_t`$ put $`q(p)=Q_J(s\Phi(p))`$. This is a smooth injection and $`C_J(q(p))=s\Phi(p)`$. Constant left translation preserves the logarithmic derivative because $`s^*Js=J`$. The chain rule and the two logarithmic Jacobians computed above thus give
```math
D_J(q(p))\,|\det_{\mathbb R}dq_p|=W(p).
```
Both weights are strictly positive on $`E_t`$, since the triangular factor and the Cayley denominators involved are invertible. The inverse function theorem and injectivity make $`q`$ a diffeomorphism onto an open subset of $`\Omega_J`$. For any extended nonnegative $`F`$ on $`U(J)`$, change variables from $`p`$ to $`u=q(p)`$. The integral of $`W(p)F(\Phi(p))/V_{|n|}`$ becomes the integral of $`D_J(u)F(s^{-1}C_J(u))/V_{|n|}`$ over $`q(E_t)`$. This equality holds for lower integrals because the diffeomorphism transports measurable minorants in both directions, and multiplication by a finite strictly positive measurable density does the same for the corresponding weighted integrands. Enlarging $`q(E_t)`$ to $`\Omega_J`$ gives the group integral of $`F(s^{-1}h)`$ by [parts 1 and 2 of the Cayley-chart facts](grh_compact_dual_haar_measure.md), using the smooth Cayley inverse on the open image and $`V_{|n|}>0`$. Since $`E_t`$ has full measure in $`E`$, the original lower integral is unchanged on restoring $`E`$. Left translation by $`s`$ is a Borel isomorphism preserving the [Haar measure for the Hermitian involution](grh_is_haar_measure_haar_u.md) $`J`$, so the group integral equals that of $`F`$. Thus
```math
\int_E^{-} \frac{W(p)}{V_{|n|}}F(\Phi(p))\,dp
\;\le\;
\int_{U(J)}^{-} F(h)\,d\mu_{J}(h).
```
The weights on $`E`$ are finite and nonnegative, so the real factors on the left are viewed as extended nonnegative reals.

Take $`F`$ to be $`f^+`$ on $`U(J)\cap U(J')\mathsf B_o`$ and zero elsewhere. For $`p\in E`$, write again $`y=C(p)=gb`$ with $`g=\Phi(p)`$. Since $`y\in U(J')`$ and $`b^{-1}\in \mathsf B_o`$, the identity $`g=yb^{-1}`$ gives $`g\in U(J')\mathsf B_o`$. Hence $`F(g)=f^+(g)`$. The equivariance of $`f`$ and the nonnegativity of $`m(b)`$ imply $`f^+(y)=m(b)f^+(g)`$. It follows that the integrand on $`E`$ in the last display is $`D_{J'}(p)f^+(C(p))/V_{|n|}`$. By the lower integral on a unitary group in Cayley coordinates applied to the indicator of $`U(J')\cap U(J)\mathsf B_o`$ times $`f^+`$, restricting the coordinate integral to the measurable set $`E`$ gives exactly the left-hand side of the asserted inequality. The group integral of $`F`$ is its right-hand side.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Character/SectorBound.lean#L50-L88)

```lean
/-- For o injective, B the o-upper-triangular group, G_ε = U(diag ε): G_ε' ∩ G_εB is open in
G_ε'. If real f satisfies f(yb) = |b^{2ρ}|²f(y) (y invertible, b ∈ B, 2ρ = `twoRho` of o),
then ∫ f⁺ over G_ε' ∩ G_εB is at most that over G_ε ∩ G_ε'B. -/
lemma isOpen_openOrbit_and_lintegral_le ε' : IsOpen {g : USign ε' | ↑g ∈ openOrbit ε o} ∧ ∀ f,
  (∀ (y : GL n ℂ) b, IsBorelMatrix o b → f (y * b) = ‖diagChar (twoRho o ⊤) b‖ ^ 2 * f y) → ∫⁻ g :
  USign ε', (openOrbit ε o).indicator (.ofReal ∘ f)
  g ≤ ∫⁻ g : USign ε, (openOrbit ε' o).indicator (.ofReal ∘ f) g := by
  have ⟨ψ, ⟨d, z⟩, H⟩ := exists_borel_chart 1 o (lowerLiePart ε 1 o) hasStrictFDerivAt_exp_zero
    (by simp [lowerLiePart, signMatrix]; grind)
  choose! Φ B P Q e i using (fun _ ⟨g, b, h, e⟩ ↦ let t := diagTorus ε fun i ↦ ⟨‖b i i‖ / b i i, by
    simp [Submonoid.unitSphere, h.diag_ne_zero ho]⟩; ⟨g * t⁻¹, t * b, .mul ⟨by simp [t, diagTorus],
    by simp⟩ h, by simp [t, diagTorus, h.diag_ne_zero ho], by simp [e, mul_assoc,
              h.2]⟩ : ∀ y ∈ openOrbit ε o, ∃ g : USign ε, ∃ b, IsBorelMatrix o b ∧
    (∀ i, 0 < b i i) ∧ g * b = y ∧ y * b⁻¹ = g)
  have E y h := have u := P y h; let A := ContinuousLinearMap.mulLeftRight ℝ _ (Φ y).1.1⁻¹ (B y)⁻¹
      have a : A y = 1 := (by simp_all [A, mul_assoc]); (Filter.eventually_and.1
        (((A.cont.tendsto' _ _ a).eventually (.and (.mp (by simp) H) (d.continuousAt.const_add 1
        (IsAccretive.setOf_mem_nhds (by simp [z, PosDef.one.isAccretive]))))).mono fun x ⟨⟨p, _, q⟩,
        k⟩ ↦ have r : x = (Φ y * expU ⟨_, lowerLiePart_mem_unitaryLie ..⟩).1.1 * _ :=
          (by simpa [mul_assoc, A, u.2] using congr(Φ y * $q * B y))
        (fun m ↦ And.intro m congr($((P x m).unitary_eq_of_mul_eq ho ε (p.mul u) ⟨(e x m).trans r,
          fun i ↦ by simpa [↓p.mul_apply_diag ho u, Q, h, m, lowerLiePart, lt_def, ← two_mul,
          signMatrix, mul_right_comm, ← Int.cast_mul] using
          k.diag_pos⟩).1.1)) ⟨_, _, p.mul u, r⟩)).imp_right (((a ▸ HasFDerivAt.comp 1 (by
      simpa [z] using hasFDerivAt_exp_zero) ((lowerLiePart ..).hasFDerivAt.comp _ d)).comp _
        A.hasFDerivAt).const_mul _).congr_of_eventuallyEq
  refine (fun O ↦ ⟨O, fun F hB ↦ have S := measurable_cayleyChart O.measurableSet; ?_⟩)
    (.preimage_of_continuous (isOpen_iff_mem_nhds.2 (E · · |>.1)))
  have ⟨t, h⟩ := (Haar.lintegral_chart_rotate_le (.refl ..) (.id _) (Φ :=
    (Φ <| cayleyChart (signMatrix ε') ·)) (S.inter (by measurability)) (fun _ ⟨p, u⟩ _ ⟨q, v⟩ _ ↦
    cayleyChart_injOn u v ((P _ p).inv.unitary_eq_of_mul_eq ho ε' (P _
    q).inv (by simp_all [IsBorelMatrix.inv_apply_diag ho]))) fun y ⟨p,
    q⟩ ↦ have ⟨c, j⟩ := abs_det_logDerivU_cayleyChart q; .imp_right (.trans · ((abs_mul ..).trans
      (congrArg₂ _ (abs_det_lowerLiePart ho ε (P _ p) (Q _ p) ε') j))) ?_).exists
  grw [lintegral_eq_cayleyChart, ← lintegral_mul_left_eq_self _ (circleScalar t)⁻¹, ← h,
    ← setLIntegral_indicator S]
  gcongr; exact Set.le_indicator_apply (fun p ↦ by simp_all [(openOrbit ε' o).indicator_of_mem ⟨_,
    _, (P _ p).inv, (i _ p).symm⟩, mul_left_comm, e _ p ▸ hB .., mul_assoc, ← mul_div]) (by aesop)
  have D := (E _ p).2.comp y c.hasFDerivAt
  use ⟨_, D⟩; erw [← map_mul, logDerivU, D.fderiv]; congr 2 with
  simp [conjTranspose_logDerivU c, ← congr($(i _ p)⁻¹), (P _ p).2, inv_mat]
  simp [logDerivU, ← mul_assoc, mem_U.1]
```
