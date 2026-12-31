# Cotton fabric: notes for AI agents

Bedding fabric for Blender and Cycles, in plain cotton, plaid, stripes and soft jersey knit. There are no models here. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Cotton fabric.blend", link=True, relative=False) as (src, dst):
    dst.materials = ['White cotton', 'Cream cotton', 'Light blue cotton', 'Navy cotton', 'Burgundy cotton', 'Green cotton', 'Grey jersey', 'Navy jersey', 'Navy plaid cotton', 'Green plaid cotton', 'Blue striped cotton']
material = dst.materials[0]
```

## What to rely on

- **Materials:** **White cotton**, **Cream cotton**, **Light blue cotton**, **Navy cotton**, **Burgundy cotton**, **Green cotton**, **Grey jersey**, **Navy jersey**, **Navy plaid cotton**, **Green plaid cotton**, **Blue striped cotton**.
- **UVs:** `UVMap`, where 1 unit is 1 metre.
- **Optional point attributes, 0 to 1:** `wear`, `cavity`, `grime`.

## Change it

The script is `cotton-fabric/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Look at it close up and from a few metres away.
