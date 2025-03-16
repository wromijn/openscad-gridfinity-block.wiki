```openscad
use <openscad-gridfinity-block/gridfinity_block.scad>;

$fn=128;

width=1;
length=1;
height=6;
label_size=10;
label_angle=30;
label_front_thickness=1;
stacking_lip=true;
scoop_radius=15;

/* [Hidden] */
almost_zero = 0.001;

// show the different elements in preview
if($preview) {
    translate([-300,0,-42])
        block_with_scoop(42,42,42,scoop_radius);
    translate([-200,0,-42])
        label(42,42,42);
    translate([-100,0,-42])
        scooped_bin(42,42,42,scoop_radius);
}

gridfinity_block([ width, length, height ], stacking_lip = stacking_lip, center = false) {
    // intersection with the standard square hole to get a rounded inside corner with the correct radius
    intersection() {
        translate([0,0,-$inner_height])
            scooped_bin($inner_width, $inner_length, $inner_height+almost_zero, scoop_radius);
        gb_square_hole([0,0], [$inner_width, $inner_length], $inner_height);
    }
}

module scooped_bin(width, length, height, scoop_radius) {
    difference() {
        block_with_scoop(width, length, height, scoop_radius);
        label(width, length, height);
    }
}


module label(width, length, height) {
    front_thickness = label_front_thickness;
    back_thickness = front_thickness + label_size * tan(label_angle);
    hull() {
        translate([-almost_zero, length-label_size, height-front_thickness])
            cube([width+2*almost_zero, label_size+almost_zero, front_thickness+almost_zero]);
        translate([-almost_zero, length-1, height-back_thickness])
            cube([width+2*almost_zero, 1+almost_zero, back_thickness+almost_zero]);
    }
}

module block_with_scoop(width, length, height, scoop_radius) {
    translate([0, 0, scoop_radius])
        cube([width, length, height-scoop_radius]);
    translate([0, scoop_radius, 0]) 
        cube([width, length-scoop_radius, height]);
    translate([0,scoop_radius,scoop_radius])
       rotate([0,90,0])
            cylinder(r=scoop_radius, h=width);
}
```

![scooped-bin](https://github.com/user-attachments/assets/62d67a09-6eeb-4a38-a485-07f57b4904cc)
