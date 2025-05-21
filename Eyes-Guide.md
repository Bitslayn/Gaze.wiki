# Layered Eyes

For layered eyes, you want to create modelparts for your eyes, brows (optional), eyelids, and sclera (the back of your eyes). They should be evenly spaced apart, roughly 0.01 pixels apart for each. Make sure to parent your eyebrows to your eyelids so they move together.

You can download example avatars with all this done for you LINK HERE

<img src="https://github.com/user-attachments/assets/b0fa121a-2137-4fdf-a7ce-078b0c152ea7" width="50%"> <img src="https://github.com/user-attachments/assets/86ec3612-0c2e-470a-a540-b746de9d23aa" width="30%">

For the next part, this depends again on preference, whether you want to create animations to control your eyes or have it done similarly to SquAPI eyes.

## Animation Method

### Horizontal Movement

First we want to make an animation. The name doesn't matter as long as you path it right in the script, e.g.: `animations.SillyModel.LookingHorizontal`.

Gaze sets the time of the animation according to if it's looking left, right or forwards, the timestamps being: 0s - 0.5s - 1s respectively.
It is recommended to make a keyframe for each timestamp to get the desired look!
_(By the way, the little flags are just decorational)_

These are our left, not the player's left.

| Position | Left      | Middle      | Right    |
| -------- | --------- | ----------- | -------- |
| Time     | 0 seconds | 0.5 seconds | 1 second |

<img src="https://github.com/user-attachments/assets/b6dd78b3-ed50-4cf3-a9f0-b48c907f02ca" width="30%"> <img src="https://github.com/user-attachments/assets/38cac099-b369-4186-9d84-cb9bfdcdb0b6" width="30%"> <img src="https://github.com/user-attachments/assets/35c6161c-bbac-4565-b998-93d93bd7ae22" width="30%">

### Vertical Movement

We will be repeating the same steps as horizontal movement but Vertically! Watch out so you don't fall!

| Position | Up        | Middle      | Down     |
| -------- | --------- | ----------- | -------- |
| Time     | 0 seconds | 0.5 seconds | 1 second |

<img src="https://github.com/user-attachments/assets/8d4de326-0e3a-4106-be2a-14725c1c636e" width="30%"> <img src="https://github.com/user-attachments/assets/38cac099-b369-4186-9d84-cb9bfdcdb0b6" width="30%"> <img src="https://github.com/user-attachments/assets/c7a513f5-6d1a-4e1b-97f7-a2c38d5a745c" width="30%">

### Setting up the code

Made you look! This step also involves some code, but it's super simple so don't go bailing on me now. Make sure you index your own animations and don't just copy and paste the code.

```lua
local gaze = require("Gaze") -- Require reminder !

-- Create a new gaze
-- See advanced setup if you have multiple heads,
-- or your main head doesn't use the head parent type
local mainGaze = gaze:newGaze()

-- We wil insert the paths to the animations we just created
-- (Don't remove the comma between your animations)
mainGaze:newAnim(
  --[[HORIZONTAL ANIMATION PATH]],
  --[[VERTICAL ANIMATION PATH]]
)
```

If you don't know how to index animations, please follow the [Figura Animations Tutorial](https://figura-wiki.pages.dev/tutorials/Animations)

## Classic Method

This method is similar to how eyes are set up in SquAPI. Depending on where your eyes are placed, you'll want to follow the corresponding example.

### Frontal Eyes

```lua
local gaze = require("Gaze") -- Remember to save it and require it like this!!!

-- Create a new gaze
-- See advanced setup if you have multiple heads,
-- or your main head doesn't use the head parent type
local mainGaze = gaze:newGaze()

-- Here we path to a model called Irises for the eyes, and store it to the variable "Irises".
local Irises = models.model.root.Head.Eyes.Irises

-- We will create two newEyes, one for each eye, and provide the bounds.
mainGaze:newEye(Irises.LeftIris, 0.25, 1.25, 0.5, 0.5)

-- We will create the second eye, the RightIris.
mainGaze:newEye(Irises.RightIris, 1.25, 0.25, 0.5, 0.5)
```

### Side Eyes

The major difference between this snippet and the above is that the left eye has its directions set negative. You will also provide an additional argument stating that the eye should move along the z axis rather than the x axis.

```lua
local gaze = require("Gaze") -- Don't gogor!!!

-- Create a new gaze
-- See advanced setup if you have multiple heads,
-- or your main head doesn't use the head parent type
local mainGaze = gaze:newGaze()

-- We'll save the irises path to a nice little variable to save space!
local Irises = models.model.root.Head.Eyes.Irises

-- We will create two newEyes, one for each eye, and provide the bounds.
-- The true is to specify that it is a side-eye, sadly our character does NOT have binocular vision.
mainGaze:newEye(Irises.LeftIris, -0.25, -1.25, 0.5, 0.5, true)

-- MAKE SURE THE LEFT IS NEGATIVE AND RIGHT IS POSITIVE.
-- Left moves to the negative Z in blockbench :), hence that. Thanks Bitslayn.
mainGaze:newEye(Irises.RightIris, 1.25, 0.25, 0.5, 0.5, true)
```

## Blinking

For either method you choose, creating a blink is the same. First we want to make an animation. The name doesn't matter as long as you path it right in the script, e.g.: `animations.SillyModel.EpicBlinkingAnimation`.
Baby simple! Just make an animation to play whenever you blink!

<img src="https://github.com/user-attachments/assets/c8e6ba15-19ad-4bb2-bba7-6df903ddb624" height="350px">

Add this to the end of your code, making sure to change what is indexed for your animation.

```lua
mainGaze:newBlink(animations.model.Blink)
```

# UV Eyes

UV eyes are a bit easier to make, requiring only a texture. To begin, make a separate texture, and make it 3x the width and height of your face texture. If your face is 8x8 pixels, this texture should be 24x24 pixels.

For this guide, we will use the default Figura avatar with this face template.

<img src="https://github.com/user-attachments/assets/47f5fb0e-55d0-4d68-84b9-a552315a33b4" height="240px">

Hide the front face texture,

<img src="https://github.com/user-attachments/assets/99d75d4c-33a8-43c5-8afd-7785db770c0e" height="350px">

then create a new cube, scaling it to the size of your face.

<img src="https://github.com/user-attachments/assets/798d64aa-c603-4248-b1be-2bbcd9a64769" height="350px">

Click on the **NORTH** face and move the UV so that it's in the center of the 9 faces.

<img src="https://github.com/user-attachments/assets/0345ce2c-ceba-456f-ac3d-d339dc7915ab">

## Setting up your code

This method is similar to how eyes are set up in SquAPI. Depending on where your eyes are placed, you'll want to follow the corresponding example.

```lua
local gaze = require("Gaze") -- Reminder once more (I'll do this everytime)

-- Create a new gaze
-- See advanced setup if you have multiple heads,
-- or your main head doesn't use the head parent type
local mainGaze = gaze:newGaze()

-- We will create a newUV here in this example, providing the modelpart we just created.
mainGaze:newUV(models.model.root.Head.Face)
```

## Blinking TODO

For either method you choose, creating a blink is the same. First we want to make an animation. The name doesn't matter as long as you path it right in the script, e.g.: `animations.SillyModel.EpicBlinkingAnimation`.
Baby simple! Just make an animation to play whenever you blink!

<img src="https://github.com/user-attachments/assets/c8e6ba15-19ad-4bb2-bba7-6df903ddb624" height="350px">

Add this to the end of your code, making sure to change what is indexed for your animation.

```lua
mainGaze:newBlink(animations.model.Blink)
```
