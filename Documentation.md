# FOXGazeAPI

## Creating a gaze

### `newGaze()`

Creates a new gaze. A gaze controls looking and can be created per head

Gazes can have eyes, animations that follow your gaze, UV eyes, and blinking animations.

**Parameters:**

$\color{#FF0000}{*}$ required

| Name     | Type      | Description |
| -------- | --------- | ----------- |
| head     | ModelPart | -           |
| eyePivot | ModelPart | -           |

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

| Name                         | Type      | Description |
| ---------------------------- | --------- | ----------- |
| element $\color{#FF0000}{*}$ | ModelPart | -           |
| left                         | number    | -           |
| right                        | number    | -           |
| up                           | number    | -           |
| down                         | number    | -           |
| side                         | boolean   | -           |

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

| Name                            | Type      | Description |
| ------------------------------- | --------- | ----------- |
| horizontal $\color{#FF0000}{*}$ | Animation | -           |
| vertical $\color{#FF0000}{*}$   | Animation | -           |
| dampen                          | number    | -           |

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

| Name                         | Type      | Description |
| ---------------------------- | --------- | ----------- |
| element $\color{#FF0000}{*}$ | ModelPart | -           |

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

| Name                           | Type      | Description |
| ------------------------------ | --------- | ----------- |
| animation $\color{#FF0000}{*}$ | Animation | -           |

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

| Field            | Type    | Default | Description                                                                                                   |
| ---------------- | ------- | ------- | ------------------------------------------------------------------------------------------------------------- |
| `socialInterest` | number  | `0.8`   | A number from 0 to 1, how interested this gaze is in entities, 0 being completely uninterested                |
| `soundInterest`  | number  | `0.5`   | A number from 0 to 1, how interested this gaze is in sounds, 0 being completely uninterested                  |
| `actionCooldown` | number  | `20`    | After an action takes focus (e.g., played sound or chat message), how many ticks until another can take focus |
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

### `left`

### `right`

### `up`

### `down`

### `side`

# FOXGaze.Animation

This class uses methods from [FOXGaze.Generic](#foxgazegeneric)

## Fields

### `horizontal`

### `vertical`

### `dampen`

# FOXGaze.UV

This class uses methods from [FOXGaze.Generic](#foxgazegeneric)

## Fields

### `element`

# FOXGaze.Blink

This class uses methods from [FOXGaze.Generic](#foxgazegeneric)

## Fields

### `animation`
