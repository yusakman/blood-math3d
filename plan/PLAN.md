# Plan: blood-math3d

A small, dependency-free 3D math library for Blood: column-major `mat4`, `vec3`,
`quat`, scalar helpers and a spherical camera rig. Pure Blood, no host effects
(`caps: []`), no FFI, no allocations in the hot path — every type is `@derive(Copy)`
and lives on the stack.

Target compiler: Blood `v0.0.19` (same as `blood-porto`).

Status: **plan — not started.**

---

## 1. Why this exists

`blood-porto` (the portfolio site) carries its own math in `web/math4.blood`,
`web/scene_math.blood` and `web/camera_rig.blood`. That code works, is tested in
the VM, and is needed by anything that draws in 3D. Extracting it into a package:

- gives the portfolio one dependency instead of three private files;
- publishes the first 3D math package for Blood (nothing in
  [`neiii/awesome-blood`](https://github.com/neiii/awesome-blood) covers 3D math —
  `bgpu` can't draw, `optic` is 2D, `fulcrum` is 2D physics);
- earns its place through tests: the parts a library is asked for immediately
  (inverse, quaternions, transforms) are the parts that are easy to get subtly
  wrong.

### What it is not

Not a renderer. No WebGL/WebGPU, no glTF, no scene graph, no allocations, no
`std.sys` capabilities. `blood-webgl` and `blood-render3d` come later and depend
on this.

---

## 2. Package shape

`blood new blood-math3d --lib` produces the manifest, `AGENTS.md`,
`.gitignore`, `.gitattributes`. Layout follows `blood guide style`: package name
matches folder and namespace, tests are sibling `*_tests.blood`.

```
blood-math3d/
├── plan/PLAN.md            this document
├── package.blood           Package { name: "math3d", version: "0.1.0" }
├── README.md               usage + why, short
├── AGENTS.md               from the template
├── .gitignore              from the template
├── .gitattributes          from the template
├── src/
│   ├── scalar.blood        clamp, lerp, smoothstep, damp, angles
│   ├── vec3.blood          Vec3 struct + ops
│   ├── mat4.blood          Mat4 struct + ops
│   ├── quat.blood          Quat struct + ops
│   └── camera.blood        spherical rig: eye, follow, basis, orbit, zoom
├── scalar_tests.blood
├── vec3_tests.blood
├── mat4_tests.blood
├── quat_tests.blood
└── camera_tests.blood
```

Namespace: `math3d` everywhere. Files under `src/` share the parent namespace —
no nested `package.blood`, no sub-namespaces.

### Manifest

```blood
Package {
    name: "math3d"
    version: "0.1.0"
}
```

No `deps`, no `grants`, no caps. Everything is pure arithmetic; `std.f32` and
prelude types are all it uses.

---

## 3. Types

All types are `@derive(Copy, Eq)` where equality is meaningful; positions and
quaternions are `@derive(Copy)` only (`f32` equality is not useful to a caller
and `Eq` would be the wrong shape for floats — check: `= {}` fields; drop `Eq`
from float structs, keep it only where there are no floats, e.g. none).

Actually: use `@derive(Copy)` on all four float types. `Eq` on floats is the
wrong promise (NaN, tolerance). No `Eq` anywhere in this package.

### `Vec3`

```blood
@derive(Copy) pub struct Vec3 { x: f32, y: f32, z: f32 }
```

Fields public, so a caller can write `v.x` and construction `Vec3 { x: 1.0, y: 0.0, z: 0.0 }`.
Constants `ZERO`, `ONE`, `UNIT_X`, `UNIT_Y`, `UNIT_Z`, `UP` (= `UNIT_Y`).

### `Mat4`

```blood
@derive(Copy) pub struct Mat4 { m: [f32; 16] }
```

Column-major: `m[row + col * 4]`, the same layout as WebGL uniform arrays and
`glMatrix`. `m` is public so a caller can pass it to `uniformMatrix4fv` without a
copy. A single index accessor `at(row, col)` is a convenience only.

### `Quat`

```blood
@derive(Copy) pub struct Quat { x: f32, y: f32, z: f32, w: f32 }
```

Hamilton convention, `(0, 0, 0, 1)` identity, so it composes with `Mat4` in the
usual right-handed way.

### No generics

The library is `f32` only. `f64` is not worth the generic parameters for a
browser-3D library (WebGL and every typed-array path is `f32`); if someone needs
`f64`, the functions are mechanical to duplicate and that is a later, additive
change.

---

## 4. API surface

Naming follows `blood guide naming`: `from_*` constructs, `to_*` borrows,
`into_*` consumes, `as_*` reinterprets; `snake_case` free functions; methods take
the receiver first. Short names, no stutter (`Vec3.dot(a, b)`, not
`Vec3.vec3_dot`).

### `scalar.blood`

| Fn | Signature | Notes |
| --- | --- | --- |
| `clamp` | `(x, lo, hi) -> f32` | `requires lo <= hi` |
| `lerp` | `(a, b, t) -> f32` | unclamped |
| `smoothstep` | `(edge0, edge1, x) -> f32` | clamped t |
| `damp` | `(current, target, lambda, dt) -> f32` | `1 - exp(-lambda*dt)` |
| `ease_out_cubic` | `(t) -> f32` | `1 - (1-t)³`, clamped t |
| `shortest_angle` | `(from, to) -> f32` | wrapped to `(-π, π]` |
| `damp_angle` | `(current, target, lambda, dt) -> f32` | shortest_angle + damp |

Constants: `PI`, `TAU`, `HALF_PI`, `DEG2RAD`, `RAD2DEG`.

`std.f32.PI`/`TAU`/`HALF_PI` already exist. Re-export one set from this package
so callers have a single import (`math3d.PI`), but the values must be the same
type/semantics. Verify which is canonical before writing; prefer `pub const PI`
aliases so the surface does not shift with std.

### `vec3.blood`

Methods: `.add(Vec3)`, `.sub(Vec3)`, `.scale(f32)`, `.add_scaled(Vec3, f32)`,
`.dot(Vec3) -> f32`, `.cross(Vec3) -> Vec3`, `.length_sq() -> f32`,
`.length() -> f32`, `.normalize() -> Vec3` (returns `ZERO` on zero length, no
trap), `.distance(Vec3) -> f32`, `.lerp(Vec3, t) -> Vec3`, `.neg()`.

Free: `vec3_zero()`? No — the constants cover it. Free `vec3_min`, `vec3_max`
only if a caller needs them; drop from v0.1 and add when needed.

### `mat4.blood`

Constructors and transforms:

| Fn | Signature | Notes |
| --- | --- | --- |
| `Mat4.identity()` | `() -> Mat4` | |
| `Mat4.translation(Vec3)` | | and `(x, y, z)` overload name `translation_xyz`? |
| `Mat4.scale(Vec3)` / `scale_xyz` | | |
| `Mat4.rotation_x` / `rotation_y` / `rotation_z` | `(radians) -> Mat4` | right-handed |
| `Mat4.from_trs(translation, rotation, scale)` | | T * R * S order |
| `Mat4.from_quat(Quat)` | | |
| `Mat4.perspective(fovy, aspect, near, far)` | | right-handed, zero-to-one depth (`_rh_zo`) |
| `Mat4.look_at(eye, target, up)` | | right-handed view |
| `Mat4.ortho(l, r, b, t, near, far)` | | optional, only if it earns a test |

Operations: `mul(Mat4)` (column-major `out[r + c*4] = Σ`), `mul_vec4(Vec4)`? A
`Vec4` type is not in scope — instead `transform_point(Vec3) -> Vec3` and
`transform_dir(Vec3) -> Vec3` (w=1 and w=0), `transpose()`, `determinant() -> f32`,
`inverse() -> Option<Mat4>` (`.None` on singular; no trap), `is_finite() -> bool`.

Naming guard: no `Mat4.translate(&mut self)` mutating form. All values are `Copy`
and returned; no in-place mutation in v0.1 (matches how the portfolio uses it and
keeps the API a closed algebra).

### `quat.blood`

| Fn | Signature | Notes |
| --- | --- | --- |
| `Quat.identity()` | | `(0,0,0,1)` |
| `Quat.from_axis_angle(Vec3, radians)` | | axis normalized; zero axis → identity |
| `Quat.from_euler_xyz(Vec3)` | | optional, test against known angles |
| `Quat.from_mat4(Mat4)` | | returns `Quat`; shear-free input assumed |
| `Quat.mul(Quat)` | | Hamilton product |
| `Quat.conjugate()` | | |
| `Quat.normalize()` | | zero → identity |
| `Quat.to_mat4()` | | rotation only |
| `Quat.rotate_vec3(Vec3)` | | `v' = q v q*` |
| `Quat.slerp(Quat, t)` | | shortest path (negate on negative dot) |

### `camera.blood`

The spherical third-person rig from `web/camera_rig.blood`, generalized out of
the portfolio's constants:

```blood
pub struct CameraRig {
    pub yaw: f32
    pub pitch: f32
    pub distance: f32
    pub target: Vec3
    pub follow_lambda: f32
    pub look_height: f32
    pub pitch_min: f32
    pub pitch_max: f32
    pub min_distance: f32
    pub max_distance: f32
    pub orbit_sensitivity: f32
    pub zoom_sensitivity: f32
}
```

Methods: `CameraRig.new()`, `.eye() -> Vec3` (target + spherical offset),
`.basis() -> (Vec3, Vec3)` (forward/right flattened to XZ), `.follow(px, pz, dt)`
(damps target), `.orbit(dx_px, dy_px)`, `.zoom(wheel) -> f32`.

The portfolio's constants become the defaults:

| Field | Default |
| --- | --- |
| `follow_lambda` | `6.0` |
| `look_height` | `1.1` |
| `pitch_min` | `0.12 * PI` |
| `pitch_max` | `0.52 * PI` |
| `min_distance` | `2.5` |
| `max_distance` | `9.0` |
| `orbit_sensitivity` | `0.005` |
| `zoom_sensitivity` | `0.0015` |

`eye()` returns a `Vec3` rather than a tuple: it composes with
`Mat4.look_at(rig.eye(), rig.target, Vec3.UP)`.

---

## 5. Test plan

Every test in `*_tests.blood`, run with `blood test --engine vm`. Start from the
tests that already pass in `blood-porto` (20 in `web/`), then add the property
tests the existing ones lack.

**Port (must keep passing):**
- `math4_tests.blood`: identity · perspective w-slot · rotate_y turns +x to -z · scale
- `scene_math` tests: look_at down -z with +y up · look_at maps above-target to +y
- `camera_rig` tests: eye behind/above at rest · follow damps · basis forward/right · orbit clamps + zoom range

**New, table-driven exact checks:**
- `Vec3.cross` against hand-computed `x × y = z`, `y × z = x`, `z × x = y`
- `Mat4.mul` associativity on three fixed matrices
- `Mat4.inverse(m) * m == identity` within `1e-4` for a scale+rotate+translate matrix
- `Mat4.inverse` of a singular matrix is `.None`
- `Mat4.transform_point` vs hand-multiplied column vector
- `Quat.from_axis_angle(UP, π/2).rotate_vec3(UNIT_X) ≈ -UNIT_Z`
- `Quat.to_mat4` agrees with `Mat4.rotation_y(π/2)`
- `Quat.slerp` endpoints and antipodal path (shortest)
- `clamp`/`lerp`/`smoothstep` monotonicity and boundary values
- `ease_out_cubic(0) == 0`, `(1) == 1`
- `shortest_angle` for `+π`, `-π`, and `3π/2` cases

**Property tests (`pkg/verify`, `test_deps: [Dep { name: "verify", source: .Blood }]`):**
- `Quat.normalize(q).length() ≈ 1` for random axis+angle; rotating a random vector
  preserves its length
- `Mat4.inverse(m)` for random invertible TRS matrices round-trips within `1e-4`
- `look_at(eye, target, UP)` maps `target` to camera-space `(0, 0, -|t-e|)`
- `basis()` forward/right are orthogonal and unit length
- `damp(x, x, λ, dt) == x`; `damp` is monotonic toward the target

**Determinism:** no test depends on wall clock or randomness outside `verify`
seeds. `camera` tests pin every constant explicitly so the subscription defaults
are asserted, not assumed.

---

## 6. Milestones

**M0 — create (blocker for the rest)**
`blood new blood-math3d --lib` in `C:\Users\Yusak\personal\blood\`; rename the
package to `math3d`; add `src/`; `blood check` and `blood test` on the ext4 copy.
Confirm the Windows-drive lock caveat from `blood-porto` does not apply here:
this package has **no external deps**, so `blood check`/`test` should work
directly at `C:\...\blood-math3d` (unlike `site/`, which mounts `http`). Gate:
`blood check` green on the Windows drive.

**M1 — scalar + vec3**
`scalar.blood`, `vec3.blood` + tests. Gate: all port tests + cross/dot property.

**M2 — mat4**
Constructors, `mul`, transforms, `transpose`, `determinant`, `inverse`. Gate:
inverse round-trip property, look_at property.

**M3 — quat**
All of `quat.blood` + slerp. Gate: axis-angle rotation tests, normalize property,
`to_mat4` agreement.

**M4 — camera rig**
`CameraRig` generalized from the portfolio constants; port the four existing
rig tests and assert the defaults. Gate: gate tests green, and `blood-porto`'s
`web/` can be switched to `math3d` in a follow-up without behaviour change.

**M5 — publish**
`README.md` (what it is, install, one usage snippet, non-goals), `blood check` +
`blood test` + `blood lint` clean, `blood-lang` topic on the repo, `projects.json`
entry in `neiii/awesome-blood` with a one-line description:

> Pure-Blood 3D math: column-major mat4, vec3, quaternions and a spherical camera rig. Zero dependencies, zero-FFI, caps: [].

Gate: repo is public, tagged, and the awesome-blood PR is open.

---

## 7. Risks and decisions

| Risk | Handling |
| --- | --- |
| `[f32; 16]` in a struct (`Mat4`) vs bare array — does `@derive(Copy)` and `m[row + c*4]` work in 0.0.19? | M0/M2 spike; the portfolio already passes bare `[f32; 16]` around, so wrapping should be fine. If not, `Mat4` is a type alias `pub type Mat4 = [f32; 16]` and methods are free functions. |
| `const` on structs (`Vec3.ZERO`) supported? | Verify in M1; fallback `fn vec3_zero() -> Vec3`. |
| `requires lo <= hi` on `clamp` — does the compiler enforce it at call sites and does a test hit it? | Keep the precondition; tests only pass valid ranges. |
| Float `==` in tests is exact; trig results are not | Compare with an epsilon helper (`approx(a, b, 1e-4)`) in a shared `test` helper; do not add `Eq` to float types. |
| `stdlib` math vs own: `std.f32` has `sin`, `cos`, `tan`, `sqrt` is absent — `hypot` exists | Check whether `sqrt` is an intrinsic (`std.f32.sqrt` is used in `web/scene_math.blood` and compiles, so it exists); if not, `std.f32.pow(x, 0.5)`. |
| Package name `math3d` vs folder `blood-math3d` | `blood guide style` says package name matches folder; kebab-case is for *app* folders. Confirm `name: "math3d"` is accepted with folder `blood-math3d`, or rename the folder `math3d`. Decide at M0. |
| Scope creep into rendering | Non-goals are explicit: no GL, no glTF, no scene graph, no allocations. |

---

## 8. Immediate next step

M0: run `blood new blood-math3d --lib`, set the package name, add `src/`, and get
`blood check` + `blood test` green on the Windows drive (this package has no
mounted dependencies, so it should not need the `~/proj` copy trick). Nothing
else matters until that passes.
