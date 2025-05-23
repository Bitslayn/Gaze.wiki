# FOXGazeAPI

## Creating a gaze

### `newGaze()`

Creates a new gaze. A gaze controls looking and can be created per head

Gazes can have eyes, animations that follow your gaze, UV eyes, and blinking animations.

**Parameters:**

$\color{#FF0000}{*}$ required

| Name     | Type      | Description                                       |
| -------- | --------- | ------------------------------------------------- |
| head     | ModelPart | The head ModelPart                                |
| eyePivot | ModelPart | A pivot where your eyes are on the head ModelPart |

**Returns:**

| Type                | Description             |
| ------------------- | ----------------------- |
| [FOXGaze](#foxgaze) | The created gaze object |

```lua
-- WIP
```

---

## Target overrides

### `setGlobalTargetOverride()`

Sets the target override for all gazes of all players. This is only applied on the host.

If this is a Vector2, it moves your eyes to that position on the face, starting from 0, 0 being the center, 1, 1 being upper left, and -1, -1 being lower left.

If this is a Vector3, makes the eyes track that block coordinate.

If this is an entity, makes the eyes track that entity.

If this is nil, unsets the current override.

**Parameters:**

$\color{#FF0000}{*}$ required

| Name   | Type                     | Description |
| ------ | ------------------------ | ----------- |
| target | Vector2\|Vector3\|Entity | -           |

**Returns:**

| Type                      | Description               |
| ------------------------- | ------------------------- |
| [FOXGazeAPI](#foxgazeapi) | Returns self for chaining |

```lua
-- WIP
```

---

### `getGlobalTargetOverride()`

Returns the viewer's target override

**Returns:**

| Type                      | Description               |
| ------------------------- | ------------------------- |
| [FOXGazeAPI](#foxgazeapi) | Returns self for chaining |

```lua
-- WIP
```

---

## Management

### `debugMode()`

Sets the enabled state for debug mode

Debug mode draws a line of particles from all gazes of all players to their gaze targets. This is only seen by the host.

**Parameters:**

$\color{#FF0000}{*}$ required

| Name    | Type    | Description |
| ------- | ------- | ----------- |
| enabled | boolean | -           |

**Returns:**

| Type                      | Description               |
| ------------------------- | ------------------------- |
| [FOXGazeAPI](#foxgazeapi) | Returns self for chaining |

```lua
-- WIP
```

---

### `unsetPrimary()`

Sets the enabled state for debug mode

Debug mode draws a line of particles from all gazes of all players to their gaze targets. This is only seen by the host.

**Returns:**

| Type                      | Description               |
| ------------------------- | ------------------------- |
| [FOXGazeAPI](#foxgazeapi) | Returns self for chaining |

```lua
-- WIP
```

# FOXGaze

This class uses methods from [FOXGaze.Generic](#foxgazegeneric)

## Creating gaze children

### `newEye()`

Creates a new eye

The left, right, up, and down params are the bounds. The left and right bounds should be mirrored for each eye

Below are some recommendations for left and right eye bounds

`Left eye` - 0.25, 1.25, 0.5, 0.5

`Right eye` - 1.25, 0.25, 0.5, 0.5

If the eye is on the side of the head, make set side to true

**Parameters:**

$\color{#FF0000}{*}$ required

| Name                         | Type      | Description                                                                                                          |
| ---------------------------- | --------- | -------------------------------------------------------------------------------------------------------------------- |
| element $\color{#FF0000}{*}$ | ModelPart | The eye ModelPart                                                                                                    |
| left                         | number    | `0.25` How far to the left this eye can move from its initial position                                               |
| right                        | number    | `1.25` How far to the right this eye can move from its initial position                                              |
| up                           | number    | `0.5` How far up this eye can move from its initial position                                                         |
| down                         | number    | `0.5` How far down this eye can move from its initial position                                                       |
| side                         | boolean   | `false` If this eye is on the side of the head. If this is a left eye, the left and right bounds should be negative. |

**Returns:**

| Type                       | Description            |
| -------------------------- | ---------------------- |
| [FOXGaze.Eye](#foxgazeeye) | The created eye object |

```lua
-- WIP
```

---

### `newAnim()`

Creates a new animation

The horizontal animation should look negative x or left at 0 seconds, center at 0.5 seconds, and positive x or right at 1 seconds

The vertical animation should look up at 0 seconds, center at 0.5 seconds, and down at 1 seconds

The dampen argument can be a number from 0 to 1, with 0 being default with no dampening, and 1 being your animation doesn't play at all.

**Parameters:**

$\color{#FF0000}{*}$ required

| Name                            | Type      | Description                                                          |
| ------------------------------- | --------- | -------------------------------------------------------------------- |
| horizontal $\color{#FF0000}{*}$ | Animation | The horizontal animation                                             |
| vertical $\color{#FF0000}{*}$   | Animation | The vertical animation                                               |
| dampen                          | number    | `0` How much dampening should be applied when lerping the animations |

**Returns:**

| Type                                   | Description                  |
| -------------------------------------- | ---------------------------- |
| [FOXGaze.Animation](#foxgazeanimation) | The created animation object |

```lua
-- WIP
```

---

### `newUV()`

Creates a new UV

The ModelPart should be the player's face, with the UV mapped to the center of a set of 9 faces in a square

The top right face should look up-right, and the bottom left face should look bottom-left

**Parameters:**

$\color{#FF0000}{*}$ required

| Name                         | Type      | Description                                                                               |
| ---------------------------- | --------- | ----------------------------------------------------------------------------------------- |
| element $\color{#FF0000}{*}$ | ModelPart | The ModelPart to apply UV transformations to. This should NOT just be your head ModelPart |

**Returns:**

| Type                     | Description           |
| ------------------------ | --------------------- |
| [FOXGaze.UV](#foxgazeuv) | The created UV object |

```lua
-- WIP
```

---

### `newBlink()`

Creates a new blink animation

The animation will play randomly when the player isn't sleeping

**Parameters:**

$\color{#FF0000}{*}$ required

| Name                           | Type      | Description            |
| ------------------------------ | --------- | ---------------------- |
| animation $\color{#FF0000}{*}$ | Animation | The blinking animation |

**Returns:**

| Type                           | Description              |
| ------------------------------ | ------------------------ |
| [FOXGaze.Blink](#foxgazeblink) | The created blink object |

```lua
-- WIP
```

---

## Target overrides

### `setTargetOverride()`

Sets this gaze's target override

If this is a Vector2, it moves your eyes to that position on the face, starting from 0, 0 being the center, 1, 1 being upper left, and -1, -1 being lower left.

If this is a Vector3, makes the eyes track that block coordinate.

If this is an entity, makes the eyes track that entity.

If this is nil, unsets the current override.

**Parameters:**

$\color{#FF0000}{*}$ required

| Name   | Type                     | Description |
| ------ | ------------------------ | ----------- |
| target | Vector2\|Vector3\|Entity | -           |

**Returns:**

| Type                | Description               |
| ------------------- | ------------------------- |
| [FOXGaze](#foxgaze) | Returns self for chaining |

```lua
-- WIP
```

---

### `getTarget()`

Returns the target or nil

**Returns:**

| Type                     | Description |
| ------------------------ | ----------- |
| Vector2\|Vector3\|Entity | -           |

```lua
-- WIP
```

---

### `getTargetOverride()`

Returns the target override or nil

**Returns:**

| Type                     | Description |
| ------------------------ | ----------- |
| Vector2\|Vector3\|Entity | -           |

```lua
-- WIP
```

---

## Management

### `setAsPrimary()`

Sets the current gaze as primary, allowing this gaze to set the vanilla head offset rotation

**Returns:**

| Type                | Description              |
| ------------------- | ------------------------ |
| [FOXGaze](#foxgaze) | Return self for chaining |

```lua
-- WIP
```

---

## Fields

### `config`

This gaze's configs

A more in-depth guide to configs can be found [here](https://github.com/Bitslayn/Gaze/wiki/3.-Configuring-your-gaze)

| Field            | Type    | Default | Description                                                                                                   |
| ---------------- | ------- | ------- | ------------------------------------------------------------------------------------------------------------- |
| `socialInterest` | number  | `0.8`   | A number from 0 to 1, how interested this gaze is in entities, 0 being completely uninterested                |
| `soundInterest`  | number  | `0.5`   | A number from 0 to 1, how interested this gaze is in sounds, 0 being completely uninterested                  |
| `gazeCooldown`   | number  | `20`    | After an action takes focus (e.g., played sound or chat message), how many ticks until another can take focus |
| `actionCooldown` | number  | `100`   | How long after swinging, moving fast, or looking at an entity should the gaze switch to something else        |
| `lookInterval`   | number  | `5`     | How often in ticks the gaze has a chance to change                                                            |
| `lookChance`     | number  | `0.1`   | A number from 0 to 1, the chance at which the gaze will automatically change                                  |
| `blinkFrequency` | number  | `7`     | How often in ticks the gaze has a chance to blink                                                             |
| `turnStrength`   | number  | `22.5`  | The furthest the head should rotate in a single direction                                                     |
| `turnDampen`     | number  | `0.7`   | A number from 0 to 1, with 0 being no dampening, and 1 meaning the head doesn't turn at all                   |
| `faceEntities`   | boolean | `true`  | Whether the head should rotate when the gaze looks at entities                                                |
| `faceBlocks`     | boolean | `false` | Whether the head should rotate when the gaze looks at blocks                                                  |
| `faceDirection`  | boolean | `false` | Whether the head should rotate when there are no gaze targets, or the player is focused                       |
| `doRandomGaze`   | boolean | `true`  | Whether this gaze should run processes to automatically set the target gaze                                   |

### `children`

Stores all the created eyes, anims, UVs, and blinks for this gaze

### `isPrimary`

Whether this gaze is considered the primary gaze. The primary gaze directly sets the vanilla head's offset rotation

### `head`

The head ModelPart

### `eyePivot`

A pivot where your eyes are on the head ModelPart

# FOXGaze.Generic

These methods can run on ALL gaze objects

## Management

### `enable()`

Enables this FOXGaze object

**Returns:**

| Type                               | Description               |
| ---------------------------------- | ------------------------- |
| [FOXGaze.Generic](#foxgazegeneric) | Returns self for chaining |

```lua
-- WIP
```

---

### `disable()`

Disables this FOXGaze object

**Returns:**

| Type                               | Description               |
| ---------------------------------- | ------------------------- |
| [FOXGaze.Generic](#foxgazegeneric) | Returns self for chaining |

```lua
-- WIP
```

---

### `setEnabled()`

Disables this FOXGaze object

**Parameters:**

$\color{#FF0000}{*}$ required

| Name                         | Type    | Description |
| ---------------------------- | ------- | ----------- |
| enabled $\color{#FF0000}{*}$ | boolean | -           |

**Returns:**

| Type                               | Description               |
| ---------------------------------- | ------------------------- |
| [FOXGaze.Generic](#foxgazegeneric) | Returns self for chaining |

```lua
-- WIP
```

---

### `zero()`

Resets this FOXGaze object to its initial position

**Returns:**

| Type                               | Description               |
| ---------------------------------- | ------------------------- |
| [FOXGaze.Generic](#foxgazegeneric) | Returns self for chaining |

```lua
-- WIP
```

---

### `getUUID()`

Gets this FOXGaze object's UUID

**Returns:**

| Type   | Description          |
| ------ | -------------------- |
| string | The UUID as a string |

```lua
-- WIP
```

---

### `remove()`

Removes this FOXGaze object

```lua
-- WIP
```

# FOXGaze.Eye

This class uses methods from [FOXGaze.Generic](#foxgazegeneric)

## Fields

### `element`

The eye ModelPart

### `left`

How far to the left this eye can move from its initial position

### `right`

How far to the right this eye can move from its initial position

### `up`

How far up this eye can move from its initial position

### `down`

How far down this eye can move from its initial position

### `side`

If this eye is on the side of the head

# FOXGaze.Animation

This class uses methods from [FOXGaze.Generic](#foxgazegeneric)

## Fields

### `horizontal`

The horizontal animation

### `vertical`

The vertical animation

### `dampen`

How much dampening should be applied when lerping the animations

# FOXGaze.UV

This class uses methods from [FOXGaze.Generic](#foxgazegeneric)

## Fields

### `element`

The ModelPart to apply UV transformations to

# FOXGaze.Blink

This class uses methods from [FOXGaze.Generic](#foxgazegeneric)

## Fields

### `animation`

The blinking animation
