---
type: lemma
title: "Frobenius annihilation descends along a jointly injective family"
status: draft
source:
  kind: note
depends_on: [grh_base_change_linear_frob, grh_is_admissible_of_jointly_injective, grh_period_ring_actions]
uses_definitions: [grh_is_killed_by, grh_linear_frob, grh_is_pot_crys]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsKilledBy.of_jointly_injective"
  module: "Lib.PadicHodge.Crystalline.RegularityFrobenius"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Crystalline/RegularityFrobenius.lean"
  lines: "175-181"
  statement_hash: "50fbc46552b4"
  proof_hash: "56e077385e22"
---

## Statement

Let $`p`$ be prime, let $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$, and let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p`$ whose image is open. Write $`N=j^*(\mathcal N_{G_p}(1))`$ for the pullback of the neighborhood filter of the identity. Let $`R'`$ and $`R`$ be commutative $`\mathbb Z_p`$-algebras, and let $`\rho'`$ be an $`R'`$-linear representation of $`\Gamma`$ on an $`R'`$-module $`T'`$. Fix a filter $`F`$ on $`\Gamma`$, an element $`s\in\Gamma`$, and $`m\in\mathbb N`$ such that $`(j(s),m)`$ is a Weil pair. This means that $`j(s)^{-1}`$ stabilizes the valuation ring of $`\overline{\mathbb Q}_p`$ and acts on its residue field by $`u\mapsto u^{p^m}`$, which is the identity for $`m=0`$.

Let $`\kappa`$ be a finite index set. For each $`i\in\kappa`$, let $`\tau_i`$ be an $`R`$-linear representation of $`\Gamma`$ on an $`R`$-module $`S_i`$. The $`\mathbb Z_p`$-module structures on $`T'`$ and the $`S_i`$ are compatible with their respective algebra and module structures. Fix $`P\in R[X]`$ and $`\mathbb Z_p`$-linear maps $`f_i\colon T'\to S_i`$. Assume that for every $`i`$, for $`F`$-almost every $`g\in\Gamma`$, one has $`f_i(\rho'(g)x)=\tau_i(g)f_i(x)`$ for every $`x\in T'`$. Assume also that for every $`x\in T'`$, if $`f_i(x)=0`$ for every $`i`$, then $`x=0`$. Suppose that $`N\vee\mathrm{pure}(s)\le F`$ in the order on filters, where $`L\le F`$ means that every $`F`$-large set is $`L`$-large and $`\mathrm{pure}(s)`$ is the principal filter at $`s`$. Finally, suppose that every $`\tau_i`$ is potentially crystalline and that $`P`$ annihilates its linear Frobenius at $`(s,m)`$ in the sense below.

Write $`B=B_{\mathrm{cris}}`$ for the crystalline period ring, namely Colmez's $`B_{\max}=B^+[1/\mu]`$ with $`B^+=A_{\max}[1/p]`$. For a representation $`\eta`$ over a coefficient algebra $`A`$ on $`M`$, let $`V_M=B\otimes_{\mathbb Z_p}M`$. Its potentially crystalline periods are the vectors $`d\in V_M`$ fixed by $`j(g)\otimes\eta(g)`$ for $`N`$-almost every $`g`$. The representation is potentially crystalline if these periods span $`V_M`$ over $`B`$. Write $`\beta_\eta`$ for the [linear Frobenius](../definitions/grh_linear_frob.md) $`\beta_{s,m}`$ of $`\eta`$, the chosen $`B`$-linear endomorphism of $`V_M`$ that agrees on these periods with the tensor action of $`\mathrm{Frob}_B^{m}j(s)`$ and $`\eta(s)`$, where $`\mathrm{Frob}_B`$ denotes the Frobenius on $`B`$ used in the linked definition, with an arbitrary endomorphism chosen if no such extension exists. For $`H=\sum_n a_nX^n\in A[X]`$ write $`H(\beta_\eta)=\sum_n c_M(a_n)\circ\beta_\eta^n\in\mathrm{End}_B(V_M)`$, where $`c_M(a)(b\otimes x)=b\otimes ax`$ and powers are taken under composition. The polynomial $`H`$ annihilates $`\beta_\eta`$ if $`H(\beta_\eta)=0`$.

Then for every ring homomorphism $`\phi\colon R'\to R`$ and every $`Q\in R'[X]`$ such that $`\phi(Q)=P`$, where $`\phi(Q)`$ is obtained by applying $`\phi`$ to the coefficients of $`Q`$, if $`f_i(ax)=\phi(a)f_i(x)`$ for all $`i\in\kappa`$, $`a\in R'`$, and $`x\in T'`$, then $`\rho'`$ is potentially crystalline and $`Q(\beta_{\rho'})=0`$ on $`V_{T'}`$.

## Proof

Put $`L=N\vee\mathrm{pure}(s)`$ and fix $`\phi`$ and $`Q`$ satisfying the stated hypotheses. Since $`N\le L\le F`$, the assumed eventual equivariance of each $`f_i`$ holds along both $`L`$ and $`N`$. Each $`\tau_i`$ is potentially crystalline, hence is admissible along $`N`$ by the definition of [potential crystallinity](../definitions/grh_is_pot_crys.md). Apply admissibility from a finite jointly injective family of eventually equivariant maps with its filter set to $`N`$. The filter inequality for that lemma is $`N\le N`$, its equivariance hypothesis is the one just obtained along $`N`$, and its joint-kernel hypothesis is the assumed joint injectivity of the $`f_i`$. It follows that $`\rho'`$ is admissible along $`N`$, so it is potentially crystalline.

For each $`i`$, let $`u_i=1\otimes f_i\colon V_{T'}\to V_{S_i}`$ be the base change of $`f_i`$ to $`B`$. By part 6 of [Frobenius, Galois actions, and scalar structures on the period rings](grh_period_ring_actions.md), $`B^+`$ is a $`\mathbb Q_p`$-algebra extending $`\mathbb Z_p\to B^+`$, and hence so is $`B=B^+[1/\mu]`$ compatibly with $`\mathbb Z_p\to\mathbb Q_p\to B`$. Because the $`\mathbb Z_p`$-linear maps $`f_i\colon T'\to S_i`$ are jointly injective and $`\kappa`$ is finite, the split-injection argument in the proof of [admissibility from a finite jointly injective family of eventually equivariant maps](grh_is_admissible_of_jointly_injective.md) applies to $`(f_i)_{i\in\kappa}`$: localizing at $`p`$ (tensoring with $`\mathbb Q_p`$ over $`\mathbb Z_p`$) preserves injectivity of $`T'\to\prod_{i\in\kappa}S_i`$ and commutes with the finite product, yielding an injective $`\mathbb Q_p`$-linear map $`\mathbb Q_p\otimes_{\mathbb Z_p}T'\to\prod_{i\in\kappa}(\mathbb Q_p\otimes_{\mathbb Z_p}S_i)`$; since $`\mathbb Q_p`$ is a field, this injection has a $`\mathbb Q_p`$-linear left inverse, and extending scalars from $`\mathbb Q_p`$ to $`B`$ (identifying $`B\otimes_{\mathbb Q_p}(\mathbb Q_p\otimes_{\mathbb Z_p}M)\cong B\otimes_{\mathbb Z_p}M`$ and commuting tensoring with the finite product) yields a $`B`$-linear left inverse to the map $`u\colon V_{T'}\to\prod_{i\in\kappa}V_{S_i}`$ given by $`u(y)=(u_i(y))_i`$. Consequently, if $`u_i(y)=0`$ for every $`i`$, then $`u(y)=u(0)`$ and $`y=0`$. By the intertwining of linear Frobenius with base change, applied to $`\rho'`$ and $`\tau_i`$ using their potential crystallinity, the Weil-pair hypothesis, and equivariance along $`L`$, one has $`u_i\circ\beta_{\rho'}=\beta_{\tau_i}\circ u_i`$. Induction on $`n`$ gives $`u_i\circ\beta_{\rho'}^n=\beta_{\tau_i}^n\circ u_i`$ for every $`n\in\mathbb N`$. At $`n=0`$ both powers are identity maps, and the successor step follows by composing with the Frobenius endomorphisms and using the intertwining identity.

The coefficient endomorphisms also intertwine. For $`a\in R'`$, applying $`u_i\circ c_{T'}(a)`$ to $`b\otimes x`$ gives $`b\otimes f_i(ax)=b\otimes\phi(a)f_i(x)`$, which is the value of $`c_{S_i}(\phi(a))\circ u_i`$ on that tensor. Both maps are additive and pure tensors generate the tensor product, so the equality holds on all of $`V_{T'}`$.

Write $`Q=\sum_n a_nX^n`$ over its finite support. Then $`Q(\beta_{\rho'})`$ is the sum of $`c_{T'}(a_n)\circ\beta_{\rho'}^n`$. The two intertwining identities and additivity therefore give

```math
u_i\circ Q(\beta_{\rho'})
=\left(\sum_n c_{S_i}(\phi(a_n))\circ\beta_{\tau_i}^n\right)\circ u_i
=P(\beta_{\tau_i})\circ u_i=0.
```

The second equality uses $`\phi(Q)=P`$, since $`\phi(Q)`$ is obtained by applying $`\phi`$ to each coefficient and any term mapped to a zero coefficient contributes zero. The last equality is the annihilation hypothesis on $`\tau_i`$. Thus for each $`y\in V_{T'}`$, the vector $`Q(\beta_{\rho'})(y)`$ is killed by every $`u_i`$. Joint injectivity after base change makes that vector zero. This proves the endomorphism identity, which together with potential crystallinity says exactly that $`Q`$ [kills](../definitions/grh_is_killed_by.md) $`\beta_{s,m}`$ on $`\rho'`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Crystalline/RegularityFrobenius.lean#L175-L181)

```lean
/-- Let T' have jointly injective φ-semilinear maps, equivariant near 1 and at s, to finitely
many potentially crystalline S_i on which P = φ(Q) kills the Weil pair (s,m), j having open
image. Then T' is potentially crystalline and Q kills (s,m) on T'. -/
lemma IsKilledBy.of_jointly_injective (k : nearOne Γ ⊔ pure s ≤ F) (h : ∀ i, IsKilledBy (τ i) s m P)
    {φ Q} (e : .map φ Q = P) (hφ : ∀ i a x, f i (a • x) = φ a • f i x) : IsKilledBy ρ' s m
  Q := have a := IsAdmissible.of_jointly_injective le_rfl (h · |>.1) f (hf · |> k |>.1) hi
  ⟨a, ext fun x ↦ (exists_retraction f hi).choose_spec.injective (funext fun i ↦ .trans (by
      clear e; induction Q using recOnHorner generalizing x <;>
        simp [*, baseChange_linearFrob a hs (h i).1 _ (k (hf i))]
      induction x <;> simp [*]) (congr($((e ▸ h i :).2) (baseChange _ (f i) x)).trans (by simp)))⟩
```
