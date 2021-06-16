Shape Generator is thing that does actual generation of vein shape and defines it's size.
General shape generator definition would be:
```
"generator": {
   "type": "shape generator type here"
   additional per-generator arguments here
}
```

# Available Standard Shape Generators
## Ellipsoid Generator (type "ellipsoid")
The mostly used one, generates ellipsoid veins with configurable radius.
Additional Arguments:
* radius - if number, defines absolute radius of generation with +- 30 blocks. If specified as object, should contain "min" and "max" number fields, which will be used as minimal and maximal radius of ellipsoid.

## Sphere Generator (type "sphere")
Generates sphere with configurable radius.
Additional Arguments:
* radius - same specification as for ellipsoid's radius.

## Plate Generator (type "plate")
Generates plate with configurable sizes.
Additional Arguments:
* length - specifies length of plate by X axis. If number, specifies absolute size. If object, it's "min" and "max" properties specify minimal and maximal size.
* depth - specifies length of plate by Z axis. If number, specifies absolute size. If object, it's "min" and "max" properties specify minimal and maximal size.
* height - specifies height of plate. If number, specifies absolute size. If object, it's "min" and "max" properties specify minimal and maximal size.
* floor_sharpness (optional) - specifies percentage of solid blocks skipped in floor layer generation. Default value is 0.33, meaning that 2/3 of floor of this plate will contain vein blocks.
* roof_sharpness (optional) - specifies percentage of solid blocks skipped in roof layer generation. Default value is 0.75, meaning that 1/4 of floor of this plate will contain vein blocks. Stone blocks from roof fall down as formations sometimes.