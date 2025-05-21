# Functions

## FOXGazeAPI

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

| Type    | Description             |
| ------- | ----------------------- |
| FOXGaze | The created Gaze object |

```lua
-- WIP
```

---

### `setGlobalTargetOverride()`

Sets the target override for all gazes of all players. This is only applied on the host.

**Parameters:**

$\color{#FF0000}{*}$ required

| Name   | Type          | Description |
| ------ | ------------- | ----------- |
| target | FOXGazeTarget | -           |

**Returns:**

| Type       | Description               |
| ---------- | ------------------------- |
| FOXGazeAPI | Returns self for chaining |

```lua
-- WIP
```

---

### `getGlobalTargetOverride()`

Returns the viewer's target override

**Returns:**

| Type       | Description               |
| ---------- | ------------------------- |
| FOXGazeAPI | Returns self for chaining |

```lua
-- WIP
```

---

### `debugMode()`

Sets the enabled state for debug mode

Debug mode draws a line of particles from all gazes of all players to their gaze targets. This is only seen by the host.

**Parameters:**

$\color{#FF0000}{*}$ required

| Name    | Type    | Description |
| ------- | ------- | ----------- |
| enabled | boolean | -           |

**Returns:**

| Type       | Description               |
| ---------- | ------------------------- |
| FOXGazeAPI | Returns self for chaining |

```lua
-- WIP
```

---

### `unsetPrimary()`

Sets the enabled state for debug mode

Debug mode draws a line of particles from all gazes of all players to their gaze targets. This is only seen by the host.

**Returns:**

| Type       | Description               |
| ---------- | ------------------------- |
| FOXGazeAPI | Returns self for chaining |

```lua
-- WIP
```

## FOXGaze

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

| Type    | Description             |
| ------- | ----------------------- |
| FOXGaze | The created Gaze object |

```lua
-- WIP
```

---