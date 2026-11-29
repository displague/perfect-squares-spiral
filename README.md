# Perfect Squares Spiral

An interactive 3D visualization of the Pythagorean lattice lifted onto a cone, and the number-theoretic structure that lives there.

**Live:** open `index.html`, or enable GitHub Pages and visit `https://displague.github.io/perfect-squares-spiral/`.

![perfect squares spiral](docs/screenshot.png)

## The construction

Every integer coordinate pair `(x, y)` maps to a 3D point

```
(x, √(x²+y²), y)
```

so the height is the hypotenuse `z = √(x²+y²)`. All points therefore lie on the surface of a right circular cone (`height = radius`).

- **Gold — Pythagorean points.** Where `x² + y² = n²` the height snaps to an exact integer `n`, landing on a glowing ring. These are the Pythagorean triples and their reflections/multiples: `(3,4)→5`, `(5,12)→13`, `(8,15)→17`, …
- **Cyan — imperfect sums.** Every other lattice pair has an irrational height `√(x²+y²)`, floating *between* the integer rings.
- **Blue — conical helix.** The Archimedean spiral `r = θ` lifted onto the cone (`r = θ = y`), the widening "spine."

## Controls

| Input | Action |
|-------|--------|
| Hover | Inspect nearest point (nearest-to-camera wins on overlap) |
| Drag | Orbit |
| Scroll | Zoom — the lattice **regenerates deeper** as you pull out (up to z ≈ 200) |
| Double-click | Resume auto-rotation |

Hover a gold point to read its coordinates, exact `z`, primitive triple, factorization of `n`, and ring population.

## Overlays (hotkeys)

| Key | Overlay | What it shows |
|-----|---------|---------------|
| `I` | Imaginary cone | Complex coords `(ia, ib)` give `z = i√(a²+b²)` — the mirror cone below the apex, i.e. the full Minkowski light cone (causal past). |
| `M` | Triangle map *(hover)* | The right triangle for the hovered point, plus every other integer pair sharing its hypotenuse `n` — all ways to write `n²` as a sum of two squares (Gaussian factorization in ℤ[i]). |
| `L` | Arc length *(hover)* | Helix arc length `L(T) = (T/2)√(2+T²) + ln(T+√(2+T²)) − ln√2`, radial deviation, and the gap to neighboring Pythagorean rings. |
| `P` | Primitive chains | Along each ray from the origin, Pythagorean points are integer multiples of a **primitive** triple ("power pellet"); 3D spacing is constant `= c₀√2`. |
| `C` | Interior (timelike) | Lattice points with `n² > a²+b²` — inside the light cone (timelike / causal), vs. the null surface and spacelike exterior. |
| `A` | Archimedean spiral | The flat base-plane shadow `r = θ/(2π)`, arms spaced 1 unit, and each Pythagorean foot's offset from the nearest arm. |
| `T` | Spiral of Theodorus | √-spiral from chained unit-leg right triangles, `Δθ_k = arctan(1/√k)`. At `k = n²` it lands exactly on ring `n`; inter-ring angular gap → 2 rad (Tweddle). |
| `F` | Factorization fingerprint | Each ring recolored by population `P(n) = r₂(n²) = 4(d₁−d₃)` — a divisor function. Sparse indigo = prime-like; hot magenta = rich in primes ≡1 (mod 4). |
| `G` | Gaussian primes | The multiplicative atoms of ℤ[i]: off-axis (norm a rational prime) vs. on-axis inert primes `q ≡ 3 (mod 4)`. |
| `E` | Euler factor *(hover)* | Two representations `N = n² = a²+b² = c²+d²` → `gcd(a+bi, c+di)` in ℤ[i] splits `N`. The panel also reports the ring-scan cost. |

## On the cryptography question

The picture renders genuine factorization structure: ring multiplicity is tied to how `n` factors in the Gaussian integers, and two distinct sum-of-two-squares representations yield a factor via Euler's method (the `E` overlay runs it live and verifies). `ℤ[i]` and its generalizations are exactly where the best classical factoring (GNFS) lives.

But it is **descriptive, not algorithmic**. Reading the signal — finding a second representation of a large `N` — still costs a full ring scan, `O(√N)`, exponential in bit length. The structure cryptography actually exploits is the *congruence of squares* `x² ≡ y² (mod N)`, a cousin of the Pythagorean sum, not the same object. Nothing here lowers the complexity; it makes the structure visible. The overlays display the cost alongside the signal on purpose.

## Tech

Single self-contained HTML file. [three.js](https://threejs.org/) r128 via CDN, no build step. Geometry is regenerated on zoom; lattice enumeration, Gaussian-integer gcd, and the number-theory helpers are all in the inline script.

## License

MIT
