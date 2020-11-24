   One of **ESTN's great ability** is to change the entire looks of it just by editing the global preset files within the shader. This allows **configuration and customization** of ESTN to whatever you could possibly make with the only limit being the available variables you can edit and your **creativity**.

## Info
There are only 2 files available for you to easily edit. But all files have their own specific and unique purposes. Here are some intel about the files:

* `functionLib.glsl` - The main global function definitions or the function library. Contains data for executing specific instructions for things like water noise. Do not mess with it.

* `globalPrecision.glsl` - Contains certain variable precisions. Used to change the precision of specific variables that may cause buggy results. Do not mess with it unless results are unstable.

* `presetDefnitions.fr` - The main global variable definitions. Contains data for the color of the sky, torches, clouds, togglables, and others. Edit with precise input.

* `convertWin10.fr` - A special file made to convert certain glsl variables to hlsl. Do not mess with it as it may cause the shader to lose compatibility with Win10.

All of these files are available in the `gl_assets` folder in both glsl(mobile) and hlsl(Win10) folders.

## Editing
If you know some basic C++ knowledge, I'm sure it is easy for you to understand. But this is also made for people with no knowledge of C++ as well and the code should be relatively easy to understand.

# 1. Requirements
* **Text editor** - There should be one already in your computer, otherwise you may need to download one. In this case get [notepad++](https://notepad-plus-plus.org/), it supports syntax highlighting which will really help you in editing. On android, get [QuickEdit](https://play.google.com/store/apps/details?id=com.rhmsoft.edit&hl=en_US&gl=US), it's similar to notepad++. On iOS, you may need to edit the file in another device then import it to your iOS device.

* **File explorer** - All except iOS should have one already, like I said, you will have to edit the file in another device then import it to your iOS device.

* **Minecraft Bedrock 1.16.0+** - Make sure your version does not have the **Render Dragon engine** by checking the version patch notes otherwise the shader pack will not work. *Console versions will not work*.