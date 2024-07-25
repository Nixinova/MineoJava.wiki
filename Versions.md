This page lists all **versions** of Mineo Java.

# 0.0.19

| | |
| -- | -- |
| **Version** | 0.0.19 |
| **Date** | 2024-07-25 |
| **Time** | 20:17 |
| **Data version** | 1.1 |
| &Leftarrow; [0.0.18](#0017) <br> &larr; [0.0.18_1](#0018_1) | &nbsp; |

- Blocks are now placed adjacent to the hovered block face
- Block textures are now applied to each face separately
- Block texels are now larger
- Fixed orientation of block textures

# 0.0.18_1

| | |
| -- | -- |
| **Version** | 0.0.18_1 |
| **Date** | 2024-07-25 |
| **Time** | 16:45 |
| **Data version** | 1.1 |
| &Leftarrow; [0.0.18](#0017) | [0.0.19](#0019) &Rightarrow; |

- Collision is now based per-block instead of from the lowest ground in a column
- Changed player height to 1.8 blocks
- Removed "floor" debug text line

# 0.0.18

| | |
| -- | -- |
| **Version** | 0.0.18 |
| **Date** | 2024-07-25 |
| **Time** | 00:39 |
| **Data version** | 1.1 |
| &Leftarrow; [0.0.17](#0017) <br> &larr; [0.0.17_3](#0017_3) | [0.0.19](#0018) &Rightarrow; <br> [0.0.18_1](#0018_1) &rarr; |

- Added block face culling
- World now only generates along the positive axes
- World now abides by worldSize option again
- World now generates in layers again
  - Top layer is now randomly offset by 1 or 2 blocks
  - Top layer of world is always grass
  - The three layers below the top layer are dirt
  - The rest of the layers down to Y=1 are stone
  - The bottom layer remains bedrock

# 0.0.17_3

| | |
| -- | -- |
| **Version** | 0.0.17_3 |
| **Date** | 2024-07-24 |
| **Time** | 23:03 |
| **Data version** | 1.1 |
| &Leftarrow; [0.0.17](#0017) <br> &larr; [0.0.17_2](#0017_2) | [0.0.18](#0018) &Rightarrow; <br> &nbsp; |

- Fixed movement smoothening
- Improved rendering performance

# 0.0.17_2

| | |
| -- | -- |
| **Version** | 0.0.17_2 |
| **Date** | 2024-07-21 |
| **Time** | 22:28 |
| **Data version** | 1.1 |
| &Leftarrow; [0.0.17](#0017) <br> &larr; [0.0.17_1](#0017_1) | [0.0.18](#0018) &Rightarrow; <br> [0.0.17_3](#0017_3) &rarr; |

- Changed rendering to make closer texels overwrite farther texels

# 0.0.17_1

| | |
| -- | -- |
| **Version** | 0.0.17_1 |
| **Date** | 2024-07-21 |
| **Time** | 22:11 |
| **Data version** | 1.1 |
| &Leftarrow; [0.0.17](#0017) <br> &nbsp; | [0.0.18](#0018) &Rightarrow; <br> [0.0.17_2](#0017_2) &rarr; |

- Changed rendering culling
- Tweaked world generation

# 0.0.17

| | |
| -- | -- |
| **Version** | 0.0.17 |
| **Date** | 2024-07-21 |
| **Time** | 21:47 |
| **Data version** | 1.1 |
| &Leftarrow; [0.0.16](#0016) <br> &larr; [0.0.16_1](#0016_1) | [0.0.18](#0018) &Rightarrow; <br> [0.0.17_1](#0017_1) &rarr; |

- Re-added distance fog effect
- Blocks are now only rendered within the specified renderDistance
- Changed default gamma to 1.0
- Tweaked raycasting start position

# 0.0.16_1

| | |
| -- | -- |
| **Version** | 0.0.16_1 |
| **Date** | 2024-07-19 |
| **Time** | 13:29 |
| **Data version** | 1.1 |
| &Leftarrow; [0.0.16](#0016) | [0.0.17](#0017) &Rightarrow; |

- Fixed incorrect hovered block calculation
- Changed "lowest ground" debug text line to "floor"
- Removed being able to place blocks by pressing Z

# 0.0.16

| | |
| -- | -- |
| **Version** | 0.0.16 |
| **Date** | 2024-07-19 |
| **Time** | 01:22 |
| **Data version** | 1.1 |
| &Leftarrow; [0.0.15](#0015) <br> &nbsp; | &nbsp; <br> [0.0.16_1](#0016_1) &rarr; |

- Blocks now render in 3D
- Added raycast rendering
- Added cooldown to mouse button actions
- Added "lowest ground", "camera", "angle", and "hovered" debug text lines
- Changed world generation to a test level
- Changed font size of game version to 1.25x
- Blocks can now also be placed by pressing Z

# 0.0.15

| | |
| -- | -- |
| **Version** | 0.0.15 |
| **Date** | 2024-07-13 |
| **Time** | 22:21 |
| **Data version** | 1.1 |
| &Leftarrow; [0.0.14](#0014) <br> &larr; [0.0.14_1](#0014_1) | [0.0.16](#0016) &Rightarrow; <br> &nbsp; |

Reupload of [0.0.14_1](#0014_1).

# 0.0.14_1

| | |
| -- | -- |
| **Version** | 0.0.14_1 |
| **Date** | 2024-07-10 |
| **Time** | 20:30 |
| **Data version** | 1.1 |
| &Leftarrow; [0.0.14](#0014) | [0.0.15](#0015) &Rightarrow; |

- Left click now breaks blocks
- Right click now places blocks on top of another
- Top layer of world is now jagged

# 0.0.14

| | |
| -- | -- |
| **Version** | 0.0.14 |
| **Date** | 2024-07-10 |
| **Time** | 20:03 |
| **Data version** | 1.1 |
| &Leftarrow; [0.0.13](#0013) <br> &larr; [0.0.13_5](#0013_5) | [0.0.15](#0015) &Rightarrow; <br> [0.0.14_1](#0014_1) &rarr; |

- World is now properly 3D
- Game now renders in 2.5D
- Player can now look fully up and down
- World size is now locked to 10 blocks in radius for performance reasons
- Removed distance fog effect

# 0.0.13_5
| | |
| -- | -- |
| **Version** | 0.0.13_5 |
| **Date** | 2024-07-05 |
| **Time** | 06:20 |
| **Data version** | 1.1 |
| &Leftarrow; [0.0.12](#0012) <br> &larr; [0.0.13_4](#0013_4) | [0.0.14](#0014) &Rightarrow; <br> &nbsp; |

- Reverted FPS measuring change
- Changed default sensitivity back to 0.005
- Fixed block duplication at origin
- Fixed textures being mirrored along world origin

# 0.0.13_4

| | |
| -- | -- |
| **Version** | 0.0.13_4 |
| **Date** | 2024-07-04 |
| **Time** | 05:44 |
| **Data version** | 1.1 |
| &Leftarrow; [0.0.12](#0012) <br> &larr; [0.0.13_3](#0013_3) | [0.0.14](#0014) &Rightarrow; <br> [0.0.13_5](#0013_5) &rarr; |

- Changed coordinate display to show current block to 1 decimal place
- Changed Y coordinate origin
- Fixed being able to Shift while in the void

# 0.0.13_3

| | |
| -- | -- |
| **Version** | 0.0.13_3 |
| **Date** | 2024-07-04 |
| **Time** | 04:59 |
| **Data version** | 1.1 |
| &Leftarrow; [0.0.13](#0013) <br> [0.0.13_2](#0013_2) | [0.0.14](#0014) &Rightarrow; <br> [0.0.13_4](#0013_4) &rarr; |

- Changed how FPS is measured
- Changed default sensitivity to 0.003

# 0.0.13_2

| | |
| -- | -- |
| **Version** | 0.0.13_2 |
| **Date** | 2024-07-03 |
| **Time** | 04:55 |
| **Data version** | 1.1 |
| &Leftarrow; [0.0.13](#0013) <br> &larr; [0.0.13_1](#0013_1) | [0.0.14](#0014) &Rightarrow; <br> [0.0.13_3](#0013_3) &rarr; |

- Made game start in windowed fullscreen
- Fixed position of hotbar

# 0.0.13_1

| | |
| -- | -- |
| **Version** | 0.0.13_1 |
| **Date** | 2024-07-03 |
| **Time** | 04:38 |
| **Data version** | 1.1 |
| &Leftarrow; [0.0.13](#0013) <br> &nbsp; | [0.0.14](#0014) &Rightarrow; <br> [0.0.13_2](#0013_2) &rarr; |

- Changed world layer falling to use gravity value
- Fixed double-jumping by implementing a key cooldown
- Fixed Y-position not updating
- Fixed world layer falling effect

# 0.0.13

| | |
| -- | -- |
| **Version** | 0.0.13 |
| **Date** | 2024-06-30 |
| **Time** | 03:34 |
| **Data version** | 1.1 |
| &Leftarrow; [0.0.12](#0012) <br> &larr; [0.0.12_6](#0012_6) | [0.0.14](#0014) &Rightarrow; <br> [0.0.13_1](#0013_1) &rarr; |

- Added a hotbar, showing all available blocks, with the selected block outlined
- Added a preview of the selected block, displayed in top right
- Changed cursor to be white

# 0.0.12_6

| | |
| -- | -- |
| **Version** | 0.0.12_6 |
| **Date** | 2024-06-30 |
| **Time** | 02:20 |
| **Data version** | 1.1 |
| &Leftarrow; [0.0.12](#0012) <br> &larr; [0.0.12_5](#0012_5) | [0.0.13](#0013) &Rightarrow; <br> &nbsp; |

- Changed renderDistance and jumpHeight options to use blocks as a unit
- Changed gamma option scale
- Changed default renderDistance to 50, jumpHeight to 1.0, gamma to 0.8, and gravity to 0.2
- Removed jumpStrength and texturesFolder options
- Upgraded options version to 1.1

# 0.0.12_5

| | |
| -- | -- |
| **Version** | 0.0.12_5 |
| **Date** | 2024-06-30 |
| **Time** | 01:58 |
| **Data version** | 1.0 |
| &Leftarrow; [0.0.12](#0012) <br> &larr; [0.0.12_4](#0012_4) | [0.0.13](#0013) &Rightarrow; <br> [0.0.12_6](#0012_6) &rarr; |

- Changed default gamma to 6.0
- Changed default worldSize to 40
- Changed position of options warning message

# 0.0.12_4

| | |
| -- | -- |
| **Version** | 0.0.12_4 |
| **Date** | 2024-06-28 |
| **Time** | 15:35 |
| **Data version** | 1.0 |
| &Leftarrow; [0.0.12](#0012) <br> &larr; [0.0.12_3](#0012_3) | [0.0.13](#0013) &Rightarrow; <br> [0.0.12_5](#0012_5) &rarr; |

- Player is now put on the ground of the world layer when Shift is unpressed

# 0.0.12_3

| | |
| -- | -- |
| **Version** | 0.0.12_3 |
| **Date** | 2024-06-23 |
| **Time** | 16:02 |
| **Data version** | 1.0 |
| &Leftarrow; [0.0.12](#0012) <br> &larr; [0.0.12_2](#0012_2) | [0.0.13](#0013) &Rightarrow; <br> [0.0.12_4](#0012_4) &rarr; |

- Changed internal coordinate system
- Changed layer falling effect

# 0.0.12_2

| | |
| -- | -- |
| **Version** | 0.0.12_2 |
| **Date** | 2024-06-22 |
| **Time** | 22:43 |
| **Data version** | 1.0 |
| &Leftarrow; [0.0.12](#0012) <br> &larr; [0.0.12_1](#0012_1) | [0.0.13](#0013) &Rightarrow; <br> [0.0.12_3](#0012_3) &rarr; |

- Changed sprint key from Shift to Control
- Player now only falls through world layers when holding Shift
- Fixed Y-position not updating

# 0.0.12_1

| | |
| -- | -- |
| **Version** | 0.0.12_1 |
| **Date** | 2024-06-22 |
| **Time** | 22:20 |
| **Data version** | 1.0 |
| &Leftarrow; [0.0.12](#0012) <br> &nbsp; | [0.0.13](#0013) &Rightarrow; <br> [0.0.12_2](#0012_2) &rarr; |

- Player now slowly falls through the world layers

# 0.0.12

| | |
| -- | -- |
| **Version** | 0.0.12 |
| **Date** | 2024-06-22 |
| **Time** | 22:11 |
| **Data version** | 1.0 |
| &Leftarrow; [0.0.11](#0011) <br> &larr; [0.0.11_2](#0011_2) | [0.0.13](#0013) &Rightarrow; <br> [0.0.12_1](#0012_1) &rarr; |

- Added layers of blocks to the world
- World is made up of bedrock, stone and dirt, dirt, and grass layers
- Go up a layer by jumping

# 0.0.11_2

| | |
| -- | -- |
| **Version** | 0.0.11_2 |
| **Date** | 2024-06-22 |
| **Time** | 20:31 |
| **Data version** | 1.0 |
| &Leftarrow; [0.0.11](#0011) <br> &larr; [0.0.11_1](#0011_1) | [0.0.12](#0012) &Rightarrow; <br> &nbsp; |

- Made void darker

# 0.0.11_1

| | |
| -- | -- |
| **Version** | 0.0.11_1 |
| **Date** | 2024-06-21 |
| **Time** | 02:24 |
| **Data version** | 1.0 |
| &Leftarrow; [0.0.11](#0011) <br> &nbsp; | [0.0.12](#0012) &Rightarrow; <br> [0.0.11_2](#0011_2) &rarr; |

- Changed options file format
- Reset options version to 1.0
- Changed options incompatibility warning message

# 0.0.11

| | |
| -- | -- |
| **Version** | 0.0.11 |
| **Date** | 2024-06-21 |
| **Time** | 01:58 |
| **Data version** | 5 |
| &Leftarrow; [0.0.10](#0010) <br> &larr; [0.0.10_8](#0010_8) | [0.0.12](#0012) &Rightarrow; <br> [0.0.11_1](#0011_1) &rarr; |

- World no longer repeats infinitely
- Added the void
- Changed options file version to 6
- Changed default sprintSpeed to 0.8
- Renamed rotationSpeed option to sensitivity
- Removed skyHeight and groundHeight options
- Fixed world origin being off-center

# 0.0.10_8
*2024-06-20 20:16*
- Store blocks in world as 3D
- Fixed options file initialisation
- Changed options file version to 5

# 0.0.10_7
*2024-06-18 23:54*
- Properly fixed large mouse movement occurring on load
- Game window is now fully focused on load

# 0.0.10_6
*2024-06-18 19:20*
- Made walking smoother
- Changed default walkSpeed to 0.5 and sprintSpeed to 0.7
- Fixed large mouse movement occurring on load

# 0.0.10_5
*2024-06-18 19:04*
- Improved mouse look
- Changed default rotationSpeed to 0.005

# 0.0.10_4
*2024-06-17 01:17*
- Changed block placement key from X to left click

# 0.0.10_3
*2024-06-17 00:53*
- Fixed block placing not causing a rerender

# 0.0.10_2
*2024-06-16 11:21*
- Normalised all coordinate planes

# 0.0.10_1
*2024-06-14 16:15*
- Fixed world having two origins

# 0.0.10
*2024-06-14 15:49*
- Added mouse cursor
- Added block selecting using the number row
- Changed block placing to be at mouse cursor instead of at foot
- Removed block cycling with Z

# 0.0.9_2
*2024-06-14 15:09*
- Skip rerendering if player is idle

# 0.0.9_1
*2024-06-14 01:23*
- Allow placing blocks at world origin

# 0.0.9
*2024-06-13 13:22*
- Added block placing with X.
- Added block changing with Z.

# 0.0.8_1
*2024-06-13 12:59*
- Changed world generation to not be mirrored

# 0.0.8
*2024-06-13 12:42*
- World is now aligned in blocks
- Use random textures for each block
- Added a bedrock line at world origins
- Added worldRepeat option (defaults to 100)
- Added seed option (defaults to 100)

# 0.0.7_3
*2024-06-13 00:08*
- Use grid layout for world

# 0.0.7_2
*2024-06-12 23:52*
- Fixed crashing when options.txt is malformed

# 0.0.7_1
*2024-06-12 23:08*
- Fixed left and right movement

# 0.0.7
*2024-06-12 22:54*
- Added jumpStrength option (defaults to 0.2)
- Changed default walkSpeed to 0.5, sprintSpeed to 0.8, jumpHeight to 5.0, and gravity to 0.08
- Merged moveSpeed and walkSpeed options into walkSpeed
- Fixed gravity option
- Normalised coordinate plane

# 0.0.6
*2024-06-12 00:18*
- Added vertical mouse look
- Added gamma option (defaults to 4.0)
- Changed default rotation speed to 0.01
- Render horizon with sky texture

# 0.0.5_1
*2024-06-07 01:38*
- Added strafing

# 0.0.5
*2024-06-07 00:39*
- Fixed jumping
- Removed crouching
- Added gravity option (defaults to 0.4)
- Changed default jump height to 0.5
- Use defaults if options are not given in options.txt
- Coordinates are now rounded instead of truncated

# 0.0.4
*2019-06-13 18:29*
- Going to the 32-bit limits now displays "infinity"
- Game now gets screen size
- Game now exits on Escape
- Lowered options version to 4

# 0.0.3_2
*2019-06-11 19:34*
- Added data version (15)
- Added warning when options.txt is outdated

# 0.0.3_1
*2019-06-11 19:16*
- options.txt is now checked every 10 seconds

# 0.0.3
*2019-06-11 18:15*
- Game now gets reads and writes data from %appdata%\.mineo\options.txt

# 0.0.2
*2019-06-09 20:35*
- Added sky
- Added sprinting
- Added up and down movements
- Changed player position
- Doubled render distance
- Removed broken sideways movement
- Added coordinates to gui
- Shifted gui elements to the top left corner
- F3 now toggles gui

# 0.0.1_1
*2019-06-08 20:54*
- Removed ceiling
- Decreased render distance

# 0.0.1
*2019-06-08 20:48*
- Added textures
- Added FPS and version info
- Changed movement to use mouse

# in-060819
*2019-06-08 19:09*

# in-060818
*2019-06-08 18:26*

# in-060816
*2019-06-08 16:11*

# in-060810
*2019-06-08 10:01*

# in-060808
*2019-06-08 08:08*

# in-060620
*2019-06-06 20:30*
