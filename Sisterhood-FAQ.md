## The sisters have a grey or brown face

Ah the infamous grey face bug. There are a few ways to fix it.

You could try deleting these files:

`
Data\meshes\actors\character\FaceGenData\FaceGeom\Skyrim.esm
"000133B7.NIF", "000133B0.NIF", "0001E765.NIF", "00013386.NIF"

Data\textures\actors\character\FaceGenData\FaceTint\Skyrim.esm
"000133B7.dds", "000133B0.dds",  "0001E765.dds", "00013386.dds"
"000133B7.tga", "000133B0.tga",  "0001E765.tga", "00013386.tga"
`

If that doesn't help, the best way to fix that is to open the Creation Kit editor, load the mod's .esp file (check the Active file option when you select the mod), then open the Actors list, select the sisters and press Control+F4 to re-generate their face files. You are looking for Hamal, Anwen, Orla and Senna.

If opening the editor seems daunting, there are two easier ways around it.

You can install an NPC makeover mod that will have its own face files built in.
Some great examples:  [Dibella's Blessing](https://www.nexusmods.com/skyrimspecialedition/mods/82606) , [The Ordinary Women](https://www.nexusmods.com/skyrimspecialedition/mods/12376) or [Pandorable NPCs.](https://www.nexusmods.com/skyrimspecialedition/mods/78524) .. but there are many more.

Or you can install the [Facegen discoloration fix mod](https://www.nexusmods.com/skyrimspecialedition/mods/42441) and have most of these issues sorted out in-game automatically. This may come at the price of some weird faces since default values are applied when the dark face issue is detected.
