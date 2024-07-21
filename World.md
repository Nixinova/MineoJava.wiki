The **world** is the environment that the player can move around in.

As of: v0.0.12_6.

## Generation
The world is generated in layers of [blocks](block). The first layer is bedrock, then followed by several layers of dirt and stone interspersed. Layers 8 and 9 are wholly dirt and layer 10 is grass.

The world size is determined by [options.txt](options) with a default of 40 blocks wide.

## History
| Version | Changes |
| -- | -- |
| 0.0.12_5 | Changed default world size to 40 blocks. |
| 0.0.12 | World is now made up of layers. |
| 0.0.11 | World no longer repeats infinitely.<br>Fixed world origin being off-center. |
| 0.0.10_1 | Fixed world having two origins. |
| 0.0.8 | World is now made up of random textured blocks. |
| 0.0.1 | World now has a grass texture. |
