# Gridfinity Block 
A solid block to create custom bins.

## Quickstart
Create a block that's 3 units wide, 2 units deep and 6U high with the [0,0,0] point being the origin of the top surface inside the bin walls:
```openscad
use <openscad-gridfinity-block/gridfinity_block.scad>

gridfinity_block([ 3, 2, 6 ]);
```

## Documentation
Full documentation is here: [Documentation](https://github.com/wromijn/openscad-gridfinity-block/wiki/Documentation)

## Examples
| Image | Example | Description |
| -------- | ------- |------- |
| <img src="https://github.com/user-attachments/assets/3688b972-d942-4298-bd12-60794817c5e4" width="100"> | [Bathroom drawer bin](https://github.com/wromijn/openscad-gridfinity-block/wiki/Example:-Bathroom-drawer-bin) | This is what I created the library for. Multiple round cutouts for storing bottles in a bathroom cabinet drawer. |
| | Tech showcase | Demonstration of the gb_cube_hole and gb_cylinder_hole modules. |
| | Tray for a pen | Demo for a simple custom bin. |
| <img src="https://github.com/user-attachments/assets/62d67a09-6eeb-4a38-a485-07f57b4904cc" width="100"> | [Bin with scoop and label] (https://github.com/wromijn/openscad-gridfinity-block/wiki/Example:-Bin-with-scoop-and-label) | There are dozens of better libraries for this, but I wanted to see if I could make a standard bin from the block. |
