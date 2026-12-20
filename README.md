# cad2surf

[![PyPI](https://img.shields.io/pypi/v/cad2surf.svg)](https://pypi.org/project/cad2surf/)
[![Docs](https://img.shields.io/badge/docs-online-9558B2.svg)](https://www.industrial-mathematics.org/cad2surf/)
[![Python](https://github.com/industrial-math/cad2surf/actions/workflows/python.yml/badge.svg)](https://github.com/industrial-math/cad2surf/actions/workflows/python.yml)
[![REUSE](https://github.com/industrial-math/cad2surf/actions/workflows/reuse.yml/badge.svg)](https://github.com/industrial-math/cad2surf/actions/workflows/reuse.yml)

[![AI generation](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/industrial-math/cad2surf/badges/aisignoff-generation.json)](https://www.industrial-mathematics.org/cad2surf/signoff/)
[![Human review](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/industrial-math/cad2surf/badges/aisignoff-human-review.json)](https://www.industrial-mathematics.org/cad2surf/signoff/)
[![AI review](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/industrial-math/cad2surf/badges/aisignoff-ai-review.json)](https://www.industrial-mathematics.org/cad2surf/signoff/)
![AI review findings](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/industrial-math/cad2surf/badges/aisignoff-findings.json)

Converts CAD files into surfaces for [HyperCloud.jl](https://github.com/industrial-math/HyperCloud.jl): a CAD solid
(STEP, IGES, BREP, a build123d part script, or STL) becomes a tagged surface mesh (Gmsh MSH 2.2 ASCII) plus a JSON
sidecar, ready for HyperCloud's `read_surface_mesh` and `:Grid_surfaces`. In 3-D the result is a closed, outward
triangle surface; in 2-D (`--section`) a closed polyline. Every CAD face name becomes one physical group, so boundary
conditions can be given by name. The CAD kernel is OpenCASCADE (cadquery-ocp); gmsh is not needed.

**Documentation: <https://www.industrial-mathematics.org/cad2surf/>**

## Install

```bash
uvx cad2surf --help          # with uv, from PyPI
uv tool install cad2surf     # or install the command
```

cad2surf needs Python 3.12 to 3.14 (OpenCASCADE has no wheels for newer versions yet). If uv picks a newer Python,
pin one: `uvx --python 3.12 cad2surf ...`.

## Quick start

```bash
cad2surf examples/cylinder_channel.step out.msh --h 0.05                   # 3-D surface
cad2surf examples/cylinder_channel.step out_2d.msh --h 0.02 --section z=0  # 2-D section polyline
cad2surf part.brep part.msh --h 2 --units mm --names faces.json --preview part.png
```

cad2surf executes Python part scripts. Only use scripts you trust.

Options, units, face names, the output contract with HyperCloud, the examples, the checks and the release process
are in the [documentation](https://www.industrial-mathematics.org/cad2surf/).

## License

MIT (see `LICENSE`); copyright and licence of every file are declared in `REUSE.toml`.
