---
type: lemma
title: "Unfolding orbital integrals for an adelic unitary group"
status: draft
source:
  kind: note
depends_on: [grh_integral_tsum_orbit, grh_rat_embed_injective, grh_frame_class_eq_iff, grh_gram_x_fin, grh_exists_smul_mul_vec_mem_lattice_ball, grh_le_prod_op_norm, grh_exists_smul_mem_base_lattice, grh_first_minimum_pos, grh_finrank_eq_two_mul_card_infinite_place, grh_adelic_cutoff_finite_volume_level, lib_adele_fundamental_domain_volume, grh_mat_rat_embed]
uses_definitions: [grh_rat_embed, grh_geometric_term, grh_orbital_integral, grh_frame_class, grh_space_quot_measure, grh_space_gamma, grh_space_move, grh_lattice_ball, grh_space_2, grh_subgroup_qms, grh_arch_coords, grh_first_minimum, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.orbitalIntegral_unfold"
  module: "Lib.LocalGL.TraceFormula.TraceComparison"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/TraceFormula/TraceComparison.lean"
  lines: "89-124"
  statement_hash: "a2b14324589e"
  proof_hash: "983f3bbb11ea"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`I`$ be a finite index set, put $`N=|I|`$, and let $`s:I\to\mathbb Z^\times`$. Write $`\mathbb A_E`$ and $`\mathbb A_{E,f}`$ for the adele ring and the finite adele ring of $`E`$. Let $`V=(J,x_V)`$ be a [space](../definitions/grh_space_2.md): a matrix $`J`$ over $`E`$ and a frame $`x_V\in\mathrm{GL}_I(\mathbb A_E)`$ such that $`x_V^*Jx_V`$, with $`J`$ embedded diagonally, is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places. Let $`x_{V,f}`$ be the finite component of $`x_V`$.

For a matrix $`D`$ over a ring with involution, write $`U(D)`$ for the group of invertible matrices $`u`$ satisfying $`u^*Du=D`$. Put $`H=U(J)(E)`$, let $`G_\infty=\prod_{w\mid\infty}U(\mathrm{diag}(s))(\mathbb C)`$ and $`G_f=U(1)(\mathbb A_{E,f})`$, and set $`G=G_\infty\times G_f`$. Write $`i:H\to G`$ for the [rational embedding](../definitions/grh_rat_embed.md) $`\gamma\mapsto x_V^{-1}\gamma x_V`$ and $`\Gamma_V=i(H)`$ for [its image](../definitions/grh_space_gamma.md). Let $`\mu_G`$ be the fixed Haar measure on $`G`$. For a subgroup $`S`$ occurring below, let $`q_S=\beta_S\mu_G`$ be the [cutoff-weighted measure](../definitions/grh_subgroup_qms.md) obtained by weighting $`\mu_G`$ by the chosen cutoff for counting measure on $`S`$. In particular, $`q_{\Gamma_V}`$ is the [cutoff-weighted measure for the adelic unitary quotient](../definitions/grh_space_quot_measure.md) $`\mu_V`$.

Let $`B\in\mathbb N`$ satisfy $`16[E:\mathbb Q](N+1)^3\le B`$. Let $`\Omega\subseteq G_f`$ be compact. Assume that for every $`a\in\Omega`$ there exists a finite place $`v`$ of $`E`$ such that the characteristic polynomial of the component $`a_v\in\mathrm{GL}_I(E_v)`$ is irreducible over the completion $`E_v`$. Let $`k:G_\infty\to\mathbb C`$ and assume $`I`$ is nonempty. For $`g\in G_\infty`$, set $`P(g)=\prod_{w\mid\infty}\|g_w\|_{\mathrm{op}}`$, where each operator norm is for the standard Euclidean norm on $`\mathbb C^I`$. Assume there is a real $`C`$ such that $`|k(g)|P(g)^B\le C`$ for every $`g\in G_\infty`$, and assume that $`k`$ is measurable.

For $`\gamma\in H`$ and $`x\in G`$, define
```math
F_\gamma(x)=k\bigl((x^{-1}i(\gamma)x)_\infty\bigr)\,\mathbf 1_\Omega\bigl((x^{-1}i(\gamma)x)_f\bigr),
```
which is the [geometric term](../definitions/grh_geometric_term.md) $`(k\otimes\mathbf 1_\Omega)(x^{-1}\gamma x)`$. Let $`\mathcal C`$ be the orbit space of the triples $`(uG_f,h,z)`$ in $`(\mathrm{GL}_I(\mathbb A_{E,f})/G_f)\times\mathrm{GL}_I(E)\times\mathbb C`$ under $`\mathrm{GL}_I(E)`$, acting by left multiplication on the coset through the diagonal finite-adelic embedding, by conjugation on $`h`$, and trivially on $`z`$. Let $`c_\gamma=[x_{V,f},\gamma]`$ be the [frame class](../definitions/grh_frame_class.md) of $`(x_{V,f}G_f,\gamma,0)`$. For $`c\in\mathcal C`$, the [orbital integral](../definitions/grh_orbital_integral.md) $`\mathrm{Orb}_V(c)=\mathrm{Orb}_V(c;k,\Omega)`$ is
```math
\mathrm{Orb}_V(c)=\sum_{\substack{\delta\in H\\c_\delta=c}}\int_G F_\delta(x)\,d\mu_V(x).
```
Here the sums are unordered sums, as in item 17 of the [total-function conventions](../definitions/grh_formalization_conventions.md).

For every $`\gamma\in H`$, put $`S_\gamma=i(C_H(\gamma))`$, where $`C_H(\gamma)`$ is the centralizer in $`H`$. Then $`F_\gamma(s'x)=F_\gamma(x)`$ for all $`s'\in S_\gamma`$ and $`x\in G`$, the function $`F_\gamma`$ is integrable with respect to $`q_{S_\gamma}`$, and
```math
\mathrm{Orb}_V(c_\gamma)=\int_G F_\gamma(x)\,dq_{S_\gamma}(x).
```
Moreover, the family $`(\mathrm{Orb}_V(c))_{c\in\mathcal C}`$ has unordered sum
```math
\int_G\left(\sum_{\gamma\in H}F_\gamma(x)\right)\,d\mu_V(x).
```

## Proof

The field $`E`$ is countable because it is finite-dimensional over $`\mathbb Q`$. The finite matrix index set then makes $`H`$ countable, since an invertible matrix is determined by its entries. Each $`F_\gamma`$ is measurable, using compactness of $`\Omega`$ and measurability of $`k`$. We first prove
```math
\int_G^-\sum_{\gamma\in H}|F_\gamma(x)|\,d\mu_V(x)<\infty,
```
where the integrand is a sum of nonnegative extended real numbers.

By [uniform denominator clearing for moved adelic lattices](grh_exists_smul_mul_vec_mem_lattice_ball.md), compactness supplies a common nonzero clearing multiplier $`b`$, with real value $`b\ge1`$. Fix $`x\in G`$ and write $`L_x`$ for the base lattice of the [moved space](../definitions/grh_space_move.md) $`V\cdot x=(J,x_Vx)`$ and $`a_x`$ for its [archimedean coordinate map](../definitions/grh_arch_coords.md) $`y\mapsto(x_{V\cdot x}^{-1}y)_\infty`$, an additive map to $`W=\mathbb C^{\{w\mid\infty\}\times I}`$ with its Euclidean norm. Write $`m`$ for the infimum of the lengths $`\|a_x(y)\|`$ of the nonzero vectors $`y\in L_x`$. This set of lengths is nonempty. Indeed, [the fact that a nonzero multiple of any vector lies in the base lattice](grh_exists_smul_mem_base_lattice.md), applied to the all-ones vector of $`E^I`$ in the moved space gives a nonzero multiple in $`L_x`$, because $`I`$ is nonempty. The lengths are bounded below by zero. By definition, the [first minimum capped at one](../definitions/grh_first_minimum.md) of the moved space is $`\lambda_{V\cdot x}=\min(1,m)`$. Its [positivity](grh_first_minimum_pos.md) gives $`m>0`$. Choose a nonzero $`y\in L_x`$ with $`\|a_x(y)\|<2m`$, using the defining property of the infimum.

Define $`g_\gamma=x^{-1}i(\gamma)x`$, $`Z_x=\{\gamma\in H:(g_\gamma)_f\in\Omega\}`$, and $`P_\gamma=P((g_\gamma)_\infty)`$. By the [bounds for the product of archimedean operator norms](grh_le_prod_op_norm.md), $`P_\gamma\ge1`$ and every archimedean component of $`g_\gamma`$ has operator norm at most $`P_\gamma`$. For $`\gamma\in Z_x`$, the clearing-multiplier lemma applied with both moving arguments equal to $`x`$ says that, for every $`z\in L_x`$, the vector $`b\gamma z`$ is in $`L_x`$ and has length at most $`bP_\gamma\|a_x(z)\|`$. Starting with $`y`$ and applying this estimate inductively shows that for every $`j\ge0`$
```math
v_{\gamma,j}=b^j\gamma^j y\in L_x,\qquad \|a_x(v_{\gamma,j})\|\le (bP_\gamma)^j\,2m.
```
In the vector formula the multiplier acts as a scalar in $`E`$. Give $`W^{N+1}`$ the maximum of the coordinate norms, and put $`f(\gamma)=(a_x(v_{\gamma,j}))_{0\le j\le N}`$. Since $`bP_\gamma\ge1`$, the displayed estimate gives $`\|f(\gamma)\|\le R P_\gamma^N`$ with $`R=2mb^N`$.

For distinct $`\gamma,\delta\in Z_x`$, some $`v_{\gamma,j}`$ and $`v_{\delta,j}`$ differ for $`0\le j\le N`$. Otherwise, since $`b\ge 1`$ is nonzero in $`E`$, cancellation of $`b^j`$ would give $`\gamma^j y=\delta^j y`$ for all $`0\le j\le N`$. Because $`(g_\gamma)_f\in\Omega`$, the local hypothesis on $`\Omega`$ supplies a finite place $`v`$ of $`E`$ at which the characteristic polynomial of $`((g_\gamma)_f)_v`$ is irreducible over $`E_v`$. Since $`((g_\gamma)_f)_v`$ is conjugate in $`\mathrm{GL}_I(E_v)`$ to the image of $`\gamma`$ under $`E\hookrightarrow E_v`$, its characteristic polynomial is the image in $`E_v[T]`$ of the monic characteristic polynomial $`p\in E[T]`$ of $`\gamma`$; because embedding $`E\hookrightarrow E_v`$ preserves degrees of nonzero polynomials, $`p`$ is irreducible over $`E`$. If the $`N`$ iterates $`y,\gamma y,\dots,\gamma^{N-1}y`$ were linearly dependent over $`E`$, there would be a nonzero polynomial $`q\in E[T]`$ of degree less than $`N=\deg p`$ with $`q(\gamma)y=0`$. Then $`p`$ could not divide $`q`$, so by irreducibility of $`p`$ the polynomials $`p`$ and $`q`$ would be coprime in $`E[T]`$. Bézout's identity $`up+vq=1`$ together with the Cayley–Hamilton theorem ($`p(\gamma)=0`$) would then show that $`v(\gamma)q(\gamma)`$ is the identity matrix, making $`q(\gamma)`$ invertible and forcing $`y=0`$, contradicting $`y\ne 0`$. Hence $`y,\gamma y,\dots,\gamma^{N-1}y`$ are linearly independent over $`E`$, and since $`\dim_E E^I=N`$ they form a basis of $`E^I`$. For every $`0\le j< N`$, agreement of the iterates at exponents $`j`$ and $`j+1\le N`$ yields $`\gamma(\gamma^j y)=\gamma^{j+1}y=\delta^{j+1}y=\delta(\delta^j y)=\delta(\gamma^j y)`$. Therefore the $`E`$-linear maps defined by $`\gamma`$ and $`\delta`$ agree on a basis of $`E^I`$, giving equality of the two rational matrices and hence $`\gamma=\delta`$, a contradiction. For a coordinate where they differ, $`v_{\gamma,j}-v_{\delta,j}`$ is a nonzero lattice vector. Since $`a_x`$ is additive, its length is the norm of the difference in that coordinate, and by definition this is at least $`m`$. Therefore $`\|f(\gamma)-f(\delta)\|\ge m`$.

Put $`d=[E:\mathbb Q]`$. Since $`E`$ is totally complex, its [degree is twice its number of infinite places](grh_finrank_eq_two_mul_card_infinite_place.md). Thus $`W`$ has real dimension $`dN`$, and $`W^{N+1}`$ has real dimension $`D=dN(N+1)>0`$. Put $`u_\gamma=P_\gamma^N\ge1`$ and $`A=2D`$. For $`t\ge1`$, let $`N_x(t)`$ count the $`\gamma\in Z_x`$ with $`u_\gamma\le t`$. The open balls of radius $`m/2`$ about their images under $`f`$ are disjoint by separation and lie in the ball about zero of radius $`Rt+m/2`$. Comparing their volumes, which scale as the $`D`$th power of the radius, gives
```math
N_x(t)\le (1+2Rt/m)^D\le (1+2R/m)^D t^D.
```
For any finite $`T\subseteq Z_x`$, write each $`u_\gamma^{-A}`$ as $`\int_{u_\gamma}^\infty A t^{-A-1}\,dt`$. Summing these integrals over $`T`$ gives
```math
\sum_{\gamma\in T}u_\gamma^{-A}
\le \int_1^\infty A t^{-A-1}N_x(t)\,dt
\le (1+2R/m)^D\frac{A}{A-D}.
```
Since $`A/(A-D)=2`$, the nonnegative finite subsums are uniformly bounded. Taking their supremum gives summability and
```math
\sum_{\gamma\in Z_x}P_\gamma^{-NA}\le 2(1+2R/m)^D=2(1+4b^N)^D.
```
The decay hypothesis and $`P_\gamma\ge1`$ give $`|k((g_\gamma)_\infty)|\le |C|P_\gamma^{-B}`$. Also $`NA=2dN^2(N+1)\le16d(N+1)^3\le B`$. Thus on $`Z_x`$ we have $`|F_\gamma(x)|\le |C|P_\gamma^{-NA}`$, and off $`Z_x`$ the indicator makes $`F_\gamma(x)`$ zero. Consequently the sum of the absolute values is bounded at every $`x`$ by $`2|C|(1+4b^N)^D`$. This bound is independent of $`x`$. By [finite mass of the adelic quotient measure, part 5](grh_adelic_cutoff_finite_volume_level.md), applied to the given CM type, finite index set and pointed Hermitian space $`V`$, the cutoff-weighted measure $`\mu_V=q_{\Gamma_V}`$ has finite total mass. Integrating the constant bound against this measure gives the asserted finite lower integral.

Now let $`H`$ act on itself by conjugation. For $`h,\gamma\in H`$ and $`x\in G`$, the homomorphism property of $`i`$ gives
```math
(i(h)x)^{-1}i(h\gamma h^{-1})(i(h)x)=x^{-1}i(\gamma)x.
```
Hence $`F_{h\gamma h^{-1}}(i(h)x)=F_\gamma(x)`$. The stabilizer of $`\gamma`$ for conjugation is $`C_H(\gamma)`$, with image $`S_\gamma`$. The fiber of $`c_\gamma`$ is exactly this conjugation orbit of $`\gamma`$. In fact, by the [criterion for equality of frame classes](grh_frame_class_eq_iff.md), $`c_\delta=c_\gamma`$ holds precisely when some $`z\in\mathrm{GL}_I(E)`$ satisfies both $`x_{V,f}^{-1}z_f x_{V,f}\in G_f`$ and $`z\delta z^{-1}=\gamma`$, where $`z_f`$ is the image of $`z`$ under the diagonal embedding into $`\mathrm{GL}_I(\mathbb A_{E,f})`$. Since [the finite adelic Gram matrix is the identity](grh_gram_x_fin.md), unitary membership is equivalent to equality of Gram matrices, so the first condition is equivalent to $`z^*Jz=J`$. Thus such a $`z`$ is precisely a conjugating element of $`H`$.

Apply [the unfolding of an orbit sum over the image of a stabilizer](grh_integral_tsum_orbit.md) to this action and the family $`(F_\gamma)`$. The embedding $`i`$ is [injective](grh_rat_embed_injective.md) and has range $`\Gamma_V`$. Since $`E`$ is a number field, its [diagonal image in the adeles is discrete](../library/tate_fourier_analysis/assets/lib_adele_fundamental_domain_volume.md). The entrywise image of $`M_I(E)`$ is therefore discrete, being a finite product of such images. By the [matrix formula for the rational unitary embedding](grh_mat_rat_embed.md), conjugation by $`x_V`$ sends $`i(\gamma)`$ to the diagonal adelic matrix of $`\gamma`$. This gives a continuous injection from $`\Gamma_V`$ into that discrete matrix space, so $`\Gamma_V`$ is discrete. The adelic group has the required locally compact, Hausdorff, second-countable group topology with its Borel measurable structure, and $`\mu_G`$ is a Haar measure. The measurability, equivariance, stabilizer, and orbit conditions were verified above. Using the finite lower integral, the lemma gives $`S_\gamma`$-left invariance and $`q_{S_\gamma}`$-integrability, and identifies the sum of the $`\mu_V`$-integrals over the orbit with the $`q_{S_\gamma}`$-integral of $`F_\gamma`$. The fiber description makes that orbit sum exactly $`\mathrm{Orb}_V(c_\gamma)`$.

Finally, summation of integrals of a family with integrable absolute sum applies to the same finite lower integral and the measurable complex-valued family. It gives the unordered sum of the individual $`\mu_V`$-integrals as the $`\mu_V`$-integral of the pointwise sum. The integrals can be grouped by the map $`\gamma\mapsto c_\gamma`$, summing first over each fiber. Equivalently, absolute summability for this grouping follows by bounding the sum of the absolute values of the individual integrals by the finite lower integral above. Each fiber sum is $`\mathrm{Orb}_V(c)`$, including the empty fibers, whose sums are zero. This gives the claimed unordered sum over $`\mathcal C`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/TraceFormula/TraceComparison.lean#L89-L124)

```lean
/-- Unfolding: B ≥ 16[E:ℚ](n+1)³, Ω compact, each point with irreducible characteristic polynomial
at some finite place, k measurable, |k(g)|(∏‖g_w‖)^B bounded. Then `Space.geometricTerm` of γ is
integrable over Γ_γ\G (Γ_γ the centraliser) with integral `Space.orbitalIntegral` of γ's class;
these sum to ∫_{Γ\G} ∑_γ `Space.geometricTerm` of γ. -/
lemma orbitalIntegral_unfold [Nonempty n] (j : ∃ C, ∀ g, ‖k g‖ * (∏ w, ‖(g w).1.1‖) ^ B ≤ C) (hm :
  Measurable k := by fun_prop) :
  (∀ γ, let S := (centralizer {γ}).map V.ratEmbed; let F := V.geometricTerm k Ω γ; S.FixesLeft F ∧
      Integrable F S.qms ∧ V.orbitalIntegral k Ω (frameClass (V.xFin, γ)) = S.qms[F]) ∧
  HasSum (V.orbitalIntegral k Ω) V.quotMeasure[(∑' γ, V.geometricTerm k Ω γ ·)] := by
  have : Countable (GL n E) := Units.val_injective.countable
  suffices _ from ⟨fun p ↦ (integral_tsum_orbit (i := V.ratEmbed.comp ofConjAct.toMonoidHom) (Γ :=
    V.Γ) V.ratEmbed_injective rfl (by fun_prop) (by simp [geometricTerm, ConjAct.smul_def,
    mul_assoc]) (congrArg _ (stabilizer_eq_centralizer _)) fun _ ↦ frameClass_eq_iff.trans
    (by simp [↓V.mem_U_one_iff_gram_eq gram_xFin, Subtype.ext_iff, mem_U, isConj_iff])).imp_right
    (· (.inl this) |>.imp_right (·.2)), (hasSum_integral_of_lintegral this).tsum_fiberwise _⟩
  rcases j, V.exists_smul_mulVec_mem_latticeBall hΩ with ⟨⟨C, hC⟩, c, hc, H⟩
  refine' (lintegral_mono fun x ↦ _).trans_lt (lintegral_const_lt_top ofReal_ne_top)
  have l := (V.move x).firstMinimum_pos.trans_le ((csInf_insert ?bdd ?ne).trans_le inf_le_right)
  let ⟨_, ⟨y, ⟨hy, y0⟩, rfl⟩, e⟩ := exists_lt_of_csInf_lt ?ne (lt_two_mul_self l)
  let g γ := x⁻¹ * V.ratEmbed γ * x
  let Z := {γ | (g γ).2 ∈ Ω}
  have o (γ : Z) := le_prod_opNorm (g γ).1
  have p (a : Z) j : (c : E) ^ j • a.1.1.1 ^ j *ᵥ y ∈ latticeBall _ ((c * _) ^ j * _) := j.rec
    (by simpa using ⟨hy, e.le⟩) fun j i ↦ by simpa [pow_succ', mul_smul]
    using (@H _ x x _ a.2 (o a).2 _ i.1).imp_right (·.trans (by grw [i.2, ← mul_assoc]))
  have b := tsum_le_of_separated l (R := c ^ _ * (2 * _)) (by positivity) (fun a b ↦ Not.imp_symm
    fun l ↦ ?_) (one_le_pow₀ <| o · |>.1) (fun a ↦ (pi_norm_le_iff_of_nonempty _).2 fun j : Fin
    (card n + 1) ↦ (p a j).2.trans (by grw [j.is_le, mul_pow, mul_right_comm]; bound [o a,
    hc.bot_lt])) (lt_two_mul_self (mod_cast finrank_pos)) (c := 2) (by grind)
  simp [mul_div_assoc, l.ne', finrank_eq_two_mul_card_infinitePlace, ← ofReal_norm] at b hB ⊢
  grw [← tsum_subtype_eq_of_support_subset (s := Z) fun _ ↦ by simp_all [geometricTerm, Z, g],
    ENNReal.tsum_le_tsum fun γ ↦ ofReal_mono ?_, ← ofReal_tsum_of_nonneg
    (fun _ ↦ by positivity) (b.1.mul_left |C|), tsum_mul_left, b.2]
  erw [geometricTerm, Ω.indicator_of_mem γ.2, mul_one, rpow_neg_eq_inv_rpow]
  norm_cast; grw [inv_pow, le_mul_inv_iff₀, ← pow_mul, (by lia : _ * _ ≤ B), hC] <;> bound [o γ]
  ext : 3; exact eq_of_pow_mulVec_eq (V.irreducible_charpoly_of_local hi a.2) y0 fun j i ↦ by_contra
    fun _ ↦ l (csInf_le_of_le ?bdd ⟨_, ⟨sub_mem (p a j).1 (p b j).1, by simpa [hc]⟩, by simp⟩
    (norm_le_pi_norm _ ⟨j, by lia⟩))
  exacts [⟨0, by aesop_cat⟩,
    have ⟨_, a, b⟩ := exists_smul_mem_baseLattice 1; .image _ ⟨_, b, by simpa [funext_iff]⟩]
```
