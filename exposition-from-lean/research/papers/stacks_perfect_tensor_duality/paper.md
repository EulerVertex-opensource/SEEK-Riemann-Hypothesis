> AI-generated partial working representation in own words. The original source is authoritative; omitted material is not transcribed.

# The Stacks Project: perfect tensor duality

HTML-native selection; the following markers name stable source locations, not PDF pages.

<!-- source-location: Tag 08CM, Definition 20.49.1; tag 0BCJ, Lemma 20.49.3 -->

## Definition (perfect complex on a scheme)

For a scheme $`Y`$, a complex $`K`$ of $`\mathcal O_Y`$-modules is perfect if Zariski locally it is quasi-isomorphic to a bounded complex of finite rank locally free modules. An object of the derived category $`D(\mathcal O_Y)`$ is perfect when it has such a representative. This is the scheme case of the source's definition and equivalent characterization.

<!-- source-location: Section 48.8, tag 0B6N, paragraph before Lemma 48.8.1; (48.8.0.1), tag 0A9S -->

## Definition (right-adjoint tensor comparison)

Let $`f:X\to Y`$ be a morphism of quasi-compact quasi-separated schemes. Let $`D_{\mathrm{qc}}(Y)`$ denote the derived category of $`\mathcal O_Y`$-modules with quasi-coherent cohomology, and let $`a:D_{\mathrm{qc}}(Y)\to D_{\mathrm{qc}}(X)`$ be the right adjoint of $`Rf_*`$. Write $`\epsilon:Rf_*a\to\mathrm{id}`$ for its counit. For $`K,L\in D_{\mathrm{qc}}(Y)`$ the canonical tensor comparison

```math
\chi_f(K,L):Lf^*K\otimes^{\mathbf L}_{\mathcal O_X}a(L)\longrightarrow a(K\otimes^{\mathbf L}_{\mathcal O_Y}L)
```

is adjoint to the composite of the projection isomorphism and $`\mathrm{id}_K\otimes\epsilon_L`$:

```math
Rf_*(Lf^*K\otimes^{\mathbf L}a(L))\simeq K\otimes^{\mathbf L}Rf_*a(L)\longrightarrow K\otimes^{\mathbf L}L.
```

Taking $`L=\mathcal O_Y`$ gives (48.8.0.1).

<!-- source-location: Tag 0A9T, Lemma 48.8.1 -->

## Perfect tensor factors commute with the right adjoint of derived pushforward

Let $`f:X\to Y`$ be a morphism of quasi-compact quasi-separated schemes, and $`a`$ the right adjoint of $`Rf_*:D_{\mathrm{qc}}(X)\to D_{\mathrm{qc}}(Y)`$. For $`K,L\in D_{\mathrm{qc}}(Y)`$ with $`K`$ perfect, the canonical tensor comparison is an isomorphism:

```math
Lf^*K\otimes^{\mathbf L}_{\mathcal O_X}a(L)\xrightarrow{\sim}a(K\otimes^{\mathbf L}_{\mathcal O_Y}L).
```

In particular $`Lf^*K\otimes^{\mathbf L}a(\mathcal O_Y)\xrightarrow{\sim}a(K)`$.

