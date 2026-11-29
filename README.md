# Perfect Squares Spiral

An interactive 3D visualization of the Pythagorean lattice lifted onto a cone — and the number theory that lives there, from sums of two squares to the units of the [Gaussian](https://en.wikipedia.org/wiki/Gaussian_integer) and [Eisenstein](https://en.wikipedia.org/wiki/Eisenstein_integer) integers.

![Perfect Squares Spiral](docs/hero.png)

**Live:** `index.html` (single self-contained file), or enable GitHub Pages → `https://displague.github.io/perfect-squares-spiral/`.

---

## The construction

Every integer pair `(x, y)` maps to a 3D point `(x, √(x²+y²), y)`, so **height = hypotenuse**. All points live on a right circular cone (`height = radius`), a [conical spiral](https://en.wikipedia.org/wiki/Conical_spiral).

- **Gold — spine points.** Where `x² + y² = n²` the height is an exact integer `n` and the point lands on a ring. These are the [Pythagorean triples](https://en.wikipedia.org/wiki/Pythagorean_triple) and their reflections/multiples.
- **Cyan — imperfect sums.** Every other pair has irrational height `√(x²+y²)`, floating between rings.
- **Blue — conical helix spine.** The [Archimedean spiral](https://en.wikipedia.org/wiki/Archimedean_spiral) `r = θ` lifted onto the cone.

---

## Why four arms? — the units of ℤ[i]

<img src="docs/four-arms.png" width="100%">

Look straight down the axis and you see the integer lattice ℤ², with four dense gold arms. The arm count is **not** arbitrary — it is a hard algebraic fact:

- The four **semi-axes** `(±n,0), (0,±n)` satisfy `a²+b² = n²` for *every* `n`, so each is a solid line of gold points.
- The **diagonals** `(±a,±a)` give `2a²`, a square only at the origin — so no diagonal arm forms (`2` is not a perfect square).
- The map `(a,b) ↦ (−b,a)` is **multiplication by `i`** in ℤ[i]: an order-4 rotation preserving the gold set. The group `{1, i, −1, −i}` is exactly the group of [**units of the Gaussian integers**](https://en.wikipedia.org/wiki/Gaussian_integer#Euclidean_division), and it has order 4.

So **4 = |ℤ[i]ˣ|**, the number of units — equivalently the 4-fold rotational symmetry of the square lattice. The same 4 recurs in [Fermat's theorem on sums of two squares](https://en.wikipedia.org/wiki/Fermat%27s_theorem_on_sums_of_two_squares) (`p` is a sum of two squares iff `p ≡ 1 mod 4`) and in [Jacobi's two-square formula](https://en.wikipedia.org/wiki/Sum_of_squares_function#r2(n)) `r₂(n) = 4(d₁ − d₃)`. One number, one cause.

---

## Six arms — press `H` (Eisenstein ℤ[ω])

<table>
<tr>
<td width="50%"><img src="docs/four-arms.png" width="100%"><br><em>ℤ[i] — square lattice, 4 arms</em></td>
<td width="50%"><img src="docs/six-arms.png" width="100%"><br><em>ℤ[ω] — hexagonal lattice, 6 arms</em></td>
</tr>
</table>

Run the identical construction on the [**Eisenstein integers**](https://en.wikipedia.org/wiki/Eisenstein_integer) `ℤ[ω]`, `ω = e^{2πi/3}` — a triangular lattice. The norm becomes the [Löschian number](https://oeis.org/A003136) `a² − ab + b²`, and the units are `{±1, ±ω, ±ω²}`, of order 6 → **six arms**.

The arm count is **literally `|𝒪ˣ|`**, the order of the ring's unit group, and for rings of integers of imaginary quadratic fields the only possible values are:

| Ring | Units | Arms | Split-prime law |
|---|---|---|---|
| Gaussian ℤ[i] | `{±1, ±i}` | **4** | `p ≡ 1 (mod 4)` |
| Eisenstein ℤ[ω] | `{±1, ±ω, ±ω²}` | **6** | `p ≡ 1 (mod 3)` |
| generic ℤ[√−d], `d>3` | `{±1}` | **2** | — |

The hexagonal view also flips the splitting law from mod 4 to **mod 3** — visible in the `G` (ring primes) overlay.

---

## Twist tension — `[` `]` and `\` (parastichies)

<table>
<tr>
<td width="50%"><img src="docs/twist.png" width="100%"><br><em>τ = 0.12</em></td>
<td width="50%"><img src="docs/twist-strong.png" width="100%"><br><em>τ = 0.25 — arms shear into spiral families</em></td>
</tr>
</table>

Re-wind the angle by `θ ↦ θ + τ·r` and the straight arms shear into spirals. The number of visible arms is now a **[Diophantine](https://en.wikipedia.org/wiki/Continued_fraction) fingerprint of the twist**: like the [parastichies](https://en.wikipedia.org/wiki/Phyllotaxis) of a sunflower ([Fermat's spiral](https://en.wikipedia.org/wiki/Fermat%27s_spiral) / the [golden angle](https://en.wikipedia.org/wiki/Golden_angle)), rational twists `p/q` show `q` straight arms, and the arm families that dominate are the **continued-fraction convergents** of `τ`. The default picture (`τ = 0`) is the degenerate case where the twist locks to the lattice's own 4- or 6-fold symmetry.

---

## The number-theory overlays

Hotkeys toggle each; hover a gold point for coordinates, norm, primitive triple, ring population, and factorization.

### `F` — Factorization fingerprint
![fingerprint](docs/fingerprint.png)

Each ring is recolored by its population `P(n) = r₂(n²) = 4(d₁ − d₃)` — the [sum-of-squares function](https://en.wikipedia.org/wiki/Sum_of_squares_function), a divisor count. Indigo rings are **sparse** (prime-like); hot magenta rings are **rich in primes ≡ 1 mod 4**. A prime `p ≡ 1 (mod 4)` sits at `P = 12`, a prime `q ≡ 3 (mod 4)` at `P = 4`. The signal is real — but reading it still costs an `O(√N)` ring scan.

### `G` — Gaussian / Eisenstein primes
![primes](docs/primes.png)

The multiplicative atoms of the ring. **Emerald** = split primes (norm is a rational prime); **orange** = inert primes (`q ≡ 3 mod 4` in ℤ[i], `q ≡ 2 mod 3` in ℤ[ω]). A prime `p ≡ 1 mod 4` is *absent* as an integer — it splits `p = (a+bi)(a−bi)`, and its two emerald factors are exactly why `p` is a sum of two squares. See [Gaussian integer § primes](https://en.wikipedia.org/wiki/Gaussian_integer#Gaussian_primes).

### `E` — Euler factorization *(hover, square lattice)*
Two representations `N = n² = a²+b² = c²+d²` → `gcd(a+bi, c+di)` in ℤ[i] splits `N`. This is [Euler's factorization method](https://en.wikipedia.org/wiki/Euler%27s_factorization_method), run live and verified. The panel also reports the ring-scan cost — the reason this is descriptive, not an attack (see below).

### `M` — Triangle map *(hover)*
The right triangle for a point plus every other pair sharing its hypotenuse — all representations of `n²` as a sum of two squares, i.e. its [Gaussian factorization](https://en.wikipedia.org/wiki/Fermat%27s_theorem_on_sums_of_two_squares).

### `P` — Primitive chains
![chains](docs/chains.png)

Along each ray, Pythagorean points are integer multiples of a **primitive** triple (the "power pellet"); the 3D spacing between consecutive multiples is constant, `c₀√2`.

### `L` — Arc length *(hover)*
Helix arc length `L(T) = (T/2)√(2+T²) + ln(T+√(2+T²)) − ln√2`, radial deviation, and the gap between neighboring Pythagorean rings.

### `C` — Interior (timelike) & `I` — Imaginary cone
<table>
<tr>
<td width="50%"><img src="docs/interior.png" width="100%"><br><em>C — timelike interior</em></td>
<td width="50%"><img src="docs/imaginary.png" width="100%"><br><em>I — the mirror (imaginary) cone</em></td>
</tr>
</table>

The cone surface is the mathematical [**light cone**](https://en.wikipedia.org/wiki/Light_cone): on it, `n² = a²+b²` (null); inside, `n² > a²+b²` (timelike, causal); outside, spacelike. `I` reflects the lattice through the apex via complex coordinates `(ia, ib)`, giving the full [Minkowski](https://en.wikipedia.org/wiki/Minkowski_space) double-cone.

### `A` — Archimedean & `T` — Spiral of Theodorus
![theodorus](docs/theodorus.png)

`A` draws the flat [Archimedean](https://en.wikipedia.org/wiki/Archimedean_spiral) shadow `r = θ/(2π)`. `T` builds the [**Spiral of Theodorus**](https://en.wikipedia.org/wiki/Spiral_of_Theodorus) from chained unit-leg right triangles (`Δθ_k = arctan(1/√k)`); at `k = n²` it lands exactly on ring `n`, and its inter-ring angular gap → 2 rad.

---

## The prime wave — press `W`: what the fingerprint can and can't see

![prime wave](docs/prime-wave.png)

The bands growing outward are the [sum-of-squares function](https://en.wikipedia.org/wiki/Sum_of_squares_function) `P(n) = r₂(n²) = 4·∏(2b_p + 1)` over split primes `p ≡ 1 (mod 4)` dividing `n` — the factorization fingerprint, sampled ring by ring. It is tempting to read the primes off this wave. The `W` overlay shows exactly how far that works. It classifies every integer ring:

- 🟢 **visible prime** — `n` is prime **and** `≡ 1 (mod 4)`: it splits in ℤ[i], `p = (a+bi)(a−bi)`, and lights its ring (`P = 12`).
- 🔴 **hidden / inert prime** — `n` is prime **and** `≡ 3 (mod 4)`: it stays prime in ℤ[i] and contributes nothing beyond the baseline `P = 4`. The overlay draws it in red on its otherwise-dark ring so you can see the primes the wave misses.
- 🟠 **impostor** — `n` is composite but has the ring population of a single split prime (`10, 15, 20, 26, 30, …`).

### What you can observe

- A roughly **1 : 1 alternation** of green and red primes up the axis. By [Dirichlet](https://en.wikipedia.org/wiki/Dirichlet%27s_theorem_on_arithmetic_progressions), primes split evenly between `≡1` and `≡3 (mod 4)`, so the wave sees **about half of all primes**.
- The lit rings **thin outward** at the [Landau–Ramanujan](https://en.wikipedia.org/wiki/Landau%E2%80%93Ramanujan_constant) rate `≈ K/√(ln N)`, `K ≈ 0.7642` — the density of integers expressible as a sum of two squares.
- Press `H`: in the Eisenstein ring the split law rotates to `≡ 1 (mod 3)`, and a different half of the primes becomes visible.

### What it means

The wave is a genuine analytic object. Its Dirichlet series is `∑ r₂(n) n^{-s} = 4 ζ(s) L(s, χ₄) = 4 ζ_{ℚ(i)}(s)`, the [Dedekind zeta function](https://en.wikipedia.org/wiki/Dedekind_zeta_function) of ℚ(i); its radial average is the [Gauss circle problem](https://en.wikipedia.org/wiki/Gauss_circle_problem) and the fluctuation is that problem's error term. The primes **are** encoded here — in the zeros of that `ζ·L` — so the wave genuinely predicts prime *statistics*: how many, how dense, with what error.

### What it does **not** mean

- It is **not** a primality test. A lit ring (`P = 12`) is a prime *or* an impostor like `10 = 2·5`; green vs. orange can only be separated by already knowing the factorization.
- It is **blind to half the primes.** Every `q ≡ 3 (mod 4)` prime is indistinguishable from `9 = 3²` or `21 = 3·7`. No amount of looking at this wave recovers them.
- It gives **no shortcut to the primes.** `P(n)` is computed *forward* from the factorization, so reading primes off it is circular — the same `O(√N)` wall as everywhere else. It predicts the *distribution* ([Prime Number Theorem](https://en.wikipedia.org/wiki/Prime_number_theorem) / [Chebotarev](https://en.wikipedia.org/wiki/Chebotarev_density_theorem) regime), never the cheap *location* of a prime.

> One caution the overlay also makes visible: part of the "wave" is **optical** — evenly spaced rings beat against the pixel grid into [moiré](https://en.wikipedia.org/wiki/Moir%C3%A9_pattern) ripples. The arithmetic is in *which* rings light up, not in the smoothness of the bands.

---

## Controls

| Input | Action |
|---|---|
| Hover | Inspect nearest point (nearest-to-camera wins on overlap) |
| Drag | Orbit · **Scroll** zoom (lattice regenerates deeper) · **Dbl-click** resume auto-rotate |
| `I M L P C A T F G E W` | Toggle overlays (see above) |
| `H` | Toggle square ℤ[i] ↔ hexagonal ℤ[ω] |
| `[` `]` `\` | Twist tension −/+ / reset |

---

## On the cryptography question

The picture renders genuine factorization structure — ring multiplicity reflects how `n` factors in the Gaussian integers, and two distinct sum-of-two-squares representations yield a factor via [Euler's method](https://en.wikipedia.org/wiki/Euler%27s_factorization_method). ℤ[i] and its generalizations are where the best classical factoring, the [General Number Field Sieve](https://en.wikipedia.org/wiki/General_number_field_sieve), lives.

But it is **descriptive, not algorithmic**. Finding a second representation of a large `N` still costs an `O(√N)` ring scan — exponential in bit length. The structure cryptography actually exploits is the [congruence of squares](https://en.wikipedia.org/wiki/Congruence_of_squares) `x² ≡ y² (mod N)`, a cousin of the Pythagorean sum, not the same object. Reparametrizing (hexagonal, twisted) relocates where structure is *legible* — it never shrinks the search. The overlays show the cost next to the signal on purpose.

---

## Programmatic API

For demos and deterministic screenshots, the page exposes a small global:

```js
viz.setView({theta, phi, R});  // camera (also stops auto-rotate)
viz.key('f');                  // toggle a hotkey overlay
viz.setLattice('eisenstein');  // 'square' | 'eisenstein'
viz.setTwist(0.12);            // twist tension τ
viz.reset();                   // clear overlays, back to square/τ=0
viz.state();                   // current mode + active overlays
```

The screenshots in `docs/` were generated headlessly through this API.

---

## Tech

Single self-contained `index.html`. [three.js](https://threejs.org/) r128 via CDN, no build step. Lattice enumeration, Gaussian-integer gcd, and all number-theory helpers are in the inline script. The geometry regenerates on zoom and on lattice/twist changes.

## License

MIT — see [LICENSE](LICENSE).
