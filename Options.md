There are various options that users can control. The file is found in %appdata%/.mineo.

As of: v0.0.12_6.

## List

- fileVersion (see below)
- seed: default 100
- worldSize: default 40
- renderDistance: default 40
- gamma: default 0.8
- gravity: default 0.2
- sensitivity: default 0.005
- walkSpeed: default 0.5
- sprintSpeed: default 0.8
- jumpHeight: default 1.0

### Data version
This is a number used to denote whether an options.txt file is too new or old for the current version.
The current data version is `1.1`.

## History
| Version | Changes |
| :--: | :-- |
| 0.0.12_6 | Changed renderDistance and jumpHeight options to use blocks as a unit.<br>Changed gamma option scale.<br>Changed default renderDistance to 50, jumpHeight to 1.0, gamma to 0.8, and gravity to 0.2.<br>Removed jumpStrength and texturesFolder options. |
| 0.0.12_5 | Changed default gamma to 6.0.<br>Changed default worldSize to 40. |
| 0.0.11_1 | Changed options file format.<br>Reset options version to 1.0. |
| 0.0.11 | Changed default sprintSpeed to 0.8.<br>Renamed rotationSpeed option to sensitivity.<br>Removed skyHeight and groundHeight options. |
| 0.0.10_8 | Fixed options file initialisation. |
| 0.0.10_6 | Changed default walkSpeed to 0.5 and sprintSpeed to 0.7. |
| 0.0.10_5 | Changed default rotationSpeed to 0.005. |
| ? | Renamed worldRepeat to worldSize. |
| 0.0.8 | Added worldRepeat option (defaults to 100)<br>Added seed option (defaults to 100). |
| 0.0.7_2 | Fixed crashing when options.txt is malformed. |
| 0.0.7 | Added jumpStrength option (defaults to 0.2).<br>Changed default walkSpeed to 0.5, sprintSpeed to 0.8, jumpHeight to 5.0, and gravity to 0.08.<br>Merged moveSpeed and walkSpeed options into walkSpeed.<br>Fixed gravity option. |
| 0.0.6 | Added gamma option (defaults to 4.0).<br>Changed default rotation speed to 0.01. |
| 0.0.5 | Added gravity option (defaults to 0.4).<br>Changed default jump height to 0.5.<br>Use defaults if options are not given in options.txt. |
| 0.0.3_2 | Added data version (15).<br>Added warning when options.txt is outdated. |
| 0.0.3_1 | options.txt is now checked every 10 seconds. |
| 0.0.3 | Game now gets reads and writes data from %appdata%\\.mineo\options.txt. |

### Data version history
| Mineo version | Data version |
| :--: | :-- |
| 0.0.12_6 | 1.1 |
| 0.0.11_1 | 1.0 |
| 0.0.10_8 | 5 |
| 0.0.4 | 4 |
| 0.0.3_2 | 15 |

