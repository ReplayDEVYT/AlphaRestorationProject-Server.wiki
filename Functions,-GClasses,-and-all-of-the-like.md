This page goes through all of the important classes in the EFT alpha assembly, explaining which each one does.

# Player-Related
## Movement
### GClass595 & GClass597
These classes return player movement states. This is where sprinting is fixed, basically (specifically in GClass595 under GetNewState())
### GClass600+
(Most) of these classes handle the actual code for player movement states. Thankfully, the code generously lists every single stance and their accompanied GClass.