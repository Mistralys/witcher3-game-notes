# The Witcher 3 Game Notes

Game notes for playing and modding the Witcher 3.

## Modding with Vortex

### Merging Scripts

#### Purpose & Principle

Mod scripts must be merged to be functional, which is used to resolve conflicts when multiple mods modify the same source code.

These merged scripts must always be loaded at the very top of the load order. The script merger creates the mod `mod0000_MergedFiles` automatically. Vortex also recognizes this as a special mod, and will display it with a lock icon in the load order screen.

#### Script Merger Tool

Don't use Vortex' auto-installed script merger, but the "Script Merger - Remastered" instead: 

https://www.nexusmods.com/witcher3/mods/13076

This tool knows how to handle the new merge format, and has some handy diagnostics as well.

#### Missing Merged Scripts Mod

This happened to me after upgrading from a pre-Remastered game mod setup. 

1. Open the game's documents folder: `C:\Users\{USERNAME}\Documents\The Witcher 3`
2. Open `mods.settings`
3. Add the entry below at the very top:

```
[mod0000_MergedFiles]
Enabled=1
Priority=0
```

> NOTE: Relaunch Vortex to see the mod000_MegedFiles mod in the load order screen.

## Enabling the Console

1. Open the game install folder
2. Navigate to `bin/config/base`
3. Open `general.ini`
4. Add the line `DBGConsoleOn=true`

Open the console with the `~` tilde key.

