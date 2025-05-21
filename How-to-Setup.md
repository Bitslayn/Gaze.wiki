# Setting up your model

There are two types of eyes you can create, that being **flat UV** eyes and **layered/animated** eyes. These depend entirely on preference.

## Layered Eyes

For layered eyes, you want to create modelparts for your eyes, eyelashes (optional), eyelids, and sclera (the back of your eyes). They should be evenly spaced apart, roughly 0.01 pixels apart for each. Make sure to parent your eyebrows to your eyelids so they move together.

There are examples which have all this set up to download (here) -- LINK HERE

<img src="https://github.com/user-attachments/assets/b0fa121a-2137-4fdf-a7ce-078b0c152ea7" height="350px"> <img src="https://github.com/user-attachments/assets/86ec3612-0c2e-470a-a540-b746de9d23aa" height="350px">

## UV Eyes

UV eyes are a bit easier to make, requiring only a texture. To begin, make a separate texture, and make it 3x the width and height of your face texture. If your face is 8x8 pixels, this texture should be 24x24 pixels.

<img src="https://github.com/user-attachments/assets/47f5fb0e-55d0-4d68-84b9-a552315a33b4" height="350px">

# Basic Installation

To install Gaze API, simple download the **Gaze.lua** (Link here or here) and put the file inside your avatar.

# Setting up Gaze

For all the next steps you'll need to require the main **Gaze.lua** file.
Like so:

```lua
local gaze = require("Gaze")
```

If you put **Gaze.lua** inside a folder it would be:

```lua
local gaze = require("folderName.Gaze")
```

## New Eye Animation

### Frontal Eyes

```lua
local gaze = require("Gaze") -- Require reminder !

-- Create a new gaze. We don't provide any arguments as the head is in-line with our camera.
-- See advanced setup* if you have multiple heads / different camera.
local mainGaze = gaze:newGaze()

-- We will create a newAnim here in this example, providing the animations we just created (or will create, see LINK TO SETTING UP GAZE ANIMATION**).
-- One for Horizontal Movement and one for Vertical Movement.
mainGaze:newAnim(animations.model.LookHorizontal, animations.model.LookVertical)

-- We also created a blink animation**, so we will put it here as well!
mainGaze:newBlink(animations.model.Blink)
```

\* See [Advanced Setup](https://github.com/Bitslayn/Gaze/wiki/How-to-Setup#Advanced-Setup).

\*\* See [Setting up a Blink Animation](https://github.com/Bitslayn/Gaze/wiki/How-to-Setup#Blinking).

### Side Eyes

```lua
local gaze = require("Gaze") -- Reminder ! :3

-- Create a new gaze. We don't provide any arguments as the head is in-line with our camera.
-- See advanced setup* if you have multiple heads / different camera.
local mainGaze = gaze:newGaze()

-- We will create a newAnim here in this example, providing the animations we just created (or will create, see LINK TO SETTING UP GAZE ANIMATION**).
-- One for Horizontal Movement and one for Vertical Movement.
mainGaze:newAnim(animations.model.LookHorizontal, animations.model.LookVertical)

-- We also created a blink animation**, so we will put it here.
mainGaze:newBlink(animations.model.Blink)
```

\* See [Advanced Setup](https://github.com/Bitslayn/Gaze/wiki/How-to-Setup#Advanced-Setup).

\*\* See [Setting up a Blink Animation](https://github.com/Bitslayn/Gaze/wiki/How-to-Setup#Blinking).

### Setting up a Gaze Eye Animation

#### Horizontal Movement

In our setup from earlier (link here), we decided to use `:newAnim()` for the movement of the eyes.
So let's set that up! First we want to make an animation. The name doesn't matter as long as you path it right in the script, e.g.: `animations.SillyModel.LookingHorizontal`.

Gaze sets the time of the animation according to if it's looking left, right or forwards, the timestamps being: 0s - 0.5s - 1s respectively.
It is recommended to make a keyframe for each timestamp to get the desired look!
_(By the way, the little flags are just decorational)_

These are our left, not the player's left.

So to look forwards we'll make a keyframe at 0.5 and position our eyes however we want them to look like while looking forwards! **At 0.5s**

We will also do the same for looking left! **At 0s**

And a final keyframe for looking right! **At 1s**

<img src="https://github.com/user-attachments/assets/b6dd78b3-ed50-4cf3-a9f0-b48c907f02ca" height="350px"> <img src="https://github.com/user-attachments/assets/38cac099-b369-4186-9d84-cb9bfdcdb0b6" height="350px"> <img src="https://github.com/user-attachments/assets/35c6161c-bbac-4565-b998-93d93bd7ae22" height="350px">

#### Vertical Movement

We will be repeating the same steps as horizontal movement but Vertically! Watch out so you don't fall!

First upwards! **At 0s** - Then forwards! **At 0.5s** - Then downwards! **At 1s**

<img src="https://github.com/user-attachments/assets/8d4de326-0e3a-4106-be2a-14725c1c636e" height="350px"> <img src="https://github.com/user-attachments/assets/38cac099-b369-4186-9d84-cb9bfdcdb0b6" height="350px"> <img src="https://github.com/user-attachments/assets/c7a513f5-6d1a-4e1b-97f7-a2c38d5a745c" height="350px">

#### Blinking

In our setup from earlier (link here), we decided to use `:newBlink()` for the blinking of the eyes.
First we want to make an animation. The name doesn't matter as long as you path it right in the script, e.g.: `animations.SillyModel.EpicBlinkingAnimation`.
Baby simple! Just make an animation to play whenever you blink!

<img src="https://github.com/user-attachments/assets/c8e6ba15-19ad-4bb2-bba7-6df903ddb624" height="350px">

## New Eye Classic

### Frontal Eyes

```lua
local gaze = require("Gaze") -- Remember to save it and require it like this!!!

-- Create a new gaze. We don't provide any arguments as the head is in-line with our camera*.
local mainGaze = gaze:newGaze()

-- Here we path to a model called Irises for the eyes, and store it to the variable "Irises".
local Irises = models.model.root.Head.Eyes.Irises

-- We will create two newEyes, one for each eye, and provide the bounds.
mainGaze:newEye(Irises.LeftIris, 0.25, 1.25, 0.5, 0.5)

-- We will create the second eye, the RightIris.
mainGaze:newEye(Irises.RightIris, 1.25, 0.25, 0.5, 0.5)

-- We also created a blink animation**, so we will put it here.
mainGaze:newBlink(animations.model.Blink)
```

\* See [Advanced Setup](https://github.com/Bitslayn/Gaze/wiki/How-to-Setup#Advanced-Setup).

\*\* See [Setting up a Blink Animation](https://github.com/Bitslayn/Gaze/wiki/How-to-Setup#Blinking).

### Side Eyes

```lua
local gaze = require("Gaze") -- Don't gogor!!!

-- Create a new gaze. We don't provide any arguments as the head is in-line with our camera*.
local mainGaze = gaze:newGaze()

-- We'll save the irises path to a nice little variable to save space!
local Irises = models.model.root.Head.Eyes.Irises

-- We will create two newEyes, one for each eye, and provide the bounds.
-- The true is to specify that it is a side-eye, sadly our character does NOT have binocular vision.
mainGaze:newEye(Irises.LeftIris, -0.25, -1, 0.5, 0.5, true)

-- MAKE SURE THE LEFT IS NEGATIVE AND RIGHT IS POSITIVE.
-- Left moves to the negative Z in blockbench :), hence that. Thanks Bitslayn.
mainGaze:newEye(Irises.RightIris, 1, 0.25, 0.5, 0.5, true)

-- We also created a blink animation**,, so we will put it here.
mainGaze:newBlink(animations.model.Blink)
```

\* See [Advanced Setup](https://github.com/Bitslayn/Gaze/wiki/How-to-Setup#Advanced-Setup).

\*\* See [Setting up a Blink Animation](https://github.com/Bitslayn/Gaze/wiki/How-to-Setup#Blinking).

## New Eye UV

### Frontal Eyes (UNFINISHED)

Pixel Look? Never heard of her.
Let's setup UV Frontal Eyes!

```lua
local gaze = require("Gaze") -- Reminder once more (I'll do this everytime)

-- Create a new gaze. We don't provide any arguments as the head is in-line with our camera*.
local mainGaze = gaze:newGaze()

-- We will create a newUV here in this example, providing the modelpart we just created.
mainGaze:newUV(models.model.root.Head.Face)

-- We also created a blink animation**, so we will put it here.
mainGaze:newBlink(animations.model.Blink)
```

\* See [Advanced Setup](https://github.com/Bitslayn/Gaze/wiki/How-to-Setup#Advanced-Setup).

\*\* See [Setting up a Blink Animation](https://github.com/Bitslayn/Gaze/wiki/How-to-Setup#Blinking).

![UV Face Atlas](https://github.com/user-attachments/assets/47f5fb0e-55d0-4d68-84b9-a552315a33b4)

### Side Eyes (UNFINISHED)

Left face.

![UV Left Face Atlas](https://github.com/user-attachments/assets/a1698341-ba7a-42eb-a381-48bd610741e2)

Right face.

![UV Right Face Atlas](https://github.com/user-attachments/assets/9940c308-b8a9-48c0-a031-c3035b6b13fe)

# Advanced Setup

### Multiple Frontal Eyes

```lua
local gaze = require("Gaze") -- Reminder!

local root = models.model.root; -- We store the root since we'll reuse it! Saving space!

local main = gaze:newGaze()
local left = gaze:newGaze(root.Left, root.Left.Eyes.Sclera)
local right = gaze:newGaze(root.Right, root.Right.Eyes.Sclera)

local anims = animations.model -- Saving space! :D

-- See the New Animation* (link)
main:newAnim(anims.HeadLookHorizontal, anims.HeadLookVertical) -- We put the first animation to define horizontal movement, and the second animation for vertical movement.
main:newBlink(anims.HeadBlink)

-- Setting up left!
left:newAnim(anims.LeftLookHorizontal, anims.LeftLookVertical)
main:newBlink(anims.LeftBlink)

-- Setting up right!
right:newAnim(anims.RightLookHorizontal, anims.RightLookVertical)
main:newBlink(anims.RightBlink)

-- Now we'll setup the configuration !

-- We will now configure the turn strength for the left and right head.
-- The turnStrength is 22.5 degrees, so we don't need to set up main for it.
-- As seen by the commented out code, that is technically how it would look like.**

-- main.config.turnStrength = 22.5
left.config.turnStrength = 45
right.config.turnStrength = 45


-- We will now make only the main head turn towards the player's look direction.
-- We will make only the left and right head face towards placed and broken blocks.
-- The default for faceBlocks is false.
-- **

-- main.config.faceBlocks = false
left.config.faceBlocks = true
right.config.faceBlocks = true


-- We will now make only the main head turn towards the player's look direction
-- And since we didn't set that value to true in left and right they'll default to false
-- The default for faceDirection is false.
-- **

-- main.config.faceDirection = false
left.config.faceDirection = true
right.config.faceDirection = true

```

\*\* See [Setting up a Gaze Eye Animation](https://github.com/Bitslayn/Gaze/wiki/How-to-Setup#Setting-up-a-Gaze-Eye-Animation).
