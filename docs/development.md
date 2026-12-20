# Development and releasing

## Tests

```bash
uv sync --locked
uv run --locked pytest -q          # the tests (offline once synced)
bash examples/make_examples.sh     # regenerate the examples; the MSH files should stay byte-identical
```

| File | |
|:--|:--|
| `src/cad2surf/geometry.py` | reading STEP/IGES/BREP/scripts/STL, units, face names, `write_step` |
| `src/cad2surf/surface.py` | 3-D: BRepMesh, exact welding, split of curved-face edges to `h` with Delaunay flips, CAD data per corner, checks |
| `src/cad2surf/section.py` | 2-D: plane section, discretisation, orientation, CAD data per segment end, checks |
| `src/cad2surf/msh.py`, `preview.py`, `convert.py`, `cli.py` | the writer, the PNG preview, the conversion, the command line |

## Checking the contract with HyperCloud

Needs Julia ≥ 1.12, in an environment with HyperCloud and StaticArrays, e.g.

```bash
julia --project=/tmp/hc-env -e 'using Pkg; Pkg.add(url="https://github.com/industrial-math/HyperCloud.jl"); Pkg.add("StaticArrays")'
julia --project=/tmp/hc-env -t 4 examples/check.jl            # --no-run skips the Euler run
```

## CI

`.github/workflows/python.yml`, on every pull request and push to `main`, runs the tests on Ubuntu with Python
3.12–3.14 (required) and on macOS with Python 3.12 and 3.14 (informational). It also checks the unpinned `uvx` command
with Python 3.15 installed. Two more informational jobs regenerate the examples and warn when the meshes are no longer
byte-identical to the committed ones (OpenCASCADE's floating point may differ between CPUs), and run
`examples/check.jl` against HyperCloud.jl's `main` (`julia-reader`) to catch drift of the output contract.
Further workflows check REUSE, the AI declarations (aisignoff) and build this site (`zensical-docs.yml`).

## Documentation

```bash
uvx zensical serve            # preview at http://localhost:8000
uvx zensical build --strict   # what CI runs
```

## Releasing

Releases go to PyPI through Trusted Publishing (`.github/workflows/publish.yml`): publishing a GitHub release with a
tag `v<version>` (equal to `version` in `pyproject.toml`) checks the tag, runs the tests, builds the sdist and wheel
with `uv build` and uploads them. No API token or secret is involved. The one-time setup (in the header of
`publish.yml`):

1. a trusted publisher on PyPI for the project `cad2surf` (owner `industrial-math`, repository `cad2surf`, workflow
   `publish.yml`, environment `pypi`),
2. the GitHub environment `pypi` in the repository settings (optionally with required reviewers and deployments
   limited to the tags `v*`),
3. optionally the same for TestPyPI (environment `testpypi`); then *Actions → Publish to PyPI → Run workflow* with
   "testpypi" uploads there.

Before tagging, update `CHANGELOG.md` and the version in `pyproject.toml` and `src/cad2surf/__init__.py`.
