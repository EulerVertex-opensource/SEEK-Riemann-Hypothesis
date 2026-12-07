---
type: lemma
title: "The Mackey formula for block averaging of a Hall product"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_hall, grh_block_average, grh_fin_mean]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Hall.blockAverage_mul"
  module: "Lib.LocalGL.Green.MackeyFormula"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Green/MackeyFormula.lean"
  lines: "260-292"
  statement_hash: "33523d3f1359"
  proof_hash: "e8a6d359b72e"
---

## Statement

Let $`k`$ be a finite field and let $`V`$ and $`W`$ be finite-dimensional $`k`$-vector spaces. Let $`\mathrm{Hall}(k)`$ be the [space of complex-valued functions](../definitions/grh_hall.md) on similarity classes of square matrices over $`k`$ of all sizes, including size zero. Write $`[g]`$ for the similarity class of an endomorphism $`g`$ of a finite-dimensional $`k`$-vector space $`E`$. For a $`g`$-invariant subspace $`D\subseteq E`$, write $`g|_D`$ for the restriction and $`\bar g_{E/D}`$ for the induced endomorphism of $`E/D`$. The Hall product is

```math
(P*Q)([g])=\sum_{D\subseteq E,\ gD\subseteq D}P([g|_D])Q([\bar g_{E/D}]).
```

For $`a\in\mathrm{End}_k(V)`$, $`b\in\mathrm{End}_k(W)`$, and $`x\in\mathrm{Hom}_k(W,V)`$, let $`T_{a,b,x}=\begin{pmatrix}b&0\\x&a\end{pmatrix}`$ be the block triangular endomorphism of $`W\times V`$ given by $`T_{a,b,x}(w,v)=(bw,xw+av)`$. The [block average](../definitions/grh_block_average.md) $`\mathrm{Av}P`$ is given by

```math
\mathrm{Av}P([a],[b])=\frac{1}{|\mathrm{Hom}_k(W,V)|}\sum_{x\in\mathrm{Hom}_k(W,V)}P([T_{a,b,x}]).
```

For every $`F,H\in\mathrm{Hall}(k)`$ and every $`a\in\mathrm{End}_k(V)`$ and $`b\in\mathrm{End}_k(W)`$,

```math
\mathrm{Av}(F*H)([a],[b])=\sum_{A\subseteq V,\ aA\subseteq A}\bigl(\mathrm{Av}F([a|_A],\cdot\,)*\mathrm{Av}H([\bar a_{V/A}],\cdot\,)\bigr)([b]).
```

Each product inside the sum is the Hall product of the two functions of the second similarity class.

## Proof

Put $`L=\mathrm{Hom}_k(W,V)`$ and abbreviate $`T_x=T_{a,b,x}`$. By computing block averages from arbitrary representatives and the Hall product as a sum over invariant subspaces, the left-hand side is

```math
\frac{1}{|L|}\sum_{x\in L}\sum_{U\subseteq W\times V,\ T_xU\subseteq U}F([T_x|_U])H([\overline{(T_x)}_{(W\times V)/U}]).
```

For each $`a`$-invariant subspace $`A\subseteq V`$ and $`b`$-invariant subspace $`B\subseteq W`$, set $`S_{A,B}=\{y\in L:y(B)\subseteq A\}`$. Choose a representative $`s\in L`$ for each coset $`\sigma\in L/S_{A,B}`$. For $`y\in S_{A,B}`$ put $`x=y+a\circ s-s\circ b`$ and define the invertible shear $`K_s(w,v)=(w,v+s(w))`$. Direct substitution gives $`K_s T_x=T_y K_s`$. Since $`B\times A`$ is $`T_y`$-invariant, $`U=K_s^{-1}(B\times A)`$ is $`T_x`$-invariant. Replacing $`s`$ by another representative leaves $`U`$ unchanged, since membership in $`U`$ means $`w\in B`$ and $`v+s(w)\in A`$. The chosen representative fixes the value of $`x`$ for the parameter pair $`(\sigma,y)`$.

This construction is a bijection from the tuples $`(A,B,\sigma,y)`$ onto the pairs $`(x,U)`$ in the double sum. To recover the tuple, take $`A=\{v\in V:(0,v)\in U\}`$ and $`B=\mathrm{pr}_W(U)`$. The action of $`T_x`$ on the vertical subspace $`\{0\}\times V`$ and on the first coordinate gives $`aA\subseteq A`$ and $`bB\subseteq B`$. For $`w\in B`$, the class $`-v+A`$ for any $`(w,v)\in U`$ defines a linear map $`B\to V/A`$. Two lifts of the same $`w`$ differ by an element of $`\{0\}\times A`$, so the class is well-defined, and the subspace property of $`U`$ gives linearity. The map $`L\to\mathrm{Hom}_k(B,V/A)`$ sending $`s`$ to its restriction to $`B`$ followed by the quotient map has kernel $`S_{A,B}`$. It is surjective since a linear section of $`V\to V/A`$ lifts a map on $`B`$, and the lift extends by zero on a complement of $`B`$ in $`W`$. Thus the map $`w\mapsto -v+A`$ determines a unique coset $`\sigma`$. For its chosen representative $`s`$, the description of the fibres of $`U\to B`$ gives $`K_s(U)=B\times A`$. Now $`y=x-a\circ s+s\circ b`$ is uniquely determined. The intertwining identity makes $`B\times A`$ invariant under $`T_y`$, and evaluating $`T_y`$ on $`(w,0)`$ for $`w\in B`$ yields $`y(B)\subseteq A`$. These recovered data give the original pair.

Under $`K_s`$, the restriction to $`U`$ and the quotient by $`U`$ are conjugate to the restriction to $`B\times A`$ and the quotient by $`B\times A`$ for $`T_y`$. Set $`\alpha=y|_B\colon B\to A`$ and let $`\beta\colon W/B\to V/A`$ send $`w+B`$ to $`y(w)+A`$. On $`B\times A`$ the restriction is $`T_{a|_A,b|_B,\alpha}`$. The surjection $`(w,v)\mapsto(w+B,v+A)`$ has kernel $`B\times A`$ and intertwines $`T_y`$ with $`T_{\bar a_{V/A},\bar b_{W/B},\beta}`$, so the latter represents the quotient action. Hence the summand for a tuple is

```math
F([T_{a|_A,b|_B,\alpha}])H([T_{\bar a_{V/A},\bar b_{W/B},\beta}]),
```

which depends on $`y`$ and is independent of $`\sigma`$. For fixed $`A,B`$, summing over the cosets gives the factor $`|L/S_{A,B}|`$. Since $`|L|=|L/S_{A,B}|\,|S_{A,B}|`$, the contribution is the uniform average of this summand over $`S_{A,B}`$.

The linear map $`S_{A,B}\to\mathrm{Hom}_k(B,A)\times\mathrm{Hom}_k(W/B,V/A)`$ given by $`y\mapsto(\alpha,\beta)`$ is surjective. Indeed, choose a complement $`C`$ to $`B`$ in $`W`$ and a linear section $`j`$ of $`V\to V/A`$. For any prescribed $`(\alpha,\beta)`$, the formula $`y(w_B+w_C)=\alpha(w_B)+j(\beta(w_C+B))`$ for $`w_B\in B`$ and $`w_C\in C`$ defines a preimage. The fibres are translates of the kernel, so the average over $`S_{A,B}`$ equals the uniform average over the target, by the invariance of finite means under pullback by surjective homomorphisms. The target is a product and the two factors in the summand depend on separate coordinates. Its average therefore factors as

```math
\mathrm{Av}F([a|_A],[b|_B])\,\mathrm{Av}H([\bar a_{V/A}],[\bar b_{W/B}]).
```

All the linear-map spaces used in these averages contain the zero map, so the denominators are positive even in dimension zero. Summing over $`B`$ gives the Hall product in the second variable evaluated at $`[b]`$. Summing over $`A`$ gives the stated identity.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Green/MackeyFormula.lean#L260-L292)

```lean
/-- Mackey formula: the block averaging map δ of `Hall.blockAverage` is multiplicative, δ(F * H) =
δF * δH, with the Hall product taken in each of the two variables on the right. -/
lemma Hall.blockAverage_mul (H : Hall k) (a : End k V) (b : End k W) :
  (F * H).blockAverage (simClassOf a) (simClassOf b) = ∑ A : StableSubspace a, (F.blockAverage
  (simClassOf A.endOnSub) * H.blockAverage (simClassOf A.endOnQuot)) (simClassOf b) := by
  let S (P : StableSubspace a × StableSubspace b) := P.2.1.compatibleMaps P.1.1
  let φ : (Σ P, S P × _ ⧸ S P) → Σ x, StableSubspace (blockTriangularEnd a b x) | ⟨⟨A, B⟩, y, s⟩ => ⟨a ∘ₗ s.out - s.out ∘ₗ
                             b + y, StableSubspace.comap (LinearEquiv.skewProd 1 1 s.out).1 (g' := blockTriangularEnd a b y) (by simp; grind)
                             ⟨.prod B A, by aesop⟩⟩
  have : φ.Bijective := ⟨fun ⟨P, _, s⟩ ⟨Q, _, t⟩ h ↦ ?_, fun ⟨_, U, u⟩ ↦ ?_⟩
  simp [mul_simClassOf, ↓blockAverage_simClassOf, finMean, div_mul_div_comm, ← Nat.cast_mul,
    sum_mul_sum, ← sum_prod_type', ← sum_sigma', ← this.sum_comp]
  rw [sum_sigma, Finset.sum_div]; congr with ⟨⟨A⟩, ⟨B⟩⟩
  simp_rw [S, by simpa using (B.compatibleMaps A).card_eq_card_quotient_mul_card, ← card_prod,
    ← finMean_eq]
  refine (congrArg finMean ?_).trans (finMean_comp_surjective (.mk' (fun (⟨y, h⟩, _) ↦
    (y.restrict (id h), B.mapQ A y (id h))) (by clear * -; aesop)) (fun ⟨α, β⟩ ↦ by
    obtain ⟨⟨r, rfl⟩, c, rfl⟩ := projective_lifting_property _ β A.mkQ_surjective, α.exists_extend
    use (⟨A.subtype ∘ₗ c + r ∘ₗ B.mkQ, fun _ ↦ ?_⟩, 0); ext
    all_goals simp_all [(Quotient.mk_eq_zero _).2]) _)
  ext; rw [simClassOf_endOnSub_comap, simClassOf_endOnQuot_comap,
    simClassOf_endOnSub (B.subtype.prodMap A.subtype), simClassOf_endOnQuot (B.mkQ.prodMap A.mkQ)]
    <;> simp [StableSubspace.endOnSub, StableSubspace.endOnQuot, ← ker_eq_bot, ← range_eq_top]
  simp [φ, StableSubspace.comap, Sigma.subtype_ext_iff] at h
  cases show P = Q by ext w; simpa using h.2 0 w; rcases h.2 w (-s.out w), h.2 w (-t.out w); aesop
  simp_all [s.out_equiv_out.1 (leftRel_apply.2 fun _ _ ↦ ((h.2 ..).1 (by simpa)).2)]
  have ⟨r, R⟩ := projective_lifting_property _ .id ((LinearMap.fst ..).submoduleMap_surjective U)
  obtain ⟨t, rfl⟩ := r.exists_extend
  let s := (S ⟨StableSubspace.comap (inr ..) (by simp) ⟨U, u⟩,
    U.map (LinearMap.fst ..), by aesop⟩).mkQ (-LinearMap.snd .. ∘ₗ U.subtype ∘ₗ t)
  have e : (φ ⟨_, 0, s⟩).2 = U := SetLike.ext fun z ↦ (and_congr_right fun h ↦ by
    simpa [Prod.sub_def, (congr($R ⟨_, h⟩) : (t z.1).1.1 = _)] using! U.sub_mem_iff_left
      (x := z) (add_mem (t z.1).2 (QuotientAddGroup.eq.1 s.out_eq h))).trans (by tauto)
  exact ⟨⟨_, ⟨_, fun w h ↦ by simpa [sub_add, ← sub_eq_add_neg] using (e.ge (u (w, -_)
    (e.le ⟨h, by simp⟩))).2⟩, s⟩, Sigma.subtype_ext (add_sub_cancel ..) ‹_›⟩
```
