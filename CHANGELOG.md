# Changelog

## 0.1.0

First release.

- `scalar`: `clamp`, `lerp`, `smoothstep`, `damp`, `ease_out_cubic`,
  `shortest_angle`, `damp_angle`, `PI`, `TAU`, `HALF_PI`, `DEG2RAD`, `RAD2DEG`.
- `vec3`: `Vec3` with arithmetic, `dot`, `cross`, `length`, `normalize`,
  `distance`, `lerp`, plus `ZERO`, `ONE`, `UNIT_X`, `UNIT_Y`, `UNIT_Z`, `UP`.
- `mat4`: column-major `Mat4`; `identity`, `translation`, `scale`,
  `rotation_{x,y,z}`, `from_trs`, `from_quat`, `perspective` (zero-to-one
  depth), `ortho`, `look_at`, `mul`, `mul_point`, `mul_dir`, `transpose`,
  `determinant`, `inverse` (`.None` on singular), `is_finite`.
- `quat`: Hamilton `Quat` with `from_axis_angle`, `from_euler_xyz`, `from_mat4`,
  `mul`, `conjugate`, `normalize`, `to_mat4`, `rotate_vec3`, `slerp`.
- `camera`: `CameraRig` spherical rig (`eye`, `basis`, `follow`, `orbit`,
  `zoom`) with the portfolio defaults.
- Tests: 53 passing on the VM and native engines, including seeded `verify`
  properties.
