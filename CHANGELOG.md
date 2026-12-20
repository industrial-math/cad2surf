# Changelog

All notable changes to cad2surf are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- `requires-python` capped below 3.15: uvx/pip on the newest Python failed to resolve (cadquery-ocp-novtk has no
  cp315 wheels). CI checks `uvx --from . cad2surf --help` without a pinned Python.

## [0.1.0] - unreleased

First version as its own repository (moved from `tools/cad2surf` of
[HyperCloud.jl](https://github.com/industrial-math/HyperCloud.jl), with its history).

### Added

- Command line `cad2surf` and Python API (`convert`, `load`, `write_step`): CAD solids (STEP, IGES, BREP, build123d
  part scripts) and STL to tagged Gmsh MSH 2.2 ASCII surface meshes with a JSON sidecar, for HyperCloud's
  `read_surface_mesh` and `:Grid_surfaces`.
- 3-D closed surfaces and 2-D plane sections, one physical group per face name, optional `cad_normal` and
  `cad_principal_curvatures` blocks, unit handling, face names from STEP or a mapping, PNG previews.
- Checks of the input and the result: valid single solids, orientation, intersecting or nonmanifold shells, crossing
  section segments, ambiguous names.
- Examples (cylinder in a channel, closed vessel) with `make_examples.sh` and the HyperCloud check `check.jl`.
- CI (pytest, examples, HyperCloud reader check) and a PyPI release workflow (Trusted Publishing, not yet enabled).

[Unreleased]: https://github.com/industrial-math/cad2surf/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/industrial-math/cad2surf/releases/tag/v0.1.0
