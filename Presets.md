   Welcome to the preset library! Where presets made by the studio-community in Discord are archived here. If you want to make a preset of your own, head to [the configurating and customizing page](https://github.com/Eldeston/ESTN-Shaders/wiki/Configuring-and-customizing-ESTN-Shaders). If you're looking to convert old preset files to its new format, then read the following header and its paragraph.

# Converting old presets
   New preset files are in `.fr` format. This format however is just a simple text file, no special conversion is actually needed other than manually transferring the values. Old preset files may be in `.h` or `.glsl` format. To move from the old format to the new format, it is recommended to read [the configurating and customizing page](https://github.com/Eldeston/ESTN-Shaders/wiki/Configuring-and-customizing-ESTN-Shaders) before proceeding.

   Assuming you've read the configurating and customizing page, you must first recognize all the variables available in the new format then compare it to the old preset file that you want to use. Then replace the values of the new values of the new format with the old values according to their corresponding name which most of the variables keep the same name or by the obvious purpose by reading the commented lines.
```glsl
const float saturation = 1.3; // Old format from the old .h file

#define saturation 1.3 // New format from the new .fr file
```
   If you see no corresponding variable, then ignore the variable then proceed on the next ones. Old variables that are removed in the new version may have been removed completely or moved to the other configurable files like `globalPrecision.glsl`.

# Studio community presets
   A list of some the Studios community's presets! All updated to the latest versions.

## [KeK's XTR Preset v2 by @keky](https://cdn.discordapp.com/attachments/669878123139170304/789827707356971048/presetdefinitions.fr)
![XTR1](https://media.discordapp.net/attachments/605894042353401867/789832379795374100/XTR1.png)
![XTR2](https://media.discordapp.net/attachments/605894042353401867/789832382290722816/XTR3.png)
![XTR3](https://media.discordapp.net/attachments/605894042353401867/789832379249459230/XTR2.png)

## [BareBones Preset v5 by @keky](https://cdn.discordapp.com/attachments/669878123139170304/789828267082383370/presetdefinitions.fr)
![BB1](https://media.discordapp.net/attachments/605894042353401867/789832385742372874/BB2.png)
![BB2](https://media.discordapp.net/attachments/605894042353401867/789832385034321950/BB1.png)

## [Bland Vanilla Preset by @isaacM](https://cdn.discordapp.com/attachments/669878123139170304/789828680700002324/presetdefinitions.fr)
![BV1](https://media.discordapp.net/attachments/605894042353401867/789832373441003560/BV1.png)

## [Doc's Custom Preset by @The Doctor](https://cdn.discordapp.com/attachments/669878123139170304/789829036946882600/presetdefinitions.fr)
![DC1](https://media.discordapp.net/attachments/605894042353401867/789832375177314364/DC1.png)
![DC2](https://media.discordapp.net/attachments/605894042353401867/789832375039033364/DC2.png)