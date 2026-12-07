---
type: lemma
title: "Ribet’s trace element from a block Cramer identity"
status: draft
source:
  kind: note
depends_on: [grh_amitsur_charpoly_mem_of_span, lib_amitsur_formula]
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_ribet_element_cramer"
  module: "New.Selmer.RibetCramer"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/RibetCramer.lean"
  lines: "40-75"
  statement_hash: "d15f596d6463"
  proof_hash: "6b62f14e0beb"
---

## Statement

Let $`O,L,R`$ be commutative rings, with $`L`$ an $`O`$-algebra and an $`R`$-algebra. Let $`Y`$ be any set, let $`G`$ be a group, and let $`\sigma`$ and $`N`$ be finite index sets with $`\sigma`$ nonempty. Write $`A=O[G]`$, $`T=L^Y`$ with pointwise operations, and $`\alpha:O\to L`$ for the structure map. Let $`S\subseteq T`$ be an $`R`$-subalgebra, where $`R`$ acts on $`T`$ through constant functions. For each $`x\in Y`$, let $`u_x:A\to\mathrm{Mat}_{\sigma}(O)`$ be an $`O`$-algebra homomorphism. Suppose there is a ring homomorphism $`\kappa:O\to S`$ whose composite with $`S\hookrightarrow T`$ sends $`a\in O`$ to the constant function with value $`\alpha(a)`$. Write $`[g]`$ for the group-algebra element supported at $`g`$ with coefficient $`1`$. Assume that for every $`g\in G`$ and $`k\in\mathbb N`$, the function sending $`x`$ to the coefficient of $`X^k`$ in the characteristic polynomial of $`u_x([g])`$ after applying $`\alpha`$ entrywise belongs to $`S`$.

Let $`\mathcal J\subseteq T`$ be an $`S`$-submodule, let $`w\in A^N`$, let $`V:A^N\to A`$ be left $`A`$-linear, and let $`\beta:Y\to L`$ satisfy $`\beta(x)=\alpha(\det u_x(V(w)))`$ for every $`x\in Y`$. Define the left $`A`$-submodule
```math
K=\mathrm{span}_A\bigl\{r\in A:\ \forall g\in G,\ (x\mapsto\alpha(\mathrm{tr}(u_x(r)u_x([g]))))\in\mathcal J\bigr\}.
```
Then $`\beta\in S`$. Moreover, for every $`h\in A`$, every $`M\in\mathrm{Mat}_N(A)`$, and every left ideal $`\mathfrak a\subseteq A`$ satisfying
```math
V(M_p)\in K+\{mV(w):m\in\mathfrak a\}\qquad\text{for every }p\in N,
```
where $`M_p`$ is the $`p`$th row, there exists $`f\in S`$ with the following properties. For every $`x\in Y`$ such that $`u_x(mh)=0`$ for all $`m\in\mathfrak a`$,
```math
f(x)=\alpha\bigl(\det(M_x)\mathrm{tr}(u_x(h))\bigr),\qquad
(M_x)_{(p,i),(q,j)}=(u_x(M_{pq}))_{ij}.
```
Also $`f\beta\in\mathcal J`$, with multiplication in $`T`$. If $`N`$ is empty, $`M_x`$ is the empty matrix and its determinant is $`1`$.

## Proof

Put $`B=S[G]`$ and let $`\iota:A\to B`$ be the ring homomorphism induced by applying $`\kappa`$ to the coefficients. There is an $`S`$-algebra homomorphism $`\rho:B\to\mathrm{Mat}_{\sigma}(T)`$ given by
```math
\rho\left(\sum_g s_g[g]\right)(x)=\sum_g s_g(x)\,\alpha\bigl(u_x([g])\bigr),
```
where evaluation and $`\alpha`$ on matrices are entrywise. The sums have finite support. At each $`x`$, the matrices $`\alpha(u_x([g]))`$ respect multiplication in $`G`$ and send its identity to the identity matrix. They commute with the scalar matrices from $`S`$ evaluated at $`x`$, which gives the asserted algebra homomorphism. By compatibility of $`\kappa`$ with $`\alpha`$ and $`O`$-linearity of $`u_x`$, for every $`r\in A`$ we have
```math
\rho(\iota(r))(x)=\alpha(u_x(r)).
```

Characteristic polynomials commute with evaluation. Thus the hypothesis on $`u_x([g])`$ says that every coefficient of the characteristic polynomial of $`\rho([g])`$ lies in the image of $`S\hookrightarrow T`$. The elements $`[g]`$ span $`B`$ over $`S`$, so [the passage from a spanning set to all characteristic polynomial coefficients](grh_amitsur_charpoly_mem_of_span.md) gives the same coefficient property for $`\rho(b)`$ for every $`b\in B`$. Since $`d=|\sigma|\ge 1`$, the trace of $`\rho(b)`$ is the negative of the coefficient of $`X^{d-1}`$ in its characteristic polynomial. In particular, $`\mathrm{tr}\rho(b)\in S`$ for every $`b\in B`$.

Set $`v=\iota(V(w))`$. By the adjugate identities from lifted characteristic-polynomial coefficients, there are $`\eta\in B`$ and $`D\in S`$ such that $`\det\rho(v)=D`$ as functions in $`T`$ and $`\rho(v)\rho(\eta)=D I_{\sigma}`$. Evaluation and $`\alpha`$ commute with the determinant, so for every $`x\in Y`$,
```math
D(x)=\det\bigl(\alpha(u_x(V(w)))\bigr)=\alpha(\det u_x(V(w)))=\beta(x).
```
This proves $`\beta\in S`$ and gives $`\rho(v)\rho(\eta)=\beta I_{\sigma}`$.

Fix $`h`$, $`M`$, and $`\mathfrak a`$ satisfying the row condition. For every $`p\in N`$, choose $`m_p\in\mathfrak a`$ with $`r_p:=V(M_p)-m_pV(w)\in K`$. Write $`M'=(\iota(M_{pq}))_{p,q\in N}`$. Let $`\rho_N`$ be the $`S`$-algebra homomorphism obtained by applying $`\rho`$ to each entry of a matrix in $`\mathrm{Mat}_N(B)`$ and flattening the resulting blocks. By [Amitsur's coefficient theorem for block matrices](../library/amitsur_characteristic_polynomial_sum/assets/lib_amitsur_formula.md), all characteristic-polynomial coefficients of all matrices in the image of $`\rho_N`$ lie in $`S`$. Apply the adjugate identities to $`M'`$ under $`\rho_N`$. It gives $`W\in\mathrm{Mat}_N(B)`$ and $`F\in S`$ such that
```math
\det\rho_N(M')=F,\qquad \rho_N(WM')=F I_{N\times\sigma}.
```
In particular, $`F(x)=\alpha(\det M_x)`$ for every $`x\in Y`$ by entrywise evaluation and compatibility of determinants with ring homomorphisms.

Define the row $`t=(\iota(w_j))_{j\in N}W`$ over $`B`$. The block identity for $`WM'`$ says that its $`(j,q)`$ entry under $`\rho`$ equals $`F I_{\sigma}`$ if $`j=q`$ and zero otherwise. Expanding $`tM'=(\iota(w_j))_{j\in N}(WM')`$ therefore yields, for each $`q`$,
```math
\sum_p\rho(t_p)\rho(\iota(M_{pq}))=F\rho(\iota(w_q)).
```
For the standard coordinate vectors $`e_q`$ of the free left $`A`$-module $`A^N`$, left linearity gives $`V(M_p)=\sum_q M_{pq}V(e_q)`$ and $`V(w)=\sum_q w_qV(e_q)`$. Multiply the last block identity on the right by $`\rho(\iota(V(e_q)))`$ and sum over $`q`$ to obtain
```math
\sum_p\rho(t_p)\rho(\iota(V(M_p)))=F\rho(v).
```
Substituting $`V(M_p)=r_p+m_pV(w)`$ and setting $`a=F\,1_B-\sum_p t_p\iota(m_p)`$ now gives
```math
\sum_p\rho(t_p\iota(r_p))=\rho(av).
```

Take $`f=\mathrm{tr}\rho(a\iota(h))`$, which lies in $`S`$ by the trace property above. If $`u_x(mh)=0`$ for every $`m\in\mathfrak a`$, then each $`\rho(\iota(m_ph))(x)`$ vanishes. Expanding $`a\iota(h)`$ and evaluating at $`x`$ consequently gives $`\rho(a\iota(h))(x)=F(x)\alpha(u_x(h))`$. Taking traces and using the formula for $`F(x)`$ proves the required value of $`f(x)`$.

To prove $`f\beta\in\mathcal J`$, first consider a generator $`r`$ of $`K`$ from its defining set. For $`b=\sum_g s_g[g]\in B`$, linearity of trace and the identity for $`\rho(\iota(r))`$ give
```math
\mathrm{tr}\rho(b\iota(r))
=\sum_g s_g\,(x\mapsto\alpha(\mathrm{tr}(u_x([g])u_x(r)))).
```
Since $`\mathrm{tr}(XY)=\mathrm{tr}(YX)`$, each function in the sum belongs to $`\mathcal J`$. The sum belongs to $`\mathcal J`$ because it is an $`S`$-submodule. The set of $`r\in A`$ for which $`\mathrm{tr}\rho(b\iota(r))\in\mathcal J`$ for every $`b\in B`$ is a left $`A`$-submodule. Additivity follows from additivity of the maps, and multiplication of $`r`$ by $`c\in A`$ on the left replaces $`b`$ by $`b\iota(c)`$. Hence the trace membership holds for every $`r\in K`$.

Apply this membership to $`r_p`$ with $`b=\eta\iota(h)t_p`$ and sum over $`p`$. The identity for $`\sum_p\rho(t_p\iota(r_p))`$ shows that the resulting sum is $`\mathrm{tr}\rho(\eta\iota(h)av)\in\mathcal J`$. Cyclicity of trace moves $`\rho(v)`$ to the front, where $`\rho(v)\rho(\eta)=\beta I_{\sigma}`$. A further use of cyclicity gives
```math
\mathrm{tr}\rho(\eta\iota(h)av)
=\beta\mathrm{tr}\rho(\iota(h)a)
=\beta\mathrm{tr}\rho(a\iota(h))
=\beta f.
```
Since multiplication in $`T`$ is commutative, this is the required membership $`f\beta\in\mathcal J`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/RibetCramer.lean#L40-L75)

```lean
/-- Ribet's construction for representations u_x of O[G] with characteristic polynomials over S.
Let the O[G]-linear form V send the rows of M into 𝔞·V(w) plus the left ideal of r with all tr
u(rg) ∈ 𝒥. Some f ∈ S equals det u_x(M)·tr u_x(h) where u_x(𝔞h) = 0, and f·det u(V(w)) ∈ 𝒥. -/
lemma exists_ribet_element_cramer [Nonempty σ] (u : Y → O[G] →ₐ[O] Matrix σ σ O) (κ : O →+* S) (h₁ :
    (algebraMap S (Y → L)).comp κ = algebraMap ..) (h₂ : ∀ g k, (fun x ↦ ((u x (.single g 1)).map
    (algebraMap O L)).charpoly.coeff k) ∈ S) (𝒥 : Submodule S (Y → L)) w (V : _ →ₗ[O[G]] O[G]) β
    (hβ : ∀ x, β x = algebraMap O L (u x (V w)).det) : β ∈ S ∧ ∀ h (M : Matrix N N O[G]) {𝔞}, (∀ p,
    V (M p) ∈ span _ {r | ∀ g, (fun x ↦ algebraMap O _ (u x r * u x (.single g 1)).trace) ∈ 𝒥} ⊔
    .map (.mulRight O[G] (V w)) 𝔞) → ∃ f : S, (∀ x, (∀ m ∈ 𝔞, u x (m * h) = 0) → f.1 x =
    algebraMap O L (((comp ..) (M.map (u x))).det * (u x h).trace)) ∧ f.1 * β ∈ 𝒥 := by
  let ρ := lift S _ G (piRingEquiv.symm.toMonoidHom.comp (.pi ((lift ..).symm ∘
    (ofId O L).mapMatrix.comp ∘ u)))
  have c := amitsur_charpoly_mem_of_span ρ (eq_top_mono (span_mono (Set.range_subset_iff.2 fun g k ↦
    ⟨⟨_, h₂ g k⟩, by ext x; simpa [ρ] using! ext_iff.1 (charpoly_map (ρ (.single g 1))
    (Pi.evalRingHom _ x)) k⟩)) (basis ..).span_eq)
  let ι := mapRingHom G κ
  have he x r i j : ρ (ι r) i j x = algebraMap O L (u x r i j) := by
    rw [lift_unique' (u x)]
    induction r using induction_linear <;> simp_all +zetaDelta [S.smul_def, RingHom.ext_iff]
  obtain ⟨η, ⟨_, H⟩, ⟨rfl⟩⟩ := exists_adjugate_of_charpoly_mem ρ c (ι (V w))
  use by convert H; simp [*, funext_iff], fun h M _ hM ↦ ?_
  choose m hm _ using by simpa [Submodule.mem_sup, ← eq_sub_iff_add_eq] using hM
  obtain ⟨W, ⟨_, F⟩, rfl, ⟨e⟩⟩ := exists_adjugate_of_charpoly_mem ((blockFlattenAlgEquiv
    N).toAlgHom.comp ρ.mapMatrix) (amitsur_charpoly_mem_matrix ρ c) (M.map ι)
  have e i j : ρ _ = ρ _ := ext (congrFun₂ e ⟨i, ·⟩ ⟨j, ·⟩)
  let a := (⟨_, F⟩ : S) • 1 - ι ∘ w ᵥ* W ⬝ᵥ ι ∘ m
  obtain ⟨⟨⟩, rfl⟩ := trace_eq_neg_charpoly_coeff (ρ _) ▸ neg_mem (c (a * ι h) _)
  use ⟨_, ‹_›⟩, by simp! +contextual [a, Matrix.trace, sum_mul, *, map_mul ρ, ← ι.map_mul, -map_mul,
    (algebraMap ..).map_mul, S.smul_def]
  convert sum_mem fun p _ ↦ span_induction (p := fun r _ ↦ ∀ b, (ρ (b * ι r)).trace ∈ 𝒥)
    (fun r g b ↦ ?_) ?_ ?_ ?_ (hm p) (η * ι h * (ι ∘ w ᵥ* W) p)
  simp [← trace_sum, ← mul_sum]; rw [trace_mul_comm, (_ : ∑ _, _ = ρ (a * ι (V w)))]
  ext; simp [(ρ η).trace_mul_comm, S.smul_def, *]; ring
  simpa! [mulVec, vecMul, *, V.pi_apply_eq_sum_univ w, V.pi_apply_eq_sum_univ (M _),
    one_apply, smul_sum, apply_ite, sum_mul, a, mul_sub, -Matrix.mul_apply]
    using congr(ρ $((M.map ι).dotProduct_mulVec (_ ᵥ* W) _))
  induction b using induction_on
  convert g ‹_›; simp [↓(u _ r).trace_mul_comm, ← he, ι, Matrix.trace]
  all_goals simp +contextual [mul_add, add_mul, smul_mem, ← mul_assoc, ι.map_mul, -map_mul, *]
```
