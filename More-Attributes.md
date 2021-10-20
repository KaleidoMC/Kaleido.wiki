More Attributes

### `food`

 - value: Object

Makes item edible.

#### Example:

```json
{
"food": {
  "nutrition": 2, // mandatory
  "saturation": 0.5, // mandatory
  "fast": false,
  "alwaysEat": false,
  "meat": false,
  "animation": "eat", // or "drink", "none"
  "effect": [
    {
      "probability": 1,
      "effect": "speed",
      "duration": 100, // in tick
      "amplifier": 0,
      "ambient": false,
      "visible": true
    },
    {
      "probability": 0.5,
      "effect": "poison",
      "duration": 100, // in tick
    }
  ]
}
}
```