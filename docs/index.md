# cad2surf

cad2surf converts CAD files into surfaces for [HyperCloud.jl](https://github.com/industrial-math/HyperCloud.jl): a
CAD solid (STEP, IGES, BREP, a build123d part script, or STL) becomes a tagged surface mesh (Gmsh MSH 2.2 ASCII)
plus a JSON sidecar, ready for HyperCloud's `read_surface_mesh`, `surface_mesh(...)` and `:Grid_surfaces`.

- **3-D:** a closed, outward triangle surface of the solid.
- **2-D** (`--section`): the cut of the solid with a plane, a closed polyline.
- Every CAD face (or every face name) becomes one physical group, so boundary conditions can be given by name.

cad2surf is a separate program: HyperCloud never loads it, and its Python dependencies (build123d, cadquery-ocp,
numpy, Pillow) are not Julia dependencies. The CAD kernel is OpenCASCADE through cadquery-ocp; gmsh is not needed.

## Install

With [uv](https://docs.astral.sh/uv/), from PyPI:

```bash
uvx cad2surf --help              # run without installing
uv tool install cad2surf         # or install the command `cad2surf`
```

!!! note "Python 3.12 to 3.14"
    cad2surf needs a Python for which OpenCASCADE (`cadquery-ocp-novtk`) has wheels: 3.12, 3.13 or 3.14. uvx picks
    the newest Python it finds; if that is 3.15 or later and the resolver reports "no wheels with a matching Python
    ABI tag", pin one: `uvx --python 3.12 cad2surf ...` (the same for `uv tool install`). Releases after 0.1.0
    declare the bound, so uv chooses a matching Python itself.

From a clone (Python from `.python-version`, dependencies from `uv.lock`):

```bash
git clone https://github.com/industrial-math/cad2surf && cd cad2surf
uv run cad2surf --help
```

## Quick start

```bash
cad2surf examples/cylinder_channel.step out.msh --h 0.05                   # 3-D surface
cad2surf examples/cylinder_channel.step out_2d.msh --h 0.02 --section z=0  # 2-D section polyline
cad2surf part.brep part.msh --h 2 --units mm --names faces.json --preview part.png
```

Each run writes `out.msh` and the sidecar `out.json`. In HyperCloud, the faces are the patches
`"<surface>/<name>"` of `:Grid_bc` (e.g. `"channel/inlet"`). See [Usage](usage.md) for the options and the output,
[Examples](examples.md) for the two example parts, and [Checks and limits](checks.md) for what cad2surf refuses.

## Python API

```python
from cad2surf import convert, load, write_step
```

- `convert(src, out, h, *, units, out_units, names, section, deflection, angle, split, cad_data, preview)` runs a
  conversion, returns the sidecar as a dict and raises `Cad2SurfError` for refused inputs and failed checks.
- `write_step(part, path, face_names, units)` writes a build123d part with face names
  (`ADVANCED_FACE('inlet', …)`), which cad2surf reads back.
