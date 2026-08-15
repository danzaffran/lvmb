# LVMB manifolds: chambers & virtual chambers

An interactive artifact for the $m=1$ LVMB (López de Medrano–Verjovsky–Meersseman–Bosio)
construction: a configuration of exponents
$\Lambda_1,\dots,\Lambda_n\in\mathbb C$ determines a holomorphic $\mathbb C$-action on
$\mathbb{CP}^{n-1}$,

$$
t\cdot[z_1:\cdots:z_n]=[e^{\Lambda_1t}z_1:\cdots:e^{\Lambda_nt}z_n],
$$

and the app computes, in real time as you drag the $\Lambda_i$, the open set $U$ on which
the action is free and proper, the compact complex manifold $N=U/\mathbb C$, and the
diffeomorphism type of the moment-angle manifold $Z$ — for **realizable and virtual
chambers alike**.

**Live:** <https://lvmb.vercel.app>

Single self-contained `index.html`. No build step, no dependencies except KaTeX from a CDN.

## Conventions

Notation follows **Battaglia–Zaffran**, *Foliations modeling nonrational simplicial toric
varieties* ([arXiv:1108.1637](https://arxiv.org/abs/1108.1637)):

- bases $E_\alpha^c\subset\lbrace 1,\dots,n\rbrace$ of size $2m+1=3$ — the **triangles**;
- a **virtual chamber** is the collection $\mathcal E=\lbrace E_\alpha^c\rbrace$;
- it is **realizable** $\iff\bigcap_\alpha\operatorname{int}P_\alpha\neq\varnothing$,
  where $P_\alpha=\operatorname{conv}(\Lambda_i)_{i\in E_\alpha^c}$ (regularity criterion #4);
- **walls** are the lines through pairs of points;
- a point is **indispensable** iff its index lies in every base.

## The open set $U$

$$
U=\bigcup_{E^c\in\mathcal E}\lbrace z: z_i\neq0\ \ \forall i\in E^c\rbrace
 \;=\;\bigcup_{\lbrace i,j,k\rbrace\in\mathcal E}\lbrace z_iz_jz_k\neq0\rbrace
$$

The app prints this expansion explicitly for the selected chamber. Note this is a **union
indexed by the bases** — the complement is a coordinate-subspace arrangement indexed not by
bases but by the *minimal transversals* of $\mathcal E$ (Alexander duality), so the two
index sets must not be confused. Crucially the definition never mentions a center $\nu$,
which is what lets it apply verbatim to virtual chambers.

## Topology

The López de Medrano partition (*Topology of the intersection of quadrics in* $\mathbb R^n$,
Thms 1–2) splits $\lbrace 1,\dots,n\rbrace$ into $k$ classes of sizes $(n_1,\dots,n_k)$ with $k$ odd;
with $k=2l+1$ and $d_i=n_i+\cdots+n_{i+l-1}$, applied in **doubled (complex)** form:

$$
k=1:\ Z=\varnothing\qquad
k=3:\ Z=\prod_{i=1}^{3}S^{2n_i-1}\qquad
k\ge5:\ Z=\\#_i\,S^{2d_i-1}\times S^{2n-2d_i-2}
$$

and $N\approx Z/S^1$, the diagonal Hopf circle acting freely (cf. Meersseman; Panov
[arXiv:2411.03366](https://arxiv.org/abs/2411.03366)), so $S^1\hookrightarrow Z\to N$ is a
principal bundle.

### Virtual chambers get a topology too

The partition is computed **combinatorially**: $i\sim j$ iff no triangle of the chamber
contains both $i$ and $j$. For a realizable chamber this agrees with the geometric
definition (the triangles containing $\nu$ *are* the triangles of the chamber), but it needs
no center — so it is defined for every virtual chamber.

This is legitimate because of **Bosio**: for $m=1$, every virtual chamber becomes realizable
after a deformation of the $\Lambda_i$, so its combinatorial type is that of a genuine
chamber and the López de Medrano answer applies. Equivalently, under Gale duality this is
**Mani's theorem** — every simplicial $d$-sphere with at most $d+4$ vertices is polytopal —
and $m=1$ lands exactly on that bound.

The bound is sharp, so this convenience is special to $m=1$: for $m\ge2$ there are
*permanently* virtual chambers (via starshaped non-polytopal spheres such as Barnette's),
and by Ishida's theorem those give LVMB manifolds admitting no transverse Kähler structure,
hence not LVM.

## Using it

- **Drag** any $\Lambda_i$ — topology updates live, the selected chamber is tracked by its
  center and switches only when a wall crosses it.
- **Click** anywhere in the plane to select the realizable chamber containing that point.
- **Click a card** in the bottom strip to select any chamber, realizable or virtual.
- **`n`** via the `–` / `+` buttons or the `[` and `]` keys; `↺` or `r` resets to a regular
  $n$-gon. Range $4\le n\le9$.
- Each of the four corner panels has its own **font-size slider**; the bottom-left info
  panel has `A−`/`A+`.

The four corners show the $\mathbb C$-action (top left), $Z$ (top right),
$U\to N=U/\mathbb C$ with the explicit union (bottom left), and the fibration
$Z\xrightarrow{S^1}N$ (bottom right). On the canvas, only the sides of the current
chamber's triangles are drawn, with additive overlap-shading; the bright green region is
$\bigcap_\alpha P_\alpha$ — present iff realizable. Indispensable points glow magenta.

Chambers are enumerated by breadth-first search over the **link-free bistellar flip graph**.

## Verified

Checked against the live build:

| $n$ | chambers | realizable | virtual |
|----:|---------:|-----------:|--------:|
| 4 | 4 | 4 | 0 |
| 5 | 11 | 11 | 0 |
| 6 | 26 | 25 | 1 |
| 7 | 57 | 50 | 7 |
| 8 | 120 | 91 | 29 |
| 9 | 247 | 154 | 93 |

(for the regular $n$-gon starting configuration; virtual chambers first appear at $n=6$).
Every chamber at every $n$ in this range has odd $k$, as it must.

Spot checks: the central chamber gives $\\#_5\,S^3\times S^4$ for the pentagon and
$\\#_7\,S^5\times S^6$ for the heptagon. The unique virtual chamber at $n=6$ is the
octahedron $\lbrace 135,136,145,146,235,236,245,246\rbrace$, with classes
$\lbrace 1,2\rbrace,\lbrace 3,4\rbrace,\lbrace 5,6\rbrace$ and $Z=S^3\times S^3\times S^3$ — matching the central realizable
chamber, exactly as Bosio's deformation predicts.

## Deploy

Static; no build step. Deploy this folder as the project root (or set **Root Directory** to
it) and the platform serves `index.html` directly.

## License

MIT — see [LICENSE](LICENSE).
