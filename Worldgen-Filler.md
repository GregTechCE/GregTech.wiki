Filler is an object that defines blocks contained in worldgen definition and their types.
General structure of filler would be:
```
"filler": {
    "type": "filler type",
    additional filler-specific arguments
}
```
# Available Filler Types:
## Simple
Entire definition is filled with same block supplier, distance from vein center doesn't matter.
Additional Arguments:
"value" - specifies block supplier used for entire vein generation.
