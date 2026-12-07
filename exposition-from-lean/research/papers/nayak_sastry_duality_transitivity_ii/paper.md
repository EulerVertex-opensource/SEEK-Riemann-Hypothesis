> AI-generated partial working representation in own words. The original source is authoritative; omitted material is not transcribed.

# Grothendieck Duality and Transitivity II: Traces and Residues via Verdier's isomorphism

[Original arXiv PDF](https://arxiv.org/abs/1903.01783v2), arXiv:1903.01783v2. Printed and PDF page numbers agree. This version is dated March 25, 2019 in the PDF; the arXiv version was uploaded March 22, 2019.

<!-- source-page: 11 -->

## §2.2, (2.2.1): étale comparison

For a formally étale map in $`G`$ and a bounded-below coherent complex $`F`$, the comparison $`f^*F\simeq f^\#F`$ is pseudofunctorial. Only its ordinary étale specialization is extracted.

<!-- source-page: 12 -->

## §2.4 and opening of §3.1

For pseudo-proper maps, (2.4.1) defines trace as the adjunction counit. For ordinary proper maps, torsion support functors are identities. Section 3.1 assumes the smooth map is a composite of compactifiable maps and introduces its diagonal normal bundle.

<!-- source-page: 13 -->

## §3.1, (3.1.1)–(3.1.4) and Definition 3.1.5, printed/PDF pp.12–13

Let $`f:X\to Y`$ be separated smooth of finite type between ordinary noetherian schemes, of pure relative dimension $`r\ge0`$. Use the ordinary exceptional-pullback convention. Put $`\omega_f=\bigwedge^r\Omega^1_{X/Y}`$ and $`\omega_f^\#=H^{-r}(f^!\mathcal O_Y)`$. Let $`\Delta:X\hookrightarrow X\times_YX`$ be the diagonal, $`p_1,p_2`$ the projections, and $`N_\Delta=(I_\Delta/I_\Delta^2)^\vee`$ its normal bundle. Define $`\Delta^\triangle(-)=L\Delta^*(-)\otimes^{\mathbf L}\det(N_\Delta)[-r]`$.

The pairing (3.1.1) is the composite

```math
f^!\mathcal O_Y\otimes^{\mathbf L}\det(N_\Delta)[-r]
\simeq\Delta^\triangle p_2^*f^!\mathcal O_Y
\simeq\Delta^\triangle p_1^!\mathcal O_X
\xrightarrow{\eta'_\Delta}\Delta^!p_1^!\mathcal O_X
\simeq\mathcal O_X.
```

Here the middle comparison is flat base change (2.1.1), $`\eta'_\Delta`$ is the fundamental local isomorphism (2.1.3), and the last comparison uses $`p_1\Delta=\mathrm{id}_X`$. Since $`\det(N_\Delta)=\omega_f^\vee`$, its degree-zero pairing is $`\omega_f^\#\otimes\omega_f^\vee\to\mathcal O_X`$. The induced map $`\bar v_f:\omega_f\xrightarrow{\sim}\omega_f^\#`$ defines $`v_f=\bar v_f[r]:\omega_f[r]\xrightarrow{\sim}f^!\mathcal O_Y`$. This particular map, fixed by the diagonal construction, is the Verdier isomorphism used below.

<!-- source-page: 16 -->

## Remark 3.2.4(2): restriction

The chosen Verdier map restricts to the chosen Verdier map for an open subscheme of the source. This is an explanatory context passage, with no separate result extracted.

<!-- source-page: 34 -->

## §1.3, printed/PDF p.9; §7.1, (7.1.1), p.34

For composable separated smooth finite-type maps $`X\xrightarrow fY\xrightarrow gZ`$ of ordinary noetherian schemes, with pure relative dimensions $`m,n`$, let

```math
\chi_{[g,f]}:Lf^*g^!\mathcal O_Z\otimes^{\mathbf L}_{\mathcal O_X}f^!\mathcal O_Y\longrightarrow(gf)^!\mathcal O_Z
```

be the source's canonical abstract composition map (designated as [NS1, Definition 7.2.16] in (7.1.1)). Use the specified Verdier maps. The map $`\zeta_{g,f}`$ is defined by

```math
\zeta_{g,f}=v_{gf}^{-1}\circ\chi_{[g,f]}\circ(f^*v_g\otimes v_f):
f^*\omega_g[n]\otimes^{\mathbf L}_{\mathcal O_X}\omega_f[m]\longrightarrow\omega_{gf}[m+n].
```

The pullback is ordinary on these locally free sheaves because $`f`$ is flat. This definition keeps the order of tensor factors in the source: the $`g`$ factor precedes the $`f`$ factor.

<!-- source-page: 35 -->

## Theorem 7.2.4 and (7.2.1)–(7.2.3), printed/PDF p.35; definition (7.1.1), p.34

Let $`X\xrightarrow fY\xrightarrow gZ`$ be separated smooth maps of finite type between ordinary noetherian schemes, of pure relative dimensions $`m,n\ge0`$. For the specified Verdier maps, the transform $`\zeta_{g,f}`$ of the canonical composition map is the isomorphism

```math
\varphi_{g,f}:f^*\omega_g[n]\otimes^{\mathbf L}_{\mathcal O_X}\omega_f[m]\xrightarrow{\sim}\omega_{gf}[m+n]
```

whose map on $`H^{-(m+n)}`$ is locally

```math
f^*(dt_1\wedge\cdots\wedge dt_n)\otimes(ds_1\wedge\cdots\wedge ds_m)
\longmapsto ds_1\wedge\cdots\wedge ds_m\wedge f^*(dt_1\wedge\cdots\wedge dt_n).
```

Here $`t_1,\ldots,t_n`$ and $`s_1,\ldots,s_m`$ are étale relative coordinates for $`g`$ and $`f`$. The local formula is independent of those coordinates. In particular $`m=0`$ is allowed, and that formula then sends $`f^*\beta\otimes1`$ to $`f^*\beta`$.

## Scope boundary

Theorem 7.2.4 is imported as a known general theorem, without importing or re-proving its transitive bibliography. Its dimension-zero formula is included. Equality of the particular étale Verdier map with canonical exceptional pullback is a separate length-zero diagonal deduction, not extra wording attributed to that theorem. The companion Part I supplies category context only.

<!-- source-page: 37 -->

## Theorem 7.2.4, proof structure

Case 1 determines both maps using the power-series residue trace pairing. Case 2 uses flat base change to reduce completions along sections to Case 1.

<!-- source-page: 38 -->

Case 3 passes to a fibre-product diagram, completes along the diagonal and its image, invokes Case 2, and pulls back along the diagonal section. The full proof is omitted from this partial representation.
