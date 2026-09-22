[![](https://jitpack.io/v/Neoloxal/PaintPaletteLib.svg)](https://jitpack.io/#Neoloxal/PaintPaletteLib)

Welcome to the Paint Pallet wiki! This wiki is very out dated as of 09-21-2026

Here is a quick guide to installing the dependency:

# Getting Started.
## Adding the dependency
1. In `build.gradle` inside of `repositories` add:
~~~gradle
maven {
    name = "jitpack"
    url = "https://jitpack.io"
}
~~~
2. In `dependencies` add:
~~~gradle
implementation "com.github.Neoloxal:PaintPaletteLib:v${palette_version}"
~~~
## Setup
In your mod constructor class add:
~~~java
Palette.enableDemoContent = false; // Disable demo content.
Palette.registerMod(MODID, modEventBus); // Registers the mod in Paint Palette
~~~

## Where to Go Next
- [Registeries](https://github.com/Neoloxal/PaintPaletteLib/wiki/Registries)
- [Datagen](https://github.com/Neoloxal/PaintPaletteLib/wiki/Datagen)
- [Utlities](https://github.com/Neoloxal/PaintPaletteLib/wiki/Utilities)