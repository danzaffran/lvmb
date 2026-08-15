# LVMB manifolds: chambers & virtual chambers

An interactive demo of LVMB manifolds in the case m = 1.

You place n points in the plane. The app finds every chamber they admit and shows you, live
as you drag them, the resulting manifold — for realizable and virtual chambers alike.

**Live:** <https://lvmb.vercel.app>

A single self-contained `index.html`. No build step, no dependencies except KaTeX from a CDN.

## Controls

| | |
|---|---|
| **Drag a point** | Everything recomputes in real time |
| **Click in the plane** | Jump to the chamber containing that spot |
| **Click a card** in the bottom strip | Select any chamber, including virtual ones |
| `–` / `+`, or `[` / `]` | Change n (range 4–9) |
| `↺`, or `r` | Reset to a regular n-gon |
| Slider on each corner panel | Font size for that panel |
| `A−` / `A+` | Font size for the info panel |
| Drag the divider above the strip | Resize the chamber strip |

While you drag a point, the selected chamber is tracked and only switches when a wall
crosses it — so the formulas update smoothly instead of jumping.

## What you're looking at

**Triangles** — the chamber. Each is three of your points; only their sides are drawn, and
the shading darkens where they overlap.

**Bright green region** — where all the triangles meet. If it's there the chamber is
*realizable*, and any point inside it serves as a center. If it's missing the chamber is
*virtual*: still perfectly good combinatorially, but no center exists for this particular
placement of the points. You can select virtual chambers from the bottom strip, and the app
gives them a manifold too.

**Magenta points** — *indispensable*: they belong to every triangle of the chamber.

**Bottom strip** — every chamber, green-dotted for realizable, orange for virtual, listed
with its triangles. Counts of each are in the info panel, next to n.

**Four corners** — clockwise from top left: the action; the manifold Z; the fibration of Z
over N; and the open set U, written out explicitly for the chamber you have selected.

## Reference

Conventions follow Battaglia–Zaffran, *Foliations modeling nonrational simplicial toric
varieties* ([arXiv:1108.1637](https://arxiv.org/abs/1108.1637)).

## License

MIT — see [LICENSE](LICENSE).
