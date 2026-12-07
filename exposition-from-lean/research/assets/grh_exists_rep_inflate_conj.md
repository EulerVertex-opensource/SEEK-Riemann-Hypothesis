---
type: lemma
title: "Residue-field action and the inflated Hecke operator at a split place"
status: draft
source:
  kind: note
depends_on: [grh_as_algebra_hom_eq_sum]
uses_definitions: [grh_std_space_2, grh_inflate_conj, grh_has_label_2, grh_space_forms, grh_kw]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_rep_inflateConj"
  module: "Lib.GaloisRep.BaseChange.BaseChangeLabel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/BaseChange/BaseChangeLabel.lean"
  lines: "23-36"
  statement_hash: "2bad8279c47b"
  proof_hash: "16565dd50f6c"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place, let $`n`$ be a finite index set, and let $`w`$ be a finite place of $`E`$ with $`\bar w\ne w`$. Write $`E_w`$, $`\mathcal O_w`$, $`\mathfrak m_w`$, and $`k_w`$ for its completion, local ring of integers, maximal ideal, and residue field. Put $`G=\mathrm{GL}_n(E_w)`$, $`H=\mathrm{GL}_n(\mathcal O_w)`$, and $`Q=\mathrm{GL}_n(k_w)`$. Here $`H=K_w`$ is the integral subgroup. Let $`N=K_w(\mathfrak p_w)\subseteq H`$ be the principal congruence subgroup of matrices congruent to the identity modulo $`\mathfrak m_w`$, and write $`r=\mathrm{red}_w:H\to Q`$ for reduction.

Fix a weight $`\kappa=(a,e)`$, where $`a`$ assigns to each infinite place of $`E`$ a function $`\mathbb N\to\mathbb N`$ and $`e`$ assigns to each infinite place an integer. Let $`V=\mathcal A_\kappa(I_n)`$ be the [space of algebraic modular forms](../definitions/grh_space_forms.md) of weight $`\kappa`$ on the [standard definite Hermitian space](../definitions/grh_std_space_2.md) $`I_n`$ with Gram matrix and adelic point both equal to the identity. Let $`\pi`$ be the right-translation action on $`V`$ pulled back from the finite adelic unitary group along the split-place homomorphism $`\iota_w:G\to G_f(E,n)`$. Put $`K=V^N`$, the level space of $`N`$.

For every subrepresentation $`W`$ of $`\pi`$, there exists a complex representation $`\rho`$ of $`Q`$ on $`K\cap W`$ with the following property. For every function $`\chi:Q\to\mathbb C`$ and every $`v\in K\cap W`$, let $`x=\rho_{\mathrm{alg}}(\sum_{q\in Q}\overline{\chi(q)}\,q)v`$, where $`\rho_{\mathrm{alg}}`$ is the linear extension of $`\rho`$ to the group algebra and $`\sum_{q\in Q}\overline{\chi(q)}\,q\in\mathbb C[Q]`$ is the group algebra element of $`\overline\chi`$. Then

```math
\Bigl(\sum_{q\in G/N}\mathrm{Inf}_w\overline\chi(\tilde q)\,\pi(\tilde q)\Bigr)v=x\quad\text{in }V,
\qquad
v\text{ has label }\chi\text{ at }w\iff x\ne0\quad\text{in }K\cap W.
```

Here the [inflation](../definitions/grh_inflate_conj.md) $`\mathrm{Inf}_w\overline\chi`$ is $`g\mapsto\overline{\chi(r(g))}`$ on $`H`$, extended by zero to $`G`$. In the displayed Hecke sum, $`\tilde q\in G`$ is a chosen representative of the coset $`q\in G/N`$. The Hecke operator of a function $`f`$ is the sum of $`f(g)\pi(g)`$ over one chosen representative $`g`$ of each coset $`gN`$, with value zero if infinitely many operator summands are nonzero. In the condition that $`v`$ [has label](../definitions/grh_has_label_2.md) $`\chi`$ at $`w`$, $`v`$ is viewed as its underlying function on $`G_f(E,n)`$ with values in the weight coordinate space. The condition says that this function is fixed by right translation through $`\iota_w(N)`$ and that the sum of its right translates by $`\iota_w(\tilde q)`$, weighted by $`\overline{\chi(q)}`$ for $`q\in Q`$, is nonzero. Here $`\tilde q\in H`$ is the chosen lift of $`q`$ under $`r`$.

## Proof

Entrywise reduction identifies $`N`$ with $`\ker r`$. Indeed, a matrix in $`H`$ reduces to the identity exactly when every entry of its difference from the identity lies in the kernel of $`\mathcal O_w\to k_w`$, which is $`\mathfrak m_w`$. This is the congruence condition defining $`K_w(\mathfrak p_w^{0+1})`$, where the ideal exponent is $`0+1`$. In particular, $`N`$ is normal in $`H`$. The map $`r`$ is surjective by surjectivity of reduction on the integral general linear group. The group $`Q`$ is finite because $`k_w`$ is finite and $`n`$ is finite.

Fix a subrepresentation $`W`$. For $`h\in H`$, $`u\in K`$, and $`b\in N`$, normality gives $`h^{-1}bh\in N`$, so

```math
\pi(b)\pi(h)u=\pi(h)\pi(h^{-1}bh)u=\pi(h)u.
```

Thus $`H`$ preserves $`K`$. It also preserves $`W`$ because $`W`$ is a subrepresentation of $`G`$. The restrictions of $`\pi(h)`$ and $`\pi(h^{-1})`$ to $`K\cap W`$ are inverse to each other, so these restrictions give an action of $`H`$ by complex-linear automorphisms. Each element of $`N`$ acts as the identity there by the definition of $`K`$. If $`h_1,h_2\in H`$ have the same reduction, then $`h_2^{-1}h_1\in N`$, so they induce the same automorphism. Assigning to $`q\in Q`$ the restriction of $`\pi(h)`$ for any lift $`h`$ of $`q`$ therefore defines $`\rho(q)`$. Products of lifts lift products, and the identity of $`H`$ lifts the identity of $`Q`$, so $`\rho`$ is a representation. This construction depends on $`W`$ and is valid for every $`\chi`$ and $`v`$ in the stated domains.

Fix $`\chi`$ and $`v`$, write $`f=\mathrm{Inf}_w\overline\chi`$, and take $`q\mapsto\tilde q`$ to be a chosen section of the surjection $`r`$. For $`g\in G`$ and $`b\in N`$, membership in $`H`$ is the same for $`g`$ and $`gb`$, since $`b\in H`$. When $`g\in H`$, one has $`r(gb)=r(g)`$, so $`f(gb)=f(g)`$. When $`g\notin H`$, both values are zero. The cosets $`\tilde qN`$ are distinct: equality of two such cosets puts the quotient of their representatives in $`N=\ker r`$, so their reductions agree. Moreover, if $`f(g)\ne0`$, then $`g\in H`$. For $`q=r(g)`$ we have $`\tilde q^{-1}g\in N`$, so $`gN=\tilde qN`$. These facts and $`v\in V^N`$ verify the hypotheses of the finite coset formula for the Hecke action on a fixed vector with the full finite index set $`Q`$. For each $`c\in G/N`$, choose a representative $`s(c)\in c`$, taking $`s(\tilde qN)=\tilde q`$ for $`q\in Q`$. The formula gives

```math
\Bigl(\sum_{c\in G/N}f(s(c))\,\pi(s(c))\Bigr)v
=\sum_{q\in Q}f(\tilde q)\,\pi(\tilde q)v
=\sum_{q\in Q}\overline{\chi(q)}\,\pi(\tilde q)v.
```

By the definition of the group algebra element and since a group-algebra element acts as the coefficient-weighted sum of the group operators, the vector $`x`$ is $`\sum_{q\in Q}\overline{\chi(q)}\,\rho(q)v`$ in $`K\cap W`$. The inclusion $`K\cap W\hookrightarrow V`$ is linear and sends $`\rho(q)v`$ to $`\pi(\tilde q)v`$. Hence the displayed Hecke sum is the image of $`x`$ in $`V`$.

Finally, let $`F`$ be the underlying function of $`v`$. For each $`h\in H`$ with $`r(h)=1`$, we have $`h\in N`$, hence $`\pi(h)v=v`$. The action on forms is the restriction of right translation, so this equality says that $`F`$ is fixed by right translation through $`\iota_w(h)`$. This verifies the first conjunct of the label condition. Its second conjunct is the nonvanishing of the sum of the right translates of $`F`$ through $`\iota_w(\tilde q)`$ with coefficients $`\overline{\chi(q)}`$. The finite sum in the definition is the ordinary sum over $`Q`$ because $`Q`$ is finite. Each translate is the underlying function of $`\pi(\tilde q)v`$, so by linearity that sum is the underlying function of $`x`$. The inclusion of $`K\cap W`$ into $`V`$ and the inclusion of $`V`$ into the function space are both injective. Thus the sum is nonzero exactly when $`x\ne0`$, proving the equivalence.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/BaseChange/BaseChangeLabel.lean#L23-L36)

```lean
lemma exists_rep_inflateConj hw {κ} : let π := ((stdSpace E n).formTranslation κ).comp (atSplit hw)
  let K := levelSpace π (localCongruence n w 0)
  ∀ W : Subrepresentation π, ∃ ρ : Representation ℂ _ ↥(K ⊓ W.1), ∀ χ v,
  let x := ρ.asAlgebraHom (groupAlgElem (conj <| χ ·)) v
  heckeFun π (localCongruence n w 0) (inflateConj χ) v = x ∧ (HasLabel v.1.1 hw χ ↔ x ≠ 0) := by
  intro π K W
  have H : K = invariants ((π.comp (Kw ..).subtype).comp reduceGL.ker.subtype) := by aesop
  refine ⟨(Units.coeHom _).comp
    (reduceGL.liftOfSurjective reduceGL_surjective ⟨(subrepresentation (π.comp
    (Kw ..).subtype) _ fun k v ↦ H ▸ .imp (le_comap_invariants _ _ _ ·) (W.2 _ ·)).asGroupHom, fun k
    h ↦ by ext v : 3; exact H.le v.2.1 ⟨k, h⟩⟩), fun X v ↦ ⟨(heckeFun_eq_sum (r := (·.1) ∘ surjInv
    reduceGL_surjective) (s := ⊤) ?_ v.2.1 ?_ ?_).2.trans ?_, (and_iff_right (congr($(H.le v.2.1
    ⟨·, ·⟩).1))).trans ?_⟩⟩ <;> simp +contextual [surjInv_eq, asAlgebraHom_eq_sum, Subtype.ext_iff,
    Set.InjOn, inv_mul_eq_one, QuotientGroup.eq, ← InvMemClass.coe_inv, -Subgroup.coe_inv] <;> rfl
```
