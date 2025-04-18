# ARP Differences
ARP decrypts all weapon files and opens them up for modding. This is extremely useful, since now you have full control over every file in the game.

# Unity version
5.3.6p6, **BUT** there are some major issues with this version on launch
## Fixing Unity 5.3 issues
You can read about this issue [here](https://discussions.unity.com/t/unity-5-3-4x64-editor-not-launching-on-my-computer/848270/20), but pretty much:
* Unity 5 cannot run 64 bit on modern systems well, usually crashing
* There is a fix for this, permanent too, but it requires two installations of Unity 5.3
### Installing Unity 5.3.6 32 bit
[You can only install it from the CDN through this link.](https://download.unity3d.com/download_unity/8f5aa09cf3e8/Windows32EditorInstaller/UnitySetup32-5.3.6p6.exe)
### Fixing the project
1. Open the project in the 32 bit
2. Wait for the project to finish importing assets, and make sure everything is proper
3. Close the project and re-open in 64 bit.

This should fix the project, though it may not work permanently. If anything else works, feel free to contact me.

# Adding custom music (Experimental)
> [!WARNING]
> This method uses asset rebuilding, which has no 100% guarantee of working and could cause major issues. PLEASE back up your original resources.assets file before doing this.

Under resources\audio\music, add new tracks with correct number order. No, really, the game automatically goes through every track so there's no need to add custom code.

You could also do it through BepInEx, but there's no good docs/compatibility for BepIn + ARP, so..