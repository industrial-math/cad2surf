# Examples

The folder [`examples/`](https://github.com/industrial-math/cad2surf/tree/main/examples) of the repository holds two
build123d part scripts with their STEP files, meshes and sidecars.

## Cylinder in a channel

`cylinder_channel.py`: the channel `[0, 4] × [0, 1] × [-0.5, 0.5]` minus a cylinder of diameter 0.25 through
`(1, 0.5)` along `z`, as the fluid region, with the faces `inlet`, `outlet`, `bottom`, `top`, `back`, `front`,
`cylinder`.

```bash
cad2surf examples/cylinder_channel.step cylinder_channel.msh --h 0.1 --digits 8 --preview cylinder_channel.png
cad2surf examples/cylinder_channel.step cylinder_channel_2d.msh --h 0.02 --section z=0 --preview cylinder_channel_2d.png
```

![The 3-D surface of the channel at h = 0.1, coloured by face](assets/cylinder_channel.png)

The 3-D surface at `h = 0.1`: the edges on the cylinder are split to `h`, the planar faces keep BRepMesh's long
triangles (default `--split curved`).

![The section z = 0 of the channel: the rectangle with the circular hole](assets/cylinder_channel_2d.png)

The section `z=0` is the rectangle with a circular hole.

## Vessel

`vessel.py`: a closed vessel (fluid inside) of radius 0.5 and straight length 1 with torispherical heads, faces
`shell`, `knuckle_left/right`, `crown_left/right`.

```bash
cad2surf examples/vessel.step vessel_2d.msh --h 0.02 --section z=0 --preview vessel_2d.png
cad2surf examples/vessel.step vessel_h0.05.msh --h 0.05 --preview vessel.png   # knuckle radius 0.15 = 3 h
```

![The section z = 0 of the vessel, coloured by face](assets/vessel_2d.png)

## Regenerating and checking

- `bash examples/make_examples.sh` regenerates all of them; the finer 3-D meshes (`*_h0.05.msh`) and the previews
  are gitignored. The MSH files should stay byte-identical.
- `examples/check.jl` loads the meshes with HyperCloud's readers, builds particle grids with the named boundary
  conditions and runs a short 2-D Euler flow past the cylinder: a check of the output contract (see
  [Development](development.md#checking-the-contract-with-hypercloud)).
