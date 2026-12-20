# Usage

```bash
cad2surf INPUT OUTPUT.msh --h H [options]
```

## Options

| Option | Meaning |
|:-------|:--------|
| input | STEP (`.step`, `.stp`), IGES (`.iges`, `.igs`), BREP (`.brep`), a build123d part script (`.py`, defines `part`, optionally `units` and `face_names`), or STL (`.stl`: one patch, no CAD data, checked but not remeshed) |
| `--h` | target edge length in the output units: edges on curved faces are split to at most `h` (new vertices on the CAD surface); the chordal deflection is `h/50` |
| `--deflection`, `--angle` | chordal deflection (default `h/50`) and angular deflection (default 18°) |
| `--split` | `curved` (default: edges touching a curved face), `all` (every edge, also on planes), `none` (BRepMesh as it is) |
| `--units` | the input's length unit; required for BREP, STL and part scripts without `units`. STEP and IGES declare their unit; a conflicting `--units` is rejected |
| `--out-units` | the unit of the written coordinates (default: the input's) |
| `--names` | face names, see below. Default: the STEP face names, else `face<k>` |
| `--section` | 2-D mode: `z=0`, `x=…`, `y=…` or `point=(x,y,z) normal=(a,b,c)` |
| `--preview` | a `.png` image of the result (patches coloured, with names) |
| `--no-cad-data`, `--digits` | omit the CAD blocks; significant digits of the CAD blocks (default 10) |

With the default `--split curved`, edges entirely on planar faces can be much longer than `h`; `--split all` bounds
every edge. The sidecar reports `checks.max_edge_by_face_type`.

cad2surf executes Python part scripts with the same permissions as the command. Only use scripts you trust.
The Python API accepts string and pathlib paths.

## Units

Units are `um`, `mm`, `cm`, `dm`, `m`, `in`, `ft`. STEP and IGES files carry their length unit, and `--units` must
agree with it if given. BREP and STL files have none: `--units` is required. A part script declares
`units = "mm"` or needs `--units`. `--out-units` converts the written coordinates; `--h` and `--deflection` are in
the output units. The sidecar records the source and output units and the scale.

## Face names

The physical groups of the mesh are the face names. They come from, in this order:

1. `--names faces.json` (UTF-8), either by CAD face number, `{"1": "inlet", "2": "outlet"}` (numbers as in the `faces`
   table of a 3-D sidecar), or by a point on each face in input units, `{"inlet": [0, 0.5, 0], …}`;
2. the face names of a STEP file (`ADVANCED_FACE('inlet', …)`, as `write_step` writes them) or `face_names` of a part
   script;
3. otherwise `face<k>`.

Several faces may share a name and then form one group. A point that matches no face or several faces, two names for
one face, and an explicit name that collides with a generated `face<k>` are errors. Names must be valid UTF-8
text without double quotes, line breaks or control characters. Mapping and STEP export labels must also have
no leading or trailing whitespace. On STEP import, distinct raw labels that would become identical after
trimming are rejected.

## 2-D sections

`--section z=0` (or `x=c`, `y=c`, or `point=(x,y,z) normal=(a,b,c)`) cuts the solid with a plane and writes the cut
as closed loops of 2-node lines in the plane coordinates, at `z = 0`. Outer loops run counter-clockwise and holes
clockwise, so the normals point out of the region. Each segment carries the name of the CAD face it lies on. A plane
that contains a CAD face, is tangent to one, or misses the solid is refused. Sections need a B-rep input (not STL).

## Output and the contract with HyperCloud

What HyperCloud's readers (`read_surface_mesh`, `surface_mesh(...)`, `:Grid_surfaces`, in HyperCloud.jl
`src/SurfaceFiles/`) expect, and cad2surf writes:

- **MSH ASCII.** cad2surf writes Gmsh MSH 2.2 ASCII with UTF-8 patch names; HyperCloud reads MSH 2.2 and 4.1 ASCII (and STL). 3-D: 3-node
  triangles; 2-D: 2-node lines in the plane `z = 0`.
- **Physical groups = faces.** One physical group per distinct face name, with its name; the groups become
  HyperCloud's patches, addressed as `"<surface>/<name>"` in `:Grid_bc` (e.g. `"channel/inlet"`).
- **CAD blocks (optional).** `$ElementNodeData` views `"cad_normal"` (3 components per triangle corner or segment
  end) and `"cad_principal_curvatures"` (2-D: κ; 3-D: κ₁ κ₂ d₁ d₂, 8 components). Positive curvature means a convex
  boundary. At a conical apex, the corner gets its incident facet's normal and zero principal curvatures with
  tangent directions. The zeros are placeholders for unavailable curvature and enter HyperCloud's vertex averages
  as zeros. The sidecar counts these corners. `--no-cad-data` leaves both blocks out.
- **JSON sidecar** (`<out>.json`): the source and its SHA-256, units and scale, meshing settings, bounding box, CAD
  and mesh measures (volumes or section areas, a face table with names, tags, surface types, areas), and the checks.

CAD input, mapping and all output paths must identify distinct files. cad2surf stages all outputs and keeps
backups while it replaces the MSH, JSON and optional PNG. If a replacement raises an I/O error, it restores
previous outputs and removes any newly published files. If a restore fails, the error gives the location of
any retained original. Each replacement is atomic, and readers can see a mix of old and new files during
publication. A process or system crash can leave that mix and temporary directories behind. Serialize
conversions targeting the same files.

The region is the solid itself and the normals point out of it; for flow around a body, model the fluid as the
solid. The full description, the limits and a configuration example are on the page
[Geometry from CAD Files](https://www.industrial-mathematics.org/HyperCloud.jl/dev/cad_geometry/) of HyperCloud's
documentation.
