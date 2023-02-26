## Game locks up (freezes) randomly

Check if any scripts are throwing errors in the log and see if there is a solution. Some errors cause CTDs or freezes.

Check if you are maxing out your VRAM. If you do, go easy on 2K retextures and install 1K versions instead.
Also, cut down on draw distances if you are using DynDoLOD.

If that doesn't work, try this:

1. Not have GPU overclocked
2. Turn off Vsync in ENB
3. Turn off Vsync in SkyrimPrefs

`[Display]
iVSyncPresentInterval=0`

4. Turn on Vsync in your GPU settings and set the power management specifically for Skyrim to "Quality" (if applicable in video drivers)

## NPCs become invisible randomly

NPCs from Dibella Blessing, Children of the North, Sofia follower, Serana makeover, become randomly invisible.
This issue seems linked to hair mods like KS Hair Styles and/or certain versions of HDT (like Faster HDT SMP).

Solutions:
* [Download version 1.49.0 of Faster HDT-SMP](https://www.nexusmods.com/skyrimspecialedition/mods/57339) (version 1.49.3 is known to be causing the issue as of 2023/02/25)

## Solutions for various display issues with Water and ENB 

Look at the troubleshooting section of [ENB Water](https://www.nexusmods.com/skyrimspecialedition/mods/37061)