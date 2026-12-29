# blood-math3d

[![BloodPkg](https://bloodpkg.org/badge/yusakman/blood-math3d.svg)](https://bloodpkg.org/pkg/yusakman/blood-math3d/)

Dependency-free 3D math for [Blood](https://github.com/anomalyco/blood): column-major
`Mat4`, `Vec3`, quaternions, scalar helpers and a spherical camera rig.

Pure Blood, `caps: []`, no FFI, no allocations in the hot path — every type is
`@derive(Copy)` and lives on the stack.

## Install

```sh
blood pkg add github:yusakman/blood-math3d@v0.1.0
```

Then use it by namespace:

```blood
namespace game

let rig = CameraRig.new()
rig.orbit(dx_px, dy_px)
rig.follow(player_x, player_z, dt)

let eye = rig.eye()
let view = Mat4.look_at(eye, rig.target, UP)
let proj = Mat4.perspective(0.85, aspect, 0.1, 100.0)
let mvp = proj.mul(view).mul(Mat4.from_trs(pos, Mat4.rotation_y(yaw), ONE))
```

Matrices are column-major (`m[row + col * 4]`), the layout WebGL uniforms and
glMatrix use, so `m.m` can be handed to `uniformMatrix4fv` without a copy.

## Surface

- `scalar.blood` — `clamp`, `lerp`, `smoothstep`, `damp`, `ease_out_cubic`,
  `shortest_angle`, `damp_angle`, `PI`, `TAU`, `HALF_PI`, `DEG2RAD`, `RAD2DEG`
- `vec3.blood` — `Vec3 { x, y, z }`, `ZERO`/`ONE`/`UNIT_X`/`UNIT_Y`/`UNIT_Z`/`UP`,
  `add`, `sub`, `scale`, `add_scaled`, `neg`, `dot`, `cross`, `length`,
  `length_sq`, `normalize`, `distance`, `lerp`, `is_finite`
- `mat4.blood` — `identity`, `translation`, `scale`, `rotation_{x,y,z}`,
  `from_trs`, `from_quat`, `perspective`, `ortho`, `look_at`, `mul`, `mul_point`,
  `mul_dir`, `transpose`, `determinant`, `inverse` (`.None` on singular),
  `is_finite`
- `quat.blood` — `identity`, `from_axis_angle`, `from_euler_xyz`, `from_mat4`,
  `mul`, `conjugate`, `normalize`, `to_mat4`, `rotate_vec3`, `slerp`
- `camera.blood` — `CameraRig.new`, `eye`, `basis`, `follow`, `orbit`, `zoom`;
  defaults match the Blood portfolio rig (`follow_lambda 6.0`, `look_height 1.1`,
  pitch `0.12π..0.52π`, distance `2.5..9.0`)

## Conventions

- Right-handed, `+Y` up, `+Z` toward the viewer in view space.
- `Mat4.perspective` is zero-to-one depth (`_rh_zo`), matching WebGL.
- `Quat` is Hamilton with `(0, 0, 0, 1)` identity; `slerp` takes the shortest path.
- Degenerate inputs do not trap: `Vec3.normalize` returns `ZERO`, `Quat.normalize`
  returns identity, `Mat4.inverse` returns `.None`, `from_axis_angle` with a zero
  axis returns identity.

## Tests

```sh
blood check
blood test
```

53 tests: the ported portfolio assertions (`math4`, `scene_math`, `camera_rig`)
plus table-driven checks for `cross`, associativity, inverse round-trips,
`slerp` endpoints, and seeded `verify` properties for rotation orthonormality,
inverse round-trips and camera basis orthogonality.

## Non-goals

No renderer, no WebGL/WebGPU, no glTF, no scene graph, no allocations, no
`std.sys` capabilities. `blood-webgl` and `blood-render3d` build on this.

## License

MIT — see [LICENSE](LICENSE).
