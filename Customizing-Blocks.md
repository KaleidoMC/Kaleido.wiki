# Resource Pack

Kaleido's resource pack has no differences with a standard resource pack.

[Resource Pack Wiki](https://minecraft.fandom.com/wiki/Resource_Pack)

But here are few points:
1. All Kaleido models should be put in `models/kaleido` folder. Parent models can still be put in anywhere.
2. `(blockstate).json` is not needed.
3. Block's language key is "kaleido.decor.(namespace).(kaleido_definition)", if you want to rename or localize it.

# Data Pack

[Data Pack Wiki](https://minecraft.fandom.com/wiki/Data_Pack)


## (kaleido_definition).json

`(kaleido_definition).json` is core file that define behaviors and properties. Every block or item should be defined in `data/(namespace)/kaleido/(kaleido_definition).json`. Namespace and file name need to be the same as corresponding model file in resource pack.

All options are optional, which means you can simply put an empty object (`{}`) as content.

### `template`

Use pre-defined behaviors. Once specified, some options may not work.

Allowed values:
 - "block": Standard solid block, like stone or diamond block.
 - "item": Not placeable.
 - "horizontal": Solid block has 4 horizontal facing, like carved pumpkin or glazed terracotta.
 - "directional": Solid block has 6 directional facing, like piston or observer block.
 - "pillar": Solid rotatable pillar, like log block.

### `renderType` or `renderTypes`

Sets rendering layer for texture. Can be: "solid", "cutout", "cutoutMipped" or "translucent". "cutout" by default.
