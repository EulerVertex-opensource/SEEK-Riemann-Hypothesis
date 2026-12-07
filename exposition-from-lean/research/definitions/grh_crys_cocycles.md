---
type: definition
title: "The submodule of crystalline cocycles"
status: draft
depends_on: [lib_amax_bmax, lib_bloch_kato_finite_local_condition]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "crysCocycles"
  module: "Lib.PadicHodge.Crystalline.Defs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Crystalline/Defs.lean"
  lines: "53-56"
  statement_hash: "79cc77849ac2"
  proof_hash: "16376db6356d"
---

## Statement

Let $`p`$ be a prime, let $`\Gamma`$ be a group, and let $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ be a group homomorphism with open image. Let $`R`$ be a commutative $`\mathbb Z_p`$-algebra, and let $`T`$ be an $`R`$-module equipped with a $`\mathbb Z_p`$-module structure compatible with the $`R`$-action, so that $`z(rv)=(zr)v`$ for $`z\in\mathbb Z_p`$, $`r\in R`$, and $`v\in T`$. Let $`\rho`$ be an $`R`$-linear representation of $`\Gamma`$ on $`T`$.

Write $`B=B_{\mathrm{cris}}=B^+[1/\mu]`$ for [Colmez's period ring](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) $`B_{\max}`$, where $`B^+=A_{\max}[1/p]`$ and the localization inverts the image of the element $`\mu=[\varepsilon]-1\in A_{\inf}`$. The Galois group $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ acts on $`B`$ by $`\mathbb Z_p`$-linear unital ring automorphisms constructed as follows. The continuous Galois action of $`G_p`$ on $`\mathcal O_C`$ (fixing $`\mathbb Z_p`$) induces a ring-automorphism action on the tilt $`\mathcal O_C^\flat=\varprojlim_{x\mapsto x^p}\mathcal O_C/p\mathcal O_C`$ (fixing $`\mathbb F_p`$), and hence by Witt functoriality an action on $`A_{\inf}=W(\mathcal O_C^\flat)`$ fixing $`\mathbb Z_p=W(\mathbb F_p)`$ pointwise. Because Fontaine's map $`\theta\colon A_{\inf}\to\mathcal O_C`$ is $`G_p`$-equivariant, every $`h\in G_p`$ preserves $`\ker\theta=\xi A_{\inf}`$ (where $`\xi`$ is the generator of $`\ker\theta`$ in [Colmez's](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) $`B_{\max}`$), so $`h(\xi)=u_h\xi`$ for a unit $`u_h\in A_{\inf}^\times`$. Consequently $`h`$ extends uniquely to a ring automorphism of $`A_{\inf}[\xi/p]\subseteq A_{\inf}[1/p]`$ (sending $`\xi/p`$ to $`u_h(\xi/p)`$), preserves $`p^nA_{\inf}[\xi/p]`$ for every $`n\ge 1`$, and passes to a $`p`$-adically continuous $`\mathbb Z_p`$-algebra automorphism of the $`p`$-adic completion $`A_{\max}`$, and upon inverting $`p`$ to a $`\mathbb Z_p`$-algebra automorphism of $`B^+=A_{\max}[1/p]`$. By [Frobenius and Galois action on Fontaine's element](../library/colmez_theorie_iwasawa_representations/assets/lib_t_frobenius_galois_amax.md) $`t`$ in $`A_{\max}`$, we have $`h(t)=\chi(h)t`$ in $`A_{\max}`$ for every $`h\in G_p`$, where $`t=\log[\varepsilon]`$ and $`\chi(h)\in\mathbb Z_p^\times`$. Since $`t/\mu`$ is a unit in $`A_{\max}`$ (by [Colmez's](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) $`B_{\max}`$), we have $`B=B^+[1/\mu]=B^+[1/t]`$, and the image of $`h(t)=\chi(h)t`$ in $`B`$ is a unit. By the universal property of localization at $`t`$, each $`h\in G_p`$ extends uniquely to a $`\mathbb Z_p`$-linear unital ring automorphism of $`B`$ (with the identity and composition laws following from uniqueness on $`B^+`$). Pulling this $`G_p`$-action back along $`j\colon\Gamma\to G_p`$ defines the action of $`g\in\Gamma`$ on $`B`$ by $`\mathbb Z_p`$-linear unital ring automorphisms. Since $`\rho(g)`$ is $`R`$-linear and the $`\mathbb Z_p`$- and $`R`$-actions on $`T`$ are compatible, $`\rho(g)`$ is also $`\mathbb Z_p`$-linear. On $`B\otimes_{\mathbb Z_p}T`$, let $`D_g`$ be the $`\mathbb Z_p`$-linear map determined by $`D_g(b\otimes v)=(j(g)\cdot b)\otimes\rho(g)v`$; this is the tensor product of the action of $`j(g)`$ on $`B`$ with $`\rho(g)`$.

We write $`Z^1_f(T)`$ for the $`R`$-submodule of the module of all functions $`\Gamma\to T`$ (with pointwise operations) whose underlying set is

```math
Z^1_f(T)=\bigl\{c\colon\Gamma\to T\mid \exists y\in B\otimes_{\mathbb Z_p}T,\ \forall g\in\Gamma,\quad 1\otimes c(g)=D_g(y)-y\bigr\};
```

when $`T`$ is $`p`$-torsion-free (for instance, when $`T`$ is free over $`\mathbb Z_p`$), we call $`Z^1_f(T)`$ the submodule of crystalline cocycles of $`\rho`$.

This subset is indeed an $`R`$-submodule of $`\Gamma\to T`$. The zero function has witness $`0`$, and the sum of functions with witnesses $`y`$ and $`y'`$ has witness $`y+y'`$. If $`c`$ has witness $`y`$ and $`a\in R`$, then the multiplication map $`m_a(v)=av`$ is $`\mathbb Z_p`$-linear (as $`R`$ is commutative and $`z(rv)=(zr)v`$), so $`\mathrm{id}_B\otimes m_a`$ is a $`\mathbb Z_p`$-linear endomorphism of $`B\otimes_{\mathbb Z_p}T`$; it commutes with $`D_g`$ because $`\rho(g)`$ is $`R`$-linear, and applying it to $`1\otimes c(g)=D_g(y)-y`$ shows that $`ac`$ has witness $`(\mathrm{id}_B\otimes m_a)(y)`$.

Note that the definition applies to an arbitrary $`R`$-module $`T`$ without assuming $`T`$ is $`p`$-torsion-free or imposing the $`1`$-cocycle identity directly. When $`T`$ has $`p`$-torsion, elements of $`Z^1_f(T)`$ need not be $`1`$-cocycles: for example, if $`pT=0`$ (such as $`R=T=\mathbb F_p`$), then $`B\otimes_{\mathbb Z_p}T=0`$ because $`p`$ is invertible in $`B`$, so every function $`c\colon\Gamma\to T`$ (including nonzero constant maps, which fail $`c(1)=0`$) belongs to $`Z^1_f(T)`$ with witness $`0`$. By contrast, when $`T`$ is $`p`$-torsion-free (in particular, when $`T`$ is free over $`\mathbb Z_p`$ or is a $`\mathbb Q_p`$-vector space), the canonical map $`v\mapsto 1\otimes v\colon T\to B\otimes_{\mathbb Z_p}T`$ is injective: it factors as $`T\to\mathbb Q_p\otimes_{\mathbb Z_p}T\to B\otimes_{\mathbb Z_p}T`$, where the first map is localization at $`p`$ (injective because $`T`$ is $`p`$-torsion-free) and the second is injective because $`B`$ is a nonzero $`\mathbb Q_p`$-algebra (for instance, it embeds into the de Rham period field $`B_{\mathrm{dR}}`$), so $`\mathbb Q_p\hookrightarrow B`$ splits as a map of $`\mathbb Q_p`$-vector spaces. Since $`j`$ and $`\rho`$ are group homomorphisms and $`j(g)`$ fixes $`1\in B`$, we have $`D_{gh}=D_g\circ D_h`$, $`D_1=\mathrm{id}`$, and $`D_g(1\otimes v)=1\otimes\rho(g)v`$; hence any $`c\in Z^1_f(T)`$ with witness $`y`$ satisfies $`1\otimes c(1)=D_1(y)-y=0`$ and

```math
1\otimes c(gh)=D_g(D_h(y)-y)+(D_g(y)-y)=D_g(1\otimes c(h))+1\otimes c(g)=1\otimes\bigl(c(g)+\rho(g)c(h)\bigr)
```

for all $`g,h\in\Gamma`$. By injectivity of $`v\mapsto 1\otimes v`$, every $`c\in Z^1_f(T)`$ satisfies $`c(1)=0`$ and the $`1`$-cocycle identity $`c(gh)=c(g)+\rho(g)c(h)`$ whenever $`T`$ is $`p`$-torsion-free.


## Relation to the standard definition

Suppose that $`j`$ is an isomorphism of topological groups onto $`G_K`$, where $`K`$ is the fixed field of $`j(\Gamma)`$, and that $`R=\mathbb Q_p`$ and $`T=V`$ is a $`p`$-adic representation of $`G_K`$. Because $`p`$ is invertible in $`B`$, we have a canonical isomorphism $`B\otimes_{\mathbb Z_p}V\cong B\otimes_{\mathbb Q_p}V`$. Then a continuous cocycle $`c\colon\Gamma\to V`$ lies in $`Z^1_f(V)`$ exactly when it represents a class of $`H^1_f(K,V)`$ in [The Bloch–Kato finite local condition](../library/bloch_lfunctions_tamagawa_numbers/definitions/lib_bloch_kato_finite_local_condition.md) $`H^1_f`$, although $`B=B_{\max}`$ is used here in place of Fontaine's crystalline period ring $`B^{\mathrm{Fon}}_{\mathrm{cris}}`$. Indeed, by [the equivariant inclusions between Fontaine's crystalline period ring](../library/colmez_theorie_iwasawa_representations/assets/lib_colmez_bcris_into_bmax.md) and $`B_{\max}`$, one has $`\varphi(B_{\max})\subseteq B^{\mathrm{Fon}}_{\mathrm{cris}}\subseteq B_{\max}`$; hence any witness in $`B^{\mathrm{Fon}}_{\mathrm{cris}}\otimes_{\mathbb Q_p}V`$ is a witness in $`B_{\max}\otimes_{\mathbb Q_p}V`$, and conversely if $`y\in B_{\max}\otimes_{\mathbb Q_p}V`$ is a witness for $`c`$, then $`(\varphi\otimes1)(y)`$ is a witness lying in $`B^{\mathrm{Fon}}_{\mathrm{cris}}\otimes_{\mathbb Q_p}V`$, since $`\varphi`$ is $`\mathbb Q_p`$-linear, commutes with the Galois action, fixes $`1`$, and maps $`B_{\max}`$ into $`B^{\mathrm{Fon}}_{\mathrm{cris}}`$. Similarly, for a $`G_K`$-stable $`\mathbb Z_p`$-lattice $`T\subseteq V`$, we have $`B\otimes_{\mathbb Z_p}T\cong B\otimes_{\mathbb Q_p}V`$, so a continuous cocycle $`c\colon\Gamma\to T`$ lies in $`Z^1_f(T)`$ if and only if its class lies in $`H^1_f(K,T)`$; by contrast, for a $`p`$-torsion quotient $`T/p^mT`$ ($`m\ge1`$), $`Z^1_f(T/p^mT)`$ consists of all functions $`\Gamma\to T/p^mT`$ rather than the cocycles representing $`H^1_f(K,T/p^mT)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Crystalline/Defs.lean#L53-L56)

```lean
/-- Z_f(T), the R-module of maps c: Γ → T such that some y in B⊗T has 1⊗c(g) = gy − y for all g;
for T free over Z_p, the crystalline cocycles. -/
def crysCocycles : Submodule R (Γ → T) :=
  ⟨⟨⟨{c | ∃ y, ∀ g, 1 ⊗ₜ c g = tensorAction Bcris (toGp g) (ρ g) y - y}, fun ⟨y, _⟩ ↦
  .imp' (y + ·) (by simp [tmul_add]; grind)⟩, 0, by simp⟩, fun a _ ⟨y, e⟩ ↦ ⟨y.map 1 (a • .id),
  (congr(map 1 (a • .id) $(e ·)).trans (by simp [tensorAction, map_map, LinearMap.comp]))⟩⟩
```
