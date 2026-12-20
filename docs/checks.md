# Checks and limits

cad2surf checks the input and its result, and fails with `Cad2SurfError` (the command line prints the message and exits with code 2) instead of
writing a mesh it can't vouch for. What passed is recorded in the `checks` block of the sidecar.

## Input

- **Exactly one valid solid.** Assemblies and multi-body parts are refused: fuse the bodies into one solid in the CAD
  program, or export the fluid region as one solid. A solid that fails OpenCASCADE's `BRepCheck_Analyzer` is refused
  too (repair it in the CAD program).
- **Units.** STEP and IGES declare their length unit; a conflicting `--units`, an unknown or unsupported unit, or
  several length units in one STEP file are errors. BREP, STL and part scripts without `units` need `--units`.
- **Names.** Ambiguous `--names` points, a face selected under two names, unknown face numbers and names that
  collide with generated `face<k>` names are refused.
- **STL** is one patch without CAD data: it is checked but not remeshed (`--h` doesn't refine it), and `--names` and
  `--section` need a B-rep input. Facets with repeated corners are rejected.

## 3-D result

- The surface is **closed** (every edge in exactly two triangles), **consistently oriented** and **outward**, with no
  degenerate triangles, duplicate (unwelded) vertices, pinched vertices, or intersecting, touching or nonmanifold
  shells. Several shells (cavities) are fine if they nest unambiguously.
- The mesh volume and the face areas are compared with the CAD values (`volume_rel_err`, `area_rel_err_max`), and the
  CAD normals with the triangles (`triangles_against_cad_normal`, `corners_against_cad_normal`).
  `corner_normal_fallback` counts corners given facet-estimated normals. `corner_curvature_unavailable` counts
  conical apex corners whose curvature is unavailable and encoded as zero.
- `max_edge_by_face_type` reports the longest edge per surface type. **With the default `--split curved`, edges
  entirely on planar faces stay as BRepMesh made them and can be much longer than `h`** (41 h in the channel example);
  `--split all` bounds every edge.
- When a split edge joins distinct CAD faces, the new vertex must be within the chordal deflection of both
  supporting surfaces. `shared_edge_projection` reports the number of these vertices, the largest residual and
  the tolerance in output units.

## 2-D result

- The section is a set of **closed loops**, outer loops counter-clockwise and holes clockwise (the region on the
  left), with no crossing, touching or overlapping segments and a positive area, compared with the CAD section area.
- A section plane that contains a CAD face, is tangent to one, runs along an edge between two faces, or misses the
  solid is refused; move the plane.

## Region and normals

The region is the solid itself and the normals point out of it. For flow around a body, model the fluid as the
solid (as the [channel example](examples.md#cylinder-in-a-channel) does); for flow inside a vessel, the solid is
the inside of the vessel.
