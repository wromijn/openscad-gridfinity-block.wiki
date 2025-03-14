Three holes for storing bottles and tubes. The 2 larger holes use the full height of the bin while the small one is more shallow.

```openscad
use <openscad-gridfinity-block/gridfinity_block.scad>

$fn=128;

gridfinity_block([ 2, 2, 6 ], stacking_lip = false, center = false) {
    gb_cylinder_hole([ 28, 28 ], 50, $inner_height);
    gb_cylinder_hole([ 60, 60 ], 35, $inner_height);
    gb_cylinder_hole([ 68, 21 ], 18.5, 22);
}
```
![bathroom-tray](https://github.com/user-attachments/assets/3688b972-d942-4298-bd12-60794817c5e4)
