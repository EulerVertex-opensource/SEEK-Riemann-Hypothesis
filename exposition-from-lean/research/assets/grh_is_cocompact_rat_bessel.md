---
type: lemma
title: "Cocompactness of the rational points in the adelic Bessel subgroup"
status: draft
source:
  kind: note
depends_on: [lib_adelic_compactness_criterion, grh_exists_bessel_group_proj, grh_mem_agree_with_one_on, grh_mem_bessel_group_iff, grh_mem_unipotent]
uses_definitions: [grh_rat_bessel, grh_bessel_group, grh_std_space_2, grh_grade_of, grh_rat_coord_matrix, grh_rat_embed, grh_agree_with_one_on]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "Grading.isCocompact_ratBessel"
  module: "Lib.Weil.Periods.BesselIntegral"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/BesselIntegral.lean"
  lines: "64-84"
  statement_hash: "c3f0d2b20861"
  proof_hash: "3b1acc4ff00b"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Write $`\mathbb A_E`$ for its adele ring and $`\bar z`$ for CM conjugation. Let $`\iota`$ and $`X`$ be finite index sets, $`s\in\mathbb N`$, $`\varepsilon:\iota\to\mathbb Z^\times`$, and $`N\in E`$. Let $`V=(J,x)`$ consist of a matrix $`J`$ over $`E`$ indexed by $`\iota`$ and an element $`x\in\mathrm{GL}_\iota(\mathbb A_E)`$ such that $`x^*J_{\mathbb A}x`$ is the diagonal form with signs $`\varepsilon`$ at every infinite place and the identity at the finite places. Here $`J_{\mathbb A}`$ is obtained by applying the diagonal embedding to the entries of $`J`$, and $`*`$ denotes conjugate transpose.

Let $`Y`$ be a grading of $`V`$ with parameters $`N,X,s`$. Its data are a bijection $`X\sqcup\{0,\ldots,s-1\}\simeq\iota`$, the conditions $`N\ne0`$ and $`\bar N=N`$, and an element $`c\in E`$ with $`c\ne0`$ and $`\bar c=c`$. In this indexing, $`J`$ is the identity on $`X`$, has zero mixed blocks, and has string entry $`(a,b)`$ equal to $`1`$ if $`a+b+1=s`$ and $`a\ne b`$, to $`-N`$ if $`a+b+1=s`$ and $`a=b`$, and to $`0`$ otherwise. Write $`d=\mathrm{gr}_Y`$ for the integer [grade](../definitions/grh_grade_of.md), which is $`0`$ on $`X`$ and $`s-1-2a`$ at string index $`a`$.

Let $`G`$ be the product of the complex unitary groups of $`\mathrm{diag}(\varepsilon)`$ over the infinite places and the finite adelic unitary group of the identity form, with its product topology. Write $`M_V(g)=xgx^{-1}`$ for the [matrix](../definitions/grh_rat_coord_matrix.md) of $`g\in G`$ in rational coordinates. The adelic [Bessel subgroup](../definitions/grh_bessel_group.md) $`B_Y`$ consists of the $`g\in G`$ such that $`M_V(g)_{ik}=I_{ik}`$ whenever $`d(i)\le d(k)`$ and at least one of $`i,k`$ is a string index. Let $`\Gamma_V`$ be the image of $`\{\beta\in\mathrm{GL}_\iota(E):\beta^*J\beta=J\}`$ under $`\beta\mapsto x^{-1}\beta_{\mathbb A}x`$. Then there is a compact set $`C\subseteq B_Y`$, in the subspace topology, such that for every $`g\in B_Y`$ there is a $`\gamma`$ in the [rational Bessel subgroup](../definitions/grh_rat_bessel.md) $`B_Y(E)=\Gamma_V\cap B_Y`$ with $`\gamma g\in C`$.

## Proof

Let $`F\subset E`$ be the maximal totally real subfield, so that $`\mathbb A_E=E\otimes_F\mathbb A_F`$. The matrix $`J`$ is Hermitian ($`J^*=J`$, since $`\bar N=N`$), so $`\mathbf U=\mathbf U(J)`$, $`\mathbf U(R)=\{h\in\mathrm{GL}_\iota(E\otimes_FR):h^*Jh=J\}`$, is a connected reductive group over $`F`$. Its adelic points are $`\mathbf U(\mathbb A_F)=\{h\in\mathrm{GL}_\iota(\mathbb A_E):h^*J_{\mathbb A}h=J_{\mathbb A}\}`$.

**Step 1: transport to rational coordinates.** Since $`x^*J_{\mathbb A}x`$ is the standard form, the map $`M_V\colon g\mapsto xgx^{-1}`$ ([matrix in rational coordinates](../definitions/grh_rat_coord_matrix.md)) is an isomorphism of topological groups from $`G`$ onto $`\mathbf U(\mathbb A_F)`$, with inverse $`h\mapsto x^{-1}hx`$. On both sides the topology is the matrix topology; for unitary groups it agrees with the adelic topology, because $`h^{-1}=J^{-1}h^*J`$ depends continuously on $`h`$. Write $`d=\mathrm{gr}_Y`$, and define the relation $`r`$ on $`\iota`$ by $`r(i,j)\iff t(j)\le d(j)\text{ and }d(i)\le d(j)`$, where $`t`$ is as in the definition of the [Bessel subgroup](../definitions/grh_bessel_group.md) ($`t(j)=0`$ for a string index and $`t(j)=1`$ for $`j`$ coming from $`X`$). For all $`i,k,j\in\iota`$, if $`r(i,j)`$ holds, then either $`r(i,k)`$ or $`r(k,j)`$ holds: indeed, $`r(i,j)`$ implies $`d(j)\ge t(j)\ge 0`$ and $`d(i)\le d(j)`$; if $`d(k)\le d(j)`$ then $`r(k,j)`$ holds, while if $`d(k)>d(j)\ge 0`$ then $`k`$ cannot come from $`X`$ (since $`d`$ vanishes on the $`X`$-summand), so $`k`$ is a string index with $`t(k)=0< d(k)`$ and $`d(i)\le d(j)< d(k)`$, whence $`r(i,k)`$ holds. Therefore, for every commutative $`F`$-algebra $`R`$, the [subgroup of invertible matrices agreeing with the identity](../definitions/grh_agree_with_one_on.md) on $`r`$ over the commutative ring $`E\otimes_F R`$ is, by its [membership criterion](grh_mem_agree_with_one_on.md), the subgroup $`\mathrm{GL}_\iota(E\otimes_F R)_r=\{h\in\mathrm{GL}_\iota(E\otimes_F R):\forall i,j\in\iota,\; r(i,j)\Rightarrow h_{ij}=\delta_{ij}\}`$. Intersecting with $`\mathbf U(R)`$ defines a functorial subgroup $`\mathbf B(R)=\mathbf U(R)\cap\mathrm{GL}_\iota(E\otimes_F R)_r`$ for every commutative $`F`$-algebra $`R`$. Choosing an $`F`$-basis of $`E`$, each condition $`h_{ij}=\delta_{ij}`$ expands into $`[E:F]`$ linear equations over $`F`$ in the coordinates of $`h_{ij}`$, so $`\mathbf B\subseteq\mathbf U`$ is a closed $`F`$-subgroup. By the definition of the [Bessel subgroup](../definitions/grh_bessel_group.md) and $`\mathbb A_E=E\otimes_F\mathbb A_F`$, we have $`M_V(B_Y)=\mathbf B(\mathbb A_F)`$; by the [matrix-entry criterion for membership in the Bessel subgroup](grh_mem_bessel_group_iff.md), this identifies $`\mathbf B(\mathbb A_F)`$ with the image under $`M_V`$ of the elements $`g\in G`$ satisfying the entry criterion in the statement ($`M_V(g)_{ik}=I_{ik}`$ whenever $`d(i)\le d(k)`$ and at least one of $`i,k`$ is a string index). Since $`M_V(x^{-1}\beta_{\mathbb A}x)=\beta_{\mathbb A}`$ and the diagonal map $`E\hookrightarrow\mathbb A_E`$ is injective, also $`M_V(\Gamma_V\cap B_Y)=\mathbf B(F)`$ (identifying $`\mathbf B(F)`$ with its diagonal image in $`\mathbf B(\mathbb A_F)`$), where $`\Gamma_V\cap B_Y`$ is the [rational Bessel subgroup](../definitions/grh_rat_bessel.md).

**Step 2: structure of $`\mathbf B`$.** Let $`F_{\ge k}`$ be the span of the basis vectors of grade at least $`k`$. For $`k\ge1`$ it is spanned by string vectors, since $`X`$ has grade $`0`$. The Gram matrix pairs grade $`d`$ only with grade $`-d`$, so $`F_{\ge1}`$ is isotropic with orthogonal complement $`F_{\ge0}`$. An element of $`\mathbf B`$ fixes every string basis vector of nonnegative grade modulo vectors of strictly higher grade. Hence it preserves the flag $`F_{\ge k}`$ ($`k\ge1`$) and $`F_{\ge0}=F_{\ge1}^\perp`$, and acts trivially on $`F_{\ge k}/F_{\ge k+1}`$ for $`k\ge1`$, hence by duality on the graded pieces of negative grade. On $`F_{\ge0}/F_{\ge1}`$, which is spanned by $`X`$ and, when $`s`$ is odd, the middle string vector of grade $`0`$, it acts by an isometry of the induced form that fixes the middle string vector. It therefore acts by an element of $`\mathbf U(I_X)`$, the unitary group of the identity form on $`X`$. This gives a homomorphism $`\mathbf B\to\mathbf U(I_X)`$. Its kernel $`\mathbf N`$ acts trivially on every graded piece of the flag, so it is unipotent. The block embedding of $`\mathbf U(I_X)`$ (acting on the coordinates in $`X`$, identity elsewhere) lands in $`\mathbf B`$ and splits the homomorphism. Thus $`\mathbf B=\mathbf N\rtimes\mathbf U(I_X)`$ is connected, and $`\mathbf N=R_u(\mathbf B)`$, because $`\mathbf U(I_X)`$ is reductive.

**Step 3: the criterion.** The identity form is positive definite at every infinite place, so $`\mathbf U(I_X)`$ is $`F`$-anisotropic. In particular $`\mathbf U(I_X)(F)`$ has no unipotent element other than $`1`$: such an element is unitary for a definite form at a complex embedding, hence diagonalizable, hence trivial. So every unipotent element of $`\mathbf B(F)`$ maps to $`1`$ and lies in $`\mathbf N=R_u(\mathbf B)`$. An $`F`$-rational character of $`\mathbf B`$ is trivial on $`\mathbf N`$. If $`X=\varnothing`$, then $`\mathbf U(I_X)`$ is the trivial group, so its restriction to $`\mathbf U(I_X)`$ is trivial; if $`X\neq\varnothing`$, its restriction to $`\mathbf U(I_X)`$ is trivial on the derived group $`\mathbf{SU}(I_X)=\ker(\det)`$ and therefore factors through $`\det`$ onto the $`F`$-anisotropic norm-one torus $`\{z:z\bar z=1\}`$, which has no nontrivial $`F`$-rational characters. So every $`F`$-rational character of $`\mathbf B`$ is trivial, and $`\mathbf B(\mathbb A_F)^1=\mathbf B(\mathbb A_F)`$. The [compactness criterion for adelic quotients](../library/borel_finiteness_properties/assets/lib_adelic_compactness_criterion.md) shows that $`\mathbf B(F)\backslash\mathbf B(\mathbb A_F)`$ is compact. By Step 1, $`(\Gamma_V\cap B_Y)\backslash B_Y`$ is compact.

**Step 4: a compact set of representatives.** The group $`B_Y`$ is closed in the locally compact group $`G`$, hence locally compact. The quotient map $`q\colon B_Y\to(\Gamma_V\cap B_Y)\backslash B_Y`$ is open. Choose a compact neighbourhood $`K_g`$ of each $`g\in B_Y`$. The open sets $`q(\mathrm{int}K_g)`$ cover the compact quotient, so finitely many $`q(\mathrm{int}K_{g_1}),\dots,q(\mathrm{int}K_{g_r})`$ suffice. Put $`C=K_{g_1}\cup\dots\cup K_{g_r}`$, a compact subset of $`B_Y`$. For $`g\in B_Y`$ choose $`i`$ with $`q(g)\in q(K_{g_i})`$. Then $`\gamma g\in K_{g_i}\subseteq C`$ for some $`\gamma\in\Gamma_V\cap B_Y=B_Y(E)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/BesselIntegral.lean#L64-L84)

```lean
/-- The rational points are cocompact in the adelic Bessel subgroup B of Y: there is a compact C
⊆ B such that every g ∈ B has a rational γ ∈ B with γg ∈ C. -/
lemma isCocompact_ratBessel : (Y.ratBessel.subgroupOf Y.besselGroup).Cocpt := by
  choose A hA q hq using by simpa [ratAdeles, AddSubgroup.Cocpt, -Prod.forall] using
    IsCovolOneLattice.exists_compact_cover (ratAdeles E)
  choose D hD δ hδ hd using (stdSpace E X).exists_isCompact_of_definite
  obtain ⟨⟨p, _, u, x⟩, _, K, H⟩ := Y.exists_besselGroup_proj, V.exists_isCompact_of_bounded_frame
    ((hA.insert 1).insert 0).matrix (unitriangular (-Y.gradeOf ·) E)
  refine ⟨_, (K.mul (hD.image_auto Y.inclX)).preimage_val, fun g ↦ ?_⟩
  have s := Y.inclX_mem_ratBessel (hδ (p g))
  have hn := Y.mem_unipotent.1 (inv_mem (u (⟨_, s.2⟩ * g))); set n := V.ratCoordMatrix _
  have a i k := WellFounded.fix_eq (@Finite.to_wellFoundedLT _ _ (.lift Y.gradeOf)) (fun i γ ↦
    ite (-Y.gradeOf k ≤ -Y.gradeOf i) (diagonal 1 i k) (q (∑ l,
    (n - 1) i l * dite (Y.gradeOf l < _) ((↑) ∘ γ l) fun _ ↦ 0))) i
  have t i k h := a i k ▸ ite_eq_left h
  have ⟨x, e⟩ := (isUnit_iff_isUnit_det _).2 (det_eq_one_of_unitriangular t ▸ isUnit_one)
  have ⟨β, b, c⟩ := H _ ⟨x, mem_agreeWithOneOn.2 (e ▸ t)⟩ (fun i ↦ by
    clear_value n; clear * - a hn hq e; simp at hn
    simp +contextual [↓← congrFun₂ e, ite_eq_left_iff.2, sub_mul, mul_apply, *, -e] at a ⊢
    grind [sum_eq_single i] : n * _ ∈ _)
  have m := Y.ratBessel.mul_mem ⟨⟨β, rfl⟩, by clear * - c; simp_all [mem_besselGroup_iff, ratEmbed,
    U.map, ratCoordMatrix]⟩ s
  exact ⟨⟨_, m.2⟩, m, _, b, _, ⟨_, hd (p g), rfl⟩, by simp [*]⟩
```
