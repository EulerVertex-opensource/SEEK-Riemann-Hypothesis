---
type: definition
title: "Adelic coordinate flip for a sign-reversed pair"
status: draft
depends_on: [grh_std, grh_hom_signs, grh_star_coord_equiv, grh_flip_idele, grh_adelic_sum, grh_real_heis, grh_std_lattice_2, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "flipCoords"
  module: "Lib.Weil.DualPair.Flip"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/Flip.lean"
  lines: "26-34"
  statement_hash: "3d029b791a78"
  proof_hash: "cb702268a8f2"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w`$ at each infinite place $`w`$ and with a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$. Write $`I`$ for the set of infinite places, $`F=\mathbb A_{E,f}`$ for the finite adele ring, $`\widehat{\mathcal O}_E\subset F`$ for the subring of adeles integral at every finite place, and $`\mathbb A_E=\mathbb C^I\times F`$. A bar denotes complex conjugation on $`\mathbb C`$ and the involution induced by CM conjugation on $`F`$. Let $`j_E\in E`$ and $`\alpha\in F^\times`$ be the element and the finite idele supplied by the Weil datum.

Let $`n,a`$ be finite index sets, let $`s\colon n\to\mathbb Z^\times`$ and $`t,t'\colon a\to\mathbb Z^\times`$ be sign functions, and let $`c\in\widehat{\mathcal O}_E^\times`$. Assume $`\bar c c=-1`$ in $`F`$ and $`t'=-t`$ pointwise. Set $`P=a\times n`$ and $`Q=n\times a`$, with source sign the [product sign vector](grh_hom_signs.md) $`\eta=t'\otimes s`$, $`\eta(i,k)=t'_i s_k`$, on $`P`$ and target sign $`\epsilon=s\otimes t`$, $`\epsilon(k,i)=s_k t_i`$, on $`Q`$. We write $`\mathfrak F_{c,s,t}`$ for the adelic coordinate flip for this sign-reversed pair. It is an [adelic coordinate change preserving the Gaussian and reversing the finite Hermitian square](grh_std.md) for the identity of $`\mathbb C`$, running from the coordinates for $`\eta`$ to those for $`\epsilon`$.

Its three data are topological additive isomorphisms $`\phi\colon\mathbb A_E^P\to\mathbb A_E^Q`$, $`\phi_\infty\colon\mathbb C^{I\times P}\to\mathbb C^{I\times Q}`$, and $`\phi_f\colon F^P\to F^Q`$, the adelic map and its archimedean and finite parts. Writing $`X_{i,k}=((X_{i,k,w})_{w\in I},X_{i,k,f})`$ for an adelic input, their defining formulas are
```math
\begin{aligned}
(\phi X)_{k,i}&=\left((s_k t_i\,\overline{X_{i,k,w}})_{w\in I},\;c\alpha\bar\alpha^{-1}\,\overline{X_{i,k,f}}\right),\\
(\phi_\infty u)_{w,k,i}&=s_k t_i\,\overline{u_{w,i,k}},\\
(\phi_f z)_{k,i}&=c\,\overline{z_{i,k}}.
\end{aligned}
```

For a sign function $`\delta`$ on $`K\in\{P,Q\}`$, write $`\Sigma_\delta`$ for the [orthogonal-sum coordinate isomorphism](grh_adelic_sum.md). It sends $`(u,z)\in\mathbb C^{I\times K}\times F^K`$ to the adelic vector with coordinate $`((r_w u_{w,\ell})_{w\in I},\alpha z_\ell)`$ at $`\ell\in K`$, where $`r_w=(2\pi\mathrm{Im}\Phi_w(j_E))^{-1/2}`$. For such $`\delta`$, write $`\beta_\delta`$ for the archimedean bicharacter and $`G_K`$ for the Gaussian, with formulas
```math
\begin{aligned}
\beta_\delta(u,v)&=\exp\!\left(\frac12\sum_{(w,\ell)\in I\times K}\delta(\ell)\bigl(\overline{v_{w,\ell}}u_{w,\ell}-\overline{u_{w,\ell}}v_{w,\ell}\bigr)\right),\\
G_K(u)&=\exp\!\left(-\frac12\sum_{(w,\ell)\in I\times K}|u_{w,\ell}|^2\right).
\end{aligned}
```
For finite adelic vectors indexed by $`K`$, put $`\langle y,x\rangle_K=\sum_{\ell\in K}\overline{y_\ell}x_\ell`$. Let $`\psi_0(h)=\psi_f(j_E\alpha\bar\alpha h)`$, where $`\psi_f`$ is the standard finite adelic additive character, viewed as complex-valued. The factor $`1/2`$ in a finite adelic argument is the image of $`1/2\in E`$ in $`F`$.

The six required properties are compatibility with the coordinate isomorphisms, preservation of the archimedean bicharacter and Gaussian, preservation of the finite character value, negation of the finite self-pairing, and equivalence of standard lattice membership. For all $`u,v\in\mathbb C^{I\times P}`$ and $`x,y,z\in F^P`$, they are
```math
\begin{aligned}
\phi\bigl(\Sigma_\eta(u,z)\bigr)&=\Sigma_\epsilon(\phi_\infty u,\phi_f z),\\
\beta_\epsilon(\phi_\infty u,\phi_\infty v)&=\beta_\eta(u,v),\\
G_Q(\phi_\infty u)&=G_P(u),\\
\psi_0\!\left(\tfrac12\langle \phi_f y,\phi_f x\rangle_Q\right)&=\psi_0\!\left(\tfrac12\langle y,x\rangle_P\right),\\
\langle \phi_f x,\phi_f x\rangle_Q&=-\langle x,x\rangle_P,\\
\phi_f x\in\widehat{\mathcal O}_E^Q&\quad\Longleftrightarrow\quad x\in\widehat{\mathcal O}_E^P.
\end{aligned}
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/Flip.lean#L26-L34)

```lean
/-- For a unit c of Ô with c̄c = −1 and signs t′ = −t, the change of coordinates x ↦ (1, cα/ᾱ)
ε_s x* ε_t from signs t′_i s_j to signs s_j t_i. -/
noncomputable def flipCoords : Std E (.id ℂ) (homSigns t s) (homSigns s t') := by
  use starCoordEquiv (.prodComm ..) (flipIdele c ∘ homSigns t s),
    starCoordEquiv (.prodCongr 1 (.prodComm ..)) (.map (castRingHom ℂ) <| homSigns t s ·.2),
    starCoordEquiv (.prodComm ..) fun _ ↦ c.map (Ô E).subtype
  any_goals intro; erw [Submodule.smul_mem_iff' _ c]
  repeat simp_all [adelicSum, val_scaleIdele_fst, val_scaleIdele_snd, realHeis, signMatrix,
    intVectors, Finset.sum_comm (γ := a), mul_right_comm _ _ (star c.1.1), ← mul_assoc, ← cast_mul,
    mul_comm, ← psi₀_star, stdLattice, dotProduct] <;> grind [star_mul', star_one, α.mul_inv,
    star_star, star_mem_Ô]
```
