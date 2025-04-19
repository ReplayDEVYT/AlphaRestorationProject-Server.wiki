This page goes through all of the important classes in the EFT alpha assembly, explaining which each one does.

# Player-Related
## Movement
### GClass595 & GClass597
These classes return player movement states. This is where sprinting is fixed, basically (specifically in GClass595 under GetNewState())
### GClass600+
(Most) of these classes handle the actual code for player movement states. Thankfully, the code generously lists every single stance and their accompanied GClass.
### GClass618
Handles position for player movement, simple as that. Literally has functions like UpdateRotationAndPosition(dt)
## Inventory
### GClass432
Handles player inventory side.
# Game
## EFTHardSettings
This one gets it's own special category. <b>Literally handles all of the in-game variables hidden from the player</b>

Yeah, no joke. It's all organized too.

![image](https://github.com/user-attachments/assets/4fcafeb6-22aa-45af-af31-5dd0afbe7580)

## Shaders
A lot of the shaders in the game are completely visible in dnspy for some reason.

## Core
### GClass141
Handles bundles and bundle loading. Mostly for encrypted assets and scene directories.
### GClass700
I literally could not tell you what this does. Most important thing is DisabledForNow which enables unused features.

# AI
## Behavior
### GClass95
This is the magic behind ARP's AI changes. Holds all of the difficulty settings, wow! Very easy changes only.