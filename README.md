# Cotton fabric

Cotton fabric for bedding and clothes in Blender and Cycles, in plain cotton, plaid, stripes and soft jersey knit.

This repository has materials only, with no models.

![Eleven cushions in plain, plaid, striped and jersey fabrics](images/preview.jpg)

## Files

| File | Textures |
|---|---|
| `Cotton fabric.blend` | None. It works at any distance |

## How to use it

1. Link or append the material you want:

| Material | For |
|---|---|
| **White**, **Cream**, **Light blue**, **Navy**, **Burgundy** and **Green cotton** | Sheets, pillowcases and plain covers |
| **Navy plaid cotton**, **Green plaid cotton**, **Blue striped cotton** | Comforters, quilts and shirts |
| **Grey jersey**, **Navy jersey** | Soft knitted sheets, and the backs of comforters |
| **Grey**, **White** and **Black clothing jersey** | T-shirts and other knitted clothes |
| **Navy** and **Khaki clothing cotton** | Trousers and other woven clothes |

![Three T-shirts and two pairs of trousers in the clothing fabrics](images/clothing.jpg)

The clothing fabrics have no wrinkles drawn on, because clothes have real folds. The others do, and look crumpled on a person.

2. Your model needs a UV map called `UVMap`, where 1 unit is 1 metre.

The threads are modelled in the surface, so they show in close-ups.

### Optional: wear and dirt

If your model has these point attributes, from 0 to 1, the material responds to them.

| Attribute | Shows |
|---|---|
| `wear` | Rubbed or scuffed edges |
| `cavity` | Dirt in hollows |
| `grime` | Dirt that is spread out |

**To change it,** append the material and change the settings on its **Cotton fabric** node: colours, plaid, stripes, knit, wrinkles, stains, fading, pilling and pattern size.

Made and tested in Blender 5.3 with Cycles. Older versions haven't been tested.

## Where the look comes from

It was made by eye, from general knowledge of household bedding and everyday clothes. It isn't matched to any brand.

## Changing the design

You don't need any scripts to use this. The one that makes the Blender file is in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring), with those for our other assets.

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

The pictures use [Pillow](https://github.com/StoryUniverseStudio/pillow), [T-shirt](https://github.com/StoryUniverseStudio/t-shirt), [Trousers](https://github.com/StoryUniverseStudio/trousers) and [Human figure](https://github.com/StoryUniverseStudio/human-figure).

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Blender Python scripts that generate the models and materials, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.1.0:** five fabrics for clothes, without drawn wrinkles. The others are the same
- **1.0.1:** the script has moved to [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). The materials are the same
- **1.0.0:** first version
