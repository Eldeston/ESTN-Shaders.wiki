   One of **ESTN's great ability** is to change the entire looks of it just by editing the global preset files within the shader. This allows **configuration and customization** of ESTN to whatever you could possibly make with the only limit being the available variables you can edit and your **creativity**.

# Info
   There are only 2 files available for you to easily edit. But all files have their own specific and unique purposes. Here are some intel about the files:

* `functionLib.glsl` - The main global function definitions or the function library. Contains data for executing specific instructions for things like water noise. Do not mess with it.

* `globalPrecision.glsl` - Contains certain variable precisions. Used to change the precision of specific variables that may cause buggy results. Do not mess with it unless results are unstable.

* `presetDefnitions.fr` - The main global variable definitions. Contains data for the color of the sky, torches, clouds, togglables, and others. Edit with precise input.

* `convertWin10.fr` - A special file made to convert certain glsl variables to hlsl. Do not mess with it as it may cause the shader to lose compatibility with Win10.

   All of these files are available in the `gl_assets` folder in both glsl(mobile) and hlsl(Win10) folders.

# Editing
   If you know some basic C++ or GLSL knowledge, I'm sure it is easy for you to understand. But this is also made for people with no knowledge of C++ as well and the code should be relatively easy to understand. It is strongly recommended to learn [C++](http://www.cplusplus.com/) or [GLSL](https://thebookofshaders.com/).

### Requirements
* **Text editor** - There should be one already in your computer, otherwise you may need to download one. In this case get [notepad++](https://notepad-plus-plus.org/), it supports syntax highlighting which will really help you in editing. On android, get [QuickEdit](https://play.google.com/store/apps/details?id=com.rhmsoft.edit&hl=en_US&gl=US), it's similar to notepad++. On iOS, you may need to edit the file in another device then import it to your iOS device.

* **File explorer** - All except iOS should have one already, like I said, you will have to edit the file in another device then import it to your iOS device.

* **Minecraft Bedrock 1.16.0+** - Make sure your version does not have the **Render Dragon engine** by checking the version patch notes otherwise the shader pack will not work. *Console versions will not work*.

### Basics
   First off, lemme teach you some basic things about the elements in the files you will edit and how to edit them to customize ESTN.

***

* **Togglable features** - These togglable features are recognized by their capitalized feature name and having `#define` before it which looks like this:

```glsl
// Animation settings, turn it off if it's laggy
#define PLANT_WAVES
#define WATER_WAVES
```

   Each togglable feature has their own function and purpose. You can disable/toggle these features by adding `//` before `#define` like this:

```glsl
// Animation settings, turn it off if it's laggy
#define PLANT_WAVES
// #define WATER_WAVES // Disabled
```

   Here we just disabled the water animation just by adding `//`. Now the water won't animate because it is disabled. Certain features however cannot be toggled and can only by changed by 0 and 1 like this one:

```glsl
// Noise type, switch to 0 for cheap noise, and 1 for the laggy voronoi
#define NOISE_T 1 // DO NOT DISABLE BY "//"
```

***

* **Variables** - These variables are distinguishable between togglable features since those use capital letters only. Here you can edit either floats, integers, vec3(for colors) and vec4(for colors and transparency) and they look like this:

```glsl
// Increase if you want it more squarish, set it to 1 to make it more roundish
#define sunPow 3
// Sun size
#define sizeSun 18.0

// Default light color (The values here are low because adding color tint to lights looks weird, but you can change it)
#define lightCol vec3(0.15, 0.1, 0.05)

// Change sky color here
#define d_color vec4(0.21, 0.7, 1., 1.0) // Day
#define n_color vec4(0.0, 0.1, 0.2, 1.0) // Night
#define s_color vec4(0.375, 0.125, 0.75, 1.0) // Sun set / rise
```
   All have their basic functions for storing data for color, brightness, transperency etc. Now I will explain each variable type:

   `integers` - They are data used to store integers(whole numbers). Used for powers/exponents.

   `floats` - They are data used to store decimal values. They are recognized by their decimal points. Usually used for multiplying values and brightness.

   `vec3` - They are data used to store 3 float values. They are recognized with their name and their values enclosed within a parentheses. Usually used for color values in rgb(red, green, blue).

   `vec4` - They are data used to store 4 float values. Similar to `vec3` but with an added value. Used for color values and for transparency values in rgba(red, green, blue, alpha).

   Variables like `float` ,`vec3` or `vec4`  are ranged and clamped to `0.0` and `1.0`. I suggest to not go over 1.0 in `vec3` or `vec4` variables. If you want to input color variables in in the `255.0` range(the standard rgb limit in paint apps), just divide like so by `255.0`:
```glsl
vec3(122.0/255.0, 254.0/255.0, 50.0/255.0)
```

***

* **Precision qualifiers** - These qualifiers are recognized with the characters `h`, `m`, and `l` at the first letter before the variable type and they look like this:
```glsl
// Global precision variables
// Anything that affects performance goes here
// Default to high
uniform hfloat TOTAL_REAL_WORLD_TIME;
hfloat rainA, nightA, dayA, unLit, Value;

// Varying variable precisions
#define COLORP mvec4
#define CALPHAP mfloat

// Position precision
#define POS3P hvec3
#define POS2P hvec2
```
   These variables are used to change the precision of specific variables that causes certain bugs. I recommend to not mess with this unless you encountered a bug related to precision, you may need some support from our community-studio on [Discord](https://discord.gg/nfcKFeP) when dealing with such problems.

### Customizing
   Now we will learn how customizing ESTN is done in 4 steps, assuming you have read the previous topics I discussed. If you haven't, please read them all.

##### Step 1
   First, download ESTN and open it with Minecraft Bedrock or extract the file by first renaming it to .zip then extracting it to your resource pack folder. Depending on your device and your folder's location, it should be located in `com.mojang/games/resourcepacks`.

##### Step 2
   After extracting the file, head to `shaders/glsl(or hlsl if you're on Win10)/gl_assets` in ESTN's folder. There, you should find the files that I mentioned earlier in this page.

##### Step 3
   Begin customizing ESTN to your likings. Remember the files you should edit and use for customization and the elements used in these files.

##### Step 4
   Save the file and launch Minecraft, make sure ESTN is already selected as top priority in your resource pack settings. Otherwise, you will encounter certain bugs.

### Troubleshooting
   If you seem to see nothing in the game after editing, please recheck your edited code and see if you inputted your values correctly. I recommend to troubleshoot this problem with our support in our [Discord studio-community server](https://discord.gg/nfcKFeP).