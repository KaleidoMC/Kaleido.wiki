# Resource Pack

Kaleido's resource pack has no differences with a standard resource pack.

[Resource Pack Wiki](https://minecraft.fandom.com/wiki/Resource_Pack)

But here are few points:
1. All Kaleido models should be put in `models/kaleido` folder. Parent models can still be put in anywhere.
2. `(blockstate).json` is not needed.
3. Block's language key is "kaleido.decor.(namespace).(kaleido_definition)", if you want to rename or localize it.

## OBJ Models

To reference a OBJ model, you have to write an additional JSON file. For the format please check the model JSON part of [this tutorial](https://boson-english.v2mcdev.com/specialmodel/obj-model.html).

Example:
```json
{
  "loader": "forge:obj",
  "model": "kaleido_test:models/kaleido/test.obj",
  "flip-v": true,
  "textures": {
    "particle": "minecraft:block/dirt"
  },
  "detectCullableFaces": false,
  "diffuseLighting": true,
  "ambientToFullbright": false
}
```

# Data Pack

[Data Pack Wiki](https://minecraft.fandom.com/wiki/Data_Pack)


## (kaleido_definition).json

`(kaleido_definition).json` is core file that define behaviors and properties. Every block or item should be defined in `data/(namespace)/kaleido/(kaleido_definition).json`. Namespace and file name need to be the same as corresponding model file in resource pack.

All options are optional, which means you can simply put an empty object (`{}`) as content.

### `template`

Uses pre-defined behaviors. Once specified, some options may not work.

Allowed values:
 - "block": Standard solid block, like stone or diamond block.
 - "item": Not placeable.
 - "horizontal": Solid block has 4 horizontal facing, like carved pumpkin or glazed terracotta.
 - "directional": Solid block has 6 directional facing, like piston or observer block.
 - "pillar": Solid rotatable pillar, like log block.

### `group`

Allows player to right click block with empty hand to cycle models in the same group. Can be a namespaced string (ResourceLocation).

### `sound`

Sets block's sound type. "wood" by default. All sound types can be found [here](https://github.com/KaleidoMC/Kaleido/blob/1.16/src/main/java/snownee/kaleido/core/util/SoundTypeEnum.java).

### `nbt`

Sets item's initial NBT. Can be an json object to represent the NBT.

### `behavior` or `behaviors`

Behavior provides the ability to define interactive behaviors, like right-clicking block to sit there, or switch to another block.

Can be string or object, or a list of them. A string is equivalent to a object that only specifies the type to the string. You can define multiple behaviors using "behaviors".

### `price`

Can be any natural number. Token amount that required to exchange this item. 1 by default.

### `reward`

Can be true or false. If it is a reward, it will be automatically unlocked once a player unlocks all normal item in the same namespace. false by default.

***

### *These following options are available only when `template` is not specified:*

### `renderType` or `renderTypes`

Sets rendering layer for texture. Can be: "solid", "cutout", "cutoutMipped", "translucent", or a list of them. "solid" by default.

### `shape`

Sets block's shape. Can be "empty", "block", or result from BlockBench's VoxelShape Generators plugin. "empty" by default.

### `noCollision`

Can be true or false. Removes collision shape. false by default.

### `glass`

Can be true or false. Makes block behave like glass block. No shade and no culling face if its neighbor is the same block. false by default.

### `offset`

Sets block random offset type. Can be "NONE", "XYZ" or "XZ". "NONE" by default.

### Examples

#### default.json

```json
{}
```

#### glass.json

```json
{
   "shape": "block",
   "renderType": "cutout",
   "glass": true,
   "sound": "glass"
}
```

#### custom-shape.json

```json
{
   "shape":"VoxelShapes.join(Block.box(7.5, 0, 0, 8, 1, 1), Block.box(0, 0, 3, 12, 1, 16), IBooleanFunction.OR)"
}
```

#### transform.json

```json
{
   "template":"directional",
   "behavior":{
      "type":"onUseBlock",
      "action":{
         "type":"transform",
         "block":"stone"
      }
   }
}
```
