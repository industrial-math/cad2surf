# cad2surf

[![Python](https://github.com/industrial-math/cad2surf/actions/workflows/python.yml/badge.svg)](https://github.com/industrial-math/cad2surf/actions/workflows/python.yml)
[![REUSE](https://github.com/industrial-math/cad2surf/actions/workflows/reuse.yml/badge.svg)](https://github.com/industrial-math/cad2surf/actions/workflows/reuse.yml)

Converts CAD files into surfaces for [HyperCloud.jl](https://github.com/industrial-math/HyperCloud.jl): a CAD solid
(STEP, IGES, BREP, a build123d part script, or STL) becomes a tagged surface mesh (Gmsh MSH 2.2 ASCII) plus a JSON
sidecar, ready for HyperCloud's `read_surface_mesh`, `surface_mesh(...)` and `:Grid_surfaces`. In 3-D the result is a
closed, outward triangle surface; in 2-D (`--section`) the cut of the solid with a plane, a closed polyline. Every CAD
face (or every face name) becomes one physical group, so boundary conditions can be given by name.

cad2surf is a separate program: HyperCloud never loads it, and its Python dependencies (build123d, cadquery-ocp,
numpy, Pillow) are not Julia dependencies. The CAD kernel is OpenCASCADE through cadquery-ocp; gmsh is not needed.

## Install and run

From a clone, with [uv](https://docs.astral.sh/uv/) (Python 3.12 from `.python-version`, dependencies from
`uv.lock`):

```bash
git clone https://github.com/industrial-math/cad2surf && cd cad2surf
uv run cad2surf examples/cylinder_channel.step out.msh --h 0.05                   # 3-D surface
uv run cad2surf examples/cylinder_channel.step out_2d.msh --h 0.02 --section z=0  # 2-D section polyline
uv run cad2surf part.brep part.msh --h 2 --units mm --names faces.json --preview part.png
uv run cad2surf --help
```

Once cad2surf is released on PyPI (not yet), it installs as a tool without a clone:

```bash
uv tool install cad2surf      # then: cad2surf part.step part.msh --h 2
uvx cad2surf part.step part.msh --h 2
```

Python API: `from cad2surf import convert, load, write_step`; `convert(src, out, h, *, units, out_units, names,
section, deflection, angle, split, cad_data, preview)` returns the sidecar as a dict and raises `Cad2SurfError` for
refused inputs and failed checks. `write_step(part, path, face_names, units)` writes a build123d part with face
names (`ADVANCED_FACE('inlet', …)`), which cad2surf reads back.

## Options

| Option | Meaning |
|:-------|:--------|
| input | STEP (`.step`, `.stp`), IGES (`.iges`, `.igs`), BREP (`.brep`), a build123d part script (`.py`, defines `part`, optionally `units` and `face_names`), or STL (`.stl`: one patch, no CAD data, checked but not remeshed) |
| `--h` | target edge length in the output units: edges on curved faces are split to at most `h` (new vertices on the CAD surface); the chordal deflection is `h/50` |
| `--deflection`, `--angle` | chordal deflection (default `h/50`) and angular deflection (default 18°) |
| `--split` | `curved` (default: edges touching a curved face), `all` (every edge, also on planes), `none` (BRepMesh as it is) |
| `--units` | the input's length unit; required for BREP, STL and part scripts without `units`. STEP and IGES declare their unit; a conflicting `--units` is rejected |
| `--out-units` | the unit of the written coordinates (default: the input's) |
| `--names` | face names: `{"1": "inlet", …}` (CAD face numbers from a 3-D sidecar) or `{"inlet": [x, y, z], …}` (a point inside each face). Default: the STEP face names, else `face<k>` |
| `--section` | 2-D mode: `z=0`, `x=…`, `y=…` or `point=(x,y,z) normal=(a,b,c)` |
| `--preview` | a `.png` image of the result (patches coloured, with names) |
| `--no-cad-data`, `--digits` | omit the CAD blocks; significant digits of the CAD blocks (default 10) |

With the default `--split curved`, edges entirely on planar faces can be much longer than `h`; `--split all` bounds
every edge. The sidecar reports `checks.max_edge_by_face_type`.

## Output contract with HyperCloud

What HyperCloud's readers (`read_surface_mesh`, `surface_mesh(...)`, `:Grid_surfaces`, in
[HyperCloud.jl](https://github.com/industrial-math/HyperCloud.jl) `src/SurfaceFiles/`) expect, and cad2surf writes:

- **MSH ASCII.** cad2surf writes Gmsh MSH 2.2 ASCII; HyperCloud reads MSH 2.2 and 4.1 ASCII (and STL). 3-D: 3-node
  triangles; 2-D: 2-node lines in the plane `z = 0`.
- **Physical groups = faces.** One physical group per distinct face name, with its name; the groups become
  HyperCloud's patches, addressed as `"<surface>/<name>"` in `:Grid_bc` (e.g. `"channel/inlet"`).
- **CAD blocks (optional).** `$ElementNodeData` views `"cad_normal"` (3 components per triangle corner or segment
  end) and `"cad_principal_curvatures"` (2-D: κ; 3-D: κ₁ κ₂ d₁ d₂, 8 components). Positive curvature means a convex
  boundary. `--no-cad-data` leaves them out.
- **JSON sidecar** (`<out>.json`): the source and its SHA-256, units and scale, meshing settings, bounding box, CAD
  and mesh measures (volumes or section areas, a face table with names, tags, surface types, areas), and the checks.

The region is the solid itself and the normals point out of it; for flow around a body, model the fluid as the
solid. The converter refuses invalid or multi-body solids, intersecting or nonmanifold shells, wrongly oriented
loops and ambiguous names. The full description, the limits and a configuration example are on the page
[Geometry from CAD Files](https://www.industrial-mathematics.org/HyperCloud.jl/dev/cad_geometry/) of HyperCloud's
documentation.

## Examples

`examples/` (build123d part scripts, their STEP files, meshes and sidecars):

- `cylinder_channel.py`: the channel `[0, 4] × [0, 1] × [-0.5, 0.5]` minus a cylinder of diameter 0.25 through
  `(1, 0.5)` along `z`, as the fluid region, with the faces `inlet`, `outlet`, `bottom`, `top`, `back`, `front`,
  `cylinder`. The section `z=0` is the rectangle with a circular hole.
- `vessel.py`: a closed vessel (fluid inside) of radius 0.5 and straight length 1 with torispherical heads, faces
  `shell`, `knuckle_left/right`, `crown_left/right`.
- `make_examples.sh` regenerates all of them (`bash examples/make_examples.sh`); the finer 3-D meshes
  (`*_h0.05.msh`) and the previews are gitignored.
- `check.jl` loads the meshes with HyperCloud's readers, builds particle grids with the named boundary conditions and
  runs a short 2-D Euler flow past the cylinder: a check of the output contract (see Development).

## Development

```bash
uv sync --locked
uv run --locked pytest -q          # the tests (offline once synced)
bash examples/make_examples.sh     # regenerate the examples; the MSH files should stay byte-identical
```

Checking the contract with HyperCloud (needs Julia ≥ 1.12): in an environment with HyperCloud and StaticArrays, e.g.

```bash
julia --project=/tmp/hc-env -e 'using Pkg; Pkg.add(url="https://github.com/industrial-math/HyperCloud.jl"); Pkg.add("StaticArrays")'
julia --project=/tmp/hc-env -t 4 examples/check.jl            # --no-run skips the Euler run
```

CI (`.github/workflows/python.yml`, on every pull request and push to `main`) runs the tests on Ubuntu (required)
and on macOS (informational). Two more informational jobs regenerate the examples and warn when the meshes are no
longer byte-identical to the committed ones (OpenCASCADE's floating point may differ between CPUs), and run
`examples/check.jl` against HyperCloud.jl's `main` (`julia-reader`) to catch drift of the output contract.

| File | |
|:--|:--|
| `src/cad2surf/geometry.py` | reading STEP/IGES/BREP/scripts/STL, units, face names, `write_step` |
| `src/cad2surf/surface.py` | 3-D: BRepMesh, exact welding, split of curved-face edges to `h` with Delaunay flips, CAD data per corner, checks |
| `src/cad2surf/section.py` | 2-D: plane section, discretisation, orientation, CAD data per segment end, checks |
| `src/cad2surf/msh.py`, `preview.py`, `convert.py`, `cli.py` | the writer, the PNG preview, the conversion, the command line |

## Releasing

Releases go to PyPI through Trusted Publishing (`.github/workflows/release.yml`): publishing a GitHub release with a
tag `v<version>` (equal to `version` in `pyproject.toml`) builds the sdist and wheel with `uv build` and uploads them.
**This is not set up yet, and nothing has been published.** Before the first release, a maintainer has to

1. add a pending trusted publisher on PyPI (project `cad2surf`, owner `industrial-math`, repository `cad2surf`,
   workflow `release.yml`, environment `pypi`),
2. create the GitHub environment `pypi` in the repository settings (ideally with required reviewers), and
3. set the repository variable `PYPI_PUBLISH` to `true`.

Until then the publish job is skipped; the build job still runs on a release. Before tagging, update `CHANGELOG.md`
and the version in `pyproject.toml` and `src/cad2surf/__init__.py`.

## License

MIT (see `LICENSE`); copyright and licence of every file are declared in `REUSE.toml`.
